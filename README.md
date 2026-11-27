# KakeaiMD

キャラクターの表情と掛け合いを表現する、媒体非依存の Markdown 拡張・変換ツール。

> A Markdown extension for expressive character dialogues across publishing platforms.

## 開発状況

基本仕様の策定および Qiita 表示検証の段階です。CLI は未実装です。

- [基本仕様書](docs/basic-spec.md)
- [Qiita 表示検証](docs/verification/qiita.md)
- [Qiita 貼り付け用検証原稿](examples/qiita-preview.md)

## 記述例

```markdown
:::talk left=alice:normal
まずはデータを確認しましょう。
:::

:::talk right=bob:smile
準備できたよ！
:::

:::talk left=alice:surprised right=bob:surprised
えっ！？
:::
```

## 方針

Python による独立した変換ツールを想定し、最初は Qiita に対応する。特定のキャラクター、AI エンジン、投稿サービスのアカウントに依存しない。
