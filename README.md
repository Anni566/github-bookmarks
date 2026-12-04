# GitHub 收藏 · 核心 9

从 X 上介绍开源项目的帖子里精选出来的仓库（外加老板自己在 GitHub 上点选的），每个都写清了「为什么存、什么时候用」。
完整候选有 35 个，索引另存保管；这里只放核心，避免收藏夹变仓库清单。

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

### [Playwright](https://github.com/microsoft/playwright)
微软出品的浏览器自动化框架，能让 Agent 自己开真实浏览器跑页面、截图验收。
**什么时候用**：理解 Agent 如何操作浏览器、做网页自动化和页面验收时。

### [ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill)
给编程 Agent 用的本地视频剪辑技能包（42 个 ffmpeg 工具）：剪切、字幕、改比例、导各平台格式，全程本地、无 API Key。被两条不同的帖子重复推荐。
**什么时候用**：以后做公司宣传视频、口播成片时，让 Agent 直接剪。

## 学习

### [cookbook](https://github.com/google-gemini/cookbook)
Google 官方的 Gemini API 教程与示例合集，从模型调用到图片生成、语音、联网搜索、工具调用都有现成代码。
**什么时候用**：学 Gemini API、找某个功能的调用写法时，照着抄就能跑。

### [MiniMind](https://github.com/jingyaogong/minimind)
从零训练一个 64M 参数小语言模型的完整项目，代码量小、链路完整。
**什么时候用**：想搞懂大模型到底是怎么训出来的时候，跟着它走一遍。

## 工具

### [whisper](https://github.com/openai/whisper)
OpenAI 的本地语音转文字，离线运行、不用 API Key，模型从小到大六档可选。
**什么时候用**：会议录音、访谈录音转文字稿，数据不出本机。

### [LocalSend](https://github.com/localsend/localsend)
开源跨平台传文件工具，全平台版 AirDrop：设备连同一个局域网就能互传，不用联网、不用服务器中转，iPhone、安卓、Windows、Mac、Linux 全支持，10 万星的成熟项目。
**什么时候用**：iPhone 和 Windows 电脑之间传照片、大文件时，替代微信文件传输助手和数据线；办公室几台设备互传也行。

---

来源帖（2026-11-29 至 12-01）：
- Leo @double_burger_2《给 Agent 的 17 个前端开源仓库》https://x.com/double_burger_2/status/2127367679514394754
- 阿蔺 @alin_zone《谷歌 4 个官方开源项目》https://x.com/alin_zone/status/2127672655109382497
- AI实践笔记 @AIPracticalNote https://x.com/AIPracticalNote/status/2127282758355718195
- Kunal @kunal_twts《AI 剪视频开源全套》https://x.com/kunal_twts/status/2127045483290153329
- 2026-12-04 追加 LocalSend：老板在 GitHub 上自己看到，点选收藏
