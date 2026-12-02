# CMU-Agents

CMU 11-768 AI Agents（Fall 2026）作业学习仓库。三个目录导入自课程官方仓库，保留原始题目、起始代码和测试，供后续独立完成作业。

| 目录 | 内容 | 官方来源 |
| --- | --- | --- |
| `assignment-1/` | Agent Harness、上下文压缩和国际象棋 Agent | [cmu-agents/assignment-1](https://github.com/cmu-agents/assignment-1) |
| `assignment-2/` | 数据可视化 Agent 评测器和任务设计 | [cmu-agents/assignment-2](https://github.com/cmu-agents/assignment-2) |
| `assignment-3/` | scottyrl 强化学习框架、同步与异步 GRPO | [cmu-agents/assignment-3](https://github.com/cmu-agents/assignment-3) |

每个目录先阅读 `ASSIGNMENT.md`，再按其 `README.md` 和安装说明配置环境。各作业的依赖环境分别管理。

## 克隆

```bash
git clone --recurse-submodules https://github.com/RivenZhang01/CMU-Agents.git
cd CMU-Agents
```

已经普通克隆的仓库可补充初始化 A1 的 `chess_app`：

```bash
git submodule update --init --recursive
```

## 同步官方更新

三个作业以 Git subtree 方式导入，可直接在本仓库修改和提交。导入记录见 Git 历史及 `UPSTREAM.json`。

在工作区干净时，从仓库根目录执行对应命令：

```bash
git subtree pull --prefix=assignment-1 https://github.com/cmu-agents/assignment-1.git main --squash
git subtree pull --prefix=assignment-2 https://github.com/cmu-agents/assignment-2.git main --squash
git subtree pull --prefix=assignment-3 https://github.com/cmu-agents/assignment-3.git main --squash
git submodule update --init --recursive
```

更新可能需要合并自己与上游对同一文件的修改。`UPSTREAM.json` 记录首次导入的版本；后续同步版本以 Git subtree 提交记录为准。

## 来源与使用

原始作业由 CMU 11-768 课程团队提供，作者信息和使用要求见各目录内的说明。本仓库未对上游内容额外授予许可。API 密钥、`.env` 和本地虚拟环境不应提交。
