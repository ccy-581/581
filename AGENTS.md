# 外送員補差額記帳本 — 專案防呆規則

修改本專案（`index.html`）時，必須嚴格遵守以下限制，未經使用者明確指示不可更動：

## 1. CSV 匯出格式與檔名（嚴禁更動，與 Google 試算表 GAS 連動）
- **檔名關鍵字與格式**：匯出的 CSV 檔名必須維持 `外送補差額_` 開頭，格式為 `外送補差額_${safeTitle}_${fileNameDate}.csv`（保留 `外送補差額_` 開頭，並帶入過濾非法檔名字元後的自訂 APP 標題）。
- **欄位順序與名稱**：表頭與資料列必須嚴格維持以下 9 個欄位與順序，不可增減、改名或調換位置：
  `日期,組別,接單時間,送達時間,耗時(分),車資,應補差額,小費,帳號`
- **編碼格式**：匯出時必須保留 UTF-8 BOM（`\uFEFF`），確保中文不會亂碼。

## 2. 歷史資料相容性保護
- 不可任意更改既有的 `localStorage` 鍵名（`delivery_records`、`delivery_rate`、`delivery_draft`、`delivery_theme`、`delivery_app_title`）。
- 不可破壞既有訂單物件的屬性名稱（`id`, `date`, `orderTitle`, `startTime`, `endTime`, `duration`, `basePay`, `tip`, `shortage`），確保舊紀錄與 JSON 備份檔都能正常讀取。

## 3. 專案架構與功能限制
- 維持單一檔案 `index.html`（HTML / CSS / JS 寫在同一支檔案內），不引入需要編譯打包的前端框架，確保推送至 GitHub `main` 分支後 Vercel 可直接部署。
- 不要重新加入任何語音提醒或 `speechSynthesis`（TTS）相關程式碼。
