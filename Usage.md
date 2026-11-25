# kore-plugin-waf · 使用

内容忠实摘自仓库 [README.md](https://github.com/kore-pl/kore-plugin-waf#readme)。

## 2. 引擎检测策略

`engine=auto` 按 **modsecurity → naxsi → coraza → crowdsec** 顺序取第一个命中；也可在配置或方法参数里显式指定。
每个引擎都返回 `probed[]` 证据（命中的文件 / 命令输出），不拿空结果冒充"没有引擎"。

| 引擎 | 证据 | 版本 | 模式 |
| --- | --- | --- | --- |
| modsecurity | `/etc/modsecurity`、`/etc/nginx/modsecurity.conf`、`ngx_http_modsecurity_module.so` / `mod_security2.so`、`nginx -V` 含 modsecurity | `dpkg-query`/`rpm` 查 `libmodsecurity3`；CRS 版本读 `/usr/share/modsecurity-crs/VERSION` | 配置文件里最后一个 `SecRuleEngine On\|Off\|DetectionOnly`，`DetectionOnly` → `detection` |
| naxsi | `ngx_http_naxsi_module.so`、`/etc/nginx/naxsi.rules`、`naxsi_core.rules`、`nginx -V` 含 naxsi | `dpkg-query` 查 `libnginx-mod-http-naxsi` | `LearningMode` → `detection`，`SecRulesEnabled` → `on`，都没有 → `off` |
| coraza | `coraza` / `coraza-caddy` 二进制、coraza nginx 模块、`/etc/coraza` | `<bin> version` / `--version` | `SecRuleEngine`（同 modsecurity） |
| crowdsec | `cscli` 存在且 `cscli version` 成功 | `cscli version` 解析 | 有已注册 bouncer → `on`；否则只有告警 → `detection` |

**非标准安装路径**：显式选择引擎且配置的 `rules_dirs` / `log_paths` 存在时，按「用户声明的安装路径」认定可用，
`probed[].evidence` 会写明依据（例如 `配置声明的路径存在：/opt/waf/rules 目录存在`），不冒充默认路径探测成功。

**诚实边界**：Apache 的 `mod_security2.so` 可作为 modsecurity 证据，但本插件只声明了 `nginx-reload` 提权动作，
Apache 部署切换模式后需运维自行 `graceful`（`toggle` 结果会明确提示）。

## 3. 规则计数口径

- **modsecurity / coraza**：统计 `SecRule` 指令行——行首允许缩进、`#` 注释行不算、`SecAction`/`SecRuleUpdateTargetById` 不算。
  真实 OWASP CRS 文件里存在大量**缩进的 SecRule**（条件链可读性排版），朴素 `grep '^SecRule '` 会少算。
- **naxsi**：统计 `MainRule` + `BasicRule`。
- **crowdsec**：一个场景按 `rule_count=1` 计（它没有 ModSecurity 的规则行级计数，不拿别的数字冒充）。
- `enabled`：文件型引擎表示「文件位于生效目录且含有效规则」，**不等于**已确认引擎 include 链；
  只看配置无法证明 include 关系，这是本版明确的能力边界。crowdsec 取 `cscli` 的 `enabled`。

## 4. 拦截日志

- 只读**尾部**：默认 1 MiB，可配 64 KiB–8 MiB；文件被截断时 `truncated=true`，首个残行丢弃。
- 解析格式（任一匹配）：
  - ModSecurity 错误日志行：`[client IP] ModSecurity: Access denied ... [id "..."] [uri "..."]`
  - ModSecurity **审计日志分节**：`--<id>-A--`（时间 + 客户端 IP）、`-B--`（请求行 URI）、`-H--`（响应码 → blocked）、`-Z--`
  - `NAXSI_FMT:` / `NAXSI_EXLOG:` 键值行（`id0` 取规则、`block=1 && learning=0` → blocked，URI 做 URL 解码）
  - JSON 行：扁平字段，或 ModSecurity JSON 审计结构（`transaction.*` / `audit_data.messages[].details.ruleId`）
- `action`：`blocked` / `detected`；审计日志拿不到规则 ID 时 `rule_id` 留空，**不猜**。
- `since`：`1h` / `30m` / `7d` / RFC3339 / `YYYY-MM-DD`；时间不可解析的条目在带 `since` 时丢弃并计入 `skipped_unparsed`。
- `limit`：缺省 50、上限 200；超过返回 `E_INVALID`（防一次拉爆）。
- crowdsec 日志格式不同，本版不解析：返回 `error_code=E_UNSUPPORTED` + hint（`cscli alerts list`）。
- 日志存在但无读权限（如 `/var/log/modsec_audit.log` 需 root/adm）：返回 `error_code=E_NEED_ROOT` + hint，不返回空列表冒充"没有拦截"。

## 6. 数据面：真实 nft 规则（root 动作，ADR-0018 / ADR-0022）

kore 在自己的命名空间里建一张表，**不碰宿主的 `filter` / `nat`**（内核形状校验要求 nft 表名 `kore_` 前缀）：

```
table inet kore_waf            # 表
  set banned4  { ipv4_addr; flags interval,timeout }   # 封禁集合（支持 CIDR 与临时封禁）
  set banned6  { ipv6_addr; flags interval,timeout }
  chain input  { type filter hook input priority -10; policy accept }
```

基础防护四条规则（`enforce`）：

| 规则 | 作用 |
| --- | --- |
| `ip saddr @banned4 counter drop` | 命中封禁集合的 IPv4 丢包 |
| `ip6 saddr @banned6 counter drop` | 命中封禁集合的 IPv6 丢包 |
| `tcp flags syn tcp dport { 80, 443 } meter kore_syn4 { ip saddr limit rate over 60/second burst 120 packets } counter drop` | SYN 高频扫描限速（每源 IP 60/s，突发 120） |
| `tcp dport { 80, 443 } ct count over 200 counter drop` | 单 IP 到 80/443 的并发连接上限 200 |

`observe` 模式用同一组规则，但 verdict 换成 `counter log prefix kore-waf-*`（只计数 + 记日志，不阻断）。
阈值写死在 `info.json` 的 argv 里（argv 变了 dist sha 就变），因此**不是运行期配置项**——改阈值等于发新版本。

### 防护等级（0.5.0 起）

等级在**同一模式**下调整内置防护的覆盖面，不新增 root 动作（协议单插件最多 16 条，本仓已用满；
等级复用 `nft-add-rule` / `nft-delete-rule`，仍走同一条受控通道与审计）：

| 等级 | 内置规则条数 | 覆盖 |
| --- | --- | --- |
| `loose`（宽松） | 2 | 只有封禁名单（v4/v6），不装扫描限速与并发上限——排障或大促期间临时放宽 |
| `standard`（标准） | 4 | 上面四条基础防护（缺省） |
| `strict`（严格） | 6 | 标准 4 条 + `ct state invalid counter drop`（畸形连接）+ `tcp dport 22` SSH 暴力破解限速（每源 10/min，突发 20） |

- **等级是数据面事实，不是配置值**：`waf.status.level` / `waf.toggle.level` 从 `kore_waf` 链回读推断
  （先按规则名，其次按规则特征，最后按条数 2/4/6），插件重启或内核重启都不会与事实漂移。
- **切模式不会偷偷改等级**：`waf.toggle` 不带 `level` 时沿用当前链上等级。
- **关闭防护后等级归零**：`off` 清链，重新开启按 `standard` 下发（想固定严格请在开启时带 `level=strict`）。
- **规则重建保持形态**：`waf.rule.toggle` 重建链时按当前模式与等级重装（0.5.0 修：以前固定用观察模式
  token 重装，会把拦截模式悄悄降级成只记录，且 syn-rate/conn-rate 模板缺 meter/limit 参数）。

| action | 用途 |
| --- | --- |
| `nft-init-table` / `nft-init-set4` / `nft-init-set6` / `nft-init-chain` | 建表 / 集合 / base chain（`nft add` 对同定义幂等） |
| `nft-mode-observe` / `nft-mode-enforce` | 清链后重装四条规则（幂等） |
| `nft-flush` | 关闭防护：清链，保留表与封禁名单 |
| `nft-ban4` / `nft-ban6` | 追加参数 `{ <ip> [timeout <时长>] }` 加入封禁集合 |
| `nft-unban4` / `nft-unban6` | 追加参数 `{ <ip> }` 移除元素 |
| `nft-list` | `nft -j list table inet kore_waf`，供状态与回读校验 |

流程（`waf.toggle`）：参数/确认 → nft 与通道可用性 → 同模式同等级短路（不提权）→ 必要时初始化 → 下发基础规则
→ 按等级增删内置规则 → **回读校验**（模式、等级与规则条数都要对上，否则 `applied=false` + 原因）。`waf.ban` 同样是「下发 → 回读集合确认元素在」，
不把退出码 0 当成功。全部动作 `irreversible:false`：`enforce` 可回 `observe`/`off`，封禁可 `unban`。

> 0.2.0 的 `modsec-set-mode`（`sed -i` 改模式文件）已**删除**：root 执行 `sed -i <任意表达式> <任意文件>`
> 等于任意文件写、审计也看不懂改了什么（ADR-0022）。引擎自身的模式现在只**只读展示**（`waf.status`）。

## 9. 打包与可复现

`make dist` 使用确定性参数（`--sort=name --mtime=@0 --owner=0 --group=0 --numeric-owner` + `gzip -9n` + chmod 归一），
`size_bytes` 由打包脚本从包内回填收敛；两次构建 sha256 一致，干净 clone 复现一致。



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
