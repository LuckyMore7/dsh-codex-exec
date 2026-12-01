# Changelog

## 0.4.1

- 0.4.0 的修法不够：它拿 `DSH_INSTALL_DIR` 当唯一锚点，而实测发现工具处理器执行时
  **这个变量是空的**（`host packages not resolvable ...; DSH_INSTALL_DIR=(unset)`），
  于是仍然降级成「子会话：未创建」。
  改成按候选锚点依次尝试，第一个能让三个包全部解析成功的胜出：
  ①`DSH_INSTALL_DIR`（存在时最快）②从本模块自身路径逐级向上走 12 层
  ③`<可执行文件目录>/resources/app.asar/dsh`。
  不再手写「必须有 node_modules/@deepseek-ai」这种判断 —— 交给 Node 自己的
  向上查找，锚点只要落在安装树内部就够。三个包必须全部 resolve，否则整组放弃，
  避免拿半套模块去建子会话。

## 0.4.0

- 修复「子会话：未创建」。`lib/child.js` 原来用裸 `import('@deepseek-ai/dsh-llm')`
  加载宿主包，而这几个包只随 DSH 本体发布、不在 profile 的 `node_modules` 里，所以每次都
  `Cannot find package '@deepseek-ai/dsh-llm' imported from ...\dsh-codex-exec\lib\child.js`，
  Codex 的执行过程没地方镜像，工具卡只显示结果。
  改法：以 `DSH_INSTALL_DIR`（DSH 自己导出的、指向 `@deepseek-ai/dsh` 安装目录的环境变量）
  为锚点建 `createRequire`，把三个包 resolve 成绝对 `file://` URL 再动态 import。
  这样绕开了「插件目录里没有宿主包」的问题，也不依赖 profile 的扁平化布局。
  解析只在 DSH 的 Electron 运行时里成立（它认识 `app.asar`），纯 node 下仍会失败并降级成
  纯工具卡 —— 那正是原来的行为，所以不会因为这次改动把插件搞挂。

## 0.3.9

- 只读角色（reviewer / planner）的提示词重写。在 read-only 沙箱下，Codex 会把提示词里的
  英文「Do not modify any file」或「read-only」读成「文件系统不可访问」，于是连 `dir`
  都不跑，直接回「无法读取」。更麻烦的是它不稳定：同样提示词 3 次里会有 1 次自我退缩。
  改法分两层：①用中文正面陈述「你可以随意读」；②加一条硬性流程「第一步必须真的运行
  一条查看命令才能回答」。改完连测 3/3 全对。写权限约束仍由 `writable: false` 强制
  `-s read-only` 保证，不靠提示词。

## 0.3.8

- Windows 上强制 `-c windows.sandbox="unelevated"`：`~/.codex/config.toml` 里的
  `[windows] sandbox = "elevated"`（Codex 桌面版写入的默认值）会让 `workspace-write` 下的
  统一执行器起不来，每条命令都返回
  `Failed to create unified exec process: orchestrator_helper_exit_nonzero: setup helper exited with status Some(1)`。
  症状是 Codex 能正常回话，但读/写任何文件都失败，很容易被误判成模型能力问题

## 0.3.7

本仓库从 `LemonServer/dsh-codex-exec` 0.3.6 fork，改动集中在 Windows 本机可用性。

- 新增 `proxy` 配置项：spawn codex 时注入 `HTTPS_PROXY` / `HTTP_PROXY` / `ALL_PROXY`，并自动把
  `localhost,127.0.0.1,::1` 并入 `NO_PROXY`。此前插件不带代理启动 codex，直连会在
  `workspace routing discovery` 阶段超时，表现为整个调用卡满 `timeoutMs` 后判失败
- README 补充代理章节与失败现象，说明改完配置必须重启 DSH 而不是刷新页面

## 0.3.6

- 默认不再设置超时：`timeoutMs: 0` 时插件不杀进程，工具描述符也不声明 `timeoutMs`，宿主因此不装 deadline，正在工作的 Codex 不会被中途判失败
- 需要预算时在配置或单次调用里给正数，宿主 deadline 与插件看门狗同时生效

## 0.3.5

- `codexCommand` 改为真机探查（绝对路径 → npm 全局 vendor → Codex Desktop 版本目录 → PATH），不再写死绝对路径
- 探查只接受真实 `.exe` 且必须带配套 `code-mode-host.exe`；跳过 `~/.codex/.sandbox-bin` 等暂存目录
- 选择器状态按 DSH 会话隔离，切换会话不再串用模型/努力/角色

## 0.3.4

- 子会话里每条 Codex 进度消息各占一个 step，原生子会话界面因此逐条累积，不再出现新消息覆盖旧消息
- `appendAssistant` 自行管理 `step/start` / `step/end`，turn 层不再手工开合 step

## 0.3.3

- 过滤 Codex 的环境警告（`under-development features …`），真实错误仍然保留

## 0.3.2

- `ChildSessionFactory.open()` 暴露 `progress()`；此前调用方的 `child?.progress(event)` 是静默 no-op，事件全部丢失

## 0.3.1

- 命令与输出改为以 assistant 文本呈现（`→ command` / `✓ 输出（exit N）`）；宿主要求 tool/call 与 tool/result 严格配对，不配对的写入会被静默丢弃
- 最终答复去重，只出现一次

## 0.3.0

- 模型列表改读 Codex app-server 的 `model/list`（缓存 5 分钟），`~/.codex/models_cache.json` 与内置列表仅作兜底
- 支持按调用选择 `model` / `effort` / `role`；`reviewer` 与 `planner` 强制只读沙箱
- 输入框工具行选择器（角色 / 模型 / 努力），努力等级按模型各自能力给出
- 建立 git 仓库与 README
