# 号池凭证被吊销：代码级分析报告

> 性质：只读分析（未修改任何代码、未重启服务、未改动凭证）
> 对象：WorkBuddy Manager v2.12.x 网关 + 面板，一套 35 账号部署
> 时间窗口：2026-11-25 ~ 2026-12-03
> 原则：每条结论都标注证据出处；无证据的只说"候选机制"，不做概率包装

---

## 一句话结论

**"凭证被吊销"是上游对普通请求明确返回 `invalid_token/revoked`，不是本地误判；但本地存在三条路径能把自己变成"重复使用已轮换令牌"的一方，其中"刷新成功但落盘失败、重启后回滚到旧 token"已被源码注释承认风险且无回滚动作——在补齐"凭证指纹前后对照"的日志之前，无法判定 12-02 那 8 个号是否踩的就是这条路径。**

---

## 1. 症状与数据（事实）

| 项 | 数值 | 出处 |
|---|---|---|
| 当前账号 | 35（15 可用 / 20 不可用） | `/status` |
| 12-02 被吊销 | 8 个，`access_token_revoked` | `state.json` 的 `reason` |
| 首次拒绝时间窗 | 12-02 15:25 ~ 19:39（约 4 小时） | `state.json` |
| 这些凭证文件写入时间 | 集中在 11-30 ~ 12-01 | `auths/*.json` mtime |
| 凭证记账到期日 | 12-28 / 12-29（距自然过期近一个月） | `auths/*.json` |
| 同期被吊销号的请求量 | 12 ~ 362 次/日（差 30 倍） | `request_logs` |
| 11140 封禁 | 6 个 | `state.json` |

---

## 2. 判定链：`access_token_revoked` 究竟意味着什么

**代码路径**：`internal/upstream/auth_error.go:59-75`

```go
func (e *Error) bindCredential(req *http.Request, headers http.Header, accessSnapshot string) *Error {
    if e.Kind != ErrAuthRejected && e.Kind != ErrSessionDead { return e }
    bearer, sentBearer := strings.CutPrefix(req.Header.Get("Authorization"), "Bearer ")
    if sentBearer { accessSnapshot = bearer }
    e.CredentialVersion = auth.TokenVersion(accessSnapshot)
    // A refresh rejection concerns the refresh operation and cannot establish
    // that the access token presented to other endpoints was revoked.
    if e.Status == 401 && sentBearer &&
        req.Header.Get("X-Refresh-Token") == "" &&
        e.CredentialVersion != "" && reportsTokenRevocation(headers) {
        e.AuthReason = auth.AccessTokenRevoked
    }
    ...
}
```

而 `reportsTokenRevocation`（`auth_error.go:17-50`）要求响应头形如：

```
WWW-Authenticate: Bearer error="invalid_token", error_description="…revoked…"
```

且 `auth_error.go:14-15`：

```go
var revokedWord        = regexp.MustCompile(`\brevoked\b`)
var uncertainRevocation = regexp.MustCompile(`\b(?:not|never|or|may|might|could|possibly)\b`)
```

**含义（可确定）**：

1. 这条状态只可能来自**普通请求**（chat / billing / checkin 等），排除刷新请求被误标；
2. 上游用的是 OAuth 标准错误码 `invalid_token`，描述里明确出现 `revoked`；
3. 因此 12-02 不是本地的分类错误，而是**上游在说"你手里这个 access token 已作废"**。

**这一步同时排除了一个常见误判**：把刷新失败当成吊销。

---

## 3. 已排除的假设（有明确反证）

| 假设 | 反证 | 出处 |
|---|---|---|
| 面板与网关设备身份不一致，被判"两台设备" | 两侧派生算法逐字一致：`sha256("wb2a:{purpose}:{uid}")[:36]` | 面板 `server/services/realm.py:242-271`；网关 `internal/upstream/headers.go:166-178` |
| 刷新走的是非官方渠道 | 网关发 `X-Auth-Refresh-Source: plugin`，与官方客户端一致 | `internal/upstream/headers.go:467-476` |
| 面板批量刷新导致轮换 | 面板 11-29~12-03 的刷新类审计 **0 条**；仅有 6 次后台登录（来源 4 个不同 IP） | `audit_logs` |
| 网关重试导致同一 RT 被用两次 | `RefreshToken` 为单次请求，无重试循环 | `internal/upstream/client.go:1160-1240` |
| 凭证文件串号/重复 | 35 份凭证：无重复 uid、无重复 token | `auths/*.json` |
| 网关长期持有旧 token（文件已换、内存不换） | 有目录轮询热加载，5 秒一次 | `internal/pool/watch.go:28-140`，`cmd/server/main.go:77` |

---

## 3.5 数据修正：文件 mtime **不等于**令牌轮换（推翻我先前的推论）

初版曾把"凭证文件写入时间"当作"最近轮换过"的证据。逐条核算后不成立：

| 账号 | 文件 mtime | expiresAt | expiresAt − mtime |
|---|---|---|---|
| 幸果 | 12-01 15:00 | 12-29 15:00 | 28 天 |
| henrry | 12-01 10:35 | 12-29 10:35 | 28 天 |
| zy | 12-01 14:23 | 12-29 14:23 | 28 天 |
| 哈哈 | 12-01 14:41 | 12-29 14:41 | 28 天 |
| R-fovik-ii | 11-30 19:46 | 12-28 19:46 | 28 天 |

若该次写入是真正的刷新，响应里 `expiresIn=60d`（`client.go` 注释实测值）会把到期推到 **mtime + 60 天**；
实测只有 **+28 天**，说明这些写入**没有更换令牌**，而是保留原令牌的整份重写
（`SaveAtomic` 会整份重建文件，`auth.go:384-430`；加载时的 realm 补齐也会触发 `auth.go:487-495`）。

**结论**：12-01 那次文件变化不能作为"刚轮换过"的证据，M3（轮换触发吊销）因此失去主要数据支撑。

## 3.6 新增事实：被吊销凭证的**签发时间高度集中**

按 30 天 JWT 寿命反推签发时刻（`expiresAt − 30d`）：

| 状态 | 数量 | 签发时间范围 |
|---|---:|---|
| 健康 | 15 | 11-25 ~ 11-29（分散） |
| **吊销** | **8** | **11-28 19:46 ~ 11-29 15:00（约 19 小时内）** |
| 需重登 | 6 | 11-22 ~ 11-25 |
| 封禁 | 6 | 11-22 ~ 11-30 |

即：**8 个被吊销的令牌全部签发自同一批重登操作**。但同一批次里也有健康号
（例如 11-28 19:45 签发的是健康、19:46 签发的被吊销；11-29 14:22~15:00 那批里健康与被吊销各半），
所以"批次"不是充分条件。

## 3.7 凭证属性没有任何区分度

对 35 份凭证逐项对比：`realm` 全为 `cn`、`enterpriseId` 全空、`proxy` 全无、
`device_token` 全无、`weight` 仅 1 个。**吊销组与健康组在这些属性上完全一致**，
排除了"某类凭证配置导致被吊销"的猜测。

---

## 4. 仍然成立的机制候选（每条都标注"需要什么证据才能定性"）

### M1 刷新成功但落盘失败 → 重启后回滚到旧 RT → 平台视为重放

- **代码证据**：刷新只改内存（`client.go:1233-1239`），写盘由调用方做；
  失败时**只记日志、不回滚内存**：
  ```go
  // scheduler.go:580-585（checkin）
  if err := a.SaveAtomic(); err != nil {
      // 刷新成功但落盘失败：重启会用旧 token，必须暴露。
      log.Printf("checkin %s save: %v", ...)
  }
  ```
  ```go
  // scheduler.go:1044-1052（keepalive）
  if err := a.SaveAtomic(); err != nil {
      log.Printf("keepalive %s save: %v", ...)
  }
  ```
- **放大环节**：热加载以**文件为准**（`pool.go:339-356` `upsertLocked`），
  重启或下一次目录变化时，内存里那份新 RT 会被磁盘上的旧 RT 覆盖。
- **后果**：下一次刷新携带的 RT 已被平台轮换过 → 正是"重放"。
- **判决性证据**：`auth_audit` 里该账号 `previous_credential_tag != current_credential_tag` 之后，
  是否出现"同一 `previous` 被再次用于 refresh"。
- **现状**：这些审计事件代码里存在（`client.go:1227-1231`），但**一条都没落盘**。

### M2 两个写者对同一份凭证文件并发写

- **代码证据**：网关写盘是"整份重建"（`auth.go:384-430`：`accessToken/refreshToken/expiresAt/domain/realm/account/device_token/proxy` 全量写）。
- **风险**：面板侧的重登/刷新与网关侧刷新若落在同一时间窗，后写者覆盖前写者；
  由于热加载以文件为准，**先写者的新 RT 可能被永久丢弃**，而它已被平台轮换 → 同样是重放。
- **判决性证据**：同一 uid 在 1~2 秒内出现两次凭证写入（mtime 连续变化）+ 平台侧随后返回 revoked。
- **现状**：无文件锁、无版本校验；12-02 日志缺失，无法验证。

### M3 保活的"14 天强制轮换"与平台令牌寿命的交互

- **代码证据**：
  ```go
  const keepaliveRefreshWindow   = 72 * time.Hour        // scheduler.go:917
  const keepaliveMaxRefreshAge   = 14 * 24 * time.Hour   // scheduler.go:938
  ```
- **数据支持**：**已削弱**。见 3.5：12-01 的文件写入并未更换令牌（+28 天而非 +60 天），
  因此"轮换后 1~2 天被吊销"的时间关系不成立。
- **判决性证据**：`auth_audit` 的 `previous→current` 指纹记录（当前未落盘）。

### M6 令牌签发后被平台单方面作废（签发批次相关）

- **数据支持**：8 个被吊销令牌的签发时刻集中在 19 小时内（11-28 19:46 ~ 11-29 15:00），
  且同批次内健康与被吊销并存（3.6）。
- **机理**：签发时刻的上游侧环境（登录方式、确认设备、IP）决定了该会话后续是否被判无效；
  本地对此完全不可观测。
- **判决性证据**：需要平台侧会话列表或"token 被判无效的原因字段"，本地拿不到。

### M4 上游按"单出口 IP 承载大量账号"做策略性清理

- **事实**：35 个账号共用同一出口 IP、同一套请求头、轮流访问同一接口；
  平台侧看到的画像是"一个客户端用几十个号"。
- **反证不足**：同批 15 个号仍健康；且用户指出"未登录客户端的号也被吊销"——
  说明它与"谁登录过"无关，但与"同一 IP 密集多号"并不矛盾。
- **判决性证据**：换出口线路的账号是否显著更少被吊销（需要一次受控切换）。

### M5 `refresh` 在平台语义里"不可重放"

- **客户端证据**（`app.asar → main/auth-liveness.js`）：
  ```js
  { id: 'login.session.refresh', method: 'POST',
    pathPattern: '/v2/*/auth/token/refresh',
    replayClass: 'forbidden',        // 禁止重放
    commitPoint: 'request-body',
    deadlineMs: 8000, maxEndpointAttempts: 2 }
  ```
  官方客户端自己都把刷新标为不可重放，说明**平台把这当作敏感操作**。
- **意义**：M1/M2 产生的"同一 RT 用两次"在这个语义下足以触发凭证家族作废，
  这与"没有客户端参与也会被吊销"完全自洽。

---

## 5. 证据矩阵

| 机制 | 代码证据 | 数据/实验证据 | 判定 |
|---|---|---|---|
| M1 落盘失败→回滚旧 RT | 强（注释自认风险、无回滚） | **实验排除**：两个号 23 小时只有 1 个指纹，从未刷新 | **❌ 非必要原因** |
| M2 并发写 | 强（整份重建、无锁） | **实验排除**：期间没有任何凭证写入 | **❌ 非必要原因** |
| M3 14 天轮换 | 中（常量在） | 3.5：12-01 写入未换令牌；实验期间也未轮换 | **❌ 非必要原因** |
| M4 单 IP 多账号 | 平台侧 | 画像成立，但本地无对照组可测（见 5.7） | **待外部验证** |
| M5 刷新不可重放语义 | 强（客户端契约） | 实验后不再是必要解释环节 | 保留为背景语义 |
| M6 签发后被平台单方面作废 | 平台侧 | **实验直接支持**：零干预仍被吊销 | **⬆ 升为主要方向** |

> **判决（2026-12-04）**：48 小时对照实验中，两个「完全不碰」的账号在凭证指纹全程未变的情况下被上游吊销，
> 因此 M1/M2/M3 被排除为**必要原因**；吊销来自平台侧（M4/M6），本地凭证操作不是触发条件。

---

## 5.5 反代项目侧的问题（本地代码即可确认，非推断）

这些是**代码事实**，不需要日志就能判定；它们是否直接导致"吊销"仍属未知，但都是可修的自我伤害面。

### R1【高置信】网关 billing 域**没有**设备指纹头，而注释声称有

- `injectAccountStableHeaders`（`headers.go:186`，注入 `X-Machine-ID` / `X-Session-ID`）
  **只被 `CommonHeaders` 调用一次**（`headers.go:215`）。
- `BillingHeaders`（`headers.go:440-466`）**没有调用它**，只注入 `X-User-Id` / `X-CodeBuddy-Request` / `Accept-Language` / UA / `X-Domain`。
- 而 `CommonHeaders` 的注释明确写着：
  > `X-Machine-ID / X-Session-ID：按 uid 稳定派生的账号级设备头（见 injectAccountStableHeaders）。`
  > `（chat 经 ChatHeaders 叠加 CommonHeaders 天然继承；**billing 域另行注入**）`

  → **注释与实现不符**：billing 域实际上什么设备头都没有。

- 面板侧早已独立发现这个问题并主动补齐（`server/services/realm.py:455-466`）：
  > 「注意这里与上游现状**有意的差异**：上游 BillingHeaders 的注释写着「billing 域另行注入」，
  > 但代码里并没有真的调用 injectAccountStableHeaders —— 也就是上游自己的 billing 域
  > （签到/积分/trial）实际上没带这两个头（注释与实现不符）。」

**后果**：同一个 access token，在 chat 路径表现为"设备 A"，在 billing 路径（签到 / 旅行 / 积分 / trial）
表现为"没有设备"。这两条路是最敏感的身份端点。

### R2【高置信】全部账号 `device_token` 为空 → billing 连设备 token 都没有

`resolveDeviceToken`（`headers.go:146-157`）：账号无 `device_token`、Client 无默认值、无 token 文件
→ 返回空 → 不注入 `X-Device-Token`。
实测 35/35 账号 `device_token` 均为空（见 3.7）。

**叠加 R1**：网关的 billing 请求**既无 `X-Machine-ID`、也无 `X-Session-ID`、也无 `X-Device-Token`**，
只剩一个 Bearer。

### R3【高置信】刷新成功但落盘失败 → 不回滚内存 → 重启后旧 RT 重放

`internal/scheduler/scheduler.go:582-585`（checkin）与 `1044-1052`（keepalive）都只 `log.Printf`，
不恢复刷新前的快照；而热加载**以文件为准**（`pool.go:339-356`）。
→ 内存里是新 RT、磁盘是旧 RT；重启/下次目录变化时被旧值覆盖 → 下一次刷新携带**已被轮换的 RT**。

### R4【中】两个写者对同一凭证文件无锁、无版本校验

`auth.go:384-430` 的 `SaveAtomic` 是**整份重建**（accessToken/refreshToken/expiresAt/domain/realm/account/...）。
面板侧的重登/刷新与网关侧刷新同时发生时，后写者覆盖前写者，先写者的新 RT 被永久丢弃。

### R5【中·放大器】401 之后**没有冷却**，同一凭证连续 3 次即禁用

- `handler.go:1396-1401`：`ErrAuthRejected` → `NoteCredentialAuthFailure(..., false)`，
  第二个参数 `immediate=false`，**也没有 Cooldown 调用**；
- `internal/pool/entry.go:599`：`const sessionDeadThreshold = 3`。

**含义**：一旦某个账号被上游吊销，它仍然**立刻可被选中**；只要 3 个不同请求在短时间内抽到它，
就会被禁用并标记 `access_token_revoked`。这解释了"吊销后数小时内集中禁用 8 个"的时序，
也说明**吊销本身**与**禁用**是两件事：我们只能解释后者，解释不了前者。

---

## 5.6 实验判决（2026-12-04 10:14）：吊销与本地凭证操作无关

**设计**：3 个健康账号，48 小时内不登录客户端、不手动刷新、不重扫，只参与正常转发；
每 30 分钟记录凭证指纹前 12 位、文件 mtime、状态与原因。

**结果（已观测 23 小时，139 条采样）**：

| 账号 | 观测期内出现过的凭证指纹 | 结局 |
|---|---|---|
| `6a164540` | **仅 `1eb9055d09aa`（1 个值，全程未变）** | 12-03 19:30 **被吊销** |
| `60ee35ad` | **仅 `8d01283adb05`（1 个值，全程未变）** | 12-03 19:26 **被吊销** |
| `c5a95e2c` | 仅 `0c78b51ad54e` | 仍存活 |

**判读**：指纹全程只有一个值，等价于「这 23 小时里从未发生任何凭证写入/轮换」。
在这样的条件下仍被上游吊销 → **吊销不需要任何本地凭证操作**。

**因此**：M1（刷新落盘失败）、M2（并发写）、M3（14 天轮换）都被排除为**必要原因**。
此前所有依赖「有人碰过这个号」的解释（含双端互踢）一并被排除。

## 5.7 为什么本地无法验证「单出口 IP」假设

### 结构性障碍

全部 35 个账号共用**同一个出口 IP**、同一套请求头、同一个上游接口，**没有任何对照组**。
在没有第二个出口的情况下，「IP 密度导致吊销」既不能证实也不能证伪。

### 本地可测维度已全部失效（逐项实测）

| 维度 | 实测结果 | 是否可区分 |
|---|---|---|
| 令牌年龄（吊销时刻 − 签发时刻） | 吊销组 3.1 ~ 8.1 天；存活组 2.8 ~ 6.8 天 | ❌ 完全重叠 |
| 签发批次 | 同一分钟签发，一个健康一个被吊销（11-28 19:45 / 19:46） | ❌ |
| 凭证属性 | realm/proxy/device_token/enterpriseId 四类状态全同（3.7） | ❌ |
| 刷新活动 | 实验期间零刷新仍被吊销（5.6） | ❌ |
| 逐账号请求量 | **无法获取**（见下） | ❌ |

### 观测回归（新发现，需修复才能继续分析）

`request_logs.account` 字段自 **2026-12-03 09:46** 起全部为 NULL：

```
12-01: 总 5150，有账号归属 5149
12-02: 总 5326，有账号归属 5326
12-03: 总 5309，有账号归属 1104     ← 09:46 之后归零
12-04: 总 1079，有账号归属 0
```

没有逐账号归属，就无法回答「被吊销的号在吊销前是否超量」这类问题，IP/流量假设也就失去了本地证据来源。

### 唯一可行的验证路径

给 2~3 个账号绑定**不同出口线路**，与同 IP 账号做同期对照，观察吊销率差异。
这需要线路资源，属于外部条件，不是代码问题。

---

## 6. 判决性实验与观测缺口

### 正在跑（无需干预）

48 小时对照实验：3 个健康账号完全不碰（不登录客户端、不手动刷新、不重扫），
每 30 分钟记录凭证指纹前 12 位 / 文件 mtime / disabled / reason / 积分。
- 指纹变化 → 期间仍发生了刷新（M3 成立方向）
- `disabled + revoked` 而指纹未变 → 上游单方面行为（M4 方向）
- 指纹不变且健康 → "不碰就稳定"

### 必须补的观测（这才是本次真正的缺口）

| 缺口 | 现状实测 |
|---|---|
| `auth_audit`（含前后指纹） | 代码有 4 处调用，日志中**仅 1 条** |
| 网关应用日志 | 11-30 后几乎为空（每天只剩 2~7 行 systemd 启动行） |
| 12-02 当天日志 | journal 与 syslog **均无记录** |
| journald 丢日志 | 历史出现 `Suppressed 925482 messages` |

**没有这些，M1/M2 永远无法证实或排除。**

---

## 7. 建议

### 不改代码即可做（推荐先做这一条）

1. 放宽 gateway 服务的 journald 限流（`LogRateLimitIntervalSec=0`），
   并把 journal 容量调大（`SystemMaxUse=500M`）。
   成本：一处 systemd drop-in + 一次 daemon-reload；可回滚；不触碰业务逻辑。
2. 让 `auth_audit` 落盘后，写一个只读脚本，按 `previous_credential_tag`
   反查"同一旧指纹是否被第二次用于 refresh"——M1/M2 的真假一目了然。

### 若要改代码（需另行确认，本次不做）

- M1 的最小归属修复点在**刷新调用方**（`scheduler.go` 两处）：落盘失败时把内存回滚到刷新前的快照，
  并计入失败计数，而不是静默保留新 token。
- M2 的最小归属修复点在**凭证文件写入**：加文件锁 + 读-改-写前的版本校验（或比较 mtime）。

---

## 8. 附：本报告引用的代码位置

```
internal/upstream/auth_error.go:14-15, 17-50, 59-75     吊销判定
internal/auth/version.go:9                              access_token_revoked 常量
internal/upstream/headers.go:166-178, 195-216, 467-476 设备身份派生 / 公共头 / 刷新头
internal/upstream/client.go:1160-1240                  刷新：单次请求、只改内存
internal/upstream/client.go:1227-1231                  刷新成功的指纹审计（未落盘）
internal/pool/watch.go:5-30, 81-140                    目录轮询热加载（5s）
internal/pool/pool.go:317-356                          SyncToDir/upsert 以文件为准 + 令牌变化自动复活
internal/auth/auth.go:384-430                          SaveAtomic 整份重建
internal/scheduler/scheduler.go:580-585, 1044-1052     落盘失败只记日志、不回滚
internal/scheduler/scheduler.go:917, 938, 947          72h 窗口 / 14 天强制轮换 / 24h 兜底
server/services/realm.py:242-271                       面板侧同一派生算法
app.asar → main/auth-liveness.js                       refresh 契约（replayClass: forbidden）
app.asar → main/common2.js                             refresh 端点与请求头
```
