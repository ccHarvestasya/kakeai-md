# KakeaiMD 基本仕様書

- 仕様バージョン: 0.1.0-draft
- 作成日: 2026-11-28
- 状態: 基本設計案（Qiita 実機検証前）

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

:::talk left=alice:surprised right=bob:surprised
えっ！？
:::

:::talk left=alice:serious right=bob:confused speaker=left
このデータだけでは判断できません。
:::

:::talk left=alice:thinking right=bob:normal speaker=none
:::

:::talk bob:smile
次に進もう！
:::
```

### 2.1 構文

- 開始は行頭の `:::talk` と半角スペース。終了は行頭の `:::` 単独行。行末の空白は許容する。
- 明示記法: `left=ID[:EXPRESSION]` と `right=ID[:EXPRESSION]` のうち最低一つ、および任意の `speaker=left|right|both|none`。順序は任意。キーの重複、未知のキー、未知の値はエラー。
- 短縮記法: `:::talk ID[:EXPRESSION]`。キャラクター設定の default_side を採用する。明示記法との混在は不可。
- ID と EXPRESSION は ASCII の小文字英数字、ハイフン、アンダースコア（先頭は小文字、パターン [a-z][a-z0-9_-]*）。
- 表情省略時はキャラクターの default_expression（未設定なら normal）。
- speaker 省略時は一人ならその側、二人なら both。both は両側が必須。left/right は対応側が必須。none は本文が空でなければエラー。発言時は空白のみの本文を拒否。同じ ID の両側指定は初版では拒否。
- 1 ブロックに最大二人。双方が発言する場合は同一本文を同時に発言する。別々の台詞は二ブロックで表現する。
- 反応のみのキャラクターを表示可能。speaker=none は無言の場面とする。画像の向きは自動反転しない。

### 2.2 Markdown との共存

通常の Markdown（見出し、表、グラフ、数式、コード等）をブロック外に保持する。会話本文は複数段落、強調、リンク、インラインコード、リスト、コードフェンス、表を許容するが、レンダラーによる表示差は許容する。Qiita 固有の拡張を保持するため、会話内の高度な Markdown を再解釈して消失させない。コードフェンス内の :::talk / ::: はリテラル。会話はトップレベルのみ（引用、リスト、HTMLブロック、インデントコード内では開始しない）。会話のネストと閉じ忘れはエラー。本文中のリテラル終了行はバックスラッシュでエスケープできる（`\:::`）。通常部分は BOM なし UTF-8、元の改行や内容を可能な限りそのまま保持する。

## 3. キャラクター設定

記事の内容から独立した YAML ファイルを用いる。設定ファイルのパスを CLI から指定する。次は例（URL はプレースホルダー）。

```yaml
version: 1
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
- 推奨画像は正方形 PNG（透過任意）、表示基準 48px。表示名を必ず併記し、画像が表示されなくても話者が識別できる。

## 4. 表示モデル

- 各会話ブロックの上段にキャラクター画像と名前、下段に本文。左は左寄せ、右は右寄せ、同時発言は左右両端＋中央の本文領域。
- 本文は LINE 風の左右非対称配置を理想とする。短文は内容幅、長文は最大幅 85% 程度。左の余白は右側、右の余白は左側、同時発言は左右に均等。本文そのものは原則左揃え。無言反応は発言者を明記し、画像だけで話者を誤認させない。
- 背景、角丸、幅、吹き出しの突起、ダークモードは媒体依存。色だけで話者を区別しない。スマートフォンの可読性を優先し、配置が保持できない場合も氏名・発言・表情画像の情報を維持する。
- Qiita は [表示検証](verification/qiita.md) に従い、キャラクター情報と本文を分離する安全なフォールバックを持つ。固定幅の左右画像列で本文を挟まない。表示検証の合格前は 85% 幅や右寄せを保証しない。

## 5. 変換処理

入力 UTF-8 Markdown → トップレベル構文解析 → AST（RawMarkdown / Talk、左右の CharacterRef、speaker、本文、入力位置） → 設定解決・検証 → 対象レンダラー → 出力 Markdown / HTML。媒体固有の構文はレンダラーのみが生成する。話者の識別・配置と本文の意味は AST に保持する。通常 Markdown は書き換えない。出力は同一入力・設定・バージョンで再現可能。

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

左右単独、同時発言、無言反応、表情省略、短縮形、複数段落、通常 Markdown 混在、フェンス内リテラル、未知 ID、未閉鎖、重複キー、無効な speaker、危険な URL をテスト。Qiita の実画面で PC / スマートフォン、ライト / ダークを検証し、横スクロール不要の通常会話、明確な発言者、本文の欠落なしを確認する。コード・表の元来の横スクロールは別扱い。

## 9. 未決事項

Qiita の最終 HTML テンプレート、厳密な幅の再現可否、コード・表を含む発言の表示、配布名の重複確認、ライセンス、依存ライブラリ。v0.1.0 の公開前に決定する。
