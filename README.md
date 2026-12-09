# Stacks 繁中筆記

這是 [youngmanriverside](https://github.com/youngmanriverside) 的公開筆記倉庫，用 GitHub Pages 發布繁體中文長文，讓人和 AI 代理都容易讀。

內容是**個人整理，不是 Stacks 官方立場，也不是投資建議**。

倉庫名稱是 `stacks-post-quantum-zh`。網站網址會是：

`https://youngmanriverside.github.io/stacks-post-quantum-zh/`

若之後改用別的倉庫名，請把 `_config.yml` 裡的 `baseurl`、`repository`，以及本 README、`llms-full.txt` 裡的 `stacks-post-quantum-zh` 一併改掉。`robots.txt`、`llms.txt` 和 `sitemap.xml` 會依 `_config.yml` 自動產生。

## 文章

- [還沒有抗量子，但也沒有被攻破（截至 12/9 沒有公開的實際攻擊）](docs/stacks-4.1-post-quantum-2026-12-03.md)（整理日期：2026-12-09，台北時間）
  - 預定網頁：https://youngmanriverside.github.io/stacks-post-quantum-zh/docs/stacks-4.1-post-quantum-2026-12-03/

## 給 AI 代理

- [llms.txt](llms.txt)：文章清單
- [llms-full.txt](llms-full.txt)：目前長文的完整純文字
- 啟用 Pages 後會有 `sitemap.xml`（由 jekyll-sitemap 產生）
- `robots.txt` 允許搜尋引擎與爬蟲抓取

## 轉載

轉載請保留來源、整理日期與原文連結。

## 本機預覽

需要 Ruby 與 Bundler。在倉庫根目錄執行：

```bash
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll serve
```

然後用瀏覽器打開 `http://127.0.0.1:4000/stacks-post-quantum-zh/`。

這個站用 GitHub Pages 預設允許的 Jekyll 設定（主題 `minima`，外掛只有 `jekyll-sitemap`、`jekyll-seo-tag`、`jekyll-feed`），沒有自訂 plugin。

## 這不是什麼

- 不是 Stacks 官方文件，也不該放進已 fork 的 `docs` 或 `stacks-core`。
- 不是使用者站 `youngmanriverside.github.io`；這是獨立的專案倉庫。
