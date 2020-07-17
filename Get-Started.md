本系统的架构如图所示。
分为16个业务微服务、网关微服务Spring Cloud Gateway、网关负载均衡OpenResty、服务监控、服务中心Consul、MyCat 数据库中间件。其中16 个业务微服务、服务监控和Spring Cloud Gateway 都需要注册到Consul 中。Consul 和服务监控都会对微服务进行健康检查，Consul 检查服务健康主要是确保实例可用，把不可用的服务实例逐出实例列表。服务监控在监控页面发出通知、并向预设的通知方式中发送信息。
![总体架构](https://github.com/tusdasa/evaluation/blob/devel/doc/structure.png?raw=true)