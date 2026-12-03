# Issue 草稿：billing 域的注释与实现不符 —— `BillingHeaders` 实际没有注入 `X-Machine-ID` / `X-Session-ID`

> 用途：可直接提交到 `ithtelab/workbuddy-manager`
> 核对版本：v2.12.2 与 v2.12.3 的 upstream 源码（行号以 v2.12.3 为准）

---

## 标题

`fix(upstream): billing 域补注入 X-Machine-ID / X-Session-ID（注释与实现不符）`

## 现象

同一个账号的 access token：

- **chat / refresh 路径**：带 `X-Machine-ID` + `X-Session-ID`；
- **billing 路径**（签到 / 旅行 / 积分 / 余额 / trial / growth）：**一个都没有**。

也就是说，从上游视角看，同一个 token 在两条路上分别是「设备 A」和「无设备身份的裸 Bearer」。

## 三方对照（这就是问题本身）

### ① 注释声称「billing 域另行注入」

`upstream/internal/upstream/headers.go:211-215`

```go
// X-Machine-ID / X-Session-ID：按 uid 稳定派生的账号级设备头（见
// injectAccountStableHeaders）。注入在 CommonHeaders 而非 ChatHeaders——hub 在
// 所有出站路径的公共 headers() 注入（wb_accounts.py:250-251），本网关同样全覆盖
// （chat 经 ChatHeaders 叠加 CommonHeaders 天然继承；billing 域另行注入）。
c.injectAccountStableHeaders(req, a)
```

### ② 实现里并没有「另行注入」

`headers.go:440-465`（`BillingHeaders` 全文）：

```go
func (c *Client) BillingHeaders(req *http.Request, a *auth.Auth) {
	req.Header.Set("Authorization", "Bearer "+a.AccessTokenValue())
	req.Header.Set("Accept", "application/json")
	req.Header.Set("Content-Type", "application/json")
	c.injectCodeBuddyRequest(req)
	req.Header.Set("Accept-Language", acceptLanguageFor(a))
	if c != nil && c.UserAgent != "" { ... } else if ua := c.billingUA(); ua != "" { ... }
	if a.UID != "" { req.Header.Set("X-User-Id", a.UID) }
	if a.EnterpriseID != "" { ... }
	if d := a.DomainValue(); d != "" { req.Header.Set("X-Domain", d) }
	// 设备风控头：billing 域（report/travel/balance/checkin）同样注入（见 resolveDeviceToken）。
	c.injectDeviceToken(req, a)
}
```

- 没有 `injectAccountStableHeaders`；
- 唯一注入的设备类头是 `injectDeviceToken`，而它只在 `a.DeviceToken` 非空时才生效；
- 全仓 `injectAccountStableHeaders(` 只有两处：定义（`headers.go:186`）与 `CommonHeaders` 内的调用（`headers.go:215`）。

### ③ 面板侧已按「注释声称的意图」实现，并把这个差异写进了注释

`server/services/realm.py:455-466`

```python
# 账号级设备指纹头（X-Machine-ID / X-Session-ID）。
#
# 注意这里与上游现状**有意的差异**：上游 BillingHeaders 的注释写着「billing
# 域另行注入」，但代码里并没有真的调用 injectAccountStableHeaders —— 也就是
# 上游自己的 billing 域（签到/积分/trial）实际上没带这两个头（注释与实现不符）。
# 我们按**注释声称的意图**实现（全路径覆盖）：billing 正是我们直连的那批端点，
# 少发这两个头等于把「不像官方客户端」的形态留在最敏感的路上。
h.update(device_fingerprint_headers(uid))
```

**结论：这是一个已知的注释/实现不一致，面板侧绕过去了，网关侧没有。**

## 影响面

走 `BillingHeaders` 的出站请求（v2.12.3 源码核对）：

| 文件 | 行 | 用途 |
|---|---|---|
| `internal/upstream/report.go` | 39 | 活跃上报 |
| `internal/upstream/travel.go` | 59 | 旅行 / 猫任务 |
| `internal/upstream/growth_reward.go` | 经 `billingJSON` | 成长奖励 |
| `internal/scheduler`（签到 / 余额） | 经 `billingJSON` | 每日签到、积分查询 |

这些正是最需要「像官方客户端」的端点，却是设备身份最缺失的请求。

**附带观察（不作为因果结论）**：部署中常见「billing 401 但 chat 正常」的现象；
该形态差异是其中一个可能的相关因素，但没有日志可证。

## 建议的最小修复

在 `BillingHeaders` 里补一行（位置紧接 Authorization 之后，与 `CommonHeaders` 的注入时机一致）：

```go
req.Header.Set("Authorization", "Bearer "+a.AccessTokenValue())
c.injectAccountStableHeaders(req, a)   // ← 补这一行
```

或者更彻底：把 `injectAccountStableHeaders` 提到 `CommonHeaders` / `BillingHeaders` / `RefreshHeaders`
三者共用的入口，避免以后再出现「某个域忘了注入」的同类问题。

## 可加的回归测试（不需要真实账号）

```go
a := &auth.Auth{UID: "test-uid-123"}
r := mustRequest(t)
c.BillingHeaders(r, a)
if got := r.Header.Get("X-Machine-ID"); got == "" {
    t.Errorf("billing X-Machine-ID empty; want derived id for uid")
}
if got := r.Header.Get("X-Session-ID"); got == "" {
    t.Errorf("billing X-Session-ID empty; want derived id for uid")
}
// 与 chat 的一致性：同一 uid 两路应得到相同值
```

现有 `headers_p0_test.go` 只断言了 `Accept`（chat=event-stream、billing=application/json），
没有覆盖设备指纹头，所以这个缺口一直没被测出来。

## 版本核对

| 版本 | 是否仍有该缺口 |
|---|---|
| v2.12.2 | 是（`injectAccountStableHeaders` 仅 186/215 两处） |
| v2.12.3 | **是**（同上，`BillingHeaders` 440-465 无调用） |

## 备注

该问题不影响聊天主链路，只在 billing 域造成「设备身份缺失」的不一致形态；
修复风险很低（一行调用 + 一条测试），但需要确认不会与「无 device_token 的存量账号」
产生冲突——`injectAccountStableHeaders` 只依赖 uid，不依赖 device_token，因此对存量账号同样生效。
