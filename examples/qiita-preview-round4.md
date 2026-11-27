# KakeaiMD Qiita コンパクト表示検証

第4回。キャラクター画像を本文の横に置かず、画像と名前の直下に本文を配置する。左右寄せ、テーブル、引用、note、独自 CSS は使用しない。公開不要。比較する本文は共通で、サイズは原則 40px。

## L: HTML の単一 p 要素（本命）

<p><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="40" height="40" alt="Alice：normal"> <strong>Alice</strong><br>データを確認しましょう。</p>

<p><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="40" height="40" alt="Bob：smile"> <strong>Bob</strong><br>準備できたよ！</p>

<p><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f914.png" width="40" height="40" alt="Alice：thinking"> <strong>Alice</strong><br>ブロック生成時間の平均値だけではネットワークの変化を十分に把握できません。中央値や標準偏差も確認してみましょう。</p>

<p><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f615.png" width="40" height="40" alt="Bob：confused"> <strong>Bob</strong><br>じゃあ、平均値だけでは判断できないってこと？</p>

<p><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="40" height="40" alt="Alice：surprised"> <strong>Alice</strong> ・ <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="40" height="40" alt="Bob：surprised"> <strong>Bob</strong><br>えっ！？</p>

<p><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="40" height="40" alt="Alice：normal"> <strong>Alice</strong>（発言）・ <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f615.png" width="40" height="40" alt="Bob：confused"> <strong>Bob</strong>（反応）<br>このデータだけでは判断できません。</p>

<p><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f914.png" width="40" height="40" alt="Alice：thinking"> <strong>Alice</strong> ・ <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="40" height="40" alt="Bob：normal"> <strong>Bob</strong><br><em>（無言）</em></p>

## M: Markdown のハード改行

画像・名前の行末は半角スペース二つ。HTML の br ではなく Markdown のハード改行を使用する。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="40" height="40" alt="Alice：normal"> **Alice**  
データを確認しましょう。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="40" height="40" alt="Bob：smile"> **Bob**  
準備できたよ！

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f914.png" width="40" height="40" alt="Alice：thinking"> **Alice**  
ブロック生成時間の平均値だけではネットワークの変化を十分に把握できません。中央値や標準偏差も確認してみましょう。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f615.png" width="40" height="40" alt="Bob：confused"> **Bob**  
じゃあ、平均値だけでは判断できないってこと？

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="40" height="40" alt="Alice：surprised"> **Alice** ・ <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="40" height="40" alt="Bob：surprised"> **Bob**  
えっ！？

## N: HTML の単一 div 要素

<div><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="40" height="40" alt="Alice：normal"> <strong>Alice</strong><br>データを確認しましょう。</div>

<div><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="40" height="40" alt="Bob：smile"> <strong>Bob</strong><br>準備できたよ！</div>

<div><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f914.png" width="40" height="40" alt="Alice：thinking"> <strong>Alice</strong><br>ブロック生成時間の平均値だけではネットワークの変化を十分に把握できません。中央値や標準偏差も確認してみましょう。</div>

<div><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f615.png" width="40" height="40" alt="Bob：confused"> <strong>Bob</strong><br>じゃあ、平均値だけでは判断できないってこと？</div>

<div><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="40" height="40" alt="Alice：surprised"> <strong>Alice</strong> ・ <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="40" height="40" alt="Bob：surprised"> <strong>Bob</strong><br>えっ！？</div>

## O: HTML の単一 p 要素 + 空行を明示しない連続発言

<p><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="40" height="40" alt="Alice：normal"> <strong>Alice</strong><br>データを確認しましょう。</p>
<p><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="40" height="40" alt="Bob：smile"> <strong>Bob</strong><br>準備できたよ！</p>
<p><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f914.png" width="40" height="40" alt="Alice：thinking"> <strong>Alice</strong><br>ブロック生成時間の平均値だけではネットワークの変化を十分に把握できません。中央値や標準偏差も確認してみましょう。</p>
<p><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f615.png" width="40" height="40" alt="Bob：confused"> <strong>Bob</strong><br>じゃあ、平均値だけでは判断できないってこと？</p>
<p><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="40" height="40" alt="Alice：surprised"> <strong>Alice</strong> ・ <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="40" height="40" alt="Bob：surprised"> <strong>Bob</strong><br>えっ！？</p>

## P: アイコンサイズ比較（L方式）

<p><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="32" height="32" alt="Alice：normal"> <strong>Alice</strong><br>画像 32px：データを確認しましょう。</p>

<p><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="40" height="40" alt="Alice：normal"> <strong>Alice</strong><br>画像 40px：データを確認しましょう。</p>

<p><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Alice：normal"> <strong>Alice</strong><br>画像 48px：データを確認しましょう。</p>

## Q: 長文・技術記事との混在

### Q1: HTML 単一段落のインライン表現

<p><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="40" height="40" alt="Alice：normal"> <strong>Alice</strong><br>まずは <strong>平均</strong> を確認します。<code>block.height</code> と <a href="https://qiita.com/">リンク</a> も確認しましょう。</p>

<p><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="40" height="40" alt="Bob：smile"> <strong>Bob</strong><br>英数字や長い識別子 transactionHash を含む場合も、本文が記事幅を使えるかな？</p>

### Q2: Markdown のハード改行と通常のブロック

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="40" height="40" alt="Alice：normal"> **Alice**  
まずは **平均** を計算します。`block.height` を確認します。

次の段落も同じ発言です。

- 平均
- 中央値

```python
values = [29, 30, 31]
print(sum(values) / len(values))
```

$x = 1 + 2$

| 指標 | 値 |
| --- | ---: |
| 平均 | 30 |
| 中央値 | 30 |

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="40" height="40" alt="Bob：smile"> **Bob**  
なるほど！

### Q3: HTML 段落の前後に通常 Markdown を置く

普通の説明文です。

| 指標 | 値 |
| --- | ---: |
| 平均 | 30 |

<p><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="40" height="40" alt="Alice：normal"> <strong>Alice</strong><br>表を確認しました。</p>

通常の Markdown に戻ります。

### Q4: 画像取得失敗

<p><img src="https://example.invalid/kakeai-md/normal.png" width="40" height="40" alt="Alice：normal"> <strong>Alice</strong><br>画像がなくても発言者を識別できること。</p>

## 比較項目

- ヘッダーと発言の縦方向の間隔が、発言と次の発言の間隔より小さいか。
- 画像と名前が読みやすく並び、発言が必ず次の行から開始するか。
- 短文・長文・同時発言で本文の横幅が維持されるか。
- 320 / 375 / 390px 幅で通常の発言に横スクロールが生じないか。
- 表情、無言反応、発言者の区別が保持されるか。
- 強調、インラインコード、リンク、複数段落、リスト、コードフェンス、数式、表を欠落させないか。
- ライト／ダークテーマで読みやすいか。

L と M を優先比較する。N と O は段落間隔の違いを確認する補助候補。P は画像サイズの選定。Q は HTML 単一段落が複雑な Markdown と相性が悪い場合の切替候補を確認する。原稿の意味を保つため、単一段落のために複数段落やコードを破壊しない。採用は実画面を確認してから判断する。
