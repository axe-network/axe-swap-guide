![Axe Wallet BTC swap guide](assets/axe-swap-guide-article-banner.png)

# How to Swap Axe to BTC in Axe Wallet

Choose the BTC pair, check the quote, and track the swap to completion.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Download the current release from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> before you start a swap.

Open the Swap screen in Axe Wallet, choose the AXE to BTC pair, and enter the amount. Check the locked quote, network fees, and guaranteed minimum received on the confirmation screen. Then sign and wait for 6 AXE confirmations and 3 BTC confirmations, or the timelock returns the funds.

<!-- ARTICLE-BODY-BEGIN -->

## Open the swap screen and choose BTC

Start Axe Wallet, unlock the wallet, and open the Swap screen. Choose AXE as the asset you send and BTC as the asset you receive. Enter the amount you want to swap or the amount you want to receive. The screen shows a live peer-to-peer quote from the swap network.

The wallet is non-custodial, so the swap runs from your own keys. Read <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-wallet-built-in-swap.md">how the Axe Wallet built-in swap works</a> if this is your first swap. Do not start a swap while the wallet is still syncing or while another transaction is pending.

## Review the quote and network fees

Check the locked quote, the minimum received, and the network fee estimate for both chains. The wallet service fee is 0%, but the AXE and BTC networks charge their normal miner fees for the HTLC lock and claim transactions. The confirmation screen shows the fee totals and the net payout before you sign.

The quote is not a price promise beyond the locked rate. If the market moves, the final amount can differ within the minimum received. The <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-slippage.md">Axe Wallet swap slippage guide</a> explains why the final amount can change. Do not confirm if the minimum received is not acceptable to you.

## Send AXE and wait for confirmations

Sign the swap transaction with your wallet password. The wallet locks the AXE side in the HTLC contract. AXE/BTC needs 6 confirmations on AXE (about 15 minutes) and 3 on BTC (about 30 minutes). The initiator timelock is 24 hours and the participant timelock is 12 hours.

Keep the app open while the tracker shows block counts and the countdown. Do not close the app or start another swap with the same funds. The <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-timelock-confirmations.md">Axe swap timelock and confirmation guide</a> explains the exact timing for this pair.

## Track the swap and handle pending states

The pending tracker shows the confirmation counts on both chains and the remaining timelock. A slow block can make the swap look stuck when it is still within the window. Wait for the tracker to update before you retry. If the counterparty does not sign, the swap aborts before funds lock.

If the swap fails or stays pending past the expected window, read <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-failed-pending.md">fix a failed or pending Axe swap</a>. Do not send a second swap to the same counterparty while the first has funds locked.

## Record the swap and check the fees

Save the transaction IDs from the confirmation screen for your records. The record helps you compare the AXE lock, the BTC payout, and the network fees later. The <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-fees.md">Axe Wallet swap fees guide</a> lists which fee lines belong to which chain.

Keep the wallet on the current release. The <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page is the source for updates. A transfer on either chain is irreversible once it confirms, so check the amount and the minimum received before you sign.

## FAQ

### How long does an AXE to BTC swap take?

The confirmation wait is about 15 minutes on AXE and about 30 minutes on BTC. Network congestion can add time within the timelock window.

### What if the BTC side does not arrive?

If the counterparty does not complete, the timelock returns the locked AXE. Keep the app open and check the tracker before you take any other action.

### Can I swap BTC to AXE the same way?

The swap screen supports both directions. Choose BTC as the send asset and AXE as the receive asset and follow the same confirmation checks.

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

- [how the Axe Wallet built-in swap works](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-wallet-built-in-swap.md)
- [Axe swap timelocks and confirmations](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-timelock-confirmations.md)
- [fix a failed or pending Axe swap](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-failed-pending.md)
- [download the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
