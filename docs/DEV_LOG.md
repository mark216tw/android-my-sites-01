# 開發紀錄

最新紀錄放最上面。每次開發工作都要更新，不要事後補寫。

---

## 2026-12-05 - v1.6.0（versionCode 9）

### 目標
- 移除編輯站台頁面的「使用預設瀏覽器開啟連結」選項。
- 改在瀏覽頁工具列提供切換圖示，每次進入瀏覽頁預設未啟用，不保存狀態。

### 變更
- `ui/home/HomeScreen.kt`：`SiteEditorDialog` 移除開關與相關狀態，新增／編輯站台的 `onSave` 不再帶入外部瀏覽器旗標。
- `ui/web/SiteWebScreen.kt`：新增畫面內 `openLinksInExternalBrowser` 狀態（預設 `false`），工具列加入切換圖示；`createWebView` 改以 provider 讀取即時狀態，WebView 建立後切換仍會生效。
- `data/Site.kt`：移除 `openLinksInExternalBrowser` 欄位。
- `data/SiteStore.kt`：`add()` 移除同名參數。
- `data/SiteBackupCodec.kt`：移除欄位映射；舊備份多出的欄位由 `ignoreUnknownKeys` 忽略。
- `SiteBackupCodecTest`：移除已失效的外部瀏覽器欄位測試。
- `res/values/strings.xml`：移除未使用的說明字串，保留切換圖示的無障礙說明。
- `app/build.gradle.kts`：`versionCode` 8 → 9，`versionName` 1.5.0 → 1.6.0。
- `README.md`、`CHANGELOG.md`、`docs/README.md`、`docs/使用指南.md`、`docs/建置與發行指南.md`、`docs/系統設計文件.md`、`docs/系統架構與技術文件.md`：同步功能位置、預設關閉行為、版本資訊與發行連結。
- `docs/發行說明-v1.6.0-prerelease.md`：新增本次 Pre-release 發行說明。

### 問題與解法
- Gradle 首次編譯時 Kotlin daemon 連線中斷（`DaemonCrashedException`），Gradle 自動改用不啟用 daemon 的 fallback 編譯後成功，無需修改程式碼。

### 待辦／已知限制
- 尚未在實機或模擬器驗證切換圖示、外部瀏覽器開啟與 `target="_blank"` 行為。

### 建置與驗證
- 驗證：`:app:assembleDebug`、`:app:testDebugUnitTest`（30 項）、`:app:lintDebug`、`:app:assemblePrerelease` 均通過。
- 產出：`app-prerelease.apk`，1,485,317 bytes。
- 版本：`versionCode 9`、`versionName 1.6.0-prerelease`。
- SHA-256：`1E4FC6DD33E728AF12B96EC0A0C2DFE551D18BED26104BC5CE69CCD02AD53E53`。
- 已發佈 GitHub Release `v1.6.0-prerelease`，發行說明見 `docs/發行說明-v1.6.0-prerelease.md`。

---

## 2026-12-03 - v1.5.0（versionCode 8）

### 目標
- 站台編輯新增「使用預設瀏覽器開啟連結」，讓個別站台在頁面內點擊連結時改用系統瀏覽器。
- 站台本身仍以 App 內 WebView 開啟，首頁點擊照常記錄最近使用與上次網址。

### 變更
- `data/Site.kt`：新增 `openLinksInExternalBrowser`（預設 `false`）。
- `data/SiteStore.kt`：`add()` 新增同名參數並寫入新站台。
- `data/SiteBackupCodec.kt`：匯入重建站台時保留此欄位。
- `ui/home/HomeScreen.kt`：`SiteEditorDialog` 新增開關列與說明，新增／編輯站台都支援；`onSave` 增加旗標參數。
- `ui/web/SiteWebScreen.kt`：將站台設定傳入 `createWebView`；`shouldOverrideUrlLoading` 在使用者點擊主頁面 `http`／`https` 連結且旗標開啟時交給系統預設瀏覽器，失敗才回退 WebView；`onCreateWindow` 的彈出視窗套用相同規則。
- `res/values/strings.xml`：新增開關標題與說明字串。
- `SiteBackupCodecTest`：新增外部瀏覽器欄位的 round-trip 與舊資料預設值測試。
- `app/build.gradle.kts`：`versionCode` 7 → 8，`versionName` 1.4.0 → 1.5.0。
- `README.md`、`CHANGELOG.md`、`docs/使用指南.md`、`docs/系統設計文件.md`、`docs/系統架構與技術文件.md`：同步功能說明、版本與測試數量。

### 問題與解法
- Kotlin 編譯錯誤 `Function invocation 'hasGesture()' expected` → `WebResourceRequest.hasGesture` 是方法，改為 `hasGesture()`。
- 新測試首次失敗，原因是只帶站台、沒帶標籤匯出，解碼時未知 `tagId` 會被清洗 → 測試改為一併傳入標籤。
- 僅攔截 `isForMainFrame && hasGesture()`，避免頁面自動轉址也被丟到外部瀏覽器。

### 待辦／已知限制
- 尚未在實機或模擬器驗證外部瀏覽器開啟、`target="_blank"` 與失敗回退行為。
- 部分以 JavaScript 觸發且不帶手勢的導覽可能仍留在 WebView。

### 建置與發行
- 驗證：`:app:assembleDebug`、`:app:testDebugUnitTest`（31 項）、`:app:lintDebug`、`:app:assemblePrerelease` 均通過。
- 產出：`app-prerelease.apk`，1,485,769 bytes。
- 版本：`versionCode 8`、`versionName 1.5.0-prerelease`。
- SHA-256：`B604A62818AD7C109D617EBD8C8EEE9F3BF7DD22DC0EC19F5FA24B9E942FC871`。
- 已發佈 GitHub Release `v1.5.0-prerelease`。

---

## 2026-11-03 - v1.4.0（versionCode 7）

### 目標
- 瀏覽站台時記住離開的網址，30 分鐘內重新開啟同一站台會接續瀏覽。
- 點擊瀏覽頁標題可回到站台設定的網址。

### 變更
- `data/AppSettings.kt`：新增 `WEB_URL_RESTORE_WINDOW_MS`（30 分鐘）。
- `data/SettingsStore.kt`：以站台 ID 為 key 保存 `web_url_*` 與 `web_url_time_*`；新增讀取（含期限檢查）、寫入、單筆清除與全部清除。
- `ui/MySitesApp.kt`：開啟站台時優先使用 30 分鐘內記住的網址，否則使用站台設定網址；並將目前網址交給 `SettingsStore` 保存。
- `ui/web/SiteWebScreen.kt`：
  - WebView 初始網址改由 `initialUrl` 傳入。
  - 左上返回鍵、系統返回（實際離開站台時）與 App 進入背景（`ON_STOP`）都會保存目前 `http`／`https` 網址。
  - 標題列站台名稱可點擊，點擊後重新載入站台設定的網址。
- `ui/home/HomeScreen.kt`：刪除站台、修改站台網址、匯入取代全部資料時，清除對應的記住網址。
- `res/values/strings.xml`：新增「回到站台設定的網址」無障礙點擊說明。
- `app/build.gradle.kts`：`versionCode` 6 → 7，`versionName` 1.3.0 → 1.4.0。

### 問題與解法
- 站台頁有兩種離開方式（工具列返回鍵與系統返回鍵），只在實際離開站台時保存；WebView 歷史內移動不保存。
- App 被切到背景時不會觸發 Composable 銷毀，改以 `ON_STOP` 監聽補上保存時機。
- 為避免編輯網址或匯入後沿用不相符的舊頁面，對應操作會清除記住的網址。

### 待辦／已知限制
- 尚未在實機或模擬器驗證背景保存與 30 分鐘到期行為。
- 記住的網址只存在本機 SharedPreferences，不會包含在 JSON 匯出中。

### 建置與發行
- 驗證：`:app:assembleDebug`、`:app:testDebugUnitTest`（30 項）、`:app:lintDebug`、`:app:assemblePrerelease` 均通過。
- 產出：`app-prerelease.apk`，1,484,885 bytes。
- 版本：`versionCode 7`、`versionName 1.4.0-prerelease`。
- SHA-256：`6B1635F4A047DA361B7725370F0D0EAE71B6527BA35475C85A68D7B96F2B7359`。
- 已發佈 GitHub Release `v1.4.0-prerelease`。

---

## 2026-11-02 - v1.3.0（versionCode 6）

### 目標
- 首頁工具列簡化：匯出、匯入、設定收合至右上角 ⋮ 選單。

### 變更
- `ui/home/HomeScreen.kt`：TopAppBar 只保留新增（＋）與更多（⋮）選單；移除匯入、匯出、設定獨立圖示，三項功能改由 `DropdownMenu` 操作。
- `app/build.gradle.kts`：`versionCode` 5 → 6，`versionName` 維持 1.3.0。
- `README.md`、`docs/使用指南.md`、`docs/系統設計文件.md`、`docs/系統架構與技術文件.md`、`docs/建置與發行指南.md`、`CHANGELOG.md`：同步更新操作說明與版本資訊。

### 問題與解法
- 無。

### 建置與發行
- 驗證：`:app:assembleDebug`、`:app:testDebugUnitTest`（30 項）、`:app:lintDebug`、`:app:assemblePrerelease` 均通過。
- 產出：`app-prerelease.apk`，1,484,465 bytes。
- 版本：`versionCode 6`、`versionName 1.3.0-prerelease`（版號維持 1.3.0 不變）。
- SHA-256：`C86308CE8000B2F6EF06A2E21151C0E64384B738A6A979E19D5CC8D2AA77E974`。
- 已刪除舊的 GitHub Release `v1.3.0-prerelease` 與標籤，重新發布至 GitHub Release。

---

## 2026-11-02 - v1.3.0（versionCode 5）

### 目標
- 支援站台多標籤、最愛、首頁篩選與多種排序方式。
- 提供可新增、編輯、刪除、調整順序與顏色的標籤管理介面。

### 變更
- `data/Site.kt`：新增 `Tag`；`Site` 新增 `favorite`、`lastUsedAt`、`tagIds`；`SiteBackup` 提升為 version 2 並加入 `tags`。
- `data/SiteBackupCodec.kt`：匯出／匯入標籤、最愛、最近使用；相容舊版格式並清洗無效標籤。
- `data/SiteStore.kt`：新增標籤 CRUD／排序、最愛切換、標籤指派、最近使用更新；站台與標籤共用同一份持久化檔案。
- `data/AppSettings.kt`、`data/SettingsStore.kt`：新增並保存 `SiteSortMode`。
- `data/SiteListQuery.kt`：新增篩選與排序純函式。
- `ui/theme/TagColors.kt`：新增 16 色標籤色盤與依亮度自動選擇的 `tagOnColor()`。
- `ui/tags/TagDialogs.kt`：新增標籤編輯、管理與站台標籤選擇對話框。
- `ui/home/HomeScreen.kt`：新增全部／最愛／標籤篩選列、搜尋列右側排序選單、最愛星號與卡片標籤顯示；首頁不顯示標籤管理按鈕。
- `ui/settings/SettingsScreen.kt`：新增標籤管理入口；標籤管理也可從站台編輯的標籤選擇進入。
- `ui/MySitesApp.kt`：進入站台時更新最近使用時間。
- `res/values/strings.xml`：新增標籤、最愛、篩選、排序相關字串。

### 問題與解法
- 手動拖曳順序與新排序選項會互相覆蓋 → 新增「自訂順序」模式，僅在此模式且未搜尋、未篩選時啟用拖曳。
- 舊版站台資料沒有標籤欄位 → 所有新欄位提供預設值，解碼時自動補齊。
- 深色標籤上的打勾圖示不明顯 → 依背景亮度改用白色或深色打勾。
- 首頁篩選列不需要標籤管理入口 → 移除該按鈕，管理入口保留在設定頁與站台編輯。

### 建置與發行
- 驗證：`:app:assembleDebug`、`:app:testDebugUnitTest`（30 項）、`:app:lintDebug`、`:app:assemblePrerelease` 均通過。
- 產出：`app-prerelease.apk`，1,484,465 bytes。
- 版本：`versionCode 5`、`versionName 1.3.0-prerelease`。
- SHA-256：`46A3DB73494BA423448079CC02168A4B8BB4A67D8E427EE29957EE5FCA69BB53`。
- 已建立 GitHub Release `v1.3.0-prerelease`。

### 待辦／已知限制
- 尚未在實機或模擬器驗證拖曳、標籤對話框與 16 色色盤的視覺效果。

---

## 2026-11-02 - v1.2.0（versionCode 4）

### 目標
- 在瀏覽頁放大字型（A+）按鈕右側新增重新載入按鈕，方便直接重載目前網頁。

### 變更
- `ui/web/SiteWebScreen.kt`：於 A+ 按鈕後新增 `Refresh` 圖示按鈕，點擊時清除錯誤訊息並呼叫 `WebView.reload()`；WebView 尚未建立時停用。
- `res/values/strings.xml`：新增 `refresh` 字串（重新載入）。
- `app/build.gradle.kts`：`versionCode` 由 3 遞增為 4，`versionName` 維持 1.2.0。
- `README.md`、`CHANGELOG.md`、`docs/使用指南.md`、`docs/系統架構與技術文件.md`、`docs/系統設計文件.md`、`docs/發行說明-v1.2.0-prerelease.md`、`docs/建置與發行指南.md`：同步更新功能說明、Version Code、APK 大小與 SHA-256。

### 建置與發行
- 驗證：`:app:assembleDebug`、`:app:testDebugUnitTest`（20 項）、`:app:lintDebug`、`:app:assemblePrerelease` 均通過。
- 產出：`app-prerelease.apk`，1,421,801 bytes。
- 版本：`versionCode 4`、`versionName 1.2.0-prerelease`。
- SHA-256：`71905D32FD7018E649D4A578139C2413856F319A678F254410ECC414CDDB23F8`。
- 已覆蓋 GitHub Release `v1.2.0-prerelease`。

### 問題與解法
- 無。

### 待辦／已知限制
- 尚未實機驗證重新載入後的字型倍率是否維持（沿用既有 `textZoom` 設定，預期維持）。

---

## 2026-10-31 - v1.2.0-prerelease（versionCode 3）

### 目標
- 字型倍率改為每個站台各自保存，不再全域共用。
- 重新開啟 App 時回到上次瀏覽的站台。
- 修正重啟後站台標題列空白數秒、網站內容卻先出現的問題。

### 變更
- `data/Site.kt`：新增 `textZoom` 欄位，預設 100。
- `data/SiteBackupCodec.kt`：匯入時讀取並夾在 50～200；匯出會包含倍率。
- `data/AppSettings.kt`、`data/SettingsStore.kt`：移除全域 `webTextZoom`；新增 `lastSiteId()` 與 `setLastSiteId()`。
- `ui/MySitesApp.kt`：等 `SiteStore.loaded` 後才建立 NavHost；依 `lastSiteId` 決定起始路由；站台頁縮放改為更新該站台資料；回首頁時清除上次站台。
- `ui/web/SiteWebScreen.kt`：改用 `site.textZoom` 套用與調整倍率。
- 新增 `docs/發行說明-v1.2.0-prerelease.md`，並更新 README、CHANGELOG、使用指南、系統設計、架構與建置發行文件。
- 版本：`versionCode 3`、`versionName 1.2.0`；`prerelease` 版號為 `1.2.0-prerelease`。
- 已建置 `app-prerelease.apk`：1,421,397 bytes，SHA-256 `173C7D25070F57992D3189FE2BC2D2C8811532F0EC6396F4A8BA1FE49F201B38`。
- 已發佈 GitHub Release `v1.2.0-prerelease`。

### 問題與解法
- Android 可能還原導覽狀態到站台頁，但 `sites.json` 是非同步載入；站台頁若太早組合，標題會依賴尚未就緒的站台資料。
- 解法：載入完成前只顯示載入指示，資料就緒後才建立 NavHost 與 WebView，讓標題與內容同時出現；並明確保存上次站台，避免只依賴系統狀態還原。
- 以站台為起始路由時，返回鍵若直接 `popBackStack()` 會沒有首頁可回；改為清空堆疊後導向 `home`。

### 待辦／已知限制
- WebView 內的瀏覽歷史不會跨 App 重啟還原，只會回到站台首頁網址。
- 既有站台升級後字型倍率為 100%。
- 目前環境無連接裝置，尚未實機驗證重啟後的畫面時序。

---

## YYYY-MM-DD - vX.Y.Z（versionCode N）

### 目標
（這次要做什麼、為什麼）

### 變更
- （檔案／功能）

### 問題與解法
- （錯誤訊息 → 最後怎麼解）

### 待辦／已知限制
- （尚未完成或未驗證的部分）
