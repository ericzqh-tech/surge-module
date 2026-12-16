# Surge Apple TV Exit Node

用于 iPhone 上的 Surge，通过本地模块一键切换到 Apple TV 的 Tailscale Exit Node。

## 使用方式

在 Surge 中安装此模块。平时停用模块，继续使用原配置的 Rule 分流；需要使用 Apple TV 出口时启用模块。保持 Surge 为 Rule 模式。

模块启用后：
- `DOMAIN-SUFFIX,tailscale.com,DIRECT`：Tailscale 域名直连，避免控制连接进入自身 Exit Node。
- `192.168.0.0/16`：局域网地址直连。
- 其余 TCP/UDP 流量交给 `Tailscale-Exit`。
- Apple TV 收到流量后，再由 Apple TV 上的 Surge 规则执行分流。

## 重要配置说明

模块内的 Tailscale 策略段使用 iPhone 的独立设备身份：

- `hostname = iphone-surge`
- `exit-node = 100.76.22.53`
- `dns-server = 100.76.22.53`

其中 `100.76.22.53` 是原始部署中 Apple TV 的 Tailscale IPv4 地址。若复制到其他 Tailnet 或 Apple TV 设备，必须将 `exit-node` 和 `dns-server` 同时改为目标 Apple TV 的实际 Tailscale IPv4 地址。

不要公开分享 Tailscale auth key；本模块使用交互式登录（`interactive-login = true`），不包含 auth key。

## 文件

- [Apple-TV-Exit-Node.sgmodule](./Apple-TV-Exit-Node.sgmodule)

模块适用于已配置好 Surge Tailscale 策略、且 Apple TV 已批准为 Exit Node 的环境。首次使用请检查 Surge 日志和公网出口，确认控制连接正常后再日常启用。
