# 案卷 24 · widdo1x（zranlyu/噜噜站群第三个成员）

> 编号 24 · 起点 `https://f0s[.]widdo1x[.]com:51777/home` · 首查 2026-11-18
> 方法：被动 DNS / RDAP / CT / 浏览器渲染 / punycode；红线：不登录、不点成人内容、不指认自然人

## 0. 一句话结论

`f0s[.]widdo1x[.]com:51777/home` 是案卷 22（zranlyu）/案卷 23（噜噜视频）**同一批站群的第三个成员**，证据链完整：与 zranlyu[.]com **精确同 IP 192.238.201[.]87**、同 CNAME `uucdn2[.]new[.]roketcname[.]com`、同 NS `n1/n2[.]xundns[.]com`、同 Dynadot、同 2026-11-13 注册；前端脚本域 `istt[.]xn--jxs68rgyootliho[.]cn`（玲姐讲护考.cn，NS boyd/veda）与 zranlyu **同面板**，只是模板编号从 `/vv/88/`、`/lulu/124/` 换成 `/uu/78/`；CNZZ `1281440584`（1281 段）、同 openinstall/数据派、同一批广告位（guancangp/hbetgis/数字.cc/63776）。站群规模至少 3 个：zranlyu、fap2gxm（噜噜）、widdo1x。

---

## 1. 基础档案
| 项 | 结果 |
|---|---|
| 域 | f0s[.]widdo1x[.]com:51777（高位端口裸站） |
| 主域注册 | widdo1x[.]com 2026-11-13 05:14，Dynadot，到期 2027-11 |
| NS | n1/n2[.]xundns[.]com（迅DNS） |
| CNAME | uucdn2[.]new[.]roketcname[.]com（与 zranlyu 同款）→ 192.238.201[.]87 |
| IP | **192.238.201[.]87**（与 zranlyu[.]com 精确同 IP） |
| CT | 1 张：2026-11-13（f0s/root/www 通配） |
| Wayback | 0 快照（新域） |

## 2. 页面实证（浏览器渲染 228KB）
- title 空；内容：成人聚合（黑料/传媒/国产/日本AV/无码/欧美/动漫/三级/ai短剧/麻豆/擦边短剧/AI换脸/探花/乱伦/自拍/强奸/中文字幕）+ 博彩位（新葡京/PG/开元棋牌/威尼斯人/太阳城…）+ 直播位（黄果/香妃/77/杏吧/p直播）
- 渠道变量 `_CHANNEL_DATA = "sjb"` / `window.__rv`
- **CNZZ `1281440584`**（s9[.]cnzz[.]com + c[.]cnzz[.]com/webplus.js）
- 前端脚本：`istt[.]xn--jxs68rgyootliho[.]cn/assets/uu/78/`（main-*.js + openinstall.js + analytics-bootstrap.js）+ `umini[.]shujupie[.]com/eg.js`
- TG：`@Utv8Cc`（页面出现的 Telegram 账号）
- 混淆：十六进制数组 + atob（同模板体系）

## 3. 同站群证据（与案卷22/23交叉）

| 维度 | widdo1x（本案） | zranlyu（案22） | fap2gxm/噜噜（案23） |
|---|---|---|---|
| IP | **192.238.201[.]87** | **192.238.201[.]87** | 192.238.201[.]18/.36/.63 |
| CNAME | uucdn2[.]new[.]roketcname[.]com | uucdn2[.]new[.]roketcname[.]com | lulu[.]vip[.]roketcname[.]com |
| NS | n1/n2[.]xundns[.]com | n1/n2[.]xundns[.]com | n1/n2[.]xundns[.]com |
| 注册商/时间 | Dynadot/2026-11-13 | Dynadot/2026-11-13 | Dynadot/2026-11-05 |
| 脚本域 | istt.xn--jxs(玲姐讲护考) | istt.xn--jxs(同) | ttjwq.xn--1lq(京阿润能) |
| 脚本域NS | **boyd/veda** | **boyd/veda** | boyd/veda |
| 模板编号 | /assets/uu/78/ | /assets/vv/88/ | /assets/lulu/124/ |
| CNZZ | 1281440584 | 1281472528 | 1281507881 |
| 统计 | openinstall+数据派 | 同 | 同 |
| 广告位 | guancangp/hbetgis/数字.cc/63776 | 同 | 类似 |

- 与 zranlyu **精确同 IP + 同 CNAME + 同脚本域 + 同模板系统 + 同注册日**——S 级同一运营共同体（比案22/23的"同段"更硬，是同 IP）。
- 三个模板编号（vv/88、lulu/124、uu/78）证明这套建站系统至少开了 3 个客户/马甲。

## 4. 判定
- **S 级并案**：widdo1x 与 zranlyu、fap2gxm/噜噜 是同一运营者的同批站群。站群成员至少 3 个（可能更多，192.238.201[.]0/24 段可反查）。
- 三个品牌（zranlyu/噜噜/widdo1x）共用同一批基建、同一套建站系统、同一广告位矩阵、同一统计体系——是**站群化批量运营**，不是独立站。

## 5. 与既有案卷关系
| 案卷 | 关系 | 强度 |
|---|---|---|
| 22 zranlyu | 精确同 IP+同CNAME+同脚本域+同日注册 | **S 并案** |
| 23 噜噜视频 | 同段+同建站系统+同统计+同广告位 | **S 并案** |
| 08 熊猫 | 同成人聚合+广告位生态（guancangp/hbetgis/63776） | B 生态关联 |
| 21 黄果短剧 | CNZZ 1281段、同建站生态 | 弱关联 |

## 6. 红线
1. 浏览器只渲染首页，未登录、未点成人内容、未进博彩、未加 TG、未下载。
2. punycode 只做字符还原。
3. 三个域同 IP/同面板判"同一共同体"，不指认自然人。
4. 广告位共享是"同广告生态"，与熊猫系不并案。

## 7. 待验证（被动）
- 192.238.201[.]0/24 段反查更多站群成员（CT/被动 DNS）。
- istt 脚本域 /assets/ 下模板编号（88/124/78）是否还有更多客户。
- CNZZ 1281440584 / 1281472528 / 1281507881 反查（付费库不可达）。

---

**证据级别**：聚合站性质 S · 与zranlyu精确同IP同面板 S · 与噜噜同段同系统 S · 站群化运营 S · 自然人不可考 C。


---

**声明**：本报告基于公开可获取的信息，仅用于防御研究与公开讨论。域名与 IP 均已做变形处理，不提供任何可操作细节，不构成法律结论。原始证据不随报告公开。

**许可**：CC BY-NC-ND 4.0
