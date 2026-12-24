# UI 操作與證據來源

畫面級、釋出前級、完整級開跑前選，開跑前再核對。先讀專案 `AGENTS.md` 的「截圖與實機操作」（讀法、缺了怎麼問、怎麼寫回，見[截圖與實機操作](../../project-docs/references/capture.md)），寫過的方式與環境直接用；證據與寫入規則仍以本 skill 為準。測試意圖與預期仍從需求推，工具不改變它們。**看受測產品的介面，不看 agent 是否在背景執行**：背景、headless 或無人值守的 agent 測 Web 一樣用 Playwright。

| 目標 | 操作方式 | 執行端 |
|---|---|---|
| Web UI | Playwright MCP；專案有登記的 Playwright 腳本就用腳本 | Claude Code 或 Codex，實際有工具即可 |
| 原生桌面 App、系統對話框、模擬器、Web 外的跨 App 流程 | computer-use | Codex 或 Claude Code，該 session 實際有工具而且能操作目標 |
| Web 與桌面混合 | 每段分別標示 | Web 的結果不能代替桌面段落 |

- 本 plugin 不內附 computer-use server，不在 `.mcp.json` 加假想的 server；QA 中也不自行安裝、開權限或改系統設定。缺工具或目標不受支援，那段標 `NOT RUN` 並寫缺什麼，不以讀程式或 API 測試充當 UI 實跑；用 computer-use 看終端畫面也不算 UI QA。
- **`UI QA 不適用`**：只有從需求、入口與受影響的呼叫鏈查證產品在核准範圍內沒有 Web、桌面或跨 App 流程，才可記；留下依據，報告連到原流程的驗收與整合驗證證據。有 UI 卻缺工具、環境或權限，或還確認不了，都不是不適用，記 `NOT RUN` 或待確認。這次改動沒碰畫面是回歸級，也不是不適用。
- 記錄 runner、主機與作業系統、目標 App 身分與版本或 URL、授權的環境與角色、各段 driver、可用證據通道與限制。沿用已定的範圍與授權，不重問；無人值守也不跨到其他 App、帳號或正式環境。

## Playwright

用無障礙樹／DOM、network、console 與截圖。截圖預設只能存在執行端工作目錄與其 `.playwright-mcp/`；證據目錄在外面時（`outside allowed roots`），先存工作目錄內的相對路徑再搬過去，保留原檔名，確認沒有留在 repo 被一起提交。不為存檔改 MCP 設定或開不受限的檔案存取。檔案選擇器等桌面段落另記 driver。

## computer-use

**Claude Code 的限制**（2026-12 查[官方文件](https://code.claude.com/docs/en/computer-use)，版本會變，用前再看一次）：

- 命令列版只支援 macOS 14 以上的互動 session，`-p` 非互動模式不能用；Windows 要用桌面版。預設關閉，由使用者在 `/mcp` 開啟並給系統權限。
- 每個 App 每個 session 要使用者核准一次；瀏覽器只能看、不能點，所以 Web 仍走 Playwright。
- 一次只有一個 session 能用，被佔住就標 `NOT RUN`，不搶。

無人值守沒有人能核准，桌面段落先確認這個 session 真的能操作，不能就標 `NOT RUN`。以下兩種 agent 都適用：

- 先讀該 session 工具的說明，只用文件中存在的方法；不從別次 session 猜方法名，不用 shell 腳本或另一套 GUI 自動化偷換。
- 每步用新讀取的狀態或截圖定位，操作後重新觀察；不沿用失效元素、不憑記憶點座標，不巡覽無關的 App。
- 有 AX、控制項文字與狀態就優先用；只有影像時標「視覺證據」及限制，不假裝有 DOM 或 AX。
- 儲存、建立、送出要讀回實際結果（重開紀錄、看輸出檔、讀無副作用的 log）；單一成功畫面不能證明已保存、已送達或背景工作完成。
- 原生 App 未必有 network／console：能讀 log 就附，沒有就記未取得或不適用與原因。必要訊號拿不到就保留證據缺口，不推成 `PASS`，也不拿 `UNCLEAR` 包裝工具缺失。
- 等待用可觀察條件或有界重讀，沿用既有逾時。截圖沿用 `defect`／`manual` 分類並存成檔；存不了就記通道限制，不宣稱已交付截圖檔。
