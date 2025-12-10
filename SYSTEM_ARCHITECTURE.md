# Shop项目系统架构图

```mermaid
graph TB
    subgraph "客户端层"
        A[Web浏览器] --> B[移动端APP]
        B --> C[小程序]
    end

    subgraph "接入层"
        D[API网关<br/>api-gateway] --> E[Nginx负载均衡]
        E --> F[HTTPS终止]
    end

    subgraph "服务治理层"
        G[Istio服务网格] --> H[流量管理]
        H --> I[安全控制]
        I --> J[可观测性]
    end

    subgraph "核心业务服务层"
        K[user-admin-center<br/>用户管理中心] --> L[认证授权]
        L --> M[用户管理]
        M --> N[权限控制]
        
        O[product-center<br/>商品中心] --> P[商品管理]
        P --> Q[分类管理]
        Q --> R[库存管理]
        
        S[order-center<br/>订单中心] --> T[订单管理]
        T --> U[购物车]
        U --> V[订单处理]
        
        W[payment-center<br/>支付中心] --> X[支付处理]
        X --> Y[交易管理]
        Y --> Z[退款处理]
        
        AA[message-center<br/>消息中心] --> AB[邮件服务]
        AB --> AC[短信服务]
        AC --> AD[即时通讯]
        
        AE[ai-center<br/>AI中心] --> AF[智能推荐]
        AF --> AG[用户行为分析]
        AG --> AH[智能客服]
    end

    subgraph "基础设施服务层"
        AI[infrastructure-center<br/>基础设施中心] --> AJ[配置管理]
        AJ --> AK[限流规则]
        AK --> AL[路由配置]
        
        AM[monitor-limit-center<br/>监控中心] --> AN[系统监控]
        AN --> AO[告警管理]
        AO --> AP[性能分析]
    end

    subgraph "中间件层"
        AQ[Nacos<br/>服务注册发现] --> AR[配置中心]
        AS[RocketMQ<br/>消息队列] --> AT[异步处理]
        AU[Redis<br/>缓存/分布式锁] --> AV[会话存储]
        AW[MySQL<br/>关系数据库] --> AX[数据持久化]
    end

    subgraph "监控运维层"
        AY[ELK Stack<br/>日志分析] --> AZ[Elasticsearch]
        AZ --> BA[Logstash]
        BA --> BB[Kibana]
        
        BC[Prometheus<br/>指标收集] --> BD[指标存储]
        BD --> BE[Grafana<br/>可视化]
        
        BF[Zipkin<br/>链路追踪] --> BG[Jaeger<br/>分布式追踪]
    end

    subgraph "外部服务"
        BH[第三方支付] --> BI[支付宝/微信支付]
        BJ[短信服务商] --> BK[阿里云/腾讯云短信]
        BL[邮件服务商] --> BM[SMTP服务器]
    end

    %% 连接关系
    A --> D
    C --> D
    D --> G
    G --> K
    G --> O
    G --> S
    G --> W
    G --> AA
    G --> AE
    G --> AI
    G --> AM
    
    K --> AQ
    K --> AS
    K --> AU
    K --> AW
    
    O --> AQ
    O --> AS
    O --> AU
    O --> AW
    
    S --> AQ
    S --> AS
    S --> AU
    S --> AW
    
    W --> AQ
    W --> AS
    W --> AU
    W --> AW
    
    AA --> AQ
    AA --> AS
    AA --> AU
    AA --> AW
    
    AE --> AQ
    AE --> AS
    AE --> AU
    AE --> AW
    
    AI --> AQ
    AI --> AS
    AI --> AU
    AI --> AW
    
    AM --> AQ
    AM --> AS
    AM --> AU
    AM --> AW
    
    AS --> BH
    AS --> BJ
    AS --> BL
    
    J --> AY
    J --> BC
    J --> BF

    classDef serviceLayer fill:#4CAF50,stroke:#388E3C,color:white;
    classDef middlewareLayer fill:#2196F3,stroke:#0D47A1,color:white;
    classDef infraLayer fill:#FF9800,stroke:#E65100,color:white;
    classDef clientLayer fill:#9C27B0,stroke:#4A148C,color:white;
    classDef monitoringLayer fill:#F44336,stroke:#B71C1C,color:white;
    classDef externalLayer fill:#795548,stroke:#3E2723,color:white;
    
    class K,O,S,W,AA,AE,AI,AM serviceLayer;
    class AQ,AS,AU,AW middlewareLayer;
    class AY,BC,BF monitoringLayer;
    class A,B,C clientLayer;
    class BH,BJ,BL externalLayer;
```