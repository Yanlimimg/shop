# Shop项目核心业务流程图

## 1. 用户注册与登录流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant G as API网关
    participant UC as 用户中心
    participant MC as 消息中心
    participant R as Redis
    participant M as MySQL

    U->>G: 发起注册请求
    G->>UC: 转发注册请求
    UC->>R: 验证验证码
    alt 验证码正确
        UC->>M: 保存用户信息
        UC->>MC: 发送欢迎消息
        MC->>MC: 邮件/短信通知
        UC-->>G: 返回注册成功
        G-->>U: 注册成功响应
    else 验证码错误
        UC-->>G: 返回验证失败
        G-->>U: 验证失败响应
    end

    U->>G: 发起登录请求
    G->>UC: 转发登录请求
    UC->>M: 验证用户凭证
    alt 凭证正确
        UC->>R: 生成并存储Token
        UC-->>G: 返回登录成功及Token
        G-->>U: 登录成功响应
    else 凭证错误
        UC-->>G: 返回登录失败
        G-->>U: 登录失败响应
    end
```

## 2. 商品浏览与搜索流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant G as API网关
    participant PC as 商品中心
    participant R as Redis
    participant M as MySQL
    participant ES as Elasticsearch

    U->>G: 请求商品列表/详情
    G->>PC: 转发请求
    PC->>R: 查询缓存
    alt 缓存命中
        R-->>PC: 返回缓存数据
        PC-->>G: 返回商品信息
        G-->>U: 响应商品数据
    else 缓存未命中
        PC->>M: 查询数据库
        M-->>PC: 返回商品数据
        PC->>R: 存储到缓存
        PC-->>G: 返回商品信息
        G-->>U: 响应商品数据
    end

    U->>G: 搜索商品
    G->>PC: 转发搜索请求
    PC->>ES: 查询搜索引擎
    ES-->>PC: 返回搜索结果
    PC-->>G: 返回搜索结果
    G-->>U: 响应搜索结果
```

## 3. 购物下单流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant G as API网关
    participant OC as 订单中心
    participant PC as 商品中心
    participant UC as 用户中心
    participant MC as 消息中心
    participant MQ as RocketMQ
    participant R as Redis
    participant M as MySQL

    U->>G: 提交订单
    G->>OC: 转发订单请求
    OC->>UC: 验证用户信息
    UC-->>OC: 返回用户信息
    OC->>PC: 验证商品信息和库存
    PC-->>OC: 返回商品和库存信息
    OC->>R: 锁定库存
    OC->>M: 创建订单记录
    OC->>MQ: 发送订单创建消息
    MQ->>MC: 订单创建通知
    MC->>MC: 发送订单确认消息给用户
    OC-->>G: 返回订单创建结果
    G-->>U: 响应订单创建结果
```

## 4. 支付处理流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant G as API网关
    participant PYC as 支付中心
    participant OC as 订单中心
    participant PC as 商品中心
    participant UC as 用户中心
    participant TP as 第三方支付
    participant MQ as RocketMQ
    participant M as MySQL

    U->>G: 发起支付请求
    G->>PYC: 转发支付请求
    PYC->>OC: 验证订单信息
    OC-->>PYC: 返回订单详情
    PYC->>UC: 获取用户信息
    UC-->>PYC: 返回用户信息
    PYC->>TP: 调用第三方支付
    TP-->>PYC: 返回支付结果
    alt 支付成功
        PYC->>M: 更新支付状态
        PYC->>MQ: 发送支付成功消息
        MQ->>OC: 通知订单中心
        OC->>PC: 更新商品销量
        OC->>MQ: 发送订单状态更新消息
        PYC-->>G: 返回支付成功
        G-->>U: 响应支付成功
    else 支付失败
        PYC->>M: 记录支付失败
        PYC-->>G: 返回支付失败
        G-->>U: 响应支付失败
    end
```

## 5. 消息通知流程

```mermaid
sequenceDiagram
    participant S as 服务
    participant MQ as RocketMQ
    participant MC as 消息中心
    participant E as 邮件服务商
    participant SM as 短信服务商
    participant WS as WebSocket

    S->>MQ: 发送消息事件
    MQ->>MC: 消费消息事件
    MC->>MC: 解析消息内容
    alt 邮件通知
        MC->>E: 调用邮件接口
        E-->>MC: 返回发送结果
    else 短信通知
        MC->>SM: 调用短信接口
        SM-->>MC: 返回发送结果
    else 实时通知
        MC->>WS: WebSocket推送
        WS->>U: 实时推送给用户
    end
    MC->>M: 记录消息日志
```

## 6. AI推荐流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant G as API网关
    participant AIC as AI中心
    participant UC as 用户中心
    participant PC as 商品中心
    participant R as Redis
    participant M as MySQL

    U->>G: 请求推荐商品
    G->>AIC: 转发推荐请求
    AIC->>UC: 获取用户行为数据
    UC-->>AIC: 返回用户信息
    AIC->>M: 查询用户历史行为
    M-->>AIC: 返回行为数据
    AIC->>AIC: AI模型计算推荐结果
    AIC->>PC: 获取推荐商品详情
    PC-->>AIC: 返回商品信息
    AIC->>R: 缓存推荐结果
    AIC-->>G: 返回推荐商品
    G-->>U: 响应推荐商品
```