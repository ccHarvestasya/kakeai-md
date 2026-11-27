# KakeaiMD

キャラクターの表情と掛け合いを表現する、媒体非依存の Markdown 拡張・変換ツール。

> A Markdown extension for expressive character dialogues across publishing platforms.

## 開発状況

Qiita 向け基本表示仕様は確定済みです。基本仕様全体の整合性レビュー・凍結、残存表示検証、CLI の実装は今後の工程です。

- [基本仕様書](docs/basic-spec.md)
- [Qiita 表示検証](docs/verification/qiita.md)
- [Qiita 五段階サイズ混在検証原稿](examples/qiita-preview-round7.md)

## 記述例

```markdown
:::talk left=alice:normal
まずはデータを確認しましょう。
:::

:::talk right=bob:smile
準備できたよ！
:::

:::talk left=alice:surprised size=xl
えっ！？
:::

:::talk right=bob:confused speaker=none size=sm
:::
```

1 ブロックに一人のキャラクターを表示します。同時発言は扱わず、複数人の掛け合いは連続するブロックで表現します。

標準画像サイズは `md`（48px）。記事の `display.icon_size` と、発言ごとの `size` で `xs`（32px）、`sm`（40px）、`md`（48px）、`lg`（56px）、`xl`（64px）を指定できます。表情とサイズは独立しており、省略した場合は記事の既定値が適用されます。

Qiita では画像と太字の名前を上段に表示し、本文は全幅で表示します。キャラクター別のカラー設定や追加装飾は不要です。

## 方針

Python による独立した変換ツールを想定し、最初は Qiita に対応する。特定のキャラクター、AI エンジン、投稿サービスのアカウントに依存しない。
