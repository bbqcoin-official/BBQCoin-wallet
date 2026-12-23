![BBQCoin Wallet desktop app](assets/bbqcoin-wallet-desktop-app-banner.png)

# BBQCoin Wallet: the desktop wallet for the BBQCoin (BQC) network

Hold BQC on Windows, macOS or Linux and swap between BQC, BTC and USDT in one window.

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |

## SHA-256 checksums
<!-- SHA256-BEGIN -->
| File | SHA-256 |
| --- | --- |
| [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) | `5758493de86c7f2abdb1741cccd2b917093228fd920400e69be045b596983b55` |
| [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) | `0089b8a1bf14832963c4c376e8ebdf1e3cd22e7d10a4090bab223f936240e739` |
| [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) | `7731d091b8bcad6943ccc02ffb4a82fe2d8d1676ab5460991dfebc932a18a742` |
<!-- SHA256-END -->


> Non-custodial by design: your keys and your 12-word recovery phrase stay on your own computer.

## What the BBQCoin desktop wallet does

BBQCoin Wallet is the desktop application for BBQCoin (BQC), the open-source Scrypt proof-of-work coin announced in July 2012. It runs on 64-bit Windows, macOS and Linux, and it is a desktop product only, so there is no phone build to install. The first window asks one simple question: create a new wallet or restore an existing one.

The wallet is non-custodial. It creates your keys on your computer, keeps them in a wallet file protected by a local password, and shows a 12-word recovery phrase once, for you to write on paper. No account is opened on a server and no company holds a copy of the phrase. The source code is public on the bbqcoin-official GitHub account, and every release lists a SHA-256 value for each installer so you can check the file before you open it.

Next to holding BQC, the wallet includes a built-in swap with four pairs: BQC to BTC, BTC to BQC, BQC to USDT and USDT to BQC. USDT is supported on Ethereum (ERC-20) and Tron (TRC-20). The swap fee is 0.5% plus the network fee, the limits are 0.0005 to 2.0 BTC and 20 to 50,000 USDT, and you choose between a floating rate that refreshes every 30 seconds and a fixed rate that holds for 15 minutes. The swap is a conversion screen inside the wallet, not a trading platform, and it is offered outside a short list of restricted countries.

The first launch loads block headers for about two to four minutes on a normal broadband connection. After that, your balance, transaction history and swap orders appear in the same window, and the header cache stays on disk for later starts.

## Everyday tasks, with the guide for each one.

- **Download and install the wallet.** The download guide lists the three installer files and shows how to match each one to your system, then sends you to the platform steps for Windows, macOS or Linux.
- **Set up a wallet for the first time.** Follow the guide to create a new wallet, write down the 12 words in order and test the backup before you add BQC.
- **Move a wallet to another computer.** The restore guide explains how to enter the recovery words, set a fresh local password and check the addresses after the sync.
- **Swap BQC for BTC or USDT.** The swap guide walks through the country check, the pair and amount fields, the confirm screen and every order status from Awaiting Deposit to Completed.
- **Update to a new version.** The update guide shows how to verify the new installer, install it over the old copy and read the release notes for changes.
- **Read the chain yourself.** The block explorer guide shows where to find a transaction ID and how to read confirmations, block height and amount on the public explorer.

## Fixes for the problems people hit first

The first fix for any wallet problem is the current release: open https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest and install the newest file for your system. The guides below cover the checks that come next.

| What you see | Where to start |
| --- | --- |
| The window does not open, or closes during startup | Check free disk space and the supported system, then reinstall from the current release |
| The first sync sits still or feels slow | Keep the window open and check the internet connection and the peer count |
| The balance is zero, old or different from the explorer | Let the sync finish, then compare the wallet address with the block explorer |
| A swap shows Awaiting Deposit or Confirming | Wait for the next status and do not send a second deposit |
| A swap failed or refunded | Read the refund address and the network fee line in the order details |
| Windows shows a SmartScreen prompt | Choose More info, check the file name, then run the installer |

Each row has a full article behind it in the guide repositories linked at the end of this page.

## Questions people ask

### Is BBQCoin Wallet really non-custodial?

Yes. The wallet generates and stores your keys on your computer, and the local password protects the wallet file there. Support cannot reset that password or recover the phrase, because neither leaves your machine.

### Does the wallet have a mobile app?

No. BBQCoin Wallet is built for Windows, macOS and Linux desktops. Any phone app that uses the name is not part of this project.

### Is the built-in swap available in my country?

The swap is offered outside a list of restricted countries that includes the United States, the United Kingdom, Russia, Belarus, Cuba, Iran, North Korea, Syria, and Crimea, Donetsk and Luhansk. The desktop wallet itself still holds and sends BQC anywhere.

### What happens if I forget my wallet password?

Restore the wallet with your 12-word recovery phrase and choose a new password. The phrase is the key; the password only unlocks the file on this computer.

### Does the wallet support hardware wallet signing?

No. The wallet keeps keys on your computer, and the 12-word recovery phrase is the backup. Ledger and Trezor signing are not part of this wallet.

## How to install BBQCoin

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe">BBQCoin-wallet-v0.10.4.1-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `5758493de86c7f2abdb1741cccd2b917093228fd920400e69be045b596983b55`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg">BBQCoin-wallet-v0.10.4.1-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `0089b8a1bf14832963c4c376e8ebdf1e3cd22e7d10a4090bab223f936240e739`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip && unzip -o app.zip && chmod +x bbqcoin-qt && ./bbqcoin-qt
```

Manual install:
1. Download <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip">BBQCoin-wallet-v0.10.4.1-linux.zip</a>.
2. Extract the archive.
3. Run `bbqcoin-qt`.

Check the download: run the command below and compare the result with `7731d091b8bcad6943ccc02ffb4a82fe2d8d1676ab5460991dfebc932a18a742`.

```bash
sha256sum app.zip
```


## About, source and license

BBQCoin Wallet is published by the bbqcoin-official account on GitHub, and this repository is the main home of the project. The repository README states the MIT license for BBQCoin Core. The same account publishes three developer repositories for building on the network: [rust-bbqcoincore-rpc](https://github.com/bbqcoin-official/rust-bbqcoincore-rpc), [bbqcoin-ord-utils](https://github.com/bbqcoin-official/bbqcoin-ord-utils) and [bbqcoinjs-lib](https://github.com/bbqcoin-official/bbqcoinjs-lib).

Step-by-step help lives in three guide repositories on the same account: [bbqcoin-wallet-guides](https://github.com/bbqcoin-official/bbqcoin-wallet-guides) for download, install, backup and troubleshooting; [bbqcoin-swap-guides](https://github.com/bbqcoin-official/bbqcoin-swap-guides) for the built-in swap; and [bbqcoin-security-guides](https://github.com/bbqcoin-official/bbqcoin-security-guides) for safety, reports and project history.

For news and files, use the release page at https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest. For press requests, write to press@bbqcoin.io; for support, write to support@bbqcoin.io. Support never asks for your recovery phrase, private key or password.
