# G.H.I. コーポレートサイト

株式会社G.H.I.（ブティック型アドバイザリーファーム）のコーポレートサイト。
静的シングルページ（index.html + assets/）。ビルド工程なし。フレームワーク不使用。

## 構成

```
index.html        … サイト本体（HTML/CSS/JSすべて1ファイル）
assets/
  lockup_white.png / lockup_black.png … ヘッダー用ロゴ（マーク+G.H.I.横組み）
  logo_white.png  / logo_black.png   … フルロゴ（マーク+G.H.I.+ラテン語）透過
  mark_white.png  / mark_black.png   … 吹き出しマーク単体 透過
  portrait.jpg    … 代表ポートレート（黒背景）
  tokyo.jpg       … ヒーロー/Contact背景（東京の夕景）
```

## ブランド・トンマナ（厳守）

- **カラー**: オレンジ `#E37221`（柿色・アクセント限定）/ 墨 `#14110E` / 和紙 `#FBF8F3` / 和紙濃 `#F1EBE1` / 罫 `#E0D7C9` / 杏 `#F3BE8E`（夕景由来、暗背景のアクセント）
- **フォント**: 見出し・欧文 = Cormorant Garamond（イタリック多用）/ 本文 = Zen Kaku Gothic New（weight 300基調）
- **ロゴの文字を欧文フォントで打ち直さない**。「G.H.I.」表記が必要な場所は必ずロゴ画像（lockup_*）を使う。テキスト打ちはロゴ専用フォントと差異が出るためNG（過去に指摘あり）
- 文字は少なめ、余白広め、静謐・洗練。装飾過多禁止。番号マーカー（01/02…）は使わない方針に変更済み

## デザインのシグネチャー

- **「継承の糸」**: スクロール後、左端に現れる一本の縦線（.thread）。全セクションを貫く
- 各セクション冒頭の**縦書き和ラベル**（理念・事業・姿勢・実績・代表・概要）がオレンジの結び目（ドット）で糸に結ばれる
- ヒーローとContactで同じ東京夕景を使う**ブックエンド構成**
- ヒーロー写真は主役。オレンジの全面オーバーレイは過去に却下済み（写真が潰れるため）。可読性確保は暗色グラデのみ

## コピー（確定済み・変更時は要確認）

- **ヒーロー**: 「智慧を、紡ぐ。」（読点・句点込みで確定。`.copy`クラスでサイズ調整）
- リード: 「先人が積み重ねてきた知見を、次世代の挑戦者へ。…」
- **Philosophyの趣旨**: 「巨人の肩」= クライアントの歴史の上に立つ、ではなく
  **「先人（自分たち含む）が積み重ねた知見を次世代の起業家へ渡す」**という継承のニュアンス。書き換え時はこの解釈を維持すること

## コンテンツ上の制約（重要）

- **住所は掲載しない**（自宅住所のため。会社概要・フッターとも削除済み。復活させない）
- 代表略歴下の企業名タグ（ピル型）は見た目の理由で削除済み。復活させない
- Track Recordは**業界・領域の抽象表現のみ**（金融・保険/小売・コマース/テクノロジー/ヘルスケア/エンタメ・メディア/海外）。守秘義務のため具体的な企業名・案件名は書かない
- 問い合わせ: `contact@g-h-i.jp`（Google Workspaceエイリアス）。mailtoリンクは件名
  `?subject=【G.H.I.】お問い合わせ`（URLエンコード済み）付き
- Contactセクションには mailto ボタンに加えて Netlify Forms のフォーム（`name="corporate-contact"`、下線だけの入力欄、送信後 `/thanks/`、件名は hidden の `subject` 欄）を併設（2026-11-12）。通知はLPと共通の設定（Any form → contact@g-h-i.jp）
- `thanks/index.html`（送信完了）、`privacy/index.html`（サイト全体のプライバシーポリシー）は本体トンマナの独立ページ

## SEO

- サイト直下に `robots.txt`（AIクローラ許可、/thanks/ 系は除外）、`sitemap.xml`（ページ追加時に更新）、`llms.txt`（AI向けの会社・サービス要約。文言変更時に同期）を設置（2026-11-12）
- LPの `<title>` は検索向けに「中堅・中小企業のAI導入支援（伴走型）｜AIで、会社を強くする。｜株式会社G.H.I.」、`og:title` は共有向けにブランドコピー先頭。LPには Service と FAQPage のJSON-LDを設置（FAQ本文を変えたらJSON-LDも同期）

- title: 「智慧を、紡ぐ。| 株式会社G.H.I. — 新規事業開発・事業戦略アドバイザリー」
- 重点キーワード: 新規事業開発 / 事業戦略 / 海外進出支援 / DX / 経営者コーチング
- OGP・Twitterカード・JSON-LD（ProfessionalService）設定済み
- 正規URL: `https://g-h-i.jp/`（変更時はOGP・canonical・JSON-LDも一括更新）

## アクセス解析（2026-12-07）

- Google アナリティクス 4 を全HTMLページに導入。`<head>` 直後に Google タグ（`GTM-5VW762W8`）。アカウント「G.H.I.」／プロパティ「g-h-i.jp」（muroyama@g-h-i.jp、日本時間・円、Googleへのデータ共有はすべてオフ）
- **ページを新設したら同じタグを `<head>` 直後に入れる**
- プライバシーポリシー2本（`privacy/index.html`、`ax/privacy.html`）の「9. アクセス解析ツールの利用」で利用を明示。計測ツールを変えたら両方を同期
- Netlify の Web Analytics は未使用（Freeプランは保持1日のため）

## 技術メモ

- レスポンシブ: 1100px（糸・縦書きラベル切替）/ 1024px / 860px（モバイルナビ）
- `prefers-reduced-motion` 対応済み。壊さないこと
- ヘッダーはスクロールで透明→和紙背景に切替、ロゴも white⇔black ロックアップをJSで差替
- 修正後は必ずデスクトップ(1440px)とモバイル(390px)の両方で表示確認

## デプロイ

- ホスティング: Netlify（GitHubリポジトリ連携 / mainへのpushで自動デプロイ）
- ドメイン: g-h-i.jp（さくらインターネットで取得、DNSでNetlifyへ向ける）

## AI導入支援サービスLP（/ax/）

- `ax/index.html`（LP本体）、`ax/privacy.html`、`ax/thanks/index.html`（送信完了。フォルダ形式にしないとNetlifyが既定の英語ページを出す）、`ax/images/`（AI生成写真のWebP、OG画像）。2026-11-12公開
- トンマナは本体と別（白地・ネイビー `#1A2B4A`・オレンジ `#E37222`、Noto Sans JP＋Georgia）。本体の和紙・Cormorantは使わない
- 本体側は Services セクション末尾の誘導バナー（`.svc-ax`）だけ。LP修正で本体の他の箇所を触らない
- 問い合わせフォームは Netlify Forms（`name="ax-contact"`、ハニーポット `bot-field`、送信後 `/ax/thanks/`、件名は hidden の `subject` 欄）。通知先は contact@g-h-i.jp（Netlify Forms → Submission notifications で設定済み、2026-11-12）
- 文言・構成の正本はClaudeプロジェクト「地方AXプロジェクト」の `claude/LP_構成案_v2_20261111.md`
- 写真には「AIによるイメージ」の注記を付ける。モデルケースの数値（削減時間・割合）は載せない
- **資料ダウンロード導線（2026-11-18）**: LPのCTAは「資料をダウンロードする」（主・オレンジ）＋「初回相談（60分・無料）」（副）の2ボタン構成。`ax/download/index.html`（会社名・役職・氏名・メール＋同意チェックで送信可、Netlify Forms `name="ax-download"`）→ `ax/download/thanks/index.html`（自動ダウンロード＋「初回相談に申し込む」で `/ax/#contact` へ戻すループ）。PDFは `ax/docs/GHI_AX_service_guide_k7m2q9.pdf`（中身は「中小企業のための AI導入活用ガイド」2026-11-30版・17ページ。推測されにくい名前。差し替え時は同名で上書きし、`ax/download/index.html` の「資料の内容」も同期）。`/ax/docs/` と `/ax/download/thanks/` は robots.txt で除外し `_headers` で noindex
