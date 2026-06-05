# 二进制部署 CPA Manager Plus

本文介绍如何不使用 Docker，直接运行 CPA Manager Plus 原生二进制。

原生二进制模式仍然是 Manager Server mode：二进制会托管 `/management.html`，本地保存 SQLite 数据，并使用 CPAMP Admin Key 登录。它不是旧 CPA-Manager 的「给 CPA panel mode 外接 Usage Service」工作流。

---

## 前置要求

* CPA / CLI Proxy API 单独运行
* CPA Management API 已启用
* 你有 CPA Management Key
* CPAMP 数据目录需要持久化并备份
* 一个 CPA usage queue 只由一个 CPAMP Manager Server 消费

推荐 CPA：

```text
v7.1.39+
```

HTTP usage queue 最低要求：

```text
v6.10.8+
```

---

## 下载

从 Releases 下载对应平台包：

```text
https://github.com/seakee/CPA-Manager-Plus/releases
```

常见包名：

```text
cpa-manager-plus_<version>_linux_amd64.tar.gz
cpa-manager-plus_<version>_linux_arm64.tar.gz
cpa-manager-plus_<version>_darwin_amd64.tar.gz
cpa-manager-plus_<version>_darwin_arm64.tar.gz
cpa-manager-plus_<version>_windows_amd64.zip
cpa-manager-plus_<version>_windows_arm64.zip
```

Linux 查看架构：

```bash
uname -m
```

映射：

```text
x86_64  -> linux_amd64
aarch64 -> linux_arm64
arm64   -> linux_arm64
```

---

## 手动运行

macOS / Linux：

```bash
tar -xzf cpa-manager-plus_vX.Y.Z_linux_amd64.tar.gz
cd cpa-manager-plus_vX.Y.Z_linux_amd64
./cpa-manager-plus
```

Windows PowerShell：

```powershell
Expand-Archive .\cpa-manager-plus_vX.Y.Z_windows_amd64.zip -DestinationPath .
cd .\cpa-manager-plus_vX.Y.Z_windows_amd64
.\cpa-manager-plus.exe
```

打开：

```text
http://<host>:18317/management.html
```

如果没有配置 Admin Key，进程会在日志中输出一次生成的 `cmp_admin_...`。请立即保存。

---

## 数据位置

默认情况下，原生包会在二进制旁边创建：

```text
config.json
data/usage.sqlite
data/data.key
```

可通过环境变量覆盖：

```bash
USAGE_DATA_DIR=/var/lib/cpa-manager-plus ./cpa-manager-plus
```

或：

```bash
USAGE_DB_PATH=/var/lib/cpa-manager-plus/usage.sqlite ./cpa-manager-plus
```

需要备份：

```text
data/usage.sqlite
data/usage.sqlite-wal
data/usage.sqlite-shm
data/data.key
```

---

## Linux systemd 示例

安装到固定目录：

```bash
sudo mkdir -p /opt/cpa-manager-plus /var/lib/cpa-manager-plus
sudo cp -a cpa-manager-plus_vX.Y.Z_linux_amd64/* /opt/cpa-manager-plus/
sudo useradd --system --no-create-home --shell /usr/sbin/nologin cpa-manager-plus
sudo chown -R cpa-manager-plus:cpa-manager-plus /opt/cpa-manager-plus /var/lib/cpa-manager-plus
```

创建 `/etc/systemd/system/cpa-manager-plus.service`：

```ini
[Unit]
Description=CPA Manager Plus Manager Server
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=cpa-manager-plus
Group=cpa-manager-plus
WorkingDirectory=/opt/cpa-manager-plus
ExecStart=/opt/cpa-manager-plus/cpa-manager-plus
Restart=on-failure
RestartSec=3

Environment=HTTP_ADDR=0.0.0.0:18317
Environment=USAGE_DATA_DIR=/var/lib/cpa-manager-plus
# 推荐用环境文件或 secret manager 提供稳定密钥。
# Environment=CPA_MANAGER_ADMIN_KEY=replace-with-a-long-random-admin-key

[Install]
WantedBy=multi-user.target
```

启动：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now cpa-manager-plus
sudo systemctl status cpa-manager-plus
```

查看日志：

```bash
journalctl -u cpa-manager-plus -f
```

---

## 首次 setup

打开：

```text
http://<host>:18317/management.html
```

填写：

```text
Admin Key:          日志中的 cmp_admin_... 或你配置的 admin key
CPA URL:            http://127.0.0.1:8317、http://<cpa-host>:8317 或你的 CPA 地址
CPA Management Key: CPA remote-management.secret-key
```

setup 后，浏览器登录使用 CPAMP Admin Key。

---

## 升级

1. 停止原生进程。
2. 备份数据目录，包括 `data.key`。
3. 解压新包。
4. 复制 `config.json` 和 `data/`，或继续使用 `USAGE_DATA_DIR` / `USAGE_DB_PATH`。
5. 启动新二进制。

systemd 示例：

```bash
sudo systemctl stop cpa-manager-plus
sudo cp -a /var/lib/cpa-manager-plus /var/lib/cpa-manager-plus.backup.$(date +%Y%m%d%H%M%S)
sudo cp -a cpa-manager-plus_vX.Y.Z_linux_amd64/* /opt/cpa-manager-plus/
sudo systemctl start cpa-manager-plus
```

---

## 验证

```bash
curl http://127.0.0.1:18317/health
curl http://127.0.0.1:18317/usage-service/info
curl -H "Authorization: Bearer <CPAMP_ADMIN_KEY>" \
  http://127.0.0.1:18317/status
```

检查 `configured`、`collector.lastError`、`lastConsumedAt`、`lastInsertedAt` 和 `eventCount`。
