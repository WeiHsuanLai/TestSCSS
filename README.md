# TestSCSS - SCSS 編譯專案

這是一個用於測試 SCSS 編譯到 CSS 的專案。

## 專案結構

- `scss/`: 存放 SCSS 原始碼 (例如：`css.scss`)
- `css/`: 存放編譯後的 CSS 檔案 (例如：`css.css` 和 `css.css.map`)

## 如何使用

請在終端機中執行以下指令：

### 1. 開發模式 (自動編譯)
這會啟動監聽器，每當您儲存 `scss` 檔案時，它會自動將變更編譯為 `expanded` 格式的 CSS 並存入 `css/` 資料夾。

```bash
npm run watch-css
```

### 2. 生產模式 (手動編譯一次)
這會將所有 SCSS 檔案編譯為 `compressed` (壓縮過的) CSS 格式。

```bash
npm run build-css
```

## 注意事項

- 使用 `watch-css` 時，請保持終端機視窗開啟。
- 若要停止監聽，請在終端機按下 `Ctrl + C`。
