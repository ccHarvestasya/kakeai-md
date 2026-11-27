# KakeaiMD Qiita 最終候補の検証

左右の厳密な配置を保証できない場合でも、会話として自然に読める形式を比較する。表や note の装飾に依存しない。公開不要。

## I: コンパクトな発言ヘッダーと本文

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="40" height="40" alt="Alice"> **Alice**<br>
データを確認しましょう。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="40" height="40" alt="Bob"> **Bob**<br>
準備できたよ！

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="40" height="40" alt="Alice"> **Alice**<br>
ブロック生成時間の平均値だけではネットワークの変化を十分に把握できません。中央値や標準偏差も確認してみましょう。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="40" height="40" alt="Alice"> **Alice** ・ <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="40" height="40" alt="Bob"> **Bob**<br>
えっ！？

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="40" height="40" alt="Alice"> **Alice**（発言）・ <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="40" height="40" alt="Bob"> **Bob**（反応）<br>
このデータだけでは判断できません。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="40" height="40" alt="Alice"> **Alice** ・ <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="40" height="40" alt="Bob"> **Bob**<br>
*（無言）*

### 複数段落とコード

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="40" height="40" alt="Alice"> **Alice**<br>
まずは **平均** を計算します。

次のコードは同じ発言に属します。

```python
values = [29, 30, 31]
print(sum(values) / len(values))
```

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="40" height="40" alt="Bob"> **Bob**<br>
なるほど！

## J: 右側の話者だけ引用による軽いインデント

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="40" height="40" alt="Alice"> **Alice**<br>
データを確認しましょう。

> <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="40" height="40" alt="Bob"> **Bob**<br>
> 準備できたよ！

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="40" height="40" alt="Alice"> **Alice**<br>
ブロック生成時間の平均値だけではネットワークの変化を十分に把握できません。

> <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="40" height="40" alt="Bob"> **Bob**<br>
> 中央値や標準偏差も確認しよう！

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="40" height="40" alt="Alice"> **Alice** ・ <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="40" height="40" alt="Bob"> **Bob**<br>
えっ！？

## K: 発言ヘッダーを独立させ、本文だけ引用

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="40" height="40" alt="Alice"> **Alice**

> データを確認しましょう。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="40" height="40" alt="Bob"> **Bob**

> 準備できたよ！

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="40" height="40" alt="Alice"> **Alice**

> ブロック生成時間の平均値だけではネットワークの変化を十分に把握できません。中央値や標準偏差も確認してみましょう。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="40" height="40" alt="Alice"> **Alice** ・ <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="40" height="40" alt="Bob"> **Bob**

> えっ！？

## 評価

I は最もシンプル。J は左側と右側の話者に表示差を付けるが、引用の意味を流用する。K は本文の境界が明確になる可能性があるが、ヘッダーとの距離と引用らしい見た目を確認する。

いずれも左右端への厳密な配置や 85% の吹き出し幅を再現するものではない。通常の技術記事としての可読性を優先し、PC・スマートフォンとライト・ダークで確認する。左右配置が必須であれば、Qiita 向け制限として記録し、HTML レンダラーなどで完全な表現を提供する。
