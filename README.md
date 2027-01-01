# frank-toolkit

Frank 的个人工具箱：保存 AI 写的脚本、小工具和个人 skill，按用途分文件夹存放，在此维护。skill 备份仓库：[zhangfanhang/my-skills](https://github.com/zhangfanhang/my-skills)。

## 目录

- `skills/` — 个人 skill（AI 技能），在此维护
- `clash/` — Clash Mi / Mihomo 覆写脚本
  - `Clash_mi.js`：基于 [n0de-sudo/Perfect-Rules](https://github.com/n0de-sudo/Perfect-Rules) `Clash/Clash_mi.js` v1.7 优化。在 Clash Mi 中作为覆写脚本导入订阅即可。
    - PikPak 独立策略组（手动选地区），域名全后缀覆盖，DNS 走境外 DoH
    - Cloudflare 验证组：`*.cloudflare.com` 走独立组，DNS 走境外解析
    - dongpian.ai 走国内直连
    - DNS/TUN 优化：nameserver-policy geosite 前缀修复、fake-ip 198.18.0.1/16、去 fallback、find-process strict、MTU 1500、TUN mixed 栈

## 约定

- 每个工具一个文件夹，文件夹内放脚本和简要说明
- 脚本以能直接复制使用为准，不追求通用
