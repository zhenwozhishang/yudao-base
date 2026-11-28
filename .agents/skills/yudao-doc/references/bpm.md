# 工作流模块（bpm）

> 基于 yudao-boot/yudao-module-bpm。流程引擎：**Flowable 6.8.0**（yudao-dependencies 定义 flowable.version=6.8.0；模块 pom 注释"基于 Flowable 6"已过时，以依赖为准）。注：本模块的 OA 示例保留 `CreateReqVO` 旧命名，新模块仍应使用 `SaveReqVO` 主流命名。

## 模块结构

- service 子域：definition（模型/流程定义/表单/分类/表达式/监听器/用户组）、task（流程实例/任务/抄送 + listener/trigger）、comment、message、oa（内置请假示例 BpmOALeave）
- controller：admin（definition/task/comment/oa/base）+ app
- dal：mysql/{category,definition,oa,task} + redis

## 模块初始化（默认关闭）

1. 根 pom.xml 解除 `yudao-module-bpm` 注释 + yudao-server/pom.xml 解除依赖注释
2. 建表：bpm_ 前缀业务表 + Flowable 引擎表（`ACT_`/`FLW_` 启动时自动创建）；注意生产建表 SQL 不在仓库 sql/ 目录（需官方渠道获取）
3. 常见报错：`max key length is 1000 bytes` → MySQL 设 `default-storage-engine=innodb`；`problem during schema upgrade` → MySQL 需大小写敏感配置

## 两种接入模式

| 模式 | 适用 | 说明 |
|---|---|---|
| **流程表单** | 简单行政审批（请假、报销） | 在线拖拽生成表单 JSON，数据存流程变量，管理后台操作即可，无需写代码 |
| **业务表单** ⭐ | 复杂业务（合同审批、采购入库） | 独立业务表 + 代码接入，见下 |

## 业务表单开发（核心流程）

### 1. 建表

业务表除标准字段外，**必须包含**：`process_instance_id`（流程实例 ID，发起后回填）与 `status`（审批状态，联动流程状态枚举）。

### 2. 后端：发起流程（样板：BpmOALeaveServiceImpl）

```java
@Service
public class BpmOALeaveServiceImpl implements BpmOALeaveService {
    @Resource
    private BpmProcessInstanceApi processInstanceApi;

    @Override
    @Transactional(rollbackFor = Exception.class)
    public Long createLeave(BpmOALeaveCreateReqVO reqVO) {
        // 1. 插入业务数据（状态置为运行中）
        BpmOALeaveDO leave = BeanUtils.toBean(reqVO, BpmOALeaveDO.class);
        leave.setStatus(BpmProcessInstanceStatusEnum.RUNNING.getStatus());
        leaveMapper.insert(leave);
        // 2. 发起流程（当前形态：DTO + Api，字段以 BpmProcessInstanceCreateReqDTO 为准）
        String processInstanceId = processInstanceApi.createProcessInstance(
                SecurityFrameworkUtils.getLoginUserId(),
                new BpmProcessInstanceCreateReqDTO()
                        .setProcessDefinitionKey("oa_leave")       // 流程定义标识
                        .setBusinessKey(leave.getId().toString())  // 业务键（反查实例）
                        .setVariables(MapUtil.of("day", leave.getDay())));
                        // 可选：startUserSelectAssignees（发起人自选审批人 Map<taskKey, List<userId>>）
        // 3. 回填流程实例 ID
        leaveMapper.updateById(new BpmOALeaveDO()
                .setId(leave.getId()).setProcessInstanceId(processInstanceId));
        return leave.getId();
    }
}
```

### 3. 后端：状态监听（样板：BpmOALeaveStatusListener）

```java
@Component
public class BpmOALeaveStatusListener extends BpmProcessInstanceStatusEventListener {
    @Resource
    private BpmOALeaveService oaLeaveService;

    @Override
    protected String getProcessDefinitionKey() { return "oa_leave"; }  // 按流程标识过滤

    @Override
    protected void onEvent(BpmProcessInstanceStatusEvent event) {     // 含 id/status/reason/businessKey
        oaLeaveService.updateLeaveStatus(Long.parseLong(event.getBusinessKey()), event.getStatus());
    }
}
```

### 4. 前端

创建 create.vue（发起）与 detail.vue（详情）页面；在流程模型设计器中配置表单提交/查看路由（如 `/bpm/oa/leave/create`、`/bpm/oa/leave/detail`）。

## 对外 api

| 接口 | 方法 |
|---|---|
| `api/task/BpmProcessInstanceApi` | `String createProcessInstance(Long userId, @Valid BpmProcessInstanceCreateReqDTO reqDTO)`；取消实例 |
| `api/task/BpmProcessTaskApi` | triggerTask 触发任务 |
| `api/event/BpmProcessInstanceStatusEvent` + Listener | Spring 事件回传流程结果 |

## 任务分配策略

内置策略（`BpmTaskCandidateStrategy` 实现）：

| 策略 | 类 | 说明 |
|---|---|---|
| 角色 | BpmTaskCandidateRoleStrategy | 指定角色 |
| 部门成员 | BpmTaskCandidateDeptMemberStrategy | 部门下所有成员 |
| 部门负责人 | BpmTaskCandidateDeptLeaderStrategy | 部门负责人 |
| 岗位 | BpmTaskCandidatePostStrategy | 指定岗位 |
| 用户 | BpmTaskCandidateUserStrategy | 指定用户 |
| 发起人自选 | BpmTaskCandidateStartUserSelectStrategy | 运行时动态指定 |

自定义策略：实现 `BpmTaskCandidateStrategy`（返回策略枚举 + `calculateUsers(execution, param)`），`@Component` 注册。

## 多人审批模式

| 模式 | 说明 | Flowable 表达式 |
|---|---|---|
| 会签（AND） | 所有人通过才通过 | `${nrOfCompletedInstances >= nrOfInstances}` |
| 或签（OR） | 任意一人通过即可 | `${nrOfCompletedInstances == 1}` |
| 依次审批 | 按顺序串行 | `isSequential=true` |
| 票签 | 超过半数通过 | `${nrOfCompletedInstances / nrOfInstances > 0.5}` |

## 流程实例生命周期

- 状态存于流程变量 `PROCESS_STATUS`：RUNNING（进行中）/ FINISH（完成）/ CANCEL（取消）/ REJECT（不通过）
- 发起 `createProcessInstance` → `RuntimeService.start()`；取消 → `RuntimeService.deleteProcessInstance()`
- 「我的流程」查 `ACT_HI_PROCINST`（流程结束后运行时表清空）

## 任务管理

| 操作 | 方法/位置 | 说明 |
|---|---|---|
| 待办/已办查询 | ACT_RU_TASK / ACT_HI_TASKINST | — |
| 通过 | `BpmTaskService.approveTask` | 任务完成，流程继续 |
| 不通过 | `BpmTaskService.rejectTask` | 整个流程结束（一票否决） |
| 驳回/退回 | `BpmTaskService.returnTask` | 回退到指定历史节点 |
| 转办 | `transferTask` | 永久移交所有权 |
| 委派 | `delegateTask` | 临时移交，需归还 |
| 抄送 | ProcessInstanceCopy | 仅通知，不阻断流程 |
| 加签 | `createSignTask`（scopeType=before/after） | 向前/向后加签 |

## 监听器开发

- 类型：ExecutionListener（Start/End）、TaskListener（Create/Assignment/Complete/Delete）
- 用 **Spring Bean 模式**：`@Component("myTaskListener")` 实现 `TaskListener`，BPMN 设计器中委托表达式填 `${myTaskListener}`

## 流程表达式（内置）

```
${bpmTaskAssignStartUserExpression.calculateUsers(execution)}          // 分配给发起人
${bpmTaskAssignLeaderExpression.calculateUsers(execution, 1)}          // 发起人的直接主管
${bpmTaskAssignLeaderExpression.calculateUsers(execution, 2)}          // 二级主管
```

## 铁律

> **禁止在 Controller 层直接调用 Flowable 原生 API**（`RuntimeService`、`TaskService`）。必须使用封装的 Service：`BpmProcessInstanceService.createProcessInstance()`、`BpmTaskService.approveTask()` / `rejectTask()` 等。

## 前端

vue3 工程内置流程设计器组件（SimpleProcessDesignerV2 / bpmnProcessDesigner，见 src/components）；Simple 设计器仿钉钉/飞书适合业务人员，BPMN（bpmn-js）适合复杂逻辑编排。审批详情页在 views/bpm。
