# visualstudy-with-ai

这是一个面向自学大学生的可视化教学与科研文献带读 Agent Skill：学知识点时，把教材、课件或复杂概念讲成结构清晰的图文内容与可点击分步演示；读论文或综述时，按环环相扣的论证链带读，每环结论先行、证据可核。

## 效果预览

内置示例 [`skills/visualstudy-with-ai/example.html`](./skills/visualstudy-with-ai/example.html) 是一个可直接双击打开的单文件网页：**「Agent 是怎么用工具的？」**。它用一个具体案例（“README 和 CI 配置里的 Python 版本一致吗？”）分六步走完一轮工具调用循环。页面保持总图不动，每一步只切换高亮；右侧的“上下文”面板随步骤逐条增加，直观展示模型、Agent 程序和工具各自在做什么、循环如何推进、何时结束。

**第 3 步：运行时执行工具，结果进入上下文**

![第 3 步：Agent 程序与工具高亮，上下文面板新增一条工具结果](./docs/demo-03-runtime-runs-tool.png)

<details>
<summary>展开查看第 2 步和第 6 步</summary>

**第 2 步：模型请求调用工具**（模型只输出请求，此刻文件还没被读）

![第 2 步：大模型与 Agent 程序高亮，上下文面板新增模型的工具调用请求](./docs/demo-02-model-asks-tool.png)

**第 6 步：模型给出最终回答，循环结束**（上下文共 6 条，已调用模型 3 次）

![第 6 步：模型、Agent 程序与用户高亮，上下文面板显示全部 6 条记录](./docs/demo-06-loop-ends.png)

</details>

示例里的说法对照过官方文档，与 OpenAI [Function calling](https://developers.openai.com/api/docs/guides/function-calling) 和 Anthropic [Tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works) 文档描述的工具调用循环一致：模型发起工具调用，应用程序执行并把结果交回模型，循环往复，直到模型给出最终回答。

## 它能做什么

**学知识点时（知识教学）**

- **按学习卡点选图，不强凑形式**：对象职责不清画全貌图/结构图，过程顺序不明做可点击分步流程，概念易混做同维度并排对照，公式或代码做局部高亮与逐段拆解，参数影响做有模型的交互演示。
- **稳定总图 + 真实状态变化**：分步演示保持总图位置稳定，支持上一步/下一步与回退还原，不只换文字说明，而是突出当前对象和连接并同步展示数据移动、状态变更、推导新增或控制权转移。
- **单文件零依赖，离线直接打开**：需要交互时交付单文件 HTML（HTML + CSS + 内联 SVG + 原生 JS），不依赖外部框架或 CDN，支持键盘操作、窄屏可读，且强调交付前实测核对图文一致；所在环境支持内嵌网页时（如 Orca）直接嵌进回复，确认不支持才给可下载文件。
- **标明出处与边界，不编造内容**：保留章节、页码或小标题定位，明确区分原文、补充与推测，不省略关键推导与成立条件，未核实处主动注明。

**读论文或综述时（文献带读）**

- **环环相扣，不硬按目录**：每一环从上一环的结论自然长出来，按“承接 → 结论先行 → 展开逻辑 → 证据钉住 → 收束”推进；你问哪儿就从哪儿接，补完回到主线。
- **证据当场可核**：文献明确指出的结论和关键数据直接附原文短引或截图，图表直接嵌在回复里讲，自己的概括另起标明。
- **会读图**：先读坐标和图例，再控制变量两两配对、凑多档成趋势；不同版本、不同工况的数据先对齐条件再比。
- **多种组织方式**：单篇精读、多篇对比、梳理领域脉络、答疑式定点查证，可组合使用。

**两种场景共用**

- **克制使用网页，普通问答直接答**：只缺定义或简短事实时直接用短文字和小例子回答，不做多余网页，也不堆砌无关动画或仪表盘装饰。

## 仓库结构

```text
visualstudy-with-ai/
├── skills/
│   └── visualstudy-with-ai/
│       ├── SKILL.md          # 技能主定义（触发条件、选图原则、图文与交互规范）
│       └── example.html      # 内置示例：Agent 的工具调用循环（六步、可点击、离线可开）
├── docs/
│   ├── demo-02-model-asks-tool.png     # 示例第 2 步截图
│   ├── demo-03-runtime-runs-tool.png   # 示例第 3 步截图
│   └── demo-06-loop-ends.png           # 示例第 6 步截图
├── LICENSE                  # MIT 开源许可证
└── README.md
```

## 安装方式

仓库地址：`https://github.com/cris-177/visualstudy-with-ai`

### 方式一：通用手动安装（推荐）

克隆仓库后，把 `skills/visualstudy-with-ai/` 整个目录复制到对应工具的 `skills/` 目录即可（包含 `SKILL.md` 与 `example.html`）：

```bash
git clone https://github.com/cris-177/visualstudy-with-ai.git
```

各工具对应的技能目录如下：

| 工具              | 用户级目录（全局生效）                                                                     | 项目级目录（当前项目生效）                         |
| --------------- | ------------------------------------------------------------------------------- | ------------------------------------- |
| **Claude Code** | `~/.claude/skills/visualstudy-with-ai/`                                         | `.claude/skills/visualstudy-with-ai/` |
| **Codex**       | `~/.codex/skills/visualstudy-with-ai/`（或 `$CODEX_HOME/skills/visualstudy-with-ai/`） | —                                     |
| **Cursor**      | `~/.cursor/skills/visualstudy-with-ai/`（仅本机；勿放入内置目录 `~/.cursor/skills-cursor/`） | `.cursor/skills/visualstudy-with-ai/` |
| **跨工具共享目录**     | `~/.agents/skills/visualstudy-with-ai/`                                         | —                                     |

以 Claude Code 全局安装为例（macOS / Linux / Git Bash；Windows 也可直接用文件资源管理器复制整个目录）：

```bash
mkdir -p ~/.claude/skills
cp -r visualstudy-with-ai/skills/visualstudy-with-ai ~/.claude/skills/visualstudy-with-ai
```

安装完成后重启对应工具或开启新对话即可生效。

### 方式二：使用 Codex 内置 `skill-installer` 安装

在已安装 Codex 的环境中，可直接运行内置安装脚本从 GitHub 拉取：

```bash
python ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo cris-177/visualstudy-with-ai \
  --path skills/visualstudy-with-ai
```

也可以在 Codex 对话中直接让内置 `$skill-installer` 从以下地址安装，安装后下一轮对话生效：

```text
https://github.com/cris-177/visualstudy-with-ai/tree/main/skills/visualstudy-with-ai
```

## 怎么使用

安装后，直接用自然语言提出学知识点或读文献的需求即可自动触发，技能会先判断走知识教学还是文献带读；也可以在支持显式调用的工具中输入 `/visualstudy-with-ai`（如 Claude Code）或 `$visualstudy-with-ai`（如 Codex）主动启用。

**自然语言触发示例：**

学知识点：

1. “带读教材第 3 章，先画核心对象的全貌图，再把推导过程做成可点击分步网页。”
2. “对比同步阻塞和异步非阻塞两种做法，用同维度对照表讲清各自的成立条件和取舍。”
3. “我总搞不清反向传播里梯度是怎么一步步传回去的，用一个具体小例子做分步交互演示，把每步的数值变化标出来。”

读论文：

4. “带读这篇论文，按论证链讲：它要解决什么问题、证据是什么、结论的边界在哪。”
5. “对比这三篇文献的方案，同维度列表，文献明确写的结论附原文。”
6. “这篇综述里图 4 说明了什么？把图贴出来，先带我读坐标和图例。”

## 许可证

本项目基于 [MIT License](./LICENSE) 开源。
