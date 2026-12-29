# 校园心理咨询服务平台 · 校园门户版

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/43591) · [GitHub](https://github.com/ouyangxiaobai/campus-counseling-ssm) · [Gitee](https://gitee.com/asdfasdasdfe/campus-counseling-ssm)

本项目与 [心理服务系统](https://github.com/ouyangxiaobai/psychology-community-ssm) 共用主要业务代码，此处保留校园版门户页和对应的运行截图。系统提供文章、讨论、试卷及答卷管理。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 校园服务首页

![校园服务首页](docs/1.jpeg)

### 内容分类

![内容分类](docs/2.jpeg)

### 文章阅读

![文章阅读](docs/3.jpeg)

### 交流版块

![交流版块](docs/4.jpeg)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 24 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE psycommun CHARACTER SET utf8mb4;
USE psycommun;
SOURCE schema.sql;
~~~

## 部署应用

将 src 和 conf 加入类路径，WebRoot 设为站点根目录。修改 [db.properties](conf/db.properties) 中的数据库连接与账号，门户位于 e 目录，管理入口为 admin/login.jsp。新增教师的初始口令已随机化，使用前需在本地重设。

建议使用隔离的 JDK 8、Tomcat 8.5 和 MySQL 5.7 环境。按文末清单补齐有权使用的依赖，将业务依赖放入 WEB-INF/lib。Servlet 和 JSP API 由容器提供。

若 Tomcat 使用 8080 端口，部署上下文设为 `/psychological`，访问 `http://localhost:8080/psychological/`。
请勿将本机数据库口令提交到仓库。

## 功能检查

用虚构账号发布测试文章并从门户查看，再创建一道测试题，检查答卷与题目关联。请勿录入真实咨询或心理测评数据。

## 原工程依赖清单

下列文件名从原工程提取，仅用于定位依赖，不包含二进制文件。旧工程可能同时保留同一组件的多个版本，部署前请核对兼容性。

~~~text
c3p0-0.9.5.2.jar
com.springsource.net.sf.cglib-2.2.0.jar
com.springsource.org.aopalliance-1.0.0.jar
com.springsource.org.aspectj.weaver-1.6.8.RELEASE.jar
commons-dbcp2-2.4.0.jar
commons-dbutils-1.7.jar
commons-fileupload-1.2.1.jar
commons-io-1.3.2.jar
commons-logging-1.1.3.jar
commons-pool2-2.4.3.jar
jcommon-1.0.13.jar
jfreechart-1.0.10.jar
json-lib-2.2.1-jdk15.jar
json_simple-1.1.jar
jsqlparser-0.9.5.jar
junit-4.9.jar
log4j-1.2.17.jar
mchange-commons-java-0.2.12.jar
mybatis-3.4.6.jar
mybatis-spring-1.3.2.jar
mysql-connector-java-5.1.37-bin.jar
pagehelper-5.1.7.jar
persistence-api-1.0.jar
simple-dev1.01.jar
spring-aop-4.0.0.RELEASE.jar
spring-aspects-4.0.0.RELEASE.jar
spring-beans-4.0.0.RELEASE.jar
spring-context-4.0.0.RELEASE.jar
spring-core-4.0.0.RELEASE.jar
spring-expression-4.0.0.RELEASE.jar
spring-jdbc-4.0.0.RELEASE.jar
spring-orm-4.0.0.RELEASE.jar
spring-tx-4.0.0.RELEASE.jar
spring-web-4.0.0.RELEASE.jar
spring-webmvc-4.0.0.RELEASE.jar
taglibs-standard-impl-1.2.1.jar
taglibs-standard-spec-1.2.1.jar
~~~

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
