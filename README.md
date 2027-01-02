<div align="center">
  <img src="Image/hero.svg" alt="桃白簪花 · mihomo 覆写脚本与配置" width="100%">
</div>

# 桃白簪花

面向 **mihomo（Clash Meta）** 与 **Concord** 两套内核的配置整理方案：四份覆写脚本 + 两份成品配置，把机场订阅里的节点重新编排成结构清晰、开箱可用的策略组体系。

它的取舍只有两句话：

- **命名说人话** —— 策略组用服务名和地区名，面板里一眼能看懂，不用靠意象猜。
- **开关集中在一处** —— 脚本顶部的 `ruleOptionsEnable` 就是总控台，改一个 `true` / `false` 就能增删功能。

> 本仓库只提供配置与脚本，不提供、不存储、不分发任何订阅链接或节点信息。

> 脚本与配置取自 [AIsouler/MyClash](https://github.com/AIsouler/MyClash)（MIT 协议），本仓库仅替换了策略组图标。逐项出处见文末「来源与授权」，致谢见「特别鸣谢」，使用范围见「特别说明」。

---

## 它想解决的四件事

**一、节点一团乱麻**
订阅里几十上百个节点，名字长短不一、地区混杂、倍率不明。脚本会按识别规则把它们归入香港 / 日本 / 美国 / 新加坡 / 中国台湾等地区（韩国、英国、法国、德国、加拿大、澳大利亚、俄罗斯、印度、马来西亚默认不启用，可按需打开），再按倍率与住宅属性单独拆出低倍率、高倍率、家宽三组，剩下的收进「其他节点」；这些地区、倍率与家宽组统一归为节点策略组，可各自单独开关，输出节点名前还会清掉零宽等不可见字符，免得面板里看着别扭。

**二、DNS 被机场私有化**
越来越多机场用私有 DNS 解析自家节点域名，甚至用 hosts 把域名指到回环地址，普通覆写手段直接失效。脚本会接管节点域名的解析路径，避免解析失败或被导向劣质线路。

**三、国内外误判**
不少方案用「域名在国内就直连」兜底，遇到 CDN 与国内可用但域名在外的服务就出错。这里的兜底换成了 IP 判定，域名层只承担 DNS 分流，减少误走代理和误直连两头的问题。

**四、规则臃肿**
规则以 `rule-set` 形式按需拉取，只加载用得上的部分，启动快、内存占用低。

---

## 内核适配

同一套分流思路按内核做成两份实现。先用客户端的「设置 → 关于」或「核心状态」确认跑的是哪个内核，再挑对应的一列——两套文件不要混用。

| 内核 | 适用客户端 | 覆写脚本 | 成品配置 |
| --- | --- | --- | --- |
| mihomo | 绝大多数 mihomo 内核客户端 | [`mihomoScript.js`](Script/mihomoScript.js) / [`mihomoScriptLite.js`](Script/mihomoScriptLite.js) | [`mihomoConfig.yaml`](Config/mihomoConfig.yaml) |
| Concord | FlClash 新内核 | [`concordScript.js`](Script/concordScript.js) / [`concordScriptLite.js`](Script/concordScriptLite.js) | [`concordConfig.yaml`](Config/concordConfig.yaml) |

Concord 是 [FlClash](https://github.com/chen08209/FlClash) 换用的新内核，以 Rust 重写、直接读取 mihomo 配置，但并非所有参数都会被读取——有些写法会让整份配置被拒绝。所以 concord 版单独维护，已经剔除了它不认的键。

> 上表是文件位置，**不是订阅链接**。要导入到客户端，请取下方「[导入](#导入)」里对应内核那一段的链接。

导入步骤见下方「导入」一节；与 mihomo 的行为差异、告警含义等兼容性细节，见 **[FlClash（Concord 内核）兼容性说明](Docs/FlClashConcord.md)**。

---

## 四种用法

两个内核各有一套，用法一一对应，按你的内核挑一列即可。

| 用法 | mihomo | Concord | 适合谁 |
| --- | --- | --- | --- |
| 成品配置 · 全量 | `Config/mihomoConfig.yaml` | `Config/concordConfig.yaml` | 想直接导入就能用，不需要自动分组 |
| 覆写脚本 · 全量 | `Script/mihomoScript.js` | `Script/concordScript.js` | 有自己的机场订阅，希望节点自动归类 |
| 覆写脚本 · 精简 | `Script/mihomoScriptLite.js` | `Script/concordScriptLite.js` | 同上，但只保留常用分流，配置更短 |

成品配置为全量版（39 个策略组）；覆写脚本分全量与精简两档，分组逻辑一致，精简版分流组只保留 Google、AI、Telegram、Steam 与 AdBlock。全量版另有 8 个分流组（Cloudflare、Reddit、Line、PikPak、Crypto、PayPal、EHentai、Patreon）默认关闭，需要时在开关里打开。

---

## 策略组结构

**基础组**

| 组名 | 作用 |
| --- | --- |
| 默认代理 | 全局默认出口，分流组的默认落点 |
| 手动选择 | 手动指定具体节点 |
| 自动选择 / 智能选择 | mihomo 版按延迟自动测速择优；Concord 版用智能选择（Smart） |

**分流组（24 个，可逐个开关，其中 8 个默认关闭）**

FCM · YouTube · Google · AI · GitHub · Microsoft · Apple · Telegram · Steam · TikTok · Twitter · Meta · Netflix · Emby · Spotify · AdBlock（默认开）；Cloudflare · Reddit · Line · PikPak · Crypto · PayPal · EHentai · Patreon（默认关）

**地区组（14 个，韩国及新增 8 个默认不启用）**

香港 · 日本 · 美国 · 新加坡 · 中国台湾（默认开）；韩国 · 英国 · 法国 · 德国 · 加拿大 · 澳大利亚 · 俄罗斯 · 印度 · 马来西亚（默认关）

每个地区组可再分出「XX-自动选择」（mihomo 版）或「XX-智能选择」（Concord 版），也可以把手动选择组隐藏起来，只留下自动档。地区组也能单独关闭：关掉之后该地区的节点会并回「其他节点」，不再单独成组。

**倍率与属性组（3 个）**

低倍率节点 · 高倍率节点 · 家宽节点 —— 按节点标注的倍率与「住宅 / 原生 IP」字样自动归类，方便按成本取舍。

**收尾**

其他节点 · 漏网之鱼 · 直连 · GLOBAL。未命中任何规则的流量最终落到「漏网之鱼」。

---

## 图标体系

全部 52 枚图标为自制，统一 48 × 48 画布。其中 37 枚为符号图标：圆角方形底、桃粉渐变（`#F0A8C0 → #E58BA8`）、白色符号，成组摆放时颜色与造型统一；另有 15 枚地区旗帜（中国、香港、日本、美国、新加坡、中国台湾、韩国、英国、法国、德国、加拿大、澳大利亚、俄罗斯、印度、马来西亚）按 3:2 旗帜比例等比绘制：旗面本身即图标，不加底板、不透明留白，统一 44 × 29.33、圆角 4、极细描边界定白底旗面，因此在深色与浅色主题、44 px 与 24 px 各档下都清晰可辨。`Icons/svg/` 下是矢量原件，`Icons/png/` 是对应的 144 × 144 位图，给不认 SVG 的旧客户端兜底。

<table>
<tr>
<td align="center" width="14.28%"><img src="Icons/svg/Proxy.svg" width="44" height="44" alt="主控"><br><sub>主控</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Auto.svg" width="44" height="44" alt="自动"><br><sub>自动</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Smart.svg" width="44" height="44" alt="智能选择"><br><sub>智能选择</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Static.svg" width="44" height="44" alt="手动"><br><sub>手动</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/RoundRobin.svg" width="44" height="44" alt="负载均衡"><br><sub>负载均衡</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Stack.svg" width="44" height="44" alt="漏网之鱼"><br><sub>漏网之鱼</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/China.svg" width="44" height="44" alt="直连"><br><sub>直连</sub></td>
</tr>
<tr>
<td align="center" width="14.28%"><img src="Icons/svg/Global.svg" width="44" height="44" alt="全局"><br><sub>全局</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Server.svg" width="44" height="44" alt="自建"><br><sub>自建</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/HongKong.svg" width="44" height="44" alt="香港"><br><sub>香港</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Japan.svg" width="44" height="44" alt="日本"><br><sub>日本</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/America.svg" width="44" height="44" alt="美国"><br><sub>美国</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Singapore.svg" width="44" height="44" alt="新加坡"><br><sub>新加坡</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Taiwan.svg" width="44" height="44" alt="中国台湾"><br><sub>中国台湾</sub></td>
</tr>
<tr>
<td align="center" width="14.28%"><img src="Icons/svg/WorldMap.svg" width="44" height="44" alt="其他节点"><br><sub>其他节点</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Korea.svg" width="44" height="44" alt="韩国"><br><sub>韩国</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Available.svg" width="44" height="44" alt="低倍率"><br><sub>低倍率</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Airport.svg" width="44" height="44" alt="高倍率"><br><sub>高倍率</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Home.svg" width="44" height="44" alt="家宽"><br><sub>家宽</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Bypass.svg" width="44" height="44" alt="链式落地"><br><sub>链式落地</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/YouTube.svg" width="44" height="44" alt="YouTube"><br><sub>YouTube</sub></td>
</tr>
<tr>
<td align="center" width="14.28%"><img src="Icons/svg/Google.svg" width="44" height="44" alt="Google"><br><sub>Google</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/OpenAI.svg" width="44" height="44" alt="AI"><br><sub>AI</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/GitHub.svg" width="44" height="44" alt="GitHub"><br><sub>GitHub</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Microsoft.svg" width="44" height="44" alt="Microsoft"><br><sub>Microsoft</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Apple.svg" width="44" height="44" alt="Apple"><br><sub>Apple</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Telegram.svg" width="44" height="44" alt="Telegram"><br><sub>Telegram</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Twitter.svg" width="44" height="44" alt="Twitter"><br><sub>Twitter</sub></td>
</tr>
<tr>
<td align="center" width="14.28%"><img src="Icons/svg/Reddit.svg" width="44" height="44" alt="Reddit"><br><sub>Reddit</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Meta.svg" width="44" height="44" alt="Meta"><br><sub>Meta</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Line.svg" width="44" height="44" alt="Line"><br><sub>Line</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/TikTok.svg" width="44" height="44" alt="TikTok"><br><sub>TikTok</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Steam.svg" width="44" height="44" alt="Steam"><br><sub>Steam</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Netflix.svg" width="44" height="44" alt="Netflix"><br><sub>Netflix</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Spotify.svg" width="44" height="44" alt="Spotify"><br><sub>Spotify</sub></td>
</tr>
<tr>
<td align="center" width="14.28%"><img src="Icons/svg/Emby.svg" width="44" height="44" alt="Emby"><br><sub>Emby</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/PikPak.svg" width="44" height="44" alt="PikPak"><br><sub>PikPak</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Fcm.svg" width="44" height="44" alt="FCM"><br><sub>FCM</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Bitcoin.svg" width="44" height="44" alt="加密"><br><sub>加密</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/PayPal.svg" width="44" height="44" alt="PayPal"><br><sub>PayPal</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Patreon.svg" width="44" height="44" alt="Patreon"><br><sub>Patreon</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/EHentai.svg" width="44" height="44" alt="EHentai"><br><sub>EHentai</sub></td>
</tr>
<tr>
<td align="center" width="14.28%"><img src="Icons/svg/AdBlock.svg" width="44" height="44" alt="广告拦截"><br><sub>广告拦截</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Cloudflare.svg" width="44" height="44" alt="Cloudflare"><br><sub>Cloudflare</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/UnitedKingdom.svg" width="44" height="44" alt="英国"><br><sub>英国</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/France.svg" width="44" height="44" alt="法国"><br><sub>法国</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Germany.svg" width="44" height="44" alt="德国"><br><sub>德国</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Canada.svg" width="44" height="44" alt="加拿大"><br><sub>加拿大</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Australia.svg" width="44" height="44" alt="澳大利亚"><br><sub>澳大利亚</sub></td>
</tr>
<tr>
<td align="center" width="14.28%"><img src="Icons/svg/Russia.svg" width="44" height="44" alt="俄罗斯"><br><sub>俄罗斯</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/India.svg" width="44" height="44" alt="印度"><br><sub>印度</sub></td>
<td align="center" width="14.28%"><img src="Icons/svg/Malaysia.svg" width="44" height="44" alt="马来西亚"><br><sub>马来西亚</sub></td>
</tr>
</table>

---

## 导入

![五步完成导入](Image/import-guide.svg)

下面每条链接各占一行，每行右上角有独立的复制按钮，点一次只复制这一条，不会把两条一起粘进去。先按上面的「内核适配」确认内核，再取对应的一段。

### mihomo 内核

**成品配置 · 全量**

```
https://raw.githubusercontent.com/JokerXiaoMo/taobai-zanhua/main/Config/mihomoConfig.yaml
```

**覆写脚本 · 全量**（配合你自己的机场订阅使用）

```
https://raw.githubusercontent.com/JokerXiaoMo/taobai-zanhua/main/Script/mihomoScript.js
```

**覆写脚本 · 精简**（配合你自己的机场订阅使用）

```
https://raw.githubusercontent.com/JokerXiaoMo/taobai-zanhua/main/Script/mihomoScriptLite.js
```

### Concord 内核（FlClash 新内核）

**成品配置 · 全量**

```
https://raw.githubusercontent.com/JokerXiaoMo/taobai-zanhua/main/Config/concordConfig.yaml
```

**覆写脚本 · 全量**（扩展模式要切到「脚本模式」）

```
https://raw.githubusercontent.com/JokerXiaoMo/taobai-zanhua/main/Script/concordScript.js
```

**覆写脚本 · 精简**（扩展模式要切到「脚本模式」）

```
https://raw.githubusercontent.com/JokerXiaoMo/taobai-zanhua/main/Script/concordScriptLite.js
```

> 怎么选：成品配置直接导入即用；覆写脚本用于覆写你手上的机场订阅，请勿用它去覆写手写的配置。导入后记得关掉客户端的 DNS 覆写选项，否则 DNS 分流会被客户端接管，和配置里的设定打架。Concord 版还要求把「网络 → 覆写项」里的 DNS 与 TUN 覆写留空，细节见 [Concord 兼容性说明](Docs/FlClashConcord.md)。

---

## 开关一览

所有开关都在脚本顶部的 `ruleOptionsEnable` 里。

| 开关 | 默认 | 作用 |
| --- | --- | --- |
| 手动选择 | 开 | 是否生成手动选择组 |
| 自动选择 / 智能选择 | 开 | mihomo 版是否生成自动测速组；Concord 版是否生成智能选择组 |
| 极简国内外分流模式 | 关 | 只留一个出口，其余组一律不生成 |
| 生成地区自动选择组 / 生成地区智能选择组 | 开 | 每个地区额外生成「XX-自动选择」（mihomo 版）或「XX-智能选择」（Concord 版） |
| 隐藏地区手动选择组 | 关 | 把地区手动组藏起来，只看自动档 |
| 合并订阅时区分节点组 | 关 | Bettbox 合并订阅时给节点组名追加配置名称，避免不同配置的节点组互相覆盖 |
| 生成高低倍率组 | 开 | 生成低倍率 / 高倍率组 |
| 生成家宽节点组 | 开 | 生成家宽（住宅 / 原生 IP）组 |
| 分流组添加所有节点 | 关 | 分流组是否直接挂全部节点，而非只引地区组 |
| 过滤低倍率节点 | 关 | 从订阅中剔除低倍率节点 |
| 过滤高倍率节点 | 关 | 从订阅中剔除高倍率节点 |
| 过滤非地区节点 | 开 | 剔除识别不出地区的节点 |
| 屏蔽代理 QUIC 流量 | 关 | 拦截发往非国内目标的 443/UDP，避免 QUIC 绕过分流 |
| 代理 IPV4 优先 | 关 | 节点统一走 IPv4 |
| 代理 IPV6 优先 | 关 | 节点统一走 IPv6（与 IPv4 优先互斥） |
| 链式代理 | 关 | 自定义节点作为落地，经中转组转发 |

24 个分流组各自也有独立开关，按需关掉不用的即可，规则里对应的条目会一起消失。

---

## 目录

```
.
├── Config
│   ├── mihomoConfig.yaml           mihomo 全量版配置，39 个策略组
│   └── concordConfig.yaml          Concord 全量版配置，39 个策略组
├── Script
│   ├── mihomoScript.js             mihomo 全量版覆写脚本
│   ├── mihomoScriptLite.js       mihomo 精简版覆写脚本
│   ├── concordScript.js            Concord 全量版覆写脚本
│   └── concordScriptLite.js        Concord 精简版覆写脚本
├── Docs
│   ├── FlClashConcord.md           FlClash（Concord 内核）兼容性说明
│   └── DNSProcessingFlow.md        DNS 处理流程说明
├── Icons
│   ├── svg                         52 枚矢量图标
│   └── png                         144 × 144 位图，供旧客户端使用
├── Rules                           少量随仓库分发的规则文件
├── Image                           文档示意图（矢量，本项目自绘）
├── Test                            脚本的测试用例
└── LICENSE
```

---

## 常见问题

**节点名怎么变了？**
脚本会按识别结果重写节点名，把地区和倍率标进名字里，这样分组和排序才有依据。原文会保留在客户端的原始订阅里。

**订阅更新之后要重新导入吗？**
不用。配置或脚本本身在客户端里点一次「更新」就会拉取，订阅的变化在下一次覆写时自动生效。

**图标在客户端里不显示？**
图标通过 `Icons/svg/` 的直链加载，需要客户端能联网访问。若使用的是不认 SVG 的客户端，可以换用 `Icons/png/` 下的同名片。

**为什么强调关掉 DNS 覆写？**
本方案把 `nameserver-policy`、`direct-nameserver`、`fake-ip-filter` 都写进了配置，客户端再用自己的 DNS 覆写会盖掉这些设定，导致国内域名被送出国、国外域名被直连。

**FlClash 导入后报配置错误或部分功能不生效？**
新版 FlClash 已换成 Concord 内核，它不读取 mihomo 的一部分参数，混用会直接报错。先确认内核，再换用 `concordConfig*.yaml` / `concordScript*.js` 那一套，两套文件不要混用。

---

## 来源与授权

- 脚本与配置的原始实现来自 [AIsouler/MyClash](https://github.com/AIsouler/MyClash)，以 MIT 协议发布。本仓库是该实现的镜像维护版本，`LICENSE` 保留原作者的版权声明。
- 52 枚图标、`Image/` 下的示意图，以及本文档的文字，均为本项目原创，随仓库一同以 MIT 协议提供。
- 仓库内不含任何客户端截图、他人图片或第三方素材；示意图全部是矢量自绘。
- 可自由使用、修改、再分发，保留 `LICENSE` 中的版权声明即可。

### 哪些内容取自原作者

同步基线为上游提交 [`2b13587`](https://github.com/AIsouler/MyClash/commit/2b135874ab201bfdaa4cc98e2993454b69534500)（2027-01-01）。除图标外，下列内容全部来自原作者：

| 路径 | 说明 |
| --- | --- |
| `Script/mihomoScript.js`、`Script/mihomoScriptLite.js` | 覆写脚本的全部逻辑、注释与配置项。**唯一改动**：「脚本链接」与 `iconBaseUrl` 两行改为指向本仓库 |
| `Script/concordScript.js`、`Script/concordScriptLite.js` | Concord（FlClash 新内核）版覆写脚本。**唯一改动**：同上 |
| `Config/mihomoConfig.yaml` | 成品配置的全部内容。**唯一改动**：各策略组 `icon` 字段与「配置链接」一行改为指向本仓库图标目录 |
| `Config/concordConfig.yaml` | Concord 版成品配置。**唯一改动**：同上 |
| `Docs/FlClashConcord.md`、`Docs/DNSProcessingFlow.md` | FlClash（Concord 内核）兼容性说明、DNS 处理流程说明。**唯一改动**：文内链接改为指向本仓库 |
| `Rules/` | 随仓库分发的规则文件 |
| `Test/` | 脚本测试套件 |
| `.github/workflows/`、`.prettierrc.json`、`package.json`、`pnpm-*` | 自动化流程与工程配置（含格式化与测试脚本） |

### 原作者署名与说明的保留情况

原作者的署名和说明一律原样保留，未作删改：

- 两个脚本头部的「作者：AIsouler / 源仓库」注释，两份配置头部的「作者 / 原仓库」注释；
- `LICENSE` 中完整的版权声明；
- 原项目 README 的全部文字说明与功能描述，未复制、未改写，请以 [AIsouler/MyClash](https://github.com/AIsouler/MyClash) 原文为准。

### 本项目原创部分

`Icons/svg/` 52 枚矢量图标、`Icons/png/` 43 枚位图（新增 9 枚的位图待补）、`Image/` 下的示意图，以及本文档的全部文字。

## 特别鸣谢

- 感谢原作者 **AIsouler** 创建并持续维护 [MyClash](https://github.com/AIsouler/MyClash)（截至同步基线累计 566 次提交）。本仓库的脚本逻辑、分流方案与配置体系全部来自其工作成果，这里只是换了图标外观。
- 感谢原项目贡献者 **Mugzx**、**litesme**、**Whisht**、**LancelotRar**，以及所有提交 issue、PR 与使用反馈的老师。
- 感谢原项目致谢过的上游项目：[dahaha-365/YaNet](https://github.com/dahaha-365/YaNet)、[YiXuanZX/rules](https://github.com/YiXuanZX/rules)、[appshubcc/bett-rules](https://github.com/appshubcc/bett-rules)、[Koolson/Qure](https://github.com/Koolson/Qure)。
- 感谢 [MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo) 提供内核，[chen08209/concord](https://github.com/chen08209/concord) 提供 Concord 内核，[appshubcc/Bettbox](https://github.com/appshubcc/Bettbox) 提供图形化管理客户端。

### 贡献者与致谢名单

感谢以下开源作者的贡献与支持（头像与链接指向各自的 GitHub 主页）：

<table>
<tr>
<td align="center" width="12.5%"><a href="https://github.com/JokerXiaoMo"><img src="https://github.com/JokerXiaoMo.png?size=80" width="64" height="64" alt="JokerXiaoMo"><br><sub>JokerXiaoMo</sub></a></td>
<td align="center" width="12.5%"><a href="https://github.com/AIsouler"><img src="https://github.com/AIsouler.png?size=80" width="64" height="64" alt="AIsouler"><br><sub>AIsouler</sub></a></td>
<td align="center" width="12.5%"><a href="https://github.com/appshubcc"><img src="https://github.com/appshubcc.png?size=80" width="64" height="64" alt="appshubcc"><br><sub>appshubcc</sub></a></td>
<td align="center" width="12.5%"><a href="https://github.com/Mugzx"><img src="https://github.com/Mugzx.png?size=80" width="64" height="64" alt="Mugzx"><br><sub>Mugzx</sub></a></td>
<td align="center" width="12.5%"><a href="https://github.com/Whisht"><img src="https://github.com/Whisht.png?size=80" width="64" height="64" alt="Whisht"><br><sub>Whisht</sub></a></td>
<td align="center" width="12.5%"><a href="https://github.com/LancelotRar"><img src="https://github.com/LancelotRar.png?size=80" width="64" height="64" alt="LancelotRar"><br><sub>LancelotRar</sub></a></td>
<td align="center" width="12.5%"><a href="https://github.com/MetaCubeX"><img src="https://github.com/MetaCubeX.png?size=80" width="64" height="64" alt="MetaCubeX"><br><sub>MetaCubeX</sub></a></td>
<td align="center" width="12.5%"><a href="https://github.com/chen08209"><img src="https://github.com/chen08209.png?size=80" width="64" height="64" alt="chen08209"><br><sub>chen08209</sub></a></td>
</tr>
</table>

另感谢 **litesme** 及所有为原项目提交 issue、PR 与使用反馈的老师。

## 特别说明

1. **用途限定**：本项目仅供个人学习与网络配置管理技术研究使用，不得用于商业用途，不得用于违反所在地法律法规的场景，使用后果由使用者自行承担。
2. **不含订阅与节点**：本仓库只包含脚本、配置与图标，不提供、不存储、不分发任何订阅链接、节点信息或账号凭证。
3. **非官方分支**：本项目由第三方维护，与原项目作者无关，不代表原作者的立场或背书；本仓库每周检查并同步上游更新，同步时保留自制图标与本文档。
4. **侵权处理**：图标为本项目自绘，其余内容的著作权归原作者及相应权利人所有。若权利人认为本仓库内容侵犯其合法权益，请通过 [Issues](https://github.com/JokerXiaoMo/taobai-zanhua/issues) 联系说明，经核实后将立即删除相关内容或下线本仓库。
5. **无担保**：本项目按「现状」提供，不附带任何明示或暗示的担保。

## 免责声明

本项目仅用于网络配置管理的学习与交流。请遵守所在地区的法律法规，不得用于任何违法用途。使用本仓库产生的任何后果由使用者自行承担。
