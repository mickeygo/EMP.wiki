 EMP （Enterprise Manager Platform），一套简单的基于 ASP.NET 的企业管理平台，集合了 .NET 许多常用的功能，可用来更高效地开发企业级系统。

**架构设计**  
*  采用 领域驱动设计（DDD）和 CQRS 设计思想  
*  基于 EDA（基于事件驱动）设计  
*  组件模块化
*  多租户功能

**框架流程**  
![DotPlatformArchitecture](https://www.processon.com/chart_image/5851e65be4b07ab5f2c01ac4.png)


**框架组织**  
![DotPlatformFunction](https://www.processon.com/chart_image/5850c118e4b07016a82f3d90.png)


**后端功能模块**
*  IoC 功能
*  AOP 功能
*  Unit of work 工作单元
*  EventBus 事件总线
*  基于 OWIN 的 Claim 身份验证功能
*  SMTP 邮件功能
*  基于 Memory 的缓存功能
*  扩展 -- 基于 EntityFramework 6 框架的仓储
*  扩展 -- 基于 Dapper 的轻量级 ORM 数据存储框架，可用于 MSSQL、MySQL、Oracle、SQLite 数据库
*  扩展 -- 基于 ASP.NET MVC 的封装 
*  扩展 -- 基于 ASP.NET WebApi 的封装 
*  扩展 -- 基于 ASP.NET WebApi OData 的封装 
*  扩展 -- 基于 SignalR 的即时通讯
*  扩展 -- 基于 RabbitMQ 的消息队列
*  扩展 -- 基于 NLog 组件的系统日志记录功能
*  扩展 -- Redis 的缓存功能
*  插件 -- Excel 2003/2007+ 上传/下载功能
*  插件 -- SAP RFC 功能


**前端功能模块**
*  基于 bootstrap 的响应式 UI 框架
*  datatables 组件
*  bootstrap 编辑器
*  基于 bootstrap 的 toastr 通知组件
*  ReactJs 框架
*  ......