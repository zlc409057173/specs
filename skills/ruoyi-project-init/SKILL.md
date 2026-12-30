---
name: ruoyi-project-init
description: 按既定规范体系建立若依二次开发项目的目录骨架、7 份 Agent.md 规范文件，并在确定若依版本后执行代码规范定稿、下载对应官方分支至 src/。用于建立/初始化若依项目、按规范建项目、询问若依候选版本或确认若依版本时。未指定版本时仅输出候选版本列表并等待确认；已指定版本时回显版本确认结果并直接执行初始化。
agent_created: true
---

# 若依项目骨架与规范体系初始化

## 1. 输入契约

- **目标目录（必需）**：项目根目录绝对路径。已存在则保留原有 `.git`、`.gitignore` 等文件，不覆盖。
- **若依版本（可选）**：未指定或信息不足时走流程 A；可唯一映射时走流程 B。

固定候选版本（与 `references/specs/src/Agent.md` 第 2 节适配表一致，不动态探测新分支）：

| 标准名 | 官方仓库 | 官方分支 | 版本基线 |
|---|---|---|---|
| RuoYi-Vue（Spring Boot 2） | `https://gitee.com/y_project/RuoYi-Vue.git` | `springboot2` | SB 2.5.15 / Java 8 / springfox 3.0.0 |
| RuoYi-Vue（Spring Boot 3） | `https://gitee.com/y_project/RuoYi-Vue.git` | `springboot3` | SB 3.5.16 / Java 17 / springdoc 2.10.0 |
| RuoYi-Cloud（Spring Boot 2） | `https://gitee.com/y_project/RuoYi-Cloud.git` | `springboot2` | SB 2.7.18 / Java 8 / SC 2021.0.9 / Nacos 2.x / springdoc 1.6.9 |
| RuoYi-Cloud（Spring Boot 3） | `https://gitee.com/y_project/RuoYi-Cloud.git` | `springboot3` | SB 3.5.16 / Java 17 / SC 2025.0.3 / Nacos 3.x / springdoc 2.10.0 |

官方 `master`（Spring Boot 4.x）不在候选内。

## 2. 流程决策

**流程 A｜未指定版本或存在歧义**
1. 输出上述 4 个候选版本列表，注明 `master`（SB 4.x）不在候选内。
2. 提示用户选择其一；**不创建目录、不写文件、不下载框架**。

**输入归一化与判定**
- 接受别名：`RuoYi-Vue + SB3`、`Vue springboot3`、`Cloud SB2` 等，映射到上表唯一标准名。
- 只给产品名（「若依」「RuoYi-Vue」）或只给 Spring Boot 版本时 → 回流程 A，不推断。
- 不在 4 个候选内（如 SB4、`master`）→ 明确拒绝，说明当前规范仅覆盖 4 个候选，需先扩适配表。
- 已带唯一可映射版本 = 已完成指定与确认，回显「版本确认结果」后**直接执行流程 B**，不再多一轮等待。

## 3. 流程 B｜执行步骤

### 步骤 1｜前置检查

- 目标目录不存在则创建。
- 检查 `<目标目录>/src/`：若已存在且非空，中止并列出冲突文件，不覆盖。
- 保留目标目录原有 `.git`、`.gitignore`，不修改、不执行任何 git 写操作（commit/push/branch/tag 等）。

### 步骤 2｜联网核对选定分支 `pom.xml`

按 `src/Agent.md` 第 9 节，读取选定仓库对应分支根 `pom.xml`，核对 Spring Boot / Java / Swagger 依赖与原生模块名：
- 与适配表有出入 → 以实际 `pom.xml` 为准更新该列，并注明核对日期。
- 网络不可用 → 不猜测，在输出中标注「未核对，待按 `pom.xml` 复核」，继续执行后续步骤。

### 步骤 3｜创建目录骨架

创建以下固定目录：

```text
<project>/
├── docs/
│   ├── 00_索引/
│   ├── 01_立项/
│   ├── 02_需求/
│   │   └── 若依基线/
│   ├── 03_设计/
│   │   ├── architecture/
│   │   ├── backend/
│   │   └── frontend/design/
│   ├── 04_测试/
│   │   ├── 02_测试用例/
│   │   └── 03_测试报告/
│   ├── 05_部署运维/
│   └── 06_项目管理/02_会议纪要/
├── src/
├── git/
├── review/
├── ai/
└── deploy/
    ├── database/
    ├── docker/
    ├── config/
    ├── scripts/
    └── artifacts/
```

创建以下固定命名的空白文档（内容留空，后续按规范填写）：

```text
README.md
docs/00_索引/README.md、docs/00_索引/CHANGELOG.md
docs/01_立项/01_立项说明.md、02_可行性分析.md、03_若依框架选型说明.md
docs/02_需求/00_需求总览.md
docs/03_设计/architecture/01_架构设计.md、02_技术选型与ADR.md、03_部署架构.md、04_安全设计.md
docs/03_设计/backend/01_模块与分层设计.md、02_数据库设计.md、03_接口设计.md、04_核心流程设计.md、05_异常与错误码.md
docs/03_设计/frontend/01_页面与交互说明.md
docs/04_测试/01_测试计划.md、04_缺陷与回归清单.md
docs/05_部署运维/01_环境说明.md、02_部署手册.md、03_配置清单.md、04_回滚方案.md、05_监控告警.md、06_应急预案.md、07_运维手册.md
docs/06_项目管理/01_排期与WBS.md、03_风险与问题清单.md、04_复盘.md
```

以下空目录放 `.gitkeep` 占位：`docs/02_需求/若依基线/`、`docs/03_设计/frontend/design/`、`docs/04_测试/02_测试用例/`、`docs/04_测试/03_测试报告/`、`docs/06_项目管理/02_会议纪要/`、`deploy/database/`、`deploy/docker/`、`deploy/config/`、`deploy/scripts/`、`deploy/artifacts/`。

**不预建**：`V1/`、`V2/` 版本目录及 `{功能名}.md` 需求/用例/报告文件、`部署执行记录.md`、`check_docs.py`、`若依基线/` 下的基线文档，均按规范从实际出发。

### 步骤 4｜复制 7 份规范模板

从 `references/specs/` 按相同相对路径复制到目标目录：`Agent.md`、`src/Agent.md`、`git/Agent.md`、`review/Agent.md`、`ai/Agent.md`、`deploy/Agent.md`、`deploy/database/Agent.md`。复制后逐份核对一致。

### 步骤 5｜执行定稿（仅写 3 处）

1. `src/Agent.md`：第 2 节适配表只保留选定列、删其余 3 列；第 1 节改为「已定稿：标准名 / 官方分支 / 版本基线」并去掉「版本待定」标记；第 9 节保留为将来切换版本的流程并标注当前已完成。
2. `docs/01_立项/03_若依框架选型说明.md`：写入版本结论、官方分支、Spring Boot/Java/Swagger/注册中心、判定依据与核对日期。
3. 根 `Agent.md` 第 10 节变更登记表：追加本次定稿记录（日期、文件、章节、说明）。

### 步骤 6｜下载若依框架至 `src/`

1. 克隆到临时目录：`git clone --depth 1 -b <官方分支> <官方仓库> <临时目录>`。
2. 复制临时目录内容到 `<目标目录>/src/`，**排除 `.git`**，避免与项目自身仓库嵌套冲突；保留若依原生 `src/sql/` 作为框架初始化脚本来源。
3. 克隆或复制失败：输出「下载失败 + 仓库地址 + 分支 + 原因」并中止，不静默换源、不部分填充。
4. 来源与分支写入 `docs/01_立项/03_若依框架选型说明.md`。

## 4. 输出格式

流程 A 输出候选版本列表 + 待确认提示；流程 B 固定输出三段：

1. **版本确认结果**：标准名、官方分支、版本基线、pom 核对状态。
2. **最终目录结构说明**：树形目录 + 定稿写入的 3 处文件 + 不预建项说明。
3. **下载目标路径**：`<目标目录>/src/` + 来源仓库与分支。

## 5. 边界

- 不执行 git 写操作（commit/push/merge/tag 等）；克隆仅用于获取框架源码。
- 不覆盖已存在文件，不改写若依原生代码与原生 sql。
- 需求、测试用例与若依基线文档按实际开发从零创建，不预置示例功能。

## 6. 资源

- `references/specs/`：7 份规范模板原文（对应目标项目内 7 份 `Agent.md` 的相对路径）。
