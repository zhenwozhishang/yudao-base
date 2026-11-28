# yudao-base 项目适配

本目录从 `E:\yudao-skills` 导入，来源提交 `a2d06bdab06ac296fecfc2e4e8d8c1fa738264d7`，整理日期 2026-11-28。源目录保留不动，项目内副本随本仓库维护。

## 仓库与路径

- 当前项目是单个 Git 仓库 `yudao-base`，不是原技能所述的四后端、多前端独立仓库工作区。Git 操作默认针对本仓库；跨仓对比、同步才需要另行定位用户指定的对照仓库。
- 后端采用 cloud 结构：`yudao-gateway/`、`yudao-server/`、`yudao-module-xxx/yudao-module-xxx-api/` 与 `yudao-module-xxx/yudao-module-xxx-server/`。mall 等模块还有更深聚合层级，以各级 pom.xml 为准。
- Maven groupId 为 `cn.iocoder.cloud`，Java 包前缀为 `cn.iocoder.yudao`。不要因项目名含 base 而套用 boot 单模块结构。
- 原参考资料中的 `yudao-cloud/` 表示当前仓库根目录；`yudao-boot/` 只表示单体对照工程，不能当成本地存在的目录。参考 system/notice 时使用 `yudao-module-system/yudao-module-system-server/src/main/java/cn/iocoder/yudao/module/system/`。
- `yudao-ui/` 下有 vue2、vue3、vben、uniapp-admin 和 mall 的目录，但目前每个目录只有 README.md 仓库链接，没有 package.json 或 src。不要在这些目录直接运行 pnpm 或声称前端已验证；需要前端开发时先确定源码位置或获取对应前端源码。当前不存在已确认的顶层/内嵌两套前端副本。

## 技术基线

以根 pom.xml、yudao-dependencies/pom.xml 和目标模块代码为准；以下是导入时核实的值：

| 项目 | 当前值 |
|---|---|
| revision | 2026.10-jdk8-SNAPSHOT |
| Java | 8（源码和目标字节码 1.8） |
| Spring Boot | 2.7.18 |
| Flowable | 6.8.0 |
| MapStruct | 1.7.0.Beta2 |

- Spring 注入、参数校验和 Servlet 跟随当前代码使用 `javax.annotation`、`javax.validation`、`javax.servlet`，不要照搬 Boot 3 的 jakarta 导入。其他第三方库的 jakarta 命名不能据此一概替换。
- 生成 Java 8 兼容语法；不使用 record、var、List.of、Stream.toList 等新版本能力。
- 原资料的前端框架版本、五模式、Node/pnpm 版本是源技能模板信息，本仓库缺少前端源码，未验证；将来以实际前端 package.json 与锁文件为准。
- 根 pom 的模块登记与 yudao-server 的聚合启动依赖分别检查；目录存在不等于已加入构建或运行。

## 使用与验证

- 只加载与当前任务匹配的 SKILL.md，再按需加载 references。导入技能不等于执行初始化、同步或提交。
- 原技能中的 Read、Bash、WebFetch、TodoWrite 是能力称呼。使用当前会话可用的文件读取、命令、浏览和计划工具；没有 TodoWrite 时用会话任务清单，不因此安装工具。spec/roadmap 的持久化状态文件仍需维护。
- 后端从仓库根执行 `mvn -pl yudao-module-system/yudao-module-system-server -am compile`，其他模块替换为实际相对路径；测试按受影响模块选择。不要直接使用缺少中间聚合目录的 `-pl yudao-module-xxx-server`。
- 前端只有说明文件时不运行前端检查。数据库变更以本项目 sql/ 与目标数据库为准。
- 文档沿用技能默认 docs/plans、docs/specs、docs/audits 等路径；当前没有初始化编号文档体系，无需为了使用技能创建整套骨架。
- 本文件用于校准原技能中的工作区和版本假设；发生冲突时，以用户要求、项目实际代码及当前环境工具能力为准。
