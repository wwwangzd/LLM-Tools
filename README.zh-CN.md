# README

本仓库收录工作区协作技能、模型迁移工具和 Agent 协作规则模板。

英文版：[README.md](README.md)

## 目录

- [`AGENTS.example.md`](AGENTS.example.md) 可选的 Agent 协作规则模板。需要启用时，将它复制到目标项目并命名为 `AGENTS.md`。
- `model-move/`：x86 + CUDA 模型迁移到 ARM + 昇腾 NPU 的工具。
  - `prompts/`
    - `migrate-project-summary.prompt.md`：分析模型服务项目结构、关键文件职责与服务运行顺序。
  - `skills/`
    - `torch-cuda-to-euler-npu-migration/`：基于项目摘要和运行环境信息生成面向 OpenEuler + Ascend NPU 的 Dockerfile 与 requirements.txt。
- `workspace-workflows/`：提供工作区协作开发自动化流所需的 Codex skills。
  - `bootstrap-requirement-worktree/`：归档需求名称、来源与 PRD 链接，并从目标仓库最新远端默认分支创建隔离 worktree。
  - `brainstorm/`：针对方向尚未确定的工作决策发散思路并比较方案。
  - `git-safe-commit/`：审查当前 Git 改动的敏感信息风险，并在通过后生成规范 commit message 完成提交。
  - `issue-solve/`：整理并评估问题、改进或实现需求，按用户规则实施并汇总结果，适用于单项和清单。
  - `maintain-workspace-context/`：维护多仓库工作区的协作规范、仓库上下文和共享文档。
  - `test-driven-development/`：使用红—绿—重构循环指导功能开发和 Bug 修复。
  - `verification-before-completion/`：在提交或声称完成前执行最新且与风险相称的验证。
