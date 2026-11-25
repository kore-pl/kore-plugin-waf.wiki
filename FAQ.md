# kore-plugin-waf · 常见问题

内容忠实摘自仓库 [README.md](https://github.com/kore-pl/kore-plugin-waf#readme)。

## 7. 降级矩阵（无引擎 / 无 nft / 无权限）

| 场景 | status | rules | logs | toggle / ban |
| --- | --- | --- | --- | --- |
| 无任何引擎 | 引擎平面 `available=false` + `E_UNSUPPORTED` + 安装 hint；数据面照常 | 引擎 `rulesets=[]`，数据面照常 | `entries=[]` + hint | 数据面照常（与引擎解耦） |
| 无 `nft` | `backend.available=false` + 安装 hint | `nft.present=false` | 正常 | 结构化不可用（`applied=false` + hint），**不是协议错误** |
| 有 nft、无 root 通道 | `backend.channel=false` + hint | 数据面 `present=false` | 正常 | 协议错误 `E_NEED_ROOT` + `detail.hint` |
| 有通道、nft 版本不支持 meter/ct count | — | — | — | `E_UNSUPPORTED` + 原始 stderr（提示升级 nftables） |
| 引擎存在但规则目录为空 | `available=true`、`rules_count=0` + hint | `total=0` + hint | 正常 | 数据面照常 |
| 日志不可读（权限） | 正常 | 正常 | `E_NEED_ROOT` + hint | — |
| 回读不一致（中间态） | — | — | — | `applied=false` + 「规则已下发但回读不一致」 |

## 8. 测试与已验证范围（诚实披露）

```bash
gofmt -l . && GOWORK=off go vet ./... && GOWORK=off go test -timeout 200s ./...
make build && make dist
```

覆盖（**含真实 nft 数据面**）：

| 层 | 文件 | 内容 |
| --- | --- | --- |
| 单元（mock 文件系统） | `internal/wafop/detect_test.go` | 四引擎检测、nginx -V 证据、版本/模式、显式引擎 + 配置目录认定、无引擎四证据 |
| 单元（构造规则文件） | `internal/wafop/rules_test.go` | SecRule 计数（含缩进/注释）、配置目录优先、Naxsi、crowdsec JSON、无引擎降级 |
| 单元（构造日志行） | `internal/wafop/logs_test.go` | ModSecurity 错误日志、审计日志分节、Naxsi、JSON、since/limit/rule_id、真实文件尾部截断、0000 权限 → `E_NEED_ROOT` |
| **单元（nft 数据面）** | `internal/wafop/nft_test.go` | 有状态 nft 假后端：初始化幂等、模式下发+回读、回读不一致不谎报、v4/v6 封禁解封、TTL 校验、**真实 `nft -j` 输出 fixture 解析**（`testdata/nft-state-enforce.json` 由隔离 netns 采集）、通道缺失/内核拒绝/语法不支持的错误映射 |
| 单元（方法面契约） | `internal/wafop/toggle_test.go` | `waf.toggle` 参数/确认/成功/回读；`waf.ban|unban|bans` 契约与参数校验 |
| 单元（降级/提权拒绝） | `internal/wafop/degrade_test.go` | 无引擎四方法、`E_NEED_ROOT` + hint、`E_UNAUTHORIZED` |
| 故障注入（四类） | `tests/fault/` | kill → `E_UPSTREAM`、timeout → `E_UPSTREAM`、disk → `E_INTERNAL`、cgroup → `E_UNSUPPORTED`；四方法逐一注入 |
| 端到端（构造真实布局） | `e2e_constructed_test.go` | 真实文件结构 + 环境变量指向：env → config → 检测 → 规则计数 → 日志解析 → `E_NEED_ROOT` |
| 配置契约 | `methods_test.go` | 默认值/source、0600 落盘、非法值不落盘不改内存、env 优先级、历史变量、热生效、reload |
| **清单 schema + 内核形状表** | `rootactions_schema_test.go` + kore `pkg/pluginapi` 的 `TestWafPluginRootActionsCrossRepo` | info.json 的 12 条 root_actions 逐条过 `ValidateRootAction`；kore 侧跨仓测试再按 ADR-0022 形状表校验一遍（含追加参数样本） |

**真实 nft 验证（隔离 netns，不碰宿主）**：用 `unshare -rn` 起独立网络命名空间，按 `info.json` 的声明 argv
逐条驱动真实 nft（1.1.6）：建表/集合/链 → 临时与永久封禁 → 重复封禁幂等 → `enforce` 四条 drop 规则 →
`observe` 四条 log-only 规则 → 解封（含解封不存在元素 exit 1）→ `nft-flush` 清链（集合保留）→ `nft -j` JSON 快照。
宿主侧 `nft list ruleset` / `iptables -S` / `ufw status` 三项 sha256 前后一致、`kore_waf` 不出现在宿主表清单里。

**未验证 / 明确不假装**：

1. 本机**没有任何运行中的 WAF 引擎**（无 modsecurity/naxsi/coraza/crowdsec、无 nginx），引擎平面仍是"构造文件 + 上游真实 CRS 规则文件"验证。
2. **`ipset` 后端未实现，且内核形状表已按裁决移除 `ipset`**（命令数 14 → 13）：插件只用 nft 集合，
   保留一个零消费者的特权命令只增加攻击面。将来真要接 ipset（例如只有 ipset 的旧宿主），
   必须先在内核补回形状 + 自带 ipset 的隔离环境验证，再改本插件。
3. **未在真 root kored 下跑完端到端**：本会话以非 root 用户运行，root-action 通道的拒绝路径（`E_NEED_ROOT`）已验证，
   成功路径的**内核侧**由 kore `internal/core/privilege` 的 root 集成测试覆盖（需 root 环境才执行，否则 skip）；
   插件侧 nft 命令的真实性由上面的 netns 验证覆盖。二者拼起来才等于"真 root 端到端"，本轮未在同一进程链里跑通。
4. nft 版本兼容只验证了 1.1.6；老版本缺 `meter` / `ct count` 时按 `E_UNSUPPORTED` + 原始 stderr 降级（未逐一实测旧版本）。
5. `observe` 模式的日志前缀（`kore-waf-*`）用 `nft log` 落到内核日志，本插件**不解析内核日志**（只解析引擎日志）——观察数据需配 `journalctl -k` 查看，这是已知边界。

## 开源与贡献

[![CI](https://github.com/kore-pl/kore-plugin-waf/actions/workflows/ci.yml/badge.svg)](https://github.com/kore-pl/kore-plugin-waf/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Go 1.26](https://img.shields.io/badge/Go-1.26-00ADD8?logo=go&logoColor=white)](go.mod)

本仓库是 **kore** 的 `WAF 插件`（id `waf`），独立仓库、独立版本线、独立 CI：GitHub Actions 只手动触发（`workflow_dispatch`），按版本 tag 自动触发在 Gitea Actions（`.gitea/workflows/ci.yml`，push `v*` + 手动）。内核与协议见 [kore](https://github.com/kore-pl/kore)。

- **许可**：MIT（inbound = outbound，不要求 CLA）；提交用 `git commit -s` 签 DCO。
- **贡献**：[CONTRIBUTING.md](CONTRIBUTING.md)（构建、门禁、发版、边界）。
- **安全**：[SECURITY.md](SECURITY.md)——漏洞不要开公开 issue。
- **行为准则**：[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)。
- **兼容性**：`protocol: kore.plugin.v1` · `requires_kore: >=0.1.0 <0.2.0` · `lifecycle: lazy` · 深度等级 `basic`。
- **验证方式**：本地 `make check` 优先（GitHub CI 只手动触发，Gitea CI 按版本 tag 触发；发布前 `make dist` 连跑两次核对 sha 一致）。
- **发布产物**：`make dist` → `dist/waf-0.5.1.tar.gz` + `.sha256`（位级可复现，连跑两次 sha 相同）。
- **相关仓库**：[索引 kore-plugins](https://github.com/kore-pl/kore-plugins) · [协议文档](https://github.com/kore-pl/kore/blob/main/docs/PLUGIN-PROTOCOL.md) · [SDK 指南](https://github.com/kore-pl/kore/blob/main/docs/PLUGIN-SDK.md)

如果你觉得这个 WAF 插件好用，欢迎给本仓库点个 ⭐ Star，让更多人看到它。

<!-- oss:end -->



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
