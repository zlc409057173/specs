# 项目文档规范标准

## 1. 适用范围

- 本文档定义项目目录结构、文件命名、文档模板与变更规则，作为新增/修改目录与文档的唯一依据。
- 代码级规范（JavaDoc、单元测试、Swagger、安全与架构红线）不在本文档展开，统一执行 `src/Agent.md`。
- 项目基于若依框架二次开发：全部代码（含若依框架代码，以及后续在若依框架内新增的自建模块）统一放在 `src/` 目录下，不另建与 `src/` 同级的代码目录。具体模块名以实际若依版本为准。

## 2. 目录结构

> 本节 `V1/`、`V2/` 仅为版本目录命名示意，不代表已确定的交付范围。实际版本划分与功能清单按项目规划确定，需求与测试用例均从实际出发，按规范逐功能创建。

```text
<project>/
├── docs/
│   ├── 00_索引/
│   │   ├── README.md                 # 文档导航、阅读顺序、负责人
│   │   └── CHANGELOG.md              # 版本变更总览，按 V1.0 / V1.1 分节
│   ├── 01_立项/
│   │   ├── 01_立项说明.md
│   │   ├── 02_可行性分析.md
│   │   └── 03_若依框架选型说明.md
│   ├── 02_需求/
│   │   ├── 00_需求总览.md            # 只做索引：版本范围 + 功能文件清单
│   │   ├── V1/                       # 版本目录，按实际交付批次创建
│   │   │   └── {功能名}.md           # 一个管理功能一个文件，按实际需求创建
│   │   ├── V2/
│   │   │   └── {功能名}.md
│   │   └── 若依基线/                 # 若依自带功能介绍，与自研需求物理隔开
│   │       └── {按实际版本菜单}.md   # 以选定分支实际菜单为准，按菜单逐个创建
│   ├── 03_设计/
│   │   ├── architecture/
│   │   │   ├── 01_架构设计.md
│   │   │   ├── 02_技术选型与ADR.md
│   │   │   ├── 03_部署架构.md
│   │   │   └── 04_安全设计.md
│   │   ├── backend/
│   │   │   ├── 01_模块与分层设计.md
│   │   │   ├── 02_数据库设计.md
│   │   │   ├── 03_接口设计.md
│   │   │   ├── 04_核心流程设计.md
│   │   │   └── 05_异常与错误码.md
│   │   └── frontend/
│   │       ├── 01_页面与交互说明.md
│   │       └── design/               # 设计稿、切图
│   ├── 04_测试/
│   │   ├── 01_测试计划.md            # 全局策略、环境、准入准出，按版本分节
│   │   ├── 02_测试用例/              # 按版本目录归纳，与 02_需求 同版本同功能名一一对应
│   │   │   ├── V1/
│   │   │   │   └── {功能名}.md
│   │   │   └── V2/
│   │   │       └── {功能名}.md
│   │   ├── 03_测试报告/              # 按发布批次出，放行决策为版本级
│   │   │   ├── V1.0_测试报告.md
│   │   │   └── V2.0_测试报告.md
│   │   └── 04_缺陷与回归清单.md      # 全局台账：缺陷汇总 + 版本级回归结论
│   ├── 05_部署运维/
│   │   ├── 01_环境说明.md
│   │   ├── 02_部署手册.md
│   │   ├── 03_配置清单.md
│   │   ├── 04_回滚方案.md
│   │   ├── 05_监控告警.md
│   │   ├── 06_应急预案.md
│   │   └── 07_运维手册.md
│   └── 06_项目管理/
│       ├── 01_排期与WBS.md
│       ├── 02_会议纪要/
│       ├── 03_风险与问题清单.md
│       └── 04_复盘.md
├── src/                          # 全部代码：若依框架代码 + 在若依框架内新增的模块
│   └── Agent.md                  # 代码规范正文（基线条款 + 版本适配表）
├── git/                          # Git 操作规范
│   └── Agent.md
├── review/                       # 代码评审（CR）清单
│   └── Agent.md
├── ai/                           # AI 协作规范
│   └── Agent.md
├── deploy/                       # 部署与环境相关文件，与 src/ 同级
│   ├── Agent.md                  # 发布与部署流程
│   ├── database/                 # 建表与升级脚本：V1.0__init.sql、V1.1__*.sql
│   │   └── Agent.md              # 数据库变更执行规范
│   ├── docker/                   # 环境搭建用 docker compose yml 等文件
│   ├── config/                   # 环境配置模板（不含密钥）
│   ├── scripts/                  # 构建、部署、备份脚本
│   └── artifacts/                # 原型、设计稿、发布包
└── README.md                     # 项目定位、启动方式、目录说明、负责人
```

### 目录职责与版本标识

| 目录 | 职责 | 是否带版本标识 |
|---|---|---|
| `00_索引` | 文档导航、变更总览 | 否（CHANGELOG 内按版本分节） |
| `01_立项` | 立项依据、框架选型 | 否 |
| `02_需求` | 自研需求按版本目录归纳、功能单文件；若依基线单列 | 是（`V{版本}/{功能名}.md`） |
| `03_设计` | 架构、数据库、接口、流程、错误码、前端说明 | 否（单文件内按 `## V1` / `## V2` 分节） |
| `04_测试` | 计划全局、用例按版本目录归纳、报告按版本、缺陷台账全局 | 用例与报告是，计划与台账否 |
| `05_部署运维` | 环境、部署、配置、回滚、监控、应急、运维 | 否 |
| `06_项目管理` | 排期、会议、风险、复盘 | 否 |
| `src/` | 全部代码：若依框架代码 + 框架内新增模块；`Agent.md` 为代码规范正文 | 否 |
| `git/` | Git 操作规范（`Agent.md`） | 否 |
| `review/` | 代码评审清单（`Agent.md`） | 否 |
| `ai/` | AI 协作规范（`Agent.md`） | 否 |
| `deploy/` | 部署与环境相关文件；`Agent.md` 为发布与部署流程 | 见子目录 |
| `deploy/database/` | 建表与升级脚本；`Agent.md` 为数据库变更执行规范 | 是（`V{主版本}.{次版本}__描述.sql`） |
| `deploy/docker/` | 环境搭建用 docker compose yml 等文件 | 否 |

## 3. 命名规范

1. **目录编号**：`docs/` 下固定 `00_`~`06_` 两位数字前缀，顺序不变、不重排；目录内全局文档沿用 `01_xxx.md`、`02_xxx.md` 顺延编号，新增不改动已有编号。
2. **版本目录**：`02_需求/` 与 `04_测试/02_测试用例/` 下按交付批次建 `V1/`、`V2/` 等目录，版本只由目录承载，文件名不带版本前缀。
3. **功能文件**：`V{版本}/{功能名}.md`，不带数字前缀。在 `02_需求/V{版本}/` 与 `04_测试/02_测试用例/V{版本}/` 两侧**同版本、同功能名**，便于一一对应。
4. **版本标识适用范围**：仅需求目录、测试用例目录、测试报告、SQL 脚本带版本标识；设计、计划、运维、管理类文档不带版本前缀，采用单文件内按版本分节追加，保证单一事实源。
5. **字符约定**：文件名统一中文 + 下划线，不用空格；`00_需求总览.md` 与 `02_需求/若依基线/` 属于固定命名例外。
6. **若依基线文档**：描述框架已有能力，「验收标准」可简化为「现有能力说明 + 使用限制」，不与自研需求混写。

## 4. 版本与变更规则

### 4.1 两级版本号

| 层级 | 格式 | 用途 |
|---|---|---|
| 交付批次 | `V1`、`V2` | 需求目录、测试用例目录名；`00_需求总览.md` 分组 |
| 发布/迭代 | `V1.0`、`V1.1`、`V2.0` | SQL 脚本、测试报告、CHANGELOG 分节 |

对应关系：V1 批次首次发布为 V1.0，补丁或增量依次为 V1.1、V1.2。

### 4.2 跨版本文件演进

- 某功能在新版本有变更 → 在 `V2/` 下新建 `{功能名}.md`（需求与用例两侧同时新建）。
- 新版本未改动的功能 → 不复制旧文件，沿用旧版本目录下的文件。
- 设计类文档在既有文件内追加 `## V2` 分节，不另起文件。

### 4.3 文档同步门槛（硬性）

任一功能发生需求、表结构或接口变更时，必须同步以下全部产出，漏更即视为未完成，不得进入测试与发布：

1. `docs/02_需求/V{版本}/{功能名}.md`
2. `docs/04_测试/02_测试用例/V{版本}/{功能名}.md`
3. `docs/03_设计/backend/02_数据库设计.md` 对应版本分节（涉及表结构变更时）
4. `docs/03_设计/backend/03_接口设计.md` 对应版本分节（涉及接口变更时，含权限标识、角色要求、主要错误码）
5. `deploy/database/V{主}.{次}__*.sql` 新增脚本（涉及表结构或菜单/字典数据变更时；纯需求或接口调整不新建 SQL）
6. `docs/00_索引/CHANGELOG.md` 对应版本分节
7. `docs/02_需求/00_需求总览.md` 索引更新

### 4.4 SQL 脚本

- 按版本号递增，只增不改；已发布脚本禁止修改，后续变更只能新开递增脚本。
- 单份脚本内顺序：建表/改表 DDL → 菜单与按钮权限 → 字典数据 → 初始化数据。
- 菜单及权限字段以实际若依版本的 `sys_menu` 等表结构为准，不臆造字段。

### 4.5 编号关联

```text
FR-V{版本}-{功能序号}（需求）
  → FR-V{版本}-{功能序号}-AC-{验收序号}（验收标准）
  → TC-V{版本}-{功能序号}-{用例序号}（用例）
  → BUG-V{版本}-{功能序号}-{缺陷序号}（缺陷）
```

- 唯一性规则：功能序号按 `00_需求总览.md` 首次登记顺序递增、不复用；验收、用例、缺陷序号各自从 01 起递增，均带完整需求编号，不得使用文件内简写编号跨文件引用。
- 用例文件首行写明对应需求文件路径；用例「关联验收」列必须填完整验收编号。
- 缺陷台账字段含：编号、版本、所属功能、关联用例（必填完整用例编号）、等级、根因、修复版本、回归结论。
- 防重复：执行明细只写在功能用例文件，全局缺陷台账只做缺陷汇总与版本级回归结论，不抄用例。

## 5. 强制模板

需求文件与测试用例文件采用固定模板，新建时必须套用；其余文档只约束第 6 节必写条目，不强制章节顺序。

### 5.1 需求文件模板

适用路径：`docs/02_需求/V{版本}/{功能名}.md`

```markdown
# {功能名}

- 所属版本：V{版本}
- 需求编号：FR-V{版本}-{序号}
- 负责人：
- 状态：待开发

## 1. 背景与目标

## 2. 角色与权限
| 角色 | 权限标识 | 说明 |
|---|---|---|

## 3. 功能清单
| 编号 | 功能点 | 说明 |
|---|---|---|

## 4. 字段与校验规则
| 字段 | 类型/长度 | 必填 | 校验规则 | 说明 |
|---|---|---|---|---|

## 5. 业务规则与异常流程

## 6. 验收标准
| 编号 | 场景 | 前置条件 | 预期结果 |
|---|---|---|---|
| FR-V{版本}-001-AC-001 | 正常 |  |  |
| FR-V{版本}-001-AC-002 | 边界 |  |  |
| FR-V{版本}-001-AC-003 | 异常 |  |  |

## 7. 关联产出
| 类型 | 位置 |
|---|---|
| 数据表 | docs/03_设计/backend/02_数据库设计.md |
| 建表脚本 | deploy/database/V{主}.{次}__*.sql（涉及表结构或菜单/字典变更时填写，否则删除本行） |
| 接口 | docs/03_设计/backend/03_接口设计.md |
| 测试用例 | docs/04_测试/02_测试用例/V{版本}/{功能名}.md |
```

### 5.2 测试用例文件模板

适用路径：`docs/04_测试/02_测试用例/V{版本}/{功能名}.md`

```markdown
# {功能名} · 测试用例

- 对应需求：docs/02_需求/V{版本}/{功能名}.md
- 版本：V{版本}
- 负责人：
- 执行环境：

## 用例清单
| 用例编号 | 关联验收 | 场景 | 前置条件 | 操作步骤 | 预期结果 | 优先级 | 执行结果 | 缺陷编号 |
|---|---|---|---|---|---|---|---|---|
| TC-V{版本}-001-01 | FR-V{版本}-001-AC-001 | 正常 |  |  |  | P0 |  |  |
| TC-V{版本}-001-02 | FR-V{版本}-001-AC-002 | 边界 |  |  |  | P0 |  |  |
| TC-V{版本}-001-03 | FR-V{版本}-001-AC-003 | 异常 |  |  |  | P1 |  |  |

## 回归记录
| 日期 | 关联缺陷 | 回归范围 | 结果 |
|---|---|---|---|
```

## 6. 其他文档必写条目

| 阶段 | 文档 | 必写条目 |
|---|---|---|
| 00 索引 | README.md | 项目定位、目录说明、启动命令、技术栈、负责人、文档链接 |
| 00 索引 | CHANGELOG.md | 版本号、日期、变更类型（新增/修改/修复/删除）、影响范围、升级注意事项 |
| 01 立项 | 01_立项说明.md | 背景与痛点、量化目标、范围（In/Out）、干系人、成功标准、时间/预算/合规约束 |
| 01 立项 | 02_可行性分析.md | 技术可行性、成本估算、进度可行性、主要风险、法律合规 |
| 01 立项 | 03_若依框架选型说明.md | 若依版本、选型理由、自带能力边界、二次开发方式 |
| 02 需求 | 00_需求总览.md | 版本范围、功能文件索引、状态汇总 |
| 02 需求 | V{版本}/{功能名}.md | 按第 5.1 节强制模板 |
| 02 需求 | 若依基线/{按实际版本菜单}.md | 框架能力清单、使用限制、与自研功能的关系；按选定分支实际菜单逐个创建 |
| 03 设计 | 01_架构设计.md | 分层结构、模块边界、调用关系、数据流、中间件、容量估算、扩展点 |
| 03 设计 | 02_技术选型与ADR.md | 候选方案、对比维度（适用场景/优势/短板/落地成本/国内企业使用情况）、结论、日期、决策人、推翻条件 |
| 03 设计 | 03_部署架构.md | 环境划分、网络与域名、实例规格、高可用、灾备 |
| 03 设计 | 04_安全设计.md | 认证方式、授权模型、接口鉴权、SQL 参数化、日志脱敏、上传白名单、敏感数据存储、审计日志 |
| 03 设计 | 01_模块与分层设计.md | 包结构、Controller/Service/Mapper 职责、事务边界、依赖方向 |
| 03 设计 | 02_数据库设计.md | ER 图、表清单、字段字典（类型/长度/非空/默认值/注释）、索引与唯一约束、枚举字典、schema 划分、字符集；按版本分节 |
| 03 设计 | 03_接口设计.md | 接口清单、路径与方法、权限标识与角色、请求参数（类型/必填/校验规则）、响应结构、错误码、分页/幂等/限流、示例报文；按版本分节 |
| 03 设计 | 04_核心流程设计.md | 主流程时序图、状态机、并发与幂等控制、外部依赖与降级策略 |
| 03 设计 | 05_异常与错误码.md | 错误码分段规则、码表（码/说明/HTTP 状态/处理建议）、全局异常处理 |
| 03 设计 | 01_页面与交互说明.md | 页面清单、字段规则、校验提示、空态/加载态/错误态 |
| 04 测试 | 01_测试计划.md | 范围、测试类型（单元/接口/集成/冒烟/回归/性能）、环境与数据、准入准出标准、分工排期；按版本分节 |
| 04 测试 | 02_测试用例/V{版本}/{功能名}.md | 按第 5.2 节强制模板 |
| 04 测试 | 03_测试报告/V{主}.{次}_测试报告.md | 执行汇总、通过率、遗留缺陷、风险与放行结论 |
| 04 测试 | 04_缺陷与回归清单.md | 缺陷台账与版本级回归结论；字段见 4.5 节 |
| 05 部署运维 | 01_环境说明.md | 各环境用途、访问地址、配置差异、账号权限来源 |
| 05 部署运维 | 02_部署手册.md | 前置依赖、构建命令、发布顺序、SQL 升级脚本执行方式、健康检查、验证步骤 |
| 05 部署运维 | 03_配置清单.md | 配置项、默认值、来源（环境变量/配置中心）、是否含密、修改影响 |
| 05 部署运维 | 04_回滚方案.md | 触发条件、代码回退、数据库回退策略、数据兼容前提、验证步骤 |
| 05 部署运维 | 05_监控告警.md | 指标（QPS/错误率/RT/JVM/DB）、日志位置、告警阈值与通知渠道 |
| 05 部署运维 | 06_应急预案.md | 故障分级、止损手段、联系人、演练记录 |
| 05 部署运维 | 07_运维手册.md | 日常巡检、备份恢复、定时任务、日志清理、常见故障处理 |
| 06 项目管理 | 01_排期与WBS.md | 阶段/任务、负责人、起止、依赖、里程碑、工时 |
| 06 项目管理 | 02_会议纪要/ | 日期、参与人、议题、结论、待办（责任人/截止日） |
| 06 项目管理 | 03_风险与问题清单.md | 描述、概率/影响、应对措施、状态、负责人 |
| 06 项目管理 | 04_复盘.md | 目标达成、做得好/不好、根因、改进项与落地期限 |

## 7. 发布前检查清单（人工）

- [ ] 目录编号 `00_`~`06_` 完整、顺序未变，新增文档编号顺延
- [ ] 新功能已归入 `V{版本}/` 目录，需求与用例在同版本目录下功能文件名一致（`V{版本}/{功能名}.md`）
- [ ] 需求与用例文件已套用第 5 节强制模板，章节与表格齐全
- [ ] 需求、验收、用例、缺陷编号按 4.5 节唯一编号链生成；用例覆盖每条验收标准（正常/边界/异常），缺陷台账关联完整用例编号
- [ ] 涉及表结构/接口变更时，数据库设计、接口设计对应版本分节已更新；涉及表结构或菜单/字典变更时已新增 SQL 脚本
- [ ] 新增 SQL 脚本版本号递增，已发布脚本未改动
- [ ] `CHANGELOG.md` 与 `00_需求总览.md` 已更新
- [ ] 若依基线功能与实际使用版本菜单一致
- [ ] 测试报告已给出版本级放行结论，缺陷台账已记录回归结果
- [ ] 配置模板不含明文密钥，部署手册与回滚方案可执行

## 8. 代码规范引用

代码级约束不在此重复定义，统一执行 `src/Agent.md`（基线条款 + 版本适配表；框架版本待定，版本确定后按适配表定稿）。

`src/Agent.md` 更新时，仅需同步本节引用，不复制具体条款到本文档。

## 9. 可选自动校验脚本（暂不纳入流程）

校验范围：目录编号、版本目录、需求与用例同版本同名对应、强制模板章节与元数据、元数据与目录一致性、唯一编号链（需求/验收/用例/缺陷）与用例覆盖验收、功能文件与测试报告命名。纯标准库实现，需要时在 `<project>` 根目录执行 `python3 deploy/scripts/check_docs.py`。

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""文档规范可选校验脚本；默认不纳入流程。"""
import re
import sys
from pathlib import Path

ROOT = Path(sys.argv[1]) if len(sys.argv) > 1 else Path.cwd()
DOCS = ROOT / "docs"
PREFIXES = ["00_索引", "01_立项", "02_需求", "03_设计", "04_测试", "05_部署运维", "06_项目管理"]
VERSION_DIR = re.compile(r"^V\d+$")
FEATURE_FILE = re.compile(r"^[\u4e00-\u9fff_]+\.md$")
REPORT_FILE = re.compile(r"^V\d+\.\d+_测试报告\.md$")
REQ_ID = re.compile(r"^FR-(V\d+)-(\d+)$")
AC_ID = re.compile(r"^FR-(V\d+)-(\d+)-AC-(\d+)$")
TC_ID = re.compile(r"^TC-(V\d+)-(\d+)-(\d+)$")
BUG_ID = re.compile(r"^BUG-(V\d+)-(\d+)-(\d+)$")
REQ_SECTIONS = [
    "- 所属版本：", "- 需求编号：", "- 负责人：", "- 状态：",
    "## 1. 背景与目标", "## 2. 角色与权限", "## 3. 功能清单",
    "## 4. 字段与校验规则", "## 5. 业务规则与异常流程",
    "## 6. 验收标准", "## 7. 关联产出",
]
CASE_SECTIONS = [
    "- 对应需求：", "- 版本：", "- 负责人：", "- 执行环境：",
    "## 用例清单", "## 回归记录",
]


def collect(base: Path) -> dict:
    """返回 {(版本目录名, 文件名): 文件路径}，仅扫描 V{数字} 目录。"""
    items = {}
    if not base.is_dir():
        return items
    for vdir in sorted(p for p in base.iterdir() if p.is_dir()):
        if not VERSION_DIR.match(vdir.name):
            continue
        for p in sorted(vdir.glob("*.md")):
            items[(vdir.name, p.name)] = p
    return items


def field(text: str, key: str) -> str:
    """提取 '- key：value' 元数据值。"""
    match = re.search(rf"^- {re.escape(key)}：(.+)$", text, re.M)
    return match.group(1).strip() if match else ""


def table_rows(text: str, heading: str) -> list:
    """提取指定章节下的数据行（跳过表头与分隔行）。"""
    match = re.search(rf"^## {re.escape(heading)}\s*$", text, re.M)
    if not match:
        return []
    tail = text[match.end():]
    next_heading = re.search(r"^## ", tail, re.M)
    if next_heading:
        tail = tail[:next_heading.start()]
    rows = []
    for line in tail.splitlines():
        line = line.strip()
        if not line.startswith("|"):
            continue
        cells = [c.strip() for c in line.strip("|").split("|")]
        if not cells or set(cells[0]) <= set("-: "):
            continue
        if cells[0] in ("编号", "用例编号", "缺陷编号"):
            continue
        rows.append(cells)
    return rows


def check() -> list:
    errors = []
    if not DOCS.is_dir():
        return [f"缺少目录: {DOCS}"]

    for name in PREFIXES:
        if not (DOCS / name).is_dir():
            errors.append(f"缺少编号目录: docs/{name}")

    req_dir = DOCS / "02_需求"
    case_dir = DOCS / "04_测试" / "02_测试用例"
    req_items = collect(req_dir)
    case_items = collect(case_dir)

    for (version, name) in sorted(set(req_items) | set(case_items)):
        if not FEATURE_FILE.match(name):
            errors.append(f"功能文件命名不合规: {version}/{name}")
    for key in sorted(set(req_items) - set(case_items)):
        errors.append(f"缺少同名测试用例: {key[0]}/{key[1]}")
    for key in sorted(set(case_items) - set(req_items)):
        errors.append(f"缺少同名需求文件: {key[0]}/{key[1]}")

    baseline_dir = req_dir / "若依基线"
    if baseline_dir.is_dir():
        for p in baseline_dir.glob("*.md"):
            if not FEATURE_FILE.match(p.name):
                errors.append(f"若依基线文件命名不合规: 若依基线/{p.name}")

    req_ids = {}
    tc_ids = set()

    for key in sorted(set(req_items) & set(case_items)):
        version, name = key
        req_text = req_items[key].read_text(encoding="utf-8")
        case_text = case_items[key].read_text(encoding="utf-8")
        req_path = f"02_需求/{version}/{name}"
        case_path = f"04_测试/02_测试用例/{version}/{name}"

        for item in REQ_SECTIONS:
            if item not in req_text:
                errors.append(f"需求模板缺失 [{item}]: {req_path}")
        for item in CASE_SECTIONS:
            if item not in case_text:
                errors.append(f"用例模板缺失 [{item}]: {case_path}")

        # 元数据须与所在版本目录、功能文件名一致
        req_version = field(req_text, "所属版本")
        req_id = field(req_text, "需求编号")
        case_version = field(case_text, "版本")
        case_req = field(case_text, "对应需求")
        if req_version != version:
            errors.append(f"所属版本与目录不一致 [{req_version}]: {req_path}")
        if case_version != version:
            errors.append(f"版本与目录不一致 [{case_version}]: {case_path}")
        if case_req != f"docs/02_需求/{version}/{name}":
            errors.append(f"对应需求路径不匹配 [{case_req}]: {case_path}")

        req_match = REQ_ID.match(req_id)
        if not req_match or req_match.group(1) != version:
            errors.append(f"需求编号不合规 [{req_id}]: {req_path}")
            continue
        if req_id in req_ids:
            errors.append(f"需求编号重复 [{req_id}]: {req_path} 与 {req_ids[req_id]}")
        req_ids[req_id] = req_path

        # 验收编号须带完整需求编号，且同文件内不重复
        ac_ids = set()
        for row in table_rows(req_text, "6. 验收标准"):
            if not row:
                continue
            ac_id = row[0]
            ac_match = AC_ID.match(ac_id)
            if not ac_match or ac_match.group(1) != version or ac_match.group(2) != req_match.group(2):
                errors.append(f"验收编号不合规 [{ac_id}]: {req_path}")
                continue
            if ac_id in ac_ids:
                errors.append(f"验收编号重复 [{ac_id}]: {req_path}")
            ac_ids.add(ac_id)

        # 用例编号与关联验收须符合唯一编号链；每条验收标准至少被一条用例覆盖
        covered = set()
        for row in table_rows(case_text, "用例清单"):
            if len(row) < 2:
                continue
            tc_id, ref_ac = row[0], row[1]
            tc_match = TC_ID.match(tc_id)
            if not tc_match or tc_match.group(1) != version or tc_match.group(2) != req_match.group(2):
                errors.append(f"用例编号不合规 [{tc_id}]: {case_path}")
            if tc_id in tc_ids:
                errors.append(f"用例编号重复 [{tc_id}]: {case_path}")
            tc_ids.add(tc_id)
            if ref_ac not in ac_ids:
                errors.append(f"关联验收编号无效 [{ref_ac}]: {case_path}")
            else:
                covered.add(ref_ac)
        for ac_id in sorted(ac_ids - covered):
            errors.append(f"验收标准缺少用例覆盖 [{ac_id}]: {case_path}")

    defect_file = DOCS / "04_测试" / "04_缺陷与回归清单.md"
    if defect_file.is_file():
        defect_text = defect_file.read_text(encoding="utf-8")
        for bug_id in sorted(set(re.findall(r"BUG-[^\s|]+", defect_text))):
            if not BUG_ID.match(bug_id.rstrip("，。；、）")):
                errors.append(f"缺陷编号不合规 [{bug_id}]: 04_测试/04_缺陷与回归清单.md")

    report_dir = DOCS / "04_测试" / "03_测试报告"
    if report_dir.is_dir():
        for p in report_dir.glob("*.md"):
            if not REPORT_FILE.match(p.name):
                errors.append(f"测试报告命名不合规: {p.name}")

    return errors


if __name__ == "__main__":
    issues = check()
    if issues:
        print("\n".join(issues))
        sys.exit(1)
    print("文档规范校验通过")
```

## 10. 规范自身维护

- 定位：本文档为文档规范总入口与唯一依据；专项规范按域分列，由本节统一登记指向：
  - `src/Agent.md`：代码规范（基线条款 + 版本适配表）
  - `git/Agent.md`：Git 操作规范
  - `review/Agent.md`：代码评审（CR）清单
  - `ai/Agent.md`：AI 协作规范
  - `deploy/Agent.md`：发布与部署流程
  - `deploy/database/Agent.md`：数据库变更执行规范
  - 不并行新建未登记的规范文件。
- 冲突裁决：目录、命名、文档模板与版本规则以本文档为准；代码级条款以 `src/Agent.md` 为准；AI 协作行为以 `ai/Agent.md` 为准；一次变更须同时满足相关规范的门槛。
- 门禁联动：AI 任务先按 `ai/Agent.md` 第 1 节顺序加载规范，再过第 7 节文档同步门槛，然后进入编码、CR 与 CI `mvn test`；完成判定 = 第 7 节清单全过 + `src/Agent.md` 第 8 节质量门禁全过 + `review/Agent.md` CR 清单全过，任一未过不得合并或发布。合并与发布流程按 `git/Agent.md`、`deploy/Agent.md`、`deploy/database/Agent.md` 执行。
- 执行与校验：文档规范用第 9 节可选 `check_docs.py` 校验命名与编号链；其余专项规范按各自清单人工执行，不扩展自动校验脚本。
- 变更流程：修改规范须先确认影响范围，同步更新相关规范中的引用、模板、检查清单与校验脚本；按下表登记变更。

| 日期 | 文件 | 变更条款 | 说明 |
|---|---|---|---|
| 2026-12-30 | `Agent.md`、`src/Agent.md` | 4.3、5.1、5.2；第 2、8 节 | 同步门槛按变更类型条件化、模板去硬编码、明确原生代码与 pom 装配边界 |
| 2026-12-30 | `Agent.md` | 4.5、5.1、5.2、第 7 节 | 统一为带需求编号的唯一编号链，明确序号分配与不复用规则 |
| 2026-12-30 | `Agent.md` | 第 2、5.1、6 节 | 若依基线目录改为实际菜单占位；模板建表脚本行改为条件填写 |
| 2026-12-30 | `Agent.md` | 第 10 节 | 补文档与代码门禁联动规则及执行顺序 |
| 2026-12-30 | `Agent.md` | 第 9 节 | 校验脚本适配唯一编号链、元数据一致性、用例覆盖验收与若依基线文件命名 |
| 2026-12-30 | `Agent.md` | 第 2、10 节 | 补 `git/`、`review/`、`deploy/Agent.md`、`deploy/database/Agent.md` 目录与规范登记 |
| 2026-12-30 | 各专项规范 | 全文 | 落盘 Git、CR、发布部署、数据库变更 4 份专项规范并联动文档门禁 |
| 2026-12-30 | `Agent.md` | 第 10 节 | 明确执行与校验分工：仅文档侧可选脚本，专项规范人工 checklist |
| 2026-12-30 | `deploy/database/Agent.md`、`deploy/Agent.md` | 第 1~3 节 | 明确新增业务表与系统表三层口径；台账仅管 test/prod，dev Docker 空库全量重放 |
| 2026-12-30 | `ai/Agent.md`、`review/Agent.md`、`Agent.md` | 全文；第 1 节；第 2、10 节 | 落盘 AI 协作规范，CR 阻断项增补 AI 产出专项检查，登记指向与门禁加载顺序 |
