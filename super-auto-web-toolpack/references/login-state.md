# 登录态：什么时候该接管、怎么接、怎么复用

> 本文是实战沉淀（2026-11，淘宝/天猫、京东、拼多多、抖音商城、猫头鹰官网、国认监委）。
> 核心一句话：**登录由人完成，浏览器必须是原生进程，脚本只在登录之后以 CDP 冷附着。**
> 不要试图用自动化框架「代替人登录」——那不是技术问题，是识别问题。

---

## 1. 先判断：这个站要不要登录

| 现象 | 判定 | 处理 |
|---|---|---|
| 200 但正文只有骨架 / 空列表 / 「加载中…」 | 需 JS 渲染 | 升 T1，**不是**登录问题 |
| 「亲，请登录」「请先登录」「登录后查看价格」 | 登录墙 | 走本文流程，T3 人工 |
| 滑块 / 点选 / 拖拽验证 | 人机验证 | 走本文流程，人在窗口里点 |
| 登录按钮点了没反应 / 弹窗空白 | **自动化被识别** | 换原生浏览器（见 §2） |
| 「检测到自动化程序」「请使用手机 App」 | 明确拒绝自动化 | 放弃该站登录，只用非登录态或换数据源 |

**软登录墙不升级**：换指纹解决不了登录，且越过工具边界——报给用户。

---

## 2. 登录必须用原生浏览器（最关键的一条）

### 反面教材（会浪费你一整天）

```python
# ❌ patchright / playwright 的 launch_persistent_context 起浏览器，让用户在里面登录
ctx = p.chromium.launch_persistent_context(profile, channel="msedge", headless=False)
page.goto("https://www.taobao.com")
# 用户点「登录」→ 没反应；扫码弹窗不出；页面跳转被静默吞掉
```

实测症状（淘宝）：
- 点「登录」**静默无反应**，或弹窗一闪即闭；
- 同窗口 CDP 侧报 `net::ERR_ABORTED; maybe frame was detached`；
- 再操作就 `Connection closed while reading from the driver`（driver 直接崩）；
- 控制台 `navigator.webdriver === true`，风控脚本据此拒绝登录动作。

### 正确姿势

```bash
# 1) 原生 msedge，独立 profile，固定端口；用户在这个窗口里自己扫码/输密码
"%ProgramFiles(x86)%\Microsoft\Edge\Application\msedge.exe" \
  --remote-debugging-port=9333 \
  --user-data-dir="<ABS>\data\cache\tmall_profile" \
  --no-first-run --new-window "https://www.taobao.com"
```

```python
# 2) 脚本只做「冷附着」，不负责登录
browser = p.chromium.connect_over_cdp("http://127.0.0.1:9333")
ctx = browser.contexts[0]
page = ctx.pages[0] if ctx.pages else ctx.new_page()
```

要点：
- **一个平台一个 profile 一个端口**：淘宝 9333 / 京东 9351 / 拼多多 9361 / 抖音 9371。
- 端口用固定值，不要动态分配——脚本要能盲连。
- `--user-data-dir` 必须绝对路径；同一 profile 不能同时被两个浏览器实例打开（会生成 `SingletonLock`，第二个进程直接退出）。
- 登录完成后**不要关窗口**：后续所有抓取都复用这一只浏览器，直到任务结束。

---

## 3. 登录成功的判据：只看 cookie，不看页面文字

页面文案不可靠（未登录也能显示「我的订单」入口）。用 CDP 读 cookie，**只读不导出**：

```python
cookies = ctx.cookies()                       # playwright 侧
names = {c["name"] for c in cookies}

CHECKS = {
    "taobao":  {"tracknick", "_tb_token_"},   # 有 tracknick 才算真登录
    "tmall":   {"tracknick", "_tb_token_"},
    "jd":      {"thor", "pin"},
    "pdd":     {"pdd_user_uin"},              # 缺它就是未登录
    "douyin":  {"sessionid"},
}
ok = CHECKS[platform] <= names
```

- cookie 数量不作判据（游客也可能几十个），**关键 cookie 名**才是判据。
- 不要把 cookie / storage_state 落盘到仓库；需要跨进程复用时，也只留在浏览器 profile 目录里（并且该目录必须排除出打包与 git）。

---

## 4. 已登录 ≠ 免疫风控

京东实测：登录态齐全（`thor`+`pin`）的情况下，`item.jd.com/<sku>` 仍返回
「PC频控页 · 暂时无法展示该商品的信息」，再试变「京东验证」；`search.jd.com` 结果卡从 60 张掉到 0 张。
本地限速器显示当日用量仅 19/120、冷却 0 —— **是对方按 IP/账号频控，不是你调得不够慢**。

结论与动作：
1. 登录态解决的是「权限」，不解决「频率」。
2. 命中风控页（`PC频控页`、`京东验证`、`punish`、`czLogin`、`访问异常`）立刻停手，当天不再重试同一路径。
3. 记录到站点画像：`{domain: {risk: "ip-freq-control", resume_after: "<日期>"}}`，下次直接换路径。
4. 需要更强的隔离时，路由层出口 IP 也要换（住宅代理）；仅换 UA/指纹无效。

---

## 5. 页面卡死会拖垮整只浏览器（连带 CDP 握手）

实测：`s.taobao.com/search`、`search.jd.com` 在登录态下也会长时间不返回；
挂起页会让**整个浏览器的 CDP 握手排队**，随后所有 `connect_over_cdp` 超时（180s），
你以为是浏览器崩了，其实是某只 page 卡在导航里。

约定：
```python
page.set_default_timeout(15000)
page.goto(url, wait_until="commit", timeout=20000)   # 只等响应头，不等资源
page.wait_for_selector("a[href*=item.htm]", timeout=15000)
```
- 抓取前先 `page.title()` 或 `page.evaluate("1")` 做一次轻量探活；无响应就换新 page。
- 已知会挂起的入口（`search.jd.com`、`s.taobao.com/search`）优先改用「店铺页 / 类目页 / 聚合接口」。

### 卡死后的恢复步骤（照做即可）

```bash
# 1) 只杀该 profile 的进程
wmic process where "name='msedge.exe' and CommandLine like '%tmall_profile%'" call terminate
# 2) 删锁文件（profile 目录下）
rm -f "<profile>/SingletonLock" "<profile>/SingletonCookie" "<profile>/SingletonSocket"
# 3) 重开原生 Edge，先访问首页确认 200，再交给脚本附着
```

---

## 6. 一次只开一只受控浏览器

- patchright 的 driver 是单例，**同时连两个 CDP 端口会崩**（报 `Node.js vXX` 后全部超时）；
- `taskkill /IM msedge.exe` 会连带杀掉用户自己的浏览器窗口——按 profile 精确杀，别按进程名杀；
- 需要多账号时：多 profile × 多端口，但**串行**使用，一次只驱动一只。

---

## 7. 少数站点：登录这条路直接封死

抖音商城：用自动化浏览器点登录会被明确拒绝（「检测到自动化程序或命令行会拒绝登录」）。
这类站点只能：
1. 只用非登录态可得的公开信息（搜索聚合、站点地图、公开榜单）；
2. 或换数据源（聚合 API、第三方比价、官方开放数据）。

**不要**为了登录去改指纹/注入脚本对抗检测——收益极低，且越界。

---

## 8. 落地清单（新站点接入时逐条过）

- [ ] 先用 T0 直连，确认到底是「要登录」还是「要 JS」还是「要换 IP」
- [ ] 要登录 → 原生 Edge + 独立 profile + 固定端口，人来登录
- [ ] 登录后 CDP 冷附着，用**关键 cookie 名**验证，不导出 cookie
- [ ] profile 目录纳入排除表（不进 git、不进安装包、不进分享包）
- [ ] 首页 → 列表页 → 详情页逐级探活，确认没有挂起页
- [ ] 限速器按域配置（间隔 + 日预算 + 关键词冷却），命中风控词当天停手
- [ ] 站点画像记 `requires_login / last_ok_tier / risk / resume_after`，下次不必重新试错
