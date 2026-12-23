![Axe Wallet failed or pending swap guide](assets/axe-swap-guide-article-banner.png)

# Axe Wallet Swap Failed or Pending: What to Do

Read the tracker, wait out the timelock, check the fees, and retry safely.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Confirm the current release from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> before you retry a swap.

A pending swap usually means the tracker is still waiting for confirmations or the timelock window. A failed swap that aborted before funds locked is safe to review and retry. Check the confirmation counts and the lock transactions before you start another swap with the same funds.

<!-- ARTICLE-BODY-BEGIN -->

## Read the swap status before you act

Open the swap tracker in Axe Wallet and read the state of each side. The tracker shows confirmation counts and the remaining timelock countdown. A swap that is still inside the window is pending, not lost. A swap that aborted before funds lock never spent the coins.

Write down the transaction IDs and the time you started the swap. Do not start a second swap with the same funds while the first still has a lock. The <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-timelock-confirmations.md">Axe swap timelock guide</a> explains the expected window for each pair.

## Count the confirmations against the timelock

For AXE/BTC, the pair needs 6 AXE confirmations and 3 BTC confirmations, with a 24-hour initiator timelock and a 12-hour participant timelock. For AXE/USDT, it needs 6 AXE confirmations and 12 USDT confirmations, with a 12-hour initiator timelock and a 6-hour participant timelock. A slow block can make the tracker sit still for a while.

Compare the elapsed time with the timelock before you worry. If the window has passed and one side still has a lock, wait for the tracker to update or check the lock transaction on the network. The wallet will show the final state when the contract resolves.

## Check the fee and lock transactions

Look at the lock and claim transactions for the swap. Network fees may already be spent on a transaction that broadcast, even if the swap did not complete. The 0% service fee does not cover chain fees. The <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-fees.md">Axe Wallet swap fees guide</a> explains which fee lines belong to which chain.

If the swap aborted before funds locked, no lock transaction was broadcast and the coins stay in your wallet. If one side locked and the timelock returned the funds, the lock fee may still be spent. Keep the transaction IDs for your records.

## Prepare a safe retry

Wait until the first swap reaches a final state, then open the Swap screen and request a new quote. Confirm the network, the minimum received, and the fee total before you sign. Do not reuse a pending transaction or send a manual payment to a counterparty address.

The <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-safety-checklist.md">Axe Wallet swap safety checklist</a> lists the checks before a second attempt. A swap is irreversible once it confirms, so the retry needs the same care as the first one.

## Know what support can and cannot do

Support can read public transaction IDs and help you understand the tracker. Support cannot cancel a confirmed transfer, recover coins from a wrong address, or ask for your seed phrase. Never send a seed phrase or private key to anyone who offers help.

Keep the app on the current release. The <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page is the source for updates. If the app itself closes during a swap, reopen it and let the tracker reload before you take action.

## FAQ

### Can I cancel a pending swap?

A swap that is still inside the timelock resolves at the end of the window. You cannot cancel a confirmed transaction, but the timelock returns locked funds if the other side does not complete.

### Did I lose my coins when a swap failed?

If the swap aborted before funds locked, the coins never left your wallet. If a lock transaction confirmed, check the tracker for the refund state after the timelock.

### Should I start another swap right away?

No. Wait until the first swap reaches a final state and the funds are unlocked. Then request a new quote and check the fees again.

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

- [understand Axe Wallet swap fees](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-fees.md)
- [Axe swap timelocks and confirmations](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-timelock-confirmations.md)
- [review the Axe Wallet swap safety checklist](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-safety-checklist.md)
- [download the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
