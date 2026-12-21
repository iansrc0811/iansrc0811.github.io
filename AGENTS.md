# Agent notes

Ian 的個人部落格（www.ian-yeh.com），Hugo + PaperMod。

- 寫文章或改網站時，用 `blog-post` skill（在 github.com/iansrc0811/agent-skills，由 skillshare 同步）。
- `development` 是原始碼分支，push 就會自動部署（`.github/workflows/gh-pages.yml`）。
- `master` 是舊的產出分支，只當備援，不要改。
- 不要修改 `themes/` 裡的檔案。要客製請用 `layouts/_partials/` 和 `assets/css/extended/` 覆寫。
- 使用者說「發」之前，不要 commit、push 或部署。
- 文章裡不要出現內網 IP、MAC、私人網域、Email 或各種帳號 ID。
