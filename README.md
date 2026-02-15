# media-collector

YouTube動画制作用の素材を複数プラットフォームから一括検索・ダウンロード・整理する Claude Code スキル。

## Features

- **マルチソース検索**: Pexels / Pixabay / Unsplash / Google / YouTube / Pinterest から並列検索
- **自動ダウンロード**: 画像は `curl`、動画は `yt-dlp` で一括DL
- **フォルダ整理**: 用途別（サムネイル / B-Roll / BGM 等）に自動分類
- **メタデータ管理**: `metadata.json` でライセンス・出典・タグを一元管理
- **既存スキル連携**: トレンド調査 → 素材収集 → サムネイル生成 → SEO最適化まで一気通貫

## Install

```bash
npx skills add <your-github-username>/media-collector-skill@media-collector
```

## Usage

```
/media-collector                    # フルフロー（全7Phase実行）
/media-collector search 猫 かわいい  # 検索だけ
/media-collector trend AI動画編集    # トレンド調査だけ
/media-collector thumbnail          # サムネイル生成だけ
```

## Requirements

- `curl` (macOS標準搭載)
- `yt-dlp` (`brew install yt-dlp`)

## API Keys (Optional)

APIキーを設定すると対応ソースからの検索が有効になります。未設定でも WebSearch + WebFetch + yt-dlp で動作します。

```bash
export PEXELS_API_KEY="your_key"      # https://www.pexels.com/api/
export PIXABAY_API_KEY="your_key"     # https://pixabay.com/api/docs/
export UNSPLASH_ACCESS_KEY="your_key" # https://unsplash.com/developers
export APIFY_TOKEN="your_token"       # https://apify.com/ (optional)
export XAI_API_KEY="your_key"         # https://x.ai/ (optional)
```

## Workflow

```
Phase 1: 要件ヒアリング（テーマ・素材タイプ・用途）
Phase 2: トレンド & キーワード調査（オプション）
Phase 3: マルチソース並列検索
Phase 4: 選択 & ダウンロード
Phase 5: フォルダ整理 & metadata.json 生成
Phase 6: サムネイル生成（オプション）
Phase 7: SEO最適化（オプション）
```

## Output Structure

```
media-assets/{テーマ}/
├── images/
│   ├── thumbnails/
│   ├── backgrounds/
│   └── overlays/
├── videos/
│   ├── broll/
│   └── clips/
├── audio/
│   ├── bgm/
│   └── sfx/
├── references/
└── metadata.json
```

## Optional Skill Integrations

| Skill | Phase | Purpose |
|-------|-------|---------|
| `/x-trend-research` | 2 | X/Twitter trend research |
| `/keyword-research` | 2 | Keyword expansion |
| `/research` | 2 | Deep research via Gemini CLI |
| `/mockup` | 6 | Thumbnail generation (HTML → PNG) |
| `/frontend-design` | 6 | Design pattern suggestions |
| `/remotion-best-practices` | 6 | Programmatic video templates |
| `/seo-geo` | 7 | SEO/GEO optimization |
| `/content-creator` | 7 | Description & hashtag generation |
| `/media-writer` | 7 | Platform-specific content |
| `/content-strategy` | 7 | Content calendar planning |

## License

MIT
