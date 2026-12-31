# 更新日志

本项目的所有重要变更都将记录在此文件中。

简体中文 | [English](CHANGELOG.md)

## [0.4.8] - 2026-12-31

### 缺陷修复

- 源码模式现在可以用官方客户端配置完成检出构建而不需要 Apple 签名证书，从源码启动 dsh 时不再卡在 Computer Use helper 步骤。

## [0.4.7] - 2026-11-20

### 缺陷修复

- 未安装 dsh 时面板不再显示「✓ dsh is up to date」，改为「ℹ dsh is not installed yet」，Start 会正常触发安装；在 macOS / Linux 上，设置里来自其它机器的 `dsh.pkgPath` 不再被误判为可达目录。
- 只有选择自定义目录时才会把安装位置写入 `dsh.pkgPath` / `dsh.srcPath`；选择默认位置则保持为空，自管位置跟随本机。设置里记录的位置在本机不存在时会被忽略，并在下次 Start 时清除，不再每次启动都重复告警。

## [0.4.6] - 2026-11-18

- **DeepSeek API Status** 卡片改为左右两列：左侧 API 以胶囊排列，右侧单列显示 `Last checked` 标签与时间（分两行），中间用竖线分隔；整卡只显示一个检查时间，不再在每个模型行重复。
- 账户余额保持单行显示，长余额或错误信息不再逐字换行。
- 无其他用户可感知的变化：仅内部工具链与 lint 调整。

## [0.4.5] - 2026-11-14

- **DeepSeek API Status** 卡片重新纳入官方**聊天服务**监控：`DeepSeek Chat` 行显示其状态与最后读取时间，相关告警与模型告警一并列出；点击该行用当前浏览器设置打开 chat.deepseek.com。聊天分区下的上传与搜索服务仍不在卡片内。

## [0.4.4] - 2026-11-14

- **DeepSeek API Status** 卡片现在只监控模型 API：移除 search / fetch（其他 API）与 chat-service 分区（含 `Open chat` 入口），告警只显示影响模型 API 的条目；每个模型独立一行，并显示该状态最后一次读取时间。
- launcher 托管的实例运行中禁用删除按钮，与编辑按钮一致；探测接管的只读实例仍可在进程运行时删除。

## [0.4.3] - 2026-11-05

- 修复：探测接管的只读实例，即使对应的 dsh 进程正在运行，也可以直接从面板删除；删除只移除 launcher 的记录，不会停止或影响该 dsh 进程（此前会要求先停止，但 launcher 并不管理它）。

## [0.4.2] - 2026-11-05

- **适配 dsh 0.2.2**：source 模式固定到最新官方 release tag（fresh clone 自动 checkout；托管的旧 checkout 在无实例运行时自动切 tag），更新检查改为 HEAD 是否正好在 tag 上、版本显示不再带 -N-gsha。
- dsh 0.2.2 起启动前校验 **Node >= 24.9**，过旧时提示升级并停止启动（更早版本线仍允许 Node 22）；README 环境要求已同步为 24.9+。

## [0.4.1] - 2026-11-03

- **DeepSeek API Status** 区在面板打开时默认展开；仍可用区标题折叠。
- 其余无用户可感知的变化：探测实例功能的内部重构。进程列表与 dsh 命令行识别收敛到共享模块；探测实例的启动 token 与 package/版本改为一次进程扫描解析；只读状态从运行状态机中抽出。行为与配置均不变。

## [0.4.0] - 2026-11-03

- **探测实例**：`+` 菜单与 `Detect Running dsh` 命令会在用户点击时扫描一次本机非 launcher 启动的 dsh Web 服务（systemd、docker 或手动启动的安装）。选中的服务会成为只读实例：launcher 只观察并在新标签页打开其 Web UI，不会启动、停止、重启或更新它。启动 token 自动从进程读取（systemd journal、docker logs 或被重定向的日志文件），无需任何配置；读不到时实例仍显示运行状态并说明原因。探测实例可改名、可删除，面板会显示它自己的 package 路径与 dsh 版本。在 Remote-SSH 窗口中，Web UI 通过 VS Code 端口转发打开，标签页访问的是远端主机而不是本机。**Copy takeover info** 会先打开一段不含 token 的信息卡 Markdown 预览（并同时复制），交给 agent 把实例转成 launcher 托管。
- dsh 与 VS Code 扩展宿主分离：重载或关闭窗口不再带走正在运行的 dsh 服务；需要停止时用面板或命令面板的 Stop。
- 新增 `dsh.packageImportMethod` 设置（默认 `copy`）：pnpm 以独立复制方式而非硬链接安装 dsh 文件。在有安全软件过滤文件访问的机器上，硬链接文件打开可能明显更慢，从而拖慢每次 Stop→Start；copy 布局避免这种每次打开的开销，代价是多占一点磁盘。改设置会在下一次 Start 时生效：同一版本会在原目录重装为新方式（终端跑完前不要关闭；有其他实例在运行时跳过）；失败时删除安装目录后重新 Start 即可干净恢复。**Reinstall dsh (apply install method)** 命令可立即强制重装。**从 0.3.x 升级的用户会在第一次 Start 时遇到这次一次性转换**（旧安装是硬链接、新默认是 copy）：这是正常现象，可能需要一点时间，请在终端任务结束前不要关闭，完成后会照常启动。

## [0.3.7] - 2026-11-03

- pkg 模式 Start 变快：直接运行已安装的 dsh CLI，不再经 `pnpm exec` 转发；已安装情况下的启动也不再探测 pnpm 或执行 `pnpm --version`。实测去掉的包装层每次启动约 1.8–2.3 秒，完整启动最多约 7 秒。
- 首次就绪探测改为立即执行，已经能应答的服务器不再多等一个轮询间隔（每次启动最多省 0.5 秒）。
- source 模式同一次启动不再重复执行 `git describe`。
- 每次 Start 会把各阶段耗时写入 launcher 日志（`start: preflight/prepare/profile/server spawned/settled`），可据此区分慢在扩展前置、profile 还是 dsh 自身。

## [0.3.6] - 2026-11-01

- DeepSeek 状态区改名 **DeepSeek API Status**；状态页链接移到标题行，改为紧接标题的小箭头图标，账户行不再保留。
- 卡片展开后新增官方 **chat-service** 分区：`chat-service`、`file-upload-service`、`search-service` 三个服务各自显示状态；chat-service 相关告警会出现在下面的告警行。
- 新增 **Open chat** 按钮（聊天图标），一键在当前浏览器设置下打开 `chat.deepseek.com`，免费聊天入口就在面板里。
- 开发依赖（minimatch、qs、glob）升级到修复版本；它们不进扩展产物，无用户可感知的变化。

## [0.3.5] - 2026-10-31

- 停止实例不再弹确认框。扩展重载后接管、或本窗口未跟踪的 DSH 服务器，改为按进程命令行识别后直接停止；这也修复了旧确认框「点了也停不下来」的情况。端口被无法识别为该实例 DSH 服务器的进程占用时不杀进程，只在面板与活动流里说明原因。
- Stop 点击立即有反馈：按钮与状态行马上显示 `Stopping…`，实例状态在进程识别之前就切到 stopping。
- 面板 Console 的启动输出只包含本次启动：即使关闭 `dsh.clearServerLogOnStart`，旧运行也不会再混进来。
- 周期性插件日志（model listing）从 Console 过滤，launch token 打码；完整原文仍在该实例的 `server.log`。

## [0.3.4] - 2026-10-27

- 面板 Console 与它的日志文件改为按实例隔离：每个 tab 只显示该实例的 launcher 活动与启动输出；每个实例有自己的 `logs/instances/<id>/client.log` 与 `server.log`，Clear 只清当前实例。与实例无关的扩展级事件（安装、更新、检测、窗口活动）仍写共享的 `logs/client.log`。
- 每个 VS Code 窗口保持自己的活动实例：在其他窗口切换活动实例不再改变本窗口的 tab；`dsh.activeInstance` 只作为新开窗口的初始值。
- 对「接管来的服务」或「端口被 launcher 未启动的进程占用」的实例执行 Stop 时，现在会先确认再结束该进程；此前可能静默杀掉端口占用者。
- 更新与安装失败不再被静默吞掉：会进活动流并弹出错误提示；终端步骤卡住超过 15 分钟会报告失败，不再把启动/更新锁占满整个会话。
- 状态栏菜单列出全部实例（名称、端口、状态、home）并提供单实例动作 Open / Start / Restart / Stop / Make Active；新增 `dsh.instance.start`、`dsh.instance.stop`、`dsh.instance.restart` 命令，`dsh.instance.open` 支持实例 id。
- 意外退出会报告退出码与日志路径；启动异常不再让面板永久停在 Starting。
- 面板刷新失败不再谎报 Stopped 或禁用 Start：保留上次已知实例并显示未知状态；刷新已合并为单飞，慢探测不再叠加。
- Windows 上带尾部分隔符或首尾空白的源码检出路径现在能被正确识别。
- 活动流与 launcher 日志有界（单行长度、行数、文件大小）；实例品牌 bundle 改为原子写入，且不会覆盖不属于自己的文件。

## [0.3.3] - 2026-10-26

- 面板 Console 只显示每次启动过程的输出。运行中的 dsh 不会再把它周期性的插件日志（模型列表之类）一直灌进 Console；完整日志仍在实例的 `server.log` 里，面板可点击打开。
- `dsh.pkgPath`、`dsh.srcPath`、`dsh.nodePath`、`dsh.runMode`、`dsh.port` 改为机器本地设置，不再跨机同步。若 `dsh.pkgPath` 里留着别的机器同步来的路径、而它的盘符在本机不存在，launcher 会忽略它并改用自管位置。

## [0.3.2] - 2026-10-26

- 修复首次运行卡死：刚安装或更新扩展、窗口还没重载时，VS Code 尚未注册扩展的设置，写入会失败。现在 `Default` 实例照常可用，面板会提示「重载窗口后即可保存」，而不是显示空实例列表、再用 "already used" 挡住创建。
- Start 兼容 pnpm 12：它的 npm 包改为原生 `pnpm.exe`，Windows 上 pnpm 的 shim 因此指向可执行文件而不是 Node 脚本。launcher 现在直接运行它，并且也接受 `%~dp0`、无引号、带相对路径的 shim 写法。pnpm 真的无法启动时会说明具体原因并建议重装 pnpm，不再误报成 registry/网络故障。

## [0.3.1] - 2026-10-26

- 启动状态提示不再带 Web UI 后缀。

## [0.3.0] - 2026-10-25

- launcher 现在可以管理多个 DSH 实例。每个实例有自己的 DSH home 和 profile，Web UI 端口由 launcher 分配（`Default` 保持 3080）。tab 可启动/停止/打开实例，也可新建、编辑或删除；删除实例不会删除 DSH 数据。原有单实例设置会迁移成 `Default` 实例。
- 新增 `dsh.instanceBrand`（默认开启）：在 DSH Web UI 的 DeepSeek Harness 官方 wordmark 下方显示实例名，跟随当前 DSH 语言。launcher 会在每个实例 profile 里维护一个很小的本地 client bundle，不需要手动装插件。
- 全新安装可以从空的 `~/.dsh` 开始：第一次 Start 会先初始化目标 profile 再启动实例。
- 面板做了一次纯视觉整理：分区带边框、Settings 无边框、DeepSeek 区默认收起，并统一了 DSH Launcher Panel 命名。

## [0.2.17] - 2026-10-22

- 无用户可感知的变化：本版只升级了一个不进扩展产物的开发期依赖，以清除 Dependabot 告警。

## [0.2.16] - 2026-10-21

- 「DeepSeek API 状态」卡里的每个 API 服务现在都能看出是什么：官方新增的搜索、抓取 API 服务分别显示 `search` / `fetch`（此前是两行一模一样的 `api`），模型服务也统一成同一写法（如 `deepseek-v4-pro`、`deepseek-v4.1-flash`）。
- 状态栏鲸鱼图标的快捷菜单顶部新增一行当前运行信息——状态、运行模式、dsh 版本，服务运行时还附 Web 地址。

## [0.2.15] - 2026-10-02

- 无用户可感知的变化：本版只升级了不进扩展产物的开发期依赖，用于清掉 Dependabot 告警。

## [0.2.14] - 2026-09-30

- pkg 模式的「Start」恢复可用：面板把 `pnpm` 解析成了**裸名字**并直接 spawn，而 Windows 上跑不起来——Node 的 `spawn` 不展开 `PATHEXT`，只认真正的 `.exe`。于是 Start 瞬间失败，只留一句「no process id was reported」且 server log 是空的。现在 `pnpm` 会被解析成**可启动的路径**：有真 `.exe` 就用它，否则把 `.cmd` shim 解成它所包装的 Node 入口。
- pkg 模式的「检查更新」又能读到 registry 的结果了——它此前是同一个裸名字问题，永远返回失败。
- 加载覆盖层只剩一个转圈：下面那句「Loading…」去掉了（文案保留为可访问名称，读屏器仍会念）。
- 转圈改成中性灰，不再是蓝色（对齐 dsh 自己的 `StateDot` 配色）。

## [0.2.13] - 2026-09-27

- 源码模式的「检查更新」不再下载任何东西——只列发布 tag 并比对 commit，所以检出落后多少都很快。
- 更新检查与源码模式更新会说清自己在做什么：失败时给出原因，不再只显示一句「Update check failed」；GitHub 或 npm 源响应慢不再被算作超时；拉取发布 tag 前先给出提示。
- git 因「还指着一个你已经关掉的本机代理」而失败时，面板会点出这个失效的代理，而不是给一句笼统的网络错误。
- 启动更可靠：更新进行中「Start」保持置灰；启动不再经过命令行解释器，所以路径带空格也能用、`dsh.nodePath` 只会被当作路径；日志目录建不出来时会报出原因，不再让面板停在「Starting…」。
- 更新不再覆盖不是本扩展写的 `package.json`——把 `dsh.pkgPath` 指向你自己的项目时，不会丢掉那个项目的脚本与依赖。
- 停止服务时若个别进程已自行退出，活动日志不再显示问号与方块。
- 面板不再被一次动作失败拖住：此前某个命令抛错会让面板停在旧数据，还可能让「检查更新」在本次会话里一直置灰；现在会记一条活动流并照常刷新。
- 转圈不再停不下来：一行「检查中」/「加载中」若在收尾前抛错，此前那个 spinner 会一直转到重新加载 VS Code。
- 中国法定节假日全天按低谷计费，跟上官方的规则调整（此前只认周末，节日落在工作日时会被显示成高峰）。已内置 2026 年。

## [0.2.12] - 2026-09-13

- Dashboard 上的运行模式切换（pkg / src）从两个圆形图标钮改成普通药丸按钮，选中项以主色实心显示，与界面里其它按钮一致。
- dsh 版本号的写法在面板各处统一为 `v<版本号>`：源码模式下运行版本行不再带 `dsh-` 前缀（如显示 `v0.1.2-rc.1` 或 `v0.1.2-rc.1-99-g76fda72`，与 pkg 模式一致），Update 按钮与活动日志同样写作 `v<版本号>`。

## [0.2.11] - 2026-09-12

- 无用户可感知的变化：本版只更新了构建期依赖，扩展的行为与 0.2.10 完全一致。

## [0.2.10] - 2026-09-10

- Dashboard 的加载动画改为 dsh 官方的点阵样式：启动/安装/停止中的状态点、控制台里进行中的标记、以及打开面板时的加载状态。
- Check updates / Update 现在能识别同版本 rc 之后发布的正式版（如 0.1.5-rc.1 之后的 0.1.5），不再误报"已是最新"。
- 服务器在打开端口前退出且没有任何输出时，控制台会说明所配 Node 无法运行 dsh 的 CLI（Node 24.0/24.1 —— dsh 需要 Node 22.18+ 或 24.2+）以及该怎么办。
- 源码模式在 macOS/Linux 上需要 C 工具链（当前 dsh 的构建会编译原生组件）；README 环境章节已注明。
- README 不再声明 dsh 的极简模式在 Windows 下不可用——当前 dsh 已支持。

## [0.2.9] - 2026-09-04

- dsh 重写凭据库后，DeepSeek API 状态卡片与余额查询不再失效：默认模型切走时 API key 也能被找到。

## [0.2.8] - 2026-09-04

- Start 不再覆盖外来的 package.json：`dsh.pkgPath` 指向自带 dsh 的你自己的项目时，launcher 不碰它的 manifest（只写自己创建的安装 manifest）。

## [0.2.7] - 2026-09-04

- pkg 模式「已安装的版本即启动的版本」：通道（`dsh.npmChannel`）只决定首次安装与 Update 按钮的目标版本，切换通道不再导致 Start 重装/降级，离线也能启动。
- Start 不再被后台重装卡住——那次重装可能因注册表问题失败，把本可运行的已装 dsh 挡在门外。

## [0.2.6] - 2026-09-03

- source 模式显示诚实版本号：面板改为显示 `git describe` 输出（如 `dsh-v0.1.2-rc.1` 或 `dsh-v0.1.2-rc.1-99-g76fda72`），不再显示只在发版切割时才变化的 manifest 版本号。
- source 模式更新改为钉住最新官方 `dsh-v…` release tag（直接从 git 解析、拉取单个 tag 后 detached 检出），不再 `git pull` master；更新检查按该 tag 与当前检出对比。
- source 模式通过 dsh 自带构建记录里的 commit 与 HEAD 对比检测「检出切过了上次构建」并提示重建——此前只有依赖（锁文件）变化才触发重建，切 tag 后可能带着旧 web 客户端产物运行。
- 配置项改名更明确：`dsh.mode` → `dsh.runMode`、`dsh.channel` → `dsh.npmChannel`、`dsh.path` → `dsh.srcPath`；旧键下已保存的值在扩展激活时自动迁移。
- `dsh.npmChannel` 新增 `alpha` 通道（可选 latest / next / alpha）；它是纯 npm 设置——source 模式忽略它，始终跟踪最新官方 release tag。
- 设置项在设置界面按相关性排序（显式 order 字段）。

## [0.2.5] - 2026-09-02

- 发布审计修复：有已跟踪进程时 Stop 不再强杀端口占用者（避免误杀无关程序）；首次安装中版本行不再闪占位符；状态刷新失败不再提前解锁检查按钮、也不会误显示「Install & Start」；并发忙碌操作各自清理自己的转圈。
- Browser 下拉支持键盘导航（方向键 / Home / End，Enter 选择）。
- 错误提示统一遮蔽用户路径（安装/克隆进度行保留全路径，便于确认落点）。

## [0.2.4] - 2026-09-02

- Dashboard 视觉风格适配 dsh 官方设计。

## [0.2.3] - 2026-09-01

- 新增 `dsh.autoOpenBrowser` 设置项（Settings UI，默认开）：关掉后 Start 不再自动打开浏览器标签页——保留现有标签页（官方页面重启后会显示重连提示）。Start 按钮的「New Tab」点击仍按 `dsh.browser` 打开。

## [0.2.2] - 2026-08-29

- 适配 dsh 0.1.2-alpha.1 的一次性 token 网页地址，同时兼容旧版：从服务端输出提取 token 并探测两种地址——运行中的 dsh 提供普通地址时优先使用，普通地址返回 401 时回退 token 地址（有效 token 以 303 签发 cookie 的重定向应答，探测到此即止、由浏览器完成）——此前面板会永远停在 Starting、浏览器打不开；token 只用于打开浏览器，绝不出现在状态栏或面板 URL。
- source 模式构建前执行 `pnpm run clean`（checkout 提供该脚本时）：git pull 升级到移除过包的版本后，残留的旧 `lib/` 不再以缺导出错误破坏构建；没有该脚本的旧 checkout 跳过此步，clean 失败只警告、不阻断构建。
- 更新检查失败如实报告为失败而非「已是最新」：registry 查询或 `git fetch` 无法执行时（如网络超时），面板控制台显示「Update check failed」，不再误报 dsh 已最新。

## [0.2.1] - 2026-08-26

- 状态栏只显示鲸鱼图标（无「DSH」文字），点击弹出快捷命令菜单：运行时 Open Web UI / Open Dashboard / Stop；启动或安装中 Open Dashboard / Stop；停止时 Start & Open Web UI / Open Dashboard；另有 Open Settings。
- 鲸鱼形象采用 Twemoji 喷水鲸（Twitter, Inc.，CC-BY 4.0——见 NOTICE），以单色剪影呈现、眼睛与腹带镂空：活动栏、状态栏图标字体与市场图标保持一致；视图标题为纯文字「DSH WebUI」。
- 启动 / 安装期间，鲸鱼上方喷水柱以 150ms 间隔在两帧动画间脉动（取代盲文圆点）。
- 修复：状态栏项文字不再只涂品牌蓝——蓝色状态栏主题下文字原本不可见。服务运行中改用自身蓝色背景 + 白色前景（主题色 `dsh.statusBar.runningBackground` / `dsh.statusBar.runningForeground`，可按主题覆盖），保证所有主题下对比度可读。

## [0.2.0] - 2026-08-23

- source 模式：新克隆的 checkout 自动完成初始化（`pnpm install` + 构建）——克隆后额外的「Setup now?」提示已移除（已有 checkout 初始化前仍会询问）。
- source 模式改用 dsh 官方 client profile 构建 Web UI，左上角与打包版 dsh 显示同样的 DeepSeek Harness 品牌，而非「DSH Local Build <commit>」；此改动前构建过的 checkout 自动重建一次。
- 托管目录（package/source/logs）默认改为 `<home>/.dsh-launcher-panel`（Windows 上 `%USERPROFILE%\.dsh-launcher-panel`），不再放平台数据目录（`%LOCALAPPDATA%` / Library/Application Support / XDG data home——企业策略可能禁止写入）；pkg 安装目录命名为 `package`，与 `source` checkout 对应。
- 首次安装选择安装位置时，即使选默认位置也写入 `dsh.pkgPath` / `dsh.path`——实际路径在设置中可见，且托管默认值将来变更时保持固定。
- DeepSeek 价格胶囊按更新后的峰谷规则显示：周末（北京时间）全天按谷时计费，自 2026-08-23 00:00（北京时间）生效。
- Stop 现在会终止进行中的初始化命令（clone / install / build）；启动过程中停止不再让后续启动死锁或短暂误报服务运行中。
- 新增命令 `DSH Launcher Panel: Stop`，可从命令面板停止服务。
- source 模式：所选安装位置已是 deepseek-harness checkout 时直接复用，不再尝试克隆；非空且非 checkout 的目录以明确报错拒绝。
- pkg 模式拒绝把 dsh 装进已有其它文件的目录——把 `dsh.pkgPath` 指向已有项目不再覆盖其 manifest。
- 面板现在区分 Installing（首次初始化）/ Starting / Stopping 状态，由显式的服务生命周期状态机驱动（内部 `starting`/`stopRequested` 标志已移除）。
- pkg 运行模式（默认）用 `pnpm install` 把 dsh 装进启动器托管目录，以 `pnpm exec dsh web` 运行，构建脚本非交互式批准（与 npm 默认一致）。弃用 npx：npm 的 peer 解析器会卡死在 dsh 的依赖图上。
- source 模式自动把 deepseek-harness 克隆到托管目录（`dsh.path` 可覆盖）并经 tsx 运行。
- 首次安装未配置位置时，用户可选默认或自定义目录（`dsh.pkgPath` / `dsh.path`）；选定位置后才显示安装路径。
- 面板顶部集中显示状态 + dsh 版本（含 Update 与 Check update 按钮）+ 安装位置（按模式标注 `package` 或 `source`）+ 数据（独立的 Requirements 卡片已移除）；node 与启动器版本在底部。
- dsh 尚未安装时，Start 按钮显示「Install & Start」。
- Update 跨模式统一：pkg 重装最新版，source 拉取 checkout。
- 日志文件改到托管 `logs` 目录，与 package/source 目录并列（此前在 %TEMP% 下）。
- 缺少 pnpm 时 Start 自动安装、不再询问；DeepSeek API Status 卡片显示不带尾部「api」的模型名。
- 修复：source 模式初始化计入「starting」；初始化期间的 Stop 生效；`--no-open` 按实际运行版本判定。
- 测试用 TypeScript（经 tsx 直接跑源码）。

## [0.1.5] - 2026-08-20

- dsh ≥ rc.8 支持 `--no-open`，面板的 `dsh.browser` 选择成为唯一打开方（rc.8 会自行打开系统浏览器）。
- 新增 `dsh.channel`（`latest` / `next`），npx 可跟随预发布渠道——rc.8 发布在 `next`；设为 `next` 即可经 npx 运行 rc.8。
- 更新检查的网络失败在控制台如实报告，不再静默显示「无更新」。

## [0.1.4] - 2026-08-19

- Dashboard：两个日志文件（启动器活动 + 服务输出）均以遮蔽后的可点击路径显示并带大小，Clear 按钮同时清空两者。
- Console 标题旁新增 `debug on/off` 胶囊（仅 source 模式），切换 `dsh.sourceDebug`（`NODE_DEBUG=module`）；模块加载噪声从控制台滤除、以周期计数显示，完整细节保留在服务日志。
- 新增 `dsh.clearServerLogOnStart`（默认开启），每次启动从干净的服务日志开始，不再跨次累积。
- Requirements 卡片只显示 Node 与 DSH（移除 npm 版本——它随 Node 附带）。
- DeepSeek API Status 卡片显示 Peak / Off-peak 计费胶囊（按 UTC 计算；tooltip 显示本地时间）。
- Start 等 Web 服务真正可以出页后再开浏览器，避免白页标签；就绪后报告耗时。
- 网络不可达时安装快速失败并给出明确提示；npx 使用 `--loglevel=http` 让下载过程流入控制台。
- 所有 spinner 统一为同一盲文点阵样式；活动条目结构化（busy 标志），不再字符串匹配图标字符。
- 日志文件改到 `%TEMP%\dsh-launcher-panel\`：`client.log`（启动器活动）与 `server.log`（服务输出），易锁的服务日志独立存放，面板显示路径更短。
- 面板标题改为「🐳DSH WebUI: Dashboard」。
- 修复：余额查询同时解析 flow 风格（`{ KEY: value }`）与 block 风格的 `.credentials.yaml`——模型设置重新保存后不再误报「no key」。
- 修复：Stop 现在可打断进行中的启动（此前启动期间被忽略）；Windows 上停止会杀掉整个进程树，服务无法自行重启。
- 新增单元测试套件（`npm test`，Node 内置 test runner），覆盖路径遮蔽、凭据解析与状态解析辅助函数。

## [0.1.3] - 2026-08-17

- 修复：余额查询现在从 dsh 读取 API key 的所有位置取值（环境变量、`.credentials.yaml`、`.env`），dsh 已配置时不再误报「no key」。
- 代码清理：删除死代码，开启更严格的编译选项。

## [0.1.2] - 2026-08-17

- 余额按钮：次要样式 + 即时反馈（置灰 + 「querying…」+ 结果写入控制台日志）。
- 移除未使用的 `dsh.host` 设置；扩展始终指向 127.0.0.1（dsh 的绑定地址）。
- 文档：补充面板截图，修正 source 运行与更新的描述。

## [0.1.1] - 2026-08-16

- 「Starting…」状态文案改为「Starting DeepSeek Harness Web UI…」。
- 移除 DSH Update 的弹窗通知；结果只显示在面板控制台。
- 优化扩展描述与搜索关键词。

## [0.1.0] - 2026-08-16

- 首个版本：从 VS Code 启动 DeepSeek Harness（dsh）并打开其 Web UI。
- Dashboard 面板：实时服务状态、控制台日志、DeepSeek API 状态与账户余额。
- npx / source 运行模式切换：重启运行中的服务前先询问，并与 dsh.mode / dsh.path 设置保持同步。
- dsh 检测支持 npx（npm）或本地 git clone（source），checkout 一键初始化。
- source checkout 支持 DSH Update（git pull）。
- Web UI 可选内置 / 外部浏览器。
- Windows 下隐藏控制台，避免 cmd 窗口闪烁。
