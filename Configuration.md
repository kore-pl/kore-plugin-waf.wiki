# kore-plugin-waf · 配置

内容忠实摘自仓库 [README.md](https://github.com/kore-pl/kore-plugin-waf#readme)。

## 1. 方法面（10 个业务方法 + 配置契约）

| 方法 | 入参 | 结果要点 |
| --- | --- | --- |
| `waf.status` | `{}` | 引擎平面：`available / engine / version / rules_count / mode(on\|off\|detection) / probed`；等级：`level(loose\|standard\|strict，空=未启用)`；数据面：`backend{tool,available,channel,table,chain,present,mode,level,banned_count,rules_count}` |
| `waf.rules` | `{engine?}` | 引擎规则集 `rulesets[] / total` + 数据面 `nft{table,chain,present,mode,rules[{handle,summary,verdict,packets,bytes}],bans_count}` |
| `waf.logs` | `{limit?, since?, rule_id?, engine?}` | `sources[] / entries[{time,ip,uri,rule_id,action}] / count / limit / scanned_lines` |
| `waf.toggle` | `{mode: observe\|enforce\|off, level?: loose\|standard\|strict, confirm?}` | `previous_mode / mode / previous_level / level / applied / verified / rules[] / steps[]`；`off` 必须 `confirm=true`；不传 `level` 时沿用链上当前等级 |
| `waf.ban` | `{ip, ttl_s?, reason?}` | `ip / family / set / ttl_s / banned / steps[]`（幂等；`ttl_s=0` 永久，60–2592000） |
| `waf.unban` | `{ip}` | `ip / set / removed / steps[]`（不在集合里也算成功） |
| `waf.bans` | `{limit?}` | `present / mode / count / bans[{ip,timeout_s,expires_s,set}]` |
| `waf.rule.add` | `{name, expr, action?"drop\|accept", enabled?}` | `{applied, dry_run, op:"add", rule{name,expr,action,enabled,builtin}, chain[]}`：受控匹配器白名单，写后 `nft -j list` 回读比对，不一致即回滚 |
| `waf.rule.remove` | `{name}` | `{applied, dry_run, op:"remove", rule, chain[]}`：内置 4 条规则不可删（`E_INVALID`，改用 `rule.toggle`） |
| `waf.rule.toggle` | `{name, enabled:true\|false}` | `{applied, dry_run, op:"toggle", rule, chain[]}`：内置按模板重建 / 删除，自定义按登记参数重建；幂等 |
| `waf.config.get` / `waf.config.set` | `{}` / `{values}` | 契约见 [docs/PLUGIN-CONFIG.md](https://github.com/pengtang1024/kore/blob/main/docs/PLUGIN-CONFIG.md)，字段见 §5 |

`waf.<verb>` 与裸 `<verb>` 都接受；`waf.blockLog` 是 `waf.logs` 的兼容别名（0.1.x 客户端不炸）。
`waf.rule.*` 需要 root-action 通道（`nft-add-rule` / `nft-delete-rule`），无通道时 `E_NEED_ROOT`；
`name` 只允许小写字母 / 数字 / `-` / `_`（1–32），`expr` 只接受白名单匹配器（`ip saddr`、`ip6 saddr`、`tcp dport`、`udp dport`、`ct state`、`tcp flags syn`），
其余一律 `E_UNSUPPORTED` + hint（不把用户输入当 nft 语法）；内置 4 条只能停用不能删除，**停用状态记在插件进程内**（插件重启后按默认全开）。
参数对象严格解码：拼错字段名返回 `E_INVALID`，不静默忽略。

## 5. 配置契约

落盘 `<KORE_STATE_DIR>/config.json`（0600、原子写），优先级 **config.json > 环境变量 > 代码默认值**，逐字段合并。
保存后下一次方法调用立即生效（`restart_required=false`）。

| key | 类型 | 默认 | 说明 |
| --- | --- | --- | --- |
| `engine` | select | `auto` | `auto/modsecurity/naxsi/coraza/crowdsec` |
| `rules_dirs` | list(string) | `[]` | 留空用内置缺省目录；每项绝对路径 |
| `log_paths` | list(string) | `[]` | 留空用内置缺省路径；每项绝对路径 |
| `mode_config_path` | string | `""` | 留空按引擎取缺省（modsecurity: `/etc/modsecurity/kore-mode.conf`；coraza: `/etc/coraza/kore-mode.conf`） |
| `max_log_bytes` | int | `1048576` | 64 KiB–8 MiB |

环境变量兼容：`KORE_WAF_ENGINE` / `KORE_WAF_RULES_DIRS` / `KORE_WAF_LOG_PATHS` / `KORE_WAF_MODE_CONFIG` /
`KORE_WAF_MAX_LOG_BYTES`；列表变量接受 JSON 数组或逗号分隔。
历史变量 `KORE_WAF_RULES_ROOT` 映射为规则目录（仅在未显式配置规则目录时生效）。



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
