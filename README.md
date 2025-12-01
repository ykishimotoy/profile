# AIサムライ 岸本悠佑 - ポートフォリオサイト

札幌のAIサムライ、岸本悠佑の自己紹介ウェブサイト

## 概要

このサイトは、AIと伝統を融合させる岸本悠佑の活動を紹介する1ページのポートフォリオサイトです。

### コンセプト
- **炎と和のモチーフ**: 日本刀の鍔、炎のアニメーション、和紙テクスチャ
- **モダンデザイン**: 洗練されたUI/UXと高度なアニメーション
- **レスポンシブ対応**: PC、タブレット、スマホすべてに対応
- **パフォーマンス重視**: 軽量で高速な表示

## 特徴

### デザイン
- 🔥 炎のパーティクルアニメーション（Canvas）
- 📜 和紙テクスチャ背景（CSS）
- 🎨 赤〜オレンジ〜ゴールドのカラーパレット
- ✨ スムーズなスクロールアニメーション
- 📱 完全なレスポンシブデザイン

### 技術スタック
- **HTML5**: セマンティックマークアップ
- **CSS3**:
  - CSS Variables
  - Flexbox / Grid Layout
  - アニメーション
  - グラデーション
- **Vanilla JavaScript**:
  - Canvas API（パーティクルアニメーション）
  - Intersection Observer API（スクロールトリガー）
  - カウントアップアニメーション

## ファイル構造

```
profile4/
├── index.html          # メインHTMLファイル
├── css/
│   └── style.css      # メインCSSファイル
├── js/
│   └── main.js        # メインJavaScriptファイル
├── images/            # 画像フォルダ
│   └── README.md      # 必要な画像リスト
├── flow.md            # サイト構成フロー
├── todo.md            # タスクリスト
├── requirements.md    # 仕様書
└── README.md          # このファイル
```

## 起動方法

### 1. ローカルサーバーで起動（推奨）

#### Python（Python 3がインストールされている場合）
```bash
cd /Users/Yusuke/AI/study/profile4
python3 -m http.server 8000
```

ブラウザで `http://localhost:8000` を開く

#### Node.js（http-serverを使用）
```bash
npm install -g http-server
cd /Users/Yusuke/AI/study/profile4
http-server
```

ブラウザで表示されたURLを開く

#### VS Code（Live Server拡張機能）
1. VS Codeで `index.html` を開く
2. 右クリック → "Open with Live Server"

### 2. ブラウザで直接開く

```bash
open /Users/Yusuke/AI/study/profile4/index.html
```

または、Finderでindex.htmlをダブルクリック

## セクション構成

1. **ヒーローセクション**: AIサムライとしての第一印象
2. **ミッション**: 3つの柱（コミュニティ、教育、イベント）
3. **実績**: 数字で見る影響力とタイムライン
4. **専門領域**: 4つの専門分野（コンサル、コミュニティ、教育、コンテンツ）
5. **バックグラウンド**: 武道・伝統文化とビジネス・テクノロジー
6. **活動フィールド**: 札幌を拠点とした多様な活動範囲
7. **メディア**: Zenn、X、Discord、メディア取材実績
8. **パーソナリティ**: 人となりと世界観
9. **コンタクト**: 問い合わせとSNSリンク
10. **フッター**: コピーライトとサイトマップ

## 画像について

現在、画像パスは設定済みですが、実際の画像ファイルは配置されていません。
必要な画像のリストは `images/README.md` をご確認ください。

### 必要な主要画像
- プロフィール写真（profile.png）
- 鍔アイコン（tsuba-icon.png）
- 各種セクションアイコン
- SNSロゴ

画像がなくても、サイトのレイアウトとデザインは完全に確認できます。

## カスタマイズ

### カラーパレットの変更
`css/style.css` の `:root` セクションで色を変更できます：

```css
:root {
    --color-flame-deep: #8B0000;
    --color-flame-red: #C41E3A;
    --color-flame-orange: #FF4500;
    --color-flame-gold: #D4AF37;
    /* ... */
}
```

### コンテンツの更新
`index.html` の各セクションを直接編集してください。

### アニメーションの調整
`js/main.js` でアニメーションのパラメータを調整できます。

## ブラウザ対応

- Chrome（最新版）
- Firefox（最新版）
- Safari（最新版）
- Edge（最新版）

## パフォーマンス最適化

- 画像の遅延読み込み
- CSSアニメーションの最適化
- モバイルファースト設計
- 軽量なVanilla JavaScript

## アクセシビリティ

- セマンティックHTML
- ARIAラベル
- キーボードナビゲーション対応
- 適切なコントラスト比

## デプロイ

このサイトは静的サイトなので、以下のサービスで簡単にデプロイできます：

- **GitHub Pages**: リポジトリをプッシュしてPages設定を有効化
- **Netlify**: ドラッグ&ドロップでデプロイ
- **Vercel**: GitHubリポジトリと連携
- **Cloudflare Pages**: 高速CDN配信

### GitHub Pagesへのデプロイ例

```bash
# Gitリポジトリを初期化（まだの場合）
git init
git add .
git commit -m "Initial commit: AI Samurai Portfolio"

# GitHubリポジトリにプッシュ
git remote add origin https://github.com/yourusername/ai-samurai-portfolio.git
git push -u origin main

# GitHub Pages設定
# Settings > Pages > Source: main branch
```

## ライセンス

© 2024 Yusuke Kishimoto - AIサムライ. All rights reserved.

## お問い合わせ

サイトに関するご質問やフィードバックは、コンタクトセクションからお気軽にどうぞ。

---

**制作**: Claude Code + Yusuke Kishimoto
**最終更新**: 2024年12月
