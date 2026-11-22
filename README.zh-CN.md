# agentsmd

[English](README.md) | [简体中文](README.zh-CN.md)

**根据代码仓库真实结构自动生成 `AGENTS.md`，并持续校验它是否仍然真实有效。**

[![CI](https://github.com/NPLMSHJTR/agentsmd/actions/workflows/ci.yml/badge.svg)](https://github.com/NPLMSHJTR/agentsmd/actions/workflows/ci.yml)
![python](https://img.shields.io/badge/python-3.11%2B-blue)
![license](https://img.shields.io/badge/license-MIT-green)
![dependencies](https://img.shields.io/badge/dependencies-zero-brightgreen)

`AGENTS.md` 是编码智能体（Codex、Cursor、Claude Code 等）在修改仓库前必读的指南文件：怎么跑测试、哪些目录重要、哪些地方不能动。

这类文档通常会出两个问题：一是根本没人写，智能体每次会话都要重新摸索构建命令；二是写了但三个月后构建方式变了，文档还让智能体运行早已不存在的命令，导致静默失败和高昂试错成本。

`agentsmd` 同时解决这两个问题：既可以根据磁盘上的真实文件生成草稿，也能随时校验现有 `AGENTS.md` 是否与当前仓库保持一致。

```console
$ agentsmd verify

E AGENTS.md — 2 error, 1 warning
    error AG002 `src/main.ts` is referenced but does not exist
         This is the most common way an AGENTS.md goes stale.
    error AG003 `npm install` uses npm, but this repository uses pnpm
         A wrong package manager produces a lockfile in the wrong format.
    warn  AG007 the repository has a test command but the file never mentions tests
         Add `pnpm test`.
```

## 操作工作流与流程图

```mermaid
flowchart LR
    A["1. 探测仓库结构<br/>(agentsmd detect .)"] --> B["2. 生成文档草稿<br/>(agentsmd generate .)"]
    B --> C["3. 补充团队规范<br/>(人工编辑末尾章节)"]
    C --> D["4. 本地 / CI 校验<br/>(agentsmd verify . --strict)"]
    D -->|通过: exit 0| E["AGENTS.md 与代码保持同步"]
    D -->|命中 AG001..AG007: exit 1| C
```

**端到端操作工作流示例：**

```bash
# 第一步：扫描仓库中真实存在的构建、测试与包管理器配置
agentsmd detect .

# 第二步：基于磁盘文件生成初始 AGENTS.md（每行可溯源）
agentsmd generate .

# 第三步：在文档末尾人工补充团队约定，并在本地或 CI 中严格校验
agentsmd verify . --strict
```

## 为什么核心在于“校验”

生成文档只是一次性便利，**保持文档不过期**才是长期痛点：

- **每一行生成内容都溯源到真实文件**：没有文件依据就不写。例如 `pnpm test` 来自 `package.json`，`npx eslint .` 来自 `.eslintrc.json`。
- **不写空泛建议**：像“Write clean code”这种无法验证的话不会生成；如果手写加入，校验器也会给出提示。
- **未知项明确写未知**：若未检测到测试框架，会写 `not detected` 并提示智能体不要自行编造命令。
- **不把本机缺工具怪罪到文档上**：如果本机未安装 `pnpm`，校验器会标记为“无法检查（could not check）”而不是误报“文档过期”。

## 安装

```bash
pipx install git+https://github.com/NPLMSHJTR/agentsmd
```

或零依赖从源码运行（需要 Python 3.11+，使用标准库 `tomllib`）：

```bash
git clone https://github.com/NPLMSHJTR/agentsmd
cd agentsmd
python -m agentsmd detect .
```

## 常用命令

```bash
agentsmd detect .              # 以 JSON 输出探测到的仓库信息
agentsmd generate .            # 生成 AGENTS.md
agentsmd generate . --stdout   # 仅预览输出，不落盘
agentsmd generate . --force    # 覆盖已有 AGENTS.md
agentsmd verify .              # 校验现有 AGENTS.md
agentsmd verify . --strict     # 将警告也视为失败（适合 CI）
agentsmd verify . --format json
```

退出码说明：

| 退出码 | 含义 |
| --- | --- |
| `0` | 生成成功，或校验未发现错误 |
| `1` | 校验发现错误（或 `--strict` 模式下存在警告） |
| `2` | 参数用法错误，或未找到 `AGENTS.md` |

## CI 集成示例

```yaml
name: check AGENTS.md
on: [push, pull_request]
jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - run: pip install git+https://github.com/NPLMSHJTR/agentsmd
      - run: agentsmd verify . --strict
```

## 内置校验规则

| 规则 ID | 严重级别 | 检查内容 |
| --- | :---: | --- |
| `AG001` | error | 反引号内命令的首个可执行词是否在环境中存在 |
| `AG002` | error | 反引号内引用的文件路径是否在仓库中存在 |
| `AG003` | error | 文档中提到的包管理器是否与仓库实际锁文件/配置一致 |
| `AG004` | warning | 代码块中的 Shell 命令是否可运行 |
| `AG006` | warning | 是否包含智能体无法验证的空泛建议 |
| `AG007` | warning | 仓库存在测试或生成文件时，文档是否覆盖说明 |

每条规则的详细说明与正反示例见 [docs/rules.md](docs/rules.md)，完整前后对比示例见 [docs/example.md](docs/example.md)。

## 已知边界与不做的事

- **不代写团队约定**：生成文件最后一部分留给熟悉项目的人填写评审规范、废弃目录和完成定义。
- **不替你执行命令验证是否通过**：仅用 `shutil.which` 检查可执行文件是否存在，不运行实际构建。
- **不猜测未知值**：未知项保持为 `None`，不填充默认值。
- **语言覆盖**：深度探测支持 Node、Python、Rust、Go 与 Ruby；其余语言仅提供基础目录结构。

## 开源协议

MIT，详见 [LICENSE](LICENSE)。
