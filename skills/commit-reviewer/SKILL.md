---
name: commit-reviewer
description: 為已暫存變更草擬或核對 Commit 訊息，或在發 GitLab MR 前檢查目標同步、線性歷史、Issue 引用與他人異動，交付列有完整 SHA 的繁中報告。
---

# Commit Reviewer

選定一個 Repo，使用者未指定時取目前 Git Repo。多 Repo 且入口有歧義時先補齊。這項工作收集 Git 事實、閱讀差異並交付本機報告，Stage、Commit、Rebase、Push 和建立 MR 由開發者執行。

## 1. 依交付物選快照

| 使用者要做的事 | 模式及證據 |
| --- | --- |
| 寫或核對 Commit 訊息 | `commit`。只讀已暫存差異，全程離線。沒有 staged 變更時，請開發者選定提交範圍。草稿標示「尚未提交」。 |
| 發 MR 前核對同步、線性歷史、Issue 與他人異動 | `mr`。固定已提交 HEAD 與所選遠端的目標分支。目標未指定時取遠端預設分支，多遠端時先選定。精確 Fetch 失敗或無法確認目標版本時保留缺口。 |
| 同時要求兩項 | 各建一份快照。MR 的 Commit 證據只取已提交歷史。 |

先讀適用的 `AGENTS.md` 與專案提交規範或 commitlint。無明確規範才參考最近 20 筆訊息。本人 email、目標或草稿所需 Issue 仍缺少時，只補問缺的資料。

## 2. inspect 固定版本並讀取完整差異

~~~powershell
python -X utf8 -B "<skill-dir>/scripts/commit_review.py" inspect --repo "<repo>" --mode commit --issue "#123" --output-dir "<workspace>/.commit-reviewer-runtime/<unique>"
python -X utf8 -B "<skill-dir>/scripts/commit_review.py" inspect --repo "<repo>" --mode mr --remote origin --target main --output-dir "<workspace>/.commit-reviewer-runtime/<unique>"
~~~

每個模式使用新目錄，優先放在工作區內、受檢 Repo 外。`--target` 使用遠端分支短名。身分別名及完整 [CLI 欄位](references/workflow.md)依實際需要選用。

保存回傳的 snapshot、analysis、patch 路徑與 `snapshot_id`。讀完 `snapshot.json` 和完整 `changes.patch`，大型差異分段續讀。MR 逐項核對目前分支、最新目標為 HEAD 祖先、線性歷史、新增 Commit 與檔案差異、每筆 Commit 的有效 Issue 引用。

## 3. 撰寫草稿，核對他人異動

以 UTF-8 編輯回傳的 `analysis.json`，回讀摘要與草稿，確認繁中內容可辨識。摘要須有本次差異支持，讀完固定差異並核對後才設 `diff_reviewed: true`。專案提交規範的違反或無法確認事項，連同出處記入 `project_findings` 的 fail 或 unknown。

**Commit 草稿。** 先遵守專案格式，否則採 Conventional Commits。Issue 用使用者明示的 `#123` 或 `group/project#123`，可多筆。預設用 `Refs:`，明確要求自動關卡才用 `Closes`。例如只有登入修正已暫存，文件修改仍在工作樹，草稿可寫成：

~~~text
fix(login): 修正過期憑證的提示

Refs: #123
~~~

**人工確認。** 將其他作者的 Commit 與修改／刪除行分開。行作者取比較前版本的最後修改者，以 author email、`.mailmap` 和明示別名辨識本人。純改名、二進位與淺層歷史依固定證據列出處置或缺口。逐項列 `manual_items` 的 ID、作者、行段或 Commit 及完整實際 SHA。只將開發者明確確認的項目、確認人及理由寫入 `confirmations`。另建快照時，依[確認沿用條件](references/workflow.md#verify-與-report)核對 Repo、分支、各 SHA、身分、暫存摘要及 item ID。

若精確 Fetch 失敗而 remote 是可直接讀取的本機 Git Repo，保留正式同步缺口。直接核對該 remote 的目標 ref、候選 HEAD、祖先、合併提交與相關行作者時，將查到的完整 SHA、待使用者確認事項及證據範圍寫入 `analysis.json` 的 `summary`。正式同步恢復後重新 inspect。

## 4. report 重查並交付

~~~powershell
python -X utf8 -B "<skill-dir>/scripts/commit_review.py" report --snapshot "<snapshot.json>" --analysis "<analysis.json>"
$reportExit = $LASTEXITCODE
Write-Output "report_exit=$reportExit"
~~~

一次性 `powershell -Command` 或 `pwsh -Command` 的最後一行用 `exit $reportExit`，讓呼叫端收到原生結束碼。發布後用 UTF-8 回讀收據指向的 Markdown，核對摘要、完整 SHA、人工待確認事項與繁中內容。要補正文，更新分析並重產報告。

發布前重查 HEAD、分支、身分與作者對照來源，以及對應模式的暫存區或遠端目標 SHA。版本或身分變動時交付需重新檢查的結果。舊版 v1 快照缺少身分證據，須重新 inspect 並重新確認人工項目。`inspect` exit 0 表示已存證，報告結論以 `report` 為準。

續跑前向開發者確認快照內明示的本人別名仍適用；以重複 `--self-email` 或 `--no-self-email` 將目前別名傳給 verify 與 report。若不同，保留原證據並重新 inspect。

| report 結束碼 | 交付 |
| --- | --- |
| 0 | 條件符合，提供本機報告連結與固定版本。 |
| 3 | 報告已保存。依實際狀態列出不符合、資料缺口或待人工確認。收到同一版本的確認後，更新分析並重新產生報告。 |
| 2 | 說明阻擋產生報告的錯誤。 |

依[報告模板](assets/mr-report.md)在受檢 Repo 的 `review-reports/` 交付繁中報告。判斷僅適用本次固定版本；實際 GitLab CI、權限、核准及 Issue 存在性由既有流程核對。
