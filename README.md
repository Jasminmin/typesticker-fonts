# TypeSticker Fonts

TypeSticker iOS App 的「按需下載」字體。App 只在使用者於字體面板按下「下載」時，從本 repo 的 Release 下載對應字型檔，並以 SHA-256 驗證後才使用。

所有字型皆為**未經修改**的原始檔，依 [SIL Open Font License 1.1](https://openfontlicense.org) 再散布；授權全文見 [`LICENSES/`](LICENSES/)。字型不得單獨販售。

## 字型清單（Release `v1.0.0`）

| App 顯示名稱 | 檔案 | PostScript 名稱 | 大小（bytes） | SHA-256 | 來源 | 授權 |
|---|---|---|---|---|---|---|
| 源樣明體 | `GenYoMin2TW-R.otf` | `GenYoMin2TW-R` | 16221020 | `d5fb9f21c533263e727268fadb3155cd7255468d48d666aed1b886a80b4b8c92` | [ButTaiwan/genyo-font](https://github.com/ButTaiwan/genyo-font) v2.100 | [OFL](LICENSES/GenYoMin-OFL.txt) |
| 源樣明體（粗） | `GenYoMin2TW-B.otf` | `GenYoMin2TW-B` | 16498776 | `0b464ceee812b354878d03a5e41fde037bca8b8fcfbb54a3df2551395ff8f6f3` | [ButTaiwan/genyo-font](https://github.com/ButTaiwan/genyo-font) v2.100 | [OFL](LICENSES/GenYoMin-OFL.txt) |
| 源泉圓體（粗） | `GenSenRounded2TW-B.otf` | `GenSenRounded2TW-B` | 15807568 | `050f9ebf394faab3c0ba59092ae3e4b6686b349eadb3018d76d385c5829a1267` | [ButTaiwan/gensen-font](https://github.com/ButTaiwan/gensen-font) v2.100 | [OFL](LICENSES/GenSenRounded-OFL.txt) |
| 源泉圓體 特粗 | `GenSenRounded2TW-H.otf` | `GenSenRounded2TW-H` | 15684388 | `1088f309fbc3d10d40b2b0e6ef3b965a881066c021f341fd8afd4eb751564ad6` | [ButTaiwan/gensen-font](https://github.com/ButTaiwan/gensen-font) v2.100 | [OFL](LICENSES/GenSenRounded-OFL.txt) |
| 昭源黑體 | `ChironHeiHK-R.otf` | `ChironHeiHK-Regular` | 16170280 | `5d738a314dabee2c5d13bbe8f84576ce9ea7f881d39dc7cf1c8ee354701295fd` | [chiron-fonts/chiron-hei-hk](https://github.com/chiron-fonts/chiron-hei-hk) v2.610 | [OFL](LICENSES/ChironHei-OFL.txt) |
| 昭源黑體（粗） | `ChironHeiHK-B.otf` | `ChironHeiHK-Bold` | 17088616 | `9a12a9899ed7ab1c2c4bc1039bd72b62816cbb10f6d31c403120e9a4a157a16c` | [chiron-fonts/chiron-hei-hk](https://github.com/chiron-fonts/chiron-hei-hk) v2.610 | [OFL](LICENSES/ChironHei-OFL.txt) |
| 辰宇落雁體 | `ChenYuluoyan-2.0-Thin.ttf` | `ChenYuluoyan-2.0-Thin` | 9522140 | `1289e42a6d1ec995d0cb23aee89efc69fc95749fbd54a610057a3e992dc453db` | [Chenyu-otf/chenyuluoyan_thin](https://github.com/Chenyu-otf/chenyuluoyan_thin) v2.0 | [OFL](LICENSES/ChenYuluoyan-OFL.txt) |

## 更新字型

1. 把新檔上傳到新的 Release（不要覆蓋舊 Release 的檔案，避免已發布的 App 驗證失敗）。
2. 更新上表與 App 端字型目錄（`TypeSticker/Fonts/DownloadableFontCatalog.swift`）中的網址、大小與 SHA-256。
