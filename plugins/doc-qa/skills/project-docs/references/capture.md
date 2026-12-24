# 截圖與實機操作

> **English summary:** Read the capture agreement in the project's `AGENTS.md` before driving any UI. Ask only for what is missing, one question at a time with a recommendation, then record what the user actually agreed to.

`project-docs` 拍手冊截圖、`qa` 操作介面之前都讀本頁。

## 先讀，缺的才問

1. 讀專案 `AGENTS.md` 的「截圖與實機操作」；它指到 `owl.md` 或別份文件就一起讀。
2. 寫過的直接用，不再問。使用者這次交代的（含派工單）算已同意，跟紀錄不同時以這次為準。
3. 缺的一次問一題，附建議與理由：**方式** → **環境** → **能不能寫入**（空環境拍不出有用的圖，通常要鋪資料；問清楚怎麼命名、拍完怎麼清）→ **要遮什麼**（截圖留進文件後很難收回）。查得到的自己查，不拿去問。
4. 談定後寫回 `AGENTS.md`（沒有就建），告訴使用者寫了什麼。

**有紀錄還是要問**：要寫入正式環境；要做的事超出紀錄的方式、環境或範圍。

**無人值守**：派工單和紀錄都沒有的，不開介面、不猜，把缺哪幾項列為缺口，其他工作照做。

## 方式怎麼選

| 方式 | 適合 | 要知道的 |
|---|---|---|
| 無頭 Playwright 腳本 | 網頁，要重拍、整批拍或無人值守 | 腳本留在 repo，改版後一個指令重拍。網頁手冊的預設建議 |
| Playwright MCP | 網頁，邊看邊拍、張數少 | 預設開有畫面的視窗，要無頭得在 MCP 設定加 `--headless`；多個 agent 同時用要隔離設定檔 |
| Claude in Chrome | 要沿用使用者已登入的瀏覽器，例如單一登入 | 用的是真實帳號，先確認看得到哪些資料 |
| computer use | 桌面 App、系統視窗、模擬器 | 會操作使用者的電腦；工具與平台限制看 [UI 操作與證據來源](../../qa/references/ui-driver.md) |
| 使用者自備截圖 | 連不到的環境、實體面板 | 列出要拍哪幾張、停在哪個畫面 |

選定的工具這個 session 沒有，就說缺什麼並改問下一個合適的，不自行安裝或開權限。

## 寫回 `AGENTS.md` 的樣子

```markdown
## 截圖與實機操作

- 方式：無頭 Playwright 腳本（`docs/manual/capture/`）
- 環境：測試站；正式站只讀
- 寫入：可新增，名稱以「示範」開頭，拍完刪除
- 帳密：環境變數 `DOC_USER`、`DOC_PASS`
- 遮蔽：客戶名稱、真實人名
- 手冊示範主線：一張請假單，從填寫到主管核准
- 確認：<誰>，<YYYY-MM-DD>
```

- 只記使用者親口答應的，附日期；自己的建議或推測不能寫成已同意。
- 只寫環境變數的名字，不寫密碼、token。
- 公開 repo 不寫內網網址、主機名，寫「見私有設定」。
- 有 `owl.md` 的專案，環境與測試帳號連過去，不抄第二份。
