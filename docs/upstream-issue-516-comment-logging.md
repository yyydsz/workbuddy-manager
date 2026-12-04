补充一条进展：**上面说的"日志缺失导致无法定性"这个问题，本地已经解决**，下次事件可以给出可分析的数据。

## 根因（与本项目相关，但不在代码里）

排查发现网关日志并没有丢，而是进了一个**独立的 journal namespace**：

```
/etc/systemd/system/wb2api.service.d/60-log-retention.conf
[Service]
LogNamespace=workbuddy
```

- `journalctl -u wb2api` → 只看到 systemd 的启停行（当天 36 行，应用行 0）
- `journalctl --namespace=workbuddy -u wb2api` → 159 行真实日志（含 `| #138 | … 昵称(uid8)`）

面板 `server/services/wb2api.py` 的调用是 `journalctl -u <service> …`，**没有 `--namespace`**，
于是读到空列表 → 账号回填静默失败 → `request_logs.account` 全空。

顺带说明：面板给出的提示是"确认 unit 名、加入 systemd-journal 组"，但本例两者都没问题
（面板进程本来就在 `systemd-journal` 组），实际原因是 namespace —— 这条提示在 systemd +
`LogNamespace` 的组合下会指错方向。

## 本地改法（配置层，未改代码）

| 项 | 改动 |
|---|---|
| 网关输出 | `LogNamespace` → `StandardOutput/StandardError=append:/var/log/wb2api/wb2api.log` |
| 轮转 | 新增 logrotate（daily / 7 份 / 100M / copytruncate） |
| 面板 | `WB2API_MODE=native`，`WB2API_LOG_FILE` 与 **`WB2API_CHAT_LOG_FILE`** 均指向该文件 |

> 注意：native 模式实际读取的是 `WB2API_CHAT_LOG_FILE`，只配 `WB2API_LOG_FILE` 不生效——
> 这一点也值得在文档或提示里点明（我就是先漏了它，回填仍然为空）。

验证：诊断接口 `mode=native / source 正确 / parsed=6`；新请求已能回填账号（三例均已核对）。

## 对定位"批量吊销"的意义

此前拿不到的关键证据是**凭证指纹的前后对照**。现在日志会持久化，`auth_audit` 的两类事件都会留下：

- `credential_changed_in_memory`（`previous_credential_tag` → `credential_tag`）
- `rejected` + `reason` + `credential_tag`（含 `access_token_revoked`）

于是下次出现批量作废时，可以直接判断：

- 若某账号在作废前**没有**凭证轮换记录，却出现 `invalid_token/revoked` → 平台侧行为；
- 若有轮换记录，且失败刷新携带的是**旧** RT 指纹 → 才轮到"并发刷新撞一次性 RT"那一类（#515）。

这两类此前只能靠推测，现在可以用数据分开。

## 一个建议

如果方便，建议面板在 systemd 模式下：
1. 读取失败时，尝试 `--namespace` 探测（或在提示里明确列出"若使用了 `LogNamespace=`，需要加 `--namespace`"）；
2. 对"连续 N 轮回填为空"给出**可见告警**（现在完全静默，整整一天没人发现）。

这两条能避免其他部署重复踩同一个坑。
