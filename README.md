# Surge Apple TV Exit Node

用于 iPhone 上的 Surge，通过本地模块一键切换到 Apple TV 的 Tailscale Exit Node。

## 使用方式

在 Surge 中安装此模块。平时停用模块，继续使用主配置原有的 Rule 分流；需要使用 Apple TV 出口时启用模块。保持 Surge 为 Rule 模式。

模块只负责切换流量规则，不重复定义 Tailscale 连接参数：

- 主配置的 `[Proxy]` 中保留 `Tailscale-Exit = tailscale, section-name=iphone-exit`。
- 主配置中保留对应的 `[Tailscale iphone-exit]` 段，包括交互式登录、设备名称、Exit Node 和 DNS 设置。
- Apple TV 端的 `[Tailscale appletv]` 配置继续留在 Apple TV 自己的配置中，不需要放进 iPhone 模块。

## 模块规则

启用模块后：

- `DOMAIN-SUFFIX,tailscale.com,DIRECT`：Tailscale 域名直连，避免控制连接进入自身 Exit Node。
- `192.168.0.0/16`：局域网地址直连。
- 其余 TCP/UDP 流量交给 `Tailscale-Exit`。
- Apple TV 收到流量后，再由 Apple TV 上的 Surge 规则执行分流。

停用模块后，恢复主配置原有的规则分流。

## 注意事项

本模块不包含 Tailscale auth key，也不包含任何 Tailscale 连接参数。当前配置中的 Apple TV Tailscale IPv4 为 `100.76.22.53`；如需更换出口设备，应在主配置对应的 `[Tailscale iphone-exit]` 段中同步修改 `exit-node` 和 `dns-server`，不要在模块中重复配置。

模块适用于已配置好 Surge Tailscale 策略、且 Apple TV 已批准为 Exit Node 的环境。首次使用请检查 Surge 日志和公网出口，确认控制连接正常后再日常启用。
