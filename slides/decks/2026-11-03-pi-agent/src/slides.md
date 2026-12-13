---
theme: default
title: Pi Agent：一句话，到一次提交
author: 内部技术分享
colorSchema: dark
aspectRatio: 16/9
transition: fade-out
mdc: true
routerMode: hash
layout: default
class: talk-cover
fonts:
  provider: none
---

<div class="cover-eyebrow">PI AGENT · IMPLEMENTATION WALKTHROUGH</div>

<h1 class="cover-title">一句话，<br>到一次<span>提交</span></h1>

<div class="cover-deck">以 Pi 为例，拆开 Coding Agent 的实现</div>
<div class="cover-signature">上下文 · 消息 · 模型 · 工具管道 · 循环 · 会话 · 扩展</div>

<!--
**本页目标｜约 1 分钟**

开场直接给结论：今天不讲概念，直接看 Pi 的实现。

**开场可以这样说**

“我们在终端里打一句话，几秒后代码被改好、测试跑过。中间发生了什么？今天不讲抽象概念，直接拆 Pi 的实现：一次请求从进入会话，到组装上下文、调用模型、执行工具、回到模型，直到落盘。”

先约定一个词：Harness 指模型外围组织工作过程的运行系统。模型负责生成下一步，Harness 负责把输入、工具和结果接起来。

**过渡**

“先看 Pi 把这件事拆成了哪几层、哪几个环节。”

**来源备查，不用念**

来源：Pi 官方 how-pi-works.md；固定版本 agent-loop.ts。
-->

---
name: overview
class: talk-diagram
clicks: 3
---

<h1>全景：三层结构与八个环节</h1>
<div class="slide-lead">一次请求从进入会话到落盘，依次经过下面八个环节。</div>

<MechanismDiagram kind="architecture" :step="$clicks" />

<div class="stage-chips">
<span>① 上下文</span><span>② 消息</span><span>③ 模型</span><span>④ 工具管道</span><span>⑤ 结果</span><span>⑥ 循环</span><span>⑦ 会话</span><span>⑧ 扩展</span>
</div>

<div class="map-foot">依赖只能从上往下：去掉上层，下层仍然可以单独使用。</div>

<!--
**本页目标｜约 2 分钟**

给出全篇地图，后面每一页对应其中一个环节。

**按画面讲**

- 初始，pi-coding-agent：“工具、会话、扩展都在这一层，是具体业务。”
- 点击 1，pi-agent-core：“消息、循环、运行事件在这一层，是通用引擎。”
- 点击 2，pi-ai：“模型与提供商适配在这一层，只管怎么调模型。”
- 点击 3，pi-tui：“终端界面是独立基础设施，不在每次模型调用的必经路径上。”

**关键一句**

依赖只能从上往下。去掉上层，下层还能单独用：只用 pi-ai 可以调模型，只用 core 可以跑自己的 Agent。这也是判断分层是否被污染的试金石。

**过渡**

“第一个环节：模型到底能看到什么。”

**来源备查，不用念**

来源：固定版本各包 README；官方 how-pi-works.md。
-->

---
name: context
class: talk-diagram
clicks: 4
---

<h1>上下文：先决定模型能看到什么</h1>
<div class="slide-lead">规则、目标、观察结果和工具定义，在这里组装成本轮输入。</div>

<MechanismDiagram kind="context" :step="$clicks" />

<div class="fact-list">
<div>系统提示词由基础人设、上下文文件、技能目录拼装而成，技能全文按需加载。</div>
<div>历史只取当前分支，其他分支不进入本轮输入。</div>
<div>组装后经过裁剪与注入，再翻译成模型认识的消息格式。</div>
</div>

<!--
**本页目标｜约 2 分 30 秒**

讲清“本轮输入”是怎么拼出来的，这是最容易被忽略、也最影响结果的一步。

**按画面讲**

- 初始，规则：“长期约定，比如项目规范、构建命令。”
- 点击 1，目标：“用户这次要解决的问题。”
- 点击 2，观察：“已经读到的代码和测试结果。”
- 点击 3，工具定义与本轮上下文：“可采取的动作也一起进入输入；上下文在这里筛选、排序、转换。”
- 点击 4，模型：“模型只看到本轮输入，看不到整个会话。”

**关键一句**

模型的表现，很大程度由这一步决定。同样一个模型，输入里有没有项目规范、有没有工具定义、有没有上一次失败输出，结果完全不同。

**边界说明**

裁剪与翻译分两步：前者处理“留哪些消息”，后者处理“怎么变成模型认识的三种消息”。细节以固定版本源码为准。

**过渡**

“这些内容进入输入之前，先要变成消息。”

**来源备查，不用念**

来源：官方 how-pi-works.md 的 Context 一节；固定版本 packages/agent/README.md 的 Message Flow。
-->

---
name: messages
class: talk-diagram
clicks: 3
---

<h1>消息：模型只认识三种</h1>
<div class="slide-lead">功能层要七种，模型层只要三种；翻译发生在最后一次调用之前。</div>

<MechanismDiagram kind="messages" :step="$clicks" />

<div class="fact-list">
<div>内层消息字段丰富，服务界面、持久化和可见性控制。</div>
<div>外层只有 user、assistant、toolResult，翻译有损、单向、最后一刻发生。</div>
</div>

<!--
**本页目标｜约 2 分钟**

解释为什么会有“两层消息”，以及工具请求和结果怎样靠调用 ID 对上。

**按画面讲**

- 初始，user：“用户的目标进入历史。”
- 点击 1，assistant：“模型返回工具请求，带调用 ID。”
- 点击 2，toolResult：“工具结果用同一个 ID 关联回请求。”
- 点击 3，下一轮：“目标、已有消息和新结果一起，构成下一轮输入。”

**关键一句**

数据结构要同时照顾两个读者：模型只要三种标准消息，功能层需要更丰富的字段。设计时不要为了协议方便提前把数据拍扁，一旦拍扁，界面和持久化就拿不回结构。

**过渡**

“消息准备好了，接下来是真正发起调用。”

**来源备查，不用念**

来源：固定版本 message-types.md 与 packages/agent/README.md。
-->

---
name: model
class: talk-diagram
clicks: 2
---

<h1>模型调用：一个循环接多个提供商</h1>
<div class="slide-lead">适配层只约定输入和输出，不规定中间怎么实现。</div>

<MechanismDiagram kind="adapter" :step="$clicks" />

<div class="fact-list">
<div>回复是流式的：开始、增量更新、结束，各发一次事件。</div>
<div>回复里除了文字，还可能有工具请求；结束原因由一个字段标记。</div>
<div>每次调用都记录用量与成本。</div>
</div>

<!--
**本页目标｜约 2 分钟**

说明为什么需要适配层，以及模型返回了什么。

**按画面讲**

- 初始，Agent 循环：“循环只管上下文和工具，不关心具体供应商。”
- 点击 1，pi-ai：“适配层提供统一接口。”
- 点击 2，多个提供商：“各家的消息格式、流式方式、思考参数都不一样，由适配层翻译。”

**关键一句**

模型只是提出请求，它不碰环境。返回内容里有文字，也可能有工具调用；结束原因可能是正常结束、还要继续、出错或被取消。

**过渡**

“拿到工具请求之后，真正的动作才开始。”

**来源备查，不用念**

来源：固定版本 packages/ai 与 packages/agent/README.md 的 Event Flow。
-->

---
name: pipeline
class: talk-diagram
clicks: 3
---

<h1>工具系统：一次调用要穿过校验、钩子与执行</h1>
<div class="slide-lead">名称定位实现，参数按 Schema 校验，调用 ID 把结果关联回请求。</div>

<MechanismDiagram kind="contract" :step="$clicks" />

<div class="fact-list">
<div>校验之后、执行之前有前置钩子，可以拦截或改写这次调用。</div>
<div>失败不会打断循环：异常被编码成一条带错误标记的结果交回模型。</div>
<div>输出会被截断，避免一条命令的输出撑爆上下文。</div>
</div>

<!--
**本页目标｜约 2 分 30 秒**

把“调用工具”从一个函数调用，纠正成一条受控管道。

**按画面讲**

- 初始，name：“按名称找到已注册的实现。”
- 点击 1，path：“参数按 Schema 校验，不合法就不执行。”
- 点击 2，id：“调用 ID 用来把请求和结果对上。”
- 点击 3，execute：“由宿主执行真实动作，模型不直接碰环境。”

**关键一句**

错误信息写得越具体，模型纠错能力越强。只回“查询失败”，模型只能瞎猜；告诉它“表不存在，库里只有三张表”，它马上知道换表名。

**边界说明**

完整管道在前后还各有一步：参数预处理和后置钩子（可修改结果）。本页只保留主干。

**过渡**

“工具结果回来了，循环怎么决定要不要继续？”

**来源备查，不用念**

来源：固定版本 agent-loop.ts 的 prepareToolCall 与 executePreparedToolCall；packages/agent/README.md 的 Tools 与 Error Handling。
-->

---
name: loop
class: talk-diagram
clicks: 4
---

<h1>循环：什么时候继续，什么时候结束</h1>
<div class="slide-lead">一个 turn 是一次模型调用加一批工具；一次完整运行是多个 turn。</div>

<MechanismDiagram kind="loop" :step="$clicks" />

<div class="fact-list">
<div>结束原因可能是正常完成、出错或被取消。</div>
<div>运行中可以插话：等这一批工具跑完再注入。</div>
<div>也可以追加：Agent 本来要停时，再跑一轮。</div>
</div>

<!--
**本页目标｜约 2 分钟**

讲清循环的停止条件与两种干预方式。

**按画面讲**

- 初始，上下文：“目标和已有的观察结果。”
- 点击 1，模型：“生成下一步。”
- 点击 2，工具执行：“宿主产生真实动作。”
- 点击 3，结果消息：“内容、输出或错误，回到上下文。”
- 点击 4，本轮结束：“没有新的工具请求，这一轮就结束。”

**关键一句**

决策外包给模型输出，代码只做最简单的信号判断。内核只有十几行，产品功能是按需叠加上去的。

**过渡**

“这套循环跑起来是什么样？用真实 Pi 核心跑一遍。”

**来源备查，不用念**

来源：固定版本 agent-loop.ts 与 packages/agent/README.md 的 Steering and Follow-up。
-->

---
name: runtime
class: talk-runtime
clicks: 4
---

<h1>真实运行：核对结果是否回到下一次输入</h1>
<PiRuntimeProof :step="$clicks" />

<!--
**本页目标｜约 3 分钟**

用真实 Pi 核心验证机制：工具结果确实回到了下一次输入。

**先说明实验边界**

“这里是已保存的本地运行记录。Pi core 负责调度，模型回复由脚本预设，read、edit、bash 是精简自定义教学工具。文件读写和测试真实发生在独立临时目录。”网页本身只展示记录。

补一句版本口径：“这是核对时的版本，Pi 当前已更新到 1.9.x。演示用固定依赖复现，机制没有变。”

**按五个状态讲**

- 初始，读取实现：“返回真实文件内容，脚本检查下一次调用确实拿到了它。”
- 点击 1，复现报错：“失败输出也进入下一次输入。”
- 点击 2，执行修改：“临时文件真正改变。”
- 点击 3，再次验证：“同一组验收重跑通过。”
- 点击 4，本轮结束：“五次模型边界调用、四次工具执行，最后收到结束事件。”

**关键一句**

这个实验验证的是参数校验、工具执行和结果回注，没有验证模型的自主规划或纠错。

**操作与衔接**

如果听众要求复现，可在本稿源码目录运行 `pnpm --dir demo/pi-runtime demo`，无需模型。运行失败就保留报错，继续展示已保存记录。

**来源备查，不用念**

来源：demo/pi-runtime/run.mjs、result.json、独立 pnpm-lock.yaml。
-->

---
name: session
class: talk-diagram
clicks: 2
---

<h1>会话与上下文：本轮输入从哪里来</h1>
<div class="slide-lead">会话记录是完整的；本轮上下文是筛选和压缩之后的结果。</div>

<MechanismDiagram kind="session" :step="$clicks" />

<div class="fact-list">
<div>接近窗口上限时自动压缩：从最新消息往回找切点，保留近期内容。</div>
<div>摘要是结构化模板：目标、约束、进度、关键决策、下一步。</div>
<div>原始条目不删除，只是在后续请求里被摘要替换。</div>
</div>

<!--
**本页目标｜约 2 分 30 秒**

讲清会话记录与本轮上下文的区别，以及压缩怎么做。

**按画面讲**

- 初始，会话记录：“一行一个条目，每个条目有 ID 和父 ID。”
- 点击 1，选择与转换：“取当前分支，应用摘要，保留近期消息。”
- 点击 2，本轮上下文：“这才是真正送进模型的内容。”

**关键一句**

切点从最新消息往回累加，保留最近的上下文，因为越近的内容越关键。摘要用固定模板，让模型每个维度都必须填一遍。

**过渡**

“既然记录是完整的，能不能退回去换个思路？”

**来源备查，不用念**

来源：官方 sessions.md、compaction.md、session-format.md。
-->

---
name: branch
class: talk-diagram
clicks: 3
---

<h1>会话分支：换分支只移动当前位置</h1>
<div class="slide-lead">会话是一棵只追加的树；旧分支保留，离开时可以生成摘要。</div>

<MechanismDiagram kind="branch" :step="$clicks" />

<div class="fact-list">
<div>旧分支不会被删除，离开时可以生成摘要带进新分支。</div>
<div>切换模型、调整思考级别也记录成节点，回退时状态自动回到当时的样子。</div>
</div>

<div class="bottom-note">最容易踩的坑：换分支不会回滚已经写进磁盘的文件。</div>

<!--
**本页目标｜约 2 分钟**

讲清会话树的价值和边界。

**按画面讲**

- 初始，共同起点：“读取与复现是两条分支共有的。”
- 点击 1，方案 A：“一条路线走到测试。”
- 点击 2，方案 B：“换个思路，从起点长出另一条分支。”
- 点击 3，磁盘状态：“文件状态要另外管理。”

**关键一句**

树形加只追加，实现的是“不丢数据的回退”。代价是存储，但换来的是可以随时换思路而不破坏历史。

**过渡**

“机制讲完了。想给 Pi 加能力，挂在哪里？”

**来源备查，不用念**

来源：官方 sessions.md 与 session-format.md。
-->

---
name: events
class: talk-diagram
clicks: 3
---

<h1>事件与扩展：观察与干预的两条通道</h1>
<div class="slide-lead">订阅只能观察，扩展可以干预；差别在于 Agent 等不等你的返回值。</div>

<MechanismDiagram kind="events" :step="$clicks" />

<div class="fact-list">
<div>订阅只能观察：渲染界面、记日志、转发事件。</div>
<div>扩展可以干预：拦工具、改上下文、换提示词，Agent 会等你的返回值。</div>
<div>工具执行前后、发给模型之前，这几个决策点只有扩展能收到。</div>
</div>

<!--
**本页目标｜约 2 分钟**

回答最实际的问题：想加审计、加拦截、改上下文，挂在哪里。

**按画面讲**

- 初始，Agent 运行：“文字和工具调用在同一次运行里产生。”
- 点击 1，运行事件：“开始、更新、结束，各发一次。”
- 点击 2，界面与日志：“只读消费，适合展示和记录。”
- 点击 3，扩展钩子：“按契约参与流程，可以改变结果。”

**关键一句**

判断用哪条通道，只问一句：你的代码要不要改变 Agent 的行为。要就写扩展，不要订阅就够了。

**边界说明**

扩展运行在 Agent 进程内，拥有与宿主相同的权限；事件名与能力随版本变化。

**过渡**

“最后一件事：这些动作的边界在哪里。”

**来源备查，不用念**

来源：固定版本 packages/agent/README.md 的 Event Types 与 Extensions。
-->

---
name: boundary
class: talk-diagram
clicks: 2
---

<h1>权限边界：Pi 靠运行环境限权</h1>
<div class="slide-lead">模型请求要经过执行策略，最终受环境隔离限制。</div>

<MechanismDiagram kind="boundary" :step="$clicks" />

<div class="fact-list">
<div>默认以启动它的用户权限运行，不会每次调用都弹窗确认。</div>
<div>项目里的文件、命令输出和模型回复都可能夹带指令，属于外部数据，需要独立检查权限。</div>
<div>要真正的边界，只能靠容器、虚拟机或策略沙箱。</div>
</div>

<!--
**本页目标｜约 2 分钟**

把安全边界讲清楚，避免听众以为“提示词里说了只改这个文件”就安全了。

**按画面讲**

- 初始，模型请求：“提示里的约定只能指导行为，起不到强制作用。”
- 点击 1，执行策略：“允许、拒绝或批准，取决于实现和配置。”
- 点击 2，真实环境：“文件、进程、网络，最终由环境隔离限制影响范围。”

**关键一句**

看转录、用信任机制、审查改动，都替代不了隔离。真正的边界是限制它能访问和影响的范围。

**过渡**

“回到开头，一句话到一次提交。”

**来源备查，不用念**

来源：官方 security.md 与 containerization.md。
-->

---
name: closing
class: talk-finale
clicks: 2
---

<div class="section-label">回到开头</div>
<h1>理解一个 Agent，<br>问五个<span>问题</span>。</h1>

<div class="five-questions" v-click="1">
<span>谁决定下一步</span>
<span>工具怎么被管住</span>
<span>上下文怎么控</span>
<span>权限怎么限</span>
<span>状态怎么存</span>
</div>

<div class="finale-proof" v-click="2">同一个循环，嵌进不同的产品；能走多远，取决于模型、工具与证据。</div>

<!--
**本页目标｜约 1 分 30 秒**

收束全篇，给听众一个可复用的判断框架。

**按画面讲**

- 初始：“今天我们沿一次请求走完了八个环节。”
- 点击 1，五个问题：“以后看任何这类项目，问这五个问题就够了：谁决定下一步、工具怎么被管住、上下文怎么控、权限怎么限、状态怎么存。”
- 点击 2：“同一个循环可以嵌进不同的产品，Pi 走的是核心加扩展的路线，OpenCode 这类更偏配置开箱即用。”

**结束可以这样说**

“先抓住这条链路，再看 Skills、MCP、多 Agent，就知道它们补在哪个位置。”

主讲到此结束，停下来接提问。后面三页是按需使用的附录。
-->

---
name: evidence
transition: none
clicks: 1
---

# 附录：修复前后的实际用例

<div class="evidence-stage">
<div>
<p class="muted small">按下一步，观察代码与结果一起变化</p>

````md magic-move {duration:600}
```js
export function parse(input) {
  return input.trim();
}
```
```js
export function parse(input) {
  return (input ?? '').trim();
}
```
````

</div>
<ParserChecks :fixed="$clicks > 0" />
</div>
<p class="diagram-caption">测试确认约定行为，diff 确认修改范围。</p>

<!--
**本页用途｜可选，约 1–2 分钟**

有人追问“修复前后究竟有什么不同”时使用。

**按画面讲**

- 初始：“右侧在浏览器实际计算四个输入。undefined、null 抛错，空字符串和普通字符串通过，所以是 2/4。”
- 点击 1：“先用 ?? 把空值变成空字符串，再 trim，四个输入均符合期望。”

“这四个断言只证明约定输入的行为，不能据此声称任何类型输入都已覆盖。”

**衔接**

验证问题回答完即可回到提问。
-->

---
name: products
transition: none
---

# 附录：四款产品的公开设计

<ProductLens />

<!--
**本页用途｜可选，约 1–2 分钟**

有人想进一步比较产品时使用。

**操作与讲法**

本页没有方向键分步动画。用鼠标点击页内的产品按钮切换，方向键会翻页。只切换听众问到的产品。

**边界**

不做能力排他性排名，不推断闭源实现。图中箭头表示职责关系，不表示精确时序。
-->

---
name: sources
transition: none
---

# 附录：来源与课后阅读

<div class="reading-grid">
<div>
<span class="reading-tag">只看实现</span>
<b>How Pi Works</b>
<b>agent-loop.ts</b>
<b>message-types.md</b>
<em>官方对循环、上下文、会话与扩展的概述，加上源码入口。</em>
</div>
<div>
<span class="reading-tag">想改能力</span>
<b>工具系统</b>
<b>事件驱动</b>
<b>定义工具</b>
<b>事件监听</b>
<em>工具怎么被管住，能力挂在哪个环节。</em>
</div>
<div>
<span class="reading-tag">想落地</span>
<b>环境部署</b>
<b>模型配置</b>
<b>准备上线</b>
<em>先跑通，再判断内网模型能不能接，最后封装成服务。</em>
</div>
</div>

<ul class="source-list mt-6">
<li><a href="https://www.dgzhuya.com/">冬瓜的 Pi Agent 教程</a><span>17 章双轨：源码学习 + 实战上手</span></li>
<li><a href="https://github.com/earendil-works/pi">Pi 源码与官方文档</a><span>agent-loop.ts、message-types.md、sessions.md、security.md</span></li>
</ul>

<p class="muted small mt-6">教程基于 Pi v0.80.2 / v0.83.0，机制仍然成立；API、事件名与默认值以官方文档和源码为准。</p>

<!--
**本页用途｜可选，约 1 分钟**

作为会后阅读和问答查证入口，不逐条朗读链接。

**可以这样介绍**

“想看实现，直接读官方的 How Pi Works 和 agent-loop.ts。想改能力，看工具和事件。想落地，看环境、模型配置和上线。”

**操作**

只有听众追问某项依据时，才点击对应链接。
-->
