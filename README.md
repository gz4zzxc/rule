# 网络规则与配置模板

## Clash 配置

Stash、Mihomo 和 OpenClash 可共用同一份配置。按以下顺序在本地拼接文件。

1. 选择 [完整版](Clash/config/base.yml) 或 [精简版](Clash/config/base_mini.yml) 作为基础配置。
2. 追加 [通用设置与 DNS](Clash/config/meta.yml)。
3. 追加 [订阅模板](Clash/config/proxy-providers.yml)，参考其中的注释示例填写自己的 `proxy-providers`。订阅地址和凭据仅保存在本地。

Stash 的 DNS 配置要求 iOS/tvOS 版 3.6+ 或 macOS 版 4.3+。离线恢复时可复用已有规则缓存，原生 Mihomo 使用 `rules/`，OpenClash 使用 `rule_provider/`。

## 过滤列表

- [AdGuard Home 过滤规则](ADG/ADFilter.txt) 仅适用于 AdGuard Home。
- [IP 黑名单](ip-black-list.txt) 单独维护 IP 地址和 CIDR 网段。
