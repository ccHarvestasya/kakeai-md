# KakeaiMD Qiita 再検証

初回検証ではテーブルが内容幅に縮み、右寄せや会話のまとまりを確保できなかった。今回は表示の安定性と発言の一体感を優先する。公開不要。

## E: 一つの引用ブロックに画像・名前・本文

> <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Alice"> <strong>Alice</strong>
>
> データを確認しましょう。

> <strong>Bob</strong> <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="48" height="48" alt="Bob">
>
> ブロック生成時間の平均値だけではネットワークの変化を十分に把握できません。中央値や標準偏差も確認してみましょう。

> <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Alice"> <strong>Alice</strong> ・ <strong>Bob</strong> <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="48" height="48" alt="Bob">
>
> えっ！？

> <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Alice"> <strong>Alice</strong>（発言）・ <strong>Bob</strong> <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="48" height="48" alt="Bob">（反応）
>
> **強調**、`inline_code`、[リンク](https://qiita.com/) の確認です。
>
> - 平均
> - 中央値
>
> ```python
> print("hello")
> ```

## F: 発言ごとに一列二行のHTMLテーブルをブロック要素で囲む

<div>
<table><tbody>
<tr><td style="text-align:left;border:none"><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Alice"> <strong>Alice</strong></td></tr>
<tr><td style="text-align:left;border:none">データを確認しましょう。</td></tr>
</tbody></table>
</div>

<div>
<table><tbody>
<tr><td style="text-align:right;border:none"><strong>Bob</strong> <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="48" height="48" alt="Bob"></td></tr>
<tr><td style="text-align:left;border:none">ブロック生成時間の平均値だけではネットワークの変化を十分に把握できません。中央値や標準偏差も確認してみましょう。</td></tr>
</tbody></table>
</div>

<div>
<table><tbody>
<tr><td style="text-align:center;border:none"><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Alice"> <strong>Alice</strong> ・ <strong>Bob</strong> <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="48" height="48" alt="Bob"></td></tr>
<tr><td style="text-align:center;border:none">えっ！？</td></tr>
</tbody></table>
</div>

通常の段落と統計表を間に置く。

| 指標 | 値 |
| --- | ---: |
| 平均 | 30 |

<div>
<table><tbody>
<tr><td style="text-align:right;border:none"><strong>Bob</strong> <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="48" height="48" alt="Bob"></td></tr>
<tr><td style="text-align:left;border:none">次に進もう！</td></tr>
</tbody></table>
</div>

## G: 一連の会話を一つのテーブルにまとめる

<table>
<tbody>
<tr><td style="text-align:left;border:none"><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Alice"> <strong>Alice</strong></td></tr>
<tr><td style="text-align:left;border:none">ブロック生成時間の平均値だけではネットワークの変化を十分に把握できません。中央値や標準偏差も確認してみましょう。</td></tr>
<tr><td style="text-align:right;border:none"><strong>Bob</strong> <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="48" height="48" alt="Bob"></td></tr>
<tr><td style="text-align:right;border:none">なるほど！</td></tr>
<tr><td style="text-align:center;border:none"><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Alice"> <strong>Alice</strong> ・ <strong>Bob</strong> <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="48" height="48" alt="Bob"></td></tr>
<tr><td style="text-align:center;border:none">えっ！？</td></tr>
<tr><td style="text-align:left;border:none"><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Alice"> <strong>Alice</strong></td></tr>
<tr><td style="text-align:left;border:none">もう一度確認しましょう。</td></tr>
</tbody>
</table>

## H: Qiita標準のnoteブロック（参考）

:::note info
<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Alice"> <strong>Alice</strong>

データを確認しましょう。
:::

:::note info
<strong>Bob</strong> <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="48" height="48" alt="Bob">

ブロック生成時間の平均値だけではネットワークの変化を十分に把握できません。中央値や標準偏差も確認してみましょう。
:::

:::note info
<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Alice"> <strong>Alice</strong> ・ <strong>Bob</strong> <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="48" height="48" alt="Bob">

えっ！？
:::

## 評価

E は左右配置を諦める代わりに画像と本文を一体化する。F は div で横並びを防げるか、border:none の効果と短文での右寄せを確認する。G は隣接する会話でテーブル幅が共通化され、長文に合わせて右側の短文も右寄せになるかを確認する。ただし記事全幅は保証できず、Markdown 混在に制約がある。H は注記としての見た目が会話用途に適するかの参考であり、意味上の不一致があれば採用しない。

全候補について PC と狭い画面で比較し、通常本文との混在とダークモードの可読性を確認する。