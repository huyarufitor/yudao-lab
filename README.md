# Yudao Lab

用同一个 Git 仓库记录 Vue 3 管理端与 Spring Boot 后端的源码学习。可以从[系列导读](https://lisamariablog.vercel.app/posts/ruoyi-00-overview)开始，跟踪一次用户列表查询。

| 目录 | 用途 | 学习起点 | 许可 |
| --- | --- | --- | --- |
| [ruoyi-vue-pro](ruoyi-vue-pro/) | Java 17 后端、SQL 与服务模块 | [master-jdk17 · f7fb283](https://github.com/YunaiV/ruoyi-vue-pro/tree/f7fb283fa3bf62ae97f96dfbcc0d67bb870ac6a5) | [MIT](ruoyi-vue-pro/LICENSE) |
| [yudao-ui-admin-vue3](yudao-ui-admin-vue3/) | Vue 3 管理端 | [master · 0993222](https://github.com/yudaocode/yudao-ui-admin-vue3/tree/09932226b1a2350dabbbad4b2e9ea52855a1d86d) | [MIT](yudao-ui-admin-vue3/LICENSE) |

初始提交保留两个项目的目录结构。部分第三方服务配置、测试密钥和外部账号示例已脱敏或移除。第三方集成需要自行配置。仅供本地学习，示例参数不适合生产环境。

## 本地启动

安装 Docker 和 Docker Compose 后，在仓库根目录运行。已有 `.env` 时跳过复制，保留原有数据库密码。

```sh
cp -n .env.example .env
```

在根目录 `.env` 中填写两个不同的随机密码，可分别运行 `openssl rand -hex 24` 生成。不要将本机密码写入已跟踪的前端环境文件或后端 YAML。

```sh
docker compose config --quiet
docker compose up -d
docker compose logs -f backend frontend
```

首次启动需要下载依赖、初始化 MySQL 并编译后端。打开[管理端](http://127.0.0.1:5173)，后端监听本机 48080 端口。`docker compose down` 会停止服务并保留数据库卷。SQL 初始化文件仅在数据库卷首次创建时执行。

## 记录一次学习

从 [Vue 用户管理页](yudao-ui-admin-vue3/src/views/system/user/index.vue) 和 [用户接口](yudao-ui-admin-vue3/src/api/system/user/index.ts) 开始，在后端查找 `UserController`。完成一个小实验后，在仓库根目录检查并分块选择要记录的改动。

```sh
git status --short
git diff
git add -p
git diff --cached
git commit -m "学习动态路由的生成过程"
git push
```

新文件需要单独 `git add 文件路径`。用 `git log --oneline` 查看学习记录，用 `git log -p -- yudao-ui-admin-vue3/src/permission.ts` 回看路由守卫的变化。此仓库公开，提交前检查个人信息和凭据。
