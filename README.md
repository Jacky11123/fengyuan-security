# 豐原高中校安查詢系統（前台）

以 GitHub Pages 提供的靜態單頁應用程式。使用者以學校 Google 帳號登入後，透過 Google Sheets API 唯讀查詢校安業務所需學生資料。

- 正式網址：<https://jacky11123.github.io/fengyuan-security/>
- 穩定基準：`v0.9.0-rc1`
- 主要檔案：`index.html`

## 功能

- Google OAuth 學校網域登入。
- 依姓名、學號、年級與班級查詢。
- 顯示班級、座號、住址、學生手機及緊急聯絡人。
- 顯示既有 Google Drive 學生照片；照片失敗時改用替代圖示。
- 支援手機與桌面版面、詳細資料返回及班級切換手勢。

## 技術架構

- HTML、CSS、原生 JavaScript，無建置步驟。
- Google Identity Services：取得 OAuth access token。
- Google OAuth UserInfo：確認登入帳號網域。
- Google Sheets API `values:batchGet`：一次讀取必要欄位。
- GitHub Pages：由 `main` 分支根目錄部署。

## OAuth 權限

前台要求：

```text
https://www.googleapis.com/auth/spreadsheets.readonly
email
profile
```

前台不要求 Google Drive API scope。照片使用試算表既有的 Drive ID 組合 Google 圖片網址；能否顯示仍取決於既有照片權限。

`index.html` 的 `CONFIG` 包含：

- `CLIENT_ID`：Google OAuth 網頁用戶端 ID。
- `SHEET_ID`：正式 Google Sheet ID。
- `ALLOWED_DOMAIN`：允許登入的學校網域。

OAuth 網頁用戶端必須將以下來源加入 Authorized JavaScript origins：

```text
https://jacky11123.github.io
http://localhost:8765
http://127.0.0.1:8765
```

## Google Sheet 結構

### `學生資料`

前台只讀取：

| 範圍 | 用途 |
|---|---|
| `A:D` | 學號、班級、座號、姓名 |
| `H:H` | 住址 |
| `J:J` | 學生手機 |
| `N:N` | 照片 Drive ID |

不會下載性別、出生日期、身分證號、住家電話或未使用欄位。

### `緊急聯絡人`

讀取 `A2:D`：學號、聯絡人姓名、關係、電話。

## 權限與資料保護

- 學校網域檢查不能取代 Google Sheet 權限；試算表只可分享給授權校安人員。
- 不得設定成「網域內知道連結者皆可查看」。
- GitHub 不得加入名冊、照片、Excel、憑證、Token 或備份。
- 所有試算表動態文字輸出前均需經 `escapeHtml()`，避免 HTML 注入。
- 住址、手機及聯絡資料只可用於必要的校安業務。

## 本機測試

在 `release` 目錄執行：

```powershell
python -m http.server 8765 --bind 127.0.0.1
```

開啟：

```text
http://127.0.0.1:8765/fengyuan-security/index.html
```

不要直接用 `file://` 開啟，Google OAuth 需要已授權的 HTTP origin。

## 部署

1. 確認 `index.html` 語法與虛構資料測試通過。
2. 只提交 `.gitignore`、`README.md`、`index.html`；前台原有 `manifest.json` 可保留。
3. 推送 `main` 至 `Jacky11123/fengyuan-security`。
4. 等待 GitHub Pages 顯示 `built`。
5. 驗證正式網址為 HTTPS 且登入頁載入正常。

## 故障排除

| 現象 | 檢查項目 |
|---|---|
| `origin_mismatch` | Google OAuth 是否加入目前網域或本機 origin |
| 登入後被登出 | 帳號是否屬於允許的學校網域 |
| 資料載入失敗 | 試算表是否分享給該帳號、API 是否啟用、分頁名稱是否正確 |
| 照片顯示替代圖示 | 照片 Drive ID 是否存在、既有分享權限是否可讀 |
| 手機出現橫向捲動 | 以 390×844 等實機尺寸重測最新版本 |

## 版本回復

目前穩定 tag：

```text
v0.9.0-rc1
```

需要回復時，使用 GitHub 的 commit/tag 找回舊 `index.html`，不要用正式學生資料做回歸測試。
