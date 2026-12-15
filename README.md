# 學期各科進度

每週讀書時間表、讀書安排和進度紀錄的網頁 app。網頁放在 GitHub Pages，進度存在你自己的 GitHub 私人 repository，手機和電腦自動同步。不需要其他服務，也不用安裝或建置。

會用到兩個 repository：

| repository | 公開性 | 放什麼 |
| --- | --- | --- |
| 網頁用（名稱自訂，例如 `planner`） | Public | 這個資料夾裡的檔案 |
| `planner-data` | **Private** | 只放你的進度，程式會自動建立 `planner.json` |

## 一、發布網頁

1. 建立新的 repository。免費帳號要選 **Public** 才能用 Pages。
2. 按 **Add file → Upload files**，上傳這個資料夾**裡面**的所有檔案，再按 **Commit changes**。`index.html` 要在最外層。已經放過舊版的話，直接覆蓋；舊的 `firebase.js`、`firebase-config.js`、`firestore.rules` 可以刪掉。
3. 到 **Settings → Pages**，Source 選 **Deploy from a branch**，Branch 選 **main**、資料夾選 **/ (root)**，按 **Save**。
4. 等幾分鐘，網址會是 `https://你的帳號.github.io/repository名稱/`。

## 二、準備存進度的地方

1. [建立私人 repository](https://github.com/new?name=planner-data&visibility=private)，名稱用 `planner-data`，選 **Private**。
2. [產生 Token](https://github.com/settings/personal-access-tokens/new?name=planner&description=planner-data&expires_in=none&contents=write)（讓網頁可以寫入這個 repository 的鑰匙）：
   - **Expiration**：連結預設為不過期。想定期更換就選一個期限，到期後重新產生並連接即可。
   - **Repository access**：選 **Only select repositories**，只勾 `planner-data`。
   - **Permissions**：Repository permissions 的 **Contents** 是 **Read and write**。
   - 按 **Generate token** 後馬上複製，它只會顯示一次。

## 三、連接裝置

1. 第一台：打開網頁，按「開啟同步」，貼上 Token，repository 填 `你的帳號/planner-data`。
2. 有備份檔的話，在頁面最下面按「還原備份」，只要在一台做一次。
3. 其他裝置：在第一台的頁面最下面按「連接其他裝置」複製連線碼，到另一台按「開啟同步」貼上。每台只要做一次。

## 同步怎麼運作

- 改完幾秒內存到 GitHub；其他開著的裝置大約半分鐘內更新，重新打開頁面時會馬上更新。
- 沒網路也能填，連上後自動補傳。
- 兩台改了不同的格子或項目，兩邊都會保留；改了同一格，留下較晚改的。
- 每次儲存都是一個 commit，在 `planner-data` 的 Commits 可以看到所有歷史版本。

## 安全

- Token 和連線碼等於 `planner-data` 的鑰匙。不要傳給別人，也**不要放進任何 repository**。
- Token 只存在你連接過的裝置的瀏覽器裡。共用的電腦用完請按「中斷連接」。
- 裝置遺失時，到 GitHub → Settings → Developer settings → Personal access tokens 刪掉 Token，其他裝置再用新的 Token 連接。
- 備份檔（`planner-backup-….json`）不要上傳到公開的 repository。

## 放到手機主畫面

- iPhone：用 Safari 打開網址，按分享，選「加入主畫面」。主畫面版和 Safari 的資料分開，請在主畫面版裡連接。
- Android：用 Chrome 打開網址，從選單選「加到主畫面」或「安裝應用程式」。

## 檔案

| 檔案 | 用途 |
| --- | --- |
| `index.html` | 整個 app（畫面、樣式、程式） |
| `manifest.webmanifest`、`icon-*.png`、`apple-touch-icon.png` | 加入主畫面的設定和圖示 |
| `sw.js` | 沒有網路時也能打開 |
