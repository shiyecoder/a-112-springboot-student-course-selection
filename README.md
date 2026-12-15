# 基于SpringBoot+Vue的学生选课系统设计与实现

**项目编号** `A-112`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-112，基于SpringBoot+Vue的学生选课系统设计与实现」。具体材料以回复为准。

## 项目简介

本系统是一个基于SpringBoot+Vue3+MySQL的学生选课与学习平台，服务于高校学生、教师及管理员三类角色。核心目标是通过智能推荐技术提升课程选择的匹配度与学习效率，构建集课程管理、在线学习、互动交流与数据分析于一体的综合性教学支持系统。

为管理员提供课程、仪表盘、用户、新闻、角色、Assignment等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **学生(student)**　选课、学习、提交作业、社区交流。
- **教师(teacher)**　课程管理、资源管理、作业管理、成绩管理。
- **管理员(admin)**　用户管理、课程管理、数据统计、系统维护。
- 菜单根据角色权限动态获取。
- **页面说明**　管理系统角色及其菜单权限分配的页面，实现RBAC（基于角色的访问控制）。
- **菜单分配对话框**　点击"分配菜单"按钮，弹出对话框，以分组树形结构展示系统所有菜单，按角色勾选可访问的菜单项，支持全选/全不选。

#### 核心功能

**课程浏览**

按课程分类浏览课程列表（分页）。查看课程详情（课程介绍、教师信息、学分、课时、已选人数等）。

**课程推荐**

- **个性化推荐**　基于学生历史选课记录、学习行为，使用协同过滤算法推荐课程。
- **热门课程推荐**　基于全局选课热度推荐。
- **相关课程推荐**　基于课程标签相似度推荐同类课程。
- 推荐列表展示（带课程封面、名称、教师、简介）。

**学习中心**

- **视频学习**　在线播放课程视频，自动记录学习进度。
- **文档学习**　在线查看/下载课程文档。
- 学习进度展示（百分比进度条）。

**作业管理**

上传作业文件（文件上传组件）。发布作业（标题、内容要求、截止时间）。统计作业提交情况与成绩分布。

创建新课程（课程名称、分类、简介、学分、课时、封面图片上传、容量）。

**资源管理**

上传课程视频（文件上传组件）。编辑视频信息（标题、描述、排序）。

今日数据概览卡片（用户总数、课程总数、今日选课数、今日学习时长等）。

课程分类列表（支持树形结构）。

发布资讯（标题、内容、分类、封面图片上传）。

菜单管理选项在菜单管理和分配菜单中隐藏。

- **页面说明**　登录页面是系统的统一入口，所有角色（管理员、教师、学生）共用同一登录页面，系统根据用户角色自动跳转至对应端的首页。

- **页面说明**　管理员首页是系统数据的总览平台，集成了丰富的统计卡片和可视化图表，帮助管理员全面了解系统运行状况。

- **页面说明**　系统的核心特色页面，基于推荐算法为学生提供个性化的课程推荐。页面通过三个标签页展示不同推荐策略的结果。

- **事务保障**　方法使用@Transactional注解确保选课记录插入和选课人数更新的原子性，任一操作失败则整体回滚。

#### 业务流程与规则

后端CourseSelectionService进行校验：检查学生是否已选该课程、课程容量是否已满、课程是否处于上架状态。

**管理员管理流程**

- **课程管理**　在"课程管理"（/admin/courses）页面管理所有课程信息，支持按名称、分类、状态筛选，可以控制课程的上下架状态。
- **分类管理**　在"分类管理"（/admin/categories）页面管理课程分类的层级结构（通过parent_id字段实现父子关系），设置分类排序。

## 界面截图

[![演示视频 00:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-112/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-112/01.jpg)
[![演示视频 00:09](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-112/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-112/02.jpg)

[![演示视频 00:27](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-112/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-112/03.jpg)
[![演示视频 00:46](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-112/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-112/04.jpg)

[![演示视频 01:04](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-112/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-112/05.jpg)
[![演示视频 01:22](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-112/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-112/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-112/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-112/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-112/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-112/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-112/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-112/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-112/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/965c34cdbc9e1cb0724103329bc70dbc7bf74ff9/assets/project-details/a-112/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-112」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
