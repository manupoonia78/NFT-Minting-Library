<!-- README crafted with an animated SVG kit: pure SVG + CSS, no JavaScript, so it renders on GitHub. -->
<div align="center">

<a href="https://manupoonia78.github.io/#NFT-Minting-Library"><img src=".github/assets/banner.svg" width="100%" alt="NFT Minting Library: Image → IPFS → ERC-721. Mint NFTs with one script."></a>

<br>

  <a href="#-quick-start"><img src=".github/assets/btn-start.svg" height="48" alt="Mint your first NFT"></a>
  <a href="#-how-it-works"><img src=".github/assets/btn-how.svg" height="48" alt="How it works"></a>

<br><br>

<img src="https://img.shields.io/github/languages/top/manupoonia78/NFT-Minting-Library?style=flat-square&color=8B5CF6&labelColor=0B1118" alt="Top language">
<img src="https://img.shields.io/github/last-commit/manupoonia78/NFT-Minting-Library?style=flat-square&color=8B5CF6&labelColor=0B1118" alt="Last commit">
<img src="https://img.shields.io/github/stars/manupoonia78/NFT-Minting-Library?style=flat-square&color=8B5CF6&labelColor=0B1118" alt="Stars">
<img src="https://img.shields.io/github/license/manupoonia78/NFT-Minting-Library?style=flat-square&color=8B5CF6&labelColor=0B1118" alt="License">

</div>

<h3 align="center">Drop an image in a folder. Run one script. Get an ERC-721 token on chain, viewable on OpenSea.</h3>

## 🧭 How it works

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0B1118','primaryTextColor':'#F0F6FC','primaryBorderColor':'#8B5CF6','secondaryColor':'#111A24','tertiaryColor':'#0B1118','lineColor':'#60A5FA','textColor':'#8B949E','fontFamily':'ui-monospace,SFMono-Regular,Menlo,monospace','fontSize':'14px','clusterBkg':'#0B111800','clusterBorder':'#8B5CF6','edgeLabelBackground':'#0B1118'}}}%%
flowchart LR
  I["🖼️ Image in assets/"] --> P["Pin to IPFS<br/>via Pinata"]
  P --> M["Build metadata JSON<br/>name · description · image CID"]
  M --> P2["Pin metadata<br/>to IPFS"]
  P2 --> T["claimItem(tokenURI)<br/>ArtCollectible.sol"]
  T --> O["🌊 Token on OpenSea"]
```

- **Contract:** `ArtCollectible.sol`, an OpenZeppelin ERC-721 (`ARTC`). `claimItem(tokenURI)` safe-mints the next auto-incremented token ID to the caller; only the owner can change the base URI.
- **Tooling:** Truffle compiles and migrates; `HDWalletProvider` signs with your wallet mnemonic.
- **Storage:** images and metadata live on IPFS through Pinata, so the token points at content-addressed files.

> [!NOTE]
> The original deployments used the Rinkeby testnet, which has since been shut down. Point `truffle-config.js` at a current testnet such as Sepolia to try it today.

## 🚀 Quick start

```bash
git clone https://github.com/manupoonia78/NFT-Minting-Library.git && cd NFT-Minting-Library
npm install
```

1. Put the image you want to mint in `assets/` and set `filePath` to it.
2. Create a [Pinata](https://www.pinata.cloud/) API key, then add the key, secret and your wallet `MNEMONIC` to `.env`.
3. Run Ganache (UI or `ganache-cli`) for a local chain, or configure a testnet RPC.
4. Deploy and mint:

```bash
truffle migrate
node scripts/runScript
```

<details>
<summary><b>🗂️ What's inside</b></summary>
<br>

| Path | Role |
|---|---|
| `contracts/ArtCollectible.sol` | ERC-721 contract |
| `migrations/` | Truffle deploy scripts |
| `scripts/pinFileToIPFS.js`, `scripts/ipfsHelper.js` | Pinata uploads for the image and metadata |
| `data/metadata.json` | Metadata template |
| `build/contracts/` | Compiled ABIs |

</details>

**License:** [MIT](LICENSE).

---

<div align="center">

<a href="https://manupoonia78.github.io/"><img src=".github/assets/btn-portfolio.svg" height="48" alt="Interactive portfolio"></a>
<a href="https://github.com/manupoonia78"><img src=".github/assets/btn-more.svg" height="48" alt="More projects"></a>

<sub>Made by <a href="https://github.com/manupoonia78">Manu</a>. Explore every project in the <a href="https://manupoonia78.github.io/">interactive portfolio</a>.</sub>

</div>
