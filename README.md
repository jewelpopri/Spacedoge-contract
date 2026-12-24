# SpaceDoge (SPDG) on Ethereum

Ethereum ERC-20 contract `0xf46ccb9e08fb7e32eed560c87d5e583a59a43420`. The official website’s Transparency and Verification section is the current reference for live supply and public records. [Official website](https://spacedoges.com/#transparency) · [Contract on Etherscan](https://etherscan.io/address/0xf46ccb9e08fb7e32eed560c87d5e583a59a43420#code) · [SpaceDoge DeFi](https://app.spacedoges.com/)

The published contract code describes a fixed initial supply of one trillion SPDG and contains no post-deployment mint, owner/admin functions, or transfer tax. The current contract supply and destination balances should be read from Ethereum. Transfers to the conventional dead address and designated vault do not reduce `totalSupply()`. The designated vault has no proven irrecoverability, and its holdings are reported separately. The remaining balance outside both addresses is a subtraction, not an independently established circulating supply.

## Supply snapshot

December 24, 2026 · [Ethereum block 26,702,349](https://etherscan.io/block/26702349)

| Metric | Value |   
| --- | --- |
| Token | SpaceDoge (SPDG) |
| Network | Ethereum (ERC-20) |
| Decimals | 18 |
| Transfer tax | 0% |
| Total supply | 1,000,000,000,000 SPDG |
| Dead address | 950,697,541,953.484893964915795273 SPDG (95.069754%) |
| Designated vault | 310,100,000 SPDG |
| Balance outside both addresses | 48,992,358,046.515106035084204727 SPDG |
| [SPDG/WETH liquidity](#liquidity) | Approximately 100% of LP tokens locked through Team Finance until October 10, 2126 at 18:00 UTC |

[Current verification tools](https://spacedoges.com/#transparency)

## Published transfers to the dead address

| Record | Ethereum receipt | SPDG |
| --- | --- | ---: |
| 1 | [0xf65fd256…](https://etherscan.io/tx/0xf65fd2566e9eebf2bff5f9404ef38fdf5465fb9c354543150b91aa3e0815766c) | 460,000,000,000 |
| 2 | [0x2d2ddee3…](https://etherscan.io/tx/0x2d2ddee3f14fd46eb6fdaa8f9073adb6aa0787470d747347dde9d79906b12daf) | 480,000,000,000 |
| 3 | [0x91cd036a…](https://etherscan.io/tx/0x91cd036aa1370dacd299c01e42a60805314d01078a8c7c05e5ca596005e8bd39) | 103,000,000 |
| 4 | [0xee93f834…](https://etherscan.io/tx/0xee93f834f7d6a58c8966f88cbcaf6ca4397a024c2661ee05dd753d8edcc55c06) | 94,541,953.484893964915795273 |
| 5 | [0x83f854a2…](https://etherscan.io/tx/0x83f854a290df0dcca664de55a02f868928c698ec06cd14f0bba2a936d30efbd7) | 500,000,000 |
| 6 | [0x1e0167f9…](https://etherscan.io/tx/0x1e0167f97219d1698ab2399b6b086dda5ecfe4a9175c6bc0d9273ac97c3f0264) | 10,000,000,000 |

All six receipts record a transfer to `0x000000000000000000000000000000000000dEaD`. These transfers are historical evidence and must not be added to the current dead-address balance. [Designated vault](https://etherscan.io/address/0xD89fa6A040f04367f5115Dd767db1BDA83B02057)

## Liquidity

**Correction to [the earlier README](https://github.com/jewelpopri/Spacedoge-contract/blob/7e84c5a31b05fbf853848ad054147d1a1d944f7a/README.md#L41)** — We incorrectly described the SPDG/WETH liquidity as permanently burned. The LP tokens are subject to a time lock. The six transfers above involved SPDG tokens only.

At [Ethereum block 26,702,349](https://etherscan.io/block/26702349) (December 24, 2026), approximately 100% of the [SPDG/WETH LP supply](https://etherscan.io/token/0xdbd4499309da329f284050d9f103386e8001b652#balances) was recorded in Team Finance deposits 23820 and 24514. Both were unwithdrawn and showed October 10, 2126 at 18:00 UTC as the unlock time. Earlier deposit terms remain part of the historical record. [Read current lock state](https://etherscan.io/address/0xe2fe530c047f2d85298b07d9333c05737f1435fb#readProxyContract)

SpaceDoge DeFi is a separate web app. The Native Wallet is under development. SPDGBASE is a distinct token on Base. Match the full contract and chain, and never disclose a private key or recovery phrase. [X](https://x.com/spacedogexyz) · [Telegram](https://t.me/joinspacedoge)
