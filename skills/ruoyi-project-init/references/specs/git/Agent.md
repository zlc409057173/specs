# Git 操作规范

> 本文件为 Git 操作规范正文，与根目录 `Agent.md`（文档规范总入口）配套使用；规范定位、冲突裁决与变更登记见根 `Agent.md` 第 10 节。

## 1. 分支模型

- `master` 为唯一长期分支，承载可发布代码；不设 `develop`、`release/*` 等长期分支。
- 功能与修复从 `master` 切短生命周期分支：`feature/{功能名}`、`fix/{问题简述}`，中文或英文均需语义明确、不用空格。
- 版本发布在 `master` 上打 `V{主}.{次}` 标签（如 `V1.0`、`V1.1`），与 `deploy/database/` SQL 脚本、`docs/00_索引/CHANGELOG.md`、`docs/04_测试/03_测试报告/` 的版本号一致。
- 分支合入后即删除，不保留已合并分支。

## 2. 提交信息格式

```text
<type>(<scope>): <描述> [FR-V{版本}-{序号} / BUG-V{版本}-{序号}-{序号}]
```

- `type` 取值：`feat`、`fix`、`docs`、`test`、`refactor`、`chore`、`build`、`perf`。
- `scope` 为模块名或功能名（如 `shop`、`docs`、`deploy`）；纯文档或脚本改动用 `docs`、`build`。
- 需求、测试用例、数据库设计、接口设计或 SQL 变更，提交信息必须带根 `Agent.md` 4.5 节定义的完整需求或缺陷编号，便于从提交反查文档链路。
- 单次提交只做一件事；不将无关文件混提。

## 3. 合并与评审

- 功能/修复分支通过 PR/MR 合入 `master`，禁止直接推送 `master`。
- 合并前必须全部通过：
  1. 根 `Agent.md` 第 7 节「发布前检查清单（人工）」
  2. `src/Agent.md` 第 8 节质量门禁中的 CI `mvn test`
  3. `review/Agent.md` 代码评审清单
  4. 涉及数据库变更时，`deploy/database/Agent.md` 变更检查
- 合并方式：squash merge，保证 `master` 一个功能/修复对应一条提交，历史线性可回溯。
- 单人开发时按 `review/Agent.md` 自评并留痕（在 PR/MR 描述中记录检查结果），不强制他人审批。

## 4. 写操作权限与确认规则

### 4.1 AI 代理执行边界

- 任务授权仅覆盖工作区内与任务相关的文件改动；任何 git 写操作（branch、commit、push、merge、PR、rebase、reset、revert、amend、tag 等）未经用户明确回复确认不得执行。
- 任务完成或用户沉默不算确认；不默认 push。只有用户明确表达「允许提交/推送/合并」等指令才算确认，且仅执行被批准的操作。
- 删除/覆盖无关文件、破坏性命令必须另行确认。

### 4.2 通用红线

- `master` 禁止 force push；`rebase`、`reset --hard`、`git clean` 仅允许在未推送的本地功能分支上使用，且须先确认。
- 提交前检查待提交文件列表，禁止提交明文密钥、`.env`、本地临时文件与构建产物。
- 已发布标签禁止移动或删除；修正只能新开递增版本标签。
