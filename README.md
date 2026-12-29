<p align="center"><img src="docs/mark.svg" width="88" height="88" alt="edusys"></p>
<h1 align="center">edusys · 高校学生军训信息化管理系统</h1>
<p align="center">学生自助登记服装尺码，教官按连队记录考勤与成绩，管理人员集中审核和汇总。</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-17-0078D4" alt="Java 17">
  <img src="https://img.shields.io/badge/Spring%20Boot-3.1.1-508326" alt="Spring Boot 3.1.1">
  <img src="https://img.shields.io/badge/Vue-3-00796b" alt="Vue 3">
  <img src="https://img.shields.io/badge/MySQL-8.0-32658a" alt="MySQL 8.0">
  <a href="LICENSE"><img src="docs/license.svg" alt="MIT-NC"></a>
</p>

<p align="center">
  <a href="https://github.com/weiyin-lu/edusys/archive/refs/heads/master.zip"><img src="https://img.shields.io/badge/%E4%B8%8B%E8%BD%BD%E6%BA%90%E7%A0%81-ZIP-23659b?style=for-the-badge&amp;logo=github" alt="下载 edusys 源码 ZIP"></a>
  <a href="#快速启动"><img src="https://img.shields.io/badge/%E5%BF%AB%E9%80%9F%E5%90%AF%E5%8A%A8-334155?style=for-the-badge" alt="快速启动"></a>
</p>
<p align="center">
  <a href="#功能概览">功能概览</a> ·
  <a href="AGENTS.md">开发说明</a> ·
  <a href="#技术栈">技术栈</a> ·
  <a href="#许可协议">许可协议</a>
</p>

## 功能概览

这是我 2024 年的本科毕业设计。辽宁工程技术大学每年约有 3,000 名新生参加军训。过去，服装分发需要一到两天，教官还要手写考勤和成绩，再交给工作人员汇总。系统将这些工作分到三个入口，共用一套后台数据。

| 使用者 | 项目入口 | 主要操作 |
| --- | --- | --- |
| 学生 | [尺码登记端](edusys-vue-master/) | 验证身份，填写身高、体重和鞋码，查看匹配结果并提交 |
| 教官 | [教官管理端](edusys-client-master/) | 查看连队名册，记录考勤，录入各科成绩 |
| 管理人员 | [管理后台](edusys-admin-master/) | 分配连队，审核服装发放与考勤，核算成绩，维护人员和权限 |

管理后台还提供尺码转换规则、服装统计、军训指导文件，以及组织、角色、菜单和权限配置。

## 快速启动

准备 JDK 17、Maven 3.8+、Node.js 18+、npm、MySQL 8.0 和 Redis。下列命令均从仓库根目录开始执行。

### 1. 初始化数据库

在仓库根目录启动 MySQL 客户端，连接本地开发实例。请使用**空数据库**，导入脚本会删除同名表并重建。

```sql
CREATE DATABASE edusys DEFAULT CHARACTER SET utf8mb4;
USE edusys;
SOURCE edusys.sql;
```

### 2. 启动后端

启动 Redis，在 [application-dev.yml](edusys-java-master/src/main/resources/application-dev.yml) 中核对 MySQL 和 Redis 连接配置，并将 `spring.servlet.multipart.location` 设置为本机可写的上传目录。

```bash
cd edusys-java-master
mvn spring-boot:run
```

启动后可打开 [Knife4j](http://localhost:8080/doc.html) 或 [Swagger UI](http://localhost:8080/swagger-ui.html) 查看接口。

### 3. 启动所需的前端

每个前端使用独立的终端窗口。首次运行时安装依赖，之后可直接执行 `npm run dev`。

| 入口 | 在仓库根目录执行 | 默认地址 |
| --- | --- | --- |
| 管理后台 | `cd edusys-admin-master && npm install && npm run dev` | [localhost:5100](http://localhost:5100) |
| 尺码登记端 | `cd edusys-vue-master && npm install && npm run dev` | [localhost:5101](http://localhost:5101) |
| 教官管理端 | `cd edusys-client-master && npm install && npm run dev` | [localhost:5102](http://localhost:5102) |

三个前端默认请求 `http://localhost:8080`。如果更改了后端地址，请同步修改对应前端 `src/axios/axios.js` 中的 `baseURL`。

## 技术栈

| 模块 | 技术与代码位置 |
| --- | --- |
| [后端服务](edusys-java-master/src/main/java/online/weiyin/edusys/) | Spring Boot 3.1.1，按 Controller、Service、Mapper 分层，统一返回 `Result<T>` |
| [数据访问](edusys-java-master/src/main/resources/mapper/) | MyBatis-Flex 负责常规读写，成绩与生源查询使用 XML 映射 |
| 权限与文件 | Sa-Token 与 Redis 管理会话，按角色授权。EasyExcel 处理表格 |
| 前端 | Vue 3、Vue Router、Vuex 和 Vite。管理端和教官端使用 Element Plus，学生端使用 LayUI Vue |
| 部署 | Docker 与 Nginx |

[开发说明](AGENTS.md) 包含业务分层、动态表名规则、前端路由和测试命令。

## 许可协议

本项目采用 [MIT-NC](LICENSE)，仅限非商业用途。复制或分发时请保留版权声明和完整许可文本。商业使用须另行取得版权人的书面许可。第三方组件遵循各自的许可协议。
