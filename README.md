# 洞安skillss

面向山体灾害监测预警的多源融合智能分析系统：接入 InSAR、分布式光纤、边坡雷达、环境量与边缘节点数据，完成风险研判、告警处置与报告生成，全部业务数据落库可查、可删、可恢复的skills。

## 技术栈

- 后端：Spring Boot 3.5（Java 21）+ MyBatis-Plus + Spring Security(JWT) + H2 文件库
- 前端：原生 HTML / CSS / JavaScript（深色控制台风格，无构建步骤）
- 一体化部署：Spring Boot 同时托管前端静态页与 REST 接口，`mvn spring-boot:run` 单进程即可运行

## 启动

```powershell
cd F:\D\DongAn\donan-server
mvn spring-boot:run
```

浏览器打开 <http://localhost:8080/login.html>，账号 `admin` / 密码 `Donan@2026`。

首次启动自动建表并确保账号存在；**演示业务数据默认关闭**（`donan.seed.demo-data=false`），库内只保留实测数据以免仿真数据混入。需要演示数据时启动加参数：

```powershell
mvn spring-boot:run -Dspring-boot.run.arguments=--donan.seed.demo-data=true
```

数据文件位于 `donan-server/data/donan.mv.db`，重启进程数据不丢。

## 功能模块

| 模块 | 能力 |
| --- | --- |
| 首页 | 提交分析任务 → 五段式推理（多源融合 / 知识检索 / 风险推演 / 处置建议 / 质量复核）→ 结论入库；任务历史可查、可删；附件上传；处置动作写入任务时间线 |
| 多源感知 | 接入源与测点台账 CRUD；单点采样与一键采样，采样自动生成监测数据、触发风险研判与告警 |
| 数据中心 | 监测数据检索、新增、编辑、删除、Excel 导入导出 |
| 风险预测 | 规则引擎研判结果、趋势与统计 |
| 告警中心 | 告警筛选、确认、关闭、删除 |
| 数字孪生 | 区域俯视分布 + 测点实时值 |
| AI 报告 | 按当前数据生成结构化报告（Markdown 入库），查看与删除 |
| 知识库 | 文档上传、解析分块、向量化检索、删除 |
| 系统管理 | Provider 健康检查、运行环境、回收站 |
| 洞安助手 | 多会话对话、流式回复、历史会话（复用 `/api/v1/chat`） |

## 删除与保留

- 所有业务表使用逻辑删除（`deleted` 标记），删除后数据仍保留在数据库中。
- 已删除记录可在「系统管理 → 回收站」按类型查看并一键恢复。
- 数据库为 H2 文件库，进程重启后数据仍在；`/h2-console` 可直接查看表数据（JDBC URL：`jdbc:h2:file:./data/donan`，用户 `sa`，空密码）。

## 真实数据导入（`数据处理/`）

项目根目录的 `数据处理/` 存放真实设备数据与仿真业务数据。导入接口默认**只导实测数据**：

```powershell
# 默认 scope=real：只导 AI4 实测采样 + 真实事件（REAL），不动业务表
Invoke-RestMethod -Method POST 'http://127.0.0.1:8080/api/v1/import/processing?reset=true'

# 需要 2018 仿真流水线数据时显式指定 scope=all
Invoke-RestMethod -Method POST 'http://127.0.0.1:8080/api/v1/import/processing?reset=true&scope=all'
```

也可以在「多源感知 → 真实信号数据 → 重新导入实测信号数据」点击按钮触发（等价 `scope=real`）。

| 数据源 | 入库位置 | 说明 |
| --- | --- | --- |
| `预测评估/_raw_extract/AI4-*.xlsx` | `signal_dataset` + `signal_sample` | 22 个真实应变通道，**224,378 条** 1 Hz 原始采样，含通道元信息、取值范围、事件标注 |
| `运行结果/01_坡体单元与设备台账.csv` | `sensor_source` / `sensor_point` | 9 类设备（GNSS、振弦裂缝计、倾角计、雨量计、渗压计、含水率计、地基雷达、分布式光纤、TLS） |
| `运行结果/02_点时序_观测数据.csv` | `monitoring_data` | **23,760 条**点时序（GNSS E/N/U、裂缝、倾角、雨量、雨强、孔压、水位、含水率） |
| `运行结果/11_告警记录.csv` | `alert` | **3,846 条**告警（CRITICAL/WARNING/NOTICE 映射为高/中/低） |
| `运行结果/06_事件目录.csv` | `event_record` | 5 条事件（2 条 REAL、3 条 SIMULATED） |

导入后如需回收磁盘空间，可在停止服务后执行 H2 的 SHUTDOWN COMPACT（本次实测 367 MB → 12 MB）。

导入的数据行带 `remark = '导入:*'` 标记，`reset=true` 只清理这些行，不影响演示种子数据与手工录入数据。

## 接口约定

统一前缀 `/api/v1`，响应结构 `{ code, message, data, requestId, timestamp }`；列表接口返回 `{ records, page, size, total, pages }`。

| 模块 | 接口 |
| --- | --- |
| 认证 | `POST /auth/login` |
| 分析任务 | `GET/POST /tasks`、`GET/DELETE /tasks/{id}`、`POST /tasks/{id}/attachments`、`POST /tasks/{id}/actions` |
| 多源感知 | `GET/POST/PUT/DELETE /sensors/sources`、`/sensors/points`、`POST /sensors/points/{id}/simulate`、`POST /sensors/simulate-all` |
| 告警 | `GET /alerts`、`GET /alerts/statistics`、`POST /alerts/{id}/ack\|close`、`DELETE /alerts/{id}` |
| 数字孪生 | `GET /twin/regions`、`GET /twin/regions/{code}` |
| AI 报告 | `GET/POST /reports`、`GET/DELETE /reports/{id}` |
| 真实信号 | `GET /signals/datasets`、`GET /signals/datasets/{id}/samples`、`DELETE /signals/datasets/{id}` |
| 数据导入 | `POST /import/processing?reset=true` |
| 回收站 | `GET /recycle/types`、`GET /recycle?type=`、`POST /recycle/{type}/{id}/restore` |

## 目录结构

```
├─ index.html / data.html / sense.html / alarm.html / twin.html
├─ report.html / knowledge.html / system.html / login.html  前端页面（打包时复制到 classpath:/static）
├─ app.js / console.js / login.js / *.css                    前端脚本与样式
├─ donan-server/                                             Spring Boot 后端
│   ├─ src/main/java/com/donan/ai/                           控制器 / 服务 / 实体 / Mapper
│   ├─ src/main/resources/schema.sql                         建表语句
│   └─ data/donan.mv.db                                      H2 数据文件
├─ docs/superpowers/specs/                                   设计与实现说明
└─ 交付物/                                                    软著申报材料（与本工程运行无关）
```
