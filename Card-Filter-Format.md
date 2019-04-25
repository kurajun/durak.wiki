## 概要
カードの効果等でタイミングや対象を定める際に利用するフィルタ文の記法のこと。

## 適用範囲
1. トリガーの起動条件 (CardWaza/Trigger)
1. カードの対象取り (CardWaza/Tareget)
1. 上記およびカードの効果(CardWaza/Execute)中の条件文

## 記法概要
`>`をセパレータとし、大分類>中分類>小分類の順に対象範囲を狭めてゆく形式をとる。

## 例
| 適用場所 | Fitler例 | 意味 |
| :---: | :--- | :--- |
| CardWaza/Trigger | Player>Trump>Changed | プレイヤーのトランプが変化したときにTriggerが起動する |
| CardWaza/Target | Trump>Player>Hand>Number>1 | プレイヤーの手札トランプのうち1枚を対象とする |
