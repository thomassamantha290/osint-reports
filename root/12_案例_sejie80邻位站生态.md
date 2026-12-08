# 案卷 12 · sejie80 邻位站生态（丝瓜 / 草莓TV / 色花堂 / javbobo）

> 编号 12 · 起点：案卷 09 列出的「sejie80 同卡片邻位站」对象池 · 首查 2026-11-17
> 目标：dpejt[.]com（丝瓜）/ b5wesi2[.]xyz（草莓TV）/ 98seht[.]com（色花堂）/ javbobo[.]com
> 方法：100% 被动 OSINT（DNS / RDAP / CT / 浏览器渲染 / 静态分析）；不绕过、不扫端口、不破壳

## 0. 一句话结论

这四个域是 sejie80 视频卡片里和四虎并列的邻位站，**彼此之间并不都是同一伙**：丝瓜、色花堂各自形成独立的双域/多域共同体，且都与四虎的加密壳栈不同（案卷 09 H2b 已证）。真正有价值的是每家各自的「注册—解析—落地—召回」全链路：丝瓜用 `airobotdns` + 华为云壳资源，色花堂用 `olivia/peyton` 双域同秒注册 + `nnkknaxu[.]cc` 新落地域。四家共享的唯一共性是**都在 2026 年 9-10 月同一波窗口集中启用、都用 Anti-bot 门页 / 加密壳 / 多线路召回**——是同一个「灰产建站风潮」的同期产物，而非同一控制人。

---

## 1. 四域基础档案（被动 DNS / RDAP / CT）

| 域 | 品牌 | 注册日 | 注册商 | NS 对 | A 记录 | CT 窗口 | Wayback |
|---|---|---|---|---|---|---|---|
| dpejt[.]com | 丝瓜 | 2026-10-08 | NameSilo (1479) | ns1/ns2.**airobotdns[.]com** | 23.225.180[.]216/217 | 10-08~09 | 超时 |
| b5wesi2[.]xyz | 草莓TV | 2026-09-29 | Dynadot (472) | deb/donovan[.]ns[.]cloudflare[.]com | 23.225.251[.]130 | 09-29 | 0 |
| 98seht[.]com | 色花堂 | 2026-02-02 | GoDaddy (146) | **olivia/peyton**.ns[.]cloudflare[.]com | 43.229.39[.]238 / 43.230.144[.]239 / 103.41.185[.]242 / 103.49.212[.]243 / 103.41.125[.]240 | 09-27 / 10-07 | 离线 |
| javbobo[.]com | — | **2017-10-29**（8 年老域） | Name[.]com (625) | jobs/megan[.]ns[.]cloudflare[.]com | 104.21.71[.]174 / 172.67.171[.]22（CF anycast） | 09-28 / 10-08 | 超时 |

- 四域 CT 证书全部集中在 **2026-09-27 ~ 10-09** 窗口续期/签发：同一波批量上线。
- javbobo 是 2017 老域，但 2026-09-30 last changed、证书 09-28 密集续期——**老域重捕**特征（买老域蹭年龄），不能把 2017 当运营起始年。
- 98seht 的 103.41.x / 103.49.x 是常见博彩/成人落地页 IP 段；43.229/43.230 是另一组落地 IP。

## 2. 丝瓜 dpejt[.]com（Anti-bot 门页 + jQuery/CryptoJS 壳）

### 2.1 跳转与门页
- 浏览器打开 `dpejt[.]com` → 跳到 **`4577[.]tku8v[.]com`**。
- 门页文案：「天天有大瓜，天天免费吃」「→ 请点击按钮这里进入本站 ←」「手机网络无法访问，请更换家庭Wifi网络」「本站经常更换网站地址，请收藏10个以上最新地址」「移动网络频繁拦截」。
- 这是** Anti-bot 门**：点击按钮 `onclick="j()"` 触发 CryptoJS 解密后才显示真实站；自动化点击被拒（案卷 09 已记）。本分析**未点击解密、未破壳**。

### 2.2 加密壳脚本栈
```
hm[.]baidu[.]com/hm.js?a356c81681491f967a94375ba9de2c61     ← 百度统计 ID
2zz65123123[.]joigpl[.]com/static/resxq/CryptoJS.main.js
2zz65123123[.]joigpl[.]com/static/resxq/jquery-1.11.2.min.js
2zz65123123[.]joigpl[.]com/static/resxq/lvcryptv16.js        ← 自写解密器
2zz65123123[.]joigpl[.]com/static/resxq/index44.js
2zz65123123[.]joigpl[.]com/static/resxq/bm.js
dududu22g3g[.]jxzxgg[.]com/static/resxq/min.png              ← 图片在另一壳域
```
- 壳资源走**数字子域 + `/static/resxq/` 固定目录**（joigpl[.]com、jxzxgg[.]com）。
- **案卷 09 H2b 已定性**：丝瓜 = jQuery+CryptoJS 栈（明文文案、无反调试），四虎 = Nuxt+WebCrypto+全 hook 栈——**两套独立实现，不是同伙**。本轮取证完全印证这一结论。

### 2.3 丝瓜共同体（同面板证据）
| 域 | 注册日 | 注册商 | NS | 角色 |
|---|---|---|---|---|
| dpejt[.]com | 2026-10-08 | NameSilo | airobotdns | 丝瓜主域 |
| 4577[.]tku8v[.]com | 2026-10-08 18:55（比 dpejt 晚 7 小时） | NameSilo | **airobotdns** | 跳转终点 |
| joigpl[.]com | 2026-03-01 | Gname | 华为云 DNS | 加密壳资源 |
| jxzxgg[.]com | 2026-03-01（比 joigpl 晚 5 分钟） | Gname | **华为云 DNS** | 图片/壳资源 |

- dpejt 与 tku8v 同注册商同 NS、同日注册 → **S 级并案**。
- joigpl 与 jxzxgg 相差 5 分钟注册、同注册商同华为云 NS → **S 级同批**。
- IP 23.225.180.x（丝瓜）与 23.225.251[.]130（草莓TV）同属 23.225 段——只是同一机房，不能并案。

## 3. 色花堂 98seht[.]com（地址发布页 + 多线路召回）

### 3.1 页面结构
- 标题：「色花堂 - 最新官方入口 | 社区地址 | 18sht 老司机交流论坛」
- 自述：「本站为色花堂最新地址发布页，实时同步更新色花线路，包括成人视频、黑料吃瓜和日本AV」——这是**地址发布页（link hub）**，不是内容站本身。
- 落地线路：`captain[.]nnkknaxu[.]cc` / `campus[.]nnkknaxu[.]cc` / `address[.]nnkknaxu[.]cc` / `8785d9[.]nnkknaxu[.]cc`（含 /video /moviesets /heiliao-chigua）。
- GA：`G-YK10D19VCP`；Cloudflare Insights beacon。

### 3.2 召回层（硬证据）
| 渠道 | 值 |
|---|---|
| 邮箱 | **seht609@gmail[.]com**（「发送任意消息自动获取最新免翻墙地址」） |
| 推特 | **x[.]com/sht18vvv** |
| GitLab | **gitlab[.]com/18shtcom** |
| 主站 | **18sht[.]com** |
| 版权 | ©2026 色花堂入口 / https://18sht[.]com Inc. |

### 3.3 色花堂共同体（同秒注册 = S 级）
| 域 | 注册时刻 | 注册商 | NS | 角色 |
|---|---|---|---|---|
| 98seht[.]com | 2026-02-02 11:46:34 | GoDaddy | **olivia/peyton** | 地址发布页 |
| 18sht[.]com | 2026-02-02 11:46:31 | GoDaddy | **olivia/peyton** | 主站/版权主体 |
| nnkknaxu[.]cc | 2026-11-12 07:27 | GoDaddy | dom/june | 落地线路池（新域） |

- 98seht 与 18sht **注册相差 3 秒、同注册商、同 NS 对**——S 级并案，同一批注册。
- nnkknaxu[.]cc 晚 9 个月、不同 NS 对：落地域与发布页分离，抗封分层（发布页存活即可换落地域）。

## 4. 草莓TV b5wesi2[.]xyz / javbobo[.]com（未能渲染）

- **b5wesi2[.]xyz**：浏览器 `ERR_CONNECTION_CLOSED`，未渲染成功；RDAP/CT/DNS 已取（见 §1）。IP 23.225.251[.]130 与丝瓜机房同段。
- **javbobo[.]com**：`ERR_TUNNEL_CONNECTION_FAILED`，未渲染成功；2017 老域、CF anycast IP、09-28 密集续证。
- 两者**不做绕过重试**，内容层留白，只记基础设施层。

## 5. 跨案关系

| 案卷 | 关系 | 强度 |
|---|---|---|
| 09 四虎 | 同在 sejie80 同卡片邻位；但丝瓜壳栈（jQuery/CryptoJS）与四虎（Nuxt/WebCrypto）不同，案卷 09 H2b 已判定**不是同伙** | 同生态、不同主体 |
| 04 活地图 | 四域都是 1178 域活地图样本的有效成员 | 数据补充 |
| 11 悟空传媒 | 同期（2026-09~11）启用、同用 Anti-bot 门页 + 加密壳 + 邮箱召回的风潮 | 手法同构，主体不同 |
| 08 熊猫 | 丝瓜壳资源域名 joigpl/jxzxgg 用华为云 DNS，与熊猫的解析商生态无直接重合 | 无 |

## 6. 判定与红线

**判定**：
- 丝瓜共同体（dpejt + tku8v + joigpl + jxzxgg）：S 级，独立运营，与四虎不同伙。
- 色花堂共同体（98seht + 18sht + nnkknaxu）：S 级，独立运营，召回层完整。
- 草莓TV、javbobo：仅基础设施层，内容未取，不并案、不推断。
- 四家**不互相并案**：NS 对全不同（airobotdns / 华为云 / olivia-peyton / dom-june / deb-donovan / jobs-megan），注册商也不同。共性是「同期灰产建站风潮」，不是同一人。

**红线**：
1. 未点击丝瓜的 CryptoJS 解密按钮、未破任何壳。
2. b5wesi2 / javbobo 渲染失败后不重试绕过。
3. 不扫端口、不爆破、不试凭证。
4. 邮箱 / 推特 / GitLab 只是召回物料，不反查自然人。
5. IP 同段（23.225）只说明同机房，不作为并案依据。
6. javbobo 2017 老域不推断为运营起点（重捕）。

## 7. 待验证（被动）

- 丝瓜 CryptoJS 解密后的内容页媒体路径哈希，与四虎 16 位哈希对照（案卷 09 遗留）——若同哈希才是互扒实锤。
- 色花堂 `gitlab[.]com/18shtcom` 公开仓库内容（若有），看是否泄露部署配置/备用域。
- `nnkknaxu[.]cc` 的 4 个子域是否指向同一批落地 IP。
- b5wesi2 / javbobo 换出口重试渲染（不绕过，只换网络出口）。

---

**证据级别**：丝瓜/色花堂同面板并案 S · 壳栈差异 S · 召回层 S · 跨案主体区分 S（不并案）· 内容层 C（两家未渲染）。


---

**声明**：本报告基于公开可获取的信息，仅用于防御研究与公开讨论。域名与 IP 均已做变形处理，不提供任何可操作细节，不构成法律结论。原始证据不随报告公开。

**许可**：CC BY-NC-ND 4.0
