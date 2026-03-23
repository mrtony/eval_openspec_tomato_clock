## Why

目前缺少一個簡單、專注的番茄鐘工具。市面上的番茄鐘 App 大多功能臃腫或需要安裝，我們需要一個零依賴、開瀏覽器就能用的極簡番茄鐘，幫助使用者透過 25/5 分鐘的工作/休息循環提升專注力。

## What Changes

- 新增單一 `index.html` 網頁應用，包含完整的番茄鐘計時功能
- 支援 25 分鐘工作 / 5 分鐘短休息 / 15 分鐘長休息的 Pomodoro 循環
- 提供大字倒數計時、SVG 圓形進度條、紅/綠主題切換的極簡介面
- 使用 Web Audio API 合成提示音、Notification API 桌面通知
- 使用 localStorage 記錄今日完成數與自訂設定

## Capabilities

### New Capabilities
- `timer-core`: 番茄鐘計時核心 — 倒數計時、開始/暫停/重置、工作與休息自動切換、每 4 輪長休息
- `timer-ui`: 計時器介面 — 超大倒數數字、SVG 圓形進度條、紅/綠主題、全螢幕置中佈局、狀態顯示
- `timer-notifications`: 提示與通知 — Web Audio API 提示音合成、瀏覽器 Notification API 桌面通知、頁面內通知
- `timer-settings`: 設定與紀錄 — 自訂工作/休息時間、今日完成番茄鐘計數、localStorage 持久化

### Modified Capabilities
（無，全新專案）

## Impact

- 新增 `index.html` 檔案至專案根目錄
- 無外部依賴、無建置流程
- 需要瀏覽器支援 Web Audio API、Notification API、localStorage
