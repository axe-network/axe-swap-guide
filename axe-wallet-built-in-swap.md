![Axe Wallet built-in swap guide](assets/axe-swap-guide-article-banner.png)

# How the Axe Wallet Built-In Swap Works

A peer-to-peer atomic swap for BTC and USDT inside the desktop wallet.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Get the current release and open the Swap screen from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a>.

The built-in swap is a native peer-to-peer atomic swap inside Axe Wallet. It uses an on-chain HTLC contract, so the wallet never holds your funds, and there is no third-party exchange account. You can swap AXE against BTC or USDT with a quoted rate, a minimum received amount, and a visible timelock.

<!-- ARTICLE-BODY-BEGIN -->

## What happens during a peer-to-peer swap

A swap exchanges AXE for BTC or USDT without sending your coins to a company. The wallet locks your side in an HTLC contract and the counterparty locks theirs. When both sides satisfy the contract, the swap completes on-chain. If the counterparty does not sign in time, the swap aborts before funds lock or the timelock returns them.

The wallet stays non-custodial at every step. Your keys remain on your device, and the software does not hold a balance for you. Read <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-wallet-swap-btc.md">swap Axe to BTC in Axe Wallet</a> for the step order on that pair.

## Pairs, confirmations, and timelocks

The wallet supports AXE/BTC and AXE/USDT on ERC-20 or TRC-20. AXE/BTC needs 6 confirmations on AXE (about 15 minutes) and 3 on BTC (about 30 minutes). The initiator timelock is 24 hours and the participant timelock is 12 hours on that pair.

AXE/USDT needs 6 confirmations on AXE and 12 on USDT (about 3 to 15 minutes). The initiator timelock is 12 hours and the participant timelock is 6 hours. The timelock is the safety window for the swap; the wallet shows a countdown while the swap is pending. Read <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-wallet-swap-usdt.md">swap Axe to USDT in Axe Wallet</a> for the network choice.

## Fees and the confirmation screen

The protocol and wallet service fee is 0%. You pay standard on-chain network fees for the locking and claiming transactions on each chain. The confirmation screen shows the locked quote rate, estimated network fees, the guaranteed minimum received, and the net payout before you sign.

Read that screen before you press confirm. The quoted rate can differ from the final amount when the market moves, which is slippage. The <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-slippage.md">Axe Wallet crypto swap slippage guide</a> explains the difference between price slippage and network fees.

## When a swap stops before funds are locked

If the counterparty does not sign, the swap aborts automatically before any funds are locked. If one side has locked and the other side stalls, the timelock is the path out. Keep the app open while a swap is pending so the tracker can show confirmations and the countdown.

Do not start a second swap with the same funds while the first is pending. Wait for the tracker to reach a final state. The wallet shows confirmation counts and remaining timelock time, so you can tell a slow swap from a failed one.

## Where swaps are available and what they are not

The wallet is open-source peer-to-peer software with no geographic IP blocking. It is a technical tool, not a brokerage or financial advice. A swap is irreversible once it confirms, and the coins can change value while the swap runs. Read the risk notice and check the quote before you sign.

The swap is one feature of the desktop app. The <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-fees.md">Axe Wallet swap fees guide</a> covers the fee lines.

The <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page is the source when you update the app.

## FAQ

### Does Axe Wallet hold my coins during a swap?

No. The funds stay in an on-chain HTLC contract controlled by your keys until the swap completes or the timelock refunds them.

### What pairs can I swap?

The wallet supports AXE/BTC and AXE/USDT, with ERC-20 and TRC-20 networks for USDT.

### Can I cancel a swap after I confirm?

No. The swap runs on-chain. If the counterparty does not complete, the timelock returns the locked funds, but a confirmed transfer cannot be reversed.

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
- [understand crypto swap slippage](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-slippage.md)
- [download the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
