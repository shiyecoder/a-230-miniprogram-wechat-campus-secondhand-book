# 基于SpringBoot+微信小程序的校园二手书籍交易平台设计与实现

**项目编号** `A-230`  
**技术栈** SpringBoot

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-230，基于SpringBoot+微信小程序的校园二手书籍交易平台设计与实现」。具体材料以回复为准。

## 项目简介

本系统是一个基于微信小程序的校园二手书籍交易平台，旨在为大学生提供一个安全、高效、便捷的二手书籍交易环境。系统分为三端：后台管理系统（Vue3 + Element UI）、微信小程序端（原生语法）、后端服务（Spring Boot + MyBatis + MySQL）。

然而，这些综合性平台在服务校园群体特别是大学生时，仍存在信息杂乱、交易效率低、信任机制薄弱等问题。

#### 适用角色

- **管理员**　系统后台管理者，负责内容审核、用户管理、数据统计等。
- **普通用户**　微信小程序端使用者，可发布/购买书籍、在线交流等。
- 角色名称、角色标识、描述、状态。
- 操作按钮（编辑/分配菜单/删除）。

#### 核心功能

近7天用户注册趋势折线图。

**在线交流管理**

查看所有社区帖子列表（标题、内容、类别、状态、发布者、发布时间）。搜索帖子（按标题、类别、状态筛选）。

**二手书籍管理**

查看所有书籍列表（名称、编号、价格、库存、分类、封面图、发布者、状态）。搜索书籍（按名称、分类、状态筛选）。书籍图片上传（使用上传组件）。

**书籍留言管理**

查看所有书籍留言列表（留言内容、对应书籍、留言用户、留言时间）。搜索留言（按书籍名称、用户名筛选）。

**书籍订单管理**

查看所有订单列表（订单号、用户、书籍名称、数量、金额、状态、收货地址、下单时间）。搜索订单（按订单号、用户姓名、书籍名称、收货地址筛选）。

查看所有用户列表（账号、姓名、性别、联系方式、头像、余额、状态）。

**公告管理**

查看所有公告列表（标题、类型、图片、内容、发布时间）。新增公告（标题、类型、内容、图片上传）。

**菜单管理（隐藏）**

新增菜单（名称、路径、图标、排序、父级菜单）。菜单在菜单管理和分配菜单中隐藏"菜单管理"选项。

个人信息管理（修改个人信息、修改密码、上传头像，头像同步右上角显示）。

用户注册（账号、密码、确认密码、姓名、手机号）。

**书籍信息模块**

书籍列表浏览（支持分类筛选、搜索）。书籍详情页（名称、价格、库存、分类、介绍、图片、发布者信息）。发布书籍（名称、价格、库存、分类、介绍、图片上传）。

支持父级评论形成讨论层级结构。

**平台公告模块**

查看公告列表（按时间降序排列）。查看公告详情（标题、类型、图片、内容）。

查看我的订单列表（订单号、书籍、数量、金额、状态）。

新增收货地址（收货人、电话、详细地址）。

修改个人资料（姓名、性别、手机号）。

管理发布的书籍（编辑/删除/上下架）。

**核心表**

sys_role - 角色表（角色名称、角色标识、描述）。sys_menu - 菜单表（名称、路径、组件、图标、排序、父级ID）。book - 书籍表（名称、编号、价格、原价、库存、分类ID、封面图、介绍、发布者ID、状态）。book_category - 书籍分类表（分类名称、排序）。book_comment - 书籍留言表（书籍ID、用户ID、内容、回复内容）。book_order - 订单表（订单号、用户ID、书籍ID、数量、金额、状态、收货地址、收货人、电话）。post - 帖子表（标题、内容、类别、用户ID、状态）。post_comment - 帖子评论表（帖子ID、用户ID、内容、父级评论ID）。notice - 公告表（标题、类型、内容、图片）。address - 收货地址表（用户ID、收货人、电话、详细地址、是否默认）。

## 界面截图

[![订单状态流转图](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-230/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-230/01.jpg)
[![管理员端登录页面](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-230/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-230/02.jpg)

[![演示视频 00:18](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-230/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-230/03.jpg)
[![演示视频 00:20](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-230/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-230/04.jpg)

[![演示视频 00:24](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-230/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-230/05.jpg)
[![演示视频 00:29](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-230/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-230/06.jpg)

[![演示视频 00:31](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-230/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-230/07.jpg)
[![演示视频 00:57](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-230/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-230/08.jpg)

[![演示视频 01:03](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-230/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-230/09.jpg)
[![演示视频 01:05](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-230/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-230/10.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-230」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
