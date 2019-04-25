## 概要
カードの詳細内容が記述されたファイルやデータベースのこと。大きくCardData、CardWaza、CardFraber、CardImageの4つに分かれる。開発中は同名のTSVファイルに記述される。（ただし拡張子.tsvはUnity認識されなくなるため、.csvで保存する）

## Card Data
| Colmun | Explain | Format (Range/Digit) | Sample |
| :--- | :--- | :---: | :--- |
| ID |  | Free (4) | C001 |
| ver |  | Int (1-99) | ja | 
| Lang |  | Free (2) | ja | 
| Name |  | Free (-) | C001 |
| Color |  | RGBYC (1) | C001 |
| Rank |  | Int (0-3) |  |
| Cost  |  | Mana Cost (4) | C001 |
| Waza ID |  | Free (4) | C001 |

## Card Waza
| Colmun | Explain | Format (Range/Digit) | Sample |
| :--- | :--- | :---: | :--- |
| Waza ID |  | Free (4) | W001 |
| ver |  | Int (1-99) | ja | 
| Lang |  | Free (2) | ja | 
| Card Name |  | Free (-) | C001 |
| Waza Name |  | Free (-) | C001 |
| ID |  | Free(4) | C001 |
| Name |  | Free(-) | C001 |
| Name |  | Free(-) | C001 |
| Name |  | Free(-) | C001 |

## Card Fraber
| Colmun | Explain | Format (Range/Digit) | Sample |
| :--- | :--- | :---: | :--- |
| ID |  | Free(4) | C001 |
| Name |  | Free(-) | C001 |
| Name |  | Free(-) | C001 |
| Name |  | Free(-) | C001 |

## Card Image
| Colmun | Explain | Format (Range/Digit) | Sample |
| :--- | :--- | :---: | :--- |
| ID |  | Free(4) | C001 |
| Name |  | Free(-) | C001 |
| Name |  | Free(-) | C001 |
| Name |  | Free(-) | C001 |


