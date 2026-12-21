# yudao-ui-admin-vue3

Vue 3 管理端。技术栈是 Vue 3、Vite、TypeScript、Element Plus、Pinia、Vue Router、UnoCSS。包管理器只用 pnpm。

上级目录是学习仓库 `yudao-lab`。后端在 `../ruoyi-vue-pro`。

## 命令

在本目录执行：

```sh
pnpm install
pnpm dev
pnpm ts:check
pnpm lint
```

- Node 需要 `^22.22.1 || >=24.11.0`，pnpm 需要 `>=10.28.0`。
- `pnpm dev` 使用 `--mode env.local`。本地接口地址在 `.env.local`：`VITE_BASE_URL` 加 `VITE_API_URL`，默认是 `http://localhost:48080/admin-api`。
- 通过仓库根目录 Compose 启动时，管理端端口是 `5173`。
- 改完 TypeScript 或 Vue 后运行 `pnpm ts:check`。改了样式或脚本后再跑对应的 lint。不要为了通过检查去改无关文件。

## 目录

- `src/api/`：按业务模块划分的接口函数，统一走 `@/config/axios`。
- `src/views/`：页面。列表页通常是 `index.vue`，表单弹窗是同目录的 `*Form.vue`。
- `src/components/`：可复用组件。`Icon`、`Permission` 是全局组件。
- `src/config/axios/`：请求封装。token、租户、401 刷新、错误提示都在这里。
- `src/config/locale.ts`：语言注册表。新增语言先改这里。
- `src/permission.ts`：登录校验、动态路由注册。
- `src/router/modules/remaining.ts`：登录页、重定向等静态路由。
- `src/store/modules/`：Pinia。组件外使用 `useXxxStoreWithOut()`。
- `src/utils/routerHelper.ts`：把后端菜单转成路由。

## 约定

- 新接口写在 `src/api/<模块>/`，不要在页面里直接调用 axios。
- 页面文案走现有 i18n。不要把用户可见的中文散落进请求封装之外的新逻辑里；已有页面保持原写法。
- 渲染接口返回或用户输入的 HTML 时使用 `v-dompurify-html`，不要新增 `v-html`。
- 动态路由来自登录后的菜单，不要把业务菜单页写进静态路由表。静态路由只放登录、回调、分享这类无需菜单权限的页面。
- 按钮权限沿用现有的 `v-hasPermi` 或 `Permission` 组件，权限标识与后端 `@PreAuthorize` 保持一致。
- Vue 单文件组件的块顺序是 `<template>`、`<script>`、`<style>`。修改现有组件时保持这个顺序，不要为此改业务逻辑。
- Element Plus 组件按需引入。不要改成全量注册。
- 自动生成的 `src/types/auto-imports.d.ts`、`src/types/auto-components.d.ts` 不要手改。

## 不要做的事

- 不要把 `.env`、`.env.local` 里的地址或密钥写进文档和提交说明。
- 不要关闭验证码、租户或权限校验来“方便调试”，除非用户明确要求。
- 不要升级 Vue、Vite、Element Plus 或锁文件，除非任务就是升级。
