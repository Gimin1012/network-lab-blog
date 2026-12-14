# LLM Wiki 維護規則

`content/articles/` 放作者撰寫的正式文章。`content/wiki/` 放可持續維護的主題頁。`content/index.md` 是公開入口。`WIKI-LOG.md` 記錄主題整理與更新，留在儲存庫根目錄。未公開素材放 `content/private/`，寫作中的文章放 `content/drafts/`。

## 整理一篇文章

1. 閱讀完整原稿，確認文章要回答的問題。保留原有正文與引用來源。
2. 在 frontmatter 填入準確且獨立的中文 `description`，再配上能代表內容的 `tags`。確認文章的 `title` 能說明技術、情境或問題。
3. 在「相關主題與文章」加入已存在的 `[[wiki/<主題>|顯示名稱]]` 或 `[[articles/<檔名>|顯示名稱]]`。用確實有關的頁面，必要時寫明關聯。
4. 在相關主題頁的「實作文章」加上 Wiki 連結與一行摘要。新增主題頁時，把入口補到 `content/index.md`。
5. 檢查公開連結的目標都存在，避開重複或同義標籤，並把整理結果追加到 `WIKI-LOG.md`。

## 起始標籤詞彙

每篇從一個主要領域和少數具體技術選取，通常 2–4 個就夠。統一用小寫英文字與連字號。新增標籤前先查看現有文章，能沿用就沿用。

| 領域標籤 | 技術標籤候選 |
| --- | --- |
| `networking` | `cisco-ios`、`packet-tracer`、`ospf`、`vlan`、`nat`、`haproxy`、`load-balancing` |
| `linux` | `bash`、`ssh`、`dns`、`systemd` |
| `kubernetes` | `kubectl`、`pods`、`kubernetes-service`、`kubernetes-namespace` |
| `virtualization` | `vmware-vsphere`、`esxi`、`vmotion`、`iscsi`、`vsphere-ha` |

例如，若文章實測 HAProxy 的輪詢與健康檢查，可沿用 `networking`、`haproxy`、`load-balancing`，並連到網路主題頁。標籤給讀者按主題瀏覽。每篇的中文標題、獨立摘要、穩定網址和具體內部連結共同支援搜尋探索。
