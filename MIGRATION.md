# 換 Claude 帳號搬家手冊

這份文件說明：把「北捷輿情日誌」的每日排程從目前的 Claude 帳號（下稱**舊帳號**）搬到另一個 Claude 帳號（下稱**新帳號**）時，要做哪些事、照什麼順序做、怎麼驗收、出事怎麼退回。

> 適用範圍：**只換 Claude 帳號**，GitHub 帳號（`cjw9223233`）與 Cloudflare 帳號不變。若連 GitHub 帳號也要換，請看[附錄 B](#附錄-b連-github-帳號也要換時)。
>
> 前提：線上排程已改用 2026-12-02 版指令（停用 Claude Artifact、只以 GitHub 為基底）。如果線上還是 2026-11-15 版，先照 [`ops/routine-prompt.md`](ops/routine-prompt.md#4-修改指令的流程) 第 4 節把新版貼到線上、確認跑過一次成功，再開始搬家。搬家時直接用新版指令，就不必處理 Artifact。

---

## 0. 先看懂：哪些東西綁在 Claude 帳號上

| 項目 | 存在哪裡 | 換 Claude 帳號時 |
|---|---|---|
| GitHub repo `cjw9223233/mrt-log`、git 歷史 | 你的 GitHub 帳號 | **不用動** |
| GitHub Pages（`cjw9223233.github.io/mrt-log/`） | 你的 GitHub 帳號 | **不用動** |
| Cloudflare 部署（`mrt-log.cjw-9223233.workers.dev`） | 你的 Cloudflare 帳號，直接連到 GitHub repo | **不用動**，任何人推到 `main` 都會自動部署 |
| 每日資料、版面、14 天 LOG | repo 的 `index.html`（唯一資料來源） | **不用動**，新排程直接讀 |
| 排程指令、設定、維護手冊 | repo 的 `ops/routine-prompt.md`、`README.md` | **不用動**，搬家時從這裡複製 |
| 排程（Routine）本身 | 舊帳號 | 要在新帳號**重建** |
| 雲端環境與「允許連線的網域」 | 舊帳號 | 要在新帳號**重建** |
| Claude 與 GitHub 的授權連結 | 舊帳號 | 新帳號要**重新授權** |
| 推播通知 | 寄到舊帳號的 App 與信箱 | 改成寄到新帳號 |
| 舊的 Claude Artifact 頁面 | 舊帳號 | 已停用，**不用搬**（處理方式見第 7-4 步） |
| 對話紀錄、記憶 | 舊帳號 | **不需要搬**：排程每次都是全新 session，靠的是 repo 裡的檔案，不靠對話記憶 |

結論：真正要做的只有 4 件事：**授權 GitHub、建環境、建排程、切換與驗收**。

---

## 1. 搬家前準備（在舊帳號還能登入時做）

- [ ] **1-1 確認 repo 裡的指令是最新版。** 到 <https://claude.ai/code/routines> → 北捷輿情日誌 → Edit，複製指令全文，和 `ops/routine-prompt.md` 第 3 節原文比對（方法見該檔第 5 節）。不一致就先把線上版更新進 repo，再往下做。
- [ ] **1-2 抄下排程設定。** 在同一個 Edit 畫面確認下列各項，跟 `ops/routine-prompt.md` 第 1 節的表不一樣就更新那張表：
  - 執行時間（目前 cron `0 2 * * *` UTC = 台灣時間每天 10:00）
  - 選取的 repository（`cjw9223233/mrt-log`）
  - 使用的環境、工具清單、MCP 連接器、通知管道
- [ ] **1-3 抄下環境的網路設定。** 打開排程使用的環境，把 **Allowed domains** 清單完整複製下來。目前已知需要的網域見[第 3 步](#3-新帳號建立雲端環境)。
- [ ] **1-4 選搬家時段。** 在某天 10:00 的排程跑完、確認成功之後動手，在隔天 10:00 前完成。這樣不會有一天漏更新，也不會一天跑兩次。
- [ ] **1-5 把 1-1、1-2 的更新 commit 進 repo**（訊息例：`排程指令：搬家前同步線上版`）。

> 為什麼要先做這步：搬家後舊帳號可能就不再登入了。repo 是唯一會跟著你走的地方，所以設定要先存進 repo。

---

## 2. 新帳號：授權 GitHub

- [ ] **2-1** 用新帳號登入 claude.ai，到 <https://claude.ai/connect-github>，用 GitHub 帳號 `cjw9223233` 授權。
- [ ] **2-2** 確認 Claude GitHub App 有權限存取這個 repo：GitHub → 右上頭像 → Settings → Applications → Installed GitHub Apps → **Claude** → Configure，確認 Repository access 包含 `mrt-log`。
  - App 是裝在 **GitHub 那一側**，舊帳號時期裝過就不必重裝，只要確認 repo 在清單內。
  - 沒看到 Claude App：到 <https://github.com/apps/claude/installations/select_target> 安裝，選 `cjw9223233` → Only select repositories → `mrt-log`。

---

## 3. 新帳號：建立雲端環境

- [ ] **3-1** 在新帳號建立一個雲端環境（建立排程時也可以順便建），命名例：`mrt-log`。
- [ ] **3-2** 網路存取選「自訂／允許清單」，把第 1-3 步抄下的網域全部貼上。至少要有：

  ```
  www.metro.taipei
  news.ltn.com.tw
  www.cna.com.tw
  www.pttweb.cc
  www.ftnn.com.tw
  n.yam.com
  cjw9223233.github.io
  mrt-log.cjw-9223233.workers.dev
  ```

  建議順便加上近期常被引用、但還沒加進清單的新聞網域，例如 `newtalk.tw`（2026-12-02 的執行讀不到它）。
- [ ] **3-3** 環境變數、setup script：本專案**都不需要**。不要在環境裡放任何 GitHub token 或 Cloudflare token，GitHub 憑證由第 2 步的授權自動提供，Cloudflare 則完全不需要經過 Claude。

---

## 4. 新帳號：建立排程

- [ ] **4-1** 到 <https://claude.ai/code/routines> → 新增排程（Routine）：

  | 欄位 | 填什麼 |
  |---|---|
  | 名稱 | 北捷輿情日誌 |
  | 指令 | `ops/routine-prompt.md` 第 3 節 `<!-- PROMPT:START -->` 與 `<!-- PROMPT:END -->` 之間、```` ```` ```` 圍起來的全文 |
  | 執行時間 | 每天，cron `0 2 * * *`（UTC），即台灣時間 10:00 |
  | Repository | `cjw9223233/mrt-log` |
  | 環境 | 第 3 步建立的環境 |
  | 通知 | 開啟 Push；需要的話也開 Email |

  取出指令全文的方式（輸出可直接複製貼上）：

  ```bash
  python3 - <<'EOF'
  import re
  md = open("ops/routine-prompt.md", encoding="utf-8").read()
  print(re.search(r"<!-- PROMPT:START -->\n````text\n(.*)\n````\n<!-- PROMPT:END -->", md, re.S).group(1))
  EOF
  ```

- [ ] **4-2** 貼上前確認是 2026-12-02 之後的版本：指令開頭的「固定產出目標」只列 GitHub Pages 與 Cloudflare 兩個網址，並寫著「本專案已停用 Claude Artifact」。
- [ ] **4-3** 先**不要**啟用，或把第一次執行時間排在第 5 步之後。
- [ ] **4-4** 手機上的 Claude App 改用新帳號登入，否則收不到推播。

---

## 5. 切換：停舊、啟新、手動跑一次

順序很重要：**先停舊排程，再啟用新排程**，避免兩個帳號同一天各跑一次、互相搶著 push。

- [ ] **5-1** 舊帳號：<https://claude.ai/code/routines> → 北捷輿情日誌 → **停用（Disable／Pause）**。先不要刪除，留著當退路。
- [ ] **5-2** 新帳號：啟用新排程，按 **Run now** 手動跑一次。
- [ ] **5-3** 等它跑完（約 10–20 分鐘），依第 6 步驗收。

> 同一天手動重跑沒有關係：指令有「同日重跑就地增補、不新增重複日期」的規則。

---

## 6. 驗收清單

全部打勾才算搬完：

- [ ] GitHub：<https://github.com/cjw9223233/mrt-log/commits/main> 出現新的「日誌更新 YYYY-MM-DD」commit。
- [ ] GitHub Pages：<https://cjw9223233.github.io/mrt-log/> 頁首「最後更新」是今天的時間（可能延遲 1–10 分鐘）。
- [ ] Cloudflare：<https://mrt-log.cjw-9223233.workers.dev/> 的「最後更新」與 GitHub Pages 相同。沒更新就到 Cloudflare 主控台 → Workers & Pages → `mrt-log` → Deployments 看建置紀錄。
- [ ] 推播：如果當天有該通知的事，新帳號的 App 或信箱有收到。沒收到也可能是當天輿情平淡、本來就不通知，可以看排程的執行紀錄確認。
- [ ] 執行紀錄裡**沒有**出現下列訊息：
  - `not in this session's authorized repository set` → 回到第 2-2 步，或排程設定沒選到 repo
  - 推到 `claude/pages` → `main` 被拒，檢查 GitHub 分支保護設定
  - 改用 SendUserFile 傳檔 → 所有 push 都失敗，依通知說明修權限
  - 很多網域 `ENOTFOUND`／`CONNECT tunnel failed` → 回到第 3-2 步補網域
- [ ] 隔天 10:00 的**自動**執行也成功（再看一次上面前三項）。

---

## 7. 收尾（驗收通過、穩定跑幾天之後）

- [ ] **7-1** 在 `ops/routine-prompt.md` 第 1 節更新：Routine ID、環境 ID、產出分支、工具清單、快照時間；第 7 節加一筆「搬家完成」。新的 ID 可以在排程 Edit 畫面的網址或設定中看到，或請 Claude 查。
- [ ] **7-2** 舊帳號的排程：確認不再需要後刪除。
- [ ] **7-3** 舊帳號的 GitHub 授權：如果舊帳號不會再用，到 GitHub → Settings → Applications → **Authorized OAuth Apps／Authorized GitHub Apps**，撤銷舊帳號那一筆授權。新帳號的授權若在同一個清單裡出現，**不要**一起撤掉。
- [ ] **7-4** 舊的 Claude Artifact（`https://claude.ai/code/artifact/10582dca-0c98-466c-b0b1-25e995d13ee0`）：已停止更新。如果曾把這個連結分享出去，可以在刪除舊帳號前，請 Claude 在該頁頁首加一行「本頁已停止更新，請改看 GitHub Pages／Cloudflare 網址」後重新發布一次；舊帳號刪除後，這個頁面會跟著消失。

---

## 8. 退回方案

新排程連續失敗、一時修不好時：

1. 新帳號：停用新排程。
2. 舊帳號：重新啟用舊排程（所以第 5-1 步只停用、不刪除）。
3. 兩個排程讀寫的都是同一份 GitHub `index.html`，切回來不需要搬任何資料。

---

## 附錄 A：常見問題

**Q：Cloudflare 真的完全不用動？**
對。Cloudflare 是透過它自己的 GitHub 連結監看 `cjw9223233/mrt-log` 的 `main` 分支，不知道也不在乎是哪個 Claude 帳號推送的。只要新排程能推到 `main`，Cloudflare 就會自動建置部署。

**Q：commit 作者會變嗎？**
不會。指令固定用 `Claude <noreply@anthropic.com>` 當作者，換帳號後 commit 看起來一樣。

**Q：要不要把對話紀錄匯出？**
不需要。排程每次都是全新 session，所有規則在指令裡，所有資料在 `index.html` 裡，所有維護知識在 `README.md` 與 `ops/routine-prompt.md` 裡。這也是本專案的設計原則：**不依賴任何帳號內的記憶或頁面**。

**Q：新帳號是團隊（Team／Enterprise）方案，會不一樣嗎？**
組織可能限制可連線的網域或可用的 GitHub App。如果第 2、3 步看不到對應選項，請組織管理員開放。

---

## 附錄 B：連 GitHub 帳號也要換時

這已經超出「換 Claude 帳號」，會影響公開網址，只列重點：

1. 在 GitHub 用 **Transfer repository** 把 repo 轉到新 GitHub 帳號，git 歷史會保留。
2. GitHub Pages 網址會從 `cjw9223233.github.io/mrt-log/` 變成 `<新帳號>.github.io/mrt-log/`，要到新 repo 的 Settings → Pages 重新確認來源分支是 `main`。
3. Cloudflare：到 Workers & Pages → `mrt-log` → Settings → Builds，重新連接到新 repo 位置，必要時重新授權 Cloudflare 的 GitHub App。
4. 指令與 README 裡所有 `cjw9223233` 都要替換，包括 repo 路徑、Pages 網址與 Pages 設定頁網址。
5. 其餘步驟同本文第 2–7 步，第 2 步改用新的 GitHub 帳號授權。
