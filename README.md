# GitHub 收藏 · 核心 48

从 X 上介绍开源项目的帖子里精选出来的仓库（外加老板自己在 GitHub 上点选的），每个都写清了「为什么存、什么时候用」。
完整候选有 51 个，索引另存保管；这里只放核心，避免收藏夹变仓库清单。

整理：Anna · 2026-12-02

## 做界面

### [shadcn/ui](https://github.com/shadcn-ui/ui)
把组件源码直接拷进项目里改，现在 AI 写前端命中率最高的一套组件库。
**什么时候用**：做公司页面、官网、以后小程序同类项目时的组件标配。

### [Tailwind CSS](https://github.com/tailwindlabs/tailwindcss)
靠类名直接控布局、间距和响应式，AI 写样式最省心，是 shadcn/ui 的搭档。
**什么时候用**：跟 shadcn/ui 配套，任何前端项目的基础样式层。

## AI 编程与 Agent

### [gemini-cli](https://github.com/google-gemini/gemini-cli)
Google 官方开源的终端 AI 编程 Agent，个人用户登录 Google 账号即可用，不一定要配 API Key。
**什么时候用**：想在终端里让 AI 写代码、改项目、排查问题时，先试这个。

### [gemini-api-cli](https://github.com/google-gemini/gemini-api-cli)
是什么：Google 官方实验版（beta）Gemini API 命令行 `gemini-api`，Apache-2.0，一个无状态 Go 二进制（macOS/Linux/Windows）。给已有 Agent（反重力、Claude Code、Codex、Cursor 等）装 Gemini 能力：文本生成、多模态分析（PDF/媒体/YouTube）、生图/改图、视频、音乐、语音合成、转录、结构化决策、后台托管 Agent/Deep Research，自带技能安装、`--dry-run` 离线预览、`--help/--usage/--schema` 自描述。注意它不是交互式编程 Agent，与已弃用的 `@google/gemini-cli` 不是一回事；写进应用代码应走 GenAI SDK。
怎么用：装好二进制后 `gemini-api auth login` 或设 `GEMINI_API_KEY`，如 `gemini-api generate "..."`、`gemini-api image "..." --out ./assets/`、`gemini-api tts "..." --out welcome.wav`、`gemini-api analyze -i report.pdf "..."`、`gemini-api transcribe -i interview.mp4 --format srt`；`gemini-api install-skill --agent antigravity` 可把技能装进编程 Agent 让它自动调用。媒体/转录结果写本地文件、只回路径，不把 base64 塞进上下文。
注意什么：**默认模型和生图/生视频/音乐等媒体能力要付费 API key**，免费档有限（旧记：免费档只能跑 gemini-4-hydrogen，具体以官网当期为准），别拿免费 key 预期媒体全开；beta 阶段版本间可能有破坏性变更，自动化里锁版本。咱们已有 Gemini API 连接器，文本用途重复；真要装先核官方来源、审安装脚本，不要管道一键装。
**什么时候用**：想给台式机反重力/Codex 一站式加生图、配音、转录、深度研究，或把 Gemini key 升付费档后批量跑媒体任务时。老板 2026-12-12 首次点选收藏，2027-01-02 再次发来确认收藏（已在库中，不重复编号，未安装）。

### [Playwright](https://github.com/microsoft/playwright)
微软出品的浏览器自动化框架，能让 Agent 自己开真实浏览器跑页面、截图验收。
**什么时候用**：理解 Agent 如何操作浏览器、做网页自动化和页面验收时。

### [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)
给编程 Agent 用的本地视频剪辑技能包（42 个 ffmpeg 工具）：剪切、字幕、改比例、导各平台格式，全程本地、无 API Key。被两条不同的帖子重复推荐。
**什么时候用**：以后做公司宣传视频、口播成片时，让 Agent 直接剪。

### [Agent-Reach](https://github.com/Panniantong/Agent-Reach)
让 AI Agent 直接搜 X、Reddit、YouTube、小红书、B 站、V2EX 等平台热门内容的工具箱，拿回来的是整理好的结构化数据，不用自己写爬虫。
**什么时候用**：想让 Agent 帮你摸 X / 小红书上的热点、做选题调研时。注意它不覆盖抖音搜索；登录用的平台会复用浏览器登录，建议用小号。

### [Muse控制台](https://github.com/Lnta-Li/musekong-zhi-tai)
装在 Muse 空间里的 AI 团队工作群：你当 CEO，Muse 当总经理，Gemini、DeepSeek、豆包这些 AI 是群成员，群里下令、任务卡记账、成果原文呈现。
**什么时候用**：想让多个 AI 像一个团队一样分工干活、统一验收的时候。注意 2026-12-09 新建，只有 8 星，个人项目。

### [OpenMausBot](https://github.com/milind-soni/OpenMausBot)
开源版 Grok Bot：一个聊天软件，里面每个联系人都是一个真正的 AI Agent（背后跑 Claude 或 Codex），各有各的性格、模型、电脑和能接的 App，像聊天一样使唤它们干活；本地优先，数据存在本机，动真格之前会先弹卡片问你批不批准。
**什么时候用**：想自己搭一个 Grok Bot 那样的 Agent 团队、不用等官方邀请的时候。注意它要配 Claude / Codex 或 Grok Build 的登录才能跑，桌面版在 Mac、Windows、Ubuntu 上都有。

### [Scientific Agent Skills](https://github.com/K-Dense-AI/scientific-agent-skills)
把 AI Agent 变成「AI 科学家」的技能库：177 个技能加 100 多个科学数据库，6 万星，MIT 开源。生物、医学、药物发现占大半，跟咱们无关；数据分析与可视化、工程仿真、材料化学、科学写作与文献综述、研究方法这几类对能源咨询有用。
**什么时候用**：做数据分析、查文献、写报告需要专业流程时，挑这几类里的单个技能审过再装，不要全装。老板 2026-12-17 发来链接点选收藏（未安装）。

### [google/skills](https://github.com/google/skills)
Google 官方 Agent 技能库，2.66 万星，Apache 开源，几百个技能以 Google Cloud 企业运维为主（GKE、BigQuery、云安全），咱们用 Oracle+Cloudflare，大部分不需要。筛出 5 个可能有用的：Gemini API、Google Developer Knowledge（查官方开发文档）、Firebase Basics、Google Maps Platform（本地商家工具查地图地点）、Sign In With Google（网站谷歌登录）。
**什么时候用**：需要上面 5 个之一时，单独装那一个、审过代码再装，不要全装。老板 2026-12-23 点选收藏（未安装）。

### [pstack](https://github.com/cursor/plugins/tree/main/pstack)
是什么：Cursor 官方插件库 cursor/plugins 里的技能包，作者 poteto（曾在 Meta、Netflix、Cursor 工作，React 核心团队成员）。它不是单个工具，而是一套给 Cursor / Claude Code 的工程打法：核心入口 /poteto-mode 内置 22 种 playbook（调查、修 bug、性能、hillclimb 指标爬坡、运行时/轨迹取证、新功能、重构、原型、视觉对齐、写技能、评估、PR babysit、交付合并、自主长跑、多 PR 并行、接手旧会话、安全暂停、多阶段计划、工作区清理、开 PR 等），另有 /how、/why、/architect、/arena、/swarm、/interrogate、/tdd、/correct、/reflect、/unslop 等单项技能。主张少写代码、写高质量可验证代码，靠多模型分工（默认 Opus 干活、Fable/Gemini 评审等，具体以仓库说明为准）实现可信并行。
怎么用：Cursor 里 `/add-plugin pstack`；Claude Code 里先 `/plugin marketplace add cursor/plugins` 再 `/plugin install pstack@cursor-plugins`，命令带 pstack: 前缀。装好先跑 /setup-pstack 选推理预算和各角色模型，日常在任务前选 /poteto-mode 再描述任务，它会自动匹配 playbook、列待办并调用其他技能；不确定用哪个先问 /poteto-help。Claude Code 第三方市场默认不自动更新，需手动开启或更新。
注意什么：咱们主力不是 Cursor 编程，Anna/Luna 已有分工、证据验收、纠错沉淀等类似规矩，直接全装会重复且多模型调用成本高；部分步骤依赖 Cursor 专有功能（如 Bugbot、Automations），Claude Code 版会跳过。真要装先按规矩核官方来源、审代码和权限，不要照单全收它的模型配置。效果数据为作者自述，未独立核实。
**什么时候用**：研究有哪些值得借鉴的工程打法时翻它，重点看先复现再修、运行时证据验收、多模型对抗评审、纠错分级修复、长任务暂停/接手这几类；或以后真用 Cursor / Claude Code 做大项目时再考虑安装。老板 2027-01-02 点选收藏（未安装，先收藏后一起研究借鉴点）。

### [2026 GitHub 新库榜 15 项目（X 帖）](https://x.com/denziideng/status/2139134255200661627)
是什么：Denzii（@denziideng）2027-01-02 发布的 X 帖，盘点 2026 年 GitHub 新库榜 15 个项目，称合计 225 万星、第一名 51.8 万星，全是给 AI 打下手的工具。星数、排名、许可证分布（帖称 MIT 9 个、AGPL-3.0 3 个、Apache-2.0 2 个、1 个未标）均为作者说法，收藏时未逐一独立核实；帖中部分 GitHub 链接在 X 页面被截断显示，下表只写项目名、不补猜完整仓库地址，真要用时先按项目名核官方仓库。15 个项目为：1 rea（让 coding agent 逆向 App/游戏/网站，返回函数、模块、网络请求证据，走 MCP，可接 Hopper/Ghidra/IDA）；2 orca（用自己订阅跑 bot 舰队，Claude Code/Codex 在隔离 git worktree 并行，桌面/手机/远程续跑）；3 ponytail（让 AI 像最懒资深开发思考、少写代码的规则集）；4 claw-code（Rust 写的 Agent 自管理博物馆展品，全程无人工干预）；5 VoiceStudio（本地语音克隆，3 秒参考音频零样本合成，无账号无 key 可断网）；6 taste-skill（给 coding agent 注入审美规则，改善前端模板味）；7 paperclip（给 Agent 建组织架构、角色汇报链）；8 open-design（协作式 AI 设计工作台，按设计系统出原型）；9 OmniRoute（把几十家 AI 提供商免费额度聚合成 OpenAI 兼容接口，自动路由、额度感知、失败切换、prompt 压缩）；10 odysseus（自托管 AI 工作空间，本地模型后端，MIT）；11 dsh-Go（手机跑 DeepSeek Harness 的社区客户端，全平台）；12 headroom（在内容进 LLM 前压缩工具输出/日志/RAG/对话历史，号称省 60–95% token 且可逆）；13 Strata（让 125B 大模型在普通 PC 跑，GPU 热缓存+CPU 冷计算+SSD 查表，要求至少 32GB 内存加显存）；14 marketingskills（Markdown 营销技能包：CRO、文案、SEO、分析、投放、邮件、增长）；15 multica（把 Claude Code/Codex 接到共享看板派活验收，可自托管）。
怎么用：当索引翻，不要照单全装。先按下面分组挑候选，再逐个打开官方仓库核星数、许可证、最近提交、安装方式、是否要 API key/订阅/付费、数据是否上云，审代码后再决定装不装。星标只代表关注度不代表质量。
对咱们有用：OmniRoute（免费额度聚合切换，羊毛向，优先深挖）；headroom（压缩上下文省 token，优先深挖）；VoiceStudio（本地语音克隆，抖音配音可能用，注意声音克隆授权与标注）；taste-skill / open-design（前端审美，试衣间/小程序/公司页面有用）；marketingskills（营销文案 SEO，抖音与公司业务有用）；paperclip / multica（Agent 组织与看板派活，Anna/Luna 已有分工，只借鉴不重复建设）。
无关看看：rea（逆向，咱们不用）；orca（bot 舰队并行，成本与复杂度高）；ponytail（少写代码规则，理念可借、不用装）；claw-code（展品性质）；odysseus（自托管工作空间，已有 Muse）；dsh-Go（手机跑 DeepSeek，非主力）；Strata（大模型跑 PC，硬件门槛高）。
注意什么：只收藏帖子，未安装其中任何项目，未核实星数与功效宣称；涉及免费额度聚合、语音克隆、Agent 自动派活的，先查服务条款、账号风控与数据去向，别把主力账号和重要数据直接交出去。
**什么时候用**：以后找免费额度聚合、上下文压缩、本地配音、前端审美、营销技能时先翻这份榜单索引，再逐项核实深挖。老板 2027-01-02 点选收藏（未安装，随后深挖 OmniRoute 与 headroom）。

### [OmniRoute](https://github.com/cheaper-inference/OmniRoute)
是什么：本地 AI 网关（原 diegosouzapw/OmniRoute，现转到 cheaper-inference），MIT。把几百家 AI 提供商的订阅、API key、免费档和本地模型聚合成一个 OpenAI 兼容接口（默认 http://localhost:20128/v1），带智能路由、额度感知、失败自动切换、缓存和 prompt 压缩，可接 Claude Code、Codex、Cursor、Cline、Copilot。仓库宣传的免费 token 总量是各家第三方免费档的聚合估算，不是它自己发的额度。
怎么用：本地 npm/Docker/桌面版安装后打开面板，逐个接入自己注册的提供商账号或 key，再把编程工具的 base URL 指向本地接口，选 auto 类组合模型让它按额度与可用性切换。
注意什么：免费要自己逐家注册拿 key，有些走 OAuth/网页 Cookie 有封号与服务条款风险；默认监听与无 key 调用要先收紧，别把接口暴露公网被人刷额度；主力账号不要直接交。咱们已有 Gemini、Cloudflare 等免费额度，真装先审代码、只接正规 API、先小号试。
**什么时候用**：免费额度不够用、想把多家额度统一成一个接口给编程工具轮换时。老板 2027-01-02 要求从核心 37 榜单逐条收藏（未安装）。

### [headroom](https://github.com/headroomlabs-ai/headroom)
是什么：本地上下文压缩层，Apache-2.0。在工具输出、日志、文件、RAG 片段和对话历史进 LLM 前先压缩，官方实测四个 Agent 场景省 21–57% 输入 token，重复 JSON/日志可省 90%+，普通散文几乎不省；原文本地缓存可按需取回（可逆）。有 Python/TypeScript 库、本地代理和 MCP 三种形态。
怎么用：编程 Agent 用 `headroom wrap claude` 一类命令包一层，或起 `headroom proxy` 让 OpenAI 兼容客户端指向它；自己写程序则 `pip install headroom-ai` 后调 compress()。
注意什么：遥测默认开，真装先关（HEADROOM_TELEMETRY=off 等）；压缩省多少看内容重复度，别拿宣传上限当预期；Anna 日常对话用不上，主要给反重力/Claude Code 这类自带工具输出的编程 Agent 省额度。
**什么时候用**：编程 Agent 额度吃紧、日志/JSON 输出又长又重复时。老板 2027-01-02 要求从核心 37 榜单逐条收藏（未安装）。

### [VoiceStudio](https://github.com/debpalash/VoiceStudio)
是什么：全本地语音工作室，AGPL-3.0，号称开源版 ElevenLabs：声音克隆、声音设计、视频配音、听写、转录、有声书，支持多语言，默认引擎 OmniVoice 本地跑，无账号无 key 可断网；有桌面版（Mac/Windows/Linux）、Docker、本地 API 与 MCP。另有闭源 Pro 和云端版是可选付费。
怎么用：装桌面版或 Docker，下载所需模型，放入干净参考录音克隆声音或用文字描述设计新声音，再输入文案生成配音；也可接本地 API/MCP 让 Agent 调用。
注意什么：模型文件数 GB，CPU 能跑但慢，有显卡更快；克隆只能用本人或已授权的声音，发布标注 AI 内容，商用前看模型许可证；AGPL 对改后分发有开源义务。咱们已有 Whisper 转录，它补的是文字转语音与配音这一头。
**什么时候用**：抖音口播配音、公司宣传片旁白、想用自己声音批量出音频又不想上云时。老板 2027-01-02 要求从核心 37 榜单逐条收藏（未安装）。

### [taste-skill](https://github.com/Leonxlnx/taste-skill)
是什么：给 coding agent 的前端审美技能包，MIT。核心技能 design-taste-frontend 给 Agent 艺术指导、参考图和浏览器自查流程，让它选版式、写文案、做完自己开浏览器检查，少出千篇一律的 AI 模板味页面；另有文案技能，老的专项风格技能已拆到 taste-skill-classics。
怎么用：`npx skills add Leonxlnx/taste-skill --skill design-taste-frontend` 单装，或走 Claude Code 插件市场；需要 Node 22+ 和 Chrome 系浏览器。给它需求简报和素材，它产出网站/作品集/仪表盘页面。
注意什么：它是设计指令不是组件库，效果取决于模型与简报质量，仍要人工验收；和已收藏的 Astryx、Modern Web Guidance、shadcn/ui 分工不同（审美指导 vs 组件 vs 现代写法），一个项目别叠太多。装前审 SKILL.md 与脚本。
**什么时候用**：做公司页面、试衣间/小程序界面、空间页面嫌模板味重时。老板 2027-01-02 要求从核心 37 榜单逐条收藏（未安装）。

### [open-design](https://github.com/nexu-io/open-design)
是什么：协作式 AI 设计 Agent 工作台，Apache-2.0，本地优先。给一句简报，它调用你已有的 coding agent（或自家云端服务）按选定的设计系统产出原型、网站、幻灯片、图片、视频等，团队在同一项目里评论反馈、Agent 继续改；带技能、设计模板、设计系统与插件，可经 CLI/MCP 接入。
怎么用：下载桌面版（Mac/Windows，Linux 暂从源码跑）零配置开始，或克隆仓库 Docker 自托管；选设计系统与模板，描述需求，预览后分享给团队改。
注意什么：它自己不带模型，要么接已有 Agent 订阅/key，要么用其付费云端额度；项目可本地跑，但云模型请求会发到对应服务；产出是代码渲染的原型不是可编辑矢量稿。咱们做页面已有 Anna 直接交付，它更适合多人协作改稿。
**什么时候用**：要做成套原型/演示稿并多人反复改，或想沉淀公司自己的设计系统时。老板 2027-01-02 要求从核心 37 榜单逐条收藏（未安装）。

### [marketingskills](https://github.com/coreyhaines31/marketingskills)
是什么：营销技能包，MIT，50 多个 Markdown 技能：转化优化（CRO）、文案、SEO 与 AI 搜索优化、内容策略、分析、投放、邮件、定价、上线、增长工程等，给 Claude Code、Codex、Cursor 等支持 Agent Skills 的工具用。先写一份产品营销上下文文件（产品、目标客户、定位、品牌语气），各技能读它再干活。
怎么用：`npx skills add coreyhaines31/marketingskills --skill cro copywriting` 按需单装，别全装；或走 Claude Code/Codex 插件市场。先建 product-marketing 上下文，再挑 seo-audit、copywriting、content-strategy 等单项用。
注意什么：偏海外 SaaS 营销打法，抖音/国内业务要本地化改；部分工具集成是付费合作伙伴推荐，装技能前审 SKILL.md 与附带脚本，别照单买工具。它给打法不给流量，效果靠执行与数据。
**什么时候用**：写公司介绍页文案、做 SEO、策划获客与老客户拓展话术、抖音选题文案借框架时。老板 2027-01-02 要求从核心 37 榜单逐条收藏（未安装）。

### [paperclip](https://github.com/paperclipai/paperclip)
是什么：Agent 组织管理平台，Node.js 服务 + React 面板，自托管。把多个已有 Agent（Claude Code、Codex、Cursor、Gemini CLI、OpenClaw 等）当员工管：组织架构、角色汇报链、目标拆解、任务工单、预算上限、审批门、定时心跳与成本统计。它不是 Agent 框架，是管团队的那一层。
怎么用：Node 24.11+ 环境 `npx paperclipai@latest onboard --yes` 本地起，面板里先定目标、再招 Agent 分角色与预算，审批后它们按工单干活、回报考勤与花费；生产部署接自己的 Postgres。
注意什么：遥测默认开，真装先关；Agent 实际干活仍烧各自订阅/key 的钱，预算门要设好；咱们 Anna/Luna 已有分工与同步规矩，现阶段只借鉴组织/预算/审批做法，不重复建设一整套平台。
**什么时候用**：以后 Agent 数量多到管不过来、要统一派活记账审批时，或研究多 Agent 治理打法时。老板 2027-01-02 要求从核心 37 榜单逐条收藏（未安装）。

### [multica](https://github.com/multica-ai/multica)
是什么：coding agent 团队工作台，源码可用、可自托管。把 Antigravity、Claude Code、Codex、Cursor、Copilot 等已装的 Agent CLI 接到同一块共享看板：像给同事派活一样指派 issue，Agent 在你控制的机器上自己领活、干活、评论汇报，人审 diff 验收；有云端、桌面、移动与自托管（Docker）几种形态。
怎么用：云端注册直接用，或下载桌面版，或脚本自托管后 `multica setup self-host`；前提是跑活的机器上已装好至少一个 Agent CLI 并登录，Multica 只调度不自带模型。
注意什么：自托管免费限组织内部使用，看清其许可证条款；Agent 在本机以你的权限干活，派活范围与审批要管好；和 paperclip 定位相近（看板派活 vs 组织治理），真要用二选一。咱们已有 Anna/Luna 分工，先借鉴看板验收流程。
**什么时候用**：多个编程 Agent 并行干活、想统一看板派活与验收时。老板 2027-01-02 要求从核心 37 榜单逐条收藏（未安装）。

### [BrowserSkill](https://github.com/Tencent/BrowserSkill)
是什么：腾讯开源的浏览器技能，MIT，约 1.1 万星。让 AI Agent 用你真实已登录的 Chrome / Edge / Firefox 干活：CLI（bsk）+ 浏览器扩展，任务在独立 Agent Window 里跑、不打扰你正常浏览，已有标签页可显式借用、用完归还，你随时可接管。能读页面、点击、填表、拖拽、截图、上传下载、导出表格 JSON/CSV、查网络请求与控制台做网站调试、录任务视频、留操作审计。支持 Codex、Claude Code、Cursor、OpenClaw、CodeBuddy、WorkBuddy 等能跑 shell 的 Agent，也可走 MCP（bsk mcp）。
怎么用：装 bsk CLI（macOS/Linux/Windows），浏览器装官方扩展并连接（可选本地配对验证），再 `bsk install-skill` 给对应 Agent 装技能，`bsk doctor` 检查连接；之后让 Agent 用 browser-skill 打开页面办事，做完停会话归还标签页。
注意什么：扩展权限大、能读已登录页面，只给需要的账号与浏览器配置用，装前审代码与权限，重要账号（银行、主力邮箱）不要借；它用的是本机浏览器登录态与家里 IP，这正是价值也是风险。咱们 Anna 有云浏览器、Luna 在台式机侧，这类本机已登录浏览器更适合 Luna 台式机试，先小号/低风险站验证再扩大。
**什么时候用**：台式机已登录站点要 Agent 代办、云浏览器 IP 或登录态过不去、或要调试自家网站请求与页面时。老板 2027-01-02 点选收藏并转 Luna（未安装）。


### [SkillOpt](https://github.com/microsoft/SkillOpt)
是什么：微软研究院开源的技能优化器，MIT，约 2 万星。像训练神经网络一样训练 Agent 技能文档：不改模型权重，把技能文档当可训练状态，用任务轨迹（rollout）打分、由优化器模型提出有界的增/删/改编辑，候选改动只有在留出验证集上严格变好才接受，带文本学习率预算、被拒编辑缓冲与周期性慢更新；最终产出一个紧凑可部署的 best_skill.md（约 300–2000 token），部署时零额外模型调用。官方称在六个基准、七个目标模型、三种执行环境 52 个组合里最佳或并列最佳，GPT-5.5 准确率提升 19–25 点（官方说法，未独立核实）。另有 SkillOpt-Sleep 夜间离线自进化版：复盘过去会话、重放 recurring 任务、验证把关后沉淀技能，支持 Claude Code/Codex/Copilot/Devin 集成。pip install skillopt 可装，带 WebUI 监控面板。
怎么用（借鉴为主）：咱们不跑它全套基准训练，借三条规矩用——技能/规矩改动先留验证案例、改完实测变好才上线；坏改动拒绝并记下原因防重犯；夜间/定期复盘纠错、沉淀成技能而不是靠记忆。真要用全套：准备带评分的任务集与验证集、配优化器与目标模型后端（OpenAI/Azure/Claude/Qwen 等，要 API key 烧额度），跑训练循环产出 best_skill.md 再部署。
注意什么：全套跑基准成本高、要可评分任务，咱们技能少、任务多为一次性，性价比低；官方提升数字是论文基准口径，不等于咱们日常任务；Sleep 版会读过去会话，隐私与误沉淀要把关，沉淀前人工确认。和已收藏的 darwin-skill（技能体检进化）、pstack（证据验收）同方向，互相印证。
**什么时候用**：改 Anna/Luna 技能或协作规矩前定验证方法、定期复盘纠错沉淀时翻借鉴；真有大量重复可评分任务再考虑装全套。老板 2027-01-02 点选「借鉴使用，收藏」（未安装）。

### [OpenMontage](https://github.com/OpenMontageInc/OpenMontage)
是什么：开源的 Agent 视频生产系统，AGPL-3.0，约 9.3 万星。把 AI 编程助手（Claude Code、Cursor、Copilot、Codex 等）变成视频工作室：一句话描述需求，Agent 走流水线做调研、写脚本、生成素材、配音、剪辑、字幕、音乐与最终渲染，产出完整视频；也能从参考视频（YouTube/Shorts/Reels/TikTok/本地片段）出发，先分析其文案、节奏、场景、关键帧与风格，再给出 2–3 个差异化方案、工具路径、成本估算和样片，确认后再全量生产。带 Backlot 本地故事板看板：脚本、场景卡、素材、每步成本与质量分实时上墙，素材生成前有逐场景审批门；成片前自检（ffprobe、抽帧、音频电平、字幕检查），供应商选择打分并留决策审计，带预算控制。另有桌面版 OpenMontage Studio。
怎么用：需 Python 3.10+、FFmpeg、Node.js 22/24/26 修补版与一个 AI 编程助手；克隆仓库后 `make setup`（或手动建 venv、装 requirements 与 remotion-composer、复制 .env.example 为 .env），在助手里打开项目直接下需求，如「做一条 60 秒动画讲解」或贴参考视频让它仿制同风格新主题。零 API key 也能跑基础路径（真实素材纪录片式剪辑等）；加图片/视频/配音等供应商 key 后能力与效果更好，官方口径单条约 $0.15–$3（宣传口径，未独立核实）。
注意什么：**AGPL-3.0 强 copyleft**：自己内部用、产出视频发布一般没问题，但改源码后通过网络提供服务或分发衍生版本，要按 AGPL 开源相应源码，商用做成产品/服务前先评估，不能当 MIT 随便闭源。真装先按规矩核官方来源、审代码与安装脚本（make setup 会装依赖、跑脚本），不要管道一键装；API key 只放本地 .env、不进聊天与仓库，预算上限先设好防烧额度；生成素材与参考仿制注意版权与平台规则，发布标注 AI 内容。咱们已有 Muse 内置视频生成、ffmpeg 剪辑与 Concat，它补的是成套流水线与审批/成本治理，更适合台式机或反重力（15G 内存）跑重活，Anna 手机侧调度验收。
**什么时候用**：做抖音黄河口/跨年类成片、公司宣传片、口播讲解视频，或想按参考视频风格批量仿制、需要脚本到成片一条龙并控制成本时。老板 2027-01-02 发来链接点选收藏（未安装，装前审代码）。

## 学习

### [cookbook](https://github.com/google-gemini/cookbook)
Google 官方的 Gemini API 教程与示例合集，从模型调用到图片生成、语音、联网搜索、工具调用都有现成代码。
**什么时候用**：学 Gemini API、找某个功能的调用写法时，照着抄就能跑。

### [MiniMind](https://github.com/jingyaogong/minimind)
从零训练一个 64M 参数小语言模型的完整项目，代码量小、链路完整。
**什么时候用**：想搞懂大模型到底是怎么训出来的时候，跟着它走一遍。

### [2026 全球在线教育资源汇总（X 长帖）](https://x.com/maxy0524/status/2137546829516726519)
是什么：Max（@Maxy0524）2026-12-28 发布的 X 长帖，整理 32 个在线教育项目：15 所海外院校在线本科/硕士学位、16 项免费课程/证书资源，以及 1 项美国消费者委员会（ACC）终身会员通道，并按预算和目标分层、附官网链接。帖中重点包括 WorldQuant University（WQU）免学费硕士、1 万美元以内的 8 所学位方案、更高预算的 7 所对照院校，以及哈佛 CS50x、牛津 × UNESCO、斯坦福医学继续教育、UNITAR/UNOSAT 等免费课程。以上为作者整理与主张，收藏时未逐项独立核实。
怎么用：想找学位或证书时先按预算、目标（拿学位、补技能、拿结课证明）和投入时间在帖中筛候选，再点官网链接核对当期招生、总费用、语言与学历门槛、居住地限制和证书/学位名称；真正报名、付款前向学校招生办确认资格，不要只凭帖子下单。咱们已单独跟进的 WQU AI 战略硕士和 ACC 通道也在帖中，可作对照索引，不必重复报名。
注意什么：人在中国境内全程跨境远程取得的境外学位不在中留服认证范围内，更适合外企、出海求职或个人学习；境外远程就读不产生美国 F-1/OPT 资格，加拿大 ECA 需指定机构评估，部分院校有居住地限制。免费课程要分清参与证明、成绩证书和收费正式证书，简历中如实区分正规学位与结课证明/会员资格。价格、截止日期和免费额度会变，行动前以官网当期页面为准。
**什么时候用**：以后比较在线学位、免费证书或教育邮箱相关通道，或给老板排课程学习计划时，先翻这份总索引再逐项核实。老板 2026-12-29 点选收藏（只收藏帖子，未报名、未付款）。

## 工具

### [whisper](https://github.com/openai/whisper)
OpenAI 的本地语音转文字，离线运行、不用 API Key，模型从小到大六档可选。
**什么时候用**：会议录音、访谈录音转文字稿，数据不出本机。

### [LocalSend](https://github.com/localsend/localsend)
开源跨平台传文件工具，全平台版 AirDrop：设备连同一个局域网就能互传，不用联网、不用服务器中转，iPhone、安卓、Windows、Mac、Linux 全支持，10 万星的成熟项目。
**什么时候用**：iPhone 和 Windows 电脑之间传照片、大文件时，替代微信文件传输助手和数据线；办公室几台设备互传也行。

### [social-auto-upload](https://github.com/dreammis/social-auto-upload)
多平台视频 / 图文发布工具，支持抖音、快手、小红书、B 站、视频号等，登录一次后命令行就能发，还能定时发。
**什么时候用**：以后做多平台分发矩阵时参考。注意它用保存的登录会话自动发布，容易触发短信验证，批量发有封号风险；竹林炊烟的正式作品仍坚持在 App 里亲手发。

### [赛博小雅直播版 cyber-xiaoya-live](https://github.com/cyber-xiaoya/cyber-xiaoya-live)
数字人直播开源整套：抖音弹幕进来→大模型回复→本机语音合成→Vidu 云端渲染数字人画面口型动作推流，能点播歌曲、自动录播，2286 星，AGPL 免费。门槛：Windows+NVIDIA 显卡≥8GB 显存跑语音、Vidu 按秒计费（1 积分/秒）、大模型 key，形象音色人设全自己准备。
**什么时候用**：想另开号试数字人直播时参考；竹林炊烟真人黄河口定位不搭，先收藏观望未安装。老板 2026-12-23 点选收藏。

### [reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)
把任意网站逆向成强类型 API 客户端，原生对接 Claude Code、Codex、Cursor，不用手写脆弱爬虫，直接把网页接口扒成干净 SDK 喂给 AI 调用。
**什么时候用**：抓没公开 API 的网站数据、做行业数据报告或羊毛情报时参考。老板 2026-12-23 点选收藏（未安装，装前审代码）。

### [Astryx](https://github.com/meta/astryx)
Meta 官方开源设计系统，3.7 万星，MIT：内部用了八年、支撑 13000+ 应用的 UI 组件库，150+ 组件、7 套主题、深色模式，专为人和 AI Agent 一起开发设计，Beta。
**什么时候用**：给老板做网页、空间、CRM 界面时当组件库，界面专业统一。老板 2026-12-24 点选收藏（未安装，用时再装）。

### [Modern Web Guidance](https://github.com/GoogleChrome/modern-web-guidance)
谷歌 Chrome 官方技能包，3.1 万星，Apache-2.0：把最新网页最佳实践和 284 个现代特性指南塞进编程 Agent 上下文，免得 AI 写老式臃肿代码；Chrome、Edge、Firefox、MDN 团队共同维护。
**什么时候用**：给老板做网页、空间界面时查现代写法，和 Astryx 组件库搭配。老板 2026-12-25 点选收藏（未安装，用时再装）。

### [bo-anh-dien-anh-ai](https://github.com/hungphamwp/bo-anh-dien-anh-ai)
越南作者 hungphamwp 的 Claude Code 技能，176 星，MIT，2026-12-23 新建：只用 1 张本人照片，就能生成 5 套电影感人像写真、共 40 个场景，全程保持同一张脸不变。5 套分别是都市雨夜霓虹、1930–1950 年代旧时光、山海史诗将帅、浪漫花海雪夜、玻璃办公室豪车晚宴霸总风。两种用法：一是只导出每场景的提示词，自己粘到支持参考图的生图工具里配照片生成；二是装到 Claude Code 里，脚本驱动 Chrome 登录 muse.ai 批量自动出图再逐张检查。场景和人物配置是 JSON 文件，可改性别、服装、随行灵兽，换成自己的主题。
**什么时候用**：给老板做抖音头像、黄河口形象图、岁末写真时，借它的保脸提示词结构和批量出图流程，把 40 场景换成黄河口、芦苇荡、落日、渔船等本地主题。注意照片会上传第三方生图服务，发布时标注 AI 内容。老板 2026-12-27 点选收藏（未安装，装前审代码）。

### [ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh)
是什么：AI 角色参考四合一图库，约 1.25 万星，MIT。收录 1000 张原创角色卡（三视图+服装拆解）、1439 种姿势（白模+深度图）、3224 套服装、1499 张人像参考，共 14022 张图；在线站 ai-pose-gallery.anhao.app 可直接浏览，另有 Remote MCP 免 key 直连和 ComfyUI 插件。
怎么用：在线站自己挑姿势/服装/人像拼配方；或把 MCP 地址 https://ai-pose-gallery.anhao.app/mcp 给 Agent，让它检索参考图、组装生图提示词；装 ComfyUI 时可克隆为 custom_nodes 节点在画布内选图接 ControlNet。
注意什么：含部分成人向姿势与穿搭参考，默认 SFW 安全模式隐藏，不要解锁；图片版权归原作者，禁止打包倒卖；真人换脸/写真须本人授权，发布标注 AI 内容。
**什么时候用**：生成写真、角色设定、换装换姿势时借姿势和服装参考，和 bo-anh-dien-anh-ai 的保脸写真搭配。老板 2026-12-28 点选收藏（未安装，装前审代码）。

### [browser-use](https://github.com/browser-use/browser-use)
是什么：让 AI Agent 自动操作真实浏览器的开源工具，约 12.46 万星，MIT。给它一句任务，模型自己写 Python、通过 Chrome DevTools Protocol（CDP）开网页、点击、填表、截图验收；有三种形态：全托管云浏览器（官方称约 $0.06/浏览器小时，带隐身、验证码处理和住宅代理）、本地 CLI（可注册成技能或 MCP 服务，驱动自己已打开的 Chrome 或临时 Chromium）、Python 库（接任意大模型、本地或云端浏览器）。
怎么用：本地试用按官方说明用 uv 安装并锁死精确版本（如 `uv tool install browser-use==1.0.12`，不要用 `>=`，它发版快、接口易变），再跑 `browser-use skill install` 注册技能、连接浏览器；出问题跑 `browser-use --doctor` 排查。写代码则 `uv add 'browser-use==1.0.12'` 后用 `Agent('任务描述').run_sync()`，可指定本地 Chromium、自己已登录的 Chrome 或云浏览器。
注意什么：咱们已有 Muse 自带浏览器，日常网页活不用它，避免重复建设；云浏览器和模型调用要花钱，新账号有一次性 $1 云额度，绑 key/付款前先确认。它能复用已登录 Chrome 的登录态，调试端口在本机无认证，共享机器上别人可能接管浏览器和登录，敏感账号不要随便交给它；官方也说明密钥注入不是沙箱，模型写的代码和截图仍可能看到秘密。隐身和过验证码是官方宣传效果，不保证所有站点都过，仍遵守咱们的规矩：人机验证不轻易点、失败 3 次停，密码、验证码、付款老板本人。遥测默认开启匿名统计，真装时先关。
**什么时候用**：想在 209、台式机或自己的程序里搭一个独立的浏览器 Agent、批量跑网页任务，或和 Playwright、Camoucat 对比自动化方案时参考。老板 2026-12-29 点选收藏（未安装，装前审代码）。

### [GithubStarsManager](https://github.com/AmintaCCCP/GithubStarsManager)
AI 驱动的 GitHub Star 管理工具：把收藏的仓库自动生成摘要、打标签、分类，能按意思语义搜索，还能追踪发版更新、直接问某个仓库的问题；数据全存本地，支持 Mac / Windows / Linux 桌面端和 Docker 自托管。
**什么时候用**：Star 攒多了找不到东西的时候，用它整理、搜索和盯新版。AI 摘要、分类、问答要配 API Key（支持 DeepSeek、OpenRouter 等，或本地 Ollama 不用 Key）；不配也能当普通 Star 管理器用。

### [Concat](https://github.com/jub0t/Concat)
开源版剪映，2.6 万星：免费、无水印、不用账号，自动字幕、抠人像、配音、特效全有，全部本地跑不上传；还带 MCP 接口，AI Agent 能直接操控它剪视频。
**什么时候用**：剪抖音素材、公司宣传片时，让 Anna 用它加字幕转场。注意还在 beta 版，没有 iOS 版，装在电脑或服务器上用。

### [cobalt](https://github.com/imputnet/cobalt)
视频下载工具，4.8 万星：粘贴 YouTube、X、TikTok、Instagram 等链接就能把视频、音乐下下来，无广告、免费、不用账号。
**什么时候用**：刷到好素材一键保存，不用录屏；有公开站 cobalt.tools 直接用，也能自己部署。

### [Awesome Native macOS Apps](https://github.com/open-saas-directory/awesome-native-macosx-apps)
Mac 原生 App 精选清单，约 2000 星：只收 Swift/SwiftUI 写的原生应用，拒绝 Electron 套壳，分 30 多类（剪贴板、窗口管理、截图、PDF、终端等）。新手先装 Rectangle、Maccy、IINA、Mole。注意顶部 Spotlight 是付费赞助位。
**什么时候用**：有 Mac 或给 Mac 挑软件时照单装。老板 2026-12-17 发来链接点选收藏。

### [Firecrawl Skills](https://github.com/firecrawl/skills)
给 AI Agent 的网页抓取服务技能包：搜索、抓取转干净文本、整站爬取、页面变化监控、PDF 解析、结构化提取。免 key 免费档共享 IP 易限流（2026-12-18 实测已限流）；老板已免费注册（GitHub 授权、不绑卡）拿到 API key，抓取实测通过，免费额度内可用。
**什么时候用**：做客户情报、整站资料收集、页面监控时。老板 2026-12-18 发来接入说明点选收藏，注册免费账号并实测抓取通过。

### [Muse 技能与玩法大全（X 长帖）](https://x.com/jasperdai999/status/2133039844813373600)
@JasperDai999 2026-12-16 长帖：134 条开源 skill + 21 个插件按 10 类整理（视频/写作/营销/SEO/商业/设计/效率/职业/生活/开发），附魔搭 MI300X 与云端生产+本地分发玩法。已有的 Concat、WhisperX、视频提示词、gemini-api-cli、魔搭 100 小时不用重复装。
**什么时候用**：挑新技能时翻。候选：Scrapling 抓取、国内生活技能包、社媒调研技能包、商业提案制作。不要全套安装，按需单装。老板 2026-12-18 发来点选收藏。

### [Camoucat](https://github.com/daijro/camoucat)
原 Camoufox 改名升级：基于 Firefox 的开源反检测浏览器，约 1.47 万星。每次启动生成真实设备指纹、底层伪装，Playwright 驱动，为抓取和 AI Agent 设计。旧包 camoufox 仍可用但装的是新版，只留新的。
**什么时候用**：云浏览器被 Cloudflare 拦的站（Cloady、V2EX）试它；IP 仍是机房 IP，效果实测。2026-12-18 已装 Python 包 0.5.12，浏览器本体下载被 GitHub 限流待重试。老板发来链接点选。

### AI 副业素材库（7 个仓库，2026-12-18 整理收藏）
老板发来 X 帖推荐的 7 个找副业方向的仓库，不收藏帖子、只收藏库：
1. [AI 搞钱手册](https://github.com/XiaomingX/ai-money-maker-handbook) — AI 变现方法合集，约 1.33 万星；最贴的是「AI 咨询与顾问」给传统企业做降本增效，契合咨询公司拓老客户。视频搬运/论文代写/发卡站别碰。
2. [闲鱼 AI 智能监控](https://github.com/Usagi-org/ai-goofish-monitor) — 盯闲鱼上新捡漏二手套利，费时，优先级低。
3. [全球远程工作指南](https://github.com/lukasz-madon/awesome-remote-job) — 海外远程招聘平台与自由职业资源汇总。
4. [Telegram 资源库](https://github.com/AZeC4/TelegramGroup) — 10000+ TG 群组/频道/机器人收录，挖海外项目用。
5. [开源宝藏大全 awesome](https://github.com/sindresorhus/awesome) — 开源项目超级导航，找工具和创业灵感。
6. [量化交易资源库](https://github.com/paperswithbacktest/awesome-systematic-trading) — 量化策略与回测资料，风险高，不适合老板。
7. [全球公开数据集](https://github.com/awesomedata/awesome-public-datasets) — 各行业公开数据，做市场调研、行业分析、给客户出报告的素材，优先级最高。
**什么时候用**：找副业/新业务方向时翻；仓库是素材库不保证赚钱。老板 2026-12-18 要求整理收藏这些库。

### 自媒体自动化素材库（4 个仓库，2026-12-18 整理收藏）
老板发来 X 帖推荐的 4 个自媒体自动化仓库，整理收藏、不收藏帖子：
1. [公众号全链路托管](https://github.com/oaze-aigc/wechat-official-account-ops-skill) — 扫码接管，选题写稿配图排版定时群发，发表前管理员扫码确认绕不过。
2. [小红书全自动 auto-xhs](https://github.com/zr9959/auto-xhs) — 适配 Muse，搜资讯写稿做视频发布评论一条龙，浏览器模拟操作；新号先半自动。
3. [多平台批量分发 MatrixMedia](https://github.com/hanliang97/MatrixMedia) — 抖音/快手/小红书/视频号等 8 平台一键批量发，带 MCP；适合矩阵号不适合精细运营单号。
4. [抖音发布互动 douyin-mcp](https://github.com/liaogx/douyin-mcp) — 17 个工具，创作者中心发图文视频、搜索评论点赞；视频发布未完全验收，先拿小号练。
**风险提醒**：都要登录账号云端操作，国内平台风控严、机房 IP 易触发验证/封号；与老板抖音规矩（助手发布仅自己可见、转公开老板自己来）冲突。只收藏备用，真用先小号试。老板 2026-12-18 点选整理收藏。

### [达尔文.skill darwin-skill](https://github.com/alchaincyf/darwin-skill)
让 Agent 技能自我进化的系统，7378 星，MIT 开源：评估→改进→实测→保留或回滚，核心判据是装上技能后干同一件活是不是真的更好，不是看文档。3.0 用独立评委盲评实跑产出裁决，平局归短的那版，零成本体检脚本扫全部技能找毛病排序。
**什么时候用**：给 Anna 的自定义技能体检、挑毛病、优化时先跑体检；完整优化要跑 20 多次子 agent，成本高。老板 2026-12-19 发来链接点选收藏；安装被系统执行风险检查拦停，老板说先放着，未安装。

## CRM 定制备选（待逐个测试）

2026-12-24 核查：除 Twenty 外复刻链接已失效，只留原仓库链接。Twenty 已在 209 上部署在用；Django CRM 已在 lenon-py 上测过。

### [Twenty](https://github.com/Anni566/twenty)（原仓库 [twentyhq/twenty](https://github.com/twentyhq/twenty)）
开源 CRM 里的头牌，AI 原生，★61,991。**状态**：已在 209 上部署在用（crm.ansen.eu.cc），待定定制方向。

### [Comp AI CRM](https://github.com/trycompai/crm)
为 AI Agent 设计的新派 CRM，★12,388。**状态**：待测试。

### [CordysCRM](https://github.com/1Panel-dev/CordysCRM)
飞致云（1Panel 团队）的中文原生 AI CRM，Docker 一行命令部署，支持企微、钉钉、飞书，★2,890。**状态**：待测试，最贴合国内小团队。

### [Krayin](https://github.com/krayin/laravel-crm)
Laravel 写的纯 CRM，社区最大，代码干净改起来顺手，★24,290。**状态**：待测试。

### [EspoCRM](https://github.com/espocrm/espocrm)
天生为定制而生，不写代码就能加字段、加实体、配工作流，★3,704。**状态**：待测试。

### [Relaticle](https://github.com/relaticle/relaticle)
专门给 AI Agent 用的 CRM，Laravel + Filament，原生带 MCP，Agent 能直接读写客户、商机数据，★1,962。**状态**：待测试。

### [NocoBase](https://github.com/nocobase/nocobase)
开源低代码平台，★25,160，国内团队出品，能用 CRM 模板搭出客户管理系统。**状态**：待测试；注意它是平台不是现成的 CRM，真要搭再动手。

### [OpenOutreach](https://github.com/eracle/OpenOutreach)
开源 AI 拓客工具，★3,978，描述产品后自动找匹配的 B2B 客户、解释为什么合适。**状态**：待测试；外贸冷启动找新客户用，跟拓老客户不沾边，先放着。

---

来源帖（2026-11-29 至 12-01）：
- Leo @double_burger_2《给 Agent 的 17 个前端开源仓库》https://x.com/double_burger_2/status/2127367679514394754
- 阿蔺 @alin_zone《谷歌 4 个官方开源项目》https://x.com/alin_zone/status/2127672655109382497
- AI实践笔记 @AIPracticalNote https://x.com/AIPracticalNote/status/2127282758355718195
- Kunal @kunal_twts《AI 剪视频开源全套》https://x.com/kunal_twts/status/2127045483290153329
- 2026-12-04 追加 LocalSend：老板在 GitHub 上自己看到，点选收藏
- 2026-12-05 追加 Agent-Reach、social-auto-upload：X @AvaLin88《Muse 做抖音美女号》帖里的两个项目，老板点选收藏
- 2026-12-08 追加 GithubStarsManager：老板直接点名收藏
- 2026-12-08 追加 OpenMausBot：老板发来链接、自己复刻后点选收藏
- 2026-12-08 追加 CRM 定制备选 6 个：Twenty、Comp AI CRM、CordysCRM、Krayin、EspoCRM、Relaticle，全部复刻到 Anni566 账号，逐个测试后选定定制
- 2026-12-08 追加 NocoBase、OpenOutreach：老板点名复刻，同样收进定制备选
- 2026-12-11 追加 Concat：老板发来链接点选收藏
- 2026-12-11 追加 Muse控制台：老板发来链接点选收藏
- 2026-12-12 追加 gemini-api-cli：老板发来链接点选收藏（未安装，媒体能力需付费 key）
- 2026-12-14 追加 cobalt：老板发来链接点选收藏
- 2026-12-17 追加 Scientific Agent Skills：老板发来链接点选收藏（未安装，挑数据分析/工程/文献类单装）
- 2026-12-17 追加 Awesome Native macOS Apps：老板发来链接点选收藏
- 2026-12-18 追加 Firecrawl Skills：老板发来接入说明点选收藏，免 key 免费档实测限流，老板已注册免费账号拿 API key、抓取实测通过
- 2026-12-18 追加 Muse 技能与玩法大全 X 长帖：老板发来点选收藏
- 2026-12-18 追加 Camoucat（原 Camoufox 改名）：老板发来链接点选，包已装、本体下载限流待重试
- 2026-12-18 追加 AI 副业素材库 7 个仓库（搞钱手册/闲鱼监控/远程工作/TG资源库/awesome/量化交易/公开数据集）：老板要求不收藏帖子、整理收藏这些库
- 2026-12-18 追加自媒体自动化素材库 4 个仓库（公众号托管/auto-xhs/MatrixMedia/douyin-mcp）：老板点选整理收藏，附风控提醒
- 2026-12-19 追加达尔文.skill：老板发来链接点选收藏，安装被风险检查拦停先放着，未安装
- 2026-12-24 删除 AgentPhone skills 与 7 条失效复刻链接：老板点选删除
- 2026-12-25 追加 Modern Web Guidance（核心 31）：老板发来链接点选收藏
- 2026-12-27 追加 bo-anh-dien-anh-ai（核心 32）：老板发来链接点选收藏
- 2026-12-28 追加 ai-pose-gallery-zh（核心 33）：老板发来链接点选收藏
- 2026-12-29 追加 browser-use（核心 34）：老板发来链接点选收藏
- 2026-12-29 追加 2026 全球在线教育资源汇总 X 长帖（核心 35）：老板发来链接点选收藏
- 2027-01-02 追加 pstack（核心 36）：老板发来链接点选收藏，未安装
- 2027-01-02 追加 2026 GitHub 新库榜 15 项目 X 帖（核心 37）：老板发来链接点选收藏，未安装、星数未核实
- 2027-01-02 追加 OmniRoute（核心 38）：老板要求榜单有用的逐条收藏，未安装
- 2027-01-02 追加 headroom（核心 39）：老板要求榜单有用的逐条收藏，未安装
- 2027-01-02 追加 VoiceStudio（核心 40）：老板要求榜单有用的逐条收藏，未安装
- 2027-01-02 追加 taste-skill（核心 41）：老板要求榜单有用的逐条收藏，未安装
- 2027-01-02 追加 open-design（核心 42）：老板要求榜单有用的逐条收藏，未安装
- 2027-01-02 追加 marketingskills（核心 43）：老板要求榜单有用的逐条收藏，未安装
- 2027-01-02 追加 paperclip（核心 44）：老板要求榜单有用的逐条收藏，未安装
- 2027-01-02 追加 multica（核心 45）：老板要求榜单有用的逐条收藏，未安装
- 2027-01-02 追加 BrowserSkill（核心 46）：老板发来链接点选收藏并转 Luna，未安装
- 2027-01-02 复核 gemini-api-cli：老板再次发来点选收藏，已在库中（2026-12-12 首次收藏）不重复编号，条目补详细说明，未安装、媒体能力需付费 key
- 2027-01-02 追加 SkillOpt（核心 47）：老板发来链接点选借鉴使用并收藏，未安装
- 2027-01-02 追加 OpenMontage（核心 48）：老板发来链接点选收藏，未安装，AGPL-3.0 注意商用开源义务
