# 数据库 DDL 生成规范

> 样板：`sql/mysql/ruoyi-vue-pro.sql`（system_notice DDL 与 system_menu 三级样例）。

## sql 目录事实

- `sql/` 按方言分目录：`mysql / postgresql / oracle / sqlserver / db2 / dm（达梦，含 flowable-patch）/ kingbase / highgo / opengauss / oceanbase` + `tools/`
- MySQL 目录统一只保留 `ruoyi-vue-pro.sql`：584 张表，包含 386 张已有来源表、187 张源码推导表及 11 张 Quartz 表；推导边界写在 SQL 顶部和分段注释中。
- 187 张推导表的长度、精度、非空及唯一性仍需业务核对；没有来源库 DDL 的内容不能宣称是权威结构。
- Flowable 6.8.0 的引擎表按项目 database-schema-update=true 自动初始化，不导入缺少版本元数据的结构快照。
- 其他方言保持原状，仍可能分为 ruoyi-vue-pro.sql 与 quartz.sql；MySQL 不再需要单独导入 Quartz。
- 新增表之前先检索完整主脚本，避免重复创建当前已有的 571 个显式 DO 映射。
- 无增量升级脚本（全库无 update/upgrade 类文件），升级模式为全量重导
- `tools/convertor.py`：MySQL 转其它方言；`tools/docker-compose.yaml`：一键起各测试库
- 工作区 `数据库/` 目录：按模块的 SQL 存档（zip），生成新表后可建议用户归档

## 建表 DDL 模板（样板：system_notice）

```sql
DROP TABLE IF EXISTS `system_notice`;
CREATE TABLE `system_notice`  (
  `id` bigint NOT NULL AUTO_INCREMENT COMMENT '公告ID',
  `title` varchar(50) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL COMMENT '公告标题',
  `content` text CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NOT NULL COMMENT '公告内容',
  `type` tinyint NOT NULL COMMENT '公告类型（1通知 2公告）',
  `status` tinyint NOT NULL DEFAULT 0 COMMENT '公告状态（0正常 1关闭）',
  `creator` varchar(64) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NULL DEFAULT '' COMMENT '创建者',
  `create_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updater` varchar(64) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci NULL DEFAULT '' COMMENT '更新者',
  `update_time` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  `deleted` bit(1) NOT NULL DEFAULT b'0' COMMENT '是否删除',
  `tenant_id` bigint NOT NULL DEFAULT 0 COMMENT '租户编号',
  PRIMARY KEY (`id`) USING BTREE
) ENGINE = InnoDB CHARACTER SET = utf8mb4 COLLATE = utf8mb4_unicode_ci COMMENT = '通知公告表';
```

通用约定：
- 表名 `{module}_{snake_case}`（system_ / infra_ / bpm_ / pay_ …）
- 主键 `id bigint AUTO_INCREMENT`，无 uuid
- 审计五件套固定：creator/updater `varchar(64) DEFAULT ''`；create_time/update_time `datetime`（DEFAULT CURRENT_TIMESTAMP，update_time 加 ON UPDATE）；**deleted `bit(1) DEFAULT b'0'`（逻辑删除用 bit，不是 tinyint）**；布尔列一律 `bit(1)`
- 业务表默认含 `tenant_id bigint NOT NULL DEFAULT 0`（租户过滤默认对所有表生效；标注 `@TenantIgnore` 的全局表无此列，如 system_menu）
- 字段注释中文并带枚举含义（"（1通知 2公告）"）
- 索引命名 `idx_列名`（联合 `idx_字段1_字段2_...`），`USING BTREE`
- 尾部 `ENGINE=InnoDB CHARACTER SET=utf8mb4 COLLATE=utf8mb4_unicode_ci COMMENT='中文表名'`

## 菜单 SQL 模板

system_menu 列：`id, name, permission, type, sort, parent_id, path, icon, component, component_name, status, visible, keep_alive, always_show` + 审计五件套（**无 tenant_id**）。

```sql
-- 三级结构：目录(type=1) → 菜单(type=2) → 按钮(type=3)
-- 样例：
INSERT INTO system_menu (id, name, permission, type, sort, parent_id, path, icon, component, component_name, ...)
VALUES (772, '消息中心', '', 1, 7, 1, 'messages', 'ep:chat-dot-round', '', '', 0, ...);          -- 目录
INSERT INTO system_menu (...)
VALUES (11, '通知公告', '', 2, 4, 772, 'notice', 'ep:takeaway-box', 'system/notice/index', 'SystemNotice', 0, ...);  -- 菜单
INSERT INTO system_menu (...)
VALUES (58, '公告查询', 'system:notice:query', 3, 1, 11, '#', '#', '', NULL, 0, ...);            -- 按钮
VALUES (59, '公告新增', 'system:notice:create', 3, 2, 11, '', '', '', NULL, 0, ...);
VALUES (60, '公告修改', 'system:notice:update', 3, 3, 11, ...);
VALUES (61, '公告删除', 'system:notice:delete', 3, 4, 11, ...);
```

约定：
- `type`：1=目录、2=菜单、3=按钮；`status`：0=开启、1=禁用；visible/keep_alive/always_show 均 `b'1'`
- 目录/菜单的 permission 留空；按钮 permission = `{module}:{biz}:{action}`，标准动作 `query / create / update / delete`（+ `export` 如有导出），sort 从 1 递增
- 菜单 component 填前端路径 `system/notice/index`，component_name 大驼峰 `SystemNotice`（**须与页面 defineOptions name 一致**，三前端栈均按此机制路由）
- 按钮 path/icon 填 `''` 或 `'#'`，component 空/NULL
- **id 分配无官方分段文档**：核心菜单 1~1000 预留小号，新业务模块用大号段（示例 8200+），表 AUTO_INCREMENT 已至 13478+。生成时先 `SELECT MAX(id)` 起步避让，或用 `SELECT @parent := LAST_INSERT_ID()` 链式引用父 id

## 生成产物与交付

1. `{name}.sql`：建表语句（DROP IF EXISTS + CREATE，含注释与索引）
2. `{name}-menu.sql`：菜单三级 SQL（目录 + 菜单 + 按钮组，权限串与前端 v-hasPermi / TableAction auth 一一对应）
3. 输出时明确提示：菜单 SQL 需手动执行；bpm/pay/mall 域的表结构建议与官方渠道核对

## 与后端字段的映射

| DO 类型 | MySQL 类型 |
|---|---|
| Long | bigint |
| Integer（枚举/状态） | tinyint |
| String | varchar(n)（长文本 text） |
| LocalDateTime | datetime |
| BigDecimal | decimal(m,n) |
| Boolean | bit(1) |
