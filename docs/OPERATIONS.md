# 运行细节

README 讲它是什么、为什么这样设计；这份文档讲具体怎么跑、边界在哪。给 agent 的操作契约以 [AGENTS.md](../AGENTS.md) 为准，本文与它冲突时以 AGENTS.md 为准。

## 路径边界

- **代码工作区**：`<Harness 根目录>`，只放代码、配置模板和文档。
- **Output Root**：所有运行产物写在仓库**外**的独立目录，默认是同级的 `<仓库名>-Output`，也可用 `HUNNU_HARNESS_OUTPUT_ROOT` 指到别处；它不能放进代码目录，Harness 会拒绝。Output Root 只保存运行产物，不是第二套 Harness 工程。
  - 授权下载归档：`downloads\authorized\`
  - Staging / Playwright 输出：`staging\` 与 `staging\playwright-output\`
  - Run / Manifest / 日志：`runs\`、`manifests\` 与 `logs\`
  - 截图、审计、审查包和临时文件：`screenshots\`、`audit\`、`review\` 与 `temp\`
  - 长期个人论文库：`library\papers\`、`library\notes\`、`library\catalog\` 与 `library\import_staging\`
- **正式研究资料目录**：由你自己指定，只有明确批准的正式研究数据才导出到那里；测试、smoke test 和 Harness 运行产物不得写入。

## 专用 Research Chrome

```powershell
.venv\Scripts\hunnu-harness.exe browser-start
```

默认 profile 位于 `%USERPROFILE%\ResearchHarness\chrome-profile`，不使用日常 Chrome profile。首次打开后，由用户本人完成湖南师范大学图书馆 / 学校统一认证。Harness 只等待并读取可见页面状态；遇到密码、验证码、二维码、MFA 或 WebVPN，必须人工完成后再继续。认证状态分为 `AUTH_UNKNOWN`、`AUTH_REQUIRED`、`AUTH_IN_PROGRESS`、`AUTH_SUCCESS`、`SESSION_EXPIRED`。

`browser-start` 启动专用 profile 并让它一直运行到 `browser-stop`，机构登录状态因此能跨多次运行保留；已在运行时它原样返回而不重启。后续 `acquire` 会附着到它，而不是再启动一个，所以 ScienceDirect 采集应先 `browser-start` 再 `acquire`（AGENTS.md 规则 73）。报告里的 `BrowserLaunched` 对附着和自启同为 true，不能用它判断走了哪一条。附着本身并不能避免出版商的拒绝：2026-09-19 的实测表明，短时间内的大量检索才是诱因，检索因此按 `Output Root\audit\search_pace_ledger.jsonl` 跨进程限速（规则 74）。页面上出现人机验证字样时，适配器先探测它是否真的渲染在页面上（规则 23）：确认不可见就当普通文字继续；可见就以 `VISIBLE_CHALLENGE` 停下并交出浏览器；判断不了就照旧以 `CHALLENGE_TEXT_UNVERIFIED` 停下。停下的原因里都带 `ManualStep=`，原样转告用户即可（规则 72）。2026-11-17 的实际处理：用户在研究浏览器里点一次 View PDF 过了验证，不用手动保存，原样重跑同一条 `acquire-batch` 命令就下载成功。

- `browser-stop` 通过 CDP 的 `Browser.close` 让 Chrome 正常退出（Chrome 会在退出时写回会话与 Preferences），只有在确认调试端口已关闭、且没有任何 Chrome 进程仍占用该 profile 之后才报告 `PersistentBrowserStopped=true`；限时内未退出则如实报告 `PersistentBrowserRunning=true` 并以退出码 2 结束，绝不把"已断开连接"当作"已停止"。
- `browser-status` 只报告是否在监听以及 profile 是否被占用（`ProfileInUse`），不会启动浏览器；它与 `browser-stop` 依据同一组事实作答。
- `browser-start` 以 Chrome 自带的 `--restore-last-session` 启动，因此正常退出后再次启动时，出版商在机构登录后签发的会话 Cookie 会被恢复而不是被清除；没有持久浏览器时由运行自行启动的 Playwright 浏览器也带同一开关。
- `browser-configure-session-restore` 不修改 Preferences（`session.restore_on_startup` 在 Windows 上是 Chrome 受保护的 tracked preference，Harness 无法也不应伪造），只报告实际生效的机制。
- `browser-configure-pdf-download` 仅对停止状态的专用 profile 定向启用 `plugins.always_open_pdf_externally`，用于让 PDF 链接按文件下载处理。先正常 `browser-stop`，配置后用 `browser-start` 以原 profile 恢复；不能在线修改运行中的 profile，也不改 Cookie 或登录存储。配置值是前置条件，实际下载是否成功仍以当前运行的事件、文件和身份校验为准。全程不 replay URL，也不自动操作 Viewer GUI；`ManualDownloadHandoff` 保留为人工兜底，不计为无人值守成功。

`doctor --json` 的 `AutomaticPdfDownloadPreconditionReady` 和 `PdfDownloadReadiness` 单独报告这项设置。缺少设置会给出 `READY_WITH_WARNINGS`；元数据和显式人工接续仍是独立能力，`AcquisitionReady=true` 不能被解释为所有出版商下载已通过。

Python API 仍提供 `research_browser.start()`、`status()`、`stop()`，供后续服务化封装使用。

Codex 的 Playwright MCP（安装 / 配置一次即可，版本钉在 0.0.79）：

```powershell
codex mcp add playwright npx "@playwright/mcp@0.0.79"
codex mcp list
```

### Playwright 自带 Chromium 版本对不上

现象：直接调用 `chromium.launch()` 或 `launch_persistent_context()` 且没传 `executable_path` 时，报 `Executable doesn't exist at ...\ms-playwright\chromium-<修订号>\...`。

原因：每个 playwright 版本钉死一个 Chromium 修订号（见 `.venv\Lib\site-packages\playwright\driver\package\browsers.json`），而 `%LOCALAPPDATA%\ms-playwright` 里可能只有别的版本装的另一个修订号（例如 venv 的 playwright 1.62.0 要 1234，目录里只有 1208）。

对 Harness 本身没有影响：`discover_chrome_executable()` 先认 `HUNNU_RESEARCH_CHROME`，再找系统 Chrome，找到就传给 `executable_path`，不会走自带 Chromium。只有临时写的验收 / 截图脚本不传路径时才会撞上。

处理（任选其一）：

- 最省事：脚本里复用 Harness 的发现函数，指向系统 Chrome。不装任何东西，也不碰专用 profile（验收用临时 `user_data_dir`）。

  ```python
  from hunnu_harness.browser.playwright_backend import discover_chrome_executable
  exe = discover_chrome_executable()
  ctx = await p.chromium.launch_persistent_context(user_data_dir=tmp, headless=True, executable_path=str(exe))
  ```

- 想用自带浏览器：`.venv\Scripts\python.exe -m playwright install chromium`（约 150MB），装出与当前 playwright 匹配的修订号。不要沿用旧修订号的目录。

已实测：playwright 1.62.0（Chromium 151）驱动系统 Chrome 157，无头启动、渲染、截图均正常；`tests.test_chrome_discovery` 通过。主版本差一档，遇到只在新 Chrome 上出现的怪异行为时，再装匹配的自带版本对照。

## CNRDS

**入口与权限**（2026-09-28 实测，详见 [INSTITUTIONAL_DATA_ACCESS.md](INSTITUTIONAL_DATA_ACCESS.md)）：图书馆主页 → 数据库导航 → “CNRDS中国研究数据服务平台(商学院)” → 网络地址 → CNRDS 登录页 → 用户本人点“学校登录”（校园网 IP 绑定，无需账号密码）。学校账号是全校共用的 `schooluser`，只订阅 29 个基础库；公司特色库、经济特色库（供应链 SCRD、ESG、新质生产力 NQPD 等）要个人账号，只能由用户本人注册。

**整表下载**：`data-acquire` 走表页路由 `#/BaseDatabase/DB/<库代码>/ViewName/<表名>`，先核对 URL、表标题和账号自己的“已订阅数据库”，选“时间不限 / 全部代码 / 全选字段”和格式，点“下载”→“添加到下载队列”，再从共用的“下载列表”里按任务编号差集认领本次任务并下载，最后归档、计算 SHA-256、写 manifest。试用数据、锁定期、特色库、限流等对话框一律停下交还用户，从不点“继续下载”。按代码、字段或期间筛选暂不支持，会明确拒绝。

```powershell
.venv\Scripts\hunnu-harness.exe browser-start
.venv\Scripts\hunnu-harness.exe data-acquire --module CNSP --table 个股年回报率 --json
```

v0.1 的端到端验收（`HarnessV01CNRDSTestPassed=true`）：在用户人工完成统一身份认证后，使用专用 Research Chrome 完成一次最小真实链路 CNRDS → CNFS → 现金流量表 → 000001 → 2024 → CSV。下载由 Download Manager 检测完成（监测 `.crdownload` / `.part` 等临时文件、等待文件大小稳定），原始压缩包保留、计算 SHA-256，并生成 manifest。

实际使用流程：

1. 启动 Research Chrome，用户人工登录学校账号。
2. 用户告诉 agent："已登录，继续"。
3. Harness 检测认证状态、CNRDS 页面和当前数据表（操作前校验数据库 / 模块 / 表状态）。
4. Agent 设置数据库任务，执行最小样本预览与下载。
5. Download Manager 检测下载完成及临时文件状态；原始文件归档并保留，计算 SHA-256。
6. 生成不含密码、Cookie、session token、验证码或 MFA 信息的 manifest。

对 agent 的请求示例：

```text
请使用 HUNNU Research Harness。
数据库：CNRDS
模块：CNFS
表：利润表
公司：000001
日期：2024-01-01 至 2024-12-31
字段：营业收入、净利润
只下载，不做数据清洗。
```

每次下载前必须确认当前 URL、页面标题、数据库、模块和表。

## 文献采集

`acquire` 对一个来源运行一次有界的真实采集，使用用户本人已登录的 Research Chrome，消耗的是用户自己的机构额度：

```powershell
.venv\Scripts\hunnu-harness.exe library-fetch-budget --json          # 先看今天还剩多少额度
.venv\Scripts\hunnu-harness.exe acquire --source sciencedirect --doi <DOI> --max-downloads 1 --json
```

`--source` 可选 `sciencedirect`、`springerlink`、`cnki`、`oxfordacademic`；目标用 `--title`、`--doi` 或 `--request-json` 指定。退出码 2 表示需要人（登录、人工下载或人工判断），这时停下交还用户（AGENTS.md 规则 72），不要转去同一机构会话的另一个来源。

Oxford 的明确 DOI 请求先通过同一受控 `BrowserCommandPort` 读取固定 Crossref 单条公开书目端点，核对返回 DOI，并只用 `resource.primary.URL` 定位规范的 Oxford 文章落地页。随后仍须由 Oxford 自身元数据同时确认 DOI、题名和文章 ID。此步骤不授权全文、不使用 Crossref 的全文链接，也不扩大出版商域名白名单。公开元数据不可读或身份不符会明确停止；普通官网全文检索中的有限候选未匹配，不代表出版商零命中。主题检索仍走 Oxford 官方搜索页。

持久 Research Chrome 的下载证据可报告为 `BROWSER_DIRECTED_DOWNLOAD`：必须有匹配目标的已完成浏览器下载事件，并通过来源、文件和目标身份核验。该方法与响应正文捕获、人工下载 handoff 分别记载，不能互相伪造。ScienceDirect 同一次官方 PDF 点击可监听下载事件及可信同身份 PDF 响应；不会在超时后再点一次或补发 GET。首次收到的无效字节保留用于离线诊断。

Springer 的公开文章与已绑定的机构路径都使用已经核实的官方 PDF 按钮，不再用单独的浏览器上下文 HTTP 请求替代页面操作。公开路径在点击前核对完整 DOI、HTTPS 和精确来源主机，收到文件后使用现有本地文章身份校验，参考文献中引用的 DOI 不能代替本篇 DOI。

**Oxford 入口（2026-11-30 实测）**：湖南师大图书馆的数据库导航（超星 wisdom.chaoxing.com）改成脚本渲染后，Harness 读到的 HTML 里没有 Oxford 条目，运行会以 `SOURCE_LAYOUT_CHANGED`（"JavaScript-rendered resource list exposed no verifiable OxfordAcademic entry"）停下。这是设计好的停机，正规做法是由使用者把入口配置为 Oxford 官网，之后仍走同样的目标身份锁和出版商身份锁：

```powershell
[Environment]::SetEnvironmentVariable('HUNNU_OXFORD_ROUTE_URL', 'https://academic.oup.com/journals', 'User')   # 新开的终端生效
```

当天用这个入口按 `--title` 下到了 Clarke & Polselli（2026）和 Chernozhukov 等（2018）两篇 *The Econometrics Journal* 正式版；同一会话里连续请求后 Oxford 弹出人机验证，退出码 2，按规则交给用户。按 `--doi` 请求时仍可能在 Crossref 一步失败，标题请求更稳。

**知网残留检索页（2026-11-30 修复）**：知网的目标页身份锁按“去掉查询参数的网址＋标题”认页面，专用 Research Chrome 里残留的检索结果页（以前的运行或手动检索留下的）和本次检索页看起来完全一样，运行会以 `TargetPageIdentity=uncertain` 停下（9-27、11-27、11-30 都遇到过）。失败运行留下的知网详情页也一样：浏览器重启时“恢复上次会话”会把它们带回来，下一次打开同一篇就出现两个同名详情页。现在接管持久 Research Chrome 时，会关掉本次驱动页以外的知网检索结果页和文章详情页（`/kns8s/defaultresult`、`/kns8s/search`、`/kns8/defaultresult`、`/kns/brief`、`/kcms2/article/abstract`、`/kcms/detail`）；知网期刊导航等其他页面、其他站点、Cookie 和登录都不动。所以别在专用浏览器里手动读知网文章，读到一半的页面会在下一次运行时被关掉。注意不要手动把专用浏览器的标签页全部关掉：最后一个标签页关闭时 Chrome 会整个退出，下一次运行只能重新启动它。

**知网标题角标（2026-11-30 修复）**：知网新版文章页会在一级标题里附带角标，例如 `<span id="corr-video" class="type">附视频</span>`；检索结果行和标签页标题里都没有这个角标，身份锁因此报 `Target title mismatch`，运行停在 `PARTIAL_SUCCESS`（找到但没下）。11-30 王茹婷等（2022，《管理世界》）就是这样被拒的。现在文章页解析器不把标题里 `class="type"` 的角标文字计入题名，其余字符仍须逐字一致。检索结果里题名的半角“?”与请求里的全角“？”会被规范化成同一个字符，不用改写请求题名。

Oxford 人工下载接续需要明确的绝对保存目录：`acquire --source oxfordacademic ... --manual-watch-directory <目录>`，或同义环境变量 `HUNNU_HARNESS_MANUAL_DOWNLOAD_WATCH_DIRECTORY`。可指定 Output 内的约定目录，也可明确指定专用浏览器的实际下载目录；用户应把文件保存到该处。受控 staging 和所有运行证据始终在 Output Root 内。此参数不修改 Chrome 下载设置，不能把临时浏览器 capture 目录当作默认下载目录。

当运行返回 `ACTION_REQUIRED_USER_DOWNLOAD` 时，先检查 `ManualDownloadHandoffPersisted=true`、`StatePath` 和 `StateSHA256`。只有已有真实下载前快照和凭证，才让用户把 PDF 保存到约定目录一次，然后执行纯本地恢复：

```powershell
.venv\Scripts\hunnu-harness.exe manual-download-resume --state <StatePath> --sha256 <StateSHA256> --json
```

恢复只检测单个新文件、复制并校验原件、核对题名与 DOI，再经原有清单、哈希、入库和分类流程；不启动浏览器、不访问出版商、不重点击 PDF。超时、多个候选、坏文件或身份冲突会明确停止。未完成的人工下载条目会阻止批次再次取件；本地入库完成后，再运行原 `acquire-batch`，由文献库去重跳过该项。没有持久凭证或文件在快照前已下载时，不能重建、伪造旧快照，应走明确单文件 `library-stage` 和 `library-import` 的独立身份校验流程。

**受限检索（只找学术期刊、只找指定刊物、只找指定年份；目前仅 CNKI，规则 39）。** 在请求 JSON 里加可选字段：`ResourceType`（只接受 `JournalArticle`，其他值直接判为无效请求）、`SourceJournals`（最多 8 个刊名，给了刊名即视为 `JournalArticle`）、`YearStart`/`YearEnd`（也可写 `YearFrom`/`YearTo`，两种写法数值不一致则拒绝）。受限请求里的年份对每条结果强制生效，不再只是筛选时扣分：

```powershell
.venv\Scripts\hunnu-harness.exe acquire --source cnki --request-json restricted.json --json
```

```json
{
  "OriginalResearchRequest": "2019-2026年《示例学刊》《样本评论》中的示例议题研究（写法样本）",
  "SourceJournals": ["示例学刊", "样本评论"],
  "YearStart": 2019,
  "YearEnd": 2026,
  "KeywordsCN": ["示例议题", "示例概念"],
  "MaxSearchResults": 20,
  "MaxResultsPerSource": 20,
  "MaxDownloads": 0,
  "MaxDownloadsPerRun": 0
}
```

CNKI 的一框式检索一次只检一个字段，所以指定刊名时按「文献来源」逐刊检索（每刊一次，照常经检索限速台账排队），主题词交给筛选打分，不塞进检索式；只给 `ResourceType` 时按「主题」检索。每次检索都带 `crossids=YSTT4HG0`（只检学术期刊），并且只读第一页结果。结果返回前，页面自己的 `briefRequest` 必须写明 CNKI 确实只检了学术期刊、执行的正是这条检索式，每条结果的「数据库」栏也必须是「期刊」；做不到就以 `CNKI_RESTRICTION_UNCONFIRMED` / `CNKI_RESTRICTION_NOT_APPLIED` 结束这一条，不把该页任何结果当作受限结果返回，本次运行也不再发出后续检索。其他刊物、年份范围外的条目会被丢弃并计数。`acquire` 输出里的 `SearchRestrictionOutcome`、run 目录下 `SEARCH_QUERY_LOG.csv` 的 `RestrictionOutcome` 与 `audit\LITERATURE_EVENTS.jsonl` 逐条记录确认依据、保留与丢弃数量和本页覆盖的年份。CNKI 默认按发表时间倒序，第一页够不到的年份会返回 0 条并在备注里说明——这不能当作「该刊没有这类文章」的证据。受限请求不能与 `ExactTitles`、`DOIs`、`Authors` 同用；其他来源遇到受限请求在启动浏览器前就拒绝（`UNSUPPORTED_CAPABILITY`，退出码 1）。

**只读列表（`ListingOnly`）。** 只想先拉一份候选清单时，在受限请求里加 `"ListingOnly": true`，并把 `MaxDownloads` 设为 0（不满足就判为无效请求）。每条已确认的结果行按页面所写原样保留——题名、刊名、年份、作者——不再逐条打开文章：不做精确题名重锁检索，不开详情页，不查全文权限。一次 15 条的期刊检索由约 30 次页面访问降到 1 次。这些记录没有经过身份锁，永远不会成为下载候选；选中的文章之后按精确题名下载（`acquire --title` 或 `acquire-batch` 的条目），那一步照常打开、锁定、核对。`acquire` 输出的 `SearchRestriction` 里会写 `"ListingOnly": true`，检索日志的 `ResultsInspected` 为 0。

**请求 JSON 的字段名（2026-11-25）。** `acquire --request-json` 读的是文献请求格式，检索词只从 `KeywordsCN`、`KeywordsEN`、`ExactTitles`、`DOIs`、`Authors`、`SourceJournals`、`ResearchQuestion` 生成。`Query` 是 `agent-route` 的字段：请求里只有 `Query` 时，以前会静默返回 `NO_RESULTS`，浏览器停在原页面，看起来像"知网查无结果"；现在会在启动浏览器前报 `INVALID_REQUEST`，并说明该用哪个字段。`NO_RESULTS` 的报告还会带上 `Errors`，用来区分"没生成检索式"和"检索了但没命中"。

**没有扩展名的下载（2026-11-25）。** 知网有时把文件名给成光秃秃的 `pdf`。以前文件落成 `staging\pdf`，校验要求声明为 PDF 的文件必须以 `.pdf` 结尾，于是报 `DOWNLOAD_FAILED`、原因 `unknown`，其实文件是对的。现在本地执行器在落盘后检查：文件名没有扩展名时，只有文件头证明了格式（`%PDF-`，或 CAJ 的 `CAJ`/`HNLC`/`KDH`），才补上请求的扩展名；文件头对不上就保留原名，照样被校验拒收。扩展名不符时，报错会写明是扩展名问题。

**待查：知网页面身份锁时有时无地停下（2026-11-25）。** 同一天、同一台机器上，`acquire --source cnki` 时成时败，失败时报 `SOURCE_LAYOUT_CHANGED`。检索日志写的是 `TargetPageIdentity=uncertain; CNKI automation stopped before any business action`，从发出检索到停下约 2 秒，最终页面是正常的"检索-中国知网"。
- 同一条受限检索，前两次失败、隔几分钟后第三次成功；
- 一篇论文按题名下载，连续三次失败，其中一次先 `browser-stop`，确认没有 Chrome 进程后再试，仍然失败。
- 身份锁要求当前知网页面能凭稳定网址加标题唯一锁定（`cnki_challenge.py`），这是有意的保护，**不应为让报错消失而放松**。
- 待查的方向：自启浏览器是否恢复了上次会话里同一网址的检索页（造成重复页面）；结果页加载完成之前是否就做了身份判断。
- 查清之前的做法：失败后隔几分钟再试，或在 Research Chrome 里手动关掉多余的知网标签页，不要连续重试同一篇。

**批量队列（`acquire-batch`，规则 75）。** 多篇论文写进一个队列文件，由一个进程一篇接一篇地跑完，每篇走的都是上面 `acquire` 的同一条路径（限速、写前记账、身份锁、校验、SHA-256、manifest、归档、分类都不变）：

```powershell
.venv\Scripts\hunnu-harness.exe browser-start                                   # 批量只附着已运行的 Research Chrome，绝不自启
.venv\Scripts\hunnu-harness.exe acquire-batch --queue queue.json --dry-run      # 先规划：校验队列、跳过库里已有的、看额度
.venv\Scripts\hunnu-harness.exe acquire-batch --queue queue.json                # 真跑；停下后原样再跑一次即续跑
```

队列文件格式：`{"BatchName": "Example_Batch_01", "Items": [{"Source": "cnki", "Title": "..."}, {"Source": "springerlink", "DOI": "10.1007/..."}]}`，每项只给 `Title` 或 `DOI` 之一，可选 `ItemID`、`Note`。一个队列最多 25 篇（规则 62）；待下载超过 10 篇须在用户确认后加 `--confirm-budget`（规则 41）。遇到第一个人工闸门、出版商拒绝、当日总额用尽或环境失败，整队停下（退出码与单篇 `acquire` 相同）；连续 3 篇到了出版商却没拿到文件也停（退出码 1）。状态记在 `Output Root\runs\AcquireBatch\<BatchName>\BATCH_STATE.jsonl`，每篇的运行证据在同目录 `items\` 下；重跑时已有最终结果的条目（包括下载失败的，规则 71）一律跳过，被闸门挡住的那篇最先跑。批量从不传 `--allow-refetch`。

**同一时间只允许一个采集进程。** 任何驱动 Research Chrome 的运行（`acquire`、批量队列、脚本里交给路由器的 `PlaywrightBrowser`）从浏览器启动到关闭都持有 `Output Root\audit\research_chrome.lock`，第二个进程会被拒绝（退出码 5）。原因：并行运行会共用同一个标签页、整个浏览器共用的下载目录，以及全局的限速台账。实测表明慢在 agent 每篇之间的来回（2026-09-23：63 分钟里 harness 只跑了约 9 分钟），不在单篇本身；已接近限速上限的脚本批量（2026-09-22：每篇中位数 104 秒）再加并发也快不了。并行的 agent 应该用在下载之后：读本地全文、抽证据、筛摘要。

**多来源预检。** 显式无人值守的多来源请求先动态扫查全部计划来源、批量汇总人工认证闸门，并要求每个来源完成一次本会话授权下载、文件验证与目标身份锁定后，才签发 `UnattendedRunClearance=true`。

**Agent 接入。** `agent-route` 为 agent 提供稳定的结构化请求路由与无网络 dry-run，详见 [AGENT_INTEGRATION.md](AGENT_INTEGRATION.md)。live 执行必须经 `AdapterExecutionBroker`，不能用裸 MCP 浏览器操作替代适配器。

## Global Paper Library 与外部导入

在 run 归档、目标身份锁定、文件验证和 SHA-256 之后，全文以 PaperID 纳入 `Output Root\library\`。JSONL 是 catalog 的唯一事实来源，CSV 是人工查看投影；同一作品的不同 SHA-256 作为不同文件版本保留，绝不覆盖主版本。入库后自动做主题分类，拿不准的进入人工确认（`library-confirm-topics`），并记录是自动还是人工决定的。

外部工具只能用 `library-stage` 显式 COPY 单个候选到 staging，再用 `library-import` 提交 claimed metadata；Harness 会先用本地 PDF 首页内容独立核验 DOI / 标题，无法验证或存在冲突时进入 review。Harness 不提供全盘扫描、MOVE、DELETE、联网身份补全或静默覆盖入口。正式契约见 [GLOBAL_PAPER_LIBRARY.md](GLOBAL_PAPER_LIBRARY.md)，分类细节见 [POST_ACQUISITION_CLASSIFICATION.md](POST_ACQUISITION_CLASSIFICATION.md)。

## OfficialWeb 公开证据

`OfficialWeb` 只处理公开、无需登录的期刊、主办方、出版社、投稿系统公开页、征稿 / 投稿须知、栏目、公告与正式访谈页面。它不是通用爬虫，也不使用 `requests`、临时 Playwright 脚本或 `curl` 绕过 Harness；它不下载论文，也不替代 CNKI / 出版社适配器。路径是 `OfficialWebExecutionBroker -> PublicOfficialWebAdapter -> BrowserCommandPort`。

结构化请求必须给出显式证据 URL 和任务级域名 allowlist；跳出 allowlist、登录、CAPTCHA、安全挑战、付费墙或非 HTML 内容均 fail closed。`OfficialDomainClaims` 用配置的官方域名及主办 / 出版关系把结果分为 `OFFICIAL_CONFIRMED`、`OFFICIAL_PROBABLE` 或 `UNVERIFIED`；标题本身从不构成官方性证明。候选 URL 发现与证据抓取是两个阶段，只有重新通过 allowlist、最终跳转域名和官方性检查的页面才能进入证据。

```json
{
  "TaskType": "official_web",
  "Query": "查找期刊投稿须知",
  "URLs": ["https://journal.example.edu/submission"],
  "AllowedDomains": ["journal.example.edu", "sponsor.example.edu"],
  "OfficialDomainClaims": [
    {
      "Domain": "journal.example.edu",
      "SourceType": "JournalOfficialWebsite",
      "Relationship": "configured journal-owned domain"
    }
  ]
}
```

## 分批预算（Bounded Multi-Batch）

`MaxDownloads` / `MaxDownloadsPerRun` 限制单批最多 25。较大的目标必须显式声明总预算，由 `BoundedBatchPlanner` 拆批；`BoundedBatchCoordinator` 拒绝批次或累计结果超预算，并将每批重试限制在 `MaxRetries + 1` 次。只有带明确已提交下载数的 `RetryableBatchError` 才会自动重试；未知异常立即停止该批，避免无法核算的重复下载。

```json
{
  "TaskType": "literature_search",
  "Query": "bounded candidate pool",
  "PreferredSources": ["CNKI"],
  "MaxCandidates": 80,
  "MaxDownloads": 25,
  "TotalCandidateBudget": 80,
  "TotalDownloadBudget": 36,
  "PerBatchDownloadBudget": 25,
  "MaxRetries": 1
}
```

该请求只生成两个下载预算为 `18 + 18` 的批次计划，并进入既有 planning / budget gate；不会自动下载 36 篇。

## 测试

```powershell
.venv\Scripts\python.exe -m pytest -q
```

必须经由 pytest 运行（不要用 `python -m unittest discover`）：`tests/conftest.py` 的 autouse fixture 把真实的下载台账和检索限速台账重定向到护栏目录，并在每个测试前后快照比对；unittest 不会加载它，直接跑就可能污染真实台账。没有真实文献库的机器上，约 100 项语料相关测试会主动跳过，这是正常的。

## 尚未实现

- 已打开的日常 Chrome 标签页自动接管尚未作为默认路径启用；优先使用专用 profile。Chrome Extension / CDP 接管需要单独验证和人工完成扩展操作（见 [CHROME_EXTENSION_MODE.md](CHROME_EXTENSION_MODE.md)）。
- CNRDS 的 `data-acquire` 覆盖学校账号订阅的 29 个基础库，但只做整表下载；按代码、字段或期间筛选的选择器尚未做端到端验证，请求会以 `CNRDS_SUBSET_UNSUPPORTED` 拒绝。特色库需要用户本人注册的个人账号。
- 万方等尚未实现的来源不能静默退回临时浏览器流程；需先报告缺失能力并获得用户授权后才可扩展。
  - RESSET 已实现：`data-acquire --database RESSET`。从图书馆链接进入即以机构账户登录，下载前的验证码由人输入。
  - EPS 已实现：`data-acquire --database EPS`，一次一个查询，“确认提交”由人点。只接指标、地区、时间三种维度；预估 5 万行以上的请求拒绝，平台会把它们排队，Harness 尚不接排队任务。
  - 入口见 [INSTITUTIONAL_DATA_ACCESS.md](INSTITUTIONAL_DATA_ACCESS.md)。
- agent 文献 live execution 的 Python `BrowserTransport` → Codex Playwright MCP bridge 尚未实现。
- FDM 接管下载的兼容性尚未启用；建议专用 profile 使用浏览器原生下载，以便 Harness 可靠识别下载链路。

## 版本控制

代码、配置模板和文档可以进入 Git；学校下载数据、PDF、表格、日志私密内容和浏览器状态已加入 `.gitignore`，不得提交。
