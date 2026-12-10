# Abby's Portfolio：上線與後台使用說明

這個資料夾就是整個網站：

| 檔案 | 用途 |
|---|---|
| `index.html` | 網站前台（3D 動畫、版型），平常不用動 |
| `content/site.json` | 網站上所有文字、價格、連結、作品清單（後台改的就是這個檔） |
| `uploads/` | 圖片、影片、文件檔（後台上傳的檔案會放在這裡） |
| `admin/` | 後台，網址是 `你的網址/admin` |

---

## 一、第一次上線（大約 20 分鐘，只要做一次）

### 1. 把網站放上 GitHub
1. 到 https://github.com 註冊帳號。
2. 右上角「+」→「New repository」，名稱填 `abby-portfolio`，選 **Public** 或 **Private** 都可以，按「Create repository」。
3. 在新的 repository 頁面點「uploading an existing file」，把這個 `site` 資料夾**裡面的所有東西**（`index.html`、`content`、`uploads`、`admin`、`README.md`）拖進去，按「Commit changes」。
   - 影片檔較大，上傳需要等一下。

### 2. 修改後台設定
在 GitHub 上打開 `admin/config.yml`，按鉛筆圖示編輯，把這行：

```
repo: YOUR-GITHUB-NAME/abby-portfolio
```

改成你的帳號，例如 `repo: abbychen/abby-portfolio`，再按「Commit changes」。

### 3. 用 Netlify 發佈網站
1. 到 https://app.netlify.com 用 GitHub 帳號登入。
2. 「Add new project」→「Import an existing project」→ 選 GitHub → 選 `abby-portfolio`。
3. 設定全部留空（Build command 空白、Publish directory 空白），按「Deploy」。
4. 完成後會得到一個網址，例如 `https://xxxx.netlify.app`，可以在「Domain management」改成好記的名字。

### 4. 開通後台登入（GitHub 登入）
1. 到 GitHub：右上角頭像 →「Settings」→ 最下面「Developer settings」→「OAuth Apps」→「New OAuth App」。
   - Application name：`Abby Portfolio CMS`
   - Homepage URL：你的 Netlify 網址
   - Authorization callback URL：`https://api.netlify.com/auth/done`
   - 建立後記下 **Client ID**，再按「Generate a new client secret」記下 **Client secret**。
2. 回到 Netlify：你的網站 →「Project configuration」→「Access & security」→「OAuth」→「Install provider」→ 選 GitHub，貼上 Client ID 和 Client secret。

完成！打開 `你的網址/admin`，按「使用你的 GitHub 帳號來進行登入」就能進後台。

### 5. 開啟留言表單通知
網站上的「留言給我」表單由 Netlify 免費接收（每月 100 則）。
Netlify →「Forms」→ 按「Enable form detection」，之後重新部署一次（Deploys →「Trigger deploy」）。
到「Forms」→「Form notifications」→「Add notification」→「Email notification」，填你的 Email，有人留言就會寄信給你。

---

## 二、日常使用後台

1. 打開 `你的網址/admin` 並登入。
2. 點「網站內容」→「全站內容」。
3. 直接修改文字、價格、連結；按右上角「發佈」→「立即發佈」。
4. 大約 1 分鐘後網站就會更新（看不到變化時，重新整理網頁）。

**常見操作**
- **新增作品**：「作品集」→「新增」，填名稱、上傳封面，再上傳多張「作品圖片」，或上傳一支「影片」。可以拖曳調整作品順序。
- **上傳文件（PDF、Word 等）**：「文件下載」→「新增」→ 上傳檔案。網站會自動出現「文件下載」區塊；清單清空後區塊會自動消失。
- **改 LINE 連結**：「方案與定價」每個方案的「按鈕連結」、「聯絡我」的「LINE 連結」、「右上角按鈕」的「連結」。
- **換照片**：「關於我」→「個人照片」。

**檔案大小建議**
- 圖片：單張 5MB 以內（建議寬 1800px 以內的 JPG）。
- 文件：20MB 以內。
- 影片：建議 30MB 以內的 mp4；更大的影片建議先上傳到 YouTube，再請人幫忙改成嵌入。

---

## 三、注意事項
- 後台上傳的檔案都存在 GitHub 的 `uploads/` 資料夾，刪除作品時圖片不會自動刪除，可以在後台右上角「媒體」裡手動刪除。
- 網站主色 `#dbfff9` 和版型寫在 `index.html`，若要改設計，再請設計者協助。

