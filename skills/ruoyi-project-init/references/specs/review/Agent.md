# 代码评审（CR）清单

> 本文件为代码评审清单正文，与根目录 `Agent.md`（文档规范总入口）配套使用；规范定位、冲突裁决与变更登记见根 `Agent.md` 第 10 节。
> 条目来源：`src/Agent.md` 第 3~8 节、`ai/Agent.md` 第 3~4 节。阻断项不满足禁止合并；建议项不阻断，记录后按需处理。

## 1. 阻断项（不满足禁止合并）

### 文档与版本同步

- [ ] 根 `Agent.md` 第 7 节「发布前检查清单（人工）」全部通过
- [ ] 需求、用例、数据库设计、接口设计、SQL 脚本、`CHANGELOG.md`、`00_需求总览.md` 按 4.3 节门槛同步
- [ ] 涉及框架版本相关条款时，符合 `src/Agent.md` 第 2 节适配表选定列

### 模块与包结构（`src/Agent.md` 第 3 节）

- [ ] 仅新增类与配置扩展；未修改原生代码，原生 bug 已登记补丁清单
- [ ] 包结构符合 `controller`/`service`/`service.impl`/`mapper`/`domain` + `dto`/`vo`/`convert`/`constant`/`config`
- [ ] Entity 未直入直出（入参 DTO、出参 VO）；导出 DTO 单独定义
- [ ] 入参校验统一 `@Validated`；新增业务模块的装配依赖仅补充 `<dependency>`，未改原生依赖版本与插件配置

### 注释与 JavaDoc（`src/Agent.md` 第 4 节）

- [ ] 公开类/方法、Service/Component/Controller 契约、非直观业务约束均有中文 JavaDoc，含 `@param`/`@return`/`@throws`
- [ ] 注释说明「为什么/约束」而非复述代码；无注释掉的死代码、无无负责人/期限的 TODO

### 单元测试（`src/Agent.md` 第 5 节）

- [ ] 改动的 Service/Controller/Component/Mapper 有对应单测，覆盖正常/边界/异常分支（含权限拒绝）
- [ ] 修 bug 已补回归测试；未删除、跳过或弱化既有测试
- [ ] 依赖统一 `spring-boot-starter-test`，纯 JUnit + Mockito、不启动 Spring 容器；不依赖真实库、外网、当前时间、随机数或执行顺序
- [ ] CI `mvn test` 通过；无法补测的类已说明原因

### 接口契约与安全红线（`src/Agent.md` 第 6 节）

- [ ] 对外接口与 `docs/03_设计/backend/03_接口设计.md` 一致；权限标识、角色要求、主要错误码齐全
- [ ] Swagger/OpenAPI 仅 dev/test 启用，生产关闭或加鉴权
- [ ] 按选定分支使用对应权限注解（Vue：`@PreAuthorize("@ss.hasPermi(...)")`；Cloud：`@RequiresPermissions("...")`），对齐 `sys_menu`
- [ ] 入参校验；Mapper 全 `#{}` 参数化、禁 `SELECT *`；日志脱敏（无密码/Token/完整手机号）；上传白名单
- [ ] Cloud 场景：内部接口 `@InnerAuth` + `from_source=inner`；Feign 调用不在 `@Transactional` 内；跨服务失败 fail-closed 返回 503
- [ ] 未擅自变更数据库 schema 与公共契约；契约只增不删、不改既有字段语义

### 数据库规范（`src/Agent.md` 第 7 节）

- [ ] 未改 `sys_*`/`gen_*`/`qrtz_*` 表结构；仅版本化 INSERT 菜单与字典
- [ ] SQL 脚本放 `deploy/database/`、版本号递增、已发布脚本未改动
- [ ] 业务表带前缀与标准审计字段；涉及变更已按 `deploy/database/Agent.md` 执行

### AI 产出专项（`ai/Agent.md` 第 3~4 节）

- [ ] 涉及的原生类/注解、依赖版本、表字段、接口路径均经选定分支源码或 `pom.xml` 核实，无臆造
- [ ] 附实际执行的验证命令与结果（`mvn test`、编译、`check_docs.py`），无「未验证即完成」表述
- [ ] 改动限定在指定 FR/BUG 范围内；未删改既有测试、未顺手重构无关代码
- [ ] 敏感数据未进入代码、日志与提交内容；`test`/`prod` 发布与 DB 变更未由 AI 代跑

## 2. 建议项（不阻断合并）

- [ ] 方法长度、职责单一，命名与若依原生风格一致
- [ ] 重复逻辑已抽取复用，无冗余依赖或无效导入
- [ ] 异常信息与错误码可直接定位问题；日志级别与上下文合理
- [ ] 边界条件、并发与幂等处理有注释或用例佐证
- [ ] IDE 侧 P3C 软提示已复核

## 3. 评审结论

| 项目 | 内容 |
|---|---|
| 变更范围 / 关联编号 |  |
| 评审人 |  |
| 评审日期 |  |
| 阻断项结论 | 全部通过 / 不通过（列明条目） |
| 建议项记录 |  |
| CI `mvn test` 结果 |  |
| 最终结论 | 允许合并 / 退回修改 |
