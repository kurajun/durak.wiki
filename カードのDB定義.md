## 概要
カードの詳細内容が記述されたファイルやデータベースのこと。大きくCardData、CardWaza、CardFraber、CardImageの4つに分かれる。開発中は同名のTSVファイルに記述される。（ただし拡張子.tsvはUnity認識されなくなるため、.csvで保存する）

## Card Data
| Colmun | Explain | Format (Range/Digit) | Sample | BV/BT/BS/SK |
| :--- | :--- | :---: | :--- | :---: |
| ID |  | Free (4) | C001 | ■■■■ |
| ver |  | Int (1-99) | 1 | ■■■■ | 
| Lang |  | Free (2) | ja | ■■■■ |
| Type |  | Free (2) | C | ■■■■ |
| Color |  | RGBYC (1) | C001 | ■■■■ |
| Name |  | Free (-) | バルバの戦士 | ■■■■ |
| Cost  |  | Mana Cost (4) | 2R | ■■■■ |
| Class |  | Class (-) | 戦士 |××■ |
| Waza ID |  | Free (4) | W001 | ■■■■ |
| Pow Type |  | Pow Type | A | ■■■× |
| Power |  | Int (10-990) | 120 | ■■■× |
| HP |  | Int (10-990) | 40 | ■■■× |
| Rank |  | Int (0-3) | 2 | ■■■■ |

## Card Waza
| Colmun | Explain | Format (Range/Digit) | Sample | BV/BT/BS/SK |
| :--- | :--- | :---: | :--- | :---: |
| Waza ID |  | Free (4) | W001 | ■■■■ |
| ver |  | Int (1-99) | ja | ■■■■ |
| Lang |  | Free (2) | ja | ■■■■ |
| Card Name |  | Free (-) | C001 | ■■■■ |
| Trigger |  | Free (-) | C001 | ×■☐× |
| Text|  | Free(-) | C001 | ×■■■ |
| Target|  | Free(-) | C001 | ×■■■ |
| Exec|  | Free(-) | C001 | ×■■■ |

## Card Fraber
| Colmun | Explain | Format (Range/Digit) | Sample | BV/BT/BS/SK |
| :--- | :--- | :---: | :--- | :---: |
| ID |  | Free(4) | C001 | ■■■■ |
| Name |  | Free(-) | C001 | ■■■■ |
| Name |  | Free(-) | C001 | ■■■■ |
| Name |  | Free(-) | C001 | ■■■■ |

## Card Image
| Colmun | Explain | Format (Range/Digit) | Sample | BV/BT/BS/SK |
| :--- | :--- | :---: | :--- | :---: |
| ID |  | Free(4) | C001 | ■■■■ |
| Name |  | Free(-) | C001 | ■■■■ |
| Name |  | Free(-) | C001 | ■■■■ |
| Name |  | Free(-) | C001 | ■■■■ |


