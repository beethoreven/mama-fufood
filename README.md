# mama-fufood

## 中文

「媽媽記副食品」是給新手爸媽記錄寶寶副食品的 App。這個 repo 是專案總覽，用 git submodule 把三個子系統與端對端測試掛在一起，一次 `clone` 就能拿到全部程式碼。這個 repo 本身**不會被部署**，各子系統各自部署或打包（見下表）。各子系統的技術細節與設計理由，請看各自的 README。

紀錄只存在手機與使用者自己的 Google 雲端硬碟；後端只管公用資料（食材清單與單位）、每日檢查與意見回饋，不碰任何寶寶的資料。本 App 僅供記錄與參考，非基於醫學知識做的判斷。

### 子系統

| 子系統 | Repo | 部署/產出 |
|---|---|---|
| Android App | [`mama-fufood-app`](https://github.com/beethoreven/mama-fufood-app) | 打包成 APK，放在 GitHub Release，或用 `adb` 安裝到手機（還沒有上架 Google Play） |
| 後端 API | [`router-backend`](https://github.com/beethoreven/router-backend) 的 `apps/mama_fufood/`（好幾個專案共用的後端） | Render（`https://router-backend-3hl2.onrender.com/mama-fufood`） |
| 網站與管理後台 | [`mama-fufood-web`](https://github.com/mama-fufood/mama-fufood-web) | GitHub Pages（`https://mama-fufood.github.io/mama-fufood-web/`） |
| 端對端測試 | [`mama-fufood-playwright`](https://github.com/beethoreven/mama-fufood-playwright) | 不部署；網站、管理後台、示範版與後端 API 的測試，只在本機執行 |

資料庫是 Neon Postgres 18，開在 **ap-southeast-1（Singapore）**，和 Render 同區。這是前提而不是微調：兩端跨區時單次查詢要一秒以上，同區只要幾十毫秒。Neon 的區域建好之後不能改。

### 使用方式

**第一次拿到全部程式碼：**

```bash
git clone --recurse-submodules https://github.com/beethoreven/mama-fufood.git
```

**已經 clone 過，只是要把子模組抓齊：**

```bash
git submodule update --init --recursive
```

**更新某個子模組到它自己 repo 的最新版本：**

```bash
cd mama-fufood-app   # 或 mama-fufood-web、router-backend
git pull origin main
cd ..
git add mama-fufood-app
git commit -m "Update mama-fufood-app submodule pointer"
```

最後這個 `git add` + `commit` 不能省略：沒做的話，子模組在本機的檔案雖然是新的，這個 repo 記錄的「該指向哪個 commit」還是舊的，別人 `clone` 還是會抓到舊版本。

---

### 上線 SOP

上線步驟刻意放在這裡，而不是各子系統的 README：它橫跨三個子系統與 Google Cloud，有幾條交叉引用，拆開之後就沒有人能照著做完一次：

1. Google Cloud「網頁應用程式」用戶端 ID → router-backend 的 `MAMA_FUFOOD__GOOGLE_CLIENT_ID`、網站 `js/config.js` 的 `googleClientId`、App `env/prod.json` 的 `MFF_WEB_CLIENT_ID`（三個地方是同一個值）。
2. 網站的網址 → router-backend 的 `MAMA_FUFOOD__ALLOWED_ORIGINS`、Google 用戶端的「已授權的 JavaScript 來源」、Google 同意畫面的「已授權網域」與連結。
3. 後端的網址 → 網站 `js/config.js` 的 `apiBase`（以及 `index.html`、`admin.html`、`cloud.html` 內容安全政策的 `connect-src`）、App `env/prod.json` 的 `MFF_API_BASE`。
4. App 簽署金鑰的 SHA-1 → Google Cloud 的 Android 用戶端。

照 Part 0、A～J 的順序做。後端是共用的 router-backend：Render 服務本身與它的保活照 router-backend 的 README 建立，這裡只寫 mama-fufood 要加的設定（Part D）。外部服務的帳號由你自己登入、自己設定；畫面上的選單名稱可能和這裡寫的略有不同（Google、Render、Neon 偶爾會改版），意思對得上就可以。每個 Part 最後都有「確認」，沒通過就先不要往下做。

#### Part 0. 開始前準備

**1. 帳號**

| 服務 | 用來做什麼 | 建議 |
|---|---|---|
| GitHub | 放程式；網站用 GitHub Pages | 已經設好 SSH 金鑰（或用 `gh auth login` 登入）的帳號 |
| Google | 建 Google Cloud 專案（登入與雲端硬碟）；也是管理後台的第一位管理員 | 用你自己常用的 Google 帳號；不需要付款資料 |
| Neon | 資料庫 | 用 GitHub 帳號登入 |
| Render | 後端（router-backend 服務） | 用 GitHub 帳號登入 |

**2. 準備一個安全的地方記下這些值**（例如密碼管理器）。標「秘密」的不能貼到聊天、不能進 git。

| 值 | 在哪一步產生 | 要填到哪裡 | 秘密 |
|---|---|---|---|
| 網站網址 `https://mama-fufood.github.io/mama-fufood-web/` | 已知（組織與 repo 名稱決定） | Google 同意畫面的連結；來源只填 `https://mama-fufood.github.io` | |
| Web Client ID（`….apps.googleusercontent.com`） | B7 | Render 的 `MAMA_FUFOOD__GOOGLE_CLIENT_ID`、網站 `js/config.js`、App `env/prod.json` | |
| 除錯金鑰的 SHA-1 | B7 | Google Cloud 的 Android 用戶端（開發用） | |
| Neon 連線字串 | C3 | Render 的 `MAMA_FUFOOD__DATABASE_URL` | **秘密** |
| Session 金鑰 | D2 | Render 的 `MAMA_FUFOOD__SESSION_SECRET` | **秘密** |
| 後端網址 `https://router-backend-3hl2.onrender.com/mama-fufood` | 已知（router-backend 的網址加上 `/mama-fufood`） | 網站 `js/config.js`、App `env/prod.json` | |
| 簽署金鑰檔與它的密碼 | G1 | `android/key.properties`；**一定要備份** | **秘密** |
| 正式金鑰的 SHA-1 | G4 | Google Cloud 的 Android 用戶端（正式版） | |

**3. 本機工具**

- Flutter（用 FVM，版本寫在 `mama-fufood-app/.fvmrc`）與 Android Studio：照 `mama-fufood-app` README 的 Part A 裝好。
- **`keytool` 用 Android Studio 內附的那一支**：macOS 內建的 `keytool` 要另外裝 Java 才能跑。另外，中文環境下 `keytool -list -v` 會因為中文訊息的格式問題中斷，所以每次都加 `-J-Duser.language=en` 改用英文訊息。下面用到 keytool 的指令區塊，第一行都會設定 `KEYTOOL` 變數（Android Studio 裝在預設位置時的路徑），換了終端機視窗也能整段貼上。先確認這支 keytool 能用：

  ```bash
  KEYTOOL="/Applications/Android Studio.app/Contents/jbr/Contents/Home/bin/keytool"
  "$KEYTOOL" -J-Duser.language=en -help | head -1
  ```

  印出 `Key and Certificate Management Tool` 就對了。

#### Part A. 建立 repo 與推送

三個 repo（`mama-fufood`、`mama-fufood-app`、`mama-fufood-web`）都設 **Public**：GitHub 免費方案的 Pages 只能從公開 repo 發布。第四個子模組 `router-backend` 是共用的 repo，已經存在，不在這裡建立。秘密（資料庫連線字串、session 金鑰、簽署金鑰）都走環境變數或 `.gitignore`，不會因為公開而外洩。這個 repo 的 `.gitignore` 是白名單：只收 README、`.gitignore`、`.gitmodules` 與子模組。

下面的指令都用 `git -C <資料夾>` 指定是哪一個 repo，**一律在 meta repo 的資料夾（`mama-fufood/`）裡執行**，不用 `cd` 進出，也就不會在錯的資料夾裡設定或推送。每一步開頭都有「確認是否做過」，做過就跳到下一步。

**A1. 在 GitHub 建立三個空的公開 repo**

- 確認是否做過：瀏覽器打開 `https://github.com/beethoreven/mama-fufood`、`https://github.com/beethoreven/mama-fufood-app`、`https://github.com/mama-fufood/mama-fufood-web`，三個都存在就跳過。
- 做法：到 <https://github.com/new> 建立這三個 repo。Owner 選 `beethoreven`（`mama-fufood-web` 選 `mama-fufood` 組織，網站網址由它決定）、Visibility 選 **Public**；**不要**勾選加入 README、.gitignore 或授權條款，否則第一次推送會衝突。

**A2. 在本機提交**

- 確認是否做過：

  ```bash
  git log --oneline -1
  git -C mama-fufood-app log --oneline -1
  git -C mama-fufood-web log --oneline -1
  ```

  三個都印出一筆提交，而且 `cat .gitmodules` 列出 `mama-fufood-app`、`mama-fufood-web`、`router-backend` 三個子模組，就跳過。
- 做法：兩個子專案先各自提交，再在 meta 掛上子模組後提交（子模組的資料夾已經是 git repo，`git submodule add` 會直接掛上現有的 repo；`.gitmodules` 用 https 網址，別人才 clone 得到）：

  ```bash
  git -C mama-fufood-app add -A
  git -C mama-fufood-app commit -m "Initial commit"
  git -C mama-fufood-web add -A
  git -C mama-fufood-web commit -m "Initial commit"
  git submodule add https://github.com/beethoreven/mama-fufood-app.git mama-fufood-app
  git submodule add https://github.com/mama-fufood/mama-fufood-web.git mama-fufood-web
  git submodule add https://github.com/beethoreven/router-backend.git router-backend
  git add -A
  git commit -m "Add the app, web and router-backend repos as submodules"
  ```

**A3. 設定每個 repo 要推到哪裡（remote）**

- 確認是否做過：

  ```bash
  git remote -v
  git -C mama-fufood-app remote -v
  git -C mama-fufood-web remote -v
  ```

  每個 repo 的 `origin` 網址結尾都要是**它自己的名稱**：meta 是 `…/mama-fufood.git`，`mama-fufood-app` 是 `…/mama-fufood-app.git`，以此類推。三個都對就跳過。
- 沒有 `origin` 的，加上去（用 SSH 推送的話，把網址換成 `git@github.com:<owner>/<repo>.git`）：

  ```bash
  git remote add origin https://github.com/beethoreven/mama-fufood.git
  git -C mama-fufood-app remote add origin https://github.com/beethoreven/mama-fufood-app.git
  git -C mama-fufood-web remote add origin https://github.com/mama-fufood/mama-fufood-web.git
  ```

- 已經有 `origin` 但網址不對的：把那一行的 `remote add` 換成 `remote set-url`。

**A4. 推送（順序不能反：子專案先，meta 最後）**

meta 記錄的是子模組的 commit，先推 meta 會指向 GitHub 上還不存在的 commit。

- 確認是否做過：

  ```bash
  git ls-remote https://github.com/beethoreven/mama-fufood-app.git
  git -C mama-fufood-app log -1 --format=%H
  ```

  第一行印出的 `refs/heads/main` 前面那串編號，要和第二行一樣；`mama-fufood-web` 和 meta 照樣比對（meta 用 `git log -1 --format=%H`）。都一樣就跳過。
- 做法：

  ```bash
  git -C mama-fufood-app push -u origin main
  git -C mama-fufood-web push -u origin main
  git push -u origin main
  ```

**確認**：GitHub 上三個 repo 都看得到各自的檔案；`mama-fufood` repo 裡三個子模組顯示成「資料夾名稱 @ 一串 commit 編號」，點得進去。

#### Part B. Google Cloud（登入與雲端硬碟）

這個 Part 照**繁體中文介面**寫，括號裡是英文介面的名稱。

**B1. 建立專案。** 打開 <https://console.cloud.google.com/> → 上方的專案選單 → **新增專案**（New Project）→ 專案名稱填 `mama-fufood`（位置維持「無機構」）→ **建立**。建好後確認上方的專案選單顯示 `mama-fufood`，之後的步驟都在這個專案裡做。不需要設定付款帳戶。

**B2. 啟用 Google Drive API。** 左上選單 → **API 和服務 → 程式庫**（APIs & Services → Library）→ 搜尋「Google Drive API」→ 點進去 → **啟用**。

**B3. 先讓網站上線（GitHub Pages）。** B4 的「品牌」要填網站的首頁、隱私權政策、服務條款三個網址，Google 會實際打開它們；網站沒上線就填不完品牌，B6 的「發布應用程式」按鈕也會一直是灰的。網站的首頁和條款頁是純靜態檔，不需要後端，所以現在就可以上線。

1. 打開 `mama-fufood-web` 的 GitHub 頁面 → **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main`、資料夾 `/ (root)` → Save**。
2. 等一兩分鐘，同一頁上方會顯示「Your site is live at …」和網址。沒出現就是沒存到，回第 1 步確認有按 **Save**。

**確認**：下面三個網址都打得開（不是 404），條款頁顯示的是對應的文件：
- <https://mama-fufood.github.io/mama-fufood-web/>
- <https://mama-fufood.github.io/mama-fufood-web/legal.html?doc=privacy>
- <https://mama-fufood.github.io/mama-fufood-web/legal.html?doc=terms>

**B4. 品牌（Branding）。** 左上選單 → **Google Auth Platform**。第一次進去會先跑「開始使用」（Get started）精靈：應用程式名稱填 `媽媽記副食品`、使用者支援電子郵件選你的 Email、目標對象選**外部**（External）、聯絡資訊填你的 Email、勾選同意 → **建立**。**已經跑過精靈就跳過這段**（左側有「品牌」「目標對象」「用戶端」「資料存取權」等選單就是跑過了）。

接著點左側的 **品牌**，填下面這些欄位（沒提到的欄位維持原樣或留空）：

| 區塊 | 欄位 | 值 |
|---|---|---|
| 應用程式資訊 | 應用程式名稱 | `媽媽記副食品`（精靈填過就不用改） |
| 應用程式資訊 | 使用者支援電子郵件 | 你的 Email（精靈選過就不用改） |
| 應用程式標誌 | 標誌 | **不要上傳**：外部、正式版的 App 一上傳標誌就要走 Google 的品牌驗證 |
| 應用程式網域 | 應用程式首頁 | `https://mama-fufood.github.io/mama-fufood-web/` |
| 應用程式網域 | 應用程式隱私權政策連結 | `https://mama-fufood.github.io/mama-fufood-web/legal.html?doc=privacy` |
| 應用程式網域 | 應用程式服務條款連結 | `https://mama-fufood.github.io/mama-fufood-web/legal.html?doc=terms` |
| 授權網域 | 新增網域 | `mama-fufood.github.io`（**不是** `github.io`；上面三個網址的網域都要先登記在這裡，否則儲存時會報錯） |
| 開發人員聯絡資訊 | 電子郵件地址 | 你的 Email（精靈填過就不用改） |

拉到最下面按 **儲存**。品牌頁上方如果出現「需要驗證網域擁有權」之類的提示：先不用處理，繼續做 B5、B6；B6 會說發布不了時怎麼辦。

**B5. 資料存取權（Data Access）。** 左側 **資料存取權 → 新增或移除範圍**（Add or remove scopes）：
1. 在清單裡勾選 `openid`、`.../auth/userinfo.email`、`.../auth/userinfo.profile`。
2. 在下方「手動新增範圍」（Manually add scopes）貼上這兩行 → **新增至表格**（Add to table）：

   ```
   https://www.googleapis.com/auth/drive.appdata
   https://www.googleapis.com/auth/drive.file
   ```

3. 確認這兩個也被勾選 → **更新**（Update）→ 回到資料存取權頁按 **儲存**。

這五個都是 Google 分類的「非敏感」範圍，不需要送審，使用者登入時也不會看到「這個應用程式未經驗證」的警告。

**B6. 目標對象：發布成正式版（Audience）。** 左側 **目標對象** → 「發布狀態」目前是**測試中**（Testing）→ **發布應用程式**（Publish app）→ **確認**，狀態變成**正式版**（In production）。

為什麼要發布：測試中的狀態下，名稱、Email、頭像以外的權限（這裡是雲端硬碟）授權 7 天就失效，等於每週都要重新授權一次，而且只有列在「測試使用者」的帳號登得進來。

- **「發布應用程式」按鈕是灰的**：品牌還沒填完。回 B4 檢查三個網址與授權網域都填了、而且 B3 的網站打得開。
- **品牌都填完、網站也打得開，按鈕還是灰的**，或按下發布時 Google 要求驗證網域或送審：Google 開發者論壇上有好幾則一樣的回報，沒有官方解法（[論壇文章 1](https://discuss.google.dev/t/cannot-publish-app-publish-app-button-disabled-branding-page-complete-pii-removed-by-staff/401276)、[論壇文章 2](https://discuss.google.dev/t/google-auth-platform-publish-app-disabled-for-external-testing-personal-use-oauth-app/402925)）。改用替代做法：**維持測試中**，在 **目標對象 → 測試使用者 → 新增使用者**，加入會用到這個 App 的 Google 帳號。代價是雲端硬碟的授權每 7 天要在 App 裡重新同意一次（同步失敗時 App 會請你授權）。驗證 `mama-fufood.github.io` 網域要在 `mama-fufood` 組織另開一個 `mama-fufood.github.io` repo 放驗證檔，不在這份 SOP 的範圍。
- 沒有品牌驗證時，同意畫面不會顯示 App 名稱（只顯示網域），不影響功能。

**B7. 建立用戶端（Clients）。** 左側 **用戶端 → 建立用戶端**（Create client），現在先建兩個，第三個等 Part G：

1. 應用程式類型選 **網頁應用程式**（Web application）
   - 名稱：`mama-fufood-web`（只是控制台裡的標籤）。
   - 已授權的 JavaScript 來源（Authorized JavaScript origins）→ **新增 URI**，只加 `https://mama-fufood.github.io`。**只有網域**，不含 `/mama-fufood-web/` 路徑，**結尾不要斜線**。
   - 已授權的重新導向 URI：不用填。
   - **建立**之後畫面會顯示用戶端 ID（Client ID），**記下來**（之後在用戶端列表也查得到）。
   - 刻意不加 `http://localhost`：正式用戶端授權本機來源，等於讓任何人在自己電腦上的頁面都能用這個用戶端要求登入。本機預覽要試登入時，另外建一個測試用的用戶端（見網站 README）。
2. 應用程式類型選 **Android**（開發時用，除錯金鑰簽的版本）
   - 套件名稱（Package name）：`tw.com.tutorarthur.mamafufood`
   - SHA-1 憑證指紋（SHA-1 certificate fingerprint）：用下面的指令取得，複製 `SHA1:` 後面那一串：

     ```bash
     KEYTOOL="/Applications/Android Studio.app/Contents/jbr/Contents/Home/bin/keytool"
     "$KEYTOOL" -J-Duser.language=en -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android | grep SHA1
     ```

     （`~/.android/debug.keystore` 是第一次 `flutter run` 時自動產生的；找不到這個檔就先在 `mama-fufood-app` 跑一次 `fvm flutter run`。）
   - **建立**。Android 用戶端的 ID 不用填到任何地方，Google 用套件名稱加 SHA-1 對應。

**確認**：用戶端列表有一個網頁應用程式、一個 Android；品牌頁的授權網域有 `mama-fufood.github.io`；目標對象顯示正式版（或你選了替代做法的測試中加測試使用者）。

#### Part C. Neon 資料庫

**C1.** 打開 <https://neon.com/>，用 GitHub 帳號登入，方案用 Free。

**C2. 建立專案：**

| 欄位 | 值 |
|---|---|
| Project name | `mama-fufood` |
| Postgres version | **18**（和後端測試用的同一版） |
| Cloud provider | AWS |
| Region | **AWS Asia Pacific 1 (Singapore)**（建好不能改，要和 Render 同區） |

其他維持預設 → **Create project**。

**C3. 取得連線字串。** 專案首頁 → **Connect** → 打開 **Connection pooling** → 用連線字串旁邊的複製按鈕複製，之後照原樣貼上，**不要自己加或刪參數**。確認它長得像 `postgresql://…@ep-…-pooler.ap-southeast-1.aws.neon.tech/neondb?sslmode=require&channel_binding=require`：主機名稱有 **`-pooler`**、區域是 **ap-southeast-1**、問號後面有 **`sslmode=require`**（後面接 `&channel_binding=require` 是正常的）。

**C4.** 這串含有資料庫密碼：只貼到 Render 的環境變數（D2 的 `MAMA_FUFOOD__DATABASE_URL`），不要貼到聊天、不要進 git。每個專案要用自己的資料庫：router-backend 發現兩個專案的資料庫連線字串一樣時會拒絕啟動。

**確認**：Neon 的專案列表看得到 `mama-fufood`，區域顯示 Singapore。資料表不用自己建，後端第一次連上時會自動建。

#### Part D. Render 後端（router-backend 上的 mama-fufood）

後端程式在 router-backend 的 `apps/mama_fufood/`，跟著 router-backend 一起部署在 Render 的 `router-backend` 服務上，mama-fufood 掛在 `/mama-fufood` 底下。Render 服務本身（workspace、建立服務、免費額度、保活）由 router-backend 的 README 負責；這裡只加 mama-fufood 的環境變數。

**D1.** 先確認是否做過：打開 `https://router-backend-3hl2.onrender.com/mama-fufood/ready`，`"ok": true` 而且 `"database_configured": true`，就跳到 Part E。

**D2. 環境變數。** 打開 <https://dashboard.render.com/>（用 GitHub 帳號登入）→ `router-backend` 服務 → **Environment → Add Environment Variable**，加上這五個（名稱前面是 `MAMA_FUFOOD__`，**兩個底線**；值**不要加引號**）：

| 名稱 | 必填 | 說明 |
|---|---|---|
| `MAMA_FUFOOD__DATABASE_URL` | 必填 | C3 的 Neon 連線字串 |
| `MAMA_FUFOOD__GOOGLE_CLIENT_ID` | 必填 | B7 的 Web Client ID |
| `MAMA_FUFOOD__SESSION_SECRET` | 必填 | 一串亂數，在終端機執行 `python3 -c "import secrets; print(secrets.token_hex(32))"` 產生。**已經有人在用時不能換**：換了，App 的通行證和後台的登入全部失效 |
| `MAMA_FUFOOD__ALLOWED_ORIGINS` | 必填 | `https://mama-fufood.github.io`（**結尾不要斜線**，不含路徑） |
| `MAMA_FUFOOD__FIRST_ADMIN_EMAIL` | 必填 | 第一位管理員的 Google 帳號 Email |
| `MAMA_FUFOOD__DAILY_CHECK_LIMIT` | 選填 | 每人每天的檢查次數上限，預設 10 |
| `MAMA_FUFOOD__CONVERT_DAILY_LIMIT` | 選填 | 每人每天的匯入格式轉換上限，預設 5 |
| `MAMA_FUFOOD__FEEDBACK_DAILY_LIMIT` | 選填 | 每人每天的意見回饋上限，預設 3 |
| `MAMA_FUFOOD__FEEDBACK_RETENTION_DAYS` | 選填 | 意見回饋保留天數，預設 90 |
| `MAMA_FUFOOD__FEEDBACK_TABLE_LIMIT_MB` | 選填 | 意見回饋資料表的容量上限（MB），預設 150 |
| `MAMA_FUFOOD__SESSION_IDLE_DAYS` | 選填 | 後台登入連續幾天沒用就過期，預設 90 |
| `MAMA_FUFOOD__AUTH_CACHE_TTL_SECONDS` | 選填 | 管理員身分的快取秒數（拿掉權限後最慢這麼久生效），預設 30 |
| `MAMA_FUFOOD__DB_TIMEOUT_SECONDS` | 選填 | 資料庫連線的逾時秒數，預設 20 |
| `MAMA_FUFOOD__CACHE_RETRY_SECONDS` | 選填 | 公用資料快取載入失敗時的重試間隔秒數，預設 30 |

選填的不設就用預設值，一般不用設。

**Save** 之後 Render 會自動重新部署，約 2～5 分鐘。

**確認：**
- `https://router-backend-3hl2.onrender.com/ready`：`"apps"` 裡的 `"mama-fufood"` 是 `"loaded": true`。
- `https://router-backend-3hl2.onrender.com/mama-fufood/ready`：`"ok": true`，`"cache"` 裡有食材清單與單位的版本。第一次可能是 503（第一個請求才開始載入、資料庫在喚醒、第一次連上時會建表並放入第一版的食材清單與單位），等半分鐘再重新整理。
- 部署記錄說有兩個專案的值相同：資料庫連線字串或 session 金鑰和別的專案填成一樣了，新版不會上線；說值被引號包住：拿掉引號。
- `database_configured` 是 `false`：Render 沒讀到 `MAMA_FUFOOD__DATABASE_URL`（名稱拼錯、少一個底線）。

#### Part E. 保活（不用另外設）

Render 免費方案閒置 15 分鐘會休眠。router-backend 整台共用一個保活（打 router 的 `/health`，不碰資料庫），設定在 router-backend 的 README；mama-fufood 不用另外設排程。

#### Part F. 網站（GitHub Pages 與管理後台）

**F1.** 先確認是否做過：打開 `mama-fufood-web/js/config.js`，`googleClientId` 已經有值（`….apps.googleusercontent.com`）就跳到 F3。沒有的話，改 `mama-fufood-web/js/config.js`：

```js
apiBase: "https://router-backend-3hl2.onrender.com/mama-fufood",   // 後端網址，結尾不要斜線
googleClientId: "B7 的 Web Client ID",
```

只填「用戶端 ID」；B7 畫面上另外顯示的「用戶端密鑰」（`GOCSPX-` 開頭）這個專案用不到，不要填進任何檔案。後端如果不是上面這個主機，`index.html`、`admin.html` 與 `cloud.html` 開頭內容安全政策（`Content-Security-Policy`）的 `connect-src` 也要改成一樣的主機，不然瀏覽器會擋下網站對後端的請求。

改完重跑示範版的產生工具（它也會檢查 `apiBase` 和 `connect-src` 一致），再提交、推送：

```bash
python3 mama-fufood-web/demo/tools/build.py
git -C mama-fufood-web add -A
git -C mama-fufood-web commit -m "Fill in the site settings"
git -C mama-fufood-web push
```

**F2.** GitHub Pages 已在 B3 開啟，這裡不用再做；F1 推送後一兩分鐘，網站就會換成新的設定。

**F3. 確認：**
1. 打開 `https://mama-fufood.github.io/mama-fufood-web/` 看得到首頁；條款、政策、判斷邏輯說明三個頁籤都打得開。
2. 右上角用 `MAMA_FUFOOD__FIRST_ADMIN_EMAIL` 的帳號登入（後端剛喚醒時最多等一分鐘）→ 出現「管理後台」。
3. 進後台：「公用資料」看得到 11 個分組、105 種食材；「系統」分頁的快取版本與資料庫版本一致。

**F4.** 要讓其他人也當管理員：後台「管理員」分頁新增他們的 Email。

**沒有通過時：**
- 首頁沒有登入按鈕：`googleClientId` 是空的，或瀏覽器的擋廣告外掛擋掉了 Google 的登入元件（頁面會顯示原因）。
- Google 的登入視窗說來源不符：B7 的 JavaScript 來源少了 `https://mama-fufood.github.io`，或多了路徑、結尾斜線。
- 登入後顯示「連不上後端」：後端在喚醒，等一分鐘再試；一直不行就檢查 `apiBase` 與 `connect-src`。
- 瀏覽器的開發者工具顯示跨來源（CORS）被擋：Render 的 `MAMA_FUFOOD__ALLOWED_ORIGINS` 沒有包含 `https://mama-fufood.github.io`（多了路徑或結尾斜線也不行）。

#### Part G. App 的簽署金鑰

**這把金鑰非常重要：裝到手機之後，之後的每一版都要用同一把簽，否則只能先解除安裝（手機上的資料會不見）。** 金鑰檔和密碼都要備份；不能進 git。

**G1. 建立金鑰。** 先決定金鑰檔放在哪裡：放在 repo 以外、不進版控、只有自己能讀的資料夾，檔名用 `upload-keystore.jks`。下面的指令區塊第一行都設定 `KEYSTORE` 變數，把 `<金鑰檔的完整路徑>` 換成你決定的位置（例如 `/<某個資料夾>/upload-keystore.jks`），每個區塊都要換成同一個值：

```bash
KEYSTORE="<金鑰檔的完整路徑>"
KEYTOOL="/Applications/Android Studio.app/Contents/jbr/Contents/Home/bin/keytool"
mkdir -p "$(dirname "$KEYSTORE")"
chmod 700 "$(dirname "$KEYSTORE")"
"$KEYTOOL" -J-Duser.language=en -genkeypair -v -keystore "$KEYSTORE" -keyalg RSA -keysize 4096 -validity 10000 -alias upload -dname "CN=mama-fufood"
chmod 600 "$KEYSTORE"
```

指令只會問密碼：自己訂一組（至少 6 個字），輸入兩次，畫面不會顯示。

憑證的欄位（姓名、組織、城市、國家）會寫進 App 安裝檔裡，**任何人拿到 APK 都讀得到**，所以刻意用 `-dname "CN=mama-fufood"` 只寫專案名稱，不填個人資料。

**G2.** 建立 `mama-fufood-app/android/key.properties`（是 `android` 資料夾裡，不是 `mama-fufood-app/` 底下；已經在 `.gitignore` 裡）。`storeFile` 要寫完整路徑，`~` 不會被展開：

```properties
storePassword=你剛剛訂的密碼
keyPassword=你剛剛訂的密碼
keyAlias=upload
storeFile=金鑰檔的完整路徑
```

`storeFile` 填 G1 的 `KEYSTORE` 那個值，不要用 `~` 開頭。

（用 G1 的指令建立的金鑰，金鑰密碼和金鑰庫密碼是同一組。）

**G3. 備份。** 金鑰只存在這台電腦，電腦壞掉或遺失就沒了，所以要備份到電腦以外的地方：

- **金鑰檔**：複製一份到雲端硬碟或隨身碟。
- **密碼**：放進密碼管理器，**不要和金鑰檔放在同一個地方**。只拿到金鑰檔、沒有密碼，是沒辦法拿來簽 App 的；兩樣分開放，其中一邊外洩也還安全。
- 備份好之後，把備份的檔案下載回來，用 G4 的指令（`KEYSTORE` 設成下載的檔案）跑一次，印出同一個 SHA-1 就代表備份是好的。

App 還沒上架時，手機上的 App 只認這一把金鑰。上架 Google Play 之後，Google 會另外保管正式的簽署金鑰，這一把變成「上傳金鑰」，遺失時可以向 Google 申請重設。

**G4.** 取得這把金鑰的 SHA-1，回到 Google Auth Platform 的 **用戶端 → 建立用戶端 → 應用程式類型選 Android**（Clients → Create client → Android），建立第三個用戶端（套件名稱一樣是 `tw.com.tutorarthur.mamafufood`）：

```bash
KEYSTORE="<金鑰檔的完整路徑>"
KEYTOOL="/Applications/Android Studio.app/Contents/jbr/Contents/Home/bin/keytool"
"$KEYTOOL" -J-Duser.language=en -list -v -keystore "$KEYSTORE" -alias upload | grep SHA1
```

**確認**：Google Cloud 的用戶端列表有兩個 Android 用戶端，SHA-1 不一樣。

#### Part H. 打包與安裝到手機

**只是要裝到手機：不用自己打包。** 每一版的安裝檔都放在 [`mama-fufood-app` 的 GitHub Release](https://github.com/beethoreven/mama-fufood-app/releases/latest)，網站首頁的「下載最新版媽媽記副食品」也連到這裡。用手機的瀏覽器下載 `mama-fufood-<版本>.apk` 直接安裝（第一次會問要不要允許瀏覽器安裝 App，選允許）。下面是自己打包、用 USB 線安裝的做法。

**H1.** 在 `mama-fufood-app/env/` 建立 `prod.json`（已經在 `.gitignore` 裡），照 `prod.example.json` 填：

```json
{
  "MFF_API_BASE": "https://router-backend-3hl2.onrender.com/mama-fufood",
  "MFF_WEB_CLIENT_ID": "B7 的 Web Client ID"
}
```

**H2. 打包正式版：**

```bash
cd mama-fufood-app
fvm flutter build apk --release --dart-define-from-file=env/prod.json
```

產出 `build/app/outputs/flutter-apk/app-release.apk`，同一個資料夾還會有一份檔名帶版本號的 `mama-fufood-<版本>.apk`，內容一樣，要留存或傳給別人時用這份。沒有 `key.properties` 時打包會直接停下來並說明原因（避免不小心用除錯金鑰簽）。

**H3. 手機打開 USB 偵錯**（Samsung 的路徑；其他廠牌名稱略有不同）：**設定 → 關於手機 → 軟體資訊 → 連點「版本號碼」7 次**（會要求輸入手機的解鎖密碼）→ 回到設定，最下面多了「**開發人員選項**」→ 打開「**USB 偵錯**」。

**H4. 安裝：** 用 USB 線接上電腦，手機跳出「允許 USB 偵錯嗎？」按允許，然後（還在 `mama-fufood-app` 資料夾）：

```bash
adb devices
adb install -r build/app/outputs/flutter-apk/app-release.apk
```

`adb devices` 要列出手機，狀態是 `device`；如果是 `unauthorized`，看手機上有沒有跳出允許的視窗。安裝成功會顯示 `Success`。

**沒有通過時：**
- 安裝被拒、說和已安裝的版本簽署不相容：這支手機上已經有一個用**別的金鑰**簽的同名 App（例如之前裝過除錯版）。只能先解除安裝舊的（那支 App 的資料會不見，先匯出）再裝。
- App 裡用 Google 登入時說開發者設定不正確：Google Cloud 裡沒有和這個安裝檔相符的 Android 用戶端，檢查套件名稱與 SHA-1（正式版要用 G4 的 SHA-1）。

#### Part I. 把各邊接起來（檢查清單）

**少任何一項，登入或連線都會失敗：**

1. Google 同意畫面：授權網域有 `mama-fufood.github.io`；權限範圍有 `drive.appdata` 與 `drive.file`；狀態是正式版（或測試中加測試使用者）。
2. Google「網頁應用程式」用戶端的「已授權的 JavaScript 來源」有 `https://mama-fufood.github.io`。
3. Google 有兩個 Android 用戶端：除錯金鑰與正式金鑰各一個 SHA-1，套件名稱都是 `tw.com.tutorarthur.mamafufood`。
4. Render 的 `router-backend` 服務：`MAMA_FUFOOD__ALLOWED_ORIGINS` 包含 `https://mama-fufood.github.io`，`MAMA_FUFOOD__GOOGLE_CLIENT_ID` = Web Client ID。
5. 網站 `js/config.js`：`apiBase` = 後端網址、`googleClientId` = Web Client ID；`index.html`、`admin.html`、`cloud.html` 的 `connect-src` 有後端主機。
6. App `env/prod.json`：`MFF_API_BASE` = 後端網址、`MFF_WEB_CLIENT_ID` = Web Client ID；改了要重新打包。

#### Part J. 驗收

| 步驟 | 預期 |
|---|---|
| 第一次打開 | 深色的啟動畫面（只有圖示）→ 資料運用原則，捲到最下面才能按「我了解了」→ 輸入第一個寶寶名稱 |
| 月曆點一天 → 新增紀錄 → 儲存 | 月曆那一格出現「emoji + 食材名稱」 |
| 右上角 Google 登入 | 系統的帳號選擇畫面，登入後換成頭像 |
| 從「最近使用的 App」把 App 滑掉，再打開 | 直接是登入狀態（還是頭像），**不會**跳出選帳號畫面 |
| App 設定 → 檢查更新 | 「App 已是最新版，公用資料已是最新」，並顯示今天還剩幾次 |
| App 設定 → 打開「紀錄與雲端同步」 | 跳出 Google 的雲端硬碟授權；之後「最後同步」有時間 |
| 打開「照片存到雲端」，新增一筆有照片的紀錄 | 雲端硬碟出現「媽媽記副食品/照片」資料夾與照片 |
| 匯入/匯出 → 匯出 | 「匯出完成」，雲端硬碟「媽媽記副食品」資料夾有 `.mff` 檔 |
| 意見回饋 → 送出 | 管理後台「意見回饋」看得到，Email 是你的帳號 |
| 第二支手機登入同一個帳號、打開同步 | 兩支手機的紀錄會合併（同一筆兩邊都改才會問你保留哪一邊） |

### 已知限制

- 還沒有上架 Google Play：商店素材、封閉測試、Data safety 等都還沒做。
- Google 同意畫面在發布時會不會要求驗證網域，事先無法確認，所以 B6 寫了替代做法。
- Android 的開發者驗證：Google 從 2026-09-30 起在部分國家要求 App 的開發者向 Google 登記才能安裝，2027 年起擴大到全球；用 `adb` 安裝仍然可以。
- Neon 免費方案的額度：方案頁有「每月 100 CU-hours」與「50」兩種寫法，建立前再確認一次。

---

## English

*媽媽記副食品* ("Mama's Baby Food Log") is an app for new parents to log a baby's complementary food. This repo is the project overview: it wires the three subsystems and the end-to-end tests together with git submodules so a single `clone` gets the whole codebase. This repo itself **is never deployed**; each subsystem is deployed or built on its own (see the table below). For technical details and design rationale, see each subsystem's README.

Records live only on the phone and in the user's own Google Drive; the backend only handles public data (the food list and units), the daily check and feedback, and never touches any baby's data. This app is for record-keeping and reference only, not a judgement based on medical knowledge.

### Subsystems

| Subsystem | Repo | Deployment / output |
|---|---|---|
| Android app | [`mama-fufood-app`](https://github.com/beethoreven/mama-fufood-app) | Built as an APK, published on GitHub Releases or installed with `adb` (not yet on Google Play) |
| Backend API | `apps/mama_fufood/` in [`router-backend`](https://github.com/beethoreven/router-backend) (a backend shared by several projects) | Render (`https://router-backend-3hl2.onrender.com/mama-fufood`) |
| Website and admin console | [`mama-fufood-web`](https://github.com/mama-fufood/mama-fufood-web) | GitHub Pages (`https://mama-fufood.github.io/mama-fufood-web/`) |
| End-to-end tests | [`mama-fufood-playwright`](https://github.com/beethoreven/mama-fufood-playwright) | Not deployed; tests for the website, admin console, demo and API, run locally |

The database is Neon Postgres 18 in **ap-southeast-1 (Singapore)**, the same region as Render. This is a precondition, not a tweak: with the two in different regions a single query takes over a second; in the same region it takes tens of milliseconds. A Neon project's region cannot be changed after creation.

### Usage

**Getting all the code for the first time:**

```bash
git clone --recurse-submodules https://github.com/beethoreven/mama-fufood.git
```

**Already cloned, just need to fetch the submodules:**

```bash
git submodule update --init --recursive
```

**Updating a submodule to the latest version of its own repo:**

```bash
cd mama-fufood-app   # or mama-fufood-web, router-backend
git pull origin main
cd ..
git add mama-fufood-app
git commit -m "Update mama-fufood-app submodule pointer"
```

The final `git add` + `commit` cannot be skipped: without it, the submodule's files are new on your machine, but this repo still records the old commit to point at, so anyone who `clone`s it gets the old version.

---

### Setup Guide

The setup steps live here on purpose rather than in the subsystem READMEs: they span three subsystems and Google Cloud, with several cross-references, and split apart nobody could follow them through in one go:

1. The Google Cloud "Web application" client ID → router-backend's `MAMA_FUFOOD__GOOGLE_CLIENT_ID`, the website's `googleClientId` in `js/config.js`, and the app's `MFF_WEB_CLIENT_ID` in `env/prod.json` (the same value in all three).
2. The website's URL → router-backend's `MAMA_FUFOOD__ALLOWED_ORIGINS`, the Google client's "Authorized JavaScript origins", and the Google consent screen's "Authorized domains" and links.
3. The backend's URL → the website's `apiBase` in `js/config.js` (and `connect-src` in the content security policy of `index.html`, `admin.html` and `cloud.html`), and the app's `MFF_API_BASE` in `env/prod.json`.
4. The SHA-1 of the app's signing key → the Android client in Google Cloud.

Follow Part 0 and A–J in order. The backend is the shared router-backend: the Render service itself and its keep-alive are set up per router-backend's README; this guide covers only the settings mama-fufood adds (Part D). You sign in to and configure the external services yourself; menu names on screen may differ slightly from what is written here (Google, Render and Neon redesign occasionally), and that is fine as long as the meaning matches. Every Part ends with a "Check"; don't move on until it passes.

#### Part 0. Before You Start

**1. Accounts**

| Service | Used for | Suggestion |
|---|---|---|
| GitHub | Hosting the code; GitHub Pages for the website | An account with an SSH key set up (or signed in with `gh auth login`) |
| Google | The Google Cloud project (sign-in and Drive); also the first admin of the admin console | Your usual Google account; no billing details needed |
| Neon | Database | Sign in with GitHub |
| Render | Backend (the router-backend service) | Sign in with GitHub |

**2. Prepare a safe place to record these values** (e.g. a password manager). Values marked "secret" must never be pasted into a chat or committed to git.

| Value | Produced in step | Goes into | Secret |
|---|---|---|---|
| Website URL `https://mama-fufood.github.io/mama-fufood-web/` | Known (set by the organization and repo name) | Links on the Google consent screen; origins take only `https://mama-fufood.github.io` | |
| Web Client ID (`….apps.googleusercontent.com`) | B7 | Render's `MAMA_FUFOOD__GOOGLE_CLIENT_ID`, the website's `js/config.js`, the app's `env/prod.json` | |
| SHA-1 of the debug key | B7 | The Android client in Google Cloud (development) | |
| Neon connection string | C3 | Render's `MAMA_FUFOOD__DATABASE_URL` | **Secret** |
| Session secret | D2 | Render's `MAMA_FUFOOD__SESSION_SECRET` | **Secret** |
| Backend URL `https://router-backend-3hl2.onrender.com/mama-fufood` | Known (router-backend's URL plus `/mama-fufood`) | The website's `js/config.js`, the app's `env/prod.json` | |
| Signing keystore and its password | G1 | `android/key.properties`; **must be backed up** | **Secret** |
| SHA-1 of the release key | G4 | The Android client in Google Cloud (release) | |

**3. Local tools**

- Flutter (via FVM; the version is in `mama-fufood-app/.fvmrc`) and Android Studio: install them per Part A of the `mama-fufood-app` README.
- **Use the `keytool` bundled with Android Studio**: the `keytool` built into macOS needs a separately installed Java to run. Also, in a Chinese locale `keytool -list -v` aborts on a message-formatting problem, so every call adds `-J-Duser.language=en` to switch to English messages. Every command block below that uses keytool sets a `KEYTOOL` variable on its first line (the path when Android Studio is installed in its default location), so each block can be pasted whole even in a new terminal window. First check that this keytool works:

  ```bash
  KEYTOOL="/Applications/Android Studio.app/Contents/jbr/Contents/Home/bin/keytool"
  "$KEYTOOL" -J-Duser.language=en -help | head -1
  ```

  It should print `Key and Certificate Management Tool`.

#### Part A. Create the Repos and Push

All three repos (`mama-fufood`, `mama-fufood-app`, `mama-fufood-web`) are **Public**: GitHub Pages on the free plan only publishes from public repos. The fourth submodule, `router-backend`, is a shared repo that already exists and is not created here. Secrets (the database connection string, the session secret, the signing key) all go through environment variables or `.gitignore`, so making the repos public doesn't leak them. This repo's `.gitignore` is an allowlist: it only accepts the README, `.gitignore`, `.gitmodules` and the submodules.

The commands below all name the repo with `git -C <folder>` and **are always run from the meta repo's folder (`mama-fufood/`)**, with no `cd` in and out, so nothing gets configured or pushed from the wrong folder. Every step starts with "check whether it's done"; if it is, skip to the next step.

**A1. Create three empty public repos on GitHub**

- Check whether it's done: open `https://github.com/beethoreven/mama-fufood`, `https://github.com/beethoreven/mama-fufood-app` and `https://github.com/mama-fufood/mama-fufood-web` in a browser; if all three exist, skip.
- How: create the three repos at <https://github.com/new>. Owner `beethoreven` (for `mama-fufood-web`, the `mama-fufood` organization, which determines the website's URL), Visibility **Public**; **don't** tick adding a README, .gitignore or license, or the first push will conflict.

**A2. Commit locally**

- Check whether it's done:

  ```bash
  git log --oneline -1
  git -C mama-fufood-app log --oneline -1
  git -C mama-fufood-web log --oneline -1
  ```

  If all three print a commit and `cat .gitmodules` lists the three submodules `mama-fufood-app`, `mama-fufood-web` and `router-backend`, skip.
- How: commit the two subprojects first, then add the submodules in meta and commit (the submodule folders are already git repos, so `git submodule add` attaches the existing repos; `.gitmodules` uses https URLs so others can clone them):

  ```bash
  git -C mama-fufood-app add -A
  git -C mama-fufood-app commit -m "Initial commit"
  git -C mama-fufood-web add -A
  git -C mama-fufood-web commit -m "Initial commit"
  git submodule add https://github.com/beethoreven/mama-fufood-app.git mama-fufood-app
  git submodule add https://github.com/mama-fufood/mama-fufood-web.git mama-fufood-web
  git submodule add https://github.com/beethoreven/router-backend.git router-backend
  git add -A
  git commit -m "Add the app, web and router-backend repos as submodules"
  ```

**A3. Set where each repo pushes to (remote)**

- Check whether it's done:

  ```bash
  git remote -v
  git -C mama-fufood-app remote -v
  git -C mama-fufood-web remote -v
  ```

  Each repo's `origin` URL must end with **its own name**: meta's is `…/mama-fufood.git`, `mama-fufood-app`'s is `…/mama-fufood-app.git`, and so on. If all three are right, skip.
- Add `origin` where it's missing (to push over SSH, use `git@github.com:<owner>/<repo>.git` instead):

  ```bash
  git remote add origin https://github.com/beethoreven/mama-fufood.git
  git -C mama-fufood-app remote add origin https://github.com/beethoreven/mama-fufood-app.git
  git -C mama-fufood-web remote add origin https://github.com/mama-fufood/mama-fufood-web.git
  ```

- Where `origin` exists but the URL is wrong: replace `remote add` with `remote set-url` on that line.

**A4. Push (order matters: subprojects first, meta last)**

Meta records the submodules' commits; pushing meta first would point at commits that don't exist on GitHub yet.

- Check whether it's done:

  ```bash
  git ls-remote https://github.com/beethoreven/mama-fufood-app.git
  git -C mama-fufood-app log -1 --format=%H
  ```

  The hash before `refs/heads/main` on the first line must equal the second line; compare `mama-fufood-web` and meta the same way (for meta, `git log -1 --format=%H`). If all match, skip.
- How:

  ```bash
  git -C mama-fufood-app push -u origin main
  git -C mama-fufood-web push -u origin main
  git push -u origin main
  ```

**Check**: each of the three repos on GitHub shows its files; in the `mama-fufood` repo the three submodules appear as "folder name @ a commit hash" and are clickable.

#### Part B. Google Cloud (Sign-in and Drive)

This Part follows the **Traditional Chinese UI**; the English UI names are in parentheses in the Chinese version and used directly here.

**B1. Create the project.** Open <https://console.cloud.google.com/> → the project menu at the top → **New Project** → project name `mama-fufood` (leave location as "No organization") → **Create**. Afterwards make sure the project menu at the top shows `mama-fufood`; every later step happens in this project. No billing account is needed.

**B2. Enable the Google Drive API.** Top-left menu → **APIs & Services → Library** → search "Google Drive API" → open it → **Enable**.

**B3. Put the website live first (GitHub Pages).** B4's "Branding" needs three URLs for the website's home page, privacy policy and terms of service, and Google actually opens them; without the website live you can't finish Branding, and B6's "Publish app" button stays grey. The home page and the terms pages are plain static files that need no backend, so they can go live now.

1. Open `mama-fufood-web` on GitHub → **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main`, folder `/ (root)` → Save**.
2. Wait a minute or two; the top of the same page shows "Your site is live at …" with the URL. If it doesn't, the setting wasn't saved; go back to step 1 and make sure you pressed **Save**.

**Check**: all three URLs open (not 404), and the terms pages show the matching document:
- <https://mama-fufood.github.io/mama-fufood-web/>
- <https://mama-fufood.github.io/mama-fufood-web/legal.html?doc=privacy>
- <https://mama-fufood.github.io/mama-fufood-web/legal.html?doc=terms>

**B4. Branding.** Top-left menu → **Google Auth Platform**. The first visit runs a **Get started** wizard: app name `媽媽記副食品`, user support email your email, audience **External**, contact information your email, tick agree → **Create**. **Skip this if the wizard already ran** (the left side has menus such as Branding, Audience, Clients and Data Access).

Then click **Branding** on the left and fill these fields (leave fields not mentioned as they are or empty):

| Section | Field | Value |
|---|---|---|
| App information | App name | `媽媽記副食品` (no change needed if the wizard set it) |
| App information | User support email | Your email (no change needed if the wizard set it) |
| App logo | Logo | **Don't upload**: an external, in-production app that uploads a logo must go through Google's brand verification |
| App domain | Application home page | `https://mama-fufood.github.io/mama-fufood-web/` |
| App domain | Application privacy policy link | `https://mama-fufood.github.io/mama-fufood-web/legal.html?doc=privacy` |
| App domain | Application terms of service link | `https://mama-fufood.github.io/mama-fufood-web/legal.html?doc=terms` |
| Authorized domains | Add domain | `mama-fufood.github.io` (**not** `github.io`; the domain of the three URLs above must be registered here first, or saving fails) |
| Developer contact information | Email addresses | Your email (no change needed if the wizard set it) |

Scroll to the bottom and press **Save**. If the Branding page then shows a notice like "domain ownership verification required": ignore it for now and continue with B5 and B6; B6 explains what to do if publishing doesn't work.

**B5. Data Access.** On the left, **Data Access → Add or remove scopes**:
1. Tick `openid`, `.../auth/userinfo.email` and `.../auth/userinfo.profile` in the list.
2. Paste these two lines under **Manually add scopes** → **Add to table**:

   ```
   https://www.googleapis.com/auth/drive.appdata
   https://www.googleapis.com/auth/drive.file
   ```

3. Make sure these two are ticked too → **Update** → back on the Data Access page press **Save**.

All five are scopes Google classes as "non-sensitive", so no review is needed and users won't see the "this app isn't verified" warning when signing in.

**B6. Audience: publish to production.** On the left, **Audience** → "Publishing status" is currently **Testing** → **Publish app** → **Confirm**; the status becomes **In production**.

Why publish: in Testing, grants for scopes beyond name, email and profile picture (here, Drive) expire after 7 days, meaning re-authorizing every week, and only accounts listed as "Test users" can sign in.

- **The "Publish app" button is grey**: Branding isn't complete. Go back to B4 and check that the three URLs and the authorized domain are filled in and that B3's website opens.
- **Branding is complete and the website opens, but the button is still grey**, or Google asks for domain verification or review when you publish: there are several identical reports on the Google developer forums and no official fix ([forum post 1](https://discuss.google.dev/t/cannot-publish-app-publish-app-button-disabled-branding-page-complete-pii-removed-by-staff/401276), [forum post 2](https://discuss.google.dev/t/google-auth-platform-publish-app-disabled-for-external-testing-personal-use-oauth-app/402925)). Use the alternative: **stay in Testing** and add the Google accounts that will use the app under **Audience → Test users → Add users**. The cost is that the Drive grant must be re-approved in the app every 7 days (the app asks you to authorize when sync fails). Verifying the `mama-fufood.github.io` domain requires a separate `mama-fufood.github.io` repo in the `mama-fufood` organization to host the verification file, which is outside this guide's scope.
- Without brand verification the consent screen shows only the domain, not the app name; this doesn't affect functionality.

**B7. Create clients.** On the left, **Clients → Create client**; create two now, the third comes in Part G:

1. Application type **Web application**
   - Name: `mama-fufood-web` (just a label in the console).
   - Authorized JavaScript origins → **Add URI**, add only `https://mama-fufood.github.io`. **Domain only**, without the `/mama-fufood-web/` path, **no trailing slash**.
   - Authorized redirect URIs: leave empty.
   - After **Create** the screen shows the Client ID; **record it** (it's also visible in the client list later).
   - `http://localhost` is deliberately not added: authorizing a local origin on the production client would let a page on anyone's own computer request sign-in with this client. To try sign-in while previewing locally, create a separate test client (see the website README).
2. Application type **Android** (for development, builds signed with the debug key)
   - Package name: `tw.com.tutorarthur.mamafufood`
   - SHA-1 certificate fingerprint: get it with the command below and copy the string after `SHA1:`:

     ```bash
     KEYTOOL="/Applications/Android Studio.app/Contents/jbr/Contents/Home/bin/keytool"
     "$KEYTOOL" -J-Duser.language=en -list -v -keystore ~/.android/debug.keystore -alias androiddebugkey -storepass android -keypass android | grep SHA1
     ```

     (`~/.android/debug.keystore` is created automatically on the first `flutter run`; if it isn't there, run `fvm flutter run` once in `mama-fufood-app`.)
   - **Create**. The Android client's ID doesn't go anywhere; Google matches it by package name plus SHA-1.

**Check**: the client list has one Web application and one Android client; Branding's authorized domains include `mama-fufood.github.io`; Audience shows In production (or, if you chose the alternative, Testing with test users).

#### Part C. Neon Database

**C1.** Open <https://neon.com/>, sign in with GitHub, use the Free plan.

**C2. Create the project:**

| Field | Value |
|---|---|
| Project name | `mama-fufood` |
| Postgres version | **18** (the same version the backend tests use) |
| Cloud provider | AWS |
| Region | **AWS Asia Pacific 1 (Singapore)** (cannot be changed later; must match Render's region) |

Leave the rest as default → **Create project**.

**C3. Get the connection string.** Project home → **Connect** → turn on **Connection pooling** → copy with the button next to the connection string and paste it as is later; **don't add or remove parameters yourself**. Check that it looks like `postgresql://…@ep-…-pooler.ap-southeast-1.aws.neon.tech/neondb?sslmode=require&channel_binding=require`: the host name contains **`-pooler`**, the region is **ap-southeast-1**, and after the question mark there is **`sslmode=require`** (a following `&channel_binding=require` is normal).

**C4.** This string contains the database password: paste it only into Render's environment variable (`MAMA_FUFOOD__DATABASE_URL` in D2), never into a chat or git. Each project needs its own database: router-backend refuses to start if two projects have the same database connection string.

**Check**: the Neon project list shows `mama-fufood` with region Singapore. You don't create tables yourself; the backend creates them on first connection.

#### Part D. Render Backend (mama-fufood on router-backend)

The backend code is in router-backend's `apps/mama_fufood/` and is deployed with router-backend as Render's `router-backend` service, with mama-fufood mounted under `/mama-fufood`. The Render service itself (workspace, creating the service, free quota, keep-alive) is covered by router-backend's README; this Part only adds mama-fufood's environment variables.

**D1.** Check whether it's done first: open `https://router-backend-3hl2.onrender.com/mama-fufood/ready`; if it shows `"ok": true` and `"database_configured": true`, skip to Part E.

**D2. Environment variables.** Open <https://dashboard.render.com/> (sign in with GitHub) → the `router-backend` service → **Environment → Add Environment Variable**, and add these five (the names start with `MAMA_FUFOOD__`, **two underscores**; **no quotes** around the values):

| Name | Required | Description |
|---|---|---|
| `MAMA_FUFOOD__DATABASE_URL` | Required | The Neon connection string from C3 |
| `MAMA_FUFOOD__GOOGLE_CLIENT_ID` | Required | The Web Client ID from B7 |
| `MAMA_FUFOOD__SESSION_SECRET` | Required | A random string; generate it in a terminal with `python3 -c "import secrets; print(secrets.token_hex(32))"`. **Can't be changed once people are using it**: changing it invalidates every app pass and admin sign-in |
| `MAMA_FUFOOD__ALLOWED_ORIGINS` | Required | `https://mama-fufood.github.io` (**no trailing slash**, no path) |
| `MAMA_FUFOOD__FIRST_ADMIN_EMAIL` | Required | The Google account email of the first admin |
| `MAMA_FUFOOD__DAILY_CHECK_LIMIT` | Optional | Daily check limit per user, default 10 |
| `MAMA_FUFOOD__CONVERT_DAILY_LIMIT` | Optional | Daily import format conversion limit per user, default 5 |
| `MAMA_FUFOOD__FEEDBACK_DAILY_LIMIT` | Optional | Daily feedback limit per user, default 3 |
| `MAMA_FUFOOD__FEEDBACK_RETENTION_DAYS` | Optional | Days feedback is kept, default 90 |
| `MAMA_FUFOOD__FEEDBACK_TABLE_LIMIT_MB` | Optional | Size cap of the feedback table (MB), default 150 |
| `MAMA_FUFOOD__SESSION_IDLE_DAYS` | Optional | Days without use after which an admin sign-in expires, default 90 |
| `MAMA_FUFOOD__AUTH_CACHE_TTL_SECONDS` | Optional | Seconds the admin identity is cached (removing a permission takes effect within this time), default 30 |
| `MAMA_FUFOOD__DB_TIMEOUT_SECONDS` | Optional | Database connection timeout in seconds, default 20 |
| `MAMA_FUFOOD__CACHE_RETRY_SECONDS` | Optional | Seconds between retries when the public data cache fails to load, default 30 |

Optional ones fall back to their defaults when unset and normally don't need setting.

After **Save**, Render redeploys automatically; it takes about 2–5 minutes.

**Check:**
- `https://router-backend-3hl2.onrender.com/ready`: `"mama-fufood"` under `"apps"` is `"loaded": true`.
- `https://router-backend-3hl2.onrender.com/mama-fufood/ready`: `"ok": true`, and `"cache"` has versions for the food list and units. The first time it may be 503 (loading starts on the first request, the database is waking up, and the first connection creates the tables and inserts the first food list and units); wait half a minute and reload.
- The deploy log says two projects have the same value: the database connection string or session secret matches another project's, and the new version won't go live; it says a value is wrapped in quotes: remove the quotes.
- `database_configured` is `false`: Render didn't read `MAMA_FUFOOD__DATABASE_URL` (name misspelled, or one underscore missing).

#### Part E. Keep-alive (Nothing to Set Up)

Render's free plan sleeps after 15 idle minutes. The whole router-backend shares one keep-alive (hitting the router's `/health`, which doesn't touch the database), set up per router-backend's README; mama-fufood needs no schedule of its own.

#### Part F. Website (GitHub Pages and Admin Console)

**F1.** Check whether it's done first: open `mama-fufood-web/js/config.js`; if `googleClientId` already has a value (`….apps.googleusercontent.com`), skip to F3. Otherwise edit `mama-fufood-web/js/config.js`:

```js
apiBase: "https://router-backend-3hl2.onrender.com/mama-fufood",   // backend URL, no trailing slash
googleClientId: "Web Client ID from B7",
```

Fill in only the "Client ID"; the "Client secret" (starting with `GOCSPX-`) also shown in B7 isn't used by this project and must not go into any file. If the backend is on a different host from the one above, change the backend host in `connect-src` of the content security policy (`Content-Security-Policy`) at the top of `index.html`, `admin.html` and `cloud.html` to match, or the browser will block the website's requests to the backend.

After editing, rerun the demo generator (it also checks that `apiBase` and `connect-src` agree), then commit and push:

```bash
python3 mama-fufood-web/demo/tools/build.py
git -C mama-fufood-web add -A
git -C mama-fufood-web commit -m "Fill in the site settings"
git -C mama-fufood-web push
```

**F2.** GitHub Pages was turned on in B3, so nothing to do here; a minute or two after F1's push, the website picks up the new settings.

**F3. Check:**
1. `https://mama-fufood.github.io/mama-fufood-web/` shows the home page; the terms, policy and judgement-logic tabs all open.
2. Sign in at the top right with the `MAMA_FUFOOD__FIRST_ADMIN_EMAIL` account (up to a minute while the backend wakes up) → "Admin console" appears.
3. In the console: "Public data" shows 11 groups and 105 foods; on the "System" tab the cache version matches the database version.

**F4.** To make others admins too: add their email on the console's "Admins" tab.

**If it doesn't pass:**
- No sign-in button on the home page: `googleClientId` is empty, or an ad blocker blocked Google's sign-in widget (the page explains which).
- Google's sign-in window says the origin doesn't match: B7's JavaScript origins lack `https://mama-fufood.github.io`, or include a path or trailing slash.
- "Can't reach the backend" after signing in: the backend is waking up; try again in a minute. If it persists, check `apiBase` and `connect-src`.
- The browser's developer tools show a cross-origin (CORS) block: Render's `MAMA_FUFOOD__ALLOWED_ORIGINS` doesn't include `https://mama-fufood.github.io` (a path or trailing slash also breaks it).

#### Part G. The App's Signing Key

**This key is critical: once a build is on a phone, every later version must be signed with the same key, or the app must first be uninstalled (losing the data on the phone).** Back up both the keystore and the password; never commit them.

**G1. Create the key.** First decide where the keystore goes: a folder outside the repo, not under version control, readable only by you, with the file named `upload-keystore.jks`. Each command block below sets a `KEYSTORE` variable on its first line; replace `<full path to the keystore>` with the location you chose (e.g. `/<some folder>/upload-keystore.jks`), using the same value in every block:

```bash
KEYSTORE="<full path to the keystore>"
KEYTOOL="/Applications/Android Studio.app/Contents/jbr/Contents/Home/bin/keytool"
mkdir -p "$(dirname "$KEYSTORE")"
chmod 700 "$(dirname "$KEYSTORE")"
"$KEYTOOL" -J-Duser.language=en -genkeypair -v -keystore "$KEYSTORE" -keyalg RSA -keysize 4096 -validity 10000 -alias upload -dname "CN=mama-fufood"
chmod 600 "$KEYSTORE"
```

The command only asks for a password: choose one (at least 6 characters) and enter it twice; nothing is shown on screen.

The certificate's fields (name, organization, city, country) are written into the app's installer, and **anyone with the APK can read them**, so `-dname "CN=mama-fufood"` deliberately records only the project name and no personal details.

**G2.** Create `mama-fufood-app/android/key.properties` (inside the `android` folder, not directly under `mama-fufood-app/`; it's already in `.gitignore`). `storeFile` must be a full path; `~` isn't expanded:

```properties
storePassword=the password you just chose
keyPassword=the password you just chose
keyAlias=upload
storeFile=full path to the keystore
```

Set `storeFile` to the same value as `KEYSTORE` in G1; don't start it with `~`.

(For a key created with G1's command, the key password and keystore password are the same.)

**G3. Back up.** The key exists only on this computer; if the computer breaks or is lost, the key is gone, so back it up somewhere off the computer:

- **The keystore**: copy it to cloud storage or a USB drive.
- **The password**: put it in a password manager, **not in the same place as the keystore**. The keystore alone, without the password, can't sign an app; keeping them apart means a leak of either one is still safe.
- After backing up, download the backup and run G4's command with `KEYSTORE` set to the downloaded file; printing the same SHA-1 means the backup is good.

Until the app is on Google Play, the app on phones only accepts this one key. Once it's on Google Play, Google keeps the actual signing key and this one becomes the "upload key", which Google can reset if lost.

**G4.** Get this key's SHA-1, go back to Google Auth Platform's **Clients → Create client → Application type Android**, and create the third client (package name again `tw.com.tutorarthur.mamafufood`):

```bash
KEYSTORE="<full path to the keystore>"
KEYTOOL="/Applications/Android Studio.app/Contents/jbr/Contents/Home/bin/keytool"
"$KEYTOOL" -J-Duser.language=en -list -v -keystore "$KEYSTORE" -alias upload | grep SHA1
```

**Check**: Google Cloud's client list has two Android clients with different SHA-1s.

#### Part H. Build and Install on a Phone

**Just installing on a phone: you don't need to build.** Every version's installer is on [`mama-fufood-app`'s GitHub Releases](https://github.com/beethoreven/mama-fufood-app/releases/latest), which the website's "Download the latest 媽媽記副食品" link also points to. Download `mama-fufood-<version>.apk` with the phone's browser and install it (the first time it asks whether to let the browser install apps; allow it). Below is how to build it yourself and install over USB.

**H1.** Create `prod.json` in `mama-fufood-app/env/` (already in `.gitignore`), following `prod.example.json`:

```json
{
  "MFF_API_BASE": "https://router-backend-3hl2.onrender.com/mama-fufood",
  "MFF_WEB_CLIENT_ID": "Web Client ID from B7"
}
```

**H2. Build the release:**

```bash
cd mama-fufood-app
fvm flutter build apk --release --dart-define-from-file=env/prod.json
```

This produces `build/app/outputs/flutter-apk/app-release.apk`; the same folder also gets `mama-fufood-<version>.apk` with the version in its name and the same content, which is the one to keep or share. Without `key.properties` the build stops immediately and explains why (so nothing gets signed with the debug key by accident).

**H3. Turn on USB debugging on the phone** (Samsung's path; other brands differ slightly): **Settings → About phone → Software information → tap "Build number" 7 times** (it asks for the phone's unlock code) → back in Settings, "**Developer options**" now appears at the bottom → turn on "**USB debugging**".

**H4. Install:** connect the phone with a USB cable, tap Allow when it asks "Allow USB debugging?", then (still in the `mama-fufood-app` folder):

```bash
adb devices
adb install -r build/app/outputs/flutter-apk/app-release.apk
```

`adb devices` must list the phone with state `device`; if it says `unauthorized`, look for the Allow prompt on the phone. A successful install prints `Success`.

**If it doesn't pass:**
- The install is refused because the signature doesn't match the installed version: the phone already has an app with the same name signed by **a different key** (for example a debug build). The only way is to uninstall the old one first (that app's data is lost; export first), then install.
- Signing in with Google in the app says the developer setup is incorrect: Google Cloud has no Android client matching this installer; check the package name and SHA-1 (release builds need G4's SHA-1).

#### Part I. Connecting Everything (Checklist)

**Miss any one of these and sign-in or connections fail:**

1. Google consent screen: authorized domains include `mama-fufood.github.io`; scopes include `drive.appdata` and `drive.file`; status is In production (or Testing with test users).
2. The Google "Web application" client's Authorized JavaScript origins include `https://mama-fufood.github.io`.
3. Google has two Android clients: one SHA-1 each for the debug key and the release key, both with package name `tw.com.tutorarthur.mamafufood`.
4. Render's `router-backend` service: `MAMA_FUFOOD__ALLOWED_ORIGINS` includes `https://mama-fufood.github.io`, and `MAMA_FUFOOD__GOOGLE_CLIENT_ID` = the Web Client ID.
5. The website's `js/config.js`: `apiBase` = the backend URL, `googleClientId` = the Web Client ID; `connect-src` in `index.html`, `admin.html` and `cloud.html` includes the backend host.
6. The app's `env/prod.json`: `MFF_API_BASE` = the backend URL, `MFF_WEB_CLIENT_ID` = the Web Client ID; rebuild after any change.

#### Part J. Acceptance

| Step | Expected |
|---|---|
| First launch | Dark splash screen (icon only) → data-use principles, where "I understand" only works after scrolling to the bottom → enter the first baby's name |
| Tap a day on the calendar → add a record → save | That day's cell shows "emoji + food name" |
| Google sign-in at the top right | The system account picker; after sign-in it shows your profile picture |
| Swipe the app away from "recent apps", then reopen | Still signed in (still the profile picture); the account picker does **not** appear |
| App settings → Check for updates | "The app is up to date, public data is up to date" (in Chinese), with how many checks remain today |
| App settings → turn on "Records and cloud sync" | Google's Drive authorization appears; afterwards "Last synced" shows a time |
| Turn on "Save photos to cloud", add a record with a photo | Drive gets a "媽媽記副食品/照片" folder with the photo |
| Import/Export → Export | "Export complete"; Drive's "媽媽記副食品" folder has a `.mff` file |
| Feedback → Send | Visible under "Feedback" in the admin console, with your account's email |
| Second phone signs in to the same account and turns on sync | The two phones' records merge (you're only asked which side to keep when the same record changed on both) |

### Known Limitations

- Not yet on Google Play: store assets, closed testing, Data safety and the like are not done.
- Whether Google will require domain verification when publishing the consent screen can't be known in advance, so B6 includes an alternative.
- Android developer verification: from 2026-09-30 Google requires app developers in some countries to register with Google before their apps can be installed, expanding worldwide from 2027; installing with `adb` still works.
- Neon free plan quota: the plans page states both "100 CU-hours per month" and "50"; check again before creating the project.
