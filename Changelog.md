# kore-plugin-waf · 变更记录

内容忠实摘自仓库 [README.md](https://github.com/kore-pl/kore-plugin-waf#readme)。

## 10. 版本历史

见 [CHANGELOG.md](CHANGELOG.md)：`0.4.x` 增加 `waf.rule.add/remove/toggle`（受控匹配器白名单 + 写后回读）并修复 `waf.rules.chain` 恒空 / 回读 `expr` 为空；
`0.3.0` 接真实 nft 数据面（封禁集合 / 基础防护 / observe·enforce 切换，删除 sed 写入口）；
`0.2.0` 去 noop（引擎检测 / 规则统计 / 日志解析 / 配置契约）。

<!-- oss:begin -->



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
