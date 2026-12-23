![Axe Wallet swap fees guide](assets/axe-swap-guide-article-banner.png)

# Axe Wallet Swap Fees Explained

Zero service fee, network fees on each chain, and what you see before signing.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Check the current release from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> for the fee display before signing.

Axe Wallet charges 0% protocol and wallet service fee for a swap. You pay the standard on-chain network fees for the HTLC lock and claim transactions on AXE and on BTC or USDT. The confirmation screen shows estimated fees and the net payout before you sign.

<!-- ARTICLE-BODY-BEGIN -->

## What the swap fee actually covers

A swap locks coins in an on-chain HTLC contract on each side and then claims them. Each of those transactions needs a network fee paid to miners or validators. Axe Wallet does not add a service percentage on top. The 0% service fee means the protocol and wallet do not take a cut of the swap amount.

The network fee is not the same as slippage. Slippage is the difference between the quote and the settled price, while the fee is the cost of the transactions. The <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-slippage.md">Axe Wallet swap slippage guide</a> explains the price side.

## Network fees on the AXE side

The AXE network charges its normal fee for the lock and claim transactions. The confirmation screen shows the AXE fee estimate before you sign. The fee can change with network activity, so the estimate is a live figure, not a fixed table.

Keep a small AXE balance for fees if you plan several swaps. A swap needs enough AXE to cover the lock and claim costs in addition to the amount you want to exchange. The wallet shows the fee total so you can check it before you press confirm.

## Network fees on the BTC or USDT side

For AXE/BTC, the BTC network charges the normal fee for its side of the HTLC. For AXE/USDT, the USDT network charges gas or bandwidth on ERC-20 or TRC-20. The USDT network choice changes the fee line, so check the network on the confirmation screen. The <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-wallet-swap-btc.md">Axe Wallet BTC swap steps</a> show where the BTC fee appears.

A low service fee does not mean a free swap. Read the network fee line on both chains and compare the net payout with the amount you expected. Do not sign a swap when the fee total is outside your plan.

## Read the fee total before you sign

The confirmation screen lists the locked quote, estimated network fees, guaranteed minimum received, and net payout. Read each line: the quote and minimum show the price outcome, and the fees show the transaction cost. The net payout is the amount after fees.

The wallet service fee line reads 0%. If you see an unexpected fee, stop and check the network and the release version. The <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page is the source if you need to update and read the screen again.

## What happens to fees when a swap fails

A swap aborts before funds lock if the counterparty does not sign, so no lock transaction is broadcast. If one side locked and the timelock returns the funds, the lock and claim transactions may already have paid network fees. Read the pending tracker and the transaction list before you retry.

The <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-failed-pending.md">Axe Wallet failed or pending swap guide</a> explains the next steps and how to keep records. Do not start a second swap while the first still has funds locked.

## FAQ

### Does Axe Wallet charge a percentage on swaps?

No. The protocol and wallet service fee is 0%. You pay only the standard network fees on each chain.

### Why is the fee different for AXE/BTC and AXE/USDT?

The BTC and USDT networks have different fee markets and transaction types. The confirmation screen shows the estimate for the pair you choose.

### Are network fees refunded if a swap fails?

Fees already paid to the network for broadcast transactions are not refunded. If the swap aborts before funds lock, no lock fee is spent.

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

- [understand crypto swap slippage](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-slippage.md)
- [swap Axe to BTC in Axe Wallet](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-wallet-swap-btc.md)
- [handle a failed or pending Axe swap](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-failed-pending.md)
- [download the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
