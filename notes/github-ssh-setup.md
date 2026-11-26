# 本机 GitHub SSH 配置说明

## 背景

本机 `hosts` 文件中存在将 GitHub 相关域名指向 `127.0.0.1` 的条目（由 Steam++ / Watt Toolkit 加速器写入），且本机 443 端口被 `Steam++.Accelerator` 占用。

导致的结果：

| 协议 / 端口 | 现象 |
|---|---|
| SSH 22 端口（`github.com:22`） | `Connection refused`（被 hosts 拦截） |
| HTTPS 443（`github.com:443`） | 请求挂起超时（加速器不处理 Git 协议） |
| **SSH 443（`ssh.github.com:443`）** | **可用**（该域名不在 hosts 拦截列表中） |

因此本机采用 **SSH over 443**（GitHub 官方支持的连接方式）。

## 文件布局

所有 SSH 相关文件放在英文路径 `C:\dev\.ssh\`，避开中文用户名路径：

```
C:\dev\.ssh\
  ├── id_ed25519_github       # 私钥（勿外传）
  ├── id_ed25519_github.pub   # 公钥（已添加到 GitHub）
  ├── config                  # SSH 配置
  └── known_hosts             # 主机密钥记录
```

## config 内容

```
Host github.com
    HostName ssh.github.com
    Port 443
    User git
    IdentityFile C:/dev/.ssh/id_ed25519_github
    IdentitiesOnly yes
    UserKnownHostsFile C:/dev/.ssh/known_hosts

Host ssh.github.com
    HostName ssh.github.com
    Port 443
    User git
    IdentityFile C:/dev/.ssh/id_ed25519_github
    IdentitiesOnly yes
    UserKnownHostsFile C:/dev/.ssh/known_hosts
```

## 环境变量

必须设置用户级环境变量，让 git 使用指定配置文件：

```powershell
[Environment]::SetEnvironmentVariable("GIT_SSH_COMMAND", "ssh -F C:/dev/.ssh/config", "User")
```

设置后需重开终端生效。

## 验证

```powershell
# 应输出：Hi zve-lave! You've successfully authenticated...
ssh -F C:\dev\.ssh\config -T git@github.com

# 或（环境变量生效后）
ssh -T git@github.com
```

## 常见问题

| 报错 | 原因 | 解决 |
|---|---|---|
| `Connection refused`（22 端口） | hosts 拦截 + 未走 443 | 确认 `GIT_SSH_COMMAND` 已生效、重开终端 |
| `Host key verification failed` | 找不到 known_hosts 记录 | 确认 config 中 `UserKnownHostsFile` 指向 `C:/dev/.ssh/known_hosts` |
| `Permission denied (publickey)` | 公钥未添加到 GitHub | GitHub → Settings → SSH and GPG keys 添加 `id_ed25519_github.pub` |
| 请求挂起无响应 | 走了 HTTPS 或被加速器劫持 | 确认 remote 是 `git@github.com:...` 而非 `https://...` |

## 备份清单

换电脑或重装系统时需保存以下 4 个文件：

- `C:\dev\.ssh\config`
- `C:\dev\.ssh\id_ed25519_github`（保密）
- `C:\dev\.ssh\id_ed25519_github.pub`
- `C:\dev\.ssh\known_hosts`

公钥可在 GitHub 网页上重新查看，但**私钥丢失后必须重新生成并重新添加到 GitHub**。
