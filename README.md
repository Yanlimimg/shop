# 🛍️ Shop 微服务商城系统

[![Java](https://img.shields.io/badge/Java-17-orange.svg)](https://www.oracle.com/java/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.1.2-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-2022.0.3-blue.svg)](https://spring.io/projects/spring-cloud)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

## 📖 项目简介

Shop 是一个基于 Spring Cloud Alibaba 的微服务商城系统，采用前后端分离架构，集成了完整的电商业务流程。系统具备高可用、高并发、高扩展性等特性，为企业级应用提供了完整的解决方案。

## ✨ 核心特性

### 🏗️ 架构特性
- **微服务架构**: 基于Spring Cloud Alibaba，模块化设计
- **服务注册发现**: Nacos统一服务注册与配置管理
- **智能路由**: Spring Cloud Gateway API网关
- **负载均衡**: Ribbon客户端负载均衡
- **容错保护**: Sentinel流量控制与熔断降级
- **分布式事务**: Seata保证数据一致性

### 🔒 安全特性
- **身份认证**: Sa-Token权限认证框架
- **接口安全**: 签名验证、防重放攻击
- **数据加密**: AES-GCM加密传输
- **多因子认证**: 支持SMS、邮箱、TOTP等验证方式
- **动态权限**: 基于角色的访问控制(RBAC)
- **安全审计**: 完整的操作日志记录

### 📊 监控特性
- **链路追踪**: Zipkin + Sleuth分布式追踪
- **指标监控**: Prometheus + Grafana可视化监控
- **日志分析**: ELK Stack日志收集分析
- **健康检查**: Spring Boot Actuator健康监控
- **告警通知**: 实时监控告警机制

### 🚀 性能特性
- **缓存优化**: Redis + Caffeine多级缓存
- **消息队列**: RocketMQ异步处理
- **读写分离**: MySQL主从架构
- **限流熔断**: 防止服务雪崩
- **水平扩展**: 支持弹性伸缩

## 🏛️ 技术栈

### 后端技术栈
| 技术 | 版本 | 说明 |
|------|------|------|
| Java | 17 | 开发语言 |
| Spring Boot | 3.1.2 | 应用框架 |
| Spring Cloud | 2022.0.3 | 微服务框架 |
| Spring Cloud Alibaba | 2022.0.0.0-RC2 | 阿里云微服务组件 |
| Nacos | v2.2.3 | 服务注册与配置中心 |
| Sentinel | 1.8.6 | 流量控制 |
| Seata | 1.7.1 | 分布式事务 |
| MySQL | 8.0 | 关系型数据库 |
| Redis | 7.0 | 缓存数据库 |
| RocketMQ | 4.8.0 | 消息队列 |
| Elasticsearch | 8.8.0 | 搜索引擎 |
| Logstash | 8.8.0 | 日志收集 |
| Kibana | 8.8.0 | 可视化面板 |

### 前端技术栈
- Vue.js 3.x + TypeScript
- Element Plus UI框架
- Axios HTTP客户端
- Vue Router路由管理
- Pinia状态管理

## 📚 文档资源

为了更好地理解和学习本项目，我们提供了以下文档：

1. [系统架构图](SYSTEM_ARCHITECTURE.md) - 展示整个系统的架构设计和技术组件关系
2. [核心业务流程图](CORE_BUSINESS_FLOWS.md) - 描述主要业务流程的时序图
3. [技术栈概览](TECHNOLOGY_STACK.md) - 详细介绍项目使用的技术和各模块的技术细节

## 🏗️ 系统架构

```mermaid
graph TB
    subgraph "客户端层"
        Web[Web浏览器]
        Mobile[移动端]
        Mini[微信小程序]
    end

    subgraph "网关层"
        Gateway[API Gateway<br/>Spring Cloud Gateway]
    end

    subgraph "微服务层"
        User[用户中心<br/>user-center:8081]
        Product[商品中心<br/>product-center:8082]
        Order[订单中心<br/>order-center:8083]
        Payment[支付中心<br/>payment-center:8084]
        Message[消息中心<br/>message-center:8086]
        Marketing[营销中心<br/>marketing-center:8092]
        Admin[管理中心<br/>user-admin-center:8090]
        Seckill[秒杀中心<br/>seckill-center:9014]
        AI[AI中心<br/>ai-center:9006]
    end

    subgraph "基础设施层"
        Nacos[Nacos<br/>注册配置中心:8848]
        Redis[Redis<br/>缓存:6379]
        MySQL[MySQL<br/>数据库:3306]
        RocketMQ[RocketMQ<br/>消息队列:9876]
        Sentinel[Sentinel<br/>流量控制:8080]
    end

    subgraph "监控层"
        Prometheus[Prometheus<br/>指标收集:9090]
        Grafana[Grafana<br/>可视化:3000]
        Zipkin[Zipkin<br/>链路追踪:9411]
        ELK[ELK Stack<br/>日志分析]
    end

    Web --> Gateway
    Mobile --> Gateway
    Mini --> Gateway

    Gateway --> User
    Gateway --> Product
    Gateway --> Order
    Gateway --> Payment
    Gateway --> Message
    Gateway --> Marketing
    Gateway --> Admin
    Gateway --> Seckill
    Gateway --> AI

    User --> Nacos
    Product --> Nacos
    Order --> Nacos
    Payment --> Nacos
    Message --> Nacos
    Marketing --> Nacos
    Admin --> Nacos
    Seckill --> Nacos
    AI --> Nacos

    User --> Redis
    Product --> Redis
    Order --> Redis
    Payment --> Redis
    Message --> Redis

    User --> MySQL
    Product --> MySQL
    Order --> MySQL
    Payment --> MySQL
    Message --> MySQL

    Order --> RocketMQ
    Payment --> RocketMQ
    Message --> RocketMQ

    Gateway --> Sentinel
    User --> Sentinel
    Product --> Sentinel
    Order --> Sentinel

    User --> ELK
    Product --> ELK
    Order --> ELK
    Gateway --> ELK

    User --> Zipkin
    Product --> Zipkin
    Order --> Zipkin
    Gateway --> Zipkin

    User --> Prometheus
    Product --> Prometheus
    Order --> Prometheus
    Gateway --> Prometheus
    Redis --> Prometheus
    MySQL --> Prometheus
```

## 📁 项目结构

```
shop/
├── ai-center/                 # AI智能中心
├── api-gateway/               # API网关服务
├── biz-center/                # 业务中心
├── common/                    # 公共模块
├── frontend/                  # 前端项目
├── infrastructure-center/     # 基础设施中心
├── message-center/            # 消息中心
├── monitor-limit-center/      # 监控限流中心
├── order-center/              # 订单中心
├── payment-center/            # 支付中心
├── product-center/            # 商品中心
├── scheduler-center/          # 调度中心
├── seckill-center/            # 秒杀中心
├── user-admin-center/         # 用户管理中心
├── user-center/               # 用户中心
├── docker-compose.yml         # Docker编排文件
├── pom.xml                    # Maven主配置文件
├── nacos-config/              # Nacos配置中心文件
├── prometheus/                # Prometheus配置
├── logstash/                  # Logstash配置
├── istio/                     # Istio服务网格配置
├── k8s/                       # Kubernetes部署配置
└── docs/                      # 项目文档
```

## 🚀 快速开始

### 环境要求

- **JDK**: 17+
- **Maven**: 3.6+
- **Docker**: 20.10+
- **Docker Compose**: 2.0+
- **Node.js**: 16+ (前端开发)

### 1. 克隆项目

```bash
git clone https://github.com/your-org/shop.git
cd shop
```

### 2. 启动基础设施

```bash
# 启动所有中间件服务
docker-compose up -d

# 验证服务状态
docker-compose ps
```

### 3. 初始化数据库

```bash
# 进入MySQL容器
docker exec -it mysql-server mysql -u root -p

# 执行初始化脚本
source /docker-entrypoint-initdb.d/init.sql
```

### 4. 启动微服务

```bash
# 按顺序启动服务
# 1. 基础设施服务
mvn spring-boot:run -pl infrastructure-center

# 2. 注册中心服务
mvn spring-boot:run -pl user-center

# 3. 业务服务
mvn spring-boot:run -pl product-center
mvn spring-boot:run -pl order-center
mvn spring-boot:run -pl payment-center

# 4. API网关
mvn spring-boot:run -pl api-gateway
```

### 5. 启动前端

```bash
cd frontend
npm install
npm run dev
```

### 6. 访问系统

- **前端应用**: http://localhost:8080
- **API网关**: http://localhost:8095
- **Nacos控制台**: http://localhost:8848 (用户名/密码: nacos/nacos)
- **Sentinel控制台**: http://localhost:8080
- **Grafana监控**: http://localhost:3000 (用户名/密码: admin/admin)
- **Kibana日志**: http://localhost:5601

## 📋 服务端口分配

| 服务名称 | 端口 | 说明 |
|----------|------|------|
| api-gateway | 8095 | API网关 |
| user-center | 8081 | 用户中心 |
| product-center | 8082 | 商品中心 |
| order-center | 8083 | 订单中心 |
| payment-center | 8084 | 支付中心 |
| message-center | 8086 | 消息中心 |
| user-admin-center | 8090 | 用户管理中心 |
| marketing-center | 8092 | 营销中心 |
| seckill-center | 9014 | 秒杀中心 |
| ai-center | 9006 | AI中心 |
| scheduler-center | 9005 | 调度中心 |
| infrastructure-center | 8096 | 基础设施中心 |
| monitor-limit-center | 9016 | 监控限流中心 |

## 🔧 开发指南

### 开发环境设置

1. **IDE配置**
   - IntelliJ IDEA 2022+ 或 Eclipse 2022+
   - 安装Lombok插件
   - 配置JDK 17

2. **代码规范**
   - 遵循阿里巴巴Java开发规范
   - 使用EditorConfig统一编码风格
   - 提交前运行代码检查

### 添加新服务

1. **创建服务模块**
```bash
# 在项目根目录创建新模块
mkdir new-service-center
cd new-service-center
```

2. **配置pom.xml**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <parent>
        <groupId>org.example</groupId>
        <artifactId>shop</artifactId>
        <version>1.0.0</version>
    </parent>

    <artifactId>new-service-center</artifactId>
    <packaging>jar</packaging>

    <dependencies>
        <!-- 引入common模块 -->
        <dependency>
            <groupId>org.example</groupId>
            <artifactId>common</artifactId>
            <version>${project.version}</version>
        </dependency>
    </dependencies>
</project>
```

3. **添加Nacos配置**
在`nacos-config/`目录下创建`new-service-center.yml`

4. **注册服务到主pom.xml**
在根目录的`pom.xml`中添加新模块：
```xml
<modules>
    <!-- ... 其他模块 -->
    <module>new-service-center</module>
</modules>
```

### 数据库设计

- 使用MySQL 8.0
- 遵循数据库设计规范
- 支持读写分离
- 开启binlog用于数据同步

### API设计规范

- RESTful API设计
- 统一的响应格式
- 完整的错误码定义
- API版本控制

## 🔍 API文档

### 在线文档
启动服务后，可通过以下地址访问API文档：
- **Swagger UI**: http://localhost:{port}/swagger-ui.html
- **API文档**: http://localhost:{port}/v3/api-docs

### 主要接口

#### 用户中心 APIs
- `POST /api/user/register` - 用户注册
- `POST /api/user/login` - 用户登录
- `GET /api/user/info` - 获取用户信息
- `PUT /api/user/update` - 更新用户信息

#### 商品中心 APIs
- `GET /api/product/list` - 商品列表
- `GET /api/product/{id}` - 商品详情
- `POST /api/product` - 添加商品
- `PUT /api/product/{id}` - 更新商品

#### 订单中心 APIs
- `POST /api/order/create` - 创建订单
- `GET /api/order/list` - 订单列表
- `GET /api/order/{id}` - 订单详情
- `PUT /api/order/cancel/{id}` - 取消订单

## 📊 监控告警

### 应用监控

1. **健康检查**
   - 各服务健康状态: `http://localhost:{port}/actuator/health`

2. **指标监控**
   - Prometheus指标: `http://localhost:{port}/actuator/prometheus`
   - JVM信息: `http://localhost:{port}/actuator/info`

3. **日志监控**
   - 应用日志通过Logstash收集到Elasticsearch
   - Kibana可视化分析日志

### 基础设施监控

1. **Redis监控**
   - 连接数、内存使用、命中率等指标

2. **MySQL监控**
   - 连接池状态、慢查询、锁等待等

3. **消息队列监控**
   - 消息堆积、消费速率、错误消息等

### 告警配置

- **邮件告警**: 系统异常、服务宕机
- **短信告警**: 关键业务异常、支付失败
- **钉钉/企业微信**: 团队协作通知

## 🚀 部署指南

### Docker部署

1. **构建镜像**
```bash
# 构建所有服务镜像
mvn clean package -DskipTests
docker build -t shop/api-gateway ./api-gateway
docker build -t shop/user-center ./user-center
# ... 其他服务
```

2. **编排部署**
```bash
# 使用docker-compose部署
docker-compose -f docker-compose.prod.yml up -d
```

### Kubernetes部署

1. **准备K8s配置**
```bash
# 应用K8s配置
kubectl apply -f k8s/
```

2. **服务暴露**
```bash
# 创建Ingress
kubectl apply -f k8s/ingress.yml
```

### 生产环境配置

1. **配置优化**
   - JVM参数调优
   - 连接池配置
   - 缓存配置优化

2. **安全加固**
   - 修改默认密码
   - 配置HTTPS
   - 网络安全策略

3. **备份策略**
   - 数据库定时备份
   - 配置文件备份
   - 日志归档策略

## 🔧 故障排除

### 常见问题

1. **服务启动失败**
   - 检查Nacos连接配置
   - 确认数据库连接正常
   - 查看服务日志

2. **服务调用失败**
   - 检查服务注册状态
   - 确认网络连通性
   - 查看熔断状态

3. **性能问题**
   - 检查缓存配置
   - 监控JVM状态
   - 分析慢查询

### 日志分析

- **应用日志**: `/logs/application.log`
- **错误日志**: `/logs/error.log`
- **GC日志**: `/logs/gc.log`

### 调试技巧

1. **远程调试**
```bash
java -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005 -jar app.jar
```

2. **性能分析**
- 使用JProfiler进行性能分析
- Arthas在线诊断

## 🤝 贡献指南

### 开发流程

1. **Fork项目**
2. **创建特性分支**
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **提交代码**
   ```bash
   git commit -m "feat: add your feature"
   ```
4. **推送分支**
   ```bash
   git push origin feature/your-feature-name
   ```
5. **创建Pull Request**

### 代码规范

- 遵循阿里巴巴Java开发规范
- 提交前运行测试: `mvn test`
- 代码覆盖率不低于80%
- 通过SonarQube代码质量检查

### 分支管理

- `main`: 主分支，生产环境代码
- `develop`: 开发分支
- `feature/*`: 特性分支
- `hotfix/*`: 热修复分支

## 📄 许可证

本项目采用 [MIT License](LICENSE) 开源许可证。

## 👥 团队成员

- **项目负责人**: [Your Name]
- **架构师**: [Architect Name]
- **开发团队**: [Developer Team]
- **测试团队**: [QA Team]
- **运维团队**: [DevOps Team]

## 📞 联系我们

- **项目主页**: https://github.com/your-org/shop
- **问题反馈**: https://github.com/your-org/shop/issues
- **邮箱**: contact@shop-project.com
- **微信群**: 扫码加入开发者群

---

## 🎯 项目展望

### 短期目标 (6个月内)
- [ ] 完善基础电商功能
- [ ] 提升系统性能和稳定性
- [ ] 完善监控告警体系
- [ ] 优化用户体验

### 中期目标 (1年内)
- [ ] 引入AI推荐系统
- [ ] 支持多语言和国际化
- [ ] 移动端App开发
- [ ] 第三方平台集成

### 长期目标 (2-3年内)
- [ ] 微服务治理升级
- [ ] 云原生架构演进
- [ ] 大数据分析平台
- [ ] IoT设备接入

---

**⭐ 如果这个项目对你有帮助，请给我们一个Star！**