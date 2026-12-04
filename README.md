# 爽翻天 交易績效報告

幣安公開帶單員「爽翻天」（`leadPortfolioId` = `5170016259600335617`，公開帶單 PUBLIC；關聯私域專案 `5305676723349594113`）的跟單績效統計站。

- 網站：https://tt0xcatyi.github.io/shuangfantian-stats/
- 資料：`scripts/fetch_data.py` 抓幣安公開 Copy Trading API（無需金鑰，僅用 Python 標準庫），輸出 `data.json` / `data.js`。
- 永久歸檔：幣安公開介面只保留約 120 天的平倉明細，抓到的紀錄（目前專案與歷史專案 `history: true`）全部寫入 `data/historical_archive.json`（只增不刪），之後被幣安清掉也不會消失。
- 部分平倉：尚未完全平倉的單（`closed` 為空）標示為「部分平倉」，盈虧為目前已實現部分。
- 持倉隱藏：帶單員 `positionShow = false` 時顯示「🔒 持倉已隱藏（僅跟單可見）」，不會當作空倉。
- 自動更新：GitHub Actions 每 2 小時執行 `scripts/fetch_data.py` 並 commit 更新。
