# loon-bilibili-optimize

面向 iOS Loon 3.5+ 的 B 站（Bilibili）抗断流、PCDN/MCDN 精准拦截与蜂窝免流去广告修复插件集合。

## 插件订阅地址

### 1. B 站 PCDN/MCDN 精准拦截
```text
https://raw.githubusercontent.com/qq2292228620-svg/loon-bilibili-optimize/main/Bilibili_PCDN_Block.lpx
```
- **全量 `REJECT-NO-DROP`**：杜绝 Loon 在高频重试下升级为 `REJECT-DROP`（30 秒黑洞），1～2ms 秒拒回退官方 `upos-sz-mirror*` CDN。
- **覆盖裸 IP MCDN + 域名/302 PCDN**：拦截 `:8000`/`:4480` 裸 IP `/v1/resource/`、`mcdn.bilivideo.*`、`nexusedgeio.com`、`yirujs.com`、`szbdyd.com`、`upos-*-302*.bilivideo.com` 等，保留正常 `:80` 官方 CDN。
- **本地 DNS 调度**：内嵌 `[Host]` 将 `*.bilivideo.com = server:system`，避免公网 DoH 调度偏差。

### 2. 哔哩哔哩去广告（免流修复版）
```text
https://raw.githubusercontent.com/qq2292228620-svg/loon-bilibili-optimize/main/Bilibili_remove_ads_tf_fix.lpx
```
- 基于 `kokoryh` / 可莉原版 `Bilibili_remove_ads.lpx`，**仅放行 `bilibili.app.view.v1.View/TFInfo`**，修复电信/联通等免流卡用户在蜂窝下因 `TFInfo` 被 Mock 返回空响应导致的反复重载 `PlayViewUnite`、URL 重复叠加 `&free_traffic=1` 与分片中断问题。
- 其余开屏、首页信息流、竖屏、评论区、暂停页（`PlayPause`）、结束页（`ViewEndPage`）、直播间去广告与空降助手功能 100% 保留。

## 配套 Loon 本地规则（当同时启用置顶 `Block_HTTPDNS.lpx` 时必配）

由于 Loon 本地 `[Rule]` 优先级高于置顶插件（`pin=true`），需在本地 `[Rule]` 顶部添加以下 2 条，避免 B 站 HTTPDNS 触发 `REJECT-DROP` 30 秒黑洞：

```ini
URL-REGEX,"^http:\/\/(?:\d{1,3}\.){3}\d{1,3}\/191607\/resolve\?",REJECT-NO-DROP
DOMAIN,httpdns.bilivideo.com,REJECT-NO-DROP
```
