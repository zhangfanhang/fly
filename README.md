# fly

个人 Clash Mi / Mihomo 覆写脚本，基于 [n0de-sudo/Perfect-Rules](https://github.com/n0de-sudo/Perfect-Rules) 的 `Clash/Clash_mi.js` v1.7 优化。

## 优化点（2026-12-29）

- **PikPak 走美国**：新增 `PikPak` 策略组（与其他服务组一样手动选地区，需要美国时选美国），`mypikpak.com` / `pikpak.com` 规则置于 `GEOSITE,cn` / `GEOIP,cn` 之前。原版中 `api-drive.mypikpak.com` 会被 cn 规则命中走国内直连。
- **PikPak DNS 走境外**：`nameserver-policy` 为 PikPak 域名指定 Cloudflare / Google DoH，避免国内 DNS 把它解析到国内节点；同时加入 `fallback-filter` 域名列表。
- PikPak 域名后缀全覆盖：mypikpak.com/.net、pikpak.com/.io/.me、pikpakdrive.com、pickpackapp.com。

其余架构（地区组、服务组、远程规则集、DNS/TUN/嗅探）与原版一致。

## 使用

在 Clash Mi 中把 `Clash_mi.js` 作为覆写脚本导入订阅即可。
- **Cloudflare 验证组**：`*.cloudflare.com`（含 `challenges.cloudflare.com`）走独立「Cloudflare验证」组，默认跟随一键代理、可手动选地区；不单独添加具体站点域名。DNS 走境外解析。
