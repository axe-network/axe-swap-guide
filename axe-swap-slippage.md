![Axe Wallet swap slippage guide](assets/axe-swap-guide-article-banner.png)

# Axe Wallet Crypto Swap Slippage Explained

Why the final swap amount differs from the quote, and how to limit the gap.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Use the current release from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> to see the locked quote and minimum received.

Slippage is the gap between the price you see in a quote and the price you get when the swap settles. Axe Wallet shows the locked quote and a guaranteed minimum received on the confirmation screen. Network fees are separate from slippage, and the timelock protects the swap while it waits for confirmations.

<!-- ARTICLE-BODY-BEGIN -->

## What slippage means in a swap quote

A swap quote is a snapshot of the peer-to-peer rate at the moment you ask for it. Between the quote and the on-chain settlement, other trades and the counterparty quote can change the effective price. Slippage is the difference between the quoted amount and the amount you receive.

Axe Wallet locks the quote rate and shows a guaranteed minimum received before you sign. The minimum is the floor for the swap; the confirmation screen shows both values. Read the <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-wallet-built-in-swap.md">Axe Wallet built-in swap guide</a> to see where the quote appears in the flow.

## Why the final amount can move

The peer-to-peer swap network uses liquidity makers who broadcast order quotes. The best quote can change as orders fill or cancel. A large swap can move the effective price more than a small swap because the available liquidity at one rate is finite. Market moves on the AXE, BTC, or USDT side also change the rate while confirmations run.

Axe Wallet keeps the swap non-custodial and executes the HTLC contract only if the conditions are met. If the counterparty does not sign, the swap aborts before funds lock. The <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page is the source when you want the current screen behaviour.

## How Axe Wallet limits the surprise

The confirmation screen shows the locked quote, estimated network fees, guaranteed minimum received, and the net payout. The minimum received is the amount you can rely on for the signed swap. The pending tracker shows confirmation counts and the remaining timelock so you can see where the swap sits.

Read the minimum received before you sign. If the minimum is too low for your plan, do not sign; wait for a new quote or reduce the amount. Do not treat a quote as a guaranteed future price.

## Keep slippage separate from network fees

Slippage is the price difference. Network fees are the miner or gas costs for the HTLC lock and claim transactions on AXE and on BTC or USDT. The wallet service fee is 0%, but the network fees still reduce the net payout. The confirmation screen lists fees and minimum received as separate lines.

If a swap result is lower than you expected, compare the quote, the minimum received, and the fee lines. The <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-fees.md">Axe Wallet swap fees guide</a> explains each fee.

The <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-safety-checklist.md">Axe Wallet swap safety checklist</a> gives the pre-swap checks before a large trade.

## Plan around a large swap

For a large swap, read the quote and minimum received with care and confirm the network fees on both chains. A swap cannot be reversed after it confirms, and the coins can change value while it runs. Split a very large amount only if you understand each swap runs as a separate contract with its own fees and timelocks.

Do not use borrowed funds or money you cannot leave locked for the timelock window. The swap is a technical tool, not investment advice. If the quote moves outside your limit, wait and request a new one.

## FAQ

### Is slippage the same as the swap fee?

No. Slippage is the difference between the quote and the settled price. The fee is the network cost for the on-chain transactions.

### Does Axe Wallet charge a service fee on a swap?

The protocol and wallet service fee is 0%. You still pay the standard miner or gas fees on each network.

### Can I set my own maximum slippage?

The swap screen shows a guaranteed minimum received before you sign. Check that minimum and do not sign if it is outside your plan.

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
- [understand Axe Wallet swap fees](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-fees.md)
- [review the Axe Wallet swap safety checklist](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-safety-checklist.md)
- [download the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
