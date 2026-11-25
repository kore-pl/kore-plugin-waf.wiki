# kore-plugin-waf · 首页

# kore-plugin-waf

语言：[简体中文](docs/DETAIL.md) · [English](docs/DETAIL.en.md) · [Español](docs/DETAIL.es.md) · [Français](docs/DETAIL.fr.md) · [Deutsch](docs/DETAIL.de.md) · [Русский](docs/DETAIL.ru.md) · [Português](docs/DETAIL.pt.md)

WAF 管理插件（**L1.5+ · 引擎无关 + 真实 nft 数据面**）：
两层职责分开——**引擎层**只读探测宿主已装的 WAF 引擎（modsecurity / naxsi / coraza / crowdsec）并统计规则、解析拦截日志；
**数据面**由 kore 自己用 `nft` 落地（封禁集合 / SYN 扫描限速 / 单 IP 并发上限），支持 `observe`（只记录）与 `enforce`（阻断）切换，
以及 **宽松 / 标准 / 严格** 三档防护等级（0.5.0 起：等级只调整内置防护覆盖面，复用同一套 root 动作）。
本仓**不内置任何 WAF 引擎**，也**不在插件进程里 exec nft**：一切写操作都经 ADR-0018 的 root-action 通道（ADR-0022 锁死命令形状）。

- 协议：`kore.plugin.v1`，`lifecycle=lazy`，`depth_level=basic`
- 能力：`system:read` + `system:admin`（写方法 `waf.ban` / `waf.unban` / `waf.toggle` / `waf.config.set` / `waf.rule.add` / `waf.rule.remove` / `waf.rule.toggle` 走 admin）
- 提权：声明 `requires_root: true` + **12 个 `root_actions`**（全为 nft 语句，全部 `irreversible:false`——都能反向操作）
- 场景标签：`sec`



## 章节导航

- [1. 方法面（10 个业务方法 + 配置契约）](Configuration#1-方法面-10-个业务方法-配置契约)
- [2. 引擎检测策略](Usage#2-引擎检测策略)
- [3. 规则计数口径](Usage#3-规则计数口径)
- [4. 拦截日志](Usage#4-拦截日志)
- [5. 配置契约](Configuration#5-配置契约)
- [6. 数据面：真实 nft 规则（root 动作，ADR-0018 / ADR-0022）](Usage#6-数据面-真实-nft-规则-root-动作-adr-0018-adr-0022)
- [7. 降级矩阵（无引擎 / 无 nft / 无权限）](FAQ#7-降级矩阵-无引擎-无-nft-无权限)
- [8. 测试与已验证范围（诚实披露）](FAQ#8-测试与已验证范围-诚实披露)
- [9. 打包与可复现](Usage#9-打包与可复现)
- [10. 版本历史](Changelog#10-版本历史)
- [开源与贡献](FAQ#开源与贡献)


## 相关页面

[首页](Home) · [安装](Installation) · [配置](Configuration) · [使用](Usage) · [常见问题](FAQ) · [变更记录](Changelog)
