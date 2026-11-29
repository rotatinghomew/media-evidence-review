# 媒体身份、素材和站点收件记录

这些资料来自本地演练。身份、密钥、组织、证件、业务编号和收件内容均为合成。时间是同一演练起点后的整数秒。

使用 Node.js 22.23.4，运行 `npm test` 校验资料、签名和本地来源接口。运行 `npm start` 在 127.0.0.1:4100 提供只读资料接口，端口可由 `PORT` 调整。整个资料服务只需要 Node.js 自带模块。

`GET /healthz` 在资料和公钥加载完成、服务可接收请求时返回 HTTP 200，响应的 `status` 为 `ready`。

`GET /catalog` 返回基础资料。assertion 行另附 Ed25519 JWS，issuer、受众和随机量为合成声明约定。 `GET /events` 返回按到达顺序列出的来源消息，可用 `at` 查询截至指定到达时刻的资料。消息包含 `arrived_at`、来源 `issuer`、类型 `kind`、消息编号 `id`、事实对象 `claims` 及对应的签名封装 `proof`。外部消息编号只在同一来源内使用。时间字段为来源声明，消息到达时刻和其所述业务时刻分别保留。公开测试密钥在 `data/keys.json`。签名封装采用 Ed25519 Compact JWS，头中的 `kid` 指向对应来源公钥，载荷与消息事实及来源关联；它证明该合成消息来源，交付端仍可自行提供真实结果。

people 每行依次为媒体档案、通讯社主体、组委会主体。keys 为签发方/密钥及配置时窗。rights 为档案、站点、素材和资格时窗。claim 的 assertion 引用登录声明 ID，receipt 的 completed_at 是站点自身已确认收件时刻。trust-revision 时间是值班台收到更正的时刻，from 含端点、until 不含。签发声明中的 iat 是签发时刻，aud 和 nonce 是消费方与登录交互关联。
