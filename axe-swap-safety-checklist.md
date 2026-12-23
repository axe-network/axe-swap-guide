![Axe Wallet swap safety checklist](assets/axe-swap-guide-article-banner.png)

# Axe Wallet Swap Safety Checklist

Verify the app, read the quote, check the fees, and know the exit path.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Download only the current release from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> before a swap.

Run a swap only from the verified current release. Check the network, the minimum received, the fee total, and the timelock before you sign. Keep the app open while the swap runs, and know that a confirmed swap cannot be reversed.

<!-- ARTICLE-BODY-BEGIN -->

## Verify the app and the network before the swap

Start from the official release page and compare the file name and SHA-256 value before you install or update. Do not run a swap from a copy of the app sent in a chat or from a download page that asks for a seed phrase. A fake wallet can show a normal swap screen and send your coins elsewhere.

Confirm the network for USDT: ERC-20 and TRC-20 are separate. The network name must match the receiving wallet. The <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-wallet-built-in-swap.md">Axe Wallet built-in swap guide</a> explains the non-custodial contract and the two supported pairs.

## Check the quote, minimum, and fees

Read the confirmation screen before you sign. The screen shows the locked quote rate, estimated network fees, guaranteed minimum received, and net payout. The wallet service fee is 0%, but the AXE and BTC or USDT networks still charge their normal transaction fees. Compare the minimum received with the amount you planned to receive.

Do not sign when the minimum is outside your plan or the fee total is unclear. The <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-slippage.md">Axe Wallet swap slippage guide</a> explains why the final amount can differ from the quote.

The <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-fees.md">Axe Wallet swap fees guide</a> explains each fee line on both chains before you sign the swap.

## Keep the swap window in view

Know the confirmation counts and timelock for the pair before you start. AXE/BTC needs 6 AXE and 3 BTC confirmations with a 24-hour initiator timelock. AXE/USDT needs 6 AXE and 12 USDT confirmations with a 12-hour initiator timelock. Leave the app open on a computer that will not sleep.

Do not start a second swap with the same funds while the first is pending. The tracker shows the confirmation counts and the countdown. A slow block is not a reason to retry with the same coins.

## Know the first step when a swap fails

If the swap aborts before funds lock, the coins stay in your wallet. If a side locked and the other side stalls, wait for the timelock and check the tracker. Keep the transaction IDs and the time you started. Do not send a manual payment to a counterparty address outside the app.

Read the <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-failed-pending.md">Axe Wallet failed or pending swap guide</a> before a retry. A second swap needs a new quote and a new fee check, not a copy of the old transaction.

## Keep records and protect your keys

Save the transaction IDs, network, quote, minimum received, and fees. If you need help, share public transaction IDs only. The project and its community will never ask for a seed phrase or private key to fix a swap. A confirmed transfer is irreversible, so the review before signing is the main protection.

Use the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page for updates. Swaps are a technical tool, not investment advice, and the value of the assets can change while the swap runs.

## FAQ

### Should I swap while the wallet is syncing?

No. Wait for the wallet to finish syncing so it shows the correct balance and UTXO state. Then open the Swap screen and request a quote.

### Can I use a seed phrase to recover a failed swap?

No. Never share a seed phrase or private key with anyone who offers to fix a swap. The timelock and tracker are the recovery path inside the app.

### Is the fee fixed for every swap?

No. The service fee is 0%, but network fees change with chain activity. Read the estimate on the confirmation screen.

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
- [understand Axe Wallet swap fees](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-fees.md)
- [fix a failed or pending Axe swap](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-failed-pending.md)
- [download the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
