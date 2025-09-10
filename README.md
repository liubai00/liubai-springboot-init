<div align="center">

# 🚀 SpringBoot 项目初始模板

[![Java](https://img.shields.io/badge/Java-17+-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.0+-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![MySQL](https://img.shields.io/badge/MySQL-8.0+-blue.svg)](https://www.mysql.com/)
[![Redis](https://img.shields.io/badge/Redis-6.0+-red.svg)](https://redis.io/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**基于 Java SpringBoot 的项目初始模板，整合了常用框架和主流业务的示例代码**

*快速开发，开箱即用* ✨

</div>

---

## 📋 目录

- [✨ 特性](#-特性)
- [🛠️ 技术栈](#️-技术栈)
- [🚀 快速开始](#-快速开始)
- [💾 数据库配置](#-数据库配置)
- [🔐 Redis 分布式登录](#-redis-分布式登录)
- [📁 项目结构](#-项目结构)
- [⚙️ 配置说明](#️-配置说明)
- [📖 API 文档](#-api-文档)
- [⚠️ 注意事项](#️-注意事项)
- [🤝 贡献](#-贡献)

---

## ✨ 特性

- 🎯 **开箱即用** - 集成常用框架，快速启动项目
- 🔒 **安全认证** - 基于 Redis 的分布式登录系统
- 📚 **API 文档** - 集成 Swagger，在线调试接口
- 🗄️ **数据持久化** - MySQL 数据库支持
- 🚀 **高性能** - Redis 缓存加速
- 📦 **模块化设计** - 清晰的项目结构

---

## 🛠️ 技术栈

| 技术 | 版本 | 描述 |
|------|------|------|
| ![Java](https://img.shields.io/badge/-Java-007396?style=flat-square&logo=java&logoColor=white) | 17+ | 编程语言 |
| ![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring&logoColor=white) | 3.0+ | 应用框架 |
| ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) | 8.0+ | 关系型数据库 |
| ![Redis](https://img.shields.io/badge/-Redis-DC382D?style=flat-square&logo=redis&logoColor=white) | 6.0+ | 内存数据库 |
| ![Swagger](https://img.shields.io/badge/-Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black) | 3.0+ | API 文档 |

---

## 🚀 快速开始

### 📋 前置要求

- ☕ Java 17+
- 🗄️ MySQL 8.0+
- 🔴 Redis 6.0+
- 🛠️ Maven 3.6+

### 🔧 安装步骤

1. **克隆项目**
   ```bash
   git clone <repository-url>
   cd liubai-springboot-init
   ```

2. **配置数据库**
   - 参考 [💾 数据库配置](#-数据库配置) 部分

3. **配置 Redis**
   - 参考 [🔐 Redis 分布式登录](#-redis-分布式登录) 部分

4. **启动项目**
   ```bash
   mvn spring-boot:run
   ```

5. **访问应用**
   - 🌐 应用地址: `http://localhost:8101`
   - 📖 API 文档: `http://localhost:8101/api/doc.html`

---

## 💾 数据库配置

### 1️⃣ 修改数据库配置

编辑 `application.yml` 文件中的数据库配置：

```yaml
spring:
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://localhost:3306/my_db
    username: your_db_username
    password: your_db_password
```

### 2️⃣ 执行数据库脚本

运行 `sql/create_table.sql` 中的 SQL 语句，自动创建数据库表结构。

### 3️⃣ 验证配置

启动项目后访问 `http://localhost:8101/api/doc.html` 查看 API 文档。

![Swagger API 文档](doc/swagger.png)

---

## 🔐 Redis 分布式登录

### 1️⃣ 配置 Redis 连接

修改 `application.yml` 中的 Redis 配置：

```yaml
spring:
  redis:
    database: 1
    host: localhost
    port: 6379
    timeout: 5000
    password: your_redis_password
```

### 2️⃣ 启用 Redis Session

配置 session 存储方式：

```yaml
spring:
  session:
    store-type: redis
```

### 3️⃣ 修改启动类

移除 `MainApplication` 类中的 Redis 排除配置：

**修改前：**
```java
@SpringBootApplication(exclude = {RedisAutoConfiguration.class})
```

**修改后：**
```java
@SpringBootApplication
```

---

## 📁 项目结构

```
liubai-springboot-init/
├── 📁 doc/                          # 文档资源
├── 📁 sql/                          # 数据库脚本
│   └── create_table.sql             # 建表语句
├── 📁 src/
│   ├── 📁 main/
│   │   ├── 📁 java/                 # Java 源码
│   │   │   └── com/example/springbootinit/
│   │   └── 📁 resources/            # 配置文件
│   │       ├── application.yml      # 主配置文件
│   │       └── application-example.yml  # 配置示例
│   └── 📁 test/                     # 测试代码
│       └── 📁 java/
├── 📄 README.md                     # 项目说明
└── 📄 pom.xml                       # Maven 配置
```

---

## ⚙️ 配置说明

### 📝 配置文件使用

1. **复制配置模板**
   ```bash
   cp src/main/resources/application-example.yml src/main/resources/application.yml
   ```

2. **更新敏感信息**
   - `datasource.username` - 数据库用户名
   - `datasource.password` - 数据库密码
   - `redis.password` - Redis 密码（如需要）

3. **环境变量管理**
   
   推荐在生产环境中使用环境变量：
   ```bash
   export DB_USERNAME=your_username
   export DB_PASSWORD=your_password
   export REDIS_PASSWORD=your_redis_password
   ```

---

## 📖 API 文档

项目集成了 Swagger UI，提供完整的 API 文档和在线测试功能。

- 🔗 **访问地址**: `http://localhost:8101/api/doc.html`
- 🧪 **在线测试**: 支持直接在浏览器中测试 API
- 📋 **接口文档**: 自动生成详细的接口说明

---

## ⚠️ 注意事项

> ⚠️ **安全提醒**

- 🔒 确保配置文件中不包含真实的敏感信息
- 🌍 生产环境请使用环境变量管理敏感数据
- 🔐 定期更新数据库和 Redis 密码
- 🛡️ 建议启用 HTTPS 和其他安全措施

> 💡 **开发建议**

- 📝 遵循项目代码规范
- 🧪 编写单元测试
- 📚 及时更新文档
- 🔄 定期更新依赖版本

---

## 🤝 贡献

欢迎贡献代码！请遵循以下步骤：

1. 🍴 Fork 本项目
2. 🌿 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 💾 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 📤 推送到分支 (`git push origin feature/AmazingFeature`)
5. 🔀 创建 Pull Request

---

<div align="center">

### 🌟 如果这个项目对您有帮助，请给个 Star！

**Made with ❤️ by [刘白]**

</div>