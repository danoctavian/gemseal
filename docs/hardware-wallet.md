# Gemseal hardware wallet feasibility

Research snapshot, 22 December 2026. This is a design proposal based on upstream documentation and source inspection. No firmware has been built or assessed for custody.

## Recommendation

Assuming the first goal is a working physical device and publishing GPL firmware is acceptable, start with **Trezor Core in its emulator, a small Python host, then an STM32F429I-DISC1 touchscreen board**. Keep the existing USB protocol and device confirmation flows. Make Gemseal's first custom feature a narrowly defined signing policy. This gets a meaningful test of both coins before designing a PCB.

If a permissive firmware license is important, evaluate **BitBox02 Multi** first. Its simulator and desktop app fit together, but porting the firmware to different hardware is a separate project. If the goal is only a custom wallet interface, use a supported existing signer and write just the host.

## What can be reused

| Base | Reuse | What still needs work |
| --- | --- | --- |
| [Trezor firmware](https://github.com/trezor/trezor-firmware) | MicroPython coin handlers, Rust UI, storage, loaders, protocol, Python client and tests. [Core and storage are GPLv3, Python and common LGPLv3, crypto mostly MIT](https://github.com/trezor/trezor-firmware/blob/main/LICENSE.md). | Implement restrictions in firmware, adapt hardware drivers and release signing. Check license obligations before distribution. |
| [BitBox02 firmware](https://github.com/BitBoxSwiss/bitbox02-firmware) | Rust and C, bootloader, Noise pairing over USB, [Rust client](https://github.com/BitBoxSwiss/bitbox-api-rs), [TypeScript client](https://github.com/BitBoxSwiss/bitbox-api-ts) and [desktop app](https://github.com/BitBoxSwiss/bitbox-wallet-app), all with Apache-2.0 top-level licenses. | Original board uses an ATSAMD51J20A, touch sliders and an ATECC608B. Review hardware dependencies, pairing, device identity and provisioning before choosing a board. |
| [Keystone 3](https://github.com/KeystoneHQ/keystone3-firmware) | Rust coin code, C, FreeRTOS, UI simulator, [permissive top-level license](https://github.com/KeystoneHQ/keystone3-firmware/blob/master/LICENSE). [UR registry](https://github.com/KeystoneHQ/ur-registry) covers Bitcoin PSBT transport. | Consider for camera and QR operation. Budget for camera drivers, bounded multipart decoding and wallet-specific Ethereum requests. Its board uses three secure elements. |
| [Ledger apps](https://developers.ledger.com/docs/device-app/explanation/architecture-diagram) | Study the division between host and device, transaction review and app behavior. | The SDK targets Ledger devices and OS services. A custom board needs its own equivalent platform. |

Review licenses at the chosen commit, including dependencies, assets and vendor SDKs. Plan for your own branding, USB identifiers, trust roots and wallet integrations. A fork does not inherit vendor attestation or automatic recognition by third-party wallets.

## Who built BitBox

Neuroengineer Douglas Bakkum and Bitcoin Core developer Jonas Schnelli met at a Bitcoin meetup in Switzerland. They founded Shift Crypto AG in 2015. The [company history](https://bitbox.swiss/about/) traces three generations of hardware.

- **2016** — The first Digital BitBox went on sale, later renamed BitBox01.
- **2019** — BitBox02 added a display and touch controls for reviewing transactions on the device.
- **2025** — BitBox02 Nova added iPhone support, a glass display and a new secure chip.

For current engineering work, see the [BitBox GitHub organization](https://github.com/BitBoxSwiss) and [firmware contributors](https://github.com/BitBoxSwiss/bitbox02-firmware/graphs/contributors).

## Could Gemseal run on USB Armory Mk II?

**Yes for a signing prototype. A standalone wallet needs a trusted way to review and approve payments.** The [Mk II hardware](https://github.com/usbarmory/usbarmory/wiki/) supports Linux, bare-metal Go via TamaGo, secure boot and onboard secure elements. The stock board lacks a transaction screen and dedicated approval controls. A compromised computer could show the intended recipient while requesting a signature for a different one. A button alone would still leave the recipient unverified.

For a prototype, connect a display and confirm/cancel buttons directly to the board using its [accessory interface](https://github.com/usbarmory/usbarmory/wiki/Mk-II-Introduction) with an appropriate breakout. Have the signer drive the display from the transaction it will sign. Test with disposable keys and deliberately change the recipient on the host. Verify that the board shows the changed address and cancellation returns no signature.

This is a custom firmware port. Reuse transaction validation and test fixtures, then adapt USB, storage, boot and user interaction to the i.MX6 platform. Check the exact board revision and secure element for secp256k1 signing and BIP32 derivation support before assuming private keys can remain inside the chip. For the quickest physical prototype with an integrated screen, the Trezor DISC1 path above requires less integration.

## How a signing request travels

1. **Device setup.** Generate a fresh test wallet locally. Reuse upstream randomness, backup, PIN and recovery flows. Record the backup format, account paths and Bitcoin script type. Verify recovery after a wipe. Never load a funded seed into development equipment.
2. **Watch-only host.** Export only the necessary public account information. Use a Bitcoin account descriptor or Ethereum address to track activity. Treat extended public keys as sensitive financial metadata. Verify receiving addresses on the device.
3. **Online preparation.** The computer selects Bitcoin inputs and fees or obtains the Ethereum nonce and gas estimates. Assume it may lie about every field, including change, token symbols and network names.
4. **Device review.** Parse and validate the transaction, derive keys locally and display the actual destinations, amounts and fees. Require physical approval. For streamed requests, bind every subsequent chunk to the reviewed transaction. Refuse unsupported operations in the firmware even if a different client requests them.
5. **Completion.** Return signatures or a signed transaction. The host checks them against the original request, finalizes and broadcasts. No blockchain node runs on the device.

Both initial formats use secp256k1 ECDSA. Keep the fork's tested signing primitives. For an independent implementation, evaluate [libsecp256k1](https://github.com/bitcoin-core/secp256k1) including its recovery module and [rust-bitcoin](https://github.com/rust-bitcoin/rust-bitcoin) for Bitcoin data structures. Share key management while keeping derivation policies, transaction parsing, hashing, review and signature encoding specific to each chain.

## First supported transactions

### Bitcoin

Use Bitcoin Core regtest and a single native SegWit account at `m/84'/1'/0'`, with receive branch 0 and change branch 1. Accept [PSBT v0](https://bips.dev/174/) at the host. [HWI's Trezor adapter](https://github.com/bitcoin-core/HWI/blob/master/hwilib/devices/trezor.py) shows how to translate it into device requests. [trezorlib.btc.sign_tx](https://github.com/trezor/trezor-firmware/blob/main/python/src/trezorlib/btc.py) exchanges structured inputs, outputs and transaction data. This route needs no new on-device PSBT parser.

- Start with [BIP84](https://bips.dev/84/) single-key P2WPKH inputs, one P2WPKH recipient, at most one verified change output and [SIGHASH_ALL](https://bips.dev/143/).
- Require full previous transactions for this prototype. Verify IDs, referenced amounts and scripts, ownership and absence of duplicate inputs. Derive change scripts on the device. Reject mismatches and display the external address, amount and total fee.
- Example fixture in satoshis — 100,000 in, 60,000 to the recipient, 39,000 change, 1,000 fee. Replace the change script while keeping its claimed path. The device must refuse or explicitly treat it as external, which exceeds this one-recipient policy.
- Finalize on the host and verify acceptance with Bitcoin Core. Keep Taproot, multisig and collaborative transactions out of the first release.

Study [Core's Bitcoin handler](https://github.com/trezor/trezor-firmware/tree/main/core/src/apps/bitcoin/sign_tx) for the actual verification and approval sequence.

### Ethereum

Use a local development chain with a fixed chain ID and a disposable account at `m/44'/60'/0'/0/0`. Use [trezorlib.ethereum.sign_tx_eip1559](https://github.com/trezor/trezor-firmware/blob/main/python/src/trezorlib/ethereum.py) and inspect [Core's type-2 handler](https://github.com/trezor/trezor-firmware/blob/main/core/src/apps/ethereum/sign_tx_eip1559.py).

- Allow only [EIP-1559](https://eips.ethereum.org/EIPS/eip-1559) transactions with the configured chain ID, a 20-byte destination, empty calldata and empty access list. Validate fee bounds and show the network, full address, ETH value and maximum gas cost. Empty calldata alone cannot prove the recipient has no code.
- Example fixture — sending 0.01 ETH with a gas limit of 21,000 and a cap of 30 gwei per gas permits up to 0.00063 ETH in fees. Display a maximum total of 0.01063 ETH. Independently recover the signer from the signed transaction and verify all fields before local submission.
- Reject contract creation, token calls, arbitrary hashes, message signing and [EIP-712](https://eips.ethereum.org/EIPS/eip-712) at first. Enabling dapps later requires separate review for approvals, spenders, limits, domains and expiry. A zero ETH value can still authorize spending tokens.

## Prototype milestones

1. Pin an upstream revision. Run the [Core emulator](https://docs.trezor.io/trezor-firmware/core/emulator/index.html) with the matching client and multi-coin build. Save deterministic fixtures and expected screens for both examples. The emulator omits the boot chain and uses development randomness.
2. Enforce the policy at device entry points. Test cancellation, disconnection, altered streamed data, bogus change, excessive fees, wrong chain ID, unexpected derivation paths and direct calls to disabled handlers. Require zero usable signatures on rejection.
3. Repeat with physical confirmation on [STM32F429I-DISC1](https://docs.trezor.io/trezor-firmware/core/misc/disc1.html). The upstream guide builds for D001 but mixes D001 and D002 and misspells bootloader in its flash examples. Verify targets against the pinned checkout before flashing. Development bootloaders and accessible debug ports make this a test fixture.
4. If choosing BitBox instead, start with the [Multi simulator build](https://github.com/BitBoxSwiss/bitbox02-firmware/blob/master/BUILD.md) and [BitBoxApp simulator instructions](https://github.com/BitBoxSwiss/bitbox-wallet-app#local-development-with-bb02-simulator). The app documents testnet-only simulator mode. Check actual network support before picking fixtures.

## Before entrusting funds

Define which threats the device must resist, including a compromised host, theft, malicious firmware updates and physical access. Decide where secrets exist during signing and what a secure element actually protects. Confirm chip capabilities against the intended firmware. A chip used to protect seed storage may leave signing on the main processor.

Require a trusted display and input path, verified boot with signed updates and rollback protection, controlled debug access, per-device provisioning, entropy checks, PIN retry enforcement, power-loss recovery and secret-free logs. Test backup restoration independently. Review release keys, reproducible builds, dependencies, transport parsers, physical leakage and fault resistance with independent specialists before making custody claims.
