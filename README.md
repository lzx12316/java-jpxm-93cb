# java精品项目-基于ssm+shiro的超市进销存系统

> 🎓 **计算机毕业设计 · java精品项目-基于ssm+shiro的超市进销存系统**
>
> 本仓库只放**项目介绍 + 运行截图**（截图是站点带水印的原图，存在仓库 `images/` 里）。
>
> 👉 **完整可运行源码 / 数据库脚本 / 部署文档：[点我获取](https://geekcode.top/archives/java%E7%B2%BE%E5%93%81%E9%A1%B9%E7%9B%AE-%E5%9F%BA%E4%BA%8Essm-shiro%E7%9A%84%E8%B6%85%E5%B8%82%E8%BF%9B%E9%94%80%E5%AD%98%E7%B3%BB%E7%BB%9F?utm_source=github)**
>
> 💬 咨询微信：**ir9372**　|　🌐 更多项目：[极客代码 geekcode.top](https://geekcode.top/?utm_source=github)
>
> 📌 项目详情页：<https://geekcode.top/archives/java%E7%B2%BE%E5%93%81%E9%A1%B9%E7%9B%AE-%E5%9F%BA%E4%BA%8Essm-shiro%E7%9A%84%E8%B6%85%E5%B8%82%E8%BF%9B%E9%94%80%E5%AD%98%E7%B3%BB%E7%BB%9F?utm_source=github>


<table><td width="230" align="center"><a href="https://geekcode.top/?utm_source=github"><img src="images/06.jpg" alt="微信名片" width="220"></a><br><b>扫码加微信 ir9372</b></td><td valign="middle">📦 源码 = 项目介绍 + 全部运行截图 + 数据库 + 部署文档<br>👉 点上方任意截图，直接跳到 <b>极客代码 geekcode.top</b> 详情页</td></table>

---

<h1>java精品项目-基于ssm+shiro的超市进销存系统</h1>
<h2>项目概述</h2>
<p>本项目为“基于 SSM+Shiro 的超市进销存系统”，旨在解决中小型超市在商品采购、库存管理及销售过程中的数据孤岛与效率低下问题。系统核心功能涵盖商品信息的录入与维护、进货单据管理、库存实时盘点以及销售流水记录，通过数字化手段实现业务流程的闭环管控。适用人群主要为超市管理者、库管员及收银员，帮助其从繁琐的手工记账中解放出来，提升运营决策的准确性。技术架构上，项目采用 Spring Boot 作为基础框架，结合 MyBatis-Plus 进行高效的数据持久层操作，利用 Shiro 框架实现细粒度的权限控制与安全认证，前端页面渲染依托 Thymeleaf 模板引擎，整体构建了一个轻量级、高内聚且易于维护的企业级应用系统。</p>
<h2>技术架构</h2>
<p>本系统采用典型的 MVC 分层架构设计，后端基于 Spring Boot 框架，实现了快速开发与自动配置能力。数据访问层选用 MyBatis-Plus，它在 MyBatis 的基础上增强了 CRUD 操作，简化了 SQL 编写并提供了分页插件支持，显著提升了数据库交互效率。安全控制层集成 Apache Shiro，负责用户身份认证（Authentication）和授权（Authorization），确保只有具备相应权限的用户才能访问特定资源；同时引入 JWT（JSON Web Token）技术辅助无状态会话管理，增强系统的安全性与扩展性。视图层使用 Thymeleaf 模板引擎，实现了服务端 HTML 生成，保证了页面内容的动态渲染与安全性。此外，项目还引入了 Hutool 工具类库以简化日常开发中的通用逻辑处理，Lombok 用于减少样板代码，Spring AOP 用于处理日志记录等横切关注点。整个架构松耦合程度高，各模块职责清晰，便于后续的功能扩展与维护。</p>
<h2>功能模块</h2>
<p>根据提供的截图信息（系统运行界面1至5），本系统主要包含以下核心业务功能模块：</p>
<ol>
<li><p><strong>用户登录与认证模块</strong>
提供安全的入口机制，用户需输入账号密码进行身份验证。系统集成 Shiro 过滤器拦截未授权请求，确保只有合法用户方可进入系统主界面。</p>
</li>
<li><p><strong>首页仪表盘模块</strong>
展示关键业务指标概览，如今日销售额、待处理订单数、低库存预警商品数量等，为管理者提供直观的数据看板，支持快速掌握超市运营状态。</p>
</li>
<li><p><strong>商品信息管理模块</strong>
支持对超市所有在售商品进行全生命周期管理。功能包括新增商品条目、修改商品属性（名称、价格、分类、规格）、删除下架商品以及查询商品详情。该模块是进销存系统的基础数据支撑。</p>
</li>
<li><p><strong>进货管理模块</strong>
记录供应商供货流程。管理员可创建进货单，录入进货商品、数量、单价及总金额，并关联供应商信息。系统自动更新对应商品的库存数量，实现账实相符。</p>
</li>
<li><p><strong>销售管理模块</strong>
处理前台交易数据。支持录入销售单据，选择售出商品及数量，系统自动扣减库存并计算销售总额。该模块通常与收银环节紧密配合，确保每一笔交易均有据可查。</p>
</li>
<li><p><strong>库存查询与管理模块</strong>
提供实时的库存查看功能。用户可按商品类别或名称检索当前库存量，支持库存盘点调整功能，以便修正因损耗或错记导致的库存差异。</p>
</li>
</ol>
<p><em>注：由于上下文仅提供了通用运行界面截图，未明确区分前后台路由及具体菜单结构，上述模块基于“超市进销存”业务逻辑及可见界面元素推导得出。</em></p>
<h2>用户角色与权限</h2>
<p>基于 Shiro 框架的特性，系统设计至少包含两种典型角色以隔离操作权限：</p>
<ol>
<li><p><strong>超级管理员</strong></p>
<ul>
<li><strong>权限范围</strong>：拥有系统最高控制权。</li>
<li><strong>可访问功能</strong>：</li>
<li>用户管理：添加、编辑、禁用其他操作员账号。</li>
<li>角色分配：定义不同角色的权限集合。</li>
<li>全部业务模块：包括商品、进货、销售、库存的所有增删改查操作。</li>
<li>系统设置：配置基础参数，如税率、货币单位等。</li>
</ul>
</li>
<li><p><strong>普通操作员/店员</strong></p>
<ul>
<li><strong>权限范围</strong>：受限的业务操作权限。</li>
<li><strong>可访问功能</strong>：</li>
<li>销售管理：仅能执行销售录入和查询本人经手的销售记录。</li>
<li>库存查询：只能查看库存状态，无权直接修改库存数据（除非获得特殊授权）。</li>
<li>个人信息：修改自己的登录密码和个人资料。</li>
<li><em>不可访问</em>：用户管理、角色配置、进货审批、商品基础信息的新增与删除。</li>
</ul>
</li>
</ol>
<p><em>说明：具体角色划分依据 Shiro 的角色注解配置，实际部署时可根据企业需求细化权限粒度。</em></p>
<h2>项目特色与创新点</h2>
<ol>
<li><strong>安全性强化</strong>：采用 Shiro + JWT 的双重安全机制。Shiro 提供了成熟可靠的权限控制模型，而 JWT 实现了无状态的令牌验证，既保证了接口调用的安全性，又避免了传统 Session 模式下的服务器内存压力，适合分布式场景下的潜在扩展。</li>
<li><strong>开发效率优化</strong>：深度整合 MyBatis-Plus 与 Lombok。MyBatis-Plus 极大地减少了重复的 Mapper XML 文件和实体类 Getter/Setter 代码编写，使开发者能专注于业务逻辑本身；Hutool 工具库进一步封装了常用算法和时间处理逻辑，提升了代码的可读性和复用率。</li>
<li><strong>服务端渲染稳定性</strong>：选用 Thymeleaf 而非前后端分离方案，虽然在现代互联网应用中较少见，但在企业内部管理系统场景中，Thymeleaf 能提供更稳定的页面加载体验和更好的 SEO（尽管此系统无需对外SEO），且降低了前端独立部署的复杂度，适合中小规模团队快速交付。</li>
<li><strong>业务闭环设计</strong>：系统严格遵循“进-销-存”逻辑链条，任何销售行为必然触发库存扣减，任何进货行为必然触发库存增加，通过事务管理保证数据一致性，有效防止超卖或库存虚增现象。</li>
</ol>
<h2>部署环境</h2>
<p>为确保系统正常运行，需准备以下软件及硬件环境：</p>
<ol>
<li><strong>操作系统</strong>：Windows 10/11, Linux (CentOS 7+, Ubuntu 20.04+) 或 macOS。</li>
<li><strong>Java 运行环境</strong>：JDK 1.8 或 JDK 11（推荐 LTS 版本以保证兼容性）。</li>
<li><strong>数据库</strong>：MySQL 5.7 或 MySQL 8.0。需安装并启动服务，创建对应的数据库实例。</li>
<li><strong>构建工具</strong>：Maven 3.6+。用于依赖管理和项目打包。</li>
<li><strong>Web 服务器</strong>：内置 Tomcat（由 Spring Boot Starter Web 提供），无需单独安装外部容器。若生产环境建议配合 Nginx 做反向代理。</li>
<li><strong>浏览器</strong>：Chrome, Firefox, Edge 等主流现代浏览器（用于访问 Thymeleaf 渲染的前端页面）。</li>
</ol>
<p><em>注意：本项目不涉及 Node.js 环境，因为前端使用的是 Thymeleaf 服务端模板引擎，无需 npm 包管理或前端编译构建步骤。</em></p>
<h2>五、技术特性</h2>
<ul>
<li>服务端模板渲染（Thymeleaf）</li>
<li>使用 MyBatis-Plus 简化数据访问层开发</li>
<li>集成 Shiro 权限框架实现角色权限控制</li>
<li>采用 JWT Token 机制实现无状态认证</li>
</ul>
<h2>六、功能模块截图</h2>
<h3>前台用户端</h3>
<h4>系统运行界面1</h4>
<p><a href="https://geekcode.top/archives/java%E7%B2%BE%E5%93%81%E9%A1%B9%E7%9B%AE-%E5%9F%BA%E4%BA%8Essm-shiro%E7%9A%84%E8%B6%85%E5%B8%82%E8%BF%9B%E9%94%80%E5%AD%98%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/01.jpg" alt="系统运行界面1"></a></p>
<h4>系统运行界面2</h4>
<p><a href="https://geekcode.top/archives/java%E7%B2%BE%E5%93%81%E9%A1%B9%E7%9B%AE-%E5%9F%BA%E4%BA%8Essm-shiro%E7%9A%84%E8%B6%85%E5%B8%82%E8%BF%9B%E9%94%80%E5%AD%98%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/02.jpg" alt="系统运行界面2"></a></p>
<h4>系统运行界面3</h4>
<p><a href="https://geekcode.top/archives/java%E7%B2%BE%E5%93%81%E9%A1%B9%E7%9B%AE-%E5%9F%BA%E4%BA%8Essm-shiro%E7%9A%84%E8%B6%85%E5%B8%82%E8%BF%9B%E9%94%80%E5%AD%98%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/03.jpg" alt="系统运行界面3"></a></p>
<h4>系统运行界面4</h4>
<p><a href="https://geekcode.top/archives/java%E7%B2%BE%E5%93%81%E9%A1%B9%E7%9B%AE-%E5%9F%BA%E4%BA%8Essm-shiro%E7%9A%84%E8%B6%85%E5%B8%82%E8%BF%9B%E9%94%80%E5%AD%98%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/04.jpg" alt="系统运行界面4"></a></p>
<h4>系统运行界面5</h4>
<p><a href="https://geekcode.top/archives/java%E7%B2%BE%E5%93%81%E9%A1%B9%E7%9B%AE-%E5%9F%BA%E4%BA%8Essm-shiro%E7%9A%84%E8%B6%85%E5%B8%82%E8%BF%9B%E9%94%80%E5%AD%98%E7%B3%BB%E7%BB%9F?utm_source=github" title="查看完整源码"><img src="images/05.jpg" alt="系统运行界面5"></a></p>

---

## 获取完整源码

| 项目 | 说明 |
| --- | --- |
| 项目名 | java精品项目-基于ssm+shiro的超市进销存系统 |
| 运行截图 | 本文 5 张（站点带水印原图，仓库 `images/` 目录） |
| 完整源码 | [https://geekcode.top/archives/java%E7%B2%BE%E5%93%81%E9%A1%B9%E7%9B%AE-%E5%9F%BA%E4%BA%8Essm-shiro%E7%9A%84%E8%B6%85%E5%B8%82%E8%BF%9B%E9%94%80%E5%AD%98%E7%B3%BB%E7%BB%9F?utm_source=github](https://geekcode.top/archives/java%E7%B2%BE%E5%93%81%E9%A1%B9%E7%9B%AE-%E5%9F%BA%E4%BA%8Essm-shiro%E7%9A%84%E8%B6%85%E5%B8%82%E8%BF%9B%E9%94%80%E5%AD%98%E7%B3%BB%E7%BB%9F?utm_source=github) |
| 咨询微信 | **ir9372**（备注：jingpin-yuanma） |
| 更多项目 | [极客代码 geekcode.top](https://geekcode.top/?utm_source=github) |

> 需要源码、部署、改配置、跑不起来等问题，加微信 ir9372 沟通，说明项目名即可。
