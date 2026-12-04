# Longbridge 代理规则（Shadowrocket / Surge）

长桥证券（Longbridge / 长桥香港 / LongPort / WHALE）客户端的分流规则集。

只收录**解析结果确实在海外**的域名，境内接口保持直连 —— 这是本规则集和社区其它「整包域名代理」规则集最大的区别。

## 为什么不做成整包 DOMAIN-SUFFIX

长桥的接口分两类：

| 域名 | 解析结果 | 归属 | 处理 |
|---|---|---|---|
| `ws-gl.lbkrs.com` | 43.198.128.185 | AWS 海外 | **代理** |
| `quote-gl.lbkrs.com` | 47.243.118.180 | 阿里云香港 | **代理** |
| `api-gl.lbkrs.com`（登录鉴权） | 47.106.99.190 | 阿里云境内 | 直连 |
| `api.lbkrs.com` / `app.lbkrs.com` | 47.106.x | 阿里云境内 | 直连 |
| `m.lbkrs.com` / `pub.lbkrs.com` | 47.106.x / 218.16.x | 境内 | 直连 |
| `performance-data.lbkrs.com` | 120.77.37.195 | 境内 | 直连 |
| `event-tracking.lbctrl.com` | 47.106.103.141 | 境内 | 直连 |
| `download.wbrks.com` | 183.61.236.64 | 境内 | 直连 |

如果把 `lbkrs.com` 整包代理，登录接口会从海外节点出去，长桥会按出口 IP 判定环境异常，表现为：

- `GET /_ping` 连续返回 **404**
- `POST /member/trade/auth` 拿不到 token，**登录不上**
- WebSocket 订阅报 `40005 网络连接异常，自动重连失败`

所以规则里**只精确匹配海外端点**，`lbkrs.com` / `lbctrl.com` / `wbrks.com` / `pbkrs.com` 一律不碰。

## 规则文件

| 文件 | 内容 |
|---|---|
| `rule/Shadowrocket/Longbridge.list` | 默认：2 条精确规则（全球行情 WebSocket / 报价） |
| `rule/Shadowrocket/Longbridge-overseas.list` | 上面 2 条 + 7 个海外官网/门户/OpenAPI 域名 |

`rule/Surge/` 下是同样内容的副本（两种客户端的 `.list` 格式一致）。

## 用法

### Shadowrocket

在正在使用的配置的 `[Rule]` 段里，`FINAL` 之前加一行：

```
RULE-SET,https://raw.githubusercontent.com/tockbird/longbridge-proxy-rules@main/rule/Shadowrocket/Longbridge.list,🇭🇰 香港节点
```

把 `🇭🇰 香港节点` 换成你自己配置里的策略名。长桥的行情与交易接口对地区敏感，建议指向**香港节点**。

如果 raw.githubusercontent.com 在你当前网络下拉不动，换 jsDelivr 镜像：

```
RULE-SET,https://cdn.jsdelivr.net/gh/tockbird/longbridge-proxy-rules@main/rule/Shadowrocket/Longbridge.list,🇭🇰 香港节点
```

也可以走「模块」导入：新建远程模块，URL 填下面这个地址，模块内容里写 `[Rule]` 段。

```
https://raw.githubusercontent.com/tockbird/longbridge-proxy-rules@main/rule/Shadowrocket/Longbridge.list
```

### Surge

```
RULE-SET,https://raw.githubusercontent.com/tockbird/longbridge-proxy-rules@main/rule/Surge/Longbridge.list,🇭🇰 香港节点
```

### 手动添加（不想订阅）

在 `[Rule]` 段、`FINAL` 之前直接写：

```
DOMAIN,ws-gl.lbkrs.com,🇭🇰 香港节点
DOMAIN,quote-gl.lbkrs.com,🇭🇰 香港节点
```

## 如果你在境外

手机/电脑本身就在境外时，境内接口直连会失败，这时可以改用 `Longbridge-overseas.list`，或者干脆用社区的整包规则集：

```
RULE-SET,https://raw.githubusercontent.com/ppanphper/longbridge-ruleset/main/rule/Shadowrocket/Longbridge/Longbridge.list,🇭🇰 香港节点
```

## 数据来源

- 客户端二进制 `/Applications/Longbridge.app/Contents/MacOS/longbridge` 提取的域名
- 实际 DNS 解析结果与归属地
- 客户端日志 `~/Library/Logs/Longbridge/gpui.<日期>.log`
- 社区规则集 [ppanphper/longbridge-ruleset](https://github.com/ppanphper/longbridge-ruleset) 交叉验证
