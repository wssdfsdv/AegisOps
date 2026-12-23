<div align="center">

# AegisOps

**面向 GPU 服务器与集群场景的智能运维 Agent**

用自然语言发起调查，让 Agent 查询运行状态、关联日志与指标，并整理诊断依据和处理建议。

[快速开始](#快速开始) · [运行原理](#运行原理) · [扩展工具](#扩展工具) · [开发路线](#开发路线)

</div>

## 项目介绍

AegisOps 面向 GPU 服务器管理员与 AI 基础设施维护者，将分散的系统查询组织成连续的故障调查流程。用户描述问题后，Agent 根据可用工具查询服务器、容器或观测平台，结合执行结果决定下一步，最终给出有证据支持的分析。

典型问题包括：

- 服务器当前负载如何，CPU、内存与磁盘是否存在压力？
- GPU 利用率和显存占用如何，哪些进程正在使用资源？
- 容器是否正常运行，相关时间段内有哪些错误日志？
- 请求失败是否与连接池、资源限制或服务异常有关？

项目基于 [HolmesGPT](https://github.com/HolmesGPT/holmesgpt) 构建，沿用其 Agent 引擎、工具系统和模型适配能力，围绕 GPU 运维场景开展配置、验证与扩展。当前 Python 包及 CLI 命令仍使用 `holmesgpt` / `holmes` 名称。

## 核心能力

| 能力 | 说明 |
|---|---|
| 自然语言调查 | 提交问题，在交互会话中连续追问 |
| 动态工具调用 | 将工具名称、描述和参数提供给模型，由模型选择后交给程序执行 |
| 多轮执行反馈 | 查询结果与错误回填到对话，支持继续取证和调整查询 |
| 服务器资源查询 | 通过 Bash 工具查询 GPU、负载、内存、磁盘和进程，取决于本机命令与权限 |
| 容器与观测平台集成 | 提供 Docker、Kubernetes、Prometheus 等集成，使用前需配置对应数据源 |
| 执行控制 | 支持命令审批、执行超时、重复调用检测与最大调查轮次 |
| 上下文管理 | 对超大工具结果进行落盘或错误降级，对过长历史进行摘要压缩 |
| 调查记录 | 可保存消息历史、工具调用和执行结果，便于回看调查过程 |
| 扩展接口 | 支持 YAML 工具、Python Toolsets 和 MCP 工具服务接入 |

本地已完成模型接入、自定义 YAML 工具调查及真实服务器资源查询验证。MCP 多节点部署、独立 GPU Python 工具集和 RAG 知识库列入后续开发路线。

## 运行原理

```mermaid
flowchart TD
    A[用户提出运维问题] --> B[组织问题、历史与可用工具说明]
    B --> C[大模型决定下一步]
    C --> D{是否调用工具}
    D -->|是| E[检查参数与审批要求]
    E --> F[执行系统命令或调用数据源]
    F --> G[处理结果大小并回填数据或错误]
    G --> B
    D -->|否| H[输出结论、证据与处理建议]
```

模型提出工具名称和参数，实际操作由 Python 程序完成。例如，调查 GPU 状态时，模型可以选择 Bash 工具执行 `nvidia-smi`，再根据结果查询相关进程或日志。一次调查受最大轮次等执行条件限制。

## 快速开始

### 1. 安装项目

建议使用 Python 3.11 或 3.12。仓库声明的 Python 支持范围见 [pyproject.toml](pyproject.toml)。

```bash
git clone https://github.com/wssdfsdv/AegisOps.git
cd AegisOps

python3 -m venv .venv
source .venv/bin/activate
python -m pip install "poetry==1.8.5"
poetry install --with dev
```

### 2. 配置模型

以 Anthropic 为例，交互输入密钥，避免把密钥写进命令或仓库：

```bash
IFS= read -rsp 'Anthropic API key: ' ANTHROPIC_API_KEY
printf '\n'
export ANTHROPIC_API_KEY
```

其他模型提供商的配置参见 [模型接入文档](docs/ai-providers/index.md)。密钥名称、模型标识和 API 地址应与实际提供商匹配。

### 3. 启动交互调查

```bash
poetry run holmes ask \
  --model anthropic/claude-sonnet-4-5-20250929 \
  --max-steps 10 \
  --show-tool-output \
  --json-output-file server-trace.json
```

进入后输入：

> 请检查本机 GPU、CPU、内存和磁盘的当前状态。只做只读查询，不修改配置或重启服务。根据实际结果说明异常和待确认事项。

后续可在同一会话继续追问，输入 `/exit` 退出。查询命令需要在运行环境中可用；例如 GPU 查询需要 NVIDIA 驱动和 `nvidia-smi`。涉及未预先允许的命令时，CLI 可能请求人工确认。

指定 JSON 输出文件后，交互模式在每次回答完成后更新记录。同名文件会覆盖更新；中途退出时，尚未完成的一轮不保证已保存。当前交互保存中的累计费用与 token 字段未汇总，不能直接用于成本评测。

## 扩展工具

### YAML 工具

下面是自定义文件格式示例。将日志路径替换为实际可读文件；它不会自动创建日志。

```yaml
toolsets:
  server_events:
    enabled: true
    description: "读取指定服务事件"
    tags: [core]
    tools:
      - name: read_service_events
        description: "读取服务最近的事件，检查错误及事件编号"
        command: "tail -n 100 /path/to/service-events.log"
```

保存为 `toolsets.yaml` 后，在启动命令中增加：

```bash
--custom-toolsets toolsets.yaml
```

`name` 定义模型可选择的工具名称，`description` 说明用途，`command` 绑定实际操作。自定义工具会与启用的内置工具一起加载，不等于任务级工具白名单。

### Python 与 MCP

需要参数校验、结构化数据解析或专门错误处理时，可基于 `Tool` / `Toolset` 接口扩展 Python 工具。外部工具服务可通过 `mcp_servers` 配置接入，具体参见：

- [自定义工具集](docs/data-sources/custom-toolsets.md)
- [MCP 服务接入](docs/data-sources/remote-mcp-servers.md)
- [Bash 工具与审批规则](docs/data-sources/builtin-toolsets/bash.md)

## 项目结构

```text
holmes/
├── main.py                    CLI 入口
├── config.py                  配置加载与组件创建
├── interactive.py             交互终端与人工审批
├── core/
│   ├── tool_calling_llm.py     Agent 调查循环
│   ├── llm.py                 模型调用与 LiteLLM 适配
│   ├── tools.py               工具接口与执行结果
│   ├── toolset_manager.py     工具集加载与状态管理
│   ├── tools_utils/           工具执行辅助与结果存储
│   └── truncation/            历史对话压缩
└── plugins/
    ├── toolsets/              数据源集成与 MCP 适配
    ├── skills/                排查知识与操作指南
    └── prompts/               提示词模板
server.py                      HTTP API 服务
holmes_operator/               Kubernetes 检查任务控制器
tests/                         测试与 Agent 评测
docs/                          使用和开发文档
```

## 开发路线

- [ ] 独立 GPU、进程和系统日志 Python 工具集，统一节点身份、采集时间与错误信息。
- [ ] MCP 多节点部署与节点范围控制，验证节点不可达和部分查询失败的处理。
- [ ] 结构化诊断状态与增量摘要，对比证据保留、调用成本和任务完成情况。
- [ ] 运维知识库：关键词与向量混合检索、精排、文档来源引用。
- [ ] 可复现的 GPU 故障评测，记录正确率、无效调用、耗时与 token 消耗。

## 执行与数据边界

工具以实际执行进程及数据源凭据的权限运行。命令审批控制是否执行，不能代替操作系统权限隔离；Python 虚拟环境也不是沙箱。接入生产资源前应限定可用操作、查询范围和执行身份。

模型分析所需的工具结果会发送到所配置的模型服务。API 密钥、真实服务器 trace、敏感日志和个人配置应保留在受控位置，避免提交到公开仓库。

## 文档与来源

- [交互使用](docs/walkthrough/interactive-mode.md)
- [上下文管理](docs/reference/context-management.md)
- [HTTP API](docs/reference/http-api.md)
- [后台检查 Operator](docs/operator/index.md)
- [Agent 评测](docs/development/evaluations/index.md)
- [上游 HolmesGPT 项目](https://github.com/HolmesGPT/holmesgpt)

## 许可证

本项目遵循 [Apache License 2.0](LICENSE)，保留上游版权和许可证声明。HolmesGPT 由 Robusta.dev 发起；AegisOps 的项目名称不代表其拥有上游项目的 CNCF 身份或背书。
