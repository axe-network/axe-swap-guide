![Axe Wallet USDT swap guide](assets/axe-swap-guide-article-banner.png)

# How to Swap Axe to USDT in Axe Wallet

Choose the USDT network, check the quote, and follow the swap tracker.

## Downloads - v1.7.0.1

<p align="center"><a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`axe-core-wallet-v1.7.0.1-win-setup.exe`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-win-setup.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`axe-core-wallet-v1.7.0.1-macos.dmg`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`axe-core-wallet-v1.7.0.1-linux.zip`](https://github.com/axe-network/axe-core-wallet/releases/latest/download/axe-core-wallet-v1.7.0.1-linux.zip) |


Use the current release from the <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">official Axe Wallet release page</a> for the USDT swap flow.

Open the Swap screen and choose AXE to USDT. Pick ERC-20 or TRC-20 before you confirm, check the fee estimate and minimum received, and sign. The pair needs 6 AXE confirmations and 12 USDT confirmations, with a 12-hour initiator timelock and a 6-hour participant timelock.

<!-- ARTICLE-BODY-BEGIN -->

## Pick the USDT network before you quote

USDT exists on several networks, and Axe Wallet supports ERC-20 and TRC-20. Choose the network that matches the wallet or address you will use for the received USDT. ERC-20 and TRC-20 are different networks, so a USDT amount on one cannot be sent to the other by mistake without loss.

Read <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-wallet-built-in-swap.md">how the Axe Wallet built-in swap works</a> to see how the HTLC contract locks both sides. The quote changes with the network and the peer-to-peer market, so pick the network first and then read the quote.

## Check the confirmation screen

The confirmation screen shows the locked quote rate, estimated network fees, the guaranteed minimum received, and the net payout. The wallet service fee is 0%, but you pay the AXE and USDT network fees for the lock and claim transactions. Read each fee line before you sign.

The USDT network fee is shown separately from the AXE fee. Keep the amounts in your own notes so you can compare them after the swap. The <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-fees.md">Axe Wallet swap fees guide</a> explains why a low service fee does not mean a zero network cost.

## Wait for AXE and USDT confirmations

Sign the swap with your wallet password. AXE/USDT needs 6 confirmations on AXE (about 15 minutes) and 12 on USDT (about 3 to 15 minutes). The initiator timelock is 12 hours and the participant timelock is 6 hours. The pending tracker shows the block counts and the countdown.

Keep the app open while the swap runs. Do not start a second swap with the same funds. The <a href="https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-timelock-confirmations.md">Axe swap timelock guide</a> explains how the two timelocks protect the swap and what happens at the end of the window.

## Handle a slow or pending USDT swap

A slow USDT network can make the tracker sit on the USDT confirmation count. Wait for the count to increase before you treat the swap as failed. If the counterparty does not sign, the swap aborts before funds lock. If a side has locked and the other side stalls, the timelock is the path out.

Do not reuse the same USDT address for a different network. Check the network name on the confirmation screen and in your receiving wallet. A transfer on the wrong network may be unrecoverable, and the project cannot reverse a confirmed transfer.

## Keep records and check the app version

Save the transaction IDs and the network name with your records. If you need help, share the public transaction IDs, not the seed phrase or private key. The <a href="https://github.com/axe-network/axe-core-wallet/releases/latest">download the latest Axe Wallet release</a> page is the source when you update.

Swaps are available worldwide as open-source peer-to-peer software. A swap is a technical tool, not investment advice, and the value of AXE or USDT can change while the swap runs.

## FAQ

### Which USDT network should I choose?

Choose the network your receiving wallet supports, ERC-20 or TRC-20. Check the network name before you confirm the swap.

### How many confirmations does the USDT swap need?

The pair needs 6 confirmations on AXE and 12 on USDT. The tracker shows both counts while the swap is pending.

### Can I send USDT on ERC-20 to a TRC-20 address?

No. The networks are separate. Use the same network on both sides of the swap and in the receiving wallet.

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
- [Axe swap timelocks and confirmations](https://github.com/axe-network/axe-swap-guide/blob/HEAD/axe-swap-timelock-confirmations.md)
- [download the current Axe Wallet release](https://github.com/axe-network/axe-core-wallet/releases/latest)
