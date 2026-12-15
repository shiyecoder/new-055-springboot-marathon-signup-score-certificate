# 基于SpringBoot+Vue的马拉松赛事报名与成绩证书系统

**项目编号** `NEW-055`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-055，基于SpringBoot+Vue的马拉松赛事报名与成绩证书系统」。具体材料以回复为准。

## 项目简介

报名—资格审核—抽签—缴费—参赛包领取—芯片计时—成绩排名—证书下载全流程线上，支持团体报名与成绩申诉。

马拉松报名要抽签、要核验体检证明，几千人报名靠 Excel 处理。比赛当天芯片计时数据回传后，成绩排名和证书生成又要折腾一周。

#### 适用角色

- **跑者**　报名、查抽签结果、领参赛包、查成绩与证书。
- **组委会**　赛事配置、审核、抽签、成绩处理。
- **志愿者**　参赛包发放、检录、补给点记录。

#### 核心功能

**报名与抽签**

- **在线报名**　选项目、传证明、签免责。
- **资格审核**　体检或完赛证书核验。
- **抽签**　按项目配额随机，结果公示。
- **候补**　未缴费名额释放给候补。

**赛前**

- **参赛包**　扫码领取，核对号码布与芯片。
- **弃赛登记**　赛前弃赛释放名额。

**赛后**

- **成绩导入**　芯片数据批量导入。
- **排名**　按净计时排名，分组统计。
- **证书**　生成含分段成绩的电子证书。

#### 业务流程与规则

**核心业务流程**

组委会发布赛事（项目、名额、报名条件、费用）。跑者报名并上传体检证明或完赛证书。审核通过后进入抽签池，公布中签结果。中签者缴费，未缴视为放弃，名额释放给候补。比赛芯片计时，赛后生成排名与证书。

**关键业务规则**

未通过资格审核不可参与抽签。中签后 48 小时未缴费视为放弃，名额顺延候补。申诉仅受理赛后 48 小时内，逾期不受理。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **赛事**　相关记录包括赛事名、比赛日期、城市、项目 JSON、总名额、待报名、报名中、抽签中、已结束。
- **报名**　相关记录包括赛事、姓名、身份证号、参赛项目、体检或完赛证明、待审、通过、驳回、未抽、中签、未中、候补。
- **参赛号码**　相关记录包括报名、号码布、芯片号、未领、已领、领取时间。
- **成绩**　相关记录包括号码布、枪声成绩秒、净计时秒、总排名、性别排名、未完成、完赛、弃赛、取消资格。
- **成绩申诉**　相关记录包括号码布、申诉理由、证据、待处理、已受理、驳回、已更正。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用赛事、报名、参赛号码定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-055/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-055/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-055/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-055/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-055/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-055/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-055/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-055/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-055/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-055/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-055/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-055/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-055/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-055/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-055/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-055/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-055/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-055/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-055/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-055/10.jpg)

### 功能要点

- 报名与抽签

- 赛前

- 赛后

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-055」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
