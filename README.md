# Surge Modules

个人 Surge 模块合集。所有可直接导入 Surge 的模块统一放在 `modules/` 目录。

## 模块列表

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

## 目录约定

后续新增 Surge 模块统一放入 `modules/`，并在本 README 中登记用途和 Raw 地址。
