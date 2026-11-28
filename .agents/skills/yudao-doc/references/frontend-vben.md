# 前端 vben 管理后台（yudao-ui-admin-vben）

> 生成模板详见 yudao-dev/references/frontend-vben.md；模式互转详见 yudao-vbenmod。本文是知识速查。

## 工程形态

Vben monorepo v5.7（vben-admin-monorepo，yudao-version 2026.09.0-snapshot）：pnpm 11 + turbo + catalog 统一版本；Node ^22.18 || ^24.12。

## 5 模式（apps/）

web-antd（ant-design-vue ^4.2.6）、**web-antdv-next（antdv-next ^1.4.5 新 fork 包，默认）**、web-ele（element-plus ^2.14.3）、web-naive（naive-ui ^2.44.1）、web-tdesign（tdesign-vue-next ^1.20.3）

**关键事实**：五模式业务代码高度同构（同功能页面结构完全相同：index.vue + data.ts + modules/form.vue），核心表格/表单/弹窗全走 Vben 封装；差异集中在消息提示 import 源与 src/adapter 适配层。

## 共享层（packages/，只引用不修改）

- @core/*：Vben 底座（preferences、ui-kit 含 form-ui/table-ui）
- effects/common-ui：useVbenForm / useVbenModal / confirm / Page
- effects/access：权限（v-access:code 指令、useAccess().hasAccessByCodes）
- effects/request：RequestClient（已适配芋道 CommonResult：code/data/successCode=0；401 自动刷新；tenant-id 头）
- effects/hooks：getDictOptions、isTenantEnable；顶层 constants：DICT_TYPE、CommonStatusEnum

## 开发范式（web-antdv-next）

- 目录：src/api/{module}/{biz}/index.ts + src/views/{module}/{biz}/{index.vue, data.ts, modules/form.vue}；别名 #/* → src/*
- 列表：useVbenVxeGrid（formOptions 搜索 schema + gridOptions.proxyConfig.ajax.query 分页代理）+ TableAction（auth 权限、popConfirm）
- 表单：useVbenForm（schema 驱动，rules 'required' 或 zod）+ useVbenModal（connectedComponent / getData / onConfirm）
- 消息：`import { message } from 'antdv-next'`（各模式不同，见 vbenmod 对照表）
- 路由：preferences accessMode 'backend' 后端菜单驱动（菜单 SQL 与 vue3 工程通用）

## 命令（根目录）

pnpm dev:antdv-next（dev:antd/ele/naive/tdesign）；pnpm build:antdv-next；pnpm check:type（turbo 全量）；pnpm check；pnpm test:unit。env：VITE_BASE_URL=http://127.0.0.1:48080 + VITE_GLOB_API_URL=/admin-api（vite 代理同前缀）。
