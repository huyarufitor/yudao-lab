# ruoyi-vue-pro

Java 17、Spring Boot 3.5 的多模块后端。构建工具是 Maven。管理端在 `../yudao-ui-admin-vue3`。

## 命令

在本目录执行：

```sh
mvn -pl yudao-server -am -DskipTests package
mvn -pl yudao-module-system -am test
```

- 本地配置是 `yudao-server/src/main/resources/application-local.yaml`，端口 `48080`。
- 通过仓库根目录 Compose 启动时，激活的 profile 是 `local`。
- 只跑与改动相关的模块测试。不要默认执行全部模块的集成测试。
- 当前 `pom.xml` 默认启用 `yudao-module-system` 和 `yudao-module-infra`。其他 `yudao-module-*` 目录可能在仓库里，但被注释掉了。不要擅自取消注释或把未启用模块加进启动依赖。

## 目录

- `yudao-server/`：启动模块。
- `yudao-framework/`：公共 starter，包括安全、MyBatis、Redis、Web。
- `yudao-module-system/`：用户、角色、菜单、租户、登录。
- `yudao-module-infra/`：配置、文件、代码生成、定时任务。
- `sql/mysql/`：MySQL 初始化脚本。

业务模块内部按这个层次放代码：

- `controller.admin`：管理端接口，路径不含 `/admin-api` 前缀，前缀由框架统一加上。
- `controller.admin.*.vo`：请求和响应对象。
- `service`：接口和 `*ServiceImpl`。
- `dal.dataobject`：`*DO`。
- `dal.mysql`：Mapper。
- `convert`：对象转换。
- `enums`：错误码和业务枚举。

## 约定

- Controller 返回 `CommonResult`，成功用 `success(...)`。
- 管理端写操作加 `@PreAuthorize("@ss.hasPermission('模块:资源:动作')")`，并与前端权限标识一致。
- 入参使用 `@Valid` / `@Validated` 和现有 VO，不要用 `Map` 接业务参数。
- 持久化走现有 Mapper 和 MyBatis Plus，不要在 Controller 里直接写 SQL。
- 业务失败抛项目里的业务异常和错误码，不要返回随意的错误字符串。
- 新表或字段变更要同步 `sql/mysql/` 中的脚本。Compose 不会在已有数据卷上自动重跑初始化脚本。
- 继续使用 Lombok、MapStruct 和现有的 `BeanUtils`，不要引入另一套对象映射方式。
- 包名保持 `cn.iocoder.yudao.module.<模块>`。

## 不要做的事

- 不要把数据库密码、Redis 密码、第三方密钥写进 YAML、日志或提交。
- 不要关闭权限、租户或接口鉴权来绕过问题，除非用户明确要求。
- 不要修改 `yudao-framework` 的公共行为，除非任务明确要求并且评估了对各模块的影响。
- 不要升级 Spring Boot、依赖版本或 Maven 插件，除非任务就是升级。
