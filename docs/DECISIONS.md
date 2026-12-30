# 維護決策

## 2026-11-05：Python 3.9 的 CI 測試矩陣釘在 ubuntu-24.04

**決定**：`.github/workflows/ci.yml` 中矩陣內 `python-version == '3.9'` 的 leg（`runs-on` 以條件式選 runner）改在 `ubuntu-24.04` 執行；其他 Python 版本與 Windows／macOS 不動。

**理由**：`ubuntu-latest` 已換成 Ubuntu 26.04，`actions/setup-python` 在該映像沒有 Python 3.9（官方 versions-manifest 的 3.9.25 只有 22.04、24.04），Set up Python 步驟會失敗：`The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04`。此舉保住既有 Python 3.9 支援宣告的測試，不縮減矩陣。

**重審條件**：`ubuntu-24.04` runner 退役或停止支援 Python 3.9、`setup-python` 補上 26.04 的 3.9 build、或決定放棄 Python 3.9 支援時，移除此釘版。

## 2026-11-05：重評 Ruff 0.17.3，保留相容性下限

**決定**：將 `.github/dependency-deferrals.json` 的 Ruff `deferredLatest` 從 `0.17.2` 更新為 `0.17.3`；`requirements-dev.txt` 的 `ruff>=0.16` 與 pytest Python 3.9 hold 保持原樣。

**理由**：[0.17.3 發行說明](https://github.com/astral-sh/ruff/releases/tag/0.17.3) 涉及 preview 規則、UP032 修正、效能與文件，沒有本 repo 選用的 E9/F 規則變動；PyPI 宣告 Python >=3.7，仍涵蓋 3.9。已安裝的 Ruff 0.17.3 通過 `python -m ruff check --select E9,F --target-version py39 scripts tests tools`。現有範圍已允許安裝新版，沒有提高下限的相容性需求；這次僅重評延後紀錄，不宣稱升級釘版。

**重審條件**：PyPI 超過 `0.17.3` 時延後紀錄自動失效；變更選用規則或出現依賴新版修正的案例時，重新評估下限。

## 2026-09-01：不納入 Hermes bundle

**決定**：不採用上游 open PR #28，僅推進 PR 審查水位。

**理由**：它以近 4,000 行的新工具鏈取代目前 skill 邊界，卻沒有本 fork 支援的 Hermes runtime 或
Windows 驗收證據；也會引進不維護的簡中入口。

## 2026-08-22：建立 Windows-first 維護型 fork

**決定**：fork `kangarooking/cangjie-skill`，保留 GNU AGPL v3.0 與完整歷史，預設分支維持 `main` 以降低與上游同步摩擦。本線聚焦繁中公開入口、Windows 開發 gate、Windows CI，以及逐筆審查的上游追蹤。

**理由**：上游 RIA-TV++ 方法論、提取器與模板已經可在 Claude Code / Cursor / OpenClaw 使用，符合維護者把長影音與書籍提煉成可呼叫技能的需求。缺的是 Windows 11 上可重現的開發／驗收骨架，以及繁中入口。直接用上游 repo 難以長期記錄 fork 取捨。授權是 AGPL，fork 修改同樣走 AGPL，不改成更寬的授權。

**限制**：

- 不把 fork 包裝成原創專案，不移除原作者與授權標示。
- `SKILL.md` 保持產品規格，不用維護索引覆寫。
- 不把產品方法論翻譯成繁體；產品語言跟隨上游。
- 上游更新必須逐筆審查。
- 不回貢，除非維護者在當次對話明確同意。

**後續狀態**：2026-08-28 授權改 MIT（見該節）。繁中入口、不宣傳、不回貢的限制仍有效。

## 2026-08-22：維護線直接推 main

**決定**：fork 維護不再開功能分支。改完在本機跑 gate，通過後直接推 `origin/main`。遠端只留 `main`；`upstream/main` 只追蹤。

**理由**：這是單人維護 fork，分支與 PR 沒有第二審查者，只增加同步成本。

**限制**：
- Dependabot 與外部 fork 仍可能開 PR，讀 diff 後再合併，不自動合併。
- 不推 `upstream`，不 force-push `main`。
- 不刪 `upstream` remote。

## 2026-08-22：不啟用 Dependabot 自動合併

**決定**：Dependabot 只開 PR；CI 與人工讀 diff 通過後才合併。

**理由**：開發依賴只有 pytest / ruff，體積小，但自動合併仍會跳過「讀 diff」這一步。

## 2026-08-22：star-history workflow 加 repo 閘門

**決定**：`.github/workflows/update-star-history.yml` 加上 `if: github.repository == 'kangarooking/cangjie-skill'`。本 fork 不設定 `STAR_HISTORY_TOKEN`，不推星圖。

**理由**：該 workflow 需要 write permission 與上游 secret。fork 上每天排程失敗是噪音，不是功能。星圖仍保留上游產生的 `assets/star-history.svg` 作為 README 插圖。

**限制**：上游若重寫這個 workflow，merge 時要保留閘門。README 不嵌入星圖。

## 2026-08-22：選擇性引用尚未合併的產品 PR（第一輪已落地）

**決定**：採用 #24、#5、#15 正文強化（不含 `trigger_words` frontmatter）。產品內容在目前 `origin/main`（2026-08-23 `6bef9fd` 壓縮歷史後，舊內部 SHA 已不在祖先鏈）。

**理由**：
- 維護者常用 Codex；#24 是相容性修正。frontmatter 只留 `name`+`description`。
- #5 是防禦性邊界，改動小。
- #15 提高 darwin 基線；額外 YAML 欄位會破壞 #24 契約。

**限制**：上游若合併這些 PR，merge 時做三方對照，不要覆蓋繁中 README 與 Windows gate。

## 2026-08-23：嚴格重評其餘 open PR（歷史評估；後續落地見下節）

**決定**：重讀 #22 / #25 / #10 / #4 的 diff 後，**撤銷**先前「#22/#4/#10/#25 一律不引＋等上游定案」的粗糙結案。改為：

| 項目 | 決定 |
| --- | --- |
| #22 | **建議部分採用**（三坑 + 可蒸性三問 + 成本表；複用檢查改寫；必做改可跳過） |
| #10 | **建議部分採用**（短內容 V1、`execution_check`、對抗出題、可選 SCORECARD；剔除 session 檔與 `related_skills` frontmatter；雙評審非強制） |
| #4 | **不整支**；`alternate_artifact` 概念併入 #22 子集 |
| #25 | **暫不引檔**；標成可選低風險（有蒸 X 需求再加） |
| 官網／DeepSeek release 分支 | **不引**（站點線／已進 #23） |

**理由（對照 diff，不是空話）**：
- #22 直接省長流程 token／時間；與 #24 無契約衝突。
- #10 的短內容 V1 與 `execution_check` 補影片／播客與「觸發後執行」缺口；session 檔與 frontmatter `related_skills` 則會污染本 fork 並打臉 #24。
- #4 與 #22 雙門檻重複，且 evaluation 含私有絕對路徑。
- #25 適配器可選且低風險，但目前無 X 蒸餾使用證據，不加檔避免空目錄契約。

**限制／接手**：
- 本輪**只更新評估文件**，不改 `SKILL.md`／methodology／templates。
- 產品子集落地交給 Codex（或後續 session）；當時清單現已更新為 `docs/UPSTREAM.md`「Codex 接手結果」。
- 落地後必須跑 Windows gate，並更新 UPSTREAM 狀態列與本檔。

**後續狀態**：2026-08-23 已完成選擇性落地（內容在目前 tree）；下節記錄最終取捨，取代「待 Codex」狀態。

## 2026-08-23：落地 #22／#10 子集，部分採用 #4／issue #20

**決定**：落地適配預篩、短內容驗證、執行品質測試、對抗出題、術語回填與可選記分卡。這不是整支合併任何 open PR，而是保留既有 Codex/frontmatter/Windows 契約的最小重做。產品內容在目前 `origin/main`。

**最終取捨**：

- #22 的預篩、複用檢查、成本提示與三坑採用；#4 只取五維評分、四類產物判斷與 `BOOK_FIT.md` 模板。預篩預設執行，但使用者可明示跳過並在 `PIPELINE_STATE.md` 留下理由。
- #10 採短內容 V1、`execution_check`、對抗題、術語回填與 SCORECARD 模板；雙評審只用於高風險／高信心需求，一般任務做一次結構化評審並標 `fallback_single_agent`。SCORECARD 只在完整包、比較、審計或使用者要求時生成。
- #20 不引 Hermes 專用 progressive-skill；只採跨宿主成立的安裝節制：不要把整包 skill 無差別裝進所有會話，只安裝當前任務所需子集。
- #25 仍無實際 X 蒸餾需求證據，維持 defer；未提交 `source-adapters/x-twitter.md` 或 `X_SOURCE_CORPUS.md.template`。
- #14 要求的基本使用路徑已由 README 的安裝、直接呼叫 prompt、效果示例與公開範例覆蓋；影片屬外部媒體產物，本 fork 不為形式新增或託管。

**驗證**：主工作樹與 detached 隔離候選均通過 Windows gate：20 tests、Ruff E9/F、`validate_skill.py` 與相對連結檢查全綠。

**限制**：未來只有 open PR head SHA 改變、出現新 issue/PR，或本 fork 出現實際 X 來源需求時才重開相應評估；相同 head 不重讀相同 diff。

## 2026-08-27：略過上游四筆；當時維持 AGPL；不回貢

**決定**：`3a8c23a..upstream/main` 的四筆全部**略過**，`reviewed_through` 推進到 `5f03a4cd8b521673f7a67ca6279330ec943bb369`。本線 `LICENSE` 與 `NOTICE.md` 維持 GNU AGPL v3.0。本輪不開上游 PR。

| Commit | 結論 |
| --- | --- |
| `7e0d58a92060a838fa10d319e7232e163e79506f` | 只換企微 QR 圖。宣傳資產，略過。 |
| `a47a604b3940eda9bb0c83a276626ffa0c87d7e5` | 三語 README 加日文切換。本線不收第三語系，略過。 |
| `f751bf9ff9f833cff702fe48d31ebd9d407d4b05` | `LICENSE` AGPL→MIT；根 README 改英文預設。2026-08-27 整筆略過。2026-08-28 只跟授權（見下節）。 |
| `5f03a4cd8b521673f7a67ca6279330ec943bb369` | 英文 README 補 DeepSeek／影片表／示例，也帶官網／QR／作者段。宣傳略過；示例表本線 README 已有。 |

**理由**：作者可對上游之後的工作改 MIT；本線已宣告的 AGPL 修改與 `NOTICE.md` 不能自動跟著改。繁中仍是公開主入口。QR、官網、作者段與 `README.ja.md` 本來就在禁止轉載清單裡。

**同時修的 fork-local findings**（見 `REVIEW.md`）：清掉壓縮歷史後失效的內部 SHA、gitignore 補電子書／cookie／credentials、star-history checkout 改 SHA pin、`FORK.md` 補產品修正清單。

**觸發條件**：上游若把 MIT 變更寫進 `SKILL.md`／方法論（而不只是 README／LICENSE），或示例表出現本線沒有的新公開倉庫，再讀那些檔。Open PR head 未變則不重評。

**後續狀態**：2026-08-28 維護者決定跟授權（見下節）。QR／日文／英文預設 README／宣傳仍略過。

## 2026-08-28：跟上游改 MIT；不跟入口重組

**決定**：本線 `LICENSE` 與 overlay（`NOTICE.md`、公開入口 badge、本線自己寫的維護檔）改以 MIT 發佈，對齊上游 `f751bf9` 的授權變更。**不**把該 commit 其餘部分合進來：根 README 仍是繁中主入口，不收 `README.ja.md`／`README.zh-CN.md`，不嵌入官網／QR／作者宣傳。

**理由**：上游作者已對原作改發 MIT；本線 overlay 的著作權在維護者，可以同步放寬。維護型 fork 與上游同授權，使用者不會看到「上游 MIT、fork 卻 AGPL」。授權不能跟宣傳包在同一筆 merge 裡自動進來，所以只跟 LICENSE 這一件。

**限制**：
- 2026-08-28 之前從本 fork 拿到的副本，仍受當時 AGPL-3.0 授權約束。
- 不 cherry-pick `f751bf9` 整支。
- Git 歷史裡的舊 AGPL `LICENSE` 仍在；現行 tree 以根目錄 `LICENSE` 為準。

## 2026-08-22：公開文件只留繁中與英文；README 只留 credit

**決定**：刪除 `README.ja.md`。GitHub About 與公開入口只用繁體中文與英文。README 不轉載作者個人頁、社群、QR、官網、星圖。來源與授權 credit 留在 README 短段與 `NOTICE.md`。

**理由**：這是維護型 fork，不是原作者的宣傳頁。相關 credit 放 README 短段與 `NOTICE.md` 即可滿足 AGPL 標示。

**限制**：上游若把 `README.ja.md` 或宣傳段落一併推進來，merge 後刪掉／不要合進公開入口。

## 2026-08-22：公開示例可列，但要標成上游／社群參考

**決定**：把上游 README 的「已生成的 skill packs」「影片蒸餾區」「補充外部來源」「生態」「More Skills」收進本 fork README，作為讀者對照樣本。每段寫明：那些倉庫由上游或社群維護，本 fork 只連過去、不複製 skill 包。生態裡的 nuwa / darwin 標成相關專案，不是本 fork 產品線。

**理由**：只做公開 GitHub 連結，不轉載書籍或 skill 全文。外部來源上游已註明經對方同意。表格給總覽，More Skills 給一句用途；生態說明這條流水線在 nuwa / darwin 之間做哪一段。這與「不要作者廣告」不衝突——不放個人頁、社群、QR、官網、星圖。

**限制**：同步上游時只更新示例表，不要連作者宣傳一起進來。不要把這些示例說成本 fork 的發行物。

## 2026-08-29：上游檢查補上 PR 與 issue 兩個面向

**決定**：`check_upstream_updates.py` 補上以 `--state all` 收集上游 PR／issue 的邏輯，
`upstream-check.yml` 補 `GH_TOKEN: ${{ github.token }}`，新增 `tests/test_upstream_updates.py`。
Baseline 既有的水位不動。

**理由**：`docs/UPSTREAM.md` 早就寫著「四個面向都要看」，`upstream_baseline.json` 也記著
`reviewed_pr_through` 與 `reviewed_issue_through`——但**沒有任何程式讀那兩個欄位**，檢查器只比對
commit 水位。那兩個面向不是「查過沒發現」，是根本沒查，而每週的排程報告長得跟查過一樣綠。
這是艦隊層級的問題：24 個 fork 裡 21 個都這樣（`SanHsien/repo-fleet-ops` 的 `docs/INCIDENTS.md`
第十條）。參考實作是 `SanHsien/harness-guard`。

三個性質，缺一不可：

- **`--state all`**：只查 `open` 看不到「開了又關、沒有合併」的 PR，而那正是「上游拒收、但可能對
  本 fork 有價值」的一類——已合併的遲早會經由 commit 抵達，被關掉的永遠不會。
- **`gh` 失敗時回 `None` 不回 `[]`**，報告寫 `Not checked` 並 **fail closed**（exit 2）。
  「沒查到」和「沒有」在綠色報告裡長得一樣，只有一個是真的。
- **`GH_TOKEN`**：`gh` 在 Actions 裡沒有憑證就列舉不到，配上 fail closed 會讓紅燈的意思變成
  「檢查器壞了」而不是「上游有東西」。

**證據**：落地後實跑 `python tools/check_upstream_updates.py`，三個面向都印出水位與待辦數；
本 repo 的 gate 全綠。

**已知代價**：水位以上真的有東西時，每週的 upstream-check 會回 exit 1。那是它該做的事——先前的
綠燈不是「沒有待辦」，是沒有人看。

**觸發條件**：報告列出項目時逐筆讀 diff、把採用／略過理由寫進本檔，然後才推進 baseline 的水位。


## 2026-08-30：上游 v2.5.0 逐筆審視（採用晉級門，其餘不引用）

上游在水位 `5f03a4c` 之後累積 9 個 commit。逐筆判定如下；commit 水位推進到 `44692125abcdb93eab7b0e7a5ecd6ccadf92dc6f`（`4469212`）、
PR 水位 26 → 27、issue 水位維持 20（實查上游 issue 水位以上為 0 筆）。

### 採用：階段 1.6 獨立 Skill 晉級門（來自 `4b922d7` v2.5.0）

**上游要解的問題**：把每個通過驗證的知識點都做成獨立 Skill，會製造安裝負擔、命名理解成本與
相鄰能力的觸發競爭。上游的《納瓦爾寶典》樣本因此產出 **19 個 Skill**，那是真實讀者回饋
「Skill 太多」的直接來源。

**本 fork 也有這個缺口（實查）**：`grep -rn "预算|晋级|Skill 数量" methodology/ SKILL.md` 只命中
`03-stage1.5` 與 `SKILL.md` 裡談**評審模式**的預算（dual_agent / fallback_single_agent），
與 Skill 數量無關。本 fork 的 `00.5-pre-filter.md` 判的是**開工前的產物形態**（整包／少量 skill／
替代產物／不該蒸），不是「驗證後哪些該獨立」。所以這一步在本線確實缺，不是重複。

**移植的是設計不是 diff**：上游把判定寫進 Capability Bundle（`verified.yaml` 的 `promotion`
欄位）並同步 `destinations.json`——**這兩個產物本 fork 都沒有**（本線的流水線產物是
`verified.md`、`rejected/`、`INDEX.md`，全是 Markdown）。照抄會讓步驟指向不存在的檔案。
五條判據、軟預算 8、三條硬規則照採；步驟 2 與 4 改寫成寫回 `verified.md` 該單元的
`晋级: promoted | router` 一行，以及阶段 3 建 `INDEX.md` 時 `router` 單元列在來源路由入口底下。

同步改動：`SKILL.md` 新增阶段 1.6 一節與流水線列、阶段 2 改成只對 `promoted` 單元建 skill、
「七個執行階段」改「八個」；`methodology/00-overview.md` 的流水線圖補上該框。

### 不引用：extractors 的「上下文策略（v2.2：檢索式取塊）」（同屬 `4b922d7`）

五個 extractor 各加 4–11 行，要求「當 `books/<slug>/.cangjie/index/lexical.sqlite` 存在時，用
`python3 scripts/build_index.py --query` 召回候選塊」。

**實查**：`git ls-files scripts/` 在本 fork 只有 `generate_star_history.py`；全庫 grep
`build_index|lexical.sqlite|.cangjie/index` 在產品檔中 0 命中。**本 fork 沒有這條索引管線。**
那段文字雖然寫了「索引不存在時回退全量掃描」，但它會叫 agent 去跑一支這裡不存在的腳本，
等於在文件裡留一個假的操作路徑。

**觸發條件**：本 fork 引進索引管線（`scripts/build_index.py` 與 chunk 產物）時，這五段一起補。

### 不引用：website MVP 與其衍生（`7cd5473`／`4cda812`／`ab1e28e`／`cbcb137`／`f8f9e9b`／`4469212`）

六個 commit 全落在 `website/`、`docs/plans/`、`docs/requirements/`、`docs/releases/` 與
`deploy-pages.yml`／`registry-check.yml`。**本 fork 沒有 `website/` 目錄，也不維護官網與 skill
registry**——`FORK.md` 寫明本線維護的是 `SKILL.md`／`methodology/`／`extractors/`／`templates/`
加 Windows 維護骨架。上游官網是上游的發佈面，不是本線的產品面。

**觸發條件**：本 fork 決定要有自己的發佈站台時（目前沒有這個打算）。

### 不引用：PR #27 / commit `b633a4f`「docs: add sunyuchen skill」

在上游三份 README（en / zh-CN / ja）的 Skill Packs 索引加一個第三方 skill 連結。本 fork 的
README 是**繁中主檔 + `README.en.md` 英文鏡像**，`FORK.md` 明寫「不收第三語系，不轉載作者宣傳」，
而且 `git diff --stat` 顯示本 fork 已刪掉 `README.ja.md`／`README.zh-CN.md`、主 README 大幅改寫。
上游索引項不會自動適用。

**觸發條件**：本 fork 要維護自己的第三方 skill 索引時再逐筆決定收哪些。

## 2026-09-30：上游 5 個 commit、9 個 PR、2 個 issue 審查（`4469212`..`874eb41`）

本線與上游無共同祖先，採用需 `cherry-pick -x`；實試兩個程式修正皆因檔案不存在而衝突，已中止，未採用。
本 fork 的 `scripts/` 只有 `generate_star_history.py`（`ls scripts`；見 2026-08-30 條目），上游的
`cangjie.py`、`compile_single.py`、`impact_analysis.py`、`run_output_evals.py` 等整條編譯／評測管線本線都沒有。

| 項目 | 判定 | 理由 |
| --- | --- | --- |
| `e57ea72`／PR #31／issue #29（缺 PyYAML 時 CLI ImportError，`scripts/cangjie.py`、`cangjie_common.py`） | 不適用 | 目標檔本 fork 不存在（cherry-pick 報 `deleted by us`） |
| `874eb41`／PR #32／issue #30（`also_read` capability_id／slug 雙契約，`compile_single.py`、`impact_analysis.py`） | 不適用 | 同上；本線流水線產物是 Markdown（`verified.md`），沒有 capability 編譯器 |
| `f61ea3b`（v2.5 toolbook 驗證與打包，31 檔 +1002/-162：`run_output_evals.py`、schemas、`pipeline-check.yml`、`SKILL.md`、methodology） | 不引用 | 主體是本 fork 沒有的編譯／評測管線與 schema；`SKILL.md` 新增的 `coverage-audit.md`、`references.md`、`needs-review.md` 產物依附該管線。觸發條件：本 fork 引進 Capability Bundle 管線時整組重評 |
| `34e34bc`、`3adf9e6`（DeepSeek Harness bundle、v2.5.0 發布說明，README／CHANGELOG／`docs/releases/`） | 不適用 | 上游發布文件與宣傳；本 fork 有自己的 README 與 CHANGELOG |
| PR #33（已關閉）、#34（issue 廣告識別機器人／官方 Skill 分享接口） | 不適用 | 上游 repo 的 issue 管理 CI，不屬本 fork |
| PR #35（Quickstart）、#36（已關閉）、#37（CLI 參數修正）、#39（README.zh-CN 更新） | 不適用 | 文件皆指向 `scripts/cangjie.py` 等本 fork 沒有的 CLI，或是上游簡中 README |
| PR #38（影片蒸餾的視覺證據檢查，open，4 檔 +109） | 跟隨上游 | 未合併的新功能；合併後由 commit 軸抵達再評 |

無採用項目。水位：commit `874eb414e6414dd6d399222a7e3925206dfdb585`，PR `28` → `39`，issue `20` → `30`。日期 2026-09-30。

## 2026-10-09：上游 2 個 commit、2 個 PR、2 條分支審查（`874eb41`..`a28de55`）

**Live evidence**：upstream `main`=`a28de55ba881b9928956a55048f743f7a9e3b23e`；PR 使用 `--state all`
列舉至 #41，新增 #40/#41；issue 使用 `--state all`，#30 以上沒有項目。fork `main` 無 open PR 或 active
workflow。

| 對象 | 判定 | 理由與觸發條件 |
| --- | --- | --- |
| `1fdc325`／`a28de55` | reject | 分別只在 `README.md` 與 `README.zh-CN.md` 加 external GitHub promo video。fork 的繁中／英文入口與不轉載作者宣傳界線仍成立；本 fork 擁有的教學素材才重審。 |
| PR #40（`ded9d35`） | defer | optional reference layer 要求本 fork 沒有的 `scripts/compile_single.py`、Capability Bundle 與 `book/source/` 產物；其 `extract_text.py` 也以該管線輸入端為設計前提。不能製造孤立 helper 或只複製引用全文的文件。觸發：引進 compiler/bundle 後，整組連同 copyright removal、Windows extraction tests 與產物 validator 審查。 |
| PR #41（`8be6135`） | reject | 新增無關 `cjwork_1` 猜數程式與 `guess.exe` binary，沒有蒸餾流程整合或可重現 source-only gate。觸發：移除 binary，提出明確產品介面與測試。 |
| `agent/deepseek-harness-release`（`d0d0ed4`） | monitor | ahead 3／behind 21 的獨佔內容仍只是 DeepSeek Harness release 文件與附件；fork 無 host integration。觸發：branch head 變動或 fork 明確支援該 host。 |
| `codex/official-site-redesign`（`0b5ef4a`） | reject | ahead 22／behind 24，內容為 Astro site、cloud hosting、QR、SEO/GEO、IndexNow；違反 fork 不維護網站／外部提交的界線。觸發：明確授權建立 fork website。 |

**後果**：沒有採用項目；commit 水位推進至 `a28de55ba881b9928956a55048f743f7a9e3b23e`，PR 水位 39 → 41，issue
水位維持 30（本輪實查為空）。水位表示已審，不表示整支上游已合併。

## 2026-10-24：PR #42 AIHOT registry/catalog（reject）

**決定**：不引用上游 PR #42；不建立 registry、website 或 AIHOT 產品入口。

**實查 diff**：PR #42 base 為 a28de55，head 為 ce9b46e82c50bdddfa4a875470504ee31220ce91，僅新增
registry/aihot/entry.yaml 16 行，登記 AIHOT 中文 AI 資訊查詢條目（第三方 GitHub source URL、
active/community metadata、3 個 use cases），以及修改 website/src/lib/catalog.test.ts 的數量期望
（packs 22→23、skills 300→301、community 6→7）。

**理由**：本 fork HEAD 的 git ls-tree -r --name-only HEAD -- registry website 無輸出，registry、website、
對應 entry 與 catalog test 都不存在；既有 docs/DECISIONS.md 的 website／registry 取捨已排除這個維護層，
AGENTS.md 明文禁止新增 hosted backend。這是可驗證的 scope 不適用，不是因 PR open 或標題拒絕。PR head 改變，或本 fork 明確
決定建立 registry/catalog/website 並先補來源驗證、服務條款、Windows/CI gate 時，才重新審查完整 diff
與 source。

**四軸水位**：API compare 顯示 upstream main 仍為 a28de55，無新 commit；issues #30 以上為空；既有
release branches 的 heads 未變。故 commit watermark 不變，PR watermark 41→42，issue watermark 維持 30。
本輪不安裝／執行 PR skill，也不改產品檔、workflow、依賴或驗證規則。

## 2026-11-02：PR #43 ChatSPSS registry 條目（reject）

**決定**：不採用上游 open PR #43，只推進 PR 審查水位（42 → 43）。

**實查 diff**：PR #43 head 為 f6a5188d239c7081466e0eea7edf70346d60244e，新增 `registry/chatspss/entry.yaml`
20 行，並修改 `website/src/lib/catalog.test.ts` 3 行（目錄數量期望）。diff 共 2188 位元組，已以
`grep -nE '\S\s{40,}\S|eval\(|new Function|globalThis|[A-Za-z0-9+/]{80,}'` 掃過，無隱藏內容命中（判準八）。

**理由**：本 fork HEAD 的 `git ls-tree -r --name-only HEAD -- registry website` 無輸出，registry、website
與 catalog test 都不存在；這與 PR #42 同一類（第三方 skill 登記進本 fork 不維護的目錄層），且 PR 本身
也承認該 skill 不是仓颉流水線產物。這是可驗證的 scope 不適用，不是因 PR 狀態或標題拒絕。觸發條件：PR head 改變，
或本 fork 明確決定建立 registry/catalog/website 時重審。

**四軸水位**：commit 仍為 a28de55（上游無新 commit，`--strict` 報告 behind 0）；issue 水位維持 30；本輪不改產品檔、workflow 或依賴。

## 2026-11-08：蒸餾流程的真實來源驗證——選定來源與方法，留在近期

**決定**：驗證來源定為 Lionel Giles 1910 英譯《孫子兵法》第一章「Laying Plans」，取自 Project Gutenberg eBook #132（`https://www.gutenberg.org/cache/epub/132/pg132.txt`，該檔 1614–1836 行；公版）。抽出的 8688 位元組檔 SHA-256 為 `75513ca81a1743bb3f7320ce7da11adee44687e419c325a794abbc540e9f12f5`。宿主用 `codex exec`，在暫存目錄執行，不動本 repo。這是維護者授權的執行者做的決定。

**理由**：`REVIEW.md` 的「尚未宣稱範圍」明載從未用真實來源跑完流水線；靜態 gate（`validate_skill.py`、連結檢查）不經過預篩、產出與 `execution_check`。短篇公版文本能避開授權爭議，也不需把任何書籍或字幕放進 repo。

**2026-11-08 的嘗試**：已按上述方法執行 `codex exec -s workspace-write --skip-git-repo-check -C <暫存目錄>`，未開始蒸餾（`books/art-of-war-ch1` 不存在），輸出為 `ERROR: exceeded retry limit, last status: 429 Too Many Requests`，結束碼 1。回報：Codex 週額度要到 2026-11-11 16:27 才重置（未獨立驗證）。因此這一列留在路線圖近期、建議執行者 Codex，額度恢復後照同一方法再跑。

**重審條件**：流程跑完後把結果寫回 `REVIEW.md`；若來源在預篩被判不適合（例如過短），換成同樣公版的其他短篇並記錄原因。

## 2026-11-22：坑三的舊數量與階段 1.6 軟預算矛盾（採用 prompt audit 修正）

**問題**：`SKILL.md` 坑三與 `methodology/00.5-pre-filter.md` 的「三坑」仍寫「full pack 目標大約 10–25 個/本」，
但 2026-08-30 採用的階段 1.6 晉級門把可發現入口定為軟預算 8（含 1 個來源路由入口）。同一份 skill 給兩個互相衝突的數量，
模型可能照舊數字把每個通過驗證的單元都做成獨立 skill。

**實查**：`git show upstream/main:SKILL.md | grep -n "10–25"` 無輸出（上游已刪這句）；`00.5-pre-filter.md` 是本 fork 自有檔
（上游 `main` 無此檔）。

**決定**：兩處改成指向階段 1.6 的軟預算，並說明未晉級單元留在路由入口下。屬已記錄的 fork 產品修正（2026-08-30 採用晉級門時漏改的尾巴）。
來源：2026-11-22 prompt audit 第 3 批（cangjie-skill，2 則 H）。**重審條件**：上游調整晉級門預算時一併重看。

## 2026-12-25：上游網站改版 commit 與 PR #44 審查（`a28de55`..`9ebc23b`）

| 對象 | 判定 | 可驗證理由 | 重審條件 |
| --- | --- | --- | --- |
| `9ebc23b` feat(website)（82 檔，+8586／−544） | **不採用** | 扣掉 `website/` 只剩 `.github/workflows/deploy-pages.yml`、`registry-check.yml` 兩檔（+9／−1），內容是官網網域、Cloudflare Pages 條件與微信 QR 圖路徑。本 fork 沒有 `website/`、`registry/`，也沒有這兩個 workflow（`git ls-tree -r --name-only HEAD -- registry website .github/workflows` 實查）；沒有動到 `SKILL.md`、方法論或驗證腳本。 | 本 fork 決定自建網站或登錄目錄。 |
| PR #44 文書查（open，head `d83a2657c03520cae7a4fce644c656cdff5023da`） | **不採用** | 只新增 `registry/wenshucha-case-research/entry.yaml`（+20）並改 `website/src/lib/catalog.test.ts` 的計數（+3／−3），兩層在本 fork 都不存在；與 PR #42、#43 同一判準。 | 同上。 |

issue #30 以上沒有新項目。水位：commit → `9ebc23b`，PR 43 → 44，issue 維持 30（完整 SHA：`9ebc23b8733eca03b62d61e455a0dd1493828d1c`）。本輪沒有產品檔變更。

## 2026-12-26：CI 只在 Windows 跑

維護者只使用 Windows（2026-12-22 決定不維護 macOS 與 Linux）。Linux 測試矩陣已移除，Windows 用最低版 Python 3.9 與最新版 3.14 各跑一次 `tools/dev_check.ps1`；中間版本不再逐一測。上面或下面仍提到 Ubuntu 的舊決定只供追溯。CodeQL、上游檢查與相依檢查留在 Linux runner，因為它們與平台無關。

**重審條件**：要在 Linux 或 macOS 上實際使用時。

## 2026-12-30：減少不必要的 Actions 執行

維護者有其他 repo 因為推送時執行太多流程而被 GitHub 停用 Actions。本 repo 改為：只改維護紀錄的推送不跑 CI，只改文件的推送不跑 CodeQL。PR、排程與手動執行不變，所以必過檢查不受影響。維護紀錄的連結由推送前的本機檢查把關。

**重審條件**：文件類修改弄壞檢查卻沒被發現時。
