---
name: media-collector
description: YouTube等の動画制作用に画像・動画素材をマルチソースから一括検索・ダウンロード・フォルダ整理し、既存スキル連携でトレンド調査・サムネイル生成・SEO最適化まで対応する素材収集スキル
version: "1.0"
author: yu01
---

# Media Collector（メディア素材収集）

## Overview

YouTube動画制作に必要な素材（画像・動画・音声）を複数プラットフォームから一括検索・ダウンロード・整理するスキル。
既存スキルと連携してトレンド調査・サムネイル生成・SEO最適化まで一気通貫で対応する。

## 使用方法

```
/media-collector                    # フルフロー（全Phase実行）
/media-collector search 猫 かわいい  # Phase 3のみ（検索だけ）
/media-collector trend AI動画編集    # Phase 2のみ（トレンド調査）
/media-collector thumbnail          # Phase 6のみ（サムネイル生成）
```

## API設定ガイド

```bash
# 無料APIキーの取得先
# Pexels:   https://www.pexels.com/api/
# Pixabay:  https://pixabay.com/api/docs/
# Unsplash: https://unsplash.com/developers

# 環境変数に設定
export PEXELS_API_KEY="your_key"
export PIXABAY_API_KEY="your_key"
export UNSPLASH_ACCESS_KEY="your_key"

# オプション（Apify連携）
export APIFY_TOKEN="your_token"

# オプション（Grok/xAI連携）
export XAI_API_KEY="your_key"
```

- APIキーが未設定のソースは自動スキップ
- 最低限 WebSearch + WebFetch だけでも動作可能（APIキーゼロでもOK）

## 前提ツール

- `curl` — ダウンロード（macOS標準搭載）
- `yt-dlp` — YouTube動画ダウンロード（`brew install yt-dlp`）
- 連携スキルに必要なツールはそのスキルのガイドに従う

## 実行フロー（7フェーズ）

---

### Phase 1: 要件ヒアリング

AskUserQuestion を使って以下を確認する。不足情報があれば最初に聞く。

1. **テーマ/キーワード**: 検索したいテーマやキーワード（例: 「猫 かわいい」「AI 未来」）
2. **素材タイプ**: 画像 / 動画 / 音声 / すべて（デフォルト: すべて）
3. **用途**: サムネイル / B-Roll / オーバーレイ / BGM / 効果音 / 全般（デフォルト: 全般）
4. **保存先ディレクトリ**: 素材を保存するパス（デフォルト: `./media-assets/{テーマ名}/`）
5. **連携スキル**: Phase 2, 6, 7 で使うオプションスキルの選択

実行モードが `search`, `trend`, `thumbnail` の場合は該当フェーズのみ実行し、他をスキップする。

---

### Phase 2: トレンド & キーワード調査（オプション）

以下のスキルを**オプション**で呼び出し、検索キーワードを強化する。

| 連携スキル | 用途 | 呼び出し方法 |
|-----------|------|-------------|
| `/x-trend-research` | X/Twitterでリアルタイムトレンドを調査し、旬なキーワードを追加 | Skill tool で `x-trend-research` を呼び出す |
| `/keyword-research` | 検索ボリューム・意図に基づくキーワード拡張 | Skill tool で `keyword-research` を呼び出す |
| `/research` | Gemini CLIでテーマの深掘り調査（競合分析等） | Skill tool で `research` を呼び出す |

**手順:**

1. ユーザーが選択した連携スキルを順番に実行する
2. 各スキルの出力からキーワード候補を抽出する
3. 「推奨検索キーワードリスト」を生成してユーザーに提示する
4. AskUserQuestion で最終的に使用するキーワードを確認する

---

### Phase 3: マルチソース検索

以下のソースから**Task エージェント並列実行**で検索する。APIキーが未設定のソースは自動スキップする。

| ソース | 方法 | 素材タイプ | APIキー |
|--------|------|-----------|---------|
| **Pexels** | Pexels API (`curl`) | 画像・動画 | `PEXELS_API_KEY`（無料） |
| **Pixabay** | Pixabay API (`curl`) | 画像・動画・音楽 | `PIXABAY_API_KEY`（無料） |
| **Unsplash** | Unsplash API (`curl`) | 画像 | `UNSPLASH_ACCESS_KEY`（無料） |
| **Google画像** | WebSearch + WebFetch | 画像（参照リンク） | 不要 |
| **YouTube** | `yt-dlp --dump-json` | 動画メタデータ | 不要 |
| **Pinterest** | WebSearch + WebFetch | 画像（参照リンク） | 不要 |
| **YouTube (Apify)** | `/apify-lead-generation` 連携 | チャンネル・動画データ | `APIFY_TOKEN` |

#### API検索コマンド

**Pexels（画像）:**
```bash
curl -s -H "Authorization: $PEXELS_API_KEY" \
  "https://api.pexels.com/v1/search?query=KEYWORD&per_page=10&locale=ja-JP" | jq '.photos[] | {id, width, height, alt, url: .src.original, photographer, photographer_url}'
```

**Pexels（動画）:**
```bash
curl -s -H "Authorization: $PEXELS_API_KEY" \
  "https://api.pexels.com/videos/search?query=KEYWORD&per_page=10" | jq '.videos[] | {id, width, height, url: .video_files[0].link, user: .user.name, user_url: .user.url, duration}'
```

**Pixabay（画像）:**
```bash
curl -s "https://pixabay.com/api/?key=$PIXABAY_API_KEY&q=KEYWORD&per_page=10&lang=ja&image_type=photo" | jq '.hits[] | {id, tags, webformatURL, largeImageURL, imageWidth, imageHeight, user, userImageURL, pageURL}'
```

**Pixabay（動画）:**
```bash
curl -s "https://pixabay.com/api/videos/?key=$PIXABAY_API_KEY&q=KEYWORD&per_page=10&lang=ja" | jq '.hits[] | {id, tags, duration, videos: .videos.large, user, userImageURL, pageURL}'
```

**Pixabay（音楽）:**
```bash
curl -s "https://pixabay.com/api/?key=$PIXABAY_API_KEY&q=KEYWORD&per_page=10&media_type=music" | jq '.hits[]'
```

**Unsplash:**
```bash
curl -s -H "Authorization: Client-ID $UNSPLASH_ACCESS_KEY" \
  "https://api.unsplash.com/search/photos?query=KEYWORD&per_page=10" | jq '.results[] | {id, alt_description, width, height, url: .urls.regular, full_url: .urls.full, user_name: .user.name, user_link: .user.links.html, download_location: .links.download_location}'
```

**YouTube（yt-dlp メタデータ検索）:**
```bash
yt-dlp --dump-json --flat-playlist "ytsearch10:KEYWORD" 2>/dev/null | jq '{id, title, url, duration, channel, channel_url, view_count}'
```

**Google画像・Pinterest:**
WebSearch ツールで `"KEYWORD site:pinterest.com"` や `"KEYWORD 素材 フリー"` を検索し、WebFetch で詳細を取得する。

#### 検索結果の表示

各ソースから最大10件ずつ候補を取得し、以下のMarkdownテーブルで一覧表示する:

```markdown
| # | タイトル/説明 | ソース | タイプ | 解像度 | ライセンス | プレビューURL |
|---|-------------|--------|--------|--------|-----------|-------------|
| 1 | Cute cat... | Pexels | 画像 | 1920x1080 | Pexels License (商用OK) | https://... |
| 2 | Cat video... | Pixabay | 動画 | 1920x1080 | Pixabay License (商用OK) | https://... |
| 3 | Kitten...   | Unsplash | 画像 | 4000x3000 | Unsplash License (商用OK) | https://... |
```

ライセンス情報を必ず明示する（商用利用可 / CC / 要帰属表示）。

---

### Phase 4: 選択 & ダウンロード

1. AskUserQuestion で候補一覧からダウンロード対象を選択してもらう
2. 素材タイプに応じてダウンロードを実行する

**画像ダウンロード:**
```bash
curl -L -o "{保存先}/images/{カテゴリ}/{ソース}_{id}.{ext}" "DOWNLOAD_URL"
```

**動画ダウンロード（YouTube CC素材）:**
```bash
yt-dlp -o "{保存先}/videos/broll/%(title)s.%(ext)s" --format "bestvideo[ext=mp4]+bestaudio[ext=m4a]/best[ext=mp4]" "VIDEO_URL"
```

**Unsplash ダウンロード（API規約準拠: download_location にリクエストを送る）:**
```bash
curl -s -H "Authorization: Client-ID $UNSPLASH_ACCESS_KEY" "DOWNLOAD_LOCATION_URL" > /dev/null
curl -L -o "{保存先}/images/{カテゴリ}/unsplash_{id}.jpg" "FULL_URL"
```

**Webスクレイピング（JSレンダリング必要時）:**
`/playwright-local` スキルを連携して、JavaScriptレンダリングが必要なサイトからも素材を取得可能。

ダウンロード進捗を逐次報告する。

---

### Phase 5: フォルダ整理 & メタデータ生成

#### フォルダ構造

```bash
mkdir -p "{保存先}/images/thumbnails" "{保存先}/images/backgrounds" "{保存先}/images/overlays" \
         "{保存先}/videos/broll" "{保存先}/videos/clips" \
         "{保存先}/audio/bgm" "{保存先}/audio/sfx" \
         "{保存先}/references"
```

最終的なフォルダ構造:
```
{保存先}/
├── images/
│   ├── thumbnails/     # サムネイル用
│   ├── backgrounds/    # 背景画像
│   └── overlays/       # オーバーレイ
├── videos/
│   ├── broll/          # B-Roll素材
│   └── clips/          # その他動画クリップ
├── audio/
│   ├── bgm/            # BGM
│   └── sfx/            # 効果音
├── references/         # 参考リンク集（DL不可素材）
└── metadata.json       # 全素材のメタデータ
```

ダウンロードした素材を用途に応じて適切なサブフォルダに分類する。

#### metadata.json の生成

以下の構造で `metadata.json` を生成する:

```json
{
  "project": "プロジェクト名（テーマから生成）",
  "collected_at": "ISO 8601形式のタイムスタンプ",
  "keywords": ["キーワード1", "キーワード2"],
  "trend_context": "Phase 2のトレンド調査結果（実施した場合）",
  "assets": [
    {
      "filename": "pexels_12345.jpg",
      "source": "Pexels",
      "original_url": "https://...",
      "license": "Pexels License (Free, commercial OK)",
      "author": "John Doe",
      "author_url": "https://...",
      "resolution": "1920x1080",
      "type": "image",
      "category": "backgrounds",
      "tags": ["cat", "cute", "animal"]
    }
  ],
  "references": [
    {
      "title": "参考にした画像",
      "source": "Pinterest",
      "url": "https://...",
      "note": "デザイン参考用"
    }
  ]
}
```

---

### Phase 6: サムネイル & ビジュアル生成（オプション）

収集した素材を使ってサムネイルやビジュアルを生成する。以下のスキルを連携する。

| 連携スキル | 用途 |
|-----------|------|
| `/mockup` | 収集した素材を使ってPlaywright経由でYouTubeサムネイル画像を生成（HTML/Tailwind → PNG） |
| `/frontend-design` | サムネイルのデザインパターン提案・高品質UI生成 |
| `/remotion-best-practices` | React(Remotion)でプログラマティックに動画テンプレートやアニメーション付きサムネイルを生成 |

**手順:**

1. 収集素材の中から背景画像を選ぶ
2. テキスト（動画タイトル等）とロゴを重ねたサムネイルHTMLを生成する
3. Skill tool で `/mockup` を呼び出し、PNG としてレンダリングする
4. 複数バリエーション（A/Bテスト用）を一括生成可能

**YouTubeサムネイル仕様:**
- サイズ: 1280x720px
- アスペクト比: 16:9
- フォーマット: PNG or JPG
- ファイルサイズ: 2MB以下

---

### Phase 7: SEO & コンテンツ最適化（オプション）

収集した素材に基づいて動画のメタデータを最適化する。以下のスキルを連携する。

| 連携スキル | 用途 |
|-----------|------|
| `/seo-geo` | 動画タイトル・説明文のSEO/GEO最適化、VideoObject構造化データ生成 |
| `/content-creator` | 動画説明文、ハッシュタグ、SNS告知文を生成 |
| `/media-writer` | YouTube動画をX/Twitter、Reddit、LinkedIn等で告知する際のプラットフォーム別最適化 |
| `/content-strategy` | シリーズ動画の企画・コンテンツカレンダー生成 |

**手順:**

1. Skill tool で `/seo-geo` を呼び出し、動画タイトル・説明文・タグを最適化する
2. Skill tool で `/content-creator` を呼び出し、説明文・ハッシュタグ・SNS告知文を生成する
3. JSON-LD VideoObject スキーマを生成する:

```json
{
  "@context": "https://schema.org",
  "@type": "VideoObject",
  "name": "動画タイトル",
  "description": "動画の説明文",
  "thumbnailUrl": "サムネイルURL",
  "uploadDate": "アップロード日",
  "duration": "PT10M30S",
  "contentUrl": "動画URL",
  "embedUrl": "埋め込みURL",
  "keywords": "キーワード1, キーワード2"
}
```

4. Skill tool で `/media-writer` を呼び出し、プラットフォーム別の告知文を生成する
5. Skill tool で `/content-strategy` を呼び出し、シリーズ企画やカレンダーを生成する

---

## エラーハンドリング

| エラー | 対応 |
|--------|------|
| APIキー未設定 | そのソースをスキップし、利用可能なソースで続行。最低限 WebSearch + WebFetch で動作する |
| `yt-dlp` 未インストール | `brew install yt-dlp` を案内し、YouTube検索をスキップ |
| ダウンロード失敗 | リトライ1回。失敗時はURLを references/ に記録して続行 |
| API レート制限 | 待機後にリトライ。それでも失敗したらスキップして報告 |
| 検索結果ゼロ | キーワードを英語に変換して再検索を提案 |

## Hand-off

素材収集が完了したら:
- `/mockup` でサムネイル画像を生成
- `/seo-geo` で動画メタデータを最適化
- `/content-creator` で説明文・SNS告知文を生成
- `/content-strategy` でシリーズ企画を立案
