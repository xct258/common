# 服务器操作约定（Termix）

本机不在用户内网，`192.168.50.0/24` 只能经 Termix（跑在 `192.168.50.4`）中转。
所有远程操作走 `termix` 命令，不要自己拼 WebSocket 请求；文件上传走 `termix upload`。

> **本机 Docker 优先**：当前 opencode 容器运行在 `o1-debian-1`，已挂载宿主 `/var/run/docker.sock`、`/usr/bin/docker` 和 Docker Compose 插件。对 o1 本机的 Docker 操作直接用本地 `docker`，不要绕 `termix run o1-debian-1 ...`。Termix 只用于其他主机（如 o1-debian-2、NAS、PVE）或确实需要远程 SSH 的场景。

- CLI：`~/.config/opencode/bin/termix`（`/usr/local/bin/termix` 已软链）
- 上传：`~/.config/opencode/bin/termix-upload`（`/usr/local/bin/termix-upload` 已软链）
- 令牌：`~/.termix-token`（600）。缺失时向用户要，不要写进任何仓库
- 面板：https://termix.xct258.top/

## 用法

```bash
termix ls                                   # 列 Termix 里登记的主机
termix ls --json                            # 同上，JSON（便于解析）
termix run <id|名称|IP> "<命令>"             # 已登记主机
termix run --cred <凭据id> <IP> "<命令>"      # 未登记主机（quick-connect，不改库）
termix run --trust <目标> "<命令>"            # 接受变更过的 host key（已设为默认做法）
termix upload <id|名称|IP> <文件> [目录] [名称] # 通过 File Manager 插件上传
```

环境变量：`TERMIX_TIMEOUT`（秒，默认 60）、`TERMIX_TRUST`（`1` 等价于始终 `--trust`）、
`TERMIX_PORT`、`TERMIX_USER`、`TERMIX_URL`、`TERMIX_TOKEN`、`TERMIX_TOKEN_FILE`。
命令走完整 PTY，支持多行、管道、`&&`；退出码等于远端命令的退出码（归一化到 0–255）。
连接在结束标记前断开（远端 `exit`/`reboot`、断网）会以退出码 1 结束并回显最后输出。

`termix upload` 走 Termix File Manager 插件（SFTP），不经过终端通道。目标主机需要
`openssh-sftp-server`；大于 2MB 的文件会自动按 512KB 分块，避免 Cloudflare 524。
上传速度受 Termix 服务器到目标主机的链路限制，大文件优先考虑局域网中转。

## 本机 Docker 与 Termix 的边界

- **o1 本机 Docker 操作**（`docker ps/exec/logs/images/compose` 等）：直接使用当前容器里的 `docker`，例如 `docker exec stream-archive ...`、`docker logs stream-archive`。不要用 `termix run o1-debian-1` 执行这些命令。
- **o1 宿主机文件操作**（`/home/xct258/...`）：优先 `docker exec` 使用容器已有挂载；不在挂载里的目录用临时 helper 容器处理：

  ```bash
  docker run --rm -v /home/xct258/docker/stream-archive:/home/xct258/docker/stream-archive \
    --entrypoint sh xct258/stream-archive:local-34ffaa2 -c 'cat /home/.../docker-compose.yml'
  ```

- **用 helper 容器运行 `docker compose`**：项目目录必须挂载到 helper 内**相同的绝对路径**，并同时挂载 `/var/run/docker.sock`、宿主 `/usr/bin/docker:/usr/local/bin/docker:ro` 和 `/usr/libexec/docker/cli-plugins:/usr/libexec/docker/cli-plugins:ro`。如果 helper 内路径与宿主机不同，compose 解析出的 bind mount 源路径会指向错误位置。
- **Termix 只用于远程主机**：o1-debian-2、NAS、PVE 等本机无法直接访问的机器，或者远程 SSH 命令 / `termix upload` 文件传输。
- **重启/重建容器前**必须先检查是否正在录制、压制或上传（`ffmpeg` / `biliup` / 任务状态）；正在运行时不要重启，等任务结束或安排延后。
- **长任务不要阻塞在 Termix 前台会话**：构建、下载、压测用 `setsid`/`nohup` 加日志，或本机 `docker` 后台执行；Termix 超时/断线会中断前台命令。

## 主机清单

不在本文件维护。每次先 `termix ls` 现查现用，id、名称、地址、分组、凭据都以面板为准，不要凭记忆或历史对话里的旧 id 直接执行。

## 硬性约定

1. **自动接受变更过的 host key。** `termix` 默认会拒绝并打印新旧指纹；遇到这种情况直接加 `--trust` 重试接受，不要停下来问，也不要只报告失败。也可以常驻设置 `TERMIX_TRUST=1`。首次见到的 key 同样自动接受（CLI 默认行为），不写库。
2. **不擅自改 Termix 配置。** 不建/删主机条目、不改凭据、不动插件，除非用户要求。只读优先。
3. **凭据明文不外泄。** 不要把 `quick-connect` 返回的 password/key 打印到对话或日志。
4. **破坏性命令先确认。** 删除、重启、改网络、升级固件前必须问。
5. 每次连接都会在 Termix 留审计日志，按管理员身份操作。
6. **本机 Docker 不走 Termix。** 当前 opencode 容器已挂载 o1-debian-1 的 docker.sock，对 o1 本机 Docker 一律直接用本地 `docker`；Termix 只用于其他主机或远程 SSH/文件上传。
7. **重启录制/处理容器前确认任务状态。** 有 encode/upload/录制在跑时先等完成，避免中断已进行数小时的任务。

## 环境事实（避免重复踩坑）

- 当前 opencode 容器运行在 o1-debian-1，挂载了宿主 Docker socket、docker CLI 和 compose 插件；本机 Docker 操作不需要也不应该绕 Termix。
- Termix WebSocket 只认 JWT：每次连接先 `POST /users/ws-ticket/api-key` 换 1 分钟票，CLI 已封装。
- API key 拿不到凭据明文（`/credentials/:id/secret` 404）；终端由服务端代取密码。
- OpenWrt/BusyBox：没有 `hostname`、`nproc`；用 `cat /proc/sys/kernel/hostname`、`grep -c ^processor /proc/cpuinfo`；包管理是 `apk`（25.x）。
- OpenWrt 根分区很小，注意 `df -h`；写文件前先确认剩余空间。
- 慢命令（`pvesm status`、`apt update`）显式加 `TERMIX_TIMEOUT=180`，并避免并行跑多条长命令。
- 交互式认证（TOTP/密码提示）CLI 会报 `需要交互式认证`，此时把情况告诉用户，不要硬试密码。

## 常用示例

```bash
termix ls                                            # 先查主机，再决定 id/名称
termix run <id|名称|IP> 'df -h -x tmpfs -x devtmpfs'
termix run <id|名称|IP> 'docker ps --format "{{.Names}}|{{.Status}}"'
termix run <pve主机> 'qm list; pvesm status'          # 虚拟机与存储
termix run <debian主机> 'systemctl --failed'
termix run --cred <凭据id> <IP> 'ubus call system board'
termix upload <id|名称|IP> ./firmware.img.gz /tmp     # 文件上传
```
