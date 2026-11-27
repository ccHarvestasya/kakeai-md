# KakeaiMD Qiita 装飾の比較

第5回。第4回で好評だった Markdown のハード改行を共通基盤として、発言の区別に役立つ最小限の装飾を比較する。画像は48px（比較用の暫定値）。表・引用・note・独自 CSS は使わない。公開不要。

## R: 基準（装飾なし）

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Alice：normal"> **Alice**  
データを確認しましょう。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="48" height="48" alt="Bob：smile"> **Bob**  
準備できたよ！

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f914.png" width="48" height="48" alt="Alice：thinking"> **Alice**  
ブロック生成時間の平均値だけでは判断できません。中央値や標準偏差も確認してみましょう。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f615.png" width="48" height="48" alt="Bob：confused"> **Bob**  
平均値だけじゃ分からないってこと？

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="48" height="48" alt="Alice：surprised"> **Alice** ・ <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="48" height="48" alt="Bob：surprised"> **Bob**  
えっ！？

## S: 名前を括弧で強調

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Alice：normal"> **【Alice】**  
データを確認しましょう。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="48" height="48" alt="Bob：smile"> **【Bob】**  
準備できたよ！

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f914.png" width="48" height="48" alt="Alice：thinking"> **【Alice】**  
ブロック生成時間の平均値だけでは判断できません。中央値や標準偏差も確認してみましょう。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f615.png" width="48" height="48" alt="Bob：confused"> **【Bob】**  
平均値だけじゃ分からないってこと？

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="48" height="48" alt="Alice：surprised"> **【Alice】** ・ <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="48" height="48" alt="Bob：surprised"> **【Bob】**  
えっ！？

## T: 発言者別のアクセントカラー

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Alice：normal"> <font color="#a07cd4">●</font> **Alice**  
データを確認しましょう。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="48" height="48" alt="Bob：smile"> <font color="#299d91">●</font> **Bob**  
準備できたよ！

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f914.png" width="48" height="48" alt="Alice：thinking"> <font color="#a07cd4">●</font> **Alice**  
ブロック生成時間の平均値だけでは判断できません。中央値や標準偏差も確認してみましょう。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f615.png" width="48" height="48" alt="Bob：confused"> <font color="#299d91">●</font> **Bob**  
平均値だけじゃ分からないってこと？

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="48" height="48" alt="Alice：surprised"> <font color="#a07cd4">●</font> **Alice** ・ <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="48" height="48" alt="Bob：surprised"> <font color="#299d91">●</font> **Bob**  
えっ！？

色は小さな装飾のみに使用し、話者名と本文は標準の文字色のまま。font が除去される場合も名前から話者を識別できる。

## U: 左右の役割を小さな記号で表現

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Alice：normal"> **◀ Alice**  
データを確認しましょう。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="48" height="48" alt="Bob：smile"> **Bob ▶**  
準備できたよ！

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f914.png" width="48" height="48" alt="Alice：thinking"> **◀ Alice**  
ブロック生成時間の平均値だけでは判断できません。中央値や標準偏差も確認してみましょう。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f615.png" width="48" height="48" alt="Bob：confused"> **Bob ▶**  
平均値だけじゃ分からないってこと？

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="48" height="48" alt="Alice：surprised"> **◀ Alice** ・ <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="48" height="48" alt="Bob：surprised"> **Bob ▶**  
えっ！？

実際の配置は左揃えのまま。記号は共通記法の left/right に対応する。色には依存しない。

## V: 発言間の水平線

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Alice：normal"> **Alice**  
データを確認しましょう。

---

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="48" height="48" alt="Bob：smile"> **Bob**  
準備できたよ！

---

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f914.png" width="48" height="48" alt="Alice：thinking"> **Alice**  
ブロック生成時間の平均値だけでは判断できません。中央値や標準偏差も確認してみましょう。

---

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f615.png" width="48" height="48" alt="Bob：confused"> **Bob**  
平均値だけじゃ分からないってこと？

---

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="48" height="48" alt="Alice：surprised"> **Alice** ・ <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="48" height="48" alt="Bob：surprised"> **Bob**  
えっ！？

水平線は技術記事の章区切りにも使用されるため、多用による読みにくさも確認する。

## W: アクセント付きの実際の記事に近い例

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Alice：normal"> <font color="#a07cd4">●</font> **Alice**  
まずは **平均** と **中央値** を確認しましょう。`block.height` を基準に集計します。

| 指標 | 値 |
| --- | ---: |
| 平均 | 30 |
| 中央値 | 29 |

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="48" height="48" alt="Bob：smile"> <font color="#299d91">●</font> **Bob**  
標準偏差も見てみよう！

```python
from statistics import pstdev
print(pstdev([29, 30, 31]))
```

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f914.png" width="48" height="48" alt="Alice：thinking"> <font color="#a07cd4">●</font> **Alice**（発言）・ <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f615.png" width="48" height="48" alt="Bob：confused"> <font color="#299d91">●</font> **Bob**（反応）  
結果の解釈には注意が必要ですね。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="48" height="48" alt="Alice：surprised"> <font color="#a07cd4">●</font> **Alice** ・ <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="48" height="48" alt="Bob：surprised"> <font color="#299d91">●</font> **Bob**  
えっ！？

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f914.png" width="48" height="48" alt="Alice：thinking"> <font color="#a07cd4">●</font> **Alice** ・ <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Bob：normal"> <font color="#299d91">●</font> **Bob**  
*（無言）*

## 確認項目

- R を対照として S/T/U/V の視認性と読みやすさを比較する。
- 画像・名前・本文の一体感が維持されること。
- 色や記号だけに話者の識別を依存しないこと。
- 320 / 375 / 390px 幅で通常発言と同時発言が横スクロールしないこと。
- ライト／ダーク双方で装飾が過剰にならず、名前と本文のコントラストを維持すること。
- W で表とコードフェンス、話者と反応者の識別が維持されること。

T の font color は公開サニタイザーの許可リストに存在するが、本番での反映は未確認。装飾が有効でなければ標準文字色・括弧などで代替する。全幅の右寄せを保証するものではない。採用方式、画像サイズ、色の設定形式は検証後に決定する。
