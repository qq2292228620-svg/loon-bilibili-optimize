# loon-bilibili-optimize

面向 iOS Loon 3.5+ 的 B 站（Bilibili）抗断流与 PCDN / MCDN 精准拦截插件。

## 插件订阅地址

```text
https://raw.githubusercontent.com/qq2292228620-svg/loon-bilibili-optimize/main/Bilibili_PCDN_Block.lpx
```

## 核心设计

- **全量 `REJECT-NO-DROP`**：防止 Loon 在 B 站客户端高频重试时自动升级为 `REJECT-DROP`（静默卡死 30 秒），确保 1～2ms 秒拒并让播放器立即回退官方 `upos-sz-mirror*` CDN。
- **覆盖裸 IP MCDN**：拦截 `:8000` / `:4480` 等端口上的裸 IP `/v1/resource/` 与非 80 PCDN 端口 `/upgcxcode/`，同时保留正常 `:80/upgcxcode/` 官方节点。
- **覆盖域名与 302 跳转 PCDN**：屏蔽 `mcdn.bilivideo.*`、`nexusedgeio.com`、`yirujs.com`、`szbdyd.com`、`upos-*-302*.bilivideo.com` 等已知 PCDN/MCDN 节点。
- **零脚本、免 MitM**：不触碰 `PlayViewUnite` 接口，与现有 B 站去广告插件零冲突。
- **本地 DNS 调度**：将 `*.bilivideo.com` 指向 `server:system`，避免公网 DoH 调度偏差。

## 配套 Loon 本地规则（当同时启用置顶 `Block_HTTPDNS.lpx` 时必配）

由于 Loon 本地 `[Rule]` 优先级高于置顶插件（`pin=true`），需在本地 `[Rule]` 顶部添加以下 2 条，避免 B 站 HTTPDNS 触发 `REJECT-DROP` 30 秒黑洞：

```ini
URL-REGEX,"^http:\/\/(?:\d{1,3}\.){3}\d{1,3}\/191607\/resolve\?",REJECT-NO-DROP
DOMAIN,httpdns.bilivideo.com,REJECT-NO-DROP
```
