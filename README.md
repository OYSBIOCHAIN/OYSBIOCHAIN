<p align="center">
  <a href="https://oys.bio"><img src="assets/oys-bio-chain-github-profile.jpg" alt="OYS BIO CHAIN: the EVM network of OYS. A block every three seconds." width="100%"></a>
</p>

<p align="center">
  <a href="https://docs.oys.bio"><img src="assets/pill-startbuilding.png" alt="Start building" height="40"></a>&nbsp;
  <a href="https://explorer.oys.bio"><img src="assets/pill-explorer.png" alt="Explorer" height="40"></a>&nbsp;
  <a href="https://wallet.oys.bio"><img src="assets/pill-wallet.png" alt="Wallet" height="40"></a>&nbsp;
  <a href="https://app.oys.bio"><img src="assets/pill-apps.png" alt="Apps" height="40"></a>&nbsp;
  <a href="https://status.oys.bio"><img src="assets/pill-status.png" alt="Status" height="40"></a>
</p>

<p align="center">
  <a href="https://github.com/OYSBIOCHAIN/OYS-BIO-CHAIN/releases/latest"><img src="https://img.shields.io/github/v/release/OYSBIOCHAIN/OYS-BIO-CHAIN?label=node&color=0c5f5a" alt="Latest node release"></a>
  <a href="https://www.npmjs.com/package/@oysbio/sdk"><img src="https://img.shields.io/npm/v/@oysbio/sdk?label=%40oysbio%2Fsdk&color=0c5f5a" alt="@oysbio/sdk on npm"></a>
  <a href="https://chromewebstore.google.com/detail/oysbio-wallet/ehlhmoebnkcbjifpooeaalihnacjoodc"><img src="https://img.shields.io/chrome-web-store/v/ehlhmoebnkcbjifpooeaalihnacjoodc?label=OysBio%20Wallet&color=0c5f5a" alt="OysBio Wallet in the Chrome Web Store"></a>
</p>

<br>

<p align="center">
  <b>OYS BIO CHAIN</b> is an EVM-compatible network sealed by a set of approved validators. Its native coin is <b>OYS</b>.<br>
  A block every three seconds, final once a quorum of validators has built on it.
</p>

<table align="center">
  <tr>
    <td align="center"><sub>CHAIN ID</sub><br><b><code>69797</code></b></td>
    <td align="center"><sub>COIN</sub><br><b>OYS</b></td>
    <td align="center"><sub>BLOCK TIME</sub><br><b>3 s</b></td>
    <td align="center"><sub>FINALITY</sub><br><b>Safe block</b></td>
    <td align="center"><sub>EVM</sub><br><b>paris · shanghai · cancun</b></td>
    <td align="center"><sub>TESTNET</sub><br><b><code>69798</code></b></td>
  </tr>
</table>

## Build on OysBio

<table>
  <tr>
    <td width="33%" valign="top">
      <a href="https://github.com/OYSBIOCHAIN/OYS-BIO-CHAIN"><img src="assets/icon-node.png" width="40" alt=""></a><br>
      <b><a href="https://github.com/OYSBIOCHAIN/OYS-BIO-CHAIN">OYS-BIO-CHAIN</a></b><br>
      <sub>Node releases, genesis, contract sources and the go-ethereum patches. Rebuild the node and compare it byte for byte.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://github.com/OYSBIOCHAIN/OYS-BIO-SDK"><img src="assets/icon-sdk.png" width="40" alt=""></a><br>
      <b><a href="https://github.com/OYSBIOCHAIN/OYS-BIO-SDK">OYS-BIO-SDK</a></b><br>
      <sub><code>@oysbio/sdk</code> for viem: chains, explorer API, Safe finality, wallet helpers and contract verification.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://docs.oys.bio"><img src="assets/icon-docs.png" width="40" alt=""></a><br>
      <b><a href="https://docs.oys.bio">docs.oys.bio</a></b><br>
      <sub>RPC, deploying and verifying contracts, the explorer API, wallets, and Testnet coins from the faucet.</sub>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <a href="https://explorer.oys.bio"><img src="assets/icon-explorer.png" width="40" alt=""></a><br>
      <b><a href="https://explorer.oys.bio">Explorer</a></b><br>
      <sub>Every block, transaction, token and verified contract, with a Safe badge on each block and the validators in the open. Source: <a href="https://github.com/OYSBIOCHAIN/OYS-BIO-Explorer">OYS-BIO-Explorer</a>.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://chromewebstore.google.com/detail/oysbio-wallet/ehlhmoebnkcbjifpooeaalihnacjoodc"><img src="assets/icon-wallet.png" width="40" alt=""></a><br>
      <b><a href="https://chromewebstore.google.com/detail/oysbio-wallet/ehlhmoebnkcbjifpooeaalihnacjoodc">OysBio Wallet</a></b><br>
      <sub>Browser wallet for Chrome, Edge and Brave. Every request explained in words before you approve it. Source: <a href="https://github.com/OYSBIOCHAIN/OYS-BIO-EXTENSIONS">OYS-BIO-EXTENSIONS</a>.</sub>
    </td>
    <td width="33%" valign="top">
      <a href="https://app.oys.bio"><img src="assets/icon-apps.png" width="40" alt=""></a><br>
      <b><a href="https://app.oys.bio">Apps</a></b><br>
      <sub>Multi-Send, Safe multisig and token tools on <a href="https://app.oys.bio">app.oys.bio</a>, swaps on <a href="https://dex.oys.bio">dex.oys.bio</a>, NFTs on <a href="https://nft.oys.bio">nft.oys.bio</a>.</sub>
    </td>
  </tr>
</table>

## Quick start

```bash
npm install @oysbio/sdk viem
```

```js
import { oysbio, waitForSafe } from '@oysbio/sdk';
import { createPublicClient, http } from 'viem';

const client = createPublicClient({ chain: oysbio, transport: http() });
const receipt = await waitForSafe(client, { hash });   // resolves once the block is Safe (final)
```

<details>
<summary><b>Add the network to a wallet by hand</b></summary>

<br>

| | Mainnet | Testnet |
| :-- | :-- | :-- |
| Network name | OysBio Chain | OysBio Chain Testnet |
| Chain ID | `69797` | `69798` |
| Currency | `OYS` | `tOYS` (no value; free from [faucet.oys.bio](https://faucet.oys.bio)) |
| RPC | `https://rpc.oys.bio` | `https://testnet-rpc.oys.bio` |
| Explorer | [explorer.oys.bio](https://explorer.oys.bio) | [explorer-testnet.oys.bio](https://explorer-testnet.oys.bio) |

Or press **Add OysBio Chain to wallet** on [explorer.oys.bio](https://explorer.oys.bio).

</details>

## Security

Found a vulnerability? Report it privately through the Security tab of
[OYS-BIO-CHAIN](https://github.com/OYSBIOCHAIN/OYS-BIO-CHAIN/security) (or of
[OYS-BIO-SDK](https://github.com/OYSBIOCHAIN/OYS-BIO-SDK/security) for the SDK, of
[OYS-BIO-EXTENSIONS](https://github.com/OYSBIOCHAIN/OYS-BIO-EXTENSIONS/security) for the wallet), not in a public issue. A summary of
the internal security review is on [oys.bio/security](https://oys.bio/security); network health is on
[status.oys.bio](https://status.oys.bio).

<br>

<p align="center">
  <a href="https://oys.bio">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/oys-bio-chain-symbol-on-dark-256.png">
      <img src="assets/oys-bio-chain-symbol-on-light-256.png" alt="OYS BIO CHAIN" width="56">
    </picture>
  </a>
  <br>
  <sub><a href="https://oys.bio">oys.bio</a> · <a href="https://docs.oys.bio">docs.oys.bio</a> · <a href="https://explorer.oys.bio">explorer.oys.bio</a> · The OYS BIO CHAIN name and logo are trademarks of OysBio.</sub>
</p>
