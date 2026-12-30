# 项目代码规范

> 本文件为代码级规范正文，与根目录 `Agent.md`（文档规范）配套使用；规范定位、冲突裁决与变更登记见根 `Agent.md` 第 10 节。
> 结构：**基线条款（版本无关）+ 版本适配表（版本相关）**。框架版本尚未确定；版本确定后按适配表对应列定稿，并删除「版本待定」标记。

## 1. 版本状态与决策口径

- 当前候选：RuoYi-Vue（Spring Boot 2）、RuoYi-Vue（Spring Boot 3）、RuoYi-Cloud（Spring Boot 2）、RuoYi-Cloud（Spring Boot 3）。版本未定。
- 判定依据：以最终选定仓库的 `pom.xml` 为准（Spring Boot 版本、Java 版本、Swagger 依赖）。
- 冲突处理：基线条款一律适用；版本相关条款按第 2 节适配表取值，不并存执行两套冲突规则。
- 官方分支已核实（2026-12-30，若依官方 Gitee 仓库）：`RuoYi-Vue` 与 `RuoYi-Cloud` 均提供 `springboot2`、`springboot3` 分支，另有 `master`（Spring Boot 4.x，不在当前候选中）。具体依赖版本以选定分支的 `pom.xml` 实际值为准。

## 2. 版本适配表（版本待定）

| 条款 | RuoYi-Vue + SB2 | RuoYi-Vue + SB3 | RuoYi-Cloud + SB2 | RuoYi-Cloud + SB3 |
|---|---|---|---|---|
| 官方分支与版本基线 | `springboot2`：SB 2.5.15 / Java 1.8 | `springboot3`：SB 3.5.16 / Java 17 | `springboot2`：SB 2.7.18 / Java 1.8 / Spring Cloud 2021.0.9 | `springboot3`：SB 3.5.16 / Java 17 / Spring Cloud 2025.0.3 |
| 架构形态 | 单体多模块 | 单体多模块 | 微服务 | 微服务 |
| JDK / 命名空间 | Java 8、`javax.*` | Java 17、`jakarta.*` | Java 8、`javax.*` | Java 17、`jakarta.*` |
| 接口文档（Swagger） | `springfox-boot-starter` 3.0.0（`@Api`/`@ApiOperation`/`@ApiModelProperty`） | `springdoc-openapi-starter-webmvc-ui` 2.10.0（`@Tag`/`@Operation`/`@Schema`）；springfox 不兼容 | `springdoc-openapi-ui` 1.6.9（`@Tag`/`@Operation`/`@Schema`，OpenAPI 3；自 3.6.5 起改用 springdoc） | `springdoc-openapi-starter-webmvc-ui` 2.10.0 |
| 权限注解 | Spring Security `@PreAuthorize("@ss.hasPermi('...')")`，对齐 `sys_menu` | 同左 | 自定义 `@RequiresPermissions("...")`，对齐 `sys_menu` | 同左 |
| 原生注解 | `@Anonymous`/`@DataScope`/`@Log`/`@Excel`/`@RateLimiter`/`@RepeatSubmit` | 同左 | `@InnerAuth`/`@DataScope`/`@Log`/`@Excel` | 同左 |
| 内部接口鉴权 | 不适用 | 不适用 | `@InnerAuth` + 请求头 `from_source=inner`（`SecurityConstants`） | 同左 |
| 跨服务调用与异常 | 不适用 | 不适用 | OpenFeign（`ruoyi-api-*`）；调用不得放在 `@Transactional` 内；失败按设计 fail-closed 返回 503 | 同左 |
| 全局异常处理 | `GlobalExceptionHandler` + `ServiceException` + 分模块错误码段 | 同左 | `GlobalExceptionHandler` + `ServiceException` + 分模块错误码段 | 同左 |
| 统一返回 / 分页 | `AjaxResult` + `TableDataInfo` | 同左 | Web：`AjaxResult` + `TableDataInfo`；Feign：`R<T>` | 同左 |
| 冻结原生代码 | `ruoyi-common`/`ruoyi-framework`/`ruoyi-admin` 原生代码；原生 bug 登记补丁清单 | 同左（以分支模块名为准） | `ruoyi-common`/`ruoyi-gateway`/`ruoyi-auth`/`ruoyi-api`/`ruoyi-modules`/`ruoyi-visual` 原生代码 | 同左 |
| 模块拆分与装配 | 按业务域拆 `ruoyi-<biz>`，由 `ruoyi-admin` 装配 | 同左 | 在 `ruoyi-modules` 下新增业务服务，各服务独立装配 | 同左 |
| 原生代码边界口径 | 冻结指不改原生类与原生配置；允许新增模块、新增类与装配所需 pom 依赖声明 | 同左 | 同左；`ruoyi-modules` 下原生子模块冻结、允许新增子模块 | 同左 |
| 模块间依赖 | 模块间禁互依 | 同左 | 服务间通过 `ruoyi-api` Feign 接口调用，禁直接依赖内部实现类 | 同左 |
| 注册中心 / 配置中心 | 不适用 | 不适用 | Nacos 2.x | Nacos 3.x |
| 数据库禁改范围 | `sys_*`/`gen_*`/`qrtz_*` 表结构禁改 | 同左 | 同左；按各服务库划分确认归属 | 同左 |

## 3. 基线条款：模块与包结构

- 二开仅新增类与配置扩展；原生代码冻结，原生 bug 修复登记补丁清单。
- 包结构沿用若依 `controller`/`service`/`service.impl`/`mapper`/`domain`，并追加 `dto`/`vo`/`convert`/`constant`/`config`。
- Entity 禁止直入直出（入参用 DTO，出参用 VO）。
- 导出 DTO 单独定义；入参校验统一 `@Validated`。
- 全部代码放 `src/` 下。

## 4. 基线条款：注释与 JavaDoc

- 必须写：公开类/方法、Service/Component/Controller 契约、非直观业务约束。
- 不需要写：`@Override`、明显 getter/setter、自解释代码。
- 内容要求：说明「为什么/约束」而非复述代码；统一中文。
- 类/方法文档注释必须写 `@param`/`@return`/`@throws`，至少写清非空约束、异常语义。
- 禁止保留注释掉的死代码、无负责人/期限的 TODO。

## 5. 基线条款：单元测试

- 覆盖范围：改动的 Service/Controller/Component/Mapper 必须有对应单元测试。
- 测试目标：测行为而非实现细节；至少覆盖正常路径、边界值、异常分支（尤其权限拒绝）。
- 回归要求：修 bug 必须补回归测试；不得删除、跳过或弱化既有测试来让构建通过。
- 依赖统一：使用 `spring-boot-starter-test`，移除手工拆引的 junit/mockito/assertj 等零散测试依赖；版本需与根 POM 版本锁定兼容。`spring-boot-starter-test` 只是测试依赖集合，单元测试默认仍为纯 JUnit + Mockito，不启动 Spring 容器。
- 可重复执行：不得依赖真实生产数据、外部网络、当前时间、随机数或执行顺序，需可离线稳定重复；完成后给出实际执行的测试命令与结果，无法补测的类需说明原因。
- 例外标注：纯 DTO、无逻辑配置类、单行委托方法可标注「不适用」并说明原因；确需 `@WebMvcTest` 等容器切片时说明理由。
- 若依适配：允许 `mockStatic` 隔离若依静态工具，按项目实际 Mockito 版本决定是否补 `mockito-inline`；Mapper 用 Mock 或本地 H2，禁连真实库；新增/修改 SQL 必须被单元测试或集成冒烟覆盖。

## 6. 基线条款：接口契约与安全红线

- 契约一致：对外接口与 `docs/03_设计/backend/03_接口设计.md` 保持一致；JavaDoc 描述内部实现约束，注解描述对外契约；标明权限标识、角色要求及主要错误码。
- 环境控制：Swagger/OpenAPI 仅 dev/test 启用，生产关闭或增加鉴权。
- 输入与日志：入参校验；SQL 参数化；日志脱敏，禁止打印密码/Token/完整手机号；上传白名单。
- 变更边界：数据库 schema、公共契约变更需先确认；契约只增不删、不改既有字段语义。

## 7. 基线条款：数据库规范

- 禁改 `sys_*`/`gen_*`/`qrtz_*` 表结构。
- 允许版本化 SQL 向 `sys_menu`/`sys_dict_*` INSERT 菜单与字典；脚本放 `deploy/database/`，只增不改。
- 业务表带前缀与标准审计字段。
- Mapper 全 `#{}` 参数化且禁 `SELECT *`。

## 8. 基线条款：质量门禁

- 门禁组成：规范文档 + 标准模板 + CR 清单 + CI `mvn test`。
- 不改原生 pom 的依赖版本与插件配置；仅允许在装配模块（Vue：`ruoyi-admin/pom.xml`；Cloud：对应服务 pom）补充新增业务模块的 `<dependency>` 声明。IDE 侧 P3C 软提示。

## 9. 版本确定后的定稿步骤

1. 读取选定仓库根 `pom.xml`，确认 Spring Boot / Java / Swagger 依赖及原生模块名。
2. 在第 2 节适配表中确定唯一一列，删除其余候选列与「版本待定」标记。
3. 按该列核对第 3、6、7 节中涉及 Swagger 注解、装配方式、跨服务约束的表述；有出入则同步更新。
4. 更新 `docs/01_立项/03_若依框架选型说明.md` 中的版本结论。
