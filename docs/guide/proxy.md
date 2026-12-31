# 节点、节点组和订阅

## 节点

在「节点 → 添加节点」里粘贴，支持三种格式：

| 格式 | 说明 |
|---|---|
| 分享链接 | 每行一个：`vless://`、`vmess://`、`trojan://`、`ss://`、`hysteria2://`（`hy2://`）、`tuic://`、`anytls://`、`socks://`、`ssr://`、`mierus://` |
| Clash / mihomo YAML | 整份配置、`proxies` 列表或单个节点都可以。还支持 naive、snell、ssh、hysteria、wireguard、tailscale，以及下面「仅 mihomo 能用的节点」 |
| sing-box JSON | 单个 outbound/endpoint、数组或整份配置（取代理类型的 outbound 及 `wireguard`/`tailscale` endpoint） |

批量导入要么全部成功，要么全部不导入：只要有一项转换失败，就整批拒绝，错误信息会指出是第几项。

为了安全，面板不会回显节点的密码、UUID、私钥这类凭据。修改节点名称不影响连接；要改连接参数，需要重新粘贴整个节点。

### 仅 mihomo 能用的节点

这些节点能导入和保存，但只在 mihomo 内核下生效，在 sing-box 下显示为不可用：

- 分享链接或 Clash YAML：SSR、Mieru、使用 XHTTP 传输或 VLESS 加密（`encryption`）的 VLESS；
- 只能用 Clash YAML：OpenVPN、MASQUE、ZeroTier、EasyTier、TrustTunnel、Sudoku、ShadowQUIC、GOST Relay。

YAML 的写法以 [mihomo 的示例配置](https://github.com/MetaCubeX/mihomo/blob/Meta/docs/config.yaml) 为准。XHTTP 链接的 `extra` 里有 `downloadSettings`（上下行分离）时不能导入，要改用 YAML。

### Tailscale 节点

Tailscale 节点在 **sing-box**、**sing-box (reF1nd)** 和 **mihomo** 三个内核下均可使用，支持通过 Clash YAML 或 sing-box JSON 导入。

**Clash YAML（出站访问，三内核通用）：**

```yaml
- name: 我的 Tailscale
  type: tailscale
  hostname: atom
  auth-key: tskey-auth-…
  udp: true
```

> 使用 Clash YAML 导入时请保留 `udp: true`，以便自动转换为三内核通用的节点格式；若未设置 `udp: true`，节点会以仅 mihomo 格式保存。

**sing-box JSON（支持子网路由与出口节点，与 AtomDNS 分流联动）：**

```json
{
  "type": "tailscale",
  "tag": "我的 Tailscale",
  "hostname": "atom",
  "auth_key": "tskey-auth-…",
  "accept_routes": true,
  "advertise_routes": ["192.168.1.0/24"],
  "advertise_exit_node": true
}
```

- **状态目录隔离与共享**：未手动指定 `state_directory`（YAML 为 `state-dir`）时，atom 会自动为每个新节点分配独立目录，删除节点后自动清理孤立状态目录。`sing-box` 和 `sing-box (reF1nd)` 共享状态目录（`/opt/atom/data/tailscale/<节点 ID>`，自定义相对路径也锚定在此目录下），因此在两者间切换时可保留同一台 Tailscale 设备身份、IP 与已批准的路由/出口节点；`mihomo` 则单独保存在 `/opt/atom/data/mihomo/` 下。自定义路径必须为安全的相对路径（不能以 `/` 开头或包含 `..`、`\`、`$`、`~`），不同节点不能使用同一个目录。旧版本以仅 mihomo 格式保存的节点仍保留原状态目录。
- **出站访问 Tailscale 网络**：
  - **用域名**：建一条规则，把 `ts.net` 后缀代理到包含这个节点的组，域名由 Tailscale 自己的 MagicDNS 解析；
  - **用 IP**：建一条规则，把目标 IP 网段 `100.64.0.0/10` 代理到这个组，并在主路由上把这个网段指向 atom（见 [安装和接入](install.md)）；
  - 要让普通网站也从 Tailscale 出去，再写上 `exit_node`（YAML 为 `exit-node`，填出口设备的 Tailscale IP）；不写时，Tailscale 网络以外的地址会连接失败。
- **子网路由与出口节点（仅 sing-box / sing-box (reF1nd)）**：
  - `advertise_routes` 宣告的内网网段直接走直连，不受普通端口规则劫持；不能包含默认路由（`0.0.0.0/0`、`::/0`）或非零主机位，暴露外网出口请使用 `advertise_exit_node: true`；
  - `advertise_exit_node: true` 时，来自 Tailscale 对端的 53 端口 DNS 请求会自动交由 AtomDNS 解析分流（代理域名返回 FakeIP 走规则分流，国内与直连域名直连），不能与 `exit_node` 同时启用。远端 Tailscale 设备只需选择此 Exit Node 即可生效，无需手动修改 DNS（注意避免在客户端或浏览器中启用会绕过 Exit Node 的外部 DoH）；
  - 出于安全隔离，所有 Tailscale 节点默认拒绝访问宿主机回环及未指定地址（`127.0.0.0/8`、`::1/128`、`0.0.0.0/8`、`::/128`）；未配置 `advertise_routes` 和 `advertise_exit_node` 的纯出站节点会拒绝所有入站流量。
- **禁用的宿主机相关字段**：`ssh_server`、`taildrop_directory`、`system_interface`、`system_interface_name`、`system_interface_mtu`、`system_interface_gso`、`inner_domain_resolver` 由 atom 管理或出于安全限制禁用，导入时会被拒绝。
- **切换内核行为**：从 `sing-box` / `sing-box (reF1nd)` 切换到 `mihomo` 时，Tailscale 节点仍保持生效（可继续出站访问），但 `advertise_routes` 和 `advertise_exit_node` 会暂时停用并在切换前提示确认；原配置完整保留，切回 sing-box 系列内核后自动恢复。

### 前置代理（链式代理）

手动节点可以指定「前置代理」，让该节点通过另一个手动节点或非兜底节点组中转连接（sing-box 生成 `detour`，mihomo 生成 `dialer-proxy`）。添加单个节点、批量导入节点或编辑节点时均可设置；不能形成循环引用。规则页的 dry-run 会展开并显示完整的链式路径。

## 节点组

| 类型 | 行为 | 内核 |
|---|---|---|
| 手动（selector） | 手动选择用哪个成员 | 两种都支持 |
| 自动测速（urltest） | 定时测速，自动选延迟最低的成员 | 两种都支持 |
| 故障转移（fallback） | 按顺序选第一个可用的成员 | 仅 mihomo |
| 负载均衡（load-balance） | 按策略把连接分到多个成员上 | 仅 mihomo |

- 组的成员可以是节点，也可以是其他组（不能循环引用）。
- **名称筛选**：给组设一个关键字或正则，比如 `香港` 或 `^(HK|香港)`。名称匹配的节点会自动加入，之后新增的节点也一样，不用逐个添加。
- **默认代理**是内置组，不能删除。新安装时导入的节点都在这个组里。
- 删除一个被规则引用的组时，面板会列出这些规则。确认删除后，这些规则改为代理到「默认代理」。

### 快捷创建

「节点组」页「+ 添加节点组」的下拉里有三种入口：

| 入口 | 用途 |
|---|---|
| 自定义创建 | 空白节点组，自己选类型、成员和名称筛选 |
| 按地区创建 | 勾选一个或多个地区（分亚太、北美、欧洲三类），自动生成组名和名称筛选正则，并显示每个地区能匹配到几个节点。选多个地区时合成一个组，正则用 `\|` 连接；整类选中时组名默认为「🌏 亚太节点」这类名称 |
| 按服务创建 | 勾选内置服务（如 Google、OpenAI、Netflix），建一个节点组，并默认「同时创建分流规则」：用这些服务在内置目录里的规则集，代理到这个新组。已经有规则的服务会标出来 |

建好的组和自定义创建的一样，之后可以随时修改。规则页也能按服务批量建规则，见 [规则 · 新建规则](rules.md#新建规则)。

### 兜底分组

兜底分组是一个固定为手动（selector）的内置组，允许改名但不能删除；成员默认并强制保留「默认代理」，新建的节点组不会自动加入，你可以按需勾选其他组、自建节点，或搭配订阅与正则名称筛选。以下流量都走它：

- 规则表没命中、国内外判断为国外的域名；
- 规则里写了「代理 → 兜底分组」的域名；
- 转发到 atom、但没有命中任何 IP 规则的真实 IP 连接。

兜底分组不能设为直连，也不能被其他组嵌套或用作前置代理。默认选中「默认代理」。

## 订阅（仅 mihomo）

在「节点 → 订阅」里添加机场的订阅地址。订阅由 mihomo 自己下载、缓存和做健康检查，atom 不转换订阅内容。可以设置：

- 更新间隔；
- 节点名称筛选（正则）；
- 下载时经过哪个手动节点（默认直连，适合订阅地址本身被墙的情况）；
- 下载时用的 User-Agent（有的机场按 UA 返回不同格式）。

节点组在「订阅」里选择从哪些订阅取节点，或者选「全部订阅」，以后新加的订阅也会自动包含。组的名称筛选同时作用于手动节点和订阅节点。

保存订阅时，atom 会确认 mihomo 已经加载出节点。下载失败、格式不兼容或筛选后一个节点都没有时，保存会被撤销。

## 两种内核

在「设置 → 代理」的「代理内核」里切换。节点、节点组、规则和端口两边共用。

| | sing-box | mihomo |
|---|---|---|
| 订阅 | 不支持 | 支持 |
| fallback、load-balance 组 | 不支持 | 支持 |
| 独立的 shadowtls 节点 | 支持 | 不支持 |
| SSR、Mieru、VLESS XHTTP 等[节点](#仅-mihomo-能用的节点) | 不支持 | 支持 |

切换前，面板会列出受影响的内容，确认后才执行：

- **mihomo → sing-box**：订阅节点暂时不可用，订阅设置保留，切回 mihomo 后恢复。每个 fallback、load-balance 组都要选择处理方式：转换为自动测速（永久修改），或删除。
- **sing-box → mihomo**：列出 mihomo 不支持的节点及原因。这些节点保留但不生效，切回 sing-box 后恢复。

切换时，atom 先校验新配置、启动新内核，确认它就绪后才停掉旧内核，失败会恢复原来的内核。切换后现有的代理连接会断开一次，客户端缓存的 FakeIP 需要重新查询。

## 解析节点域名用的 DNS

节点地址是域名时，代理内核要先解析出 IP 才能连。在「设置 → 代理」的「解析节点域名用的 DNS」里选：

- **一个上游组**（默认国内组）：内核把节点和订阅的域名发给 atom 本机的专用监听（`127.0.0.1:5335`），由它转给这个组。这条路只做转发，不经过规则、FakeIP、域名学习和查询日志，所以组里的 DoH、DoT、DoQ 上游也能用。组里不能有启用了「走代理」的上游，被选中的组也不能删除或改成走代理；
- **手动输入**：直接填一个地址，比如 `223.5.5.5` 或 `tcp://119.29.29.29`，内核直接问它；
- **＋ 新增分组**：当场新建一个上游组，建好后自动选中。

### 每个订阅单独设置（仅 sing-box (reF1nd)）

多个机场需要各用各的 DNS 时，在订阅的编辑窗口里设「解析订阅及节点的 DNS」，选项和上面一样，另有默认的「跟随全局」：

- 这个订阅的节点域名都用它解析；下载方式为直连时，订阅地址也用它解析。经手动节点下载时，订阅地址由那个节点解析；
- 选上游组时，atom 给这个组单独开一个本机监听（端口同上，地址是由组名算出的一个 `127.x.x.x`）。被订阅选中的组同样不能删除或改成走代理；
- 切换到 mihomo 或原版 sing-box 前，面板会列出设置了这一项的订阅。切换后这些订阅改用全局设置，原设置保留，切回 sing-box (reF1nd) 后恢复。

## 切换节点时自动断开连接

在「设置 → 代理」中可开关「切换节点时自动断开连接」（**默认关闭**，新安装及从旧版本升级均保持关闭）：

- 关闭时：切换手动节点组或兜底分组只影响新建立的连接，已有连接继续保持；
- 开启时：切换节点后自动关闭原节点上的既有连接（含经由该组的链式代理连接），不影响切换后新建立的连接。若同时存在大量旧连接且限时内未全部断开，面板会给出告警提示。
- 自动选择节点的组：sing-box 和 sing-box (reF1nd) 内核的 urltest 组、fallback 组在自动换节点时，同样会断开经由该组的既有连接；负载均衡组按连接分配节点，不受此项影响。mihomo 内核不支持自动换节点时断开连接，开关只对手动切换生效。
- 单个组可以单独设置：在节点组（含兜底分组）的编辑页设「节点切换断开连接」，可选「跟随全局」（默认）、「断开」、「不断开」，只影响这个组自己切换节点。分流规则、规则集等变动后是否断开旧连接，仍只看全局开关。
- 在 sing-box 系列内核上，存在跟随全局的 urltest 或 fallback 组时修改此项会重新加载代理内核，代理会短暂中断。

## 屏蔽代理域名的 QUIC

在「设置 → 代理」中可开关「屏蔽代理域名的 QUIC」（**默认关闭**），三个内核都有效。节点不支持 UDP，或者走 QUIC 的网站（HTTP/3）卡顿时可以打开：

- 开启后，局域网设备发往 FakeIP 网段 UDP 443 端口的新连接会被立即拒绝，浏览器改用 TCP（HTTP/2）；
- 只改 nft 规则，不重新加载内核。开启前已经建立的 QUIC 连接继续保持，断开后才改用 TCP；
- 国内直连网站的 HTTP/3 和其他 UDP 端口不受影响，但用 UDP 443 端口的代理域名（比如某些 VPN）会连不上；
- 真实 IP 的 QUIC 不受此项影响，可以用 [IP 规则](rules.md#ip端口和网络条件) 屏蔽 UDP 443；
- 降级到没有这个开关的旧版本之前，先关掉它并保存，否则旧版本读不了代理设置。

## 入站

在「入站」页添加入站，手机、电脑在外面就能连回家。三个内核都能用。

| 类型 | 端口 | 加密 |
|---|---|---|
| Shadowsocks | TCP 和 UDP | 有 |
| Hysteria2 | UDP | 有，自签证书 |
| VLESS（Vision） | TCP | 有，Reality 或自签证书 |
| AnyTLS、Trojan | TCP | 有，自签证书 |
| HTTP | TCP，不能转发 UDP | 没有 |
| SOCKS5 | TCP 和 UDP | 没有 |
| Mixed（HTTP 和 SOCKS5 共用一个端口） | TCP 和 UDP | 没有 |

- **端口**可以改，不能和 atom 已占用的端口或其他入站重复；
- **密码**留空自动生成（HTTP、SOCKS5 和 Mixed 除外），VLESS 用 UUID 代替密码。`2022-` 开头的 Shadowsocks 加密方式要求密码是固定长度的 Base64，改加密方式时会重新生成；
- **用户名**只有 HTTP、SOCKS5 和 Mixed 有。这三种的用户名和密码要一起填；都留空就不需要认证，能连上这个端口的设备都能用；
- **安全**只有 VLESS 有，默认 Reality：别人来探测这个端口，看到的是伪装域名那个真网站，客户端也不用允许不安全的证书。密钥自动生成，编辑入站时不变；
- **伪装域名**是 Hysteria2、AnyTLS、VLESS 和 Trojan 才有的，VLESS 留空为 `www.huawei.com`，其他三种留空为 `bing.com`，也可以填别的：
  - 用自签证书时可以随便填。证书按这个域名自动生成，改域名时会重新生成；客户端要允许不安全的证书（分享链接里已经带上域名和这个选项）；
  - 用 Reality 时要填真实存在、支持 TLS 1.3（X25519）的网站，比如 `www.apple.com`；`bing.com` 和 `www.bing.com` 不行。每次连接 atom 都会直连这个网站，atom 连不上它时，这个入站也连不上；
- **Brutal** 只有 Shadowsocks、VLESS 和 Trojan 有，见[多路复用和 Brutal](#多路复用和-brutal)，留空不启用；
- **对外地址**填家里的域名或公网 IP，只用来生成分享链接；不填就用打开面板的地址。

点「二维码」用手机客户端扫码，或者点「复制链接」，在客户端里导入。

HTTP、SOCKS5 和 Mixed 不加密，密码和内容在路上都能被看到，适合在内网或已经加密的网络里用；从公网连回家请用其他类型。经过路由器端口转发时，SOCKS5 和 Mixed 只有 TCP 能用。

atom 前面有路由器时，要在路由器上把端口转发到 atom；防火墙也要放行这个端口。双网卡网关接法下，入站端口不会在 WAN 口被拦截，启用后外网就能连；没有设密码的 HTTP、SOCKS5 和 Mixed 入站例外，只能从局域网连。用路由器端口转发时，不要转发没有设密码的端口，atom 拦不住。

连进来的流量这样走：

- 域名按规则分流，和局域网设备一样；
- 内网地址直连，所以默认可以访问家里的设备；
- 公网 IP 先匹配 IP 规则，没有命中的走兜底分组；
- atom 本机的回环地址（`127.0.0.1` 等）始终不能访问。

要限制某个入站，或者让它全部走某个出口，用规则里的 [入站条件](rules.md#入站条件)。「入站」页的「规则」一列显示用到这个入站的规则，还没有时可以点「创建规则」。

### 多路复用和 Brutal

Shadowsocks、VLESS 和 Trojan 入站都接受多路复用（`smux`、`yamux`、`h2mux`），不用设置，客户端打开就能用，不打开也照常能连。Hysteria2 和 AnyTLS 自带多路复用，不需要这个。

Brutal 按固定速率发送，丢包时不降速，适合丢包多的线路。启用步骤：

1. 在 atom 所在的机器上装 [tcp-brutal](https://github.com/HyNetworks/tcp-brutal) 内核模块（Linux 5.10 以上）；装在容器里时，模块要装在宿主机上。没有加载模块时，面板不让启用；
2. 在入站里填「Brutal 本机上传」和「本机下载」，按 atom 所在网络的实际带宽填，不要填大；
3. 在客户端打开多路复用和 Brutal。分享链接带不了这些参数，要手动加，以 mihomo 为例：

```yaml
smux:
  enabled: true
  protocol: h2mux
  max-connections: 1
  min-streams: 4
  brutal-opts:
    enabled: true
    up: 50 Mbps
    down: 50 Mbps
```

- `brutal-opts` 要写在 `smux` 里面，写在外面不起作用；
- 速率是每条连接的，`max-connections` 用 1，否则总速率会翻倍；
- 每个方向取两边填的较小值。客户端不是 Linux（比如手机）时，只有 atom 发给客户端的方向按 Brutal 发送；
- 入站没有启用 Brutal 或者模块没有加载时，打开了 Brutal 的客户端会连不上。升级系统内核后要确认模块还在。

Hysteria2 自带 Brutal，不需要内核模块，在客户端填上传和下载带宽就行。

## 不经过透明代理使用

atom 的 mixed 端口（默认 `7890`，HTTP 和 SOCKS5 共用）也按同一套规则分流，可以在单台设备或某个程序里直接设为代理。
