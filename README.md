# Surge Modules

个人 Surge 模块合集。所有可直接导入 Surge 的模块统一放在 `modules/` 目录。

## 模块列表

### Apple TV Exit Node

用于 iPhone 上的 Surge，通过本地模块切换到 Apple TV 的 Tailscale Exit Node。

[查看模块](modules/Apple-TV-Exit-Node.sgmodule) · [Raw](https://raw.githubusercontent.com/ericzqh-tech/surge-apple-tv-exit-node/main/modules/Apple-TV-Exit-Node.sgmodule)

### Block iOS Update

屏蔽 Apple OTA 更新检测，仅包含以下两条规则：

- `DOMAIN,gdmf.apple.com,REJECT`
- `DOMAIN,mesu.apple.com,REJECT`

[查看模块](modules/Block-iOS-Update.sgmodule) · [Raw](https://raw.githubusercontent.com/ericzqh-tech/surge-apple-tv-exit-node/main/modules/Block-iOS-Update.sgmodule)

## 目录约定

后续新增 Surge 模块统一放入 `modules/`，并在本 README 中登记用途和 Raw 地址。
