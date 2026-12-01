# DSH_Arknights_Loding-user_interface

| English |
A PRTS-themed boot screen and skin for DeepSeek Harness: black curtain → warm "technical archive" authorization gate → PRTS diamond reveal → main UI, plus a matching title bar, sidebar, background music, and a "thinking" diamond.

Main UI	Title bar menu
PRTS main UI	Title bar menu
What this is
A standard DSH bundle: package.json declares dsh.bundle.patch → cordis.patch.yml. Install it, restart DSH, done. It only changes the look and the boot animation — it does not touch models, tools, permissions, or sessions.

Features
Boot sequence: full cold-start animation (authorization gate → PRTS video → main UI), skippable via SKIP or Esc.
Wake-up BGM: loops on the gate screen, stops as soon as you confirm.
Main BGM: loops after boot, volume adjustable and remembered in localStorage.
Theresia's voice menu: toggle main BGM, play the Farewell track, adjust volume.
Farewell track: Babel BGM twice plus the letter reverb, then back to main BGM after a minute.
Pause on minimize: audio pauses when the window is hidden, resumes only what was playing.
Title bar controls: five custom controls, the first two keep their native menus.
Sidebar skin: brand sticker plus renamed entries .
Thinking diamond: both status lines are replaced with a diamond animation cut from prts.mp4.
Requirements
DeepSeek Harness 0.2.2 or newer (tested on 0.2.2-rc.5; works on desktop and web profiles)
Node.js ≥ 20 (only for npm test; the runtime comes from DSH)

Install
A. Command line
bash

dsh plugin --profile desktop add github:<your-user>/dsh-PRTS
B. From the DSH UI
Plugins → Add plugin, paste this repository URL (or a local directory), then restart DSH.

C. Manual copy (offline)
Copy lib/ and package.json into C:\Users\<user>\.dsh\profiles\desktop\node_modules\dsh-PRTS\, then append to the profile's cordis.patch.yml:

yaml


- insert:
    - id: dsh-PRTS
      name: dsh-PRTS
You do not need to copy dsh-startup.json: the plugin lays it down as ~/.dsh/dsh-startup.json on first load (it never overwrites an existing file).

⚠️ Conflicts with dsh-startup-screen
This plugin and the upstream dsh-startup-screen share the /dsh-startup/* routes, the #dsh-startup-root mount point, and the ~/.dsh/dsh-startup.json config file. They cannot run together. If the profile already has it, disable that row first:

yaml


- id: dsh-startup-screen
  disabled: true
First run
Browser/Electron autoplay policy requires one user gesture before audio can play: click Reawaken Matrix 01 once.

Configuration
Edit it in Settings → PRTS, or edit ~/.dsh/dsh-startup.json directly and reload the page.

Field	Meaning
mode	always on every launch / session once per session / daily once a day
speed	Animation speed multiplier (default 1)
theme	light warm archive board / dark
gate	Show the authorization gate first (false jumps straight to the video)
videoFile	Boot video inside lib/assets/, default prts.mp4
sharpen	Video sharpening: off / light / heavy
sound	UI sound effects (synthesized with WebAudio, no audio files)
glass	Liquid-glass backdrop (with glassOpacity, glassBlur, glassSaturate)
Identity name, access level, the five authorization captions, and colors are all editable from the settings panel; defaults live in DEFAULTS in lib/index.js.

Uninstall
bash


dsh plugin --profile desktop remove dsh-PRTS
Manual installs: delete node_modules\dsh-PRTS, remove the id: dsh-PRTS insert entry from cordis.patch.yml, and delete ~/.dsh/dsh-startup.json if it did not exist before. Then fully quit and restart DSH.

Layout
代码块


dsh-PRTS/
├─ package.json          # bundle manifest (dsh.bundle.patch / dsh.client)
├─ cordis.patch.yml      # mounts dsh-PRTS and yields the brand slot
├─ dsh-startup.json      # default boot config (copied to ~/.dsh/ on first load)
├─ lib/
│  ├─ index.js           # host: routes, index injection, config read/write
│  ├─ client.js          # client: settings panel, title bar, sidebar, thinking row
│  ├─ splash.js          # boot animation runtime
│  ├─ splash.css
│  └─ assets/            # BGM / video / art (20 files, ~44 MB)
├─ test/smoke.mjs        # smoke test, no DSH required
└─ docs/
Troubleshooting
No boot screen after installing? Check that the profile's cordis.patch.yml really contains id: dsh-PRTS (manual installs need it written by hand) and that dsh-startup-screen is disabled. Look for a [dsh-PRTS] warning in the host log: if the desktop build serves the frontend over file:// + IPC, the host half skips its routes and client.js bootstraps the splash itself.

No music? Click 重新唤醒01矩阵 once, then check DevTools console for 404s (is lib/assets/ complete?).

Black screen? The first frame auto-releases after 9 seconds, so it never locks the window. If it really stays black, delete node_modules\dsh-PRTS and restart to get the stock UI back.

Config mixed up with dsh-startup-screen? Both read ~/.dsh/dsh-startup.json; delete that file when switching back upstream.

Development
bash


npm test        # = node test/smoke.mjs, 20 assertions, no DSH needed
The smoke test drives the host half with a stub ctx / webServer and covers routes, index injection, video Range handling, path-traversal rejection, config read/write, and the first-load config copy.

Compatibility note
The CSS that hides the "thinking" spinner references DSH's hashed build classes (.V4vHZW_runningIcon, …). A DSH upgrade may invalidate those selectors — nothing breaks, but the spinner or ellipsis may reappear; adjust THINKING_STYLE in lib/client.js.

Assets and license
Code: MIT
Audio, video, and image assets belong to their original authors / Hypergryph and are not covered by the MIT license — personal study and demo use only.
The boot sequence derives from the upstream dsh-startup-screen. Thanks to its author.






| 简体中文 |
dsh-PRTS
DeepSeek Harness 的 PRTS 定制启动界面：黑幕 → 暖白「技术档案」授权闸门 → PRTS 菱形揭幕 → 进入主界面，并附带标题栏、侧栏、BGM 与「思考中」菱形的整套皮肤。



主界面	标题栏菜单
PRTS 主界面	标题栏菜单
这是什么
一个标准 DSH bundle（package.json 的 dsh.bundle.patch 指向 cordis.patch.yml）， 装完重启即生效。它只改前端观感与启动动画，不动模型、工具、权限、会话。

功能
启动序列：冷启动播放完整开机动画（授权闸门 → PRTS 视频 → 进入主界面），右上角 SKIP / Esc 可跳过。
唤醒界面 BGM：循环播放，点「重新唤醒01矩阵」确认后立即停止。
主界面 BGM：自动循环，音量可调并写入 localStorage，重启后保留。
特蕾西娅之声下拉：主界面 BGM 播放/暂停、无终寄语、音量滑条。
无终寄语：巴别塔 BGM 两遍 + 信件混响，播完 1 分钟自动切回主界面 BGM。
最小化暂停：窗口最小化时暂停音频，恢复时只继续原本在播的那一项。
标题栏控件：普瑞赛斯之眼 / 重编译阿喃那 / 反演深蓝之树 / 坠入天堂支点 / 特蕾西娅之声。
侧栏定制：品牌贴图、衍生新的突触 / 额外支持树 / 节律性悸动 / 旁支神经簇 / 记忆大厅。
思考中菱形：正在分析请求 / 深度求索中 两处状态行替换为 prts.mp4 的菱形动画。
环境要求
DeepSeek Harness 0.2.2 及以上（在 0.2.2-rc.5 上测试通过；桌面端与 web profile 通用）
Node.js ≥ 20（仅 npm test 需要，运行时由 DSH 提供）
安装
方式 A：命令行（推荐）
bash


dsh plugin --profile desktop add github:<你的用户名>/dsh-PRTS
方式 B：DSH 界面
「插件」→「添加插件」，填本仓库地址或解压后的本地目录，装完重启 DSH。

方式 C：手动复制（离线）
把 lib/、package.json 复制到 C:\Users\<用户名>\.dsh\profiles\desktop\node_modules\dsh-PRTS\，然后在 profile 的 cordis.patch.yml 末尾追加：

yaml


- insert:
    - id: dsh-PRTS
      name: dsh-PRTS
dsh-startup.json 不用手动放：插件首次加载会自动铺到 C:\Users\<用户名>\.dsh\dsh-startup.json（已存在则不覆盖）。

⚠️ 与 dsh-startup-screen 互斥
本插件与上游 dsh-startup-screen 共用 /dsh-startup/* 路由、#dsh-startup-root 挂载点和 ~\.dsh\dsh-startup.json 配置文件，不能同时启用。已装上游的，先在 profile 的 cordis.patch.yml 里关掉它，再重启：

yaml


- id: dsh-startup-screen
  disabled: true
首次启动
浏览器/Electron 的自动播放策略要求至少一次用户交互，BGM 才会出声： 点一次「重新唤醒01矩阵」即可。

配置
装好后在 设置 → PRTS 启动动画 里改；也可以直接编辑 ~\.dsh\dsh-startup.json， 保存后刷新页面即生效。

字段	说明
mode	always 每次启动 / session 每会话一次 / daily 每天一次
speed	启动动画倍速，默认 1
theme	light 暖白档案底板 / dark 暗色
gate	是否先出授权闸门（false 直接放视频）
videoFile	启动视频，位于 lib/assets/，默认 prts.mp4
sharpen	视频锐化：off / light / heavy
sound	界面音效（WebAudio 合成，无音频文件）
glass	液态玻璃背景（配合 glassOpacity / glassBlur / glassSaturate）
完整字段（身份名、权限等级、五步授权文案、配色等）在设置面板里都能改， 默认值见 lib/index.js 的 DEFAULTS。

卸载
bash


dsh plugin --profile desktop remove dsh-PRTS
手动安装的按三步回滚：删 node_modules\dsh-PRTS → 从 cordis.patch.yml 删掉 id: dsh-PRTS 那条 insert → 如果装之前没有 ~\.dsh\dsh-startup.json 就删掉它。 完全退出 DSH 再启动。

目录
代码块


dsh-PRTS/
├─ package.json          # bundle 声明（dsh.bundle.patch / dsh.client）
├─ cordis.patch.yml      # 挂载声明：insert dsh-PRTS + 让出品牌槽位
├─ dsh-startup.json      # 启动界面默认配置（首次加载铺到 ~/.dsh/）
├─ lib/
│  ├─ index.js           # Host：路由、首页注入、配置读写
│  ├─ client.js          # 前端：设置面板、标题栏、侧栏、思考行
│  ├─ splash.js          # 启动动画运行时
│  ├─ splash.css
│  └─ assets/            # BGM / 视频 / 图标贴图（20 个，约 44 MB）
├─ test/smoke.mjs        # 冒烟测试，不启动 DSH
└─ docs/
常见问题
装完没看到启动界面？ 检查 profile 的 cordis.patch.yml 里是否真有 id: dsh-PRTS（方式 C 需要手写）， 并确认 dsh-startup-screen 已关闭。看 Host 日志有没有 [dsh-PRTS] 的 warn： 桌面端若走 file:// + IPC 下发前端，Host 半侧会跳过路由，由 client.js 自举。

BGM 不响？ 先点一次「重新唤醒01矩阵」；再看 DevTools Console 有没有 404（lib/assets/ 是否完整）。

黑屏？ 首屏黑幕超过 9 秒会自动放行，不会永久锁死。若真长时间黑屏，删掉 node_modules\dsh-PRTS 重启即可回到官方界面。

和 dsh-startup-screen 的配置混了？ 两者共用 ~\.dsh\dsh-startup.json，切回上游时删掉该文件即可回到它自己的默认值。

开发
bash


npm test        # = node test/smoke.mjs，20 条断言，不需要启动 DSH
冒烟测试会用假的 ctx / webServer 把 Host 半侧跑起来，验证路由、首页注入、 视频 Range、目录穿越防护、配置读写和首次铺配置。

兼容性提醒
lib/client.js 里隐藏「思考中」转圈动效的样式引用了 DSH 打包后的哈希 class （.V4vHZW_runningIcon 等）。DSH 升级后这些选择器可能失效——不会崩，但转圈/省略号 可能漏出来，届时改 THINKING_STYLE 那一段即可。

素材与许可
代码：MIT
音频/视频/图片素材版权归原作者 / 鹰角网络所有，不在 MIT 授权范围内，仅用于个人学习与展示
启动序列派生自上游 dsh-startup-screen，在此致谢
