# ChemistryTimes 化學時報

內部電子報系統。Go + MongoDB，文章以 iframe 嵌入瀏覽。

## Quick Start

```bash
# Option 1: Docker Compose (recommended, zero setup)
docker compose up -d --build
# → http://localhost:17171/chemistry-times

# Option 2: Local Go + MongoDB via Make
make run
# → starts MongoDB in Docker, runs Go app with .env loaded

# Option 3: Manual
cp .env.example .env          # edit API_KEY if needed
docker run -d -p 27017:27017 mongo:7
go run .
```

## Commands

```bash
make setup        # create .env from .env.example (if not exists)
make run          # start MongoDB + run Go app
make build        # compile binary
make mongo        # start MongoDB only
make mongo-stop   # stop MongoDB
make mongo-clean  # remove MongoDB container + data
docker compose up -d --build   # full stack via Docker
docker compose down            # stop all
```

## Architecture

```
main.go                        # Gin router + MongoDB init
internal/
  model/article.go             # Article struct (title, url, created_at)
  repository/article.go        # articles collection CRUD + pagination
  repository/game_article.go   # game_articles collection (same logic)
  handler/article.go           # HTTP handlers for /chemistry-times
  handler/game_article.go      # HTTP handlers for /chemistry-game-times
  handler/upload.go            # File upload handler
web/
  templates/                   # Go HTML templates
  static/                      # CSS + JS
    articles/                  # Uploaded article HTML files (nested by YYYY/MM/)
      TEMPLATE.html            # Base template for new articles
      2026/03/                  # Example: March 2026 articles
```

Two channels share the same Article model but use separate collections:
- `/chemistry-times` → `articles`
- `/chemistry-game-times` → `game_articles`

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `MONGO_URI` | `mongodb://localhost:27017` | MongoDB connection string |
| `DB_NAME` | `chemistrytimes` | Database name |
| `PORT` | `17171` | Server port |
| `API_KEY` | *(required)* | API key for mutation endpoints (POST/PATCH/DELETE) |

## API

All endpoints are under `/chemistry-times/api` and `/chemistry-game-times/api`:
- `GET /articles?page=1&limit=10` — List (newest first)
- `POST /articles` — Create (`{"title":"...","url":"...","date":"YYYY-MM-DD"}`) — requires `X-API-Key` header
- `GET /articles/:id` — Get by ID
- `PATCH /articles/:id` — Update — requires `X-API-Key` header
- `DELETE /articles/:id` — Delete — requires `X-API-Key` header
- `POST /upload` — Upload article HTML file (multipart form, field: `file`) — requires `X-API-Key` header

## Upload

Use the publish script to upload and register an article in one step:

```bash
API_KEY=your-key ./scripts/publish-article.sh <file> <title> <date> [BASE_URL]

# Example
API_KEY=your-key ./scripts/publish-article.sh web/static/articles/2026/03/chemistry-times-20260325.html "化學時報 2026-03-25" 2026-03-25
```

The script handles upload + MongoDB registration automatically. Do not call the APIs manually.

## Article Template

New articles use `web/static/articles/TEMPLATE.html` as the base. Copy and fill in `{{placeholders}}`.

Sections (in order):

| Section | CSS class | Color | Content |
|---------|-----------|-------|---------|
| AI 動態 | `ai` | indigo | AI 新資訊、模型發布、AI 產業動態 |
| 技術發展 | `tech` | cyan | 軟硬體技術趨勢、開源專案、開發工具 |
| 遊戲產業 | `gaming` | rose | 遊戲產業發展、平台動態、市場趨勢 |
| 軟體職缺 | `jobs` | emerald | 軟體業 PM / 技術缺、就業市場變化 |
| 資金動向 | `capital` | amber | 融資、併購、全球資金流向 |
| 快訊 | (any above) | — | 各類短訊，tag 用對應分類的 class |

Each section supports Deep Dive (full `article-card`) and Brief (`brief-card`) formats.

## Gotchas

- `docker-compose.yml` port must match `PORT` env var (default 17171)
- Mutation APIs (POST/PATCH/DELETE) require `X-API-Key` header; GET endpoints are public
- Frontend is vanilla JS served by Go templates, not a separate build step
- Article URLs use relative paths with year/month nesting (e.g., `/chemistry-times/static/articles/2026/03/chemistry-times-20260319.html`)

## 權限不放環境變數

- 「誰可以做什麼」一律由資料或角色權限決定，例如後台的管理員角色、帳號上的權限欄位。不准用環境變數決定，像在環境變數放使用者 ID、email、管理員名單、核可人名單，都算違規。
- 功能開關（例如 dry_run、`*_ENABLED`）、金鑰、連線設定不算權限，不受這條限制。
- 用一把共用 token 代表管理員或操作者身分的寫法，要在 PR 內文標出來，交審查者判斷。
- 預設不允許。只有先天受限、暫時做不到資料權限的專案可以先這樣做，而且 PR 內文要寫明：為什麼做不到、影響哪些權限、之後改成資料或角色權限的計畫和時間點。沒寫就退回。
- 審查看到違規一律退回。

## 審查清單

- [ ] 沒有用環境變數決定誰可以做什麼（使用者 ID、email、管理員或核可人名單）；權限來自資料或角色。例外要有 PR 內文的理由和收尾計畫，沒有就退回。共用 token 當管理員或操作者身分要標出來。
