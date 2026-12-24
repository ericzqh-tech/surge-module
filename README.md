# Network Modules

个人网络工具模块合集。各客户端版本统一放在 `modules/` 目录。

## Surge

### Apple TV Exit Node

用于 iPhone 上的 Surge，通过本地模块切换到 Apple TV 的 Tailscale Exit Node。

[查看模块](modules/Apple-TV-Exit-Node.sgmodule) · [Raw](https://raw.githubusercontent.com/ericzqh-tech/surge-module/main/modules/Apple-TV-Exit-Node.sgmodule)

### Block iOS Update

屏蔽 Apple OTA 更新检测，仅包含以下两条规则：

- `DOMAIN,gdmf.apple.com,REJECT`
- `DOMAIN,mesu.apple.com,REJECT`

[查看模块](modules/Block-iOS-Update.sgmodule) · [Raw](https://raw.githubusercontent.com/ericzqh-tech/surge-module/main/modules/Block-iOS-Update.sgmodule)

### Apple AI

托管 Apple Intelligence、Siri 及相关 Relay 域名规则。模块提供 `[Ruleset AppleAI]`，在主配置原规则位置引用：

```ini
RULE-SET,AppleAI,Proxies
```

[查看模块](modules/Apple-AI.sgmodule) · [Raw](https://raw.githubusercontent.com/ericzqh-tech/surge-module/main/modules/Apple-AI.sgmodule)

### Banking Apps Skip Proxy

建设银行、交通银行、买单吧、长沙银行跳过代理接管，采用 Surge `skip-proxy` 设置。

[查看模块](modules/Banking-Skip-Proxy.sgmodule) · [Raw](https://raw.githubusercontent.com/ericzqh-tech/surge-module/main/modules/Banking-Skip-Proxy.sgmodule)

## Shadowrocket

### Block iOS Update

屏蔽 Apple OTA 更新检测。

[查看模块](modules/Block-iOS-Update-Shadowrocket.sgmodule) · [Raw](https://raw.githubusercontent.com/ericzqh-tech/surge-module/main/modules/Block-iOS-Update-Shadowrocket.sgmodule)

## Stash

### Block iOS Update

Stash 原生 YAML 覆写文件，屏蔽 Apple OTA 更新检测。

[查看模块](modules/Block-iOS-Update-Stash.stoverride) · [Raw](https://raw.githubusercontent.com/ericzqh-tech/surge-module/main/modules/Block-iOS-Update-Stash.stoverride)

## 目录约定

新增模块按客户端原生格式放入 `modules/`，并在本 README 中登记用途和 Raw 地址。
