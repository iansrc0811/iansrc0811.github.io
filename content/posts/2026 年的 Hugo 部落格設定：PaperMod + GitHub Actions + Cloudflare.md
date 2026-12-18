---
title: "2026 年的 Hugo 部落格設定：PaperMod + GitHub Actions + Cloudflare"
description: "主題換成 PaperMod、改用官方 GitHub Pages 部署、留言和統計都不放廣告，記錄整套設定和踩到的坑"
date: 2026-12-18T13:00:00+08:00
slug: "hugo-papermod-github-actions-cloudflare"
draft: false
tags:
  - Hugo
  - PaperMod
  - GitHub Actions
  - Cloudflare
categories:
  - Blog
---

這個部落格從 2021 年開始用 Hugo 加 meme 主題。最近發文時 CI 突然建置失敗，查下去才發現 meme 已經一年多沒更新，跟不上新版 Hugo。乾脆整套翻新，這篇記錄目前的設定。

## 整體架構

```text
寫文章（Markdown）→ git push 到 development 分支
  ↓
GitHub Actions：Hugo 建置 → 打包成 Pages artifact → deploy-pages 發佈
  ↓
GitHub Pages
  ↓
Cloudflare（DNS + proxy + HTTPS + 訪客統計）→ www.ian-yeh.com
```

| 用途 | 選擇 | 費用 |
|---|---|---|
| 網站產生器 | Hugo 0.172 | 免費 |
| 主題 | PaperMod | 免費 |
| 部署 | GitHub Actions + GitHub Pages | 免費 |
| DNS、HTTPS | Cloudflare | 免費 |
| 訪客統計 | Cloudflare Web Analytics | 免費，不用 cookie |
| 留言 | giscus（GitHub Discussions） | 免費，沒有廣告 |
| 搜尋引擎 | Google Search Console（DNS 驗證） | 免費 |

## 為什麼換掉 meme

發文時 CI 用的是 `hugo-version: 'latest'`，Hugo 升到 0.172 之後，meme 的樣板直接報錯：

```text
error calling partial: ... style.html ... is nil; wrap it in if or with
```

去 GitHub 看，meme 最後一次 commit 是 2025 年 7 月，已經沒人在維護了。先把 Hugo 版本固定在舊版救急，再挑新主題。

挑主題時我看的是 GitHub 上的星數和最近一次 commit，而不是主題網站上的介紹：

| 主題 | 星數 | 最近 commit | 最低 Hugo |
|---|---|---|---|
| **PaperMod** | 14k | 2026-12 | 0.158 |
| Stack | 6.5k | 2026-12 | 0.157 |
| LoveIt | 3.9k | 2026-12 | 0.146 |
| FixIt | 1.1k | 2026-12 | 0.166 |

最後選 PaperMod：用的人最多、這個月還有更新，版面簡單、載入快，而且內建搜尋、文章目錄、程式碼複製按鈕和深色模式，很適合寫技術筆記。

## 安裝 PaperMod

主題用 git submodule 加進來，之後要升級只要更新 submodule：

```bash
git submodule add --depth=1 https://github.com/adityatelange/hugo-PaperMod.git themes/PaperMod
```

`config.toml` 的重點設定：

```toml
theme = "PaperMod"
locale = "zh-TW"
defaultContentLanguage = "zh-tw"
hasCJKLanguage = true

[outputs]
home = ["HTML", "RSS", "JSON"]   # JSON 給搜尋頁用

[params]
defaultTheme = "auto"            # 跟著系統切換深色模式
ShowReadingTime = true
ShowCodeCopyButtons = true
ShowToc = true
ShowBreadCrumbs = true
comments = true
```

搜尋頁和歸檔頁各需要一個內容檔：

```markdown
<!-- content/search.md -->
---
title: "搜尋"
layout: "search"
---
```

```markdown
<!-- content/archives.md -->
---
title: "歸檔"
layout: "archives"
url: "/archives/"
---
```

舊文章的 front matter（title、description、date、tags）完全不用改。換完後我把舊網站的 30 個網址逐一檢查，全部都還連得到。

## 自訂但不改主題

Hugo 找樣板時，**會先找網站自己的檔案，找不到才用主題的**。所以要改什麼，只要在網站放一個同名檔案蓋過去，主題資料夾完全不用動，之後升級也不會被洗掉。

PaperMod 還刻意留了幾個空白檔案讓你填：

| 檔案 | 用途 |
|---|---|
| `layouts/_partials/extend_head.html` | 加在每頁 `<head>` 裡 |
| `layouts/_partials/extend_footer.html` | 加在每頁最後面 |
| `layouts/_partials/extend_post_content.html` | 加在文章內容後面 |
| `assets/css/extended/*.css` | 自訂樣式，會自動合併進主題的 CSS |

這次做了三個自訂。

### 1. 目錄固定在左側

PaperMod 的目錄預設在文章最上面，往下捲就看不到了。我把主題的 `toc.html` 複製到 `layouts/_partials/toc.html`，外面多包一層 `<aside class="toc-container">`，再用 CSS 在寬螢幕時把它移到左邊，捲動時一直留在畫面上：

```css
@media (min-width: 1280px) {
  .post-single { position: relative; }
  .toc-container {
    position: absolute; top: 0; bottom: 0;
    right: calc(100% + 40px); width: 260px;
  }
  .toc-container .toc {
    position: sticky; top: 24px;
    max-height: calc(100vh - 48px); overflow-y: auto;
  }
}
```

`extend_footer.html` 裡再加一小段 JavaScript：寬螢幕時自動展開目錄，並把目前讀到的那一節標成粗體。手機和窄螢幕維持原本可以收合的目錄。

### 2. 程式碼自動折行 + 行號

很長的指令原本要往右捲才看得到。改成畫面上自動折行，實際內容不變：

```css
.post-content pre code {
  white-space: pre-wrap;
  overflow-wrap: anywhere;
}
```

但只做折行的話，讀者會分不清「這是兩行」還是「一行被折成兩段」，所以再加上行號。行號不用 Hugo 內建的 `lineNos`，因為 PaperMod 的複製按鈕會把行號一起複製進去。改用 CSS counter 畫，行號不在文字裡，複製時就不會帶到：

```css
.post-content pre code { counter-reset: ln; }
.post-content pre code .line { display: flex; counter-increment: ln; }
.post-content pre code .line::before {
  content: counter(ln);
  flex: none; width: 2.2em; margin-right: 1em;
  text-align: right; color: #6e7681;
  user-select: none;
}
.post-content pre code .line .cl { flex: 1; min-width: 0; }

/* 只有一行的程式碼不顯示行號 */
.post-content pre code:has(> .line:only-child) .line::before { display: none; }
```

用 flex 的好處是，被折下來的那一段會對齊程式碼，而不是跑到行號底下。

### 3. 文末推廣區塊

`extend_post_content.html` 放一個卡片，連到我另一個網站 [Shipped AI](https://shippedai.dev)。之後要放 AdSense 也是放在這個位置。

## 留言：giscus

原本的 Disqus 免費版會插廣告，追蹤腳本也很重。改用 [giscus](https://giscus.app)，留言存在 GitHub Discussions，沒有廣告，也支援深色模式。

設定步驟：

1. repo 開啟 Discussions：`gh repo edit <owner>/<repo> --enable-discussions`
2. 安裝 [giscus app](https://github.com/apps/giscus) 並授權給這個 repo
3. 查 repo ID 和分類 ID（也可以直接在 giscus.app 上產生）：

```bash
gh api graphql -H "X-Github-Next-Global-ID: 1" -f query='{
  repository(owner:"<owner>", name:"<repo>") {
    id
    discussionCategories(first:10) { nodes { id name } }
  }
}'
```

4. 在 `layouts/_partials/comments.html` 放 giscus 的 script，ID 從設定檔讀

分類建議用 **Announcements**，只有 giscus 能開新討論串，別人沒辦法在那邊亂開。

## 統計：Cloudflare Web Analytics

原本網站上掛著 Google Tag Manager，但打開容器一看，裡面根本沒有設定任何追蹤，每次開網頁都白白多載 340KB 的 JS。直接拿掉。

改用 Cloudflare Web Analytics：免費、不用 cookie，所以也不用跳隱私同意視窗。如果網域已經在 Cloudflare 而且**有開 proxy（橘色雲朵）**，可以選「自動注入」，Cloudflare 會在回傳 HTML 時自己把統計 script 插進去，網站程式碼一行都不用改。

## Search Console

在 Search Console 選「網域」類型，用 DNS TXT 記錄驗證。網站上不需要放任何驗證碼，換主題也不會受影響。

## 部署：改用官方 GitHub Pages Actions

原本的做法是用 `peaceiris/actions-gh-pages` 把建置結果推到 `master` 分支，Pages 再從那個分支讀檔案。現在 GitHub 有官方的做法：建置結果打包成 artifact，直接交給 Pages 發佈，**不需要另外一個放 HTML 的分支**。

```yaml
name: github pages

on:
  push:
    branches:
      - development
  pull_request:      # PR 只建置檢查，不發佈
  workflow_dispatch: # 可以手動觸發

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v7
        with:
          submodules: true

      - uses: peaceiris/actions-hugo@v3
        with:
          hugo-version: '0.172.3'
          extended: true

      - run: hugo --minify --gc

      - if: github.event_name != 'pull_request'
        uses: actions/upload-pages-artifact@v5
        with:
          path: ./public

  deploy:
    if: github.event_name != 'pull_request'
    needs: build
    runs-on: ubuntu-24.04
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v5
```

切換時還要改 repo 設定：

```bash
# Pages 來源改成 GitHub Actions
gh api -X PUT repos/<owner>/<repo>/pages -f build_type=workflow
```

## 踩到的坑

- **Hugo 不要用 `latest`。** 這次就是 Hugo 自動升版把舊主題弄壞。版本寫死，要升級時自己升，在本機建置過再推。
- **`actions/checkout@v4` 會出現 Node.js 20 淘汰警告。** 升到 v7 就沒事了。
- **原本 PR 也會觸發部署。** 舊的 workflow 有 `pull_request` 觸發，但 Deploy 沒加條件，開 PR 時還沒合併的內容就會被發佈。現在 PR 只建置、不發佈。
- **切到 Actions 部署後，第一次 deploy 會被擋**：`Branch "development" is not allowed to deploy to github-pages due to environment protection rules.` 切換來源時，GitHub 會自動把 `github-pages` 環境設成只允許預設分支部署。我的預設分支是放 HTML 的 `master`，所以要改：
  ```bash
  # 允許 development 部署
  gh api -X POST repos/<owner>/<repo>/environments/github-pages/deployment-branch-policies \
    -f name=development -f type=branch
  # 預設分支改成放原始碼的 development
  gh repo edit <owner>/<repo> --default-branch development
  ```
- **切換時網站不會中斷。** 新的部署完成前，Pages 會繼續提供舊的內容。舊的 `master` 分支也先留著，有問題時把 Pages 來源切回去就能馬上復原。

## 給 AI agent 的檢查清單

改完設定要上線前，我會讓 agent 跑一遍這份清單：

````markdown
請檢查這個 Hugo 部落格可以安全上線，每一項都要實際執行指令確認，不要用猜的：

1. 用 CI 指定的同一個 Hugo 版本在本機建置（`hugo --minify`），不能有 ERROR 或 WARN。
2. 比對 git 裡舊版網站的檔案清單和新建置的結果，所有舊網址的 index.html 都必須還在。
3. 確認 `themes/` 底下的 submodule 沒有被修改（`git -C themes/<主題> status` 要是空的）。
4. 推上去後等 GitHub Actions 跑完，build 和 deploy 都要 success，也不能有 warning annotation。
5. 部署完成後，用 curl 檢查首頁、文章列表、最新一篇文章都回 200，並抽查舊網址。
6. 任何一步失敗就停下來告訴我，不要自己改 workflow 或 repo 設定。
````
