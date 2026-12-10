# Claude Desktop 接入 DeepSeek：LiteLLM 配置与运维

适用环境：当前 Mac 用户的 Claude Desktop、LiteLLM 和公司 Anthropic-compatible Gateway。仅供本机使用，不对局域网开放。

## 请求链路

```text
Claude Desktop
  → http://127.0.0.1:4000/v1/messages
  → LiteLLM：claude-sonnet-custom → deepseek-v4.1-flash
  → 原公司 Gateway（HTTPS 直连，Bearer 鉴权）
```

Claude Desktop 的 Gateway 模式会校验模型 ID，因此界面里填写 `claude-sonnet-custom`；LiteLLM 负责实际路由。别名只填在显示名称里不会生效。

## Claude Desktop 配置

在桌面端选择已配置的 **LiteLLM - DeepSeek** profile：

| 字段 | 值 |
| --- | --- |
| Gateway Base URL | `http://127.0.0.1:4000`（不加 `/v1`） |
| 鉴权方式 | Bearer |
| API Key | 当前 LiteLLM 本地 Key，与钥匙串里的本地 Key 一致 |
| Model ID | `claude-sonnet-custom` |
| Display name | `DeepSeek V4.1 Flash` |

原来的 **Default** profile 仍保留。如果桌面端没加载到新 profile，完全退出后重开，并确认选中了 **LiteLLM - DeepSeek**。

## 文件和密钥

| 用途 | 路径或名称 |
| --- | --- |
| LiteLLM 可执行文件 | `~/.venv/bin/litellm` |
| 实际生效的配置 | `~/.config/litellm/claude-desktop.yaml` |
| 用户级 LaunchAgent | `~/Library/LaunchAgents/com.chris.litellm.plist` |
| 服务日志 | `~/.config/litellm/launchd.log` |

YAML 的结构如下，真实上游地址已配置在本机文件中：

```yaml
model_list:
  - model_name: claude-sonnet-custom
    litellm_params:
      model: anthropic/deepseek-v4.1-flash
      api_base: https://<公司网关>/<原有路径前缀>

general_settings:
  master_key: os.environ/LLM_MASTER_KEY

litellm_settings:
  telemetry: false
```

登录钥匙串内有两条不同的凭据，账号为当前 macOS 用户：

| 钥匙串条目 | 环境变量 | 用途 |
| --- | --- | --- |
| `com.chris.litellm.master-key` | `LLM_MASTER_KEY` | 桌面端访问本机 LiteLLM；也是 Web UI 默认密码 |
| `com.chris.litellm.upstream` | `ANTHROPIC_AUTH_TOKEN` | LiteLLM 以 Bearer 方式访问公司网关 |

LaunchAgent 已有 `LLM_MASTER_KEY` 时沿用；否则从钥匙串读取。上游 Token 始终从钥匙串读取，同时清掉继承来的 `ANTHROPIC_API_KEY`，避免 LiteLLM 选错鉴权。凭据为空或读取失败会以状态码 78 退出。YAML、plist 和本文档都不保存明文凭据。

## 自启和日常操作

这是用户级服务：**登录 macOS 后启动**，进程退出后自动重启，不要求终端常开。不经过代理，只监听 `127.0.0.1:4000`。不要另外手动启动一个占用同一端口的 LiteLLM。

```zsh
service="gui/$(id -u)/com.chris.litellm"
plist="$HOME/Library/LaunchAgents/com.chris.litellm.plist"

# 查看服务状态
launchctl print "$service"
lsof -nP -iTCP:4000 -sTCP:LISTEN

# 重启（改 YAML、更新钥匙串凭据后）
launchctl kickstart -k "$service"

# 查看日志
tail -f "$HOME/.config/litellm/launchd.log"

# 从当前登录会话卸载；只杀进程会被 KeepAlive 拉起
launchctl bootout "$service"

# 重新加载；修改 plist 后也需要先卸载、再加载
launchctl bootstrap "gui/$(id -u)" "$plist"
```

如果刚卸载就加载报错，先确认旧服务已退出、端口已释放，再重试。若希望下次登录也不自启，先运行 `launchctl disable "$service"`，再执行 `bootout`；恢复时先 `launchctl enable "$service"`，再执行 `bootstrap`。

可用浏览器打开 [LiteLLM Web UI](http://127.0.0.1:4000/ui/)。默认用户名为 `admin`，密码是 **本地 master key**，不是公司网关 Token。

## 验证与排查

- **本机连接失败**：先查 `launchctl print`、端口和日志，确认桌面端 URL 没多拼 `/v1`。
- **本地 401**：确认桌面端填的是本地 Key；轮换本地 Key 时，钥匙串条目和桌面端配置要一起更新。
- **上游 401**：检查公司网关 Token 是否过期；在「钥匙串访问」更新 `com.chris.litellm.upstream`，再重启服务。不要用上游 Token 替换桌面端的本地 Key。
- **能列模型但无法对话**：`/v1/models` 只验证本机代理及鉴权，不证明上游推理成功。在桌面端新建会话，发送「只回复 OK」，收到完整回复才算端到端通过。

已验证：模拟网关下模型名改写、Bearer 鉴权和 SSE 转发正常；当前 LaunchAgent 可用，使用原本地 Key 请求模型列表返回 HTTP 200，无 Key 返回 401。真实网关的桌面端完整流式会话尚未验证。
