# KakeaiMD Qiita 表示検証

検証用原稿。公開せず Qiita の記事編集プレビューに貼り付けて確認する。画像は仮の絵文字素材であり、URL が取得できない場合は公開済みのテスト画像に差し替える。数値は架空。

## A: HTML ヘッダー + 通常 Markdown

<table><tbody><tr><td style="text-align:left"><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Alice：normal"> <strong>Alice</strong></td><td style="text-align:right"></td></tr></tbody></table>

**Alice:** データを確認しましょう。

<table><tbody><tr><td style="text-align:left"></td><td style="text-align:right"><strong>Bob</strong> <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="48" height="48" alt="Bob：smile"></td></tr></tbody></table>

**Bob:** 準備できたよ！

<table><tbody><tr><td style="text-align:left"><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f914.png" width="48" height="48" alt="Alice：thinking"> <strong>Alice</strong></td><td style="text-align:right"></td></tr></tbody></table>

**Alice:** ブロック生成時間の平均値だけではネットワークの変化を十分に把握できません。中央値や標準偏差も確認し、長い文章がスマートフォンの画面内で自然に折り返されるか検証します。

<table><tbody><tr><td style="text-align:left"></td><td style="text-align:right"><strong>Bob</strong> <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f615.png" width="48" height="48" alt="Bob：confused"></td></tr></tbody></table>

**Bob:** ブロック生成時間の平均値だけではネットワークの変化を十分に把握できません。中央値や標準偏差も確認し、長い文章がスマートフォンの画面内で自然に折り返されるか検証します。

<table><tbody><tr><td style="text-align:left"><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="48" height="48" alt="Alice：surprised"> <strong>Alice</strong></td><td style="text-align:right"><strong>Bob</strong> <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="48" height="48" alt="Bob：surprised"></td></tr></tbody></table>

**Alice・Bob:** えっ！？

<table><tbody><tr><td style="text-align:left"><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Alice：normal"> <strong>Alice</strong></td><td style="text-align:right"><strong>Bob</strong> <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f615.png" width="48" height="48" alt="Bob：confused"></td></tr></tbody></table>

**Alice（発言）・Bob（反応）:** このデータだけでは判断できません。

<table><tbody><tr><td style="text-align:left"><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f914.png" width="48" height="48" alt="Alice：thinking"> <strong>Alice</strong></td><td style="text-align:right"><strong>Bob</strong> <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Bob：normal"></td></tr></tbody></table>

*Alice・Bob（無言）*

### A-2: Markdown 混在

<table><tbody><tr><td style="text-align:left"><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Alice：normal"> <strong>Alice</strong></td><td style="text-align:right"></td></tr></tbody></table>

**Alice:** **強調**、`inline_code`、[リンク](https://qiita.com/) の確認です。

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

<table><tbody><tr><td style="text-align:left"></td><td style="text-align:right"><strong>Bob</strong> <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="48" height="48" alt="Bob：smile"></td></tr></tbody></table>

**Bob:** 次に進もう！

## B: 三列 HTML テーブルによる非対称表示

### B-1: 左

<table width="100%">
<tbody>
<tr><td colspan="2" style="text-align:left;border:none"><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Alice：normal"> <strong>Alice</strong></td><td width="15%"></td></tr>
<tr><td colspan="2" style="text-align:left;background-color:#eeeeee;border-radius:12px;max-width:85%"><strong>Alice:</strong> ブロック生成時間の平均値だけではネットワークの変化を十分に把握できません。中央値や標準偏差も確認し、長い文章がスマートフォンの画面内で自然に折り返されるか検証します。</td><td></td></tr>
</tbody>
</table>

### B-2: 右

<table width="100%">
<tbody>
<tr><td width="15%"></td><td colspan="2" style="text-align:right;border:none"><strong>Bob</strong> <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="48" height="48" alt="Bob：smile"></td></tr>
<tr><td></td><td colspan="2" style="text-align:left;background-color:#dbeee6;border-radius:12px;max-width:85%"><strong>Bob:</strong> ブロック生成時間の平均値だけではネットワークの変化を十分に把握できません。中央値や標準偏差も確認し、長い文章がスマートフォンの画面内で自然に折り返されるか検証します。</td></tr>
</tbody>
</table>

<table width="100%">
<tbody>
<tr><td><img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="48" height="48" alt="Alice：surprised"> <strong>Alice</strong></td><td></td><td style="text-align:right"><strong>Bob</strong> <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="48" height="48" alt="Bob：surprised"></td></tr>
<tr><td colspan="3" style="text-align:center"><strong>Alice・Bob:</strong> えっ！？</td></tr>
</tbody>
</table>

B では意図的に制限対象の属性・CSSを含め、除去前後で比較する。制限の回避は目的としない。

## C: Markdown テーブル + 引用

| <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Alice：normal"> <strong>Alice</strong> | |
| :--- | ---: |

> **Alice:** データを確認しましょう。

| | <strong>Bob</strong> <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="48" height="48" alt="Bob：smile"> |
| :--- | ---: |

> **Bob:** ブロック生成時間の平均値だけではネットワークの変化を十分に把握できません。中央値や標準偏差も確認し、長い文章がスマートフォンの画面内で自然に折り返されるか検証します。

| <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="48" height="48" alt="Alice：surprised"> <strong>Alice</strong> | <strong>Bob</strong> <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="48" height="48" alt="Bob：surprised"> |
| :--- | ---: |

> **Alice・Bob:** えっ！？

## D: 名前付き Markdown（フォールバック）

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Alice：normal"> **Alice**

ブロック生成時間の平均値だけではネットワークの変化を十分に把握できません。中央値や標準偏差も確認し、長い文章がスマートフォンの画面内で自然に折り返されるか検証します。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f604.png" width="48" height="48" alt="Bob：smile"> **Bob**

準備できたよ！

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="48" height="48" alt="Alice：surprised"> **Alice** ・ <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f632.png" width="48" height="48" alt="Bob：surprised"> **Bob**

**Alice・Bob:** えっ！？

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Alice：normal"> **Alice（発言）** ・ <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f615.png" width="48" height="48" alt="Bob：confused"> **Bob（反応）**

このデータだけでは判断できません。

<img src="https://github.githubassets.com/images/icons/emoji/unicode/1f914.png" width="48" height="48" alt="Alice：thinking"> **Alice** ・ <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f642.png" width="48" height="48" alt="Bob：normal"> **Bob**

*無言*

## 画像取得失敗時

<img src="https://example.invalid/kakeai-md/normal.png" width="48" height="48" alt="Alice：normal"> **Alice**

画像が取得できなくても名前と発言が識別できること。

## 通常 Markdown の回帰

この段落は会話ではありません。下の表・コードが通常の Markdown として表示されること。

| 項目 | 値 |
| --- | --- |
| サンプル | 1 |

```text
:::talk left=alice
これはコード例です。
:::
```
