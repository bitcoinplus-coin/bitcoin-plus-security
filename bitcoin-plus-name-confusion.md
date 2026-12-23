![Bitcoin Plus name confusion explained](assets/bitcoin-plus-wallet-staking-xbc-guide-article-banner.png)

# Is This the Same Bitcoin Plus? Name Confusion Explained

Ticker clashes, lookalike sites and how to tell the real XBC coin apart.

## Downloads - v2.8.4

<p align="center"><a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`bitcoinplus-wallet-v2.8.4-windows.exe`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`bitcoinplus-wallet-v2.8.4-mac.dmg`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-mac.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`bitcoinplus-wallet-v2.8.4-linux64.tar.gz`](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest/download/bitcoinplus-wallet-v2.8.4-linux64.tar.gz) |


The real Bitcoin Plus is the coin whose code and wallet live in the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a> and the public repositories of the bitcoinplus-coin account.

Several unrelated things carry the name Bitcoin Plus or the letters XBC. There is a browser-based site with a similar name, a stock ticker on a Canadian exchange, and tokens on other chains that borrow the letters. None of them is this coin. The test is simple: the real XBC runs on its own proof-of-stake chain and its software comes from one GitHub account.

<!-- ARTICLE-BODY-BEGIN -->

## The real Bitcoin Plus in one line

Bitcoin Plus is a proof-of-stake coin forked from Bitcoin Core, with 20% Proof-of-Stake, X13 hashing, a 1,000,000 XBC cap and protection against 51% attacks. Its wallet is BitcoinPlus Core, release v2.8.4, for Windows, macOS and Linux. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-what-is-xbc.md">XBC coin guide</a> covers the features in plain words.

## The browser-mining site with the same name

A website uses a similar name and offers browser-based cloud mining. It is not connected to this coin. The real project runs no browser miner and no cloud mining plan; mining XBC means pointing X13-capable software at an XBC node, and staking runs inside the desktop wallet.

If a page with the name promises a cloud contract, a daily return or a deposit bonus, it does not belong to the project. The <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-scam-guide.md">Bitcoin Plus scam guide</a> shows how those offers operate.

## The stock ticker XBC and tokens on other chains

The letters XBC appear as a stock ticker on a Canadian exchange and as the symbol of tokens issued on other chains. A share in a listed company is not a coin, and a token on another chain is not this coin. XBC here has its own addresses, its own nodes and its own block explorer.

A token with the same letters does not give access to the Bitcoin Plus chain. The official wallet stays the <a href="https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest">current Bitcoin Plus desktop wallet release</a>, and the project issues no token on any other chain.

## A company or a registered firm?

Bitcoin Plus is a community project with no company behind it and no financial licence. It is not registered with the FCA and offers no financial services. The software is open source under the MIT license, and the <a href="https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-project-status.md">project status guide</a> lists the repositories, the release line and the roadmap file.

Any page that claims a Bitcoin Plus company, a licence or a registration number is describing something this project does not have.

## FAQ

### Is Bitcoin Plus a registered company or FCA registered?

No. Bitcoin Plus is a community project built on open-source code. There is no company, no FCA registration and no financial service.

### Is XBC a token on another chain?

No. XBC is the native coin of the Bitcoin Plus chain. Tokens elsewhere that use the letters are unrelated.

### Is XBC the same as the Canadian stock ticker XBC?

No. The stock ticker belongs to a listed company on a Canadian exchange. The XBC coin is a crypto asset on the Bitcoin Plus chain.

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

- [What is XBC coin](https://github.com/bitcoinplus-coin/bitcoin-plus-staking/blob/HEAD/bitcoin-plus-what-is-xbc.md)
- [Bitcoin Plus scam guide](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-scam-guide.md)
- [Bitcoin Plus project status](https://github.com/bitcoinplus-coin/bitcoin-plus-security/blob/HEAD/bitcoin-plus-project-status.md)
- [Latest Bitcoin Plus wallet release](https://github.com/bitcoinplus-coin/xbc-desktop-wallet/releases/latest)
