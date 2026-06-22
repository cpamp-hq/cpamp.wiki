# CPA Manager Plus 常见问题与解决方案

本文已按 CPA Manager Plus 重写。旧 CPA-Manager FAQ 中提到的「CPA panel mode 配置 External Usage Service」不适用于 Plus。

CPAMP 统计和监控能力应从 Manager Server 托管面板进入：

```text
http://<host>:18317/management.html
```

---

## 应该选择哪个部署模式？

| 目标 | 推荐模式 |
| --- | --- |
| 新部署 | Full Docker / Manager Server mode |
| 请求监控、历史统计、模型价格、别名、导入导出 | Full Docker / Manager Server mode |
| 只使用 CPA 自带面板，不需要 Manager Server 统计 | CPA panel mode |
| 不使用 Docker | 原生 Manager Server mode |

CPA panel mode 是有意限制的模式。它不配置 Manager Server，也不读取 Manager Server SQLite 数据。

---

## 只改了 CPA Panel Repository，为什么监控为空？

修改 CPA panel repository 只会改变 CPA 托管的前端页面。

请求监控和历史统计需要 Manager Server：

```bash
docker run -d \
  --name cpa-manager-plus \
  --restart unless-stopped \
  -p 18317:18317 \
  -v cpa-manager-plus-data:/data \
  seakee/cpa-manager-plus:latest
```

打开：

```text
http://<host>:18317/management.html
```

setup 填写：

```text
CPAMP Admin Key
CPA URL
CPA Management Key
```

不要再寻找旧的 External Usage Service 配置项。

---

## Full Docker 打开的是登录页，不是 setup

说明 Manager Server 已经配置过。

请使用 CPAMP Admin Key：

```text
cmp_admin_...
```

不要在 CPAMP 登录表单中使用 CPA Management Key。

如果 Admin Key 丢失，阅读 [重置管理员密钥](重置管理员密钥)。

---

## setup 默认 CPA 地址不符合环境

setup 表单中的默认 CPA 地址可能来自前端构建配置。

修复方式：

```text
1. 手动填写正确的 CPA 地址。
2. 使用 VITE_DEFAULT_CPA_BASE_URL=<your-cpa-url> 重新构建面板。
```

Docker Desktop 访问宿主机 CPA 常用：

```text
http://host.docker.internal:8317
```

同一个 Compose 网络常用：

```text
http://cli-proxy-api:8317
```

---

## 到底应该填哪个 key？

| 位置 | 使用的 key |
| --- | --- |
| CPAMP Full Docker / 原生登录 | CPAMP Admin Key |
| CPAMP 首次 setup 连接 CPA | CPA Management Key |
| CPA panel mode 登录 | CPA Management Key |
| 普通模型 API 请求 | CPA API Key |
| `GET /v1/models` | CPA API Key |
| setup 后的 CPAMP Manager Server API | CPAMP Admin Key |

不要混用这些 key。

---

## 请求监控为空

常见原因：

```text
1. CPA usage publishing 没启用
2. Manager Server 没配置完成
3. CPA URL 从 Manager Server 所在网络看不可达
4. CPA Management Key 错误
5. CPA 版本过旧
6. collector mode 和网络路径不匹配
7. 多个 Manager Server 消费同一个 CPA usage queue
8. Manager Server 停机超过 CPA queue retention
9. Poll interval 长于 queue retention window
```

检查 CPA usage publishing：

```yaml
usage-statistics-enabled: true
```

或通过 CPA Management API 启用：

```bash
curl -X PUT \
  -H "Authorization: Bearer <CPA_MANAGEMENT_KEY>" \
  -H "Content-Type: application/json" \
  -d '{"value":true}' \
  http://<cpa-address>:8317/v0/management/usage-statistics-enabled
```

检查 Manager Server 状态：

```bash
curl -H "Authorization: Bearer <CPAMP_ADMIN_KEY>" \
  http://<cpamp-host>:18317/status
```

重点字段：

```text
collector.lastError
lastConsumedAt
lastInsertedAt
eventCount
```

如果 `lastConsumedAt` 为空，说明 Manager Server 没消费到事件。检查 CPA URL、Management API、CPA 版本、usage publishing 和 collector error。

如果 `lastConsumedAt` 变化但 `lastInsertedAt` 不变，说明 SQLite 写入失败。检查磁盘空间、权限和 `/data` 挂载。

如果两者都变化但页面为空，检查浏览器筛选条件、时间范围、硬刷新页面，并验证 `/v0/management/usage`。

---

## `unsupported RESP prefix 'H'`

通常表示 RESP collector 连到了 HTTP endpoint。

RESP mode 必须直连 CPA API 端口，不能穿过普通 HTTP 反代。

推荐修复：

```text
USAGE_COLLECTOR_MODE=auto
```

使用 CPA `v6.10.8+` 的 HTTP usage queue，或使用当前推荐的 CPA `v7.1.39+`。

如果必须使用 RESP，CPA URL 应该是直连地址：

```text
http://cli-proxy-api:8317
```

不要使用公网 HTTPS 反代域名。

---

## 容器无法连接宿主机 CPA

Docker 容器里的 `127.0.0.1` 指容器自身。

如果 CPA 跑在 Linux 宿主机，CPAMP 跑在 Docker：

```bash
docker run -d \
  --name cpa-manager-plus \
  --restart unless-stopped \
  --add-host=host.docker.internal:host-gateway \
  -p 18317:18317 \
  -v cpa-manager-plus-data:/data \
  seakee/cpa-manager-plus:latest
```

然后使用：

```text
http://host.docker.internal:8317
```

在容器内测试：

```bash
docker exec -it cpa-manager-plus sh
wget -qO- http://host.docker.internal:8317/healthz
```

---

## Docker 重建后数据没了

通常是 `/data` 没挂载，或 Plus 启动到了新的空 volume。

正确：

```bash
-v cpa-manager-plus-data:/data
```

错误：

```bash
docker run seakee/cpa-manager-plus:latest
```

从旧 CPA-Manager 迁移时尤其要注意 volume 名：

```text
旧项目常见 volume: cpa-manager-data
Plus 示例 volume:   cpa-manager-plus-data
```

如果期望看到旧数据，应挂载旧 volume 或复制旧数据。

---

## 必须备份什么？

备份完整数据目录：

```text
usage.sqlite
usage.sqlite-wal
usage.sqlite-shm
data.key
```

`data.key` 用来解密已保存的 CPA Management Key。丢失后只能重新保存 CPA 连接。

---

## Manager Server 返回 401

setup 后，Manager Server 接口需要：

```text
Authorization: Bearer <CPAMP_ADMIN_KEY>
```

示例：

```bash
curl -H "Authorization: Bearer <CPAMP_ADMIN_KEY>" \
  http://<cpamp-host>:18317/status
```

```bash
curl -H "Authorization: Bearer <CPAMP_ADMIN_KEY>" \
  http://<cpamp-host>:18317/v0/management/config
```

CPA Management Key 不能用于 CPAMP Manager Server-only API。

---

## `/models` 返回 412

说明 Manager Server 尚未完成 setup。

打开：

```text
http://<cpamp-host>:18317/management.html
```

先完成 setup。

---

## 停机期间的 usage 为什么无法恢复？

CPA usage queue 是内存队列，保留时间有限。

默认：

```text
60 seconds
```

最大：

```text
3600 seconds
```

如果 Manager Server 停机超过保留窗口，通常无法从 CPA 恢复那段时间的数据。请保持 Manager Server 持续运行。

---

## CPA panel mode 缺少监控或模型价格

这是预期行为。

CPA panel mode 不使用 Manager Server analytics。需要这些功能时，请打开：

```text
http://<cpamp-host>:18317/management.html
```

监控、Dashboard、模型价格、API Key 别名、用量导入导出和服务端巡检都属于 Manager Server-hosted panel 功能。

---

## CPA 面板仍显示旧面板

确认 CPA 配置指向本项目：

```text
remote-management.panel-repo = https://github.com/seakee/CPA-Manager-Plus
```

如果新面板仍未加载，清理 CPA 缓存的面板文件，然后重新载入或重启 CPA：

```bash
rm static/management.html
```

如果开启了 `Disable Panel Auto Updates`，CPA 只有在缓存文件不存在时才会重新下载面板。

---

## 反代问题

阅读 [用同一个域名反代 CPA 与 CPA Manager Plus](Reverse-Proxy-CPA-and-CPA-Manager-Plus-with-the-Same-Domain-Chinese)。

核心规则：

```text
/management.html        -> CPAMP
/usage-service/*        -> CPAMP
/v0/management/*        -> CPAMP
/v1/*                   -> CPA
/backend-api/codex/*    -> CPA
OAuth callbacks         -> CPA
Fallback routes          -> CPA
```

CPAMP 管理路径使用 CPAMP Admin Key；`/v1/*` 使用普通 API Key。
