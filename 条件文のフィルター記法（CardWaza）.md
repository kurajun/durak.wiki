if文は現状、CostとTriggerとExecuteに記載される可能性がある。<br>
CardWaza/Targetについても当初記載予定があったが、実装が困難なため検討中。<br>
条件を表す項目は、CardWaza/Targetと同様のオブジェクト毎のターゲットキー(TargetKey)と呼ばれるEnumを用いる。<br>

`.`をセパレータとし、分類1.分類2.分類3...という形式をとる。<br>
`どのオブジェクトが . 誰の . どこ . 具体的に . 何件` の順になるため、<br>
 `Actor.Player.Life` のような表記となる。<br>

最上位と最下位の分類は規定されているが、間の分類の並び順は決まっていない。<br>
また。if文は`条件ブロック`と`Trueブロック`と`Falseブロック`の3つに分かれており、<br>
主にフィルタ記法が用いられるのは`条件ブロック`である。<br>

|  | 条件ブロック |  | Trueブロック |  | Falseブロック |  |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| if( | フィルタ記法を用いた条件式 | , | True時の実行内容 | , | False時の実行内容 | ) |

## 適用先

| Table | Colmun | Cast Timing | Trigger Timing | Program Method | 
| :---: | :---: | :---: | :---: | :--- |
| CardData | Cost | Yes | - | **CARDSTEP.CHECK** > CheckCardWazaSetting |
| CardWaza | Trigger | - | Yes | **TRIGGERSTEP.CHECK_TRIGGER** >> GetExecutableBraveTriggerIndex |
| CardWaza | Exec | Yes | Yes | **CARDSTEP.CHECK** > CheckCardWazaSetting<br>**TRIGGERSTEP.CHECK_TARGET** > CheckCardWazaSetting<br> |

## 処理概要
初期処理として、最上位の分類に応じた全てのオブジェクトを取得する。<br>
以降は、ひとつ下位に記された分類の属性/要素を保有するか否かをもってフィルタリングを繰り返す形をとる。<br>
ここまでは、ターゲットのフィルターと考え方は同じである。<br>
ターゲットのフィルタ処理は、最終的にオブジェクト自体を指定数を取得することが目的だが、if文はオブジェクトの属性/要素をチェックするための中間処理に過ぎないため、オブジェクト数を`All`と同等の取り扱いでフィルタを実施する。<br>
