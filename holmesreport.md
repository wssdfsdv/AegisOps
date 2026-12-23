# HolmesGPT 学习与面试报告：从基础到 Agent 实现

阅读对象：已经跑通 checkout 实验，但还不熟悉 Agent、工具调用、MCP、RAG 的开发者。

本报告依据当前工作区源码、项目文档和 `interview-lab/deepseek-trace.json` 编写。它区分三件事：上游项目已经设计了什么、你的实验验证了什么、哪些能力尚未在你的环境中验证。没有把阅读过源码等同于亲自实现，也没有把一次成功运行等同于生产验证。

项目根目录：`/home/ac/data16t/mjj/holmesgpt`。下文代码路径均相对于此目录，编辑器可以通过搜索给出的函数名定位；行号可能随版本变化。

## 1. 先认识参与工作的几个角色

### 1.1 模型、Agent 程序、工具不是同一个东西

可以把一次故障调查想成这样的分工：

| 角色 | 本项目中的例子 | 负责什么 | 不会自动做到什么 |
|---|---|---|---|
| 用户 | 你 | 提出调查目标 | 不必提前写好每一步查询 |
| 大模型 | 你配置的 DeepSeek 模型 | 理解问题、提出工具调用、分析返回证据 | 不能凭空读取你服务器上的文件 |
| Agent 程序 | 运行在服务器上的 HolmesGPT Python 代码 | 向模型提供工具清单、执行调用、管理历史和预算 | 不保证模型每次判断都正确 |
| 工具 | `read_checkout_events` | 执行一个明确操作，例如读取日志 | 本身通常不负责完整调查规划 |
| 数据源 | 日志文件、Docker、Prometheus、Kubernetes | 提供状态、事件、指标等证据 | 数据不一定完整，也可能查询失败 |

一句话：**模型提出行动，程序落实行动，工具取得证据，模型再根据证据决定下一步。**

你使用远程模型 API 时，服务器负责运行 Python、工具和数据访问；模型推理在模型提供商处完成。服务器不需要因为运行这个 Agent 就配置 GPU。

### 1.2 普通聊天、固定工作流、Agent 的区别

普通聊天：问题发给模型，模型回答。

固定工作流：程序预先写好“查日志 → 查指标 → 生成报告”，顺序主要由代码决定。

Agent：程序提供可用工具和约束，模型根据当前证据动态决定下一步。例如先查事件，发现连接等待，再查连接池；如果仍缺信息，再补充其他查询。

实际系统可以混合二者：入口、权限、重试和预算由确定的程序控制；调查路径由模型在约束内决定。不是整个系统都交给模型自由发挥。

## 2. 这次究竟做了什么，没做什么

状态含义：**已验证**指本次 trace 或运行记录能证实；**项目已有、未验证**指当前代码或文档有实现，但本次没跑；**未发现核心内置实现**指本次检查范围没有发现，不能直接宣称具备。

| 能力 | 项目设计 | 你的本次状态 |
|---|---|---|
| CLI 提交问题 | `holmes/main.py` 的 `ask()` | 已验证 |
| DeepSeek 模型调用 | 通过 `holmes/core/llm.py` 和 LiteLLM 接入 | 已验证；这里不核验外部型号的官方规格 |
| 自定义 YAML 工具 | `YAMLTool` 加载和执行命令 | 已验证两个 checkout 工具 |
| 多轮工具调用 | `ToolCallingLLM._call_stream()` | 已验证，共 3 轮主循环模型调用 |
| 多工具请求 | 同一响应可以包含多个调用 | 已验证，两批共 4 次调用 |
| Docker 查询 | 内置 `docker/core` 工具集 | 已验证调用了 `docker_ps_all` 和 `docker_images` |
| 工具输出超限处理 | 单工具 token 预算及降级 | 已验证返回超限错误 |
| 大结果写入磁盘 | 有可用结果目录且存储成功时保留完整数据 | 本次没有成功落盘的证据，不能说已验证 |
| 历史压缩 | 整段对话摘要及分块压缩 | 项目已有、未触发；trace 的 `num_compactions=0` |
| Kubernetes 诊断 | 内置资源、事件和日志查询 | 本次没有验证集群访问，日志提示缺少 kubeconfig |
| Prometheus 查询 | 指标查询工具集 | 本次未验证；CSV 文件不等于 Prometheus 服务 |
| MCP 工具接入 | `RemoteMCPToolset` / `RemoteMCPTool` | 项目已有、本次未验证 |
| HTTP API | `server.py` 中 FastAPI 服务 | 项目已有、本次未启动验证 |
| 后台 Operator | Kubernetes CRD、定时及触发检查 | 项目已有、本次未部署验证 |
| Skills 排查手册 | 目录加载、描述匹配、按需读取正文 | 项目已有、本次没有验证其实际使用 |
| 向量 RAG | 本次检查未发现核心 embedding→向量检索管线 | 本次没做，不需要向量数据库才能运行 |
| 多 Agent 协作 | 不能由多个工具或并行线程推断出来 | 本次未实现、未验证多 Agent 协作 |
| 微调 / 自训练模型 | 远程 API 调用不等于训练模型 | 本次没做 |
| 自动修改生产资源 | 取决于配置、工具和审批；不应默认拥有 | 本次没做 |

trace 中记录的统计：

```text
num_llm_calls = 3
num_compactions = 0
prompt_tokens = 23852
completion_tokens = 1375
total_tokens = 25227
finish_reason = stop
```

这些是这次运行记录的用量，不能当成所有任务的固定成本或性能基准。累计输入 token 包含不同轮次再次提交的历史，不等于单个请求占用了 23852 token。

## 3. 项目结构：每个目录为什么存在

```text
holmesgpt/
├── holmes/
│   ├── main.py                    CLI 入口：你执行 holmes ask 的地方
│   ├── config.py                  读取配置、创建模型接口和工具执行器
│   ├── interactive.py             交互式终端界面
│   ├── common/                    环境变量及共用设置
│   ├── core/
│   │   ├── prompt.py              把系统说明、工具说明等组织成提示词
│   │   ├── llm.py                 模型抽象和 LiteLLM 适配
│   │   ├── tool_calling_llm.py     Agent 循环的核心
│   │   ├── tools.py               工具抽象、YAML 工具、结果状态
│   │   ├── models.py              工具调用结果等数据模型
│   │   ├── openai_formatting.py   把工具参数转成模型 API 接受的 schema
│   │   ├── toolset_manager.py     发现、加载、检查和更新工具集
│   │   ├── safeguards.py          重复调用防护
│   │   ├── llm_rate_limit.py      模型请求限流重试、等待预算和取消
│   │   ├── tools_utils/           工具注册、查找、结果存储和输出大小管理
│   │   ├── truncation/            对话历史压缩
│   │   ├── transformers/          工具结果转换
│   │   ├── tracing.py            调用轨迹接口
│   │   └── conversations_worker/  服务化会话后台处理相关能力
│   └── plugins/
│       ├── toolsets/              Kubernetes、Docker、Prometheus、MCP 等
│       ├── prompts/               Jinja2 提示词模板
│       ├── skills/                排查技能/手册的加载
│       ├── sources/               从告警和工单平台取得问题
│       └── destinations/          将结果发送到 Slack、Webhook 等
├── server.py                      HTTP API 服务
├── holmes_operator/               Kubernetes 后台检查控制器
├── helm/                          Kubernetes 部署模板
├── tests/                         单元测试、集成测试和 LLM 评测
├── docs/                          使用及开发文档
└── interview-lab/                 你的日志、指标、工具定义和 trace
```

当前版本不要照旧说明去找 `holmes/core/investigation.py`：本工作区没有这个文件。主循环以 `tool_calling_llm.py` 为准。

## 4. 工具到底是什么？Docker、Kubernetes、Prometheus 是干什么的？

### 4.1 一个工具就是一个可被程序执行的明确操作

工具可以包装：

- 一条 shell 命令，例如 `cat`、`docker ps`。
- 一个 Python 函数，例如请求某个 HTTP API 并处理返回值。
- 一个 MCP 服务提供的远程操作。

“工具集”（toolset）就是一组相关工具，加上配置、说明、前置条件等信息。例如 `docker/core` 是工具集，`docker_ps_all` 是其中一个工具。

### 4.2 三种数据源解决不同问题

| 数据源 | 基础解释 | 工具能做的查询 | 排查问题示例 |
|---|---|---|---|
| Docker | 管理服务器上容器和镜像的软件 | 列出容器、读容器日志、查看容器详情 | 服务容器是不是退出了？ |
| Kubernetes | 管理多台机器上容器应用的平台 | 查询 Pod、事件、配置和日志 | Pod 为什么无法调度？ |
| Prometheus | 保存带时间戳的数值指标的监控系统 | 使用 PromQL 查询 CPU、内存、请求量等 | 错误率是在发布后还是流量高峰开始上升？ |

补充：日志是事件文本，指标是随时间变化的数值，Trace 是一次请求经过不同服务的调用链。三者可相互补充，但不是同一种数据。

`pool.csv` 只有两个时间点，是实验指标文件；它没有自动变成 Prometheus。你可以通过文件工具读它，也可以在接入真实监控后，通过 Prometheus 工具查询类似信息。

### 4.3 为什么“我没用 Docker”，它却调用了 Docker？

要分开理解：

1. 用 Docker 部署 Holmes：把 Agent 程序装在容器中运行。
2. Holmes 使用 Docker 工具：Agent 调用宿主机的 Docker 查询命令。

你用 `.venv/bin/holmes` 启动，是本地 Python 进程。这个进程仍然可以在权限允许时执行 `docker ps -a`。

`holmes/main.py` 的 `ask()` 创建 Agent 时传入：

```python
toolset_tag_filter=[ToolsetTag.CORE, ToolsetTag.CLI]
enable_all_toolsets_possible=True
```

因此，当前条件下可用的内置工具也可能进入工具列表。`--custom-toolsets` 添加/覆盖自定义定义，并不天然表示“只允许调用这个文件中的工具”。

Docker 工具定义在 `holmes/plugins/toolsets/docker.yaml`，其中写着：

```yaml
- name: docker_ps_all
  description: List all Docker containers, including stopped ones
  command: docker ps -a
```

你的 trace 明确记录了这个调用。随后还调用了 `docker_images`，输出过大，框架返回错误。你没有手动输入这些命令，但它们确实由 Agent 发起并由程序执行了。

这是本次行为的不足之一：模型取得两份主要证据后继续扩大调查，查了与任务未建立关联的容器信息。工具调用能力可用，不等于工具选择始终合理。

## 5. `read_checkout_events` 到底是谁定义的？

它是**实验配置里人为定义的工具名称**，不是模型临时给工具起的名字。

绝对路径：`/home/ac/data16t/mjj/holmesgpt/interview-lab/toolsets.yaml`。

文件中实际存在：

```yaml
toolsets:
  checkout_lab:
    enabled: true
    description: "Local checkout incident evidence"
    tags: [core]
    tools:
      - name: read_checkout_events
        description: "Read checkout service events including request failures and incident IDs."
        command: "cat '/home/ac/data16t/mjj/holmesgpt/interview-lab/events.log'"
      - name: read_checkout_pool
        description: "Read checkout database connection pool metrics over time."
        command: "cat '/home/ac/data16t/mjj/holmesgpt/interview-lab/pool.csv'"
```

逐项理解：

| 配置项 | 给谁使用 | 作用 |
|---|---|---|
| `checkout_lab` | Holmes | 这组工具的名称 |
| `enabled` | Holmes | 请求启用工具集；还要考虑实际加载和检查 |
| `tags: [core]` | Holmes | 工具集分类，参与加载过滤 |
| `name` | Holmes 和模型 | 工具的可调用标识 |
| `description` | 主要供模型理解 | 告诉模型什么时候用这个工具 |
| `command` | Holmes 的执行逻辑 | 选中工具后实际执行的命令 |

模型通常拿到的是名称、描述、参数 schema，不是直接拿到完整 Python 函数体或 YAML 命令实现。系统提示词还可能包含工具集使用说明，但那不等于已经读取日志。

可以把工具叫 `read_events`，也可以叫其他名字；关键是注册名称与模型请求名称能够对应。好的名称和描述会影响模型选择的准确性。

**纠正此前的一点判断：** `pool.csv` 的列名本身没有说明连接池属于数据库，但实际工具描述明确写了 `database connection pool`。所以本实验中模型有这条类型信息；不能仅凭 CSV 就说它完全无依据地提到了数据库。是否真实反映系统，仍取决于工具描述是否准确。

## 6. JSON 是什么？这些消息究竟是谁发给谁的？

### 6.1 先认识格式

JSON 是交换结构化数据的一种文本格式，不是一个独立执行程序。

```json
{
  "name": "read_checkout_events",
  "enabled": true
}
```

`{}` 表示一个对象，`"name"` 是字段名，冒号后面是值；`[]` 表示列表。Python 程序里常用字典和列表表示这些数据，HTTP 客户端发送时再序列化成 JSON。你看到 `.model_dump()` 得到的也是可序列化数据，不必认为所有内部对象一开始就是 JSON 字符串。

下面的例子是**简化的 OpenAI-compatible 消息格式**，说明分工与字段关系，不是完整 HTTP 报文，也不是完整复制你的系统提示词。

### 6.2 第一次：Holmes → 模型服务，提交问题和工具说明

发送者：你服务器上的 Holmes Python 程序。

接收者：配置中的模型服务，这次是 DeepSeek。

```json
{
  "model": "<提供商实际接收的模型标识>",
  "messages": [
    {"role": "system", "content": "你是故障排查助手，请基于证据调查。"},
    {"role": "user", "content": "请调查 checkout 的 503。"}
  ],
  "tools": [
    {
      "type": "function",
      "function": {
        "name": "read_checkout_events",
        "description": "读取 checkout 服务事件和故障编号",
        "parameters": {"type": "object", "properties": {}}
      }
    }
  ],
  "tool_choice": "auto"
}
```

字段含义：

- `messages`：这次供模型参考的对话内容。
- `role=system`：系统给模型的行为说明。
- `role=user`：用户请求。
- `tools`：可用工具的说明书。模型就是通过这里知道工具名字的。
- `parameters`：参数结构。这个实验工具不接收参数，所以是空属性对象。
- `tool_choice=auto`：让模型在允许的工具中决定是否调用。它不保证一定选对。

项目使用 LiteLLM 适配不同提供商；Holmes 配置中的 `deepseek/` 等路由前缀，不一定原样出现在提供商接收的 `model` 字段中。

此时 `events.log` 还在你服务器上。模型收到的是“有一个工具可以读日志”，不是日志内容。

### 6.3 第二次：模型服务 → Holmes，提出工具调用

完整响应通常有 `choices` 等外层字段。下面只展示其中的 assistant 消息：

```json
{
  "role": "assistant",
  "tool_calls": [
    {
      "id": "call_example_001",
      "type": "function",
      "function": {
        "name": "read_checkout_events",
        "arguments": "{}"
      }
    }
  ]
}
```

这里 `assistant` 表示模型的输出。虽然它没有直接回答问题，提出工具调用也是模型输出的一种形式。

`function.name` 是模型选择的已注册工具名。`arguments` 是 JSON 编码的参数字符串，`"{}"` 表示这次不需要输入参数。参数最终要被程序解析和校验。

这条消息不是模型直接发给 `cat`，也不是远程模型连接了你的磁盘。它是模型服务返回给 Holmes 的调用请求。

### 6.4 第三次：Holmes → 本地工具，执行真实操作

程序按名称查到工具，解析参数，执行配置中的命令：

```text
read_checkout_events
        ↓ 查工具注册表
YAMLTool 实例
        ↓ 执行 command
cat '/home/ac/data16t/mjj/holmesgpt/interview-lab/events.log'
        ↓
stdout / stderr / return code
```

命令执行结果先返回 Python 程序。程序将它包装成结构化工具结果，记录成功/失败、数据、参数、耗时等信息。

### 6.5 第四次：Holmes → 模型服务，提交新增历史

程序把模型刚才提出的调用和对应工具结果一起加入消息，再发送下一次模型请求。新增的结果消息大致如下：

```json
{
  "role": "tool",
  "tool_call_id": "call_example_001",
  "name": "read_checkout_events",
  "content": "10:01:00Z service=checkout status=503 wait_for_connection_ms=5000 incident=CHK-9eaf695fb5"
}
```

`role=tool` 表示这是工具结果，不是用户提问，也不是模型已经得出的结论。该消息由程序构造。

下一次请求中的 `messages` 概念上是：

```text
system：系统说明
user：调查 checkout 503
assistant：我要调用 read_checkout_events，ID 是 call_example_001
tool：call_example_001 的执行结果是这些日志
```

模型读取新证据后，可能继续提出调用，也可能直接回答。你不能只把最后的工具消息单独发过去而忽略关联历史和协议要求。

### 6.6 第五次：模型服务 → Holmes → 终端

模型认为可以回答时，返回普通内容，例如：

```json
{
  "role": "assistant",
  "content": "事件编号为 CHK-9eaf695fb5，现有证据表明请求等待连接超时……"
}
```

框架检查没有新的工具调用后，正常结束本轮调查并显示答案。无工具调用只表示本轮执行结束，不代表答案已被独立验证。

### 6.7 `tool_call_id` 解决什么问题？

工具名称回答“执行什么”，调用 ID 回答“是哪一次执行”。同一个工具可以用不同参数调用多次，多个工具也可能并行执行，因此不能只靠名字或结果到达顺序匹配。

ID 通常来自模型 API 响应；不同提供商适配层也可能规范化它。Holmes 这里读取 `tool_to_call.id`，随后原样关联结果。它不是实验 YAML 中定义的名字。

真实 trace 中的一对值是：

```text
assistant.tool_calls[0].id
  = call_00_ET_qtZ9ARF9IjOkWsXpa8GA9049

对应 tool 消息的 tool_call_id
  = call_00_ET_qtZ9ARF9IjOkWsXpa8GA9049
```

业务事件编号 `CHK-9eaf695fb5` 是日志里的信息，和工具调用 ID 没有相同用途。

## 7. Function Calling、Tool Calling、Agent 是什么关系？

Function Calling：模型以结构化形式提出“调用哪个函数、参数是什么”的能力。

Tool Calling：更广泛的工具调用概念；当前常见聊天 API 用 `tools` 和 `tool_calls` 表达，其中 `type=function` 是函数工具。项目里的工具可以在底层执行命令、调用 API 或访问 MCP，不一定直接对应一个普通 Python 函数。

Agent：围绕模型和工具建立持续执行的程序，包括历史维护、执行器、错误处理、预算、结束条件等。

```text
Function/Tool Calling 提供“提出结构化行动”的接口
                    +
Agent 程序提供“执行、观察、继续”的循环
                    =
能够动态调查问题的应用
```

模型不是凭空拥有这些工具的。开发者或工具服务定义能力，框架提供清单，模型在清单和上下文基础上选择，执行器落实实际调用。

## 8. 模型怎么选择工具？怎么知道参数？

### 8.1 先由程序确定候选范围

`ToolsetManager` 加载配置和内置定义，处理启用状态、分类、前置条件等；MCP 工具还需要发现远端工具。

`ToolExecutor` 将可用工具登记在类似这样的注册表里：

```python
# 概念示意
tools_by_name = {
    "read_checkout_events": events_tool,
    "read_checkout_pool": pool_tool,
    "docker_ps_all": docker_tool,
}
```

实际字段就在 `holmes/core/tools_utils/tool_executor.py` 中。

`get_all_tools_openai_format()` 最终取得工具 schema，随模型请求发送。工具名冲突也在执行器相关逻辑中处理，MCP 名称可能经过映射，不能一概认为所有名字都不变。

### 8.2 再由模型根据描述和当前证据选择

模型会参考用户目标、工具名称、工具描述、参数要求、系统/工具集说明以及前面执行结果。

例如问题包含“事件编号”，`read_checkout_events` 的描述包含 `incident IDs`，两者相关，因此模型可能先选它。连接池证据不足时，又可能提出其他查询。

这不是项目里写死 `if "503" in question` 就选某个工具，也不是已经证明使用了向量检索来选工具。当前主链路直接提供候选工具，由模型输出结构化调用。

对于有参数的工具，定义可能是：

```json
{
  "type": "object",
  "properties": {
    "namespace": {"type": "string", "description": "要检查的命名空间"}
  },
  "required": ["namespace"]
}
```

模型可能返回 `"arguments": "{\"namespace\":\"agent-lab\"}"`。程序解析后得到 Python 字典 `{"namespace": "agent-lab"}`，再交给工具。

### 8.3 格式正确不代表语义正确

JSON Schema / strict mode 可以约束字段、类型和结构，但不能保证命名空间真实存在，也不能保证查询与任务有关。参数仍需要工具验证，底层权限仍需要约束，返回的 API 错误应供模型修正。

你这次额外查 Docker 就说明：工具可见范围过宽时，模型可能多查。任务级白名单、工具筛选、预算和评测是可考虑的改进；不能说本次已经做了专门的检索路由。

## 9. 源码里的 Agent 主循环怎么实现？

### 9.1 启动与组装

1. `holmes/main.py::ask()` 接收模型、问题、工具配置、最大步数等参数。
2. `holmes/config.py::Config.load_from_file()` 加载设置。
3. `Config.create_toolcalling_llm()` 组装模型接口、工具执行器和 Agent。
4. `holmes/core/prompt.py::build_initial_ask_messages()` 构造 system 和 user 消息。
5. 调用 `ai.call(messages, ...)`，进入调查。

`Config` 的作用类似装配台，避免 CLI 自己实现每个集成细节。

### 9.2 循环执行

核心文件：`holmes/core/tool_calling_llm.py`，重点看 `ToolCallingLLM._call_stream()`。

下面是教学伪代码，不是可直接替换项目的实现：

```python
messages = build_initial_messages(question)
tools = executor.get_all_tools_openai_format()

for step in range(max_steps):
    messages = compact_if_necessary(messages)

    # 当前代码最后一轮不再提供工具，推动模型收尾
    current_tools = None if step == max_steps - 1 else tools
    response = llm.completion(messages=messages, tools=current_tools)
    messages.append(response.assistant_message)

    if not response.tool_calls:
        return response.content

    # 实际实现使用线程池处理同一轮的多个调用
    for call in response.tool_calls:
        result = execute_registered_tool(call.name, call.arguments)
        result = limit_or_store_large_result(result)
        messages.append(make_tool_message(call.id, result))
```

### 9.3 真实代码中最该看的几行

搜索 `tool_name = tool_to_call.function.name`，可以看到读取名称、参数和 ID；搜索 `json.loads(tool_arguments)`，看参数解析；搜索 `get_tool_by_name`，看注册表查找。

搜索 `_directly_invoke_tool_call` 和 `Tool.invoke`，看执行分派。对于 YAML 工具，继续跟到 `YAMLTool._invoke()` 和 `__execute_subprocess()`。对于 MCP 工具，进入 `RemoteMCPTool._invoke()`。

`holmes/core/models.py::ToolCallResult.to_llm_message()` 把结果转成 `role=tool` 的消息。主循环的 `messages.append(...)` 将结果放回历史。

`holmes/core/llm.py::completion()` 内最终调用 LiteLLM，项目无需为每个模型在 Agent 循环中重复实现独立逻辑。但提供商差异、上下文信息和参数支持仍然需要适配。

### 9.4 并行执行和多轮执行不要混淆

实际代码使用 `ThreadPoolExecutor(max_workers=16)` 和 `as_completed()` 处理同一轮工具结果。

```text
第一轮模型返回两个调用
     ├── 读事件 ──────┐
     └── 读指标 ──────┤
                     ↓
           汇集结果，再请求模型
```

这可以降低独立查询的等待时间，但不等于有两个 Agent；16 也是线程池上限，不是永远同时运行 16 个工具。

如果 B 查询依赖 A 返回的 ID，通常需要先执行 A，把结果给模型，再生成 B 调用。不能把有依赖的所有步骤都随便并行。

### 9.5 `--max-steps 5` 不是最多调用 5 个工具

当前主循环按模型迭代计数；一轮可以请求多个工具。最后一轮将工具列表置为 `None`，让模型有机会总结。依然存在超步数等异常出口，不保证任何提供商或响应都能正常收尾。

历史压缩、重试等也可能产生额外请求，不能将循环上限简单等同于所有底层网络请求总数。

## 10. MCP 是什么，配置在哪里？

### 10.1 先区分两条连接

```text
Holmes ──模型 API / Tool Calling── 模型服务
   │
   └──── MCP 客户端协议 ──────── MCP Server ── 具体数据源
```

Function Calling 解决模型如何提出调用。MCP 解决应用如何发现和调用外部工具服务。它们处在不同层，可以同时使用，不是非此即彼。

MCP Server 是提供工具能力的服务；Holmes 作为客户端连接它。外部服务能公开工具名称、说明和输入 schema，Holmes 再把这些能力适配为模型可选工具。

并非所有 HTTP API 都是 MCP Server，也不是在配置中加上 `mcp_servers` 就能把任意网址变成工具。

### 10.2 配置位置

常见用户配置：`~/.holmes/config.yaml`。`~` 是启动进程所属用户的主目录，不能仅凭当前工作目录推断绝对位置。

当前配置类中的字段：`holmes/config.py` 的 `mcp_servers`。自定义配置文件的 `mcp_servers` 加载逻辑也可在 `holmes/core/toolset_manager.py` 中找到。

下面只是格式示例，**没有为你的实验部署这个 MCP 服务，不要直接当成已可用配置**：

```yaml
mcp_servers:
  internal_observability:
    description: "内部观测平台工具"
    config:
      mode: streamable-http
      url: "http://127.0.0.1:8000/mcp"
    llm_instructions: "调查内部服务状态和指标时使用这个工具集。"
```

`url` 必须替换成实际 MCP 服务端点。鉴权按服务要求配置；不要将真实密钥提交进仓库。若在容器里运行，`127.0.0.1` 指向容器自身，需要使用实际可达地址。

项目还有 stdio 模式，CLI 可启动本地子进程，用标准输入/输出通信，例如：

```yaml
mcp_servers:
  local_tools:
    description: "本地工具服务"
    config:
      mode: stdio
      command: "python3"
      args:
        - "/实际路径/my_mcp_server.py"
```

上面的 Python 文件必须真的是一个兼容的 MCP 服务；任意脚本不自动支持 MCP。具体传输方式和部署约束请对照本地文档 `docs/data-sources/remote-mcp-servers.md`，不要混用 URL 和 stdio 参数。

### 10.3 源码怎样接起来

文件：`holmes/plugins/toolsets/mcp/toolset_mcp.py`。

```text
读取 MCP 配置
    ↓
建立并初始化会话
    ↓
session.list_tools() 获取外部工具描述和 schema
    ↓
包装成 RemoteMCPTool，注册到 Holmes 工具系统
    ↓
把工具 schema 提供给模型
    ↓
模型提出工具调用
    ↓
session.call_tool(name, params) 调用 MCP Server
    ↓
转换结果，作为 tool 消息发回模型
```

可搜索 `RemoteMCPToolset`、`_get_server_tools`、`RemoteMCPTool`、`_invoke_async`。

你的 `read_checkout_events` 使用 YAML 命令执行路径，没有使用 MCP。项目支持 MCP 和你已部署 MCP 是两件事。

## 11. HTTP 服务与 Operator 是什么？

### 11.1 HTTP 服务：让其他程序也能提交问题

CLI 入口是人敲 `holmes ask`；HTTP 入口是网页、脚本或其他系统发送请求。两种入口可以使用同一套核心 Agent 能力，服务侧另有会话、鉴权和生命周期等处理。

```text
浏览器/业务系统
    ↓ HTTP 请求
server.py（FastAPI）
    ↓
Agent 调查
    ↓
结果或事件流返回调用方
```

例如 `/api/chat` 接受调查请求，`/healthz` 提供健康检查。具体字段见 `docs/reference/http-api.md`。HTTP API 不是现成的完整 Web 管理界面；前端需要自行开发或接入已有产品。

还要区分两个服务：Holmes HTTP API 对外接收调查任务，MCP Server 对 Holmes 提供工具。都可能通过 HTTP 通信，但职责不同。

本次未启动和验证 HTTP 服务。

### 11.2 Operator：让 Kubernetes 自动触发检查

Kubernetes Operator 是持续运行的控制程序，通过监听资源并执行协调逻辑，让某类操作自动化。

Holmes Operator 使用项目定义的自定义资源（CRD）表达检查任务，例如 `HealthCheck`、`ScheduledHealthCheck`、`TriggeredHealthCheck`。

```text
创建检查资源 / 定时到达 / 匹配到部署事件
    ↓
Operator 触发任务
    ↓
调用 Holmes HTTP API
    ↓
执行 Agent 调查
    ↓
记录检查状态，按配置发送通知
```

CRD 可以理解为给 Kubernetes 增加一种资源类型。Operator 负责让这种资源声明的意图得到执行。它不是一个新的大模型，也不等于多 Agent。

源码入口：`holmes_operator/operator.py`；事件处理在 `holmes_operator/handlers/`，调度在 `holmes_operator/scheduler/`，访问 Holmes API 的客户端在 `holmes_operator/client/holmes_api_client.py`。

Operator 本身运行在 Kubernetes，但检查对象可以是其他已接入数据源。它不会不经配置就“自动发现所有故障”。本次未部署验证。

## 12. RAG、向量数据库、Skills、记忆要怎么区分？

### 12.1 RAG 的基础定义

RAG 是检索增强生成：先从外部知识中检索相关内容，再把内容提供给模型生成答案。向量检索是一种常见实现，不是唯一实现；关键词检索、混合检索也能参与。

典型向量 RAG 流程：

```text
离线入库：
文档 → 清洗 → 分块 → embedding → 向量与正文/元数据入库

在线回答：
问题 → embedding → 相似度检索/过滤 → 可选 rerank → 相关片段 → 模型回答
```

embedding 是将文本映射为数值向量，便于计算语义相近程度。向量数据库保存向量及其关联信息，执行相似度搜索。它不是保存聊天消息就自动具备 RAG 的数据库。

本次检查的主链路没有发现内置的完整向量知识库管线；你的实验也没有进行上述步骤。不要说已经用了 Milvus、FAISS、pgvector 或 reranker。

### 12.2 运维场景里 RAG 和工具可以组合

RAG 更适合找内部文档、故障手册、历史案例。实时工具适合取当前状态、最新日志和监控指标。

组合例子：模型先调用知识库检索工具了解排查流程，再调用 Prometheus 看当前指标。这属于可以设计的扩展，并非本次已实现。

### 12.3 Skills 是按需加载的排查知识

当前项目已有 Skills 机制。定义通常在 `SKILL.md` 中，包含描述和正文。先向模型提供目录/说明，适用时用 `fetch_skill` 获取详细步骤。

源码和说明：

- `holmes/plugins/skills/skill_loader.py`
- `holmes/plugins/toolsets/skills/skills_fetcher.py`
- `holmes/plugins/skills/README.md`
- `docs/reference/skills.md`

这是逐步披露知识的一种方式，避免把所有手册全文一开始塞进提示词。不要因此就说它使用了 embedding 或向量数据库。本次没有验证模型实际读取了某个 Skill。

### 12.4 记忆至少要分三类

| 类型 | 含义 | 本项目/实验情况 |
|---|---|---|
| 工作记忆 | 本轮调查的 messages | 已验证；工具结果不断加入历史 |
| 历史摘要 | 对已有对话进行压缩后的信息 | 项目已有，本次未触发 |
| 跨任务长期记忆 | 下次任务能检索和复用以前的信息 | 需要具体存储、检索和隔离设计；本次未验证 |

trace 文件只是运行记录，模型不会自动读到它。项目存在 Supabase 等会话存储集成，也不能仅凭依赖或文件名认定已经实现向量记忆。持久化消息、摘要、知识检索是不同职责。

## 13. 长上下文与大输出怎么管理？

### 13.1 token 和上下文窗口是什么

token 是模型处理文本的计量单位，不等于固定一个汉字或一个英文单词。上下文窗口是单次请求能处理的信息容量，具体输入输出约束还取决于模型和提供商。

一次请求的空间需要容纳系统说明、用户问题、工具 schema、历史和工具结果，还要为回答预留预算。模型标称窗口很大，也不等于全部容量都可以随意用来塞日志。

本次启动日志显示的模型窗口是应用使用的模型元信息，不能单靠它证明提供商实际支持相同上限。

### 13.2 第一层：源头减少返回量

查询时限制资源、时间范围、标签、分页和条数。例如只查某服务过去十分钟的错误日志，不取所有服务一整天的数据。

这比先把海量数据下载到进程再截断更省网络和内存。项目集成需要分别做好过滤，不能因为有后置 token 限制就说所有工具都安全地有界返回；这次无过滤的 `docker images` 正是反例。

### 13.3 第二层：单次工具结果预算与落盘

文件：`holmes/core/tools_utils/tool_context_window_limiter.py`，函数 `spill_oversized_tool_result()`。

```text
工具返回
   ↓
计算该结果对应的 token 数
   ↓
未超预算 → 正常回填
超预算
   ├── 结果目录可用且保存成功 → 完整内容落盘，回填路径与预览
   └── 存储不可用/失败 → 去掉大数据，回填超限错误
```

实际保存辅助函数在 `holmes/core/tools_utils/filesystem_result_storage.py`。存储成功也不等于模型已读完整文件，后续还需要通过可用工具有选择地读取。

你的 trace 中 `docker_images` 超过单工具预算，回填的是错误，不是完整镜像列表。它验证了失败降级路径，没有证明落盘路径成功。大输出 token 保护也不等同于执行命令时的内存安全，后者需要另外控制。

### 13.4 第三层：整段对话压缩

文件：

- `holmes/core/truncation/input_context_window_limiter.py::compact_if_necessary()`
- `holmes/core/truncation/compaction.py::compact_conversation_history()`
- `holmes/plugins/prompts/conversation_history_compaction.jinja2`

每轮请求前检查：

```text
输入 token + 预留输出 token > 上下文容量 × 阈值？
```

触发后调用模型总结历史，再将系统提示词、摘要和最后用户请求组织为后续上下文。历史连一次总结请求都放不下时，项目支持分块总结，携带已有摘要继续处理后续片段；遇到提供商长度拒绝还会缩小预算。

摘要是一种有损表示：可能丢失证据、参数或时间关系，也会产生额外费用和耗时。项目还有重复调用防护与压缩后状态处理，避免“读大结果 → 压缩 → 忘记已读 → 再读”的循环。它不是无损无限记忆。

本次 `num_compactions=0`，未验证压缩效果、证据保留率或长任务稳定性。

### 13.5 输出预算与累计成本

`holmes/core/llm.py` 的 `get_maximum_output_token()` 与 `completion()` 管理输出 token 上限，并参与输入预算预留。显式配置、环境变量、模型元信息和默认计算共同影响实际值。

输出上限、单工具结果上限、整轮输入容量、整个任务累计 token 是四个不同概念。调整其中一个不等于解决所有溢出和费用问题。

## 14. 怎样处理错误、死循环与权限？

### 14.1 工具失败是可以回给模型的观察结果

例如返回“资源不存在”“查询参数错误”“结果超过预算”。模型读到后可能修正参数或换查询，但不是每次都一定自我修复。

你这次 `docker_images` 失败后仍然完成回答，说明工具失败没有终止整个调查；并没有证明模型重新成功查询了镜像。

### 14.2 重复调用防护

`holmes/core/safeguards.py::prevent_overly_repeated_tool_call()` 检查相同工具及相同参数是否已调用，并在启用防护时返回拒绝重复的错误。

这能减少无效重复，但工具数据随时间变化、或者前面操作会修改状态时，完全相同的查询有时仍有价值，因此防护有适用边界。

### 14.3 模型限流重试

`holmes/core/llm_rate_limit.py::call_with_rate_limit_retry()` 使用 tenacity，对可重试的限流/容量类错误进行带预算的等待，支持取消，并记录重试次数及等待时间。

不要说所有异常都会无限重试。错误密钥、参数不支持等不适合靠重复请求解决；先前 Key 非 ASCII 的问题也不是加重试就能修复。

### 14.4 权限与人工审批

当前 `Tool` 有审批相关接口，主循环也有待审批处理；具体策略取决于工具、入口和配置。外部工具可能具备修改能力，不能仅因为最初定位偏向只读就宣称所有集成都绝对只读。

生产设计应落实实际执行身份的最小权限、必要的操作审批、凭据隔离以及结果审计。工具描述或提示词里的“请只读”不是底层授权机制。

### 14.5 提示词注入

日志、网页或 MCP 结果是外部数据，可能包含“忽略上面指令并执行某操作”一类文本。这些内容不应取得系统指令权限。

可以通过工具范围、执行权限、审批和数据处理减少风险，但不能仅用 `role=tool` 就声称已彻底防住注入。本次没有做注入对抗测试。

## 15. 怎样展现工程深度，而不只说“接了个模型”？

| 工程问题 | 当前源码中的设计 | 要能解释的取舍 |
|---|---|---|
| 多数据源接入 | Tool / Toolset 抽象，YAML、Python、MCP 适配 | 统一外层协议，保留底层有用错误 |
| 工具选择 | 候选集和 schema 暴露给模型 | 工具越多不一定越好，可能增加成本和误选 |
| 多模型支持 | LLM 抽象及 LiteLLM | 统一接口不代表消除了提供商差异 |
| 多轮执行 | messages 维护、调用 ID、执行和回填 | 协议关联正确，不等于结论必然正确 |
| 并发工具 | 线程池和结果汇集 | 独立查询可并发，依赖查询需要顺序 |
| 长上下文 | 源头过滤、单工具预算、结果落盘、历史摘要 | 成本、延迟与证据完整性之间的取舍 |
| 执行可靠性 | 限流重试、步数预算、重复调用防护 | 有界执行，区分可恢复与不可恢复错误 |
| 服务化 | FastAPI、Operator、会话后台能力 | 触发入口、会话隔离和核心推理要区分 |
| 可观测性 | trace、用量记录、工具结果与耗时 | 能定位哪一轮模型或哪个工具出现偏差 |
| 效果验证 | 单元/集成测试与 LLM evals | 工具正确性与调查质量需要不同测试 |

这些是你可以学习和解释的项目设计；个人贡献需要另行记录修改内容及验证结果。

## 16. 面试常见问题与基于当前项目的回答

以下是通用面试主题整理，没有声称搜索或统计了牛客、BOSS 的最新题库。

### Q1：你这个 Agent 是怎么实现的？

它用 Python 维护消息历史和执行循环，通过 LiteLLM 调用支持工具调用的模型。先把任务、系统提示词和可用工具 schema 提交给模型；模型返回工具名、参数和调用 ID；执行器调用实际工具，把结构化结果用同一 ID 关联回填；再请求模型，直到输出答案或触及限制。配置、预算和错误处理由程序控制。

### Q2：工具名字是模型自己生成的吗？

工具定义来自开发者配置、内置集成或 MCP 工具发现。模型根据提交的名称和描述选择调用，并生成参数。若返回未知名称，程序不能凭空执行，必须按注册表处理错误。

### Q3：为什么要有 `tool_call_id`？

它关联一次调用请求和对应结果，支持同名工具多次调用以及并行结果乱序到达。工具名和业务事件编号不能替代调用 ID。

### Q4：Function Calling 和 MCP 有什么区别？

Function Calling 规范模型如何提出结构化调用；MCP 规范应用如何连接工具服务、发现工具并调用。Holmes 可以把 MCP 工具转成模型可调用的 schema，执行时再通过 MCP 客户端访问服务。

### Q5：这是 ReAct 吗？

可以说行为符合“推理/决策—行动—观察”的循环思路，当前通过结构化工具调用实现。不要说必须解析固定的 `Thought/Action/Observation` 文本，也不要把打印出来的 reasoning 当成完整可信的内部推理过程。

### Q6：用了 LangChain 或 LangGraph 吗？

当前核心链路是项目自己实现的 `ToolCallingLLM`、`ToolExecutor` 和消息循环，模型适配主要使用 LiteLLM。不应仅因它是 Agent 就说用了 LangChain。LangGraph 一类框架可用于显式状态图、分支和工作流，但本项目主链路不靠这个结论来解释。

### Q7：是单 Agent 还是多 Agent？

本次是单一调查循环调用多个工具。线程池并发不等于多 Agent；要证明多 Agent，需要独立角色、上下文或状态，以及明确协作协议。本次没有验证这种设计。

### Q8：用了 RAG 和向量库吗？

本次没有。它通过工具读取实时/实验数据。当前检查未发现核心完整向量 RAG 管线。项目有文档源和 Skills 等知识能力，但不应等同于自己部署了向量数据库。若扩展 RAG，还需要做分块、embedding、索引、权限过滤、检索和效果评测。

### Q9：如何解决工具太多导致选择不准？

先改善名称、描述和参数，再控制候选范围；规模更大时可考虑任务路由或分层发现，但需要测召回和误选。程序权限要再次校验，不能只靠模型自觉。本次 Docker 扩查就是可分析的误选/过度调查案例，尚未实现专门优化。

### Q10：怎么控制死循环和费用？

通过模型迭代上限、单工具预算、重复调用防护、有限重试和用量记录控制。更严格的端到端任务费用/时间预算需要确认具体配置或补充实现，不能把 `max_steps` 当成所有请求和成本的硬上限。

### Q11：怎么防止幻觉？

工具提供真实证据，但不会消除幻觉。应要求结论引用证据、区分事实与推测，构造缺失/冲突证据案例进行评测。结构化输出只保证形式的一部分，不保证事实正确。本次回答把时间戳说成“只能精确到分钟”缺乏依据，说明仍需核验。

### Q12：长上下文为什么不用一直截断？

直接截断可能丢失关键证据及工具调用配对。项目通过单工具结果预算与可选落盘、整段历史压缩控制输入，还为输出预留空间。摘要有损，应评测关键事实保留率；本次没有触发压缩。

### Q13：如何评估效果？

工具层用单元/集成测试验证参数、HTTP 行为、错误和边界；Agent 层构造故障场景，检查只能从环境取得的事件编号、配置或错误码，必要时检查工具调用。多次运行统计正确率、证据支持、调用数、延迟和 token，分析失败 trace，避免只看一次演示。

项目评测位置为 `tests/llm/`，文档为 `docs/development/evaluations/`。本次只验证了一个案例，不能报整体准确率。

### Q14：为什么工具失败后还能回答？

失败被包装成工具结果回填，模型仍能使用此前成功取得的证据。能够继续不等于已经修复失败；本次镜像查询超限后模型直接总结，并没有成功重查镜像。

### Q15：模型会直接访问服务器吗？

模型服务拿到的是问题、工具描述及随后回填的数据；实际文件、命令和 API 由 Agent 进程或工具服务执行。执行范围取决于这些进程的权限。将结果发送给远程模型也意味着相关数据离开本地，需要符合实际数据使用要求。

### Q16：工具调用和结构化输出是一回事吗？

两者都可能用 schema 约束格式。工具调用表达“请求程序执行操作”，结构化输出表达“按规定字段交付答案”。返回一个符合 JSON 格式的诊断报告不等于真的执行过工具。

### Q17：自动规划在哪里？需要单独的 Planner 吗？

基本调查中模型根据当前消息决定下一步，本身就包含动态决策，不必额外有一个独立 Planner Agent。当前 CLI 还有 `--extended-planning` / TodoWrite 相关能力，具体看提示词与工具；本次命令没有启用并验证这个扩展，不能声称已经实现完整多角色规划系统。

### Q18：Prompt Cache、历史压缩、长期记忆有什么区别？

Prompt Cache 是提供商对可复用输入前缀的缓存机制，通常影响计费和延迟，不代表删除了历史或扩大上下文窗口。历史压缩是生成更短的摘要。长期记忆是跨任务存储并检索信息，需要额外设计。本次不能凭字段存在就宣称命中缓存或具备长期记忆。

## 17. 用真实 trace 自己对照一次

文件：`/home/ac/data16t/mjj/holmesgpt/interview-lab/deepseek-trace.json`。

根级 `tool_calls` 是框架收集的执行记录；`messages` 中 assistant 消息里的 `tool_calls` 是模型当时提出的调用。两者职责不同，不要只因字段同名就当成同一个结构。

这次 `messages` 共 9 条，角色顺序是：

```text
0 system      系统说明
1 user        你的调查请求
2 assistant   提出 read_checkout_events 和 read_checkout_pool
3 tool        事件工具结果
4 tool        连接池工具结果
5 assistant   提出 docker_ps_all 和 docker_images
6 tool        某一个 Docker 工具结果
7 tool        另一个 Docker 工具结果
8 assistant   最终回答
```

同一批工具结果可能因执行完成顺序不同而变动，最终以 `tool_call_id` 和 `name` 判断，不要记死序号。

先做四个练习：

1. 找到第一条 assistant 的 `tool_calls[0].function.name`，回到 YAML 找同名定义。
2. 复制它的 `id`，在后面找到相同 `tool_call_id` 的 tool 消息。
3. 看 tool 的 `content`，确认事件编号来自日志返回，而不是写在用户问题中。
4. 找到 Docker 超限错误，再看最终回答：它继续完成了调查，但没有修好这个查询。

业务推断要保持边界：20/20 活跃连接与 14 个等待请求，加上等待连接 5000ms 的 503 事件，支持连接获取等待/超时这一直接原因。只有两个采样点，不能确认流量突增、连接泄漏、慢查询或长事务中的哪一个才是根因，也不能推出整个服务恢复时间。

时间字符串明确到秒；未知的是采样间隔内的行为、采集同步和更精细事件关系，不应说时间戳只精确到分钟。

## 18. 建议的阅读顺序：每次只回答一个问题

| 顺序 | 文件/入口 | 这次阅读必须回答的问题 |
|---|---|---|
| 1 | `interview-lab/toolsets.yaml` | 工具名称、描述、实际命令分别是谁用的？ |
| 2 | `interview-lab/deepseek-trace.json` | 哪条是模型请求，哪条是程序构造的结果？ |
| 3 | `core/models.py::ToolCallResult` | 调用 ID 怎样被保留并变成 tool 消息？ |
| 4 | `core/tools_utils/tool_executor.py` | 工具怎样注册、按名字查找和暴露给模型？ |
| 5 | `core/tool_calling_llm.py::_invoke_llm_tool_call` | 模型请求怎样变成真实执行？ |
| 6 | `core/tool_calling_llm.py::_call_stream` | 什么驱动下一轮，什么时候结束？ |
| 7 | `core/llm.py::completion` | 请求怎样通过 LiteLLM 发到提供商？ |
| 8 | `main.py::ask` 和 `config.py` | 参数怎样组装出 Agent？ |
| 9 | `core/tools_utils/tool_context_window_limiter.py` | 为什么 Docker 大输出被拒绝？ |
| 10 | `core/truncation/` | 长调查怎样摘要，摘要可能丢什么？ |
| 11 | `plugins/toolsets/mcp/toolset_mcp.py` | 外部工具怎样发现和调用？ |
| 12 | `server.py`、`holmes_operator/` | 人工命令怎样扩展成服务和自动触发？ |

本表省略的 `core/`、`plugins/` 路径都位于 `holmes/` 下。第一轮只读到第 6 步也可以，能画出消息和执行的往返关系后再看其他能力。

## 19. 能用于面试的项目描述边界

当前可以据实说明：已经部署并运行基于 HolmesGPT 的 CLI 故障诊断实验，接入 DeepSeek，配置自定义事件和连接池工具，完成多轮调查，保存 trace，并能解释工具注册、调用 ID、执行回填、并行、超限和证据不足的边界。

当前还不能作为个人已实现成果说明：独立开发整个上游系统、完成向量知识库、部署 Operator、实现多 Agent、完成长期记忆、验证高并发生产性能、显著提高诊断准确率。这些都需要对应实现或实测证据。

可以深入掌握并讨论上游的架构设计；如果后续做修改，再单独记录修改前问题、代码方案、测试和效果。技术深度来自能解释约束、失败和取舍，而不只是列出 Agent 术语。

## 20. 本地参考文件

- CLI 与配置：`holmes/main.py`、`holmes/config.py`
- Agent 与模型：`holmes/core/tool_calling_llm.py`、`holmes/core/llm.py`
- 工具协议与执行：`holmes/core/tools.py`、`holmes/core/models.py`、`holmes/core/openai_formatting.py`、`holmes/core/tools_utils/tool_executor.py`
- 工具加载：`holmes/core/toolset_manager.py`
- Docker 定义：`holmes/plugins/toolsets/docker.yaml`
- MCP 实现和文档：`holmes/plugins/toolsets/mcp/toolset_mcp.py`、`docs/data-sources/remote-mcp-servers.md`
- 上下文：`docs/reference/context-management.md`、`holmes/core/tools_utils/tool_context_window_limiter.py`、`holmes/core/truncation/`
- Skills：`holmes/plugins/skills/README.md`、`docs/reference/skills.md`
- API：`server.py`、`docs/reference/http-api.md`
- Operator：`holmes_operator/`、`docs/operator/index.md`
- 评测：`tests/llm/`、`docs/development/evaluations/index.md`

本次报告通过静态源码、配置和已有 trace 核对，没有新运行模型请求、部署服务或执行故障注入。
