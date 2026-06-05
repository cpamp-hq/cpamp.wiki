# 用同一个域名反代 CPA 与 CPA-Manager

这是旧 CPA-Manager 反代页在 CPA Manager Plus wiki 中的兼容入口。

请阅读当前文档：

* [用同一个域名反代 CPA 与 CPA Manager Plus](Reverse-Proxy-CPA-and-CPA-Manager-Plus-with-the-Same-Domain-Chinese)

关键变化：

* CPAMP 自己拥有的路径反代到 CPA Manager Plus。
* CPA API、OAuth callbacks、Codex API 和兜底路径反代到 CPA。
* Manager Server 管理路径使用 CPAMP Admin Key。
