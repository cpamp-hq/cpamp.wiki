# CPA-Manager Usage Service 使用指南

这是旧 CPA-Manager 页面在 CPA Manager Plus wiki 中的兼容入口。

在 CPA Manager Plus 中，旧 **Usage Service** 概念已经演进为 **Manager Server**。

请阅读：

* [Manager Server 使用指南](Manager-Server-使用指南)
* [Docker 部署 CPA Manager Plus](Docker-部署-CPA-Manager-Plus)
* [从 CPA-Manager 迁移](从-CPA-Manager-迁移)

重要变化：

旧 CPA-Manager 中由 CPA 自带 `/management.html` 配置 external Usage Service URL 的工作流不适用于 Plus。请使用 Manager Server 托管面板：

```text
http://<host>:18317/management.html
```

Full Docker / 原生模式使用 CPAMP Admin Key 登录，不使用 CPA Management Key。
