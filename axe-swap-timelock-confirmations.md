![Axe swap timelocks and confirmations guide](assets/axe-swap-guide-article-banner.png)

# Axe Swap Timelocks and Confirmation Times

The exact confirmation counts and safety windows for BTC and USDT swaps.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Use the current release from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> to see the pending tracker.

Axe/BTC needs 6 AXE confirmations and 3 BTC confirmations, with a 24-hour initiator timelock and a 12-hour participant timelock. Axe/USDT needs 6 AXE confirmations and 12 USDT confirmations, with a 12-hour initiator timelock and a 6-hour participant timelock. The wallet shows both counts and the countdown.

<!-- ARTICLE-BODY-BEGIN -->

## Confirmation counts on each side

The AXE side always needs 6 confirmations, about 15 minutes on a normal network. The BTC side needs 3 confirmations, about 30 minutes. The USDT side needs 12 confirmations, about 3 to 15 minutes depending on the network. The confirmation count protects both parties from a reorganized transaction.

The wallet treats the swap as complete only after both sides meet their count. Until then, the swap stays pending. Read <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-wallet-swap-btc.md">swap Axe to BTC in Axe Wallet</a> for the BTC steps.

For the network choice, read <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-wallet-swap-usdt.md">swap Axe to USDT in Axe Wallet</a> before you pick the receiving address.

## How the timelocks protect both sides

The timelock is the maximum time a locked HTLC contract waits before the refund path opens. On AXE/BTC, the initiator gets a 24-hour timelock and the participant gets 12 hours. On AXE/USDT, the initiator gets 12 hours and the participant gets 6 hours. The difference gives the other side time to claim before the refund path becomes available.

If the counterparty does not sign, the swap aborts before funds lock. If a lock confirms and the other side stalls, the timelock is the way out. The contract does not need a support agent to release the funds. The <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page is the source for the current tracker.

## What the pending tracker shows

The tracker shows the locked quote rate, estimated network fees, guaranteed minimum received, block confirmation counts, and the remaining timelock countdown. Keep the app open while the swap runs so the tracker can update. A slow block may leave the count unchanged for a short time.

Do not close the app or start another swap with the same coins during the window. If the app closes, reopen it and let the tracker reload. The <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-failed-pending.md">Axe Wallet failed or pending swap guide</a> explains what to check when the tracker stops moving.

## What happens at the end of the window

A completed swap ends with both sides claimed. A swap that did not complete ends with the locked side refunded when the timelock expires. Network fees spent on broadcast transactions are not returned. The service fee is 0%, but the chain fees still apply on each side.

Check the final tracker state and the transaction IDs before you start another swap. Record the outcome and the fees for your own history. Do not use a block explorer that asks for a seed phrase or private key.

## Plan the wait around your own schedule

A swap can take longer than the average confirmation estimate when a chain is busy. Leave the wallet open on a computer that will not sleep during the window. Do not promise a timed payout to another person. The timelock is a safety limit, not a guarantee that the swap completes in the first few minutes.

Keep the wallet and server software on the current release. The <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-wallet-built-in-swap.md">Axe Wallet built-in swap guide</a> explains the contract and the non-custodial model.

## FAQ

### How many confirmations does an AXE/BTC swap need?

It needs 6 confirmations on AXE and 3 on BTC. The initiator timelock is 24 hours and the participant timelock is 12 hours.

### How many confirmations does an AXE/USDT swap need?

It needs 6 confirmations on AXE and 12 on USDT. The initiator timelock is 12 hours and the participant timelock is 6 hours.

### What happens if the counterparty disappears?

The swap aborts before funds lock if the counterparty never signs. If a lock confirmed, the timelock opens the refund path after the window.

<!-- ARTICLE-BODY-END -->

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


## Related guides

- [swap Axe to BTC in Axe Wallet](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-wallet-swap-btc.md)
- [swap Axe to USDT in Axe Wallet](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-wallet-swap-usdt.md)
- [fix a failed or pending Axe swap](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-failed-pending.md)
- [download the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
