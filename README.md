# Blinders

**幫容易分心的人，把注意力留在眼前這一件事。**

Blinders 是 macOS 的專注 App。它擋住會讓你分心的網站和 App，把大事拆成今天做得完的小事，再派一位監督者陪你做完。

![首頁](docs/home.jpg)

## 想解決的事

- **知道該做，就是開始不了**：每天早上只選三件事；還想休息就設「等一下」，時間到自動開始。
- **一不小心就滑走了**：分心網站和 App 直接擋掉，離開工作太久，監督者會來叫你。
- **封鎖開了又忍不住關掉**：鎖上以後，要等時間到、請別人輸入密碼，或答完一份考卷才解得開。
- **忙了一天，卻覺得什麼都沒做**：每段專注都會長成一株植物，完成的任務變成作物，一整年種成一座島。

## 功能

| | |
|---|---|
| **封鎖** | 黑名單、白名單、每日額度、排程，多種解鎖方式 |
| **專注** | 計時、番茄鐘、延後開始、偏離提醒 |
| **任務** | 重複任務、提醒、標籤、行事曆與撞期提示，可匯入提醒事項、備忘錄、Obsidian、Antinote、Todoist |
| **監督者** | 五位個性不同的角色在桌面陪你，也能自己設計 |
| **歷史回顧** | 用專注時間種出來的島，跟著真實的日夜與季節變化 |
| **手機與平板** | iPhone、iPad 用瀏覽器打開就能看任務、和監督者說話 |

![監督者](docs/characters.jpg)

![歷史回顧](docs/garden.jpg)

## 安裝

需要 macOS 11 以上。**[下載 Blinders.zip](../../releases/latest/download/Blinders.zip)**

### 第一次打開

Blinders 沒有上架 App Store，也沒有經過 Apple 公證，所以 macOS 第一次會擋下來。照下面做一次，以後就能直接打開。

**1. 解壓縮，把 Blinders 拖進「應用程式」**

<img src="docs/open-1.jpg" width="560" alt="把 Blinders 拖進應用程式">

**2. 打開 Blinders，出現警告時按「完成」**（不要按「丟到垃圾桶」）

<img src="docs/open-2.jpg" width="560" alt="警告視窗按完成">

**3. 打開「系統設定 → 隱私權與安全性」，捲到最下面的「安全性」，按「強制打開」**

<img src="docs/open-3.jpg" width="560" alt="隱私權與安全性裡的強制打開">

**4. 再按一次「強制打開」，輸入登入密碼或按 Touch ID**

<img src="docs/open-4.jpg" width="560" alt="確認強制打開">

<sub>圖片為示意，文字會因 macOS 版本略有不同。</sub>

- **找不到「強制打開」？** 這個按鈕只在嘗試打開後的一小時內出現，回到步驟 2 再打開一次。
- **macOS 14 以前**：也可以在 Blinders 上按右鍵 →「打開」→「打開」。
- **Apple 晶片（M 系列）**：如果跳出安裝 Rosetta 的視窗，按「安裝」。

Apple 的說明：[在 Mac 上安全地打開 App](https://support.apple.com/zh-tw/102445)

### 系統權限

打開後，Blinders 會列出需要的權限，逐項允許即可：

| 權限 | 用途 |
|---|---|
| 輔助使用 | 判斷是否偏離工作、隱藏被封鎖的 App |
| 自動化 | 關閉瀏覽器裡被封鎖的分頁 |
| 完全取用磁碟 | 讀取螢幕使用時間，畫出今日總覽 |
| 行事曆、提醒事項 | 同步行程、匯入任務（選用） |
| 登入時啟動 | App 關著時，計時與封鎖照常運作 |

更新在 App 裡完成：設定 → 一般 → 版本，也可以開啟自動更新。

## 手機與平板

在 Blinders 打開「手機與平板」，用手機掃 QR code，再「加入主畫面」。

- **每台 iPhone、iPad 先裝一次憑證**：用 Safari 打開頁面上的憑證網址、安裝描述檔，再到「設定 → 一般 → 關於本機 → 憑證信任設定」打開 Blinders。
- **同一個 Wi-Fi**：裝好憑證就能用。
- **在外面**：Mac 和手機都安裝 [Tailscale](https://tailscale.com/download)（個人使用免費）、登入同一個帳號，再重開 Blinders。網址旁顯示「在外可用」後，重新掃一次。
- **Mac 要開著**：筆電闔上會睡眠，手機就連不到。連不到時仍看得到上次同步的內容，修改會在恢復連線後合併。

## 監督者的 AI（選用）

監督者用你自己的 AI 訂閱，不另外收費。裝好並登入其中一個，再到「設定 → AI」選擇：

- [Claude Code](https://claude.ai/code)（Claude Pro／Max）
- [Codex](https://developers.openai.com/codex)（ChatGPT 方案）
- [Antigravity CLI](https://antigravity.google)（Google AI Pro／Ultra）

沒有安裝也能用，監督者會說內建的台詞。

## 你的資料

任務、紀錄和設定都存在自己的 Mac（`~/Library/Application Support/Blinders/`），Blinders 沒有伺服器。除了到 GitHub 檢查更新，只有你自己開啟的功能會連到外面：Todoist、雲端資料夾同步、AI 監督者、通知信。
