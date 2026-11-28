# 后端代码生成规范 — 单体（boot / boot-mini）

> 样板：`yudao-boot/yudao-module-system` 的 notice（CRUD 标准）、post（Excel 导出）、notify（唯一性校验/缓存变体）。生成时以同模块现有代码为对齐基准。

## 新增业务实体文件清单（以 notice 为准，9 项 + 可选）

```
yudao-module-{module}\src\main\java\cn\iocoder\yudao\module\{module}\
├── controller\admin\{biz}\{Name}Controller.java
├── controller\admin\{biz}\vo\{Name}PageReqVO.java
├── controller\admin\{biz}\vo\{Name}RespVO.java
├── controller\admin\{biz}\vo\{Name}SaveReqVO.java
├── dal\dataobject\{biz}\{Name}DO.java
├── dal\mysql\{biz}\{Name}Mapper.java
├── service\{biz}\{Name}Service.java
├── service\{biz}\{Name}ServiceImpl.java
└── enums\{biz}\{Name}TypeEnum.java            ← 仅类型枚举实体需要
（错误码追加进 enums\ErrorCodeConstants.java，非独立文件）
（单测 src\test\java\...\service\{biz}\{Name}ServiceImplTest.java，可选）
```

用户端（app）功能另加 `controller\app\{biz}\` 同构目录，VO 命名相同。

## DO 模板（样板：NoticeDO）

```java
package cn.iocoder.yudao.module.system.dal.dataobject.notice;

import cn.iocoder.yudao.framework.mybatis.core.dataobject.BaseDO;
import com.baomidou.mybatisplus.annotation.KeySequence;
import com.baomidou.mybatisplus.annotation.TableName;
import lombok.Data;
import lombok.EqualsAndHashCode;

@TableName("system_notice")
@KeySequence("system_notice_seq") // 用于 Oracle、PostgreSQL、Kingbase、DB2、H2 的主键自增；MySQL 可不写
@Data
@EqualsAndHashCode(callSuper = true)
public class NoticeDO extends BaseDO {
    /** 公告ID */
    private Long id;
    /** 公告标题 */
    private String title;
    /** 公告类型，枚举 {@link cn.iocoder.yudao.module.system.enums.notice.NoticeTypeEnum} */
    private Integer type;
    /** 公告内容 */
    private String content;
    /** 公告状态，枚举 CommonStatusEnum */
    private Integer status;
}
```

- 多租户：DO 默认继承 `BaseDO` 即可（样板 NoticeDO 即 BaseDO）——租户过滤由 `TenantDatabaseInterceptor` 默认对所有 yudao 表生效，不依赖基类；跨租户的全局表需在 DO 类上标注 `@TenantIgnore`（样板：MenuDO、DictDataDO、NotifyTemplateDO）；仅当业务代码需要以字段方式读写 tenantId 时才继承 `TenantBaseDO`（`cn.iocoder.yudao.framework.tenant.core.db.TenantBaseDO`，继承即必然执行租户过滤）
- id 依赖数据库自增 + `@KeySequence`（notice 未用 `@TableId`）
- 字段注释用 `/** 中文说明 */`，枚举字段注释指向枚举类

## VO 三件套模板（样板：notice/vo）

```java
// ① 分页查询入参：继承 PageParam
@Schema(description = "管理后台 - 通知公告分页 Request VO")
@Data
@EqualsAndHashCode(callSuper = true)
public class NoticePageReqVO extends PageParam {
    @Schema(description = "通知公告名称，模糊匹配", example = "芋道")
    private String title;
    @Schema(description = "展示状态，参见 CommonStatusEnum 枚举类", example = "1")
    private Integer status;
    // 时间范围查询：LocalDateTime[] createTime（两元素），配合 betweenIfPresent
}

// ② 响应出参：无校验注解，含 id + createTime
@Schema(description = "管理后台 - 通知公告信息 Response VO")
@Data
public class NoticeRespVO {
    @Schema(description = "通知公告序号", requiredMode = Schema.RequiredMode.REQUIRED, example = "1024")
    private Long id;
    // ...业务字段...
    @Schema(description = "创建时间", requiredMode = Schema.RequiredMode.REQUIRED)
    private LocalDateTime createTime;
}

// ③ 新增/修改共用入参：id 更新时必填，javax.validation 校验
@Schema(description = "管理后台 - 通知公告创建/修改 Request VO")
@Data
public class NoticeSaveReqVO {
    @Schema(description = "公告编号", example = "1024")
    private Long id;
    @Schema(description = "公告标题", requiredMode = Schema.RequiredMode.REQUIRED)
    @NotBlank(message = "公告标题不能为空")
    @Size(max = 50, message = "公告标题不能超过50个字符")
    private String title;
    @NotNull(message = "公告类型不能为空")
    private Integer type;
}
```

变体（样板：notify/vo/template）：
- 枚举校验：`@InEnum(value = CommonStatusEnum.class, message = "状态必须是 {value}")`（`cn.iocoder.yudao.framework.common.validation.InEnum`）
- 下拉精简 VO：`{Name}SimpleRespVO`，仅 id/name 等少数字段

## Mapper 模板（样板：NoticeMapper）

```java
@Mapper
public interface NoticeMapper extends BaseMapperX<NoticeDO> {

    default PageResult<NoticeDO> selectPage(NoticePageReqVO reqVO) {
        return selectPage(reqVO, new LambdaQueryWrapperX<NoticeDO>()
                .likeIfPresent(NoticeDO::getTitle, reqVO.getTitle())
                .eqIfPresent(NoticeDO::getStatus, reqVO.getStatus())
                .orderByDesc(NoticeDO::getId));
    }
}
```

## Service / ServiceImpl 模板（样板：NoticeServiceImpl）

```java
@Service
public class NoticeServiceImpl implements NoticeService {

    @Resource
    private NoticeMapper noticeMapper;

    @Override
    public Long createNotice(NoticeSaveReqVO createReqVO) {
        NoticeDO notice = BeanUtils.toBean(createReqVO, NoticeDO.class);
        noticeMapper.insert(notice);
        return notice.getId();
    }

    @Override
    public void updateNotice(NoticeSaveReqVO updateReqVO) {
        validateNoticeExists(updateReqVO.getId());
        NoticeDO updateObj = BeanUtils.toBean(updateReqVO, NoticeDO.class);
        noticeMapper.updateById(updateObj);
    }

    @Override
    public void deleteNotice(Long id) {
        validateNoticeExists(id);
        noticeMapper.deleteById(id);                              // 逻辑删除
    }

    @Override
    public void deleteNoticeList(List<Long> ids) {
        noticeMapper.deleteByIds(ids);
    }

    @VisibleForTesting
    public void validateNoticeExists(Long id) {
        if (id == null) { return; }
        if (noticeMapper.selectById(id) == null) {
            throw exception(NOTICE_NOT_FOUND);   // 静态导入 ServiceExceptionUtil.exception
        }
    }
}
```

增强写法（样板：NotifyTemplateServiceImpl）：
- 类上可加 `@Validated @Slf4j`
- 唯一性校验：`validateXxxUnique(Long id, String code)` —— 按业务键 selectOne，为 null 放行；非 null 且 id 不同则抛 DUPLICATE 错误码
- 缓存：读 `@Cacheable(cacheNames = RedisKeyConstants.XXX, key = "#code", unless = "#result == null")`，写 `@CacheEvict(cacheNames = ..., allEntries = true)`
- 错误消息占位符：ErrorCode 消息写 `{}`，抛出时 `exception(CODE, arg)`

## Controller 模板（样板：NoticeController，标准七方法）

```java
@Tag(name = "管理后台 - 通知公告")
@RestController
@RequestMapping("/system/notice")
@Validated
public class NoticeController {

    @Resource
    private NoticeService noticeService;

    @PostMapping("/create")
    @Operation(summary = "创建通知公告")
    @PreAuthorize("@ss.hasPermission('system:notice:create')")
    public CommonResult<Long> createNotice(@Valid @RequestBody NoticeSaveReqVO createReqVO) {
        return success(noticeService.createNotice(createReqVO));
    }

    @PutMapping("/update")
    @Operation(summary = "修改通知公告")
    @PreAuthorize("@ss.hasPermission('system:notice:update')")
    public CommonResult<Boolean> updateNotice(@Valid @RequestBody NoticeSaveReqVO updateReqVO) {
        noticeService.updateNotice(updateReqVO);
        return success(true);
    }

    @DeleteMapping("/delete")
    @Operation(summary = "删除通知公告")
    @Parameter(name = "id", description = "编号", required = true, example = "1024")
    @PreAuthorize("@ss.hasPermission('system:notice:delete')")
    public CommonResult<Boolean> deleteNotice(@RequestParam("id") Long id) {
        noticeService.deleteNotice(id);
        return success(true);
    }

    @DeleteMapping("/delete-list") // 批量删除，权限同 delete
    @Operation(summary = "批量删除通知公告")
    @Parameter(name = "ids", description = "编号列表", required = true)
    @PreAuthorize("@ss.hasPermission('system:notice:delete')")
    public CommonResult<Boolean> deleteNoticeList(@RequestParam("ids") List<Long> ids) {
        noticeService.deleteNoticeList(ids);
        return success(true);
    }

    @GetMapping("/page")
    @Operation(summary = "获取通知公告分页")
    @PreAuthorize("@ss.hasPermission('system:notice:query')")
    public CommonResult<PageResult<NoticeRespVO>> getNoticePage(@Validated NoticePageReqVO pageReqVO) {
        PageResult<NoticeDO> pageResult = noticeService.getNoticePage(pageReqVO);
        return success(BeanUtils.toBean(pageResult, NoticeRespVO.class));
    }

    @GetMapping("/get")
    @Operation(summary = "获得通知公告")
    @Parameter(name = "id", description = "编号", required = true, example = "1024")
    @PreAuthorize("@ss.hasPermission('system:notice:query')")
    public CommonResult<NoticeRespVO> getNotice(@RequestParam("id") Long id) {
        NoticeDO notice = noticeService.getNotice(id);
        return success(BeanUtils.toBean(notice, NoticeRespVO.class));
    }
}
```

静态导入惯例：`import static cn.iocoder.yudao.framework.common.pojo.CommonResult.success;`。注入用 `@Resource`（javax.annotation），不用 @Autowired。

## Excel 导入导出（样板：PostRespVO / PostController / UserController）

```java
// 导出 VO：@ExcelIgnoreUnannotated + @ExcelProperty（注意包名是 cn.idev.excel，非 alibaba）
@Schema(description = "管理后台 - 岗位信息 Response VO")
@Data
@ExcelIgnoreUnannotated
public class PostRespVO {
    @Schema(description = "岗位序号", requiredMode = Schema.RequiredMode.REQUIRED)
    @ExcelProperty("岗位序号")
    private Long id;

    @ExcelProperty(value = "状态", converter = DictConvert.class)  // 字典转换显示
    @DictFormat(DictTypeConstants.COMMON_STATUS)
    private Integer status;
}

// 导出接口
@GetMapping("/export-excel")
@Operation(summary = "导出岗位 Excel")
@PreAuthorize("@ss.hasPermission('system:post:export')")
@ApiAccessLog(operateType = EXPORT)
public void export(HttpServletResponse response, @Validated PostPageReqVO reqVO) throws IOException {
    reqVO.setPageSize(PageParam.PAGE_SIZE_NONE);   // -1，不分页查全部
    List<PostDO> list = postService.getPostPage(reqVO).getList();
    ExcelUtils.write(response, "岗位数据.xls", "岗位列表", PostRespVO.class,
            BeanUtils.toBean(list, PostRespVO.class));
}

// 导入接口
@PostMapping("/import")
@PreAuthorize("@ss.hasPermission('system:user:import')")
public CommonResult<UserImportRespVO> importExcel(@RequestParam("file") MultipartFile file,
        @RequestParam(value = "updateSupport", required = false, defaultValue = "false") Boolean updateSupport)
        throws Exception {
    List<UserImportExcelVO> list = ExcelUtils.read(file, UserImportExcelVO.class);
    return success(userService.importUserList(list, updateSupport));
}
```

关键 import：`cn.idev.excel.annotation.{ExcelIgnoreUnannotated, ExcelProperty}`（FastExcel 系，本工程已弃用 `com.alibaba.excel`）、`cn.iocoder.yudao.framework.excel.core.util.ExcelUtils`、`cn.iocoder.yudao.framework.apilog.core.annotation.ApiAccessLog` + `static ...OperateTypeEnum.EXPORT`。

## 模块间 API 契约（样板：DictDataApi，boot 单体形态）

```java
// api/dict/DictDataApi.java —— 纯 Java 接口，可继承 framework 公共 API
public interface DictDataApi extends DictDataCommonApi {
    void validateDictDataList(String dictType, Collection<String> values);
}

// api/dict/DictDataApiImpl.java —— @Service 注册，与接口同包，委托本模块 Service
@Service
public class DictDataApiImpl implements DictDataApi {
    @Resource
    private DictDataService dictDataService;
    // DO → DTO 用 BeanUtils.toBean(list, DictDataRespDTO.class)
}
```

调用方直接 `@Resource` 注入 API 接口（如 NoticeController 注入 infra 的 `WebSocketSenderApi`）。跨 boot/cloud 共享的契约放 `yudao-common` 的 `common.biz.*`（如 DictDataCommonApi + DictDataRespDTO）。

## 错误码登记（样板：system 的 ErrorCodeConstants）

- 格式：`public interface ErrorCodeConstants`，元素 `ErrorCode NOTICE_NOT_FOUND = new ErrorCode(1_002_008_000, "通知公告不存在")`
- 编号格式：`1_{模块段3位}_{子域3位}_{段内序号3位}`；system 占 `1_002` 段，每个子域独占一个千位段（通知公告 `1_002_008_xxx`、站内信模板 `1_002_026_xxx` 等），同段从 `_000` 递增，子域间存在预留跳号
- 段注释格式：`// ========== 通知公告 1-002-008-000 ==========`
- 新子域取当前模块下一个未占用千位段；消息可带 `{}` 占位符

## 基类与工具速查

| 类 | 位置/核心方法 | 说明 |
|---|---|---|
| BaseDO | mybatis starter `core.dataobject` | createTime/updateTime/creator/updater/deleted(@TableLogic) 五件套，自动填充 |
| TenantBaseDO | biz-tenant starter `core.db` | 追加 tenantId(Long)；继承即必然执行租户过滤（普通业务表无需继承） |
| BeanUtils | `common.util.object.BeanUtils` | toBean(obj,Class) / toBean(obj,Class,peek) / toBean(List) / **toBean(PageResult)** / copyProperties |
| BaseMapperX | mybatis starter `core.mapper` | selectPage(PageParam,Wrapper)、selectOne(1~3字段)、selectFirstOne/selectLastOne、selectList/(field,value)/(field,Collection)、selectCount、insertBatch(Collection[,size])、updateBatch、delete(field,value)、deleteBatch(field,Collection) |
| LambdaQueryWrapperX | mybatis starter `core.query` | *IfPresent 全系：like/likeRight/in(2重载)/eq/ne/gt/ge/lt/le/between(3重载，含双字段区间重叠)；空值不拼条件 |
| PageParam | common `pojo` | pageNo=1/pageSize=10(@Max 200)；`PAGE_SIZE_NONE = -1` 导出用 |
| CommonResult | common `pojo` | success(T)/error(ErrorCode[,params])/isSuccess |
| ExcelUtils | excel starter `core.util` | write(response,文件名,sheet,Class,List) / read(MultipartFile,Class) |

## tree / 主子表模板差异

- **tree**：DO 增加 `parentId` + `sort`，Service 提供树查询与父级校验（以 `system_dept` 的 DeptDO/DeptService 现有实现为样板）；前端为树表
- **sub（主子表）**：两个 DO（子表带主表外键字段），ServiceImpl 用 `@Transactional` 包裹主子级联保存与删除，两套 Mapper（以 mall 域或 yudao_demo 示例为样板）

## 实体增强写法

- **字段加密**：`@TableField(typeHandler = EncryptTypeHandler.class)`（mybatis starter 提供，如 UserDO 的 password）
- **主键**：默认数据库自增（可配合 @KeySequence 支持非 MySQL）；需要雪花 ID 时用 `@TableId` + 全局 `id-type: ASSIGN_ID`，主键注解写法向同模块现有 DO 对齐（notice 未显式标注 @TableId）
- **Builder**：需要链式构造时可加 `@Builder @NoArgsConstructor @AllArgsConstructor`

## 联表查询（MPJ）

BaseMapperX 已继承 MPJBaseMapper，支持连表：

```java
return selectJoinList(UserDetailDO.class, new MPJLambdaWrapper<UserDO>()
        .selectAll(UserDO.class)
        .selectAs(DeptDO::getName, UserDetailDO::getDeptName)
        .leftJoin(DeptDO.class, DeptDO::getId, UserDO::getDeptId));
```

另有 `selectJoinPage` 三个重载。优先单表查询 + 内存组装（避免 N+1 时除外）。

## 新建整个模块（模块级清单）

1. **位置与命名**：项目根目录 `yudao-module-{biz}`；POM：

```xml
<parent>
    <groupId>cn.iocoder.boot</groupId>
    <artifactId>yudao</artifactId>
</parent>
<artifactId>yudao-module-{biz}</artifactId>
<packaging>jar</packaging>

<dependencies>
    <!-- 按需引入 starter：web / security / mybatis / redis / biz-tenant 等 -->
</dependencies>
```

2. **包结构**：`cn.iocoder.yudao.module.{biz}` 下 controller(admin+app)/service/dal(api 包按需)
3. **Controller 命名规避冲突**：管理端 `{Feature}Controller`，用户端 `App{Feature}Controller`
4. **登记启用**：根 pom `<modules>` 加一行 + yudao-server 依赖加一条（包扫描 `cn.iocoder.yudao` 自动覆盖）

## 生成后验证

`mvn compile -pl yudao-module-{module} -am`（模块需已在根 pom `<modules>` 与 yudao-server 依赖中启用；当前 yudao-boot 默认仅启用 system + infra，新模块需自行登记启用）
