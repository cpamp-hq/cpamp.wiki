# CPA-Manager Usage Service Guide

This old CPA-Manager page has been replaced for CPA Manager Plus.

In CPA Manager Plus, the old **Usage Service** concept is now **Manager Server**.

Read:

* [Manager Server Guide](Manager-Server-Guide)
* [Docker Deployment](Docker-Deployment)
* [Migration from CPA-Manager](Migration-from-CPA-Manager)

Important change:

The old CPA-Manager workflow where CPA's own `/management.html` configured an external Usage Service URL is not supported in Plus. Use the Manager Server-hosted panel instead:

```text
http://<host>:18317/management.html
```

Full Docker/native mode logs in with the CPAMP admin key, not the CPA Management Key.
