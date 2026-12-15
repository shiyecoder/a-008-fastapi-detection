# 基于FastAPI+Vue的Webshell检测平台的设计与实现

**项目编号** `A-008`  
**技术栈** Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-008，基于FastAPI+Vue的Webshell检测平台的设计与实现」。具体材料以回复为准。

## 项目简介

这是一个面向网站文件安全检查的 Web 应用，供运维与安全人员整理检测任务、查看风险告警、复核可疑文件和跟进处置记录。平台把任务、风险结果、隔离记录和报告组织到统一后台，便于管理人员从总体趋势找到需要优先处理的问题，再回到具体任务查看证据。

#### 使用角色

普通用户可以提交需要检查的材料，并查看自己提交的任务与报告。安全管理员负责查看检测结果和审计信息，判断告警是否需要处理，跟进隔离区中的文件。系统管理员维护用户、角色及菜单权限，让各类人员在授权范围内查询或处理任务。多个角色使用同一平台里的不同入口，检测结果、人工判断和处置记录可以在任务上关联。

#### 文件检测与结果核对

案例的防护模块包括静态规则匹配、签名比对和文件哈希检查。任务详情可查看命中的规则、疑似涉及的文件以及风险等级。项目资料还描述了隔离环境中的行为观察，供复核人员结合异常行为信号与静态检测结果做判断。规则库覆盖常见的 Web 脚本类型，并可按运营需求维护。管理端可以从风险分类进入关联任务，也可以查看同一任务中的多条风险记录。

#### 告警、隔离与处置

检测结果可以进入告警中心。安全人员按风险等级、时间和处理状态筛查告警，记录处理意见，必要时可标记误报。隔离区提供原位置、隔离时间、哈希和命中规则等摘要，方便回查为什么隔离了某个文件。复核后，可按照操作权限进行处置或恢复，并保留相关记录。项目的展示重点在于把初步结果与人工确认区分开，让后续人员能够追溯每一步的判断。

#### 看板与技术设计

首页看板汇总检测任务、告警、可疑文件和隔离记录，提供任务趋势、风险等级分布、告警处理状态和文件类别的概览。看板适合用来定位异常集中在哪个时间段或哪类文件，然后回到明细核对具体任务。项目采用 FastAPI 和 Vue 构建前后端，服务端处理任务和结果记录，管理界面为筛选、查看、复核及报告导出提供入口。

#### 界面演示思路

可以从一条已经生成结果的检测任务开始，先查看总体风险，再打开关联告警和对应的文件记录。接着以安全管理员身份查看隔离区和处理意见，最后回到看板确认处理后的状态。也可以按时间或风险筛选告警，体验从总体概览定位到单条记录的过程。这样的演示能呈现平台怎样保留检测依据、组织复核和记录处置结果。

## 界面截图

[![系统首页](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-008/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-008/01.jpg)
[![登录页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-008/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-008/02.jpg)

[![注册页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-008/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-008/03.jpg)
[![系统界面5](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-008/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-008/04.jpg)

[![列表页](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-008/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-008/05.jpg)
[![系统界面7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-008/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-008/06.jpg)

[![系统界面8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-008/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-008/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-008/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-008/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-008/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-008/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-008/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-008/10.jpg)

图片来自项目原始截图、项目文档中的界面图。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
