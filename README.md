![Axe Wallet swap guide hub](assets/axe-wallet-setup-guide-hub-banner.png)

# Axe Wallet Swap Guide

Use the built-in non-custodial swap for BTC and USDT with clear fees and timelocks.

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


> Check the quote, minimum received, fees and timelock before you sign a swap.

## How the Axe swap guide fits together

This guide set covers the native peer-to-peer swap inside Axe Wallet. The swap uses an HTLC contract between you and a counterparty, so the wallet stays non-custodial at every step and does not need a third-party exchange account. The app supports AXE/BTC and AXE/USDT, including ERC-20 and TRC-20 USDT.

The set includes 8 guides. The first guides explain the contract, the two trading pairs and the confirmation screen. The next guides cover slippage, the 0 percent service fee, network fees and the timelock windows. The final guides give a safety checklist and the steps for a failed or pending swap. Each guide shows what the wallet displays at that point, so you can compare the numbers before you sign.

## Swap guides by task

### Learn the built-in swap

Read the [Axe Wallet built-in swap guide](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-wallet-built-in-swap.md) to see how the non-custodial HTLC contract, the locked quote rate and the pending tracker work together.

Follow the [Axe Wallet swap Axe to BTC guide](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-wallet-swap-btc.md) to start an AXE/BTC swap with 6 AXE confirmations, 3 BTC confirmations and the 24-hour timelock.

Follow the [Axe Wallet swap Axe to USDT guide](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-wallet-swap-usdt.md) to choose ERC-20 or TRC-20 USDT and check the network before you send.

### Understand costs and timing

Read the [Axe Wallet swap fees guide](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-fees.md) to separate the 0 percent service fee from the AXE and BTC or USDT network fees on each side.

Use the [crypto swap slippage guide](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-slippage.md) to read the locked quote, the guaranteed minimum received and the final payout.

Study the [Axe swap timelocks and confirmations guide](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-timelock-confirmations.md) to compare the initiator and participant windows for both trading pairs.

### Stay safe and recover from a stalled swap

Run the [Axe Wallet swap safety checklist](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-safety-checklist.md) before a large trade to verify the app, the network, the minimum, the fees and the timelock.

Use the [Axe Wallet failed or pending swap guide](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-failed-pending.md) to read the tracker, check the lock transactions and wait for the timelock before a retry.

## Swap problems and quick checks

A swap that stays pending inside the timelock is still running in the tracker. Keep the app open and compare the confirmation counts with the [timelock guide](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-timelock-confirmations.md) before you start another trade with the same funds.

If the final amount is lower than the quote, compare the guaranteed minimum and the fee lines. The [slippage guide](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-slippage.md) and the [fees guide](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-fees.md) show which number moved.

If a swap fails before funds lock, the coins stay in the wallet. If a lock confirmed, follow the [failed or pending swap guide](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-failed-pending.md) and use the [safety checklist](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-safety-checklist.md) before a retry.

## Swap questions

### Is the built-in swap a custodial exchange?

No. The swap is a peer-to-peer HTLC contract inside the wallet, and the keys stay on your device. Read the [built-in swap guide](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-wallet-built-in-swap.md) for the full model.

### Which pairs does Axe Wallet support?

Axe Wallet supports AXE/BTC and AXE/USDT with ERC-20 or TRC-20 USDT. The [swap Axe to BTC guide](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-wallet-swap-btc.md) and the [swap Axe to USDT guide](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-wallet-swap-usdt.md) cover both pairs.

### What does the swap cost?

The wallet service fee is 0 percent, and the network fees for the lock and claim transactions still apply. The [swap fees guide](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-fees.md) explains each line on the confirmation screen.

### What happens if the other side does not complete the swap?

The swap aborts before funds lock when the counterparty does not sign. If a lock confirmed, the timelock opens the refund path; the [failed or pending swap guide](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-failed-pending.md) explains the tracker states.

## How to install Axe Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe">axe-core-wallet-v1.7.0.1-win-setup.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `f54c4d124c80f6998144c1d751d7baff97900a78972e4af050397919474efc28`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg">axe-core-wallet-v1.7.0.1-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `983079d63f51fd793bca01723e58a1b9ff30e64d7c945b910a8158ea582e9c7f`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip && unzip -o app.zip && chmod +x axe-qt && ./axe-qt
```

Manual install:
1. Download <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip">axe-core-wallet-v1.7.0.1-linux.zip</a>.
2. Extract the archive.
3. Run `axe-qt`.

Check the download: run the command below and compare the result with `e87a1265b9360574890b5dc864301c6904af1dae1ba8bc3ea1f5e6ae7fce7172`.

```bash
sha256sum app.zip
```


## About this swap hub and license

The Axe Wallet Swap Guide is the trading hub for the native swap in the official desktop app. The guides link to the owner release page for the app and never ask for a seed phrase to complete a swap. This repository is released under the MIT licence, and the main app source is available under the same licence in [axe-core-wallet](https://github.com/axe-network/axe-core-wallet).
