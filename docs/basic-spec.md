# KakeaiMD 基本仕様書

- 仕様バージョン: 0.1.0-draft
- 作成日: 2026-11-28
- 状態: Qiita 向け基本表示仕様確定（2026-11-28）。基本仕様全体は整合性レビュー前のドラフト。

## 1. 目的と範囲

通常の Markdown にキャラクター同士の掛け合いを記述し、媒体に適した Markdown / HTML に変換する。原稿は一つとし、キャラクターの外見、人格および出力媒体を独立させる。v0.1.0 は共通記法、キャラクター設定、検証、Qiita レンダラー、CLI を対象とする。Zenn、HTML、汎用 Markdown は後続候補。投稿・画像アップロード・画像生成・AIによる執筆・独自エディター・テーマ編集は対象外。ライセンスは別途決定。

## 2. 記法

```markdown
:::talk left=alice:normal
データを確認しましょう。
:::

:::talk right=bob:smile
準備できたよ！
:::

:::talk left=alice:serious
このデータだけでは判断できません。
:::

:::talk right=bob:surprised size=xl
えっ！？
:::

:::talk left=alice:thinking speaker=none size=sm
:::

:::talk bob:smile
次に進もう！
:::
```

### 2.1 構文

- 開始は行頭の `:::talk` と半角スペース。終了は行頭の `:::` 単独行。行末の空白は許容する。
- 明示記法: `left=ID[:EXPRESSION]` と `right=ID[:EXPRESSION]` のうち厳密に一つ、および任意の `speaker=left|right|none`、`size=xs|sm|md|lg|xl`。順序は任意。キーの重複、未知のキー、未知の値はエラー。
- 短縮記法: `:::talk ID[:EXPRESSION] [size=xs|sm|md|lg|xl]`。キャラクター設定の default_side を採用する。left/right および speaker の明示指定との混在は不可。size は省略可能。重複指定、未知のキー・値はエラー。
- ID と EXPRESSION は ASCII の小文字英数字、ハイフン、アンダースコア（先頭は小文字、パターン [a-z][a-z0-9_-]*）。
- 表情省略時はキャラクターの default_expression（未設定なら normal）。
- speaker 省略時は指定キャラクターの側。left/right の明示指定は配置と一致すること。none は本文が空でなければエラー。発言時は空白のみの本文を拒否。left と right の同時指定および speaker=both はエラー。
- 1 ブロックに厳密に一人。表情画像は一枚だけ。同時発言と複数キャラクターの同一ブロック表示は対象外。複数の人物が発言する場合は順番に別ブロックを記述する。
- 反応のみのキャラクターは独立した明示記法のブロックで表示可能。speaker=none は一人の無言の場面とする。画像の向きは自動反転しない。

### 2.2 Markdown との共存

通常の Markdown（見出し、表、グラフ、数式、コード等）をブロック外に保持する。会話本文は複数段落、強調、リンク、インラインコード、リスト、コードフェンス、表を許容するが、レンダラーによる表示差は許容する。Qiita 固有の拡張を保持するため、会話内の高度な Markdown を再解釈して消失させない。コードフェンス内の :::talk / ::: はリテラル。会話はトップレベルのみ（引用、リスト、HTMLブロック、インデントコード内では開始しない）。会話のネストと閉じ忘れはエラー。本文中のリテラル終了行はバックスラッシュでエスケープできる（`\:::`）。通常部分は BOM なし UTF-8、元の改行や内容を可能な限りそのまま保持する。

## 3. キャラクター設定

記事の内容から独立した YAML ファイルを用いる。設定ファイルのパスを CLI から指定する。次は例（URL はプレースホルダー）。

```yaml
version: 1
display:
  icon_size: md
characters:
  alice:
    name: Alice
    default_side: left
    default_expression: normal
    expressions:
      normal: https://example.org/alice/normal.png
      thinking: https://example.org/alice/thinking.png
      serious: https://example.org/alice/serious.png
      surprised: https://example.org/alice/surprised.png
  bob:
    name: Bob
    default_side: right
    default_expression: normal
    expressions:
      normal: https://example.org/bob/normal.png
      smile: https://example.org/bob/smile.png
      confused: https://example.org/bob/confused.png
      surprised: https://example.org/bob/surprised.png
```

- name、default_side、expressions は必須。default_expression は省略可。既定表情が存在すること。
- 表情名は利用者が自由に定義できる。未定義キャラクター・表情はエラーとし、勝手に代替しない。
- 初版は公開 HTTPS 画像 URL を対象とする。相対パス、ローカル画像、自動アップロードは後続。画像取得や URL 生存確認は変換時に行わない。公開に適した権利・素材を利用者が管理する。
- 推奨画像は正方形 PNG（透過任意）、素材解像度は 256 × 256px を目安とする。表示名を必ず併記し、画像が表示されなくても話者が識別できる。

### 3.1 画像サイズの段階指定

| 段階 | Qiita 表示サイズ | 用途の目安 |
| --- | ---: | --- |
| xs | 32 × 32px | ごく控えめな反応 |
| sm | 40 × 40px | 控えめな反応・無言 |
| md | 48 × 48px | 標準の発言 |
| lg | 56 × 56px | やや強い反応 |
| xl | 64 × 64px | 驚き・強い感情 |

- 記事単位の既定値は display.icon_size で指定する。display と icon_size は省略可能（既定値 md）。
- 発言単位では size で上書きできる。解決順序はブロックの size → display.icon_size → md とし、後続ブロックには引き継がない。
- 初版は上表の五段階のみを許可する。数値の直接指定（旧案の 48 や size=53 など）、未定義の段階名、空値は検証エラー。段階とピクセル値の対応は固定仕様とし、利用者が size_scale を設定して変更する機能は初版では提供しない。
- size は表情 ID と独立した指定であり、表情の種類から自動でサイズを変更しない。無言反応にも適用できる。
- Qiita では解決したサイズを img の width と height に同じ整数値で出力する。本文、名前、余白の拡大は行わない。将来の媒体別レンダラーは段階の相対的な大小関係を保つ。

## 4. 表示モデル

- 各会話ブロックの上段にキャラクター画像と名前、下段に本文。左右配置は対応媒体向けの指定。Qiita では上段の画像と名前を左揃えに統一し、本文を全幅で表示する。
- 左右配置に対応する媒体では LINE 風の左右非対称配置を選択できる。短文は内容幅、長文は最大幅 85% 程度を目安とするが、狭幅画面では本文の可読性を優先する。本文そのものは原則左揃え。無言反応はキャラクター名と無言であることを明記する。
- 背景、角丸、幅、吹き出しの突起、ダークモードは媒体依存。色だけで話者を区別しない。スマートフォンの可読性を優先し、配置が保持できない場合も氏名・発言・表情画像の情報を維持する。
- Qiita は [表示検証](verification/qiita.md) に従い、画像・名前の直後に Markdown のハード改行を置くコンパクト表示を確定仕様とする。本文横の画像列、複数画像の横並び、右寄せ、幅制限は採用しない。標準画像サイズは md（48px）に確定した。発言ごとの段階指定は画像のみに適用する。追加装飾は採用しない。画像と太字の表示名を上段に置き、ハード改行の後に標準文字色の本文を全幅で表示する。発言間は空行で分ける。色付きの点、名前への括弧・左右記号の追加、水平線、背景色、枠線はレンダラーが付加しない。accent_color や decoration などの装飾用設定項目は初版では提供しない。通常の Markdown に利用者が記述した装飾はこの制限の対象外。

## 5. 変換処理

入力 UTF-8 Markdown → トップレベル構文解析 → AST（RawMarkdown / Talk、単一の CharacterRef、side、speaker、任意の size、本文、入力位置） → 設定解決・検証 → 対象レンダラー → 出力 Markdown / HTML。媒体固有の構文はレンダラーのみが生成する。話者の識別・配置、サイズ段階と本文の意味は AST に保持する。サイズの有効値は設定解決時に決定する。通常 Markdown は書き換えない。出力は同一入力・設定・バージョンで再現可能。

実装案: Python 3.11+、src/kakeai_md/ 配下に parser、model、config、validation、renderers、cli。CLI は argparse 等、YAML は安全なローダー、Markdown 構文判定は既存パーサーの利用を検討する。採用依存関係は実装設計で確定する。

## 6. CLI（案）

```bash
kakeai-md validate article.md --characters characters.yaml
kakeai-md render article.md --characters characters.yaml --target qiita -o article.qiita.md
```

出力先なしは標準出力。入力と同じファイルの上書きは禁止。検証失敗時は行番号・原因を標準エラーへ出し、非ゼロ終了、部分的な成果物は書き出さない。入力や設定の変更、公開、ネットワークアクセスはしない。

## 7. 安全性

設定はデータとして読み込み、任意コード実行やテンプレート式評価を禁止。名前・属性は出力先の文脈に応じてエスケープし、URL は HTTPS とホスト名を検証、制御文字・危険なスキームを拒否する。会話本文の HTML を独自サイト向けに出力する場合は別途サニタイズする。通常 Markdown をそのまま通過させる Qiita 出力はサニタイザーではないため、信頼できる原稿を前提とする。

## 8. 受入条件

左右単独、左右同時指定と speaker=both の拒否、単独の無言反応、表情省略、短縮形、複数段落、通常 Markdown 混在、フェンス内リテラル、未知 ID、未閉鎖、重複キー、無効な speaker、危険な URL をテスト。サイズについては五段階、既定値の省略、記事の既定値、明示・短縮記法での上書き、次の発言への非継承、無言反応、未知の段階・数値・空値・重複指定の拒否、表情との独立性、width/height の一致をテストする。Qiita レンダラーが追加の色・記号・罫線を生成しないこと、装飾設定なしで変換できることも確認する。Qiita の実画面で PC / スマートフォン、ライト / ダークを検証し、横スクロール不要の通常会話、明確な発言者、本文の欠落なしを確認する。コード・表の元来の横スクロールは別扱い。

## 9. 未決事項

Qiita の複雑な Markdown を含む発言の出力詳細、配布名の重複確認、ライセンス、依存ライブラリ。v0.1.0 の公開前に決定する。

基本表示仕様は第7回検証後に利用者が承認済み。ライトテーマ、正確な320 / 375 / 390px幅での横スクロール測定、実キャラクター素材での表情判別および実装後の受入試験は残存検証とする。表示仕様の確定は全受入試験の合格や基本仕様全体の凍結を意味しない。
