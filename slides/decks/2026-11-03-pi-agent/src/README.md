# 一句话，到一次提交：Pi 的实现

状态：正式发布，参与 GitHub Pages 构建。[在线播放](https://cycleccc.github.io/notes/2026-11-03-pi-agent/#/1)。

主讲 13 页，建议 25–35 分钟，另有 5 页可选附录。主线只有一条：**一次请求在 Pi 里怎么走完**——上下文、消息、模型、工具管道、循环、会话、扩展、边界。每页一个机制，配一张职责图，不做概念铺垫。

Harness 指模型外围组织工作过程的运行系统。模型负责生成下一步，Harness 负责把输入、工具和结果接起来。每页 Markdown 注释保留讲者备注与来源，按 `p` 进入讲者模式。

## 本地运行

使用 Slidev 53.0.0，需要 Node.js 22.12+、pnpm 10.22.0。本稿使用独立 workspace。

```bash
cd slides/decks/2026-11-03-pi-agent/src
pnpm install --frozen-lockfile
pnpm dev --port 3030
```

预览地址：<http://localhost:3030/>。生产构建使用 `pnpm build`，输出到 `slides/dist/2026-11-03-pi-agent/`。网站发布时设置 `SITE_BASE=/notes`。PDF 导出使用 `pnpm run export`，PDF 不保留交互。

如果本机默认 pnpm 8，可使用 `pnpm dlx pnpm@10.22.0 install --frozen-lockfile` 安装，避免重写锁文件。

## 讲解路线

| 页码 | 环节 | 内容 |
| --- | --- | --- |
| 1 | 开场 | 一句话到一次提交，约定 Harness 的含义 |
| 2 | 全景 | 三层结构与八个环节，依赖只能从上往下 |
| 3 | Context | system prompt 是最前面的 system message；当前 branch、tool 定义与 skill 目录组装成本轮输入 |
| 4 | Message | 内层八种角色，外层只翻译成模型认识的四种 |
| 5 | 模型 | 适配层统一接口，流式返回与结束原因 |
| 6 | Tool | 名称定位、参数校验、调用 ID、前置 hook、错误即 message、输出截断 |
| 7 | 循环 | 什么时候继续、什么时候结束；停止原因与两种干预 |
| 8 | 真实运行 | 已保存的 Pi 核心运行记录，核对结果回注 |
| 9 | Session 与 Context | 本轮输入从哪里来；截断、组装、compaction、分支摘要四层 |
| 10 | Session 分支 | 只追加的 session 树，换 branch 不回滚磁盘 |
| 11 | Event 与 Extension | subscribe 只能观察，extension 可以干预；决策点 event |
| 12 | 权限边界 | Pi 没有内建权限系统，tool 权限等于启动用户，边界来自运行环境 |
| 13 | 收束 | 回扣开场：八个环节就是 Harness |
| 14–18 | 附录 | 内置八把 tool、能力从哪来怎么被选中、修复前后实际用例、四款产品公开设计、来源与课后阅读 |

## 动画与演讲控制

讲者 notes 按“本页目标、按画面讲、关键一句、过渡、来源备查”组织。点击 1 指进入该页后的第一次推进，初始画面不计点击。

- 第 2–12 页使用 `MechanismDiagram` 职责图，按点击逐层显露节点与连线；系统开启“减少动态效果”时直接呈现结果。
- 第 8 页 `PiRuntimeProof` 按已保存记录推进五个状态，页面不执行本机命令。
- 第 14 页列出 Pi 内置的八把 tool，第 6 页右下角有跳转链接。
- 第 15 页对比 tool、MCP、skill 与 extension，第 11 页右下角有跳转链接。
- 第 16 页用代码变形，并在浏览器实际计算四个用例。
- 第 17 页 `ProductLens` 没有方向键分步动画，用鼠标点击产品按钮切换。

## 离线演示

第 16 页使用代码变形，并在浏览器实际计算四个用例，不调用模型或本机工具。

```bash
node demo/check.mjs before
node demo/check.mjs
```

前者预期 2/4 通过、退出码 1；后者 4/4 通过、退出码 0。代码前后版本分别保留在 `demo/parser.before.mjs` 与 `demo/parser.mjs`。

## Pi 核心循环实验（第 8 页）

这是与模型服务断开的真实 Pi 核心运行：发布包 `@earendil-works/pi-agent-core@1.4.0` 负责循环与工具调度，`scriptedStream` 预设模型回复，三个精简自定义工具负责临时文件读写和 Node 测试。它不是完整 Pi CLI 自主修复，也不是其内置工具的逐字实现。

```bash
pnpm --dir demo/pi-runtime install --frozen-lockfile --ignore-scripts
pnpm --dir demo/pi-runtime demo
```

需要 Node.js 22.19+。第一次安装需要网络；依赖就绪后运行不需要网络、模型或 API Key。每次新建临时目录，保留完整 `report.json`，不改动仓库中的 parser。脚本断言：四次工具执行、五次模型边界调用、调用 ID 与结果对应、失败输出进入下一次输入、复测通过和最终文件差异。

第 8 页读取已保存的 `demo/pi-runtime/result.json`，不在网页执行命令。更新记录可运行 `node demo/pi-runtime/run.mjs --record`，然后重新构建。模型回复与工具实现的边界必须随演示一起说明：这个实验验证运行机制，不验证模型的自主规划能力。

版本口径：演示固定在 1.4.0，Pi 当前已更新到 1.9.x，机制未变。

## 真实 Pi 演示准备

第 8 页之后切换的任务需要已经安装 Pi 并配置可用模型。以下 PowerShell 命令创建唯一临时目录，复制失败版本与验收脚本，且不修改仓库里的完成版本：

```powershell
$piDemoDir = Join-Path $env:TEMP ('pi-sharing-' + [guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path (Join-Path $piDemoDir 'demo') | Out-Null
Copy-Item -LiteralPath './demo/parser.before.mjs' -Destination (Join-Path $piDemoDir 'demo/parser.mjs')
Copy-Item -LiteralPath './demo/check.mjs' -Destination (Join-Path $piDemoDir 'demo/check.mjs')
Set-Location -LiteralPath $piDemoDir
git init
git add demo
git -c user.name=Demo -c user.email=demo@example.invalid commit -m '演示初始状态'
pi
```

临时仓库的初始提交仅用于现场查看 diff。完整提示词如下，复制到真实 Pi 中观察工具调用和输出：

```text
先阅读 demo/parser.mjs 和 demo/check.mjs。
运行 node demo/check.mjs，解释实际失败原因。
只修改 demo/parser.mjs，不修改验收脚本。
undefined、null、空字符串应返回空字符串，
普通输入仍去除首尾空白。
重跑验收，并展示实际输出和修改 diff。
不要安装依赖、调用网络或修改其他文件。
```

执行环境权限需要单独配置，自然语言中的范围要求不构成沙箱。不要给演示目录放入凭据。

模型调用不可用时，使用第 8 页真实 Pi 核心实验与第 16 页本地断言继续讲解。全部引用及核对边界见 [sources.md](sources.md)。
