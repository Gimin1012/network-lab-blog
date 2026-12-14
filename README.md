# 網工班學習歷程

在 Obsidian 寫 Markdown。GitHub 保留文章、網站設定與版本紀錄。GitHub Actions 使用 Quartz 5 建置 HTML，再部署到 GitHub Pages。

## 在 Obsidian 寫作

1. 以「開啟資料夾作為儲存庫」開啟這個專案的 `content` 資料夾。首次使用時，在核心外掛啟用 Templates，模板資料夾為 `templates`。
2. 在 `content/drafts/` 新增草稿，透過命令面板插入 `article` 模板。草稿與私人素材資料夾在新 clone 裡可自行建立。
3. 文章要公開時，移到 `content/articles/`，檔名用簡短且穩定的英文，例如 `haproxy-health-check.md`。要公開的圖片放在 `content/assets/`，透過 `![[assets/圖片檔名]]` 引用。草稿專用圖片留在 `drafts/`。
4. 依 [Wiki 維護規則](WIKI.md) 補摘要、標籤與相關連結，再檢查 `git status`，提交並推送到 `main`。`drafts/` 和 `private/` 已排除於正常 Git 追蹤與 Quartz 建置。放進 `articles/` 的提交內容會進入 GitHub 的版本歷史。

## GitHub Pages

首次使用時，在目標儲存庫的 **Settings → Pages → Build and deployment → Source** 選 **GitHub Actions**。設定後推送 `main`，也可在 **Actions → Deploy Quartz to GitHub Pages** 手動重跑，部署成功後同一頁會顯示網址。

工作流程會將 GitHub Pages 的實際網址傳給 Quartz，供 sitemap 等功能使用。本機編輯文章只需要 Obsidian 和 Git。
