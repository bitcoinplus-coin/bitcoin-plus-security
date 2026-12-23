![Bitcoin Plus XBC tax records UK](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Bitcoin Plus XBC Tax Records: What UK Reporting Rules Mean

CARF, exchange reporting and the records a self-custody holder keeps.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


The records for tax start in the history list of the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a>, where every transaction carries a date and an id.

HMRC receives crypto data from reporting exchanges under the CARF framework, and UK holders report taxable events in their returns. XBC in a self-custody desktop wallet stays under your control, so your own records are the evidence. Export the wallet history, record pound values on the day of each event and keep the files together. Check HMRC guidance and a qualified adviser for your own position; this page gives no tax advice.

<!-- ARTICLE-BODY-BEGIN -->

## What the reporting framework means for a holder

The Crypto-Asset Reporting Framework (CARF) obliges reporting platforms, such as exchanges, to collect and pass crypto data to tax authorities. The UK has committed to the framework, and HMRC guidance describes what is reported and from when.

A self-custody wallet like BitcoinPlus Core is not a reporting platform. No exchange holds the keys and no exchange reports your XBC balance. The duty to record activity and to report taxable events stays with you.

## Do you have to declare crypto to HMRC?

Whether a holding must be declared depends on the events that touched it. Buying and holding is not a disposal on its own, while selling, swapping, spending and receiving staking rewards are events. The history list of the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> shows each event with a date. HMRC guidance explains the rules and when a Self Assessment return is required; a qualified adviser applies them to your facts.

## What a complete record holds

- Every incoming and outgoing transaction with its date and transaction id.
- The pound value of each reward and each disposal on its date.
- The purchase cost and fees of every batch of coins you hold.
- The source used for each price.
- The wallet history export as a CSV file.

The wallet produces the export from the history list in one step. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-uk-tax-staking.md">staking rewards guide for UK holders</a> lists the reward fields.

The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-uk-tax-swap.md">swap and disposal guide</a> lists the fields for sales and exchanges.

## Common questions from UK holders

- "Do I pay tax if I sell crypto?" A sale is a disposal, and HMRC guidance sets out how the gain is worked out and when it is reported.
- "When do UK exchanges report crypto data to HMRC?" Under CARF, reporting platforms pass the data by the deadlines set in the framework and in HMRC guidance.
- "Does CARF cover my XBC wallet?" CARF applies to reporting platforms, not to a self-custody wallet. Your own records cover the wallet.

## Keep the file current

Export the history after every reward or disposal and store the CSV with the rest of your records. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-balance.md">balance and history guide</a> shows the export step and how the confirmation counts read.

## FAQ

### Do you have to declare Bitcoin to HMRC?

Declare the events that HMRC guidance says are taxable, such as sales, swaps, spends and staking rewards, using the return your situation requires.

### What is CARF and does it apply to self-custody XBC?

CARF is the framework under which reporting platforms pass crypto data to tax authorities. A self-custody XBC wallet is not a reporting platform, so your own records are the evidence.

### How long do I keep crypto records?

Keep them for at least the period HMRC guidance sets for the return they support, and longer when a disposal can be assessed later.

<!-- ARTICLE-BODY-END -->

## How to install Bitcoin Plus

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe">bitcoinplus-wallet-v2.8.4-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `5c723d8ff9c1eb8defbc43c3e1737184decc5ac233253306ae3d2fa89f0d21c1`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg">bitcoinplus-wallet-v2.8.4-mac.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `5667329569d553466ad7f2631e92ab213b8aa9d7d1e53cf8da0fc9b43e6fda31`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.tar.gz https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz && tar -xf app.tar.gz && chmod +x bitcoinplus-wallet && ./bitcoinplus-wallet
```

Manual install:
1. Download <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz">bitcoinplus-wallet-v2.8.4-linux64.tar.gz</a>.
2. Extract the archive.
3. Run `bitcoinplus-wallet`.

Check the download: run the command below and compare the result with `31a6cdf880748d8a524245f2e7033d3f15787593ecb362c9a1aa352bff9f2e88`.

```bash
sha256sum app.tar.gz
```


## Related guides

- [UK tax guide for XBC staking rewards](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-uk-tax-staking.md)
- [Bitcoin Plus swaps and disposals](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-uk-tax-swap.md)
- [Bitcoin Plus wallet balance and history](https://github.com/bitcoinplus-coin/bitcoin-plus-wallet/blob/HEAD/bitcoin-plus-wallet-balance.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
