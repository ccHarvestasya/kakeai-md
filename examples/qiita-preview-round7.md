# KakeaiMD Qiita 五段階サイズ混在検証

第7回。標準48px、発言単位の五段階指定を検証する。色付きの点、括弧、水平線などの追加装飾は使用しない。画像と太字の名前を上段に置き、本文は Markdown のハード改行で下段に配置する。画像は従来の仮素材。公開不要。

## A: 同一画像・同一本文での五段階比較

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="32" height="32" alt="東雲つづり：normal"> **東雲つづり**  
xs（32px）：データを確認してみましょう。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="40" height="40" alt="東雲つづり：normal"> **東雲つづり**  
sm（40px）：データを確認してみましょう。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="東雲つづり：normal"> **東雲つづり**  
md（48px）：データを確認してみましょう。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="56" height="56" alt="東雲つづり：normal"> **東雲つづり**  
lg（56px）：データを確認してみましょう。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="64" height="64" alt="東雲つづり：normal"> **東雲つづり**  
xl（64px）：データを確認してみましょう。

## B: 通常の会話に大小を混在させる

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="東雲つづり：normal"> **東雲つづり**  
今週のブロック生成時間を確認してみましょう。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="48" height="48" alt="東雲すずり：smile"> **東雲すずり**  
すずりも調べてきたよ！

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f914.png" width="40" height="40" alt="東雲つづり：thinking"> **東雲つづり**  
ちょっと気になる点がありますね。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f615.png" width="32" height="32" alt="東雲すずり：confused"> **東雲すずり**  
ん？

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f610.png" width="56" height="56" alt="東雲つづり：serious"> **東雲つづり**  
平均値だけでは判断できません。中央値と標準偏差も確認する必要があります。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="64" height="64" alt="東雲すずり：surprised"> **東雲すずり**  
えっ！？

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="東雲つづり：normal"> **東雲つづり**  
落ち着いて、グラフを確認しましょう。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f914.png" width="40" height="40" alt="東雲すずり：thinking"> **東雲すずり**  
*（無言）*

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="48" height="48" alt="東雲すずり：smile"> **東雲すずり**  
なるほど！

## C: サイズ変更と技術記事の混在

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="東雲つづり：normal"> **東雲つづり**  
まずは **平均** と中央値を確認しましょう。

| 指標 | 値 |
| --- | ---: |
| 平均 | 30 |
| 中央値 | 29 |

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="64" height="64" alt="東雲すずり：surprised"> **東雲すずり**  
標準偏差も見てみよう！

```python
from statistics import pstdev
print(pstdev([29, 30, 31]))
```

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f914.png" width="32" height="32" alt="東雲つづり：thinking"> **東雲つづり**  
*（無言）*

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="東雲つづり：normal"> **東雲つづり**  
数式 $x = 1 + 2$ や [参考資料](https://qiita.com/) も確認できます。

次の段落も同じ発言に属します。

- 平均値
- 中央値

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="56" height="56" alt="東雲すずり：smile"> **東雲すずり**  
これなら比較しやすいね！

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="東雲すずり：normal"> **東雲すずり**  
次に進もう。

## D: 狭幅での長い名前と画像取得失敗

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="64" height="64" alt="非常に長いキャラクター表示名のテスト：surprised"> **非常に長いキャラクター表示名のテスト**  
最大サイズでも名前が自然に折り返し、本文の幅を奪わないこと。

<img src="https://example.invalid/kakeai-md/normal.png" width="32" height="32" alt="東雲つづり：normal"> **東雲つづり**  
最小サイズの画像取得失敗でも名前と本文が読めること。

## 確認項目

- A: 32 / 40 / 48 / 56 / 64px の差が認識でき、画像が縦横同じサイズになるか。
- B: 48px を中心に小さい反応と大きい驚きが自然に見えるか。最大サイズの直後に48pxへ戻る場合も違和感がないか。
- C: 本文・名前の文字サイズが画像サイズに依存せず、表・コード・数式・リストの表示が保たれるか。
- D: 長い名前の折り返しと画像取得失敗時の話者識別が維持されるか。
- PC・320 / 375 / 390px 相当のスマートフォン幅、ライト・ダーク双方で、通常発言に横スクロールがないか。特に32pxの判別性と56pxの強調の程度を確認する。

この原稿は変換後の HTML / Markdown を手作業で用意した表示検証用である。未実装のパーサー、サイズ解決、CLI を実行した結果ではない。実キャラクター素材での表情判別は別途確認する。
