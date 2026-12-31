# DSH Connect Lingxi

把 WPS 灵犀接入 DeepSeek Harness（DSH）Desktop 的社区插件：用本机 WPS 灵犀登录态提供模型调用、账号池、余额查询与 DSH 工具协议桥接。非 WPS / DeepSeek 官方项目。

## 一、拟解决的问题

- DSH Desktop 只能使用内置或已适配的模型提供商，WPS 灵犀的模型与额度无法直接作为 DSH 的模型来源。
- WPS 灵犀的本机登录态（cookie / sid）与 cowork WebSocket 协议不是 DSH 的协议，需要一层适配器翻译成 DSH 的 LlmAdapter 流式输出。
- 灵犀可能有多个账号（多个 sid），额度分散，缺少统一的账号池、余额显示与自动签到。
- 灵犀返回的工具调用是文本标记（`<dsh_tool>…</dsh_tool>` 或 JSON），需要校验并转成 DSH 原生 `tool-call-delta`，同时不能绕过宿主权限审批。

## 二、有什么用

- 在 DSH Desktop 里把 WPS 灵犀当作模型提供商使用：模型目录、流式输出、模型倍率徽标。
- 多账号池：自动选择可用账号、模型禁用、轮询间隔设置、每日自动签到。
- 在输入框模型选择器旁显示当前账号的智点余额徽标「✦ 灵犀 N 智点」，点击可查看脱敏的多账号余额明细并手动刷新。
- 把 DSH 宿主本轮提供的工具 schema 桥接给灵犀，灵犀发起的工具调用经校验后交回 DSH 宿主执行；工具权限与执行始终由 DSH 宿主决定。
- 凭据、限流、网络、上游及工具协议异常统一返回非空 `failure.code`；云端沙箱结果不会被当作已授权的本地执行。

## 三、实现思路

1. **以 DSH bundle（cordis 插件）形式注册**：`src/index.mjs` 通过 `ctx.llm.registerAdapter` 注册 provider `lingxi`，通过 `registerConfigurableProviders` / `registerModelDiscovery` 暴露模型目录，并在 `ctx.webServer` 注册仅本机环回可访问的 HTTP 路由。
2. **本机凭据与账号池**：从本机 WPS 灵犀用户目录只读发现多个 sid，解密本地 cookie（`src/credential/`），由账号池（`src/pool/`）负责选号、轮换、状态持久化与自动签到。
3. **双通道**：本轮有宿主工具时优先走灵犀 agent-runtime 原生 HTTP/SSE `tool_calls`（会话 → run → completion 三步）；没有宿主工具的普通对话走 cowork WebSocket 流式通道。
4. **严格的工具边界**：`src/host-tools.mjs` 只认本轮 `GenerateOptions` 提供的工具，校验名称与 JSON Schema；无效调用最多给模型 3 轮纠错机会，混合批次原子拒绝；插件从不执行工具，只产出 `tool-call-delta` 交回宿主。
5. **界面与接口**：`client.js` 提供 DSH 设置页（账号、开关、模型、余额）；`src/routes.mjs` 提供 `/plugins/dsh-connect-lingxi/*` 本机环回接口（同源校验，响应不含 sid）。

## 四、具体实现方案

| 模块 | 职责 |
| --- | --- |
| `src/index.mjs` | DSH bundle 入口：注册 provider `lingxi`、模型发现、本机路由；启动时刷新账号池并定时执行自动签到（5 分钟一轮，按北京时间当日幂等） |
| `src/adapter.mjs` | DSH LlmAdapter 实现：`listModels` 与流式生成，把灵犀响应转成 DSH 的 StreamChunk（text / reasoning / tool-call / usage / finish），模型目录缓存 5 分钟 |
| `src/host-tools.mjs` | 宿主工具边界：可见工具过滤、schema 校验、工具调用恢复、缺失工具判定 |
| `src/cowork/` | cowork WebSocket 协议与灵犀 agent-runtime 原生 HTTP/SSE 通道（`protocol.mjs`、`stream.mjs`、`native.mjs`、`index.mjs`） |
| `src/credential/` | 读取并解密本机 WPS 灵犀登录态（Chrome cookie 解密） |
| `src/pool/` | 账号池：本机多 sid 发现（`local-cookies.mjs`）、状态与设置持久化（`state.mjs`）、轮换与自动签到（`index.mjs`） |
| `src/upstream/` | 灵犀上游接口（余额、模型目录等） |
| `src/routes.mjs` | 本机环回 HTTP 路由：设置页接口与余额接口 |
| `src/types.ts` | 路由契约类型 |
| `client.js` | DSH 设置页界面（账号、开关、模型、余额徽标） |
| `cordis.patch.yml` | 把插件注册进 DSH 的 cordis 组合 |

## 五、最后一次更新（0.5.9，2026-11-17）

- 输入框模型选择器旁显示「✦ 灵犀 N 智点」余额徽标：只在当前会话选择 `lingxi` 时显示，选择其他提供商时自动隐藏，不干扰原模型倍率徽标。
- 新增仅本机环回可访问的 `GET /plugins/dsh-connect-lingxi/credits`，以及用户点击刷新时才调用的 `POST /plugins/dsh-connect-lingxi/credits/refresh`：前者用已有余额缓存，后者强制重读上游余额。
- 余额读取复用真实 `credit_type=total` 接口，经账号池的选号规则确定当前使用账号；只显示该账号剩余智点，不把不同账号余额相加，也不把模型倍率或促销标识当成余额。未知余额显示 `—`，合法零余额显示 `0`。
- 点击余额徽标可查看脱敏的多账号余额明细，标记当前使用账号并手动刷新；返回内容不包含 `wps_sid`、账号 ID、Cookie、逐笔授权数据及诊断路径。
- 本版本源码、离线测试及上游只读验收已完成，仍需在 DSH Desktop 安装 0.5.9 后目视确认本机插槽显示效果；不会热修改正在使用的 0.5.8。

## 六、怎么用（DSH Desktop）

- 安装并在 DSH Desktop 完整重启后，在模型选择器里选择提供商「WPS 灵犀」（provider id：`lingxi`），模型列表来自灵犀模型目录。
- 在 **设置 → 插件 → DSH Connect Lingxi**（或插件管理页的对应分区）里管理账号池：自动签到开关、时区、轮询间隔、账号顺序、禁用模型。
- 模型选择器旁会显示当前账号的智点余额徽标；点击可查看多账号余额明细并手动刷新。
- 正常在会话里使用工具：DSH 宿主本轮提供的工具会桥接给灵犀，灵犀的调用会回到 DSH 宿主审批执行；未提供的工具与非法参数会被拒绝。
- 余额与签到需要本机已安装并登录 WPS 灵犀桌面端。

## 七、部署 / 安装 / 运行

### 前置条件

- DSH Desktop（Windows），版本满足 `package.json` 的 peerDependencies：`@deepseek-ai/cordis` >=4.0.2 <5，`@deepseek-ai/dsh-llm`、`@deepseek-ai/dsh-settings` >=0.2.0-rc.2 <0.3.0-0。
- 本机已安装并登录 WPS 灵犀（插件读取它的本地登录态）。
- Node.js（用于 `npm test` / `npm pack`；`test:machine` 需要 `--experimental-sqlite`）。

### 安装（本地打包）

```bash
git clone https://github.com/lenlanF/dsh-connect-lingxi.git
cd dsh-connect-lingxi
npm pack
```

然后在 DSH 的插件管理页用「从本地 tgz 安装」选择生成的 `dsh-connect-lingxi-0.5.9.tgz`，或执行：

```bash
dsh plugin install ./dsh-connect-lingxi-0.5.9.tgz --profile desktop
```

安装后需要**完整重启 DSH Desktop** 才会加载新的插件与客户端界面。

### 运行与验证

```bash
npm test               # 离线测试
npm run test:machine   # 依赖本机 WPS 灵犀登录态与 SQLite 的测试
```

插件入口为 `src/index.mjs`，管理页面为 `client.js`。

## 八、项目参考

- 原生接口协议参考公开社区项目 [xinstart-1/dsh-connect-lingxi](https://github.com/xinstart-1/dsh-connect-lingxi) 中的原生接口规格说明（该项目采用 MIT 许可证）；本仓库的协议实现为独立编写。
- 宿主接口依赖 `@deepseek-ai/cordis`、`@deepseek-ai/dsh-llm`、`@deepseek-ai/dsh-settings`。

## 九、协议说明

- 本仓库暂未声明开源许可证（仓库中没有 LICENSE 文件）；公开可读不代表自动授予复制、再发布及商用许可。
- 参考项目 xinstart-1/dsh-connect-lingxi 采用 MIT 许可证。
- 隐私与安全边界见 [SECURITY.md](SECURITY.md)：仓库只包含脱敏源码，不含 Cookie、`wps_sid`、个人资料、抓取日志和备份。

## 十、重构说明

本次 README 重构（2026-12-31）：

- 按「拟解决问题 → 有什么用 → 实现思路 → 具体实现方案 → 最后一次更新 → 怎么用 → 部署/安装/运行 → 项目参考 → 协议说明」重新组织全文。
- 合并了原先重复的中英文说明与散落的版本更新记录，只保留最后一次更新（0.5.9）的说明；0.5.0–0.5.8 的旧版本记录不再逐条列出。
- 补充了模块职责表、安装与运行步骤、使用方式、参考项目与协议说明。
