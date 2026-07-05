# feat(feishu): segment-level draft streaming

> 给 OpenClaw 内置飞书插件加上段级（segment-level）draft streaming，
> 体感对齐 Discord 内置插件 + QwenPaw 飞书 channel。

**作者**：小木匠（主 agent，仅做调研 / 计划 / 阻塞报告）
**目标开发者**：Claude（拉 raylanlin/openclaw fork，feat/feishu-segment-streaming 分支，按本计划表实现）

---

## 0. 阻塞状态（2026-07-05）

| 阻塞项                           | 状态          | 备注                                                                         |
| -------------------------------- | ------------- | ---------------------------------------------------------------------------- |
| GitHub token `ghp_M2lmyx...93Hx` | ❌ 失效       | `Bad credentials`，`git fetch upstream` 走不通、无法 push                    |
| fork main 跟 upstream main 对齐  | ⏸️ 未完成     | 本地 main = 962e0139b8 (Apr 6)，upstream = 61ac4ec8a0 (Jul 5)，差距 ≈ 3 个月 |
| 新分支 push 到 fork              | ⏸️ 阻塞 token | 需 Raylan 修复认证后才能开干                                                 |

**Raylan 需要做的**（任选其一）：

1. `gh auth login --with-token` 重新注入 PAT
2. 给我一个新的 classic PAT（fine-grained 也行，权限 repo + workflow）
3. 配置 SSH key 到 GitHub（id_deploy_mocraft.pub 已有，agent 没注册）

修复后我立刻做：

- `git fetch upstream main` + `git reset --hard upstream/main` 把 fork main 拉到最新
- 基于最新 main checkout -b feat/feishu-segment-streaming
- 把本地 plan.md 一并 push 上去

---

## 1. 背景

### 1.1 现状

**OpenClaw 内置飞书插件**（`extensions/feishu/`，版本 2026.5.27，社区维护者 @m1heng）：

- 只有一个流式相关文件 `streaming-card.ts` (~400 行)
- 实现了 CardKit streaming card 创建 + 节流增量更新（160ms / 18 char delta）
- **问题**：长任务下用户感知「十几分钟静默，最后一下子冒一堆」
  - 思考段（reasoning）阶段完全静默
  - 工具调用阶段完全静默
  - 一段 message content 整段灌进一张卡

### 1.2 对照：Discord 内置插件

**OpenClaw 内置 Discord 插件**（`extensions/discord/`）:

- `draft-stream.ts` (~180 行) 实现 `createDiscordDraftStream`，基于 `createFinalizableDraftLifecycle`
- `channel.ts` line 88-103 在 `defineChannelMessageAdapter` 里声明：

  ```typescript
  live: {
    capabilities: {
      draftPreview: true,           // 段级流式预览
      previewFinalization: true,    // 段结束立刻 finalize
      progressUpdates: true,        // 工具进度回灌
    },
    finalizer: {
      capabilities: {
        finalEdit: true,
        normalFallback: true,
        discardPending: true,
      },
    },
  },
  ```

- 体感：「用户发消息 → typing → 思考阶段 → 工具进度 → 第一个回答段 → 第二个回答段 → ...」全程可见

### 1.3 对照：QwenPaw 飞书 channel

**QwenPaw Python 实现的飞书 channel**（`~/.local/lib/python3.10/site-packages/qwenpaw/app/channels/feishu/channel.py`）:

- 同样的段级推送机制：`on_streaming_start` / `on_streaming_delta` / `on_streaming_end`
- 三种 stream_type：`{"reasoning", "message"}` — 每个段独立 buffer、独立卡片、独立 finalize
- `_STREAMABLE_TYPES` + `filter_thinking` 可关掉思考流
- `FEISHU_STREAM_MIN_INTERVAL_S = 0.15` 节流（150ms，比 OpenClaw 内置还激进）

**用户体感（Raylan 实际反馈）**：「每个信息输出完之后（开始下一轮工具调用），就会先返回最新的一条信息」

### 1.4 关键结论

**OpenClaw framework 已经把段级 draft streaming 封装在 `plugin-sdk/channel-outbound.ts` 里**（`createFinalizableDraftLifecycle`、`defineChannelMessageAdapter` 的 `live.capabilities`、`resolveChannelStreamingPreviewToolProgress` 等）。

**飞书插件只缺「声明 capabilities」+「按 Discord 模式抄一份 CardKit 版 draft stream」**。完全不需要动 framework 内核。

---

## 2. 目标

### 2.1 体感目标

用户在飞书群里跟木匠对话，体验对齐 Discord：

| 阶段                  | 体验                                                   |
| --------------------- | ------------------------------------------------------ |
| 用户发消息            | 用户消息立刻显示「Typing」reaction 表情                |
| 模型思考（reasoning） | （可选）飞书卡实时更新 `💭 ...`，可见思考进度          |
| 模型调工具            | 飞书卡里出现「📡 search_web("xxx")」进度行             |
| 模型开始回话          | 第一张 message 卡**已建好**，内容随 token 流出更新     |
| 模型回话一段结束      | 该段卡**立刻 finalize**（关闭 streaming + 设 summary） |
| 进入下一轮            | 下一段再建新卡，循环                                   |

### 2.2 功能目标

- 默认开启（用户用 `streaming: true` 即可生效，无需新配置项）
- 兼容当前 `streaming-card.ts` 已有调用方（不让 progress regression）
- 不破坏现有 message tool（heartbeat reaction、approve card 等）
- 飞书 10 QPS / 卡的上限天然由 segment 切换规避

### 2.3 非目标（明确不做）

- ❌ 升级到 `@larksuite/openclaw-lark`（独立插件，跨仓）
- ❌ 改 OpenClaw framework / plugin-sdk
- ❌ 改 CardKit 流式 API（飞书服务端限制）
- ❌ 加新 channel config 字段（除非要 opt-in 关掉某段功能）

---

## 3. 任务拆解（按文件级）

### 任务 1：新建 `extensions/feishu/src/draft-stream.ts`

**目标**：抄 `extensions/discord/src/draft-stream.ts` 的 `createDiscordDraftStream`，把 message CRUD 改成飞书 CardKit streaming card CRUD。

**关键差异**（Discord → Feishu）:

| Discord                                                   | Feishu (CardKit)                                                                                    |
| --------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
| 1 条消息 id（Discord message）                            | 1 张 card id + 1 个 message id（CardKit card_entity 绑定 message）                                  |
| `createChannelMessage(rest, channelId, content)`          | `_send_message(interactive, {type: "card", data: {card_id}})` + 提前 `cardkit.v1.card.acreate(...)` |
| `editChannelMessage(rest, channelId, messageId, content)` | `cardkit.v1.card_element.acontent(cardId, elementId, content, sequence)`                            |
| `deleteChannelMessage(rest, channelId, messageId)`        | `cardkit.v1.card.adelete(cardId)` 或直接保留 finalize（用 settings API 关掉 streaming_mode）        |
| 2000 char message cap                                     | 飞书 streaming card 元素 `content` 上限 30k char，超长截断 + 段切换                                 |
| `minInitialChars` debounce                                | 保留同样 debounce 防首屏干扰                                                                        |

**接口签名参考**（保持 Discord 风格）:

```typescript
type FeishuDraftStream = {
  update: (text: string) => void; // 触发节流 + 增量更新
  flush: () => Promise<void>; // final flush（段结束调用）
  messageId: () => string | undefined; // 当前 message id
  clear: () => Promise<void>; // 取消
  deleteCurrentMessage: () => Promise<void>; // 删掉当前消息
  discardPending: () => Promise<void>; // 丢弃 pending
  seal: () => Promise<void>; // 段结束 finalize
  stop: () => Promise<void>;
  forceNewMessage: () => void; // 下次 update 建新卡（段切换核心 API）
};

export function createFeishuDraftStream(params: {
  client: FeishuClient; // lark_oapi Client
  receiveIdType: "open_id" | "chat_id";
  receiveId: string;
  elementId?: string; // 默认 "streaming_content"
  throttleMs?: number; // 默认 160，下限 100
  minInitialChars?: number; // debounce 首屏
  maxChars?: number; // 默认 30000
  replyToMessageId?: string | (() => string | undefined);
  header?: { title: string; template?: string };
  note?: string;
  log?: (m: string) => void;
  warn?: (m: string) => void;
}): FeishuDraftStream;
```

**实现要点**：

- 第一次 `update`：调 `_create_streaming_card` 拿到 `{card_id, message_id}`，初始化 `lastSentText = ""`，再调 `card_element.acontent` 上推内容
- 后续 `update`：复用 `card_id`，仅 `card_element.acontent` 带递增 `sequence` 推文本
- `flush()`：如果有 pending update 直接 await 一次 final push
- `seal()`：调 `_finalize_streaming_card(card_id, summary, sequence)` 关 streaming_mode + 设 summary
- `forceNewMessage()`：清 `card_id` + `lastSentText`，下次 update 重新建卡
- 错误处理：`create` 失败 → streamState.stopped，update 失败要 warn 但不 stuck（参考 Discord draft-stream.ts:104-108 用 `streamState.stopped = true`）

**参考文件**：

- `extensions/discord/src/draft-stream.ts` (~180 行)
- `extensions/feishu/src/streaming-card.ts` 已有的 `_create_streaming_card` / `_update_streaming_text` / `_finalize_streaming_card` 可复用

**单元测试参考**：`extensions/discord/src/draft-stream.test.ts`

---

### 任务 2：改造 `extensions/feishu/src/streaming-card.ts`

**目标**：把当前 `streaming-card.ts` 拆分 / 重组：

- 保留底层 CardKit card CRUD 函数（`_create_streaming_card`、`_update_streaming_text`、`_finalize_streaming_card`）
- 删掉直接 export 的高层 API（如果有），改成给 `draft-stream.ts` 用的 internal helper
- 老的调用点（如有）需要更新（grep 整仓 `FeishuStreamingSession` 看谁在用）

**注意**：`FeishuStreamingSession` 这类高层类可能要被 `createFeishuDraftStream` 替换。先 grep 看引用。

---

### 任务 3：改造 `extensions/feishu/src/channel.ts`

**目标**：在 `defineChannelMessageAdapter` 加 live capabilities，对接 framework 的 draft stream。

**3a. 加 `live` block**（line 171 当前 adapter 内）:

```typescript
const feishuMessageAdapter = defineChannelMessageAdapter({
  id: "feishu",
  live: {
    capabilities: {
      draftPreview: true,
      previewFinalization: true,
      progressUpdates: true,
    },
    finalizer: {
      capabilities: {
        finalEdit: true, // 用 settings API 关 streaming_mode（已实现）
        normalFallback: true, // finalizer 失败 fall back 到 plain text（已实现于 on_streaming_end）
        discardPending: true, // discard pending updates（draft-stream 已实现）
      },
    },
  },
  durableFinal: {
    capabilities: {
      text: true,
      media: true,
    },
  },
  send: {
    text: async (ctx) => {
      /* 不变 */
    },
    media: async (ctx) => {
      /* 不变 */
    },
  },
});
```

**3b. 接 Typing reaction**：

- 用户消息进来时（line 901 现有 `_add_reaction(message_id, "Typing")`）—— 已经存在，**确认是否在所有路径触发**
- 完成时 `_add_reaction(last_msg_id, "DONE")` —— 在 `_on_process_completed` 加（参考 Discord `send.reactions.ts`）

**3c. 接 Tool Progress**：

- 接 `resolveChannelStreamingPreviewToolProgress` 回调
- 在 streaming 卡里追加 progress 行：「📡 search_web("xxx")」
- 复用现有 `_update_streaming_text` API（sequence 递增）

---

### 任务 4：单测 + 集成测试

**单元测试** `extensions/feishu/src/draft-stream.test.ts`：

```typescript
describe("createFeishuDraftStream", () => {
  it("creates a streaming card on first update", async () => {});
  it("throttles incremental updates", async () => {});
  it("forceNewMessage triggers a new card on next update", async () => {});
  it("seal() finalizes the card and sets summary", async () => {});
  it("respects minInitialChars debounce", async () => {});
  it("stop() prevents subsequent edits", async () => {});
  it("survives card creation failure (graceful degradation)", async () => {});
  it("handles 20000+ char content via segment switch", async () => {});
});
```

**集成测试**：

- 在 SITL / 沙箱环境跑通
- 用 mock client（参考 Discord 的 draft-stream.test.ts mock rest 实现）

---

### 任务 5：PR 流程

- fork 分支 `feat/feishu-segment-streaming`
- PR 标题：`feat(feishu): segment-level draft streaming via CardKit`
- PR body 引用本 `PLAN.md` 的相关章节
- base：`openclaw:main`（sync 后的最新 main）

---

## 4. 验收标准（PR 合并前必须满足）

### 4.1 功能验收

- [ ] 用户消息进来 → 飞书用户消息立刻显示「Typing」reaction（实测带 emoji 类型 emoji_type="Typing"）
- [ ] 模型开始 thinking → 第一张卡（`💭 ` 前缀）开始实时填充
- [ ] 模型调工具 → 卡里出现 `📡 tool_name("...")` 行
- [ ] 模型开始回话第一段 → 第一张 message 卡（无前缀）开始实时填充
- [ ] 该 message 段结束（流断）→ 该卡立刻 finalize（`settings` API 关 streaming_mode + summary）
- [ ] 下一轮工具调用 → 出现新的 reasoning 卡 + 新的 message 卡
- [ ] 整段任务完成 → 最后一张卡 + DONE reaction
- [ ] 长任务 5+ 分钟 → 用户可见进度（不再十几分钟静默）

### 4.2 兼容验收

- [ ] `streaming: false` 用户 → 不触发 draft stream 路径，fall back 到 durableFinal.send.text
- [ ] 同时多账号（Raylan 已有 `fix/feishu-bitable-multi-account` PR）→ 每账号独立流式 session 不互相干扰
- [ ] 已有 PR `fix/feishu-video-thumbnail` 仍能 merge（避免冲突）
- [ ] plugin entry、message tool、approval card 路径不变

### 4.3 性能验收

- [ ] 卡片更新单卡 QPS 不超 10/s（飞书服务端限制）
- [ ] segment 切换点：content > maxChars（默认 30k）时自动 forceNewMessage
- [ ] 节流：100ms 下限 + 160ms 默认 + 1500ms 上限
- [ ] 内存：每 session 仅维护 per-segment state，无累积 buffer

### 4.4 CI 验收

- [ ] pnpm lint, vitest unit, build 全过
- [ ] 飞书 live e2e（如果有）：手测通过 1-2 个 integration case
- [ ] card_audit（如有）：新 live capabilities 不破坏 capability proof verification（参考 `verifyChannelMessageLiveCapabilityProofs`）

---

## 5. 风险 & 边界 case

| 风险                                                               | 缓解                                                                     |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| 飞书 CardKit streaming 元素 content 上限 30k char                  | `maxChars: 30000` + 超过自动 `forceNewMessage()` 切段                    |
| 10 QPS / 卡上限                                                    | segment 切分天然分摊 + 节流 160ms（≈ 6 QPS）留足余量                     |
| 流式 token TTL 2h 过期                                             | `card_element.acontent` 在 TTL 内完成；超过 2h 的 agent run → 切段建新卡 |
| 用户消息到达 → 立刻反应 Typing 但 agent 在思考                     | Typing 不强制每轮都覆盖；用户在 thinking 时看到的卡内容变就足够反馈      |
| CardKit 流式与 durability 冲突（已有 `durableFinal.capabilities`） | `live` + `durableFinal` 并存不冲突，framework 已经支持（Discord 即如此） |
| 多次段切换导致刷屏                                                 | 节流 + `minInitialChars` debounce；push notification 只在第一张大时触发  |
| 飞书图片/文件 streaming card 嵌入                                  | 现阶段 text-only，image/file 走 durableFinal.media 路径不动              |

---

## 6. 落地点速查（Claude 实际找文件的路径）

| 内容              | 路径                                                                                              |
| ----------------- | ------------------------------------------------------------------------------------------------- |
| 工作目录          | `~/openclaw/`（即 `/home/raylan/openclaw/`）                                                      |
| 主分支基线        | sync 后用 `upstream/main`（fork = `raylanlin/openclaw`）                                          |
| 新分支名          | `feat/feishu-segment-streaming`                                                                   |
| 抄作业文件        | `extensions/discord/src/draft-stream.ts` (~180 行)                                                |
| 目标编辑文件 1    | `extensions/feishu/src/draft-stream.ts`（新建，~200 行）                                          |
| 目标编辑文件 2    | `extensions/feishu/src/streaming-card.ts`（拆分 / 重组）                                          |
| 目标编辑文件 3    | `extensions/feishu/src/channel.ts`（adapter capabilities、Typing / DONE reaction、tool progress） |
| 单元测试          | `extensions/feishu/src/draft-stream.test.ts`                                                      |
| 参考测试          | `extensions/discord/src/draft-stream.test.ts`                                                     |
| Plugin-sdk 接口源 | `src/plugin-sdk/channel-outbound.ts`                                                              |
| CardKit SDK       | `@larksuiteoapi/node-sdk`（项目已有依赖）                                                         |

---

## 7. 不做（明确 out of scope）

- ❌ 升级到 `@larksuite/openclaw-lark` 字节独立插件
- ❌ 改 `plugin-sdk/channel-outbound.ts` 或 framework
- ❌ 实现 web socket 长连接双向流（消息来源已用 partial event 流）
- ❌ 自定义 heartbeat 心跳卡（用 typing + 卡内容变就够了）
- ❌ 改 `streaming-mode` 之外的 CardKit 模式（`message`、`chat_card` 等）
- ❌ 加 `feishu.segmentStreamingEnabled` 这种 config 字段（默认开，按 `streaming: true` 控制）

---

## 8. 调研证据索引

> 所有调研结论都已落盘过，Claude 不必重新全网搜。

| 证据                                              | 路径                                                                           | 行号                                            |
| ------------------------------------------------- | ------------------------------------------------------------------------------ | ----------------------------------------------- |
| Discord draft-stream.ts 完整实现                  | `~/openclaw/extensions/discord/src/draft-stream.ts`                            | 全文                                            |
| Discord adapter live capabilities 声明            | `~/openclaw/extensions/discord/src/channel.ts`                                 | 92-103                                          |
| Feishu 当前 streaming-card.ts 完整实现            | `~/openclaw/extensions/feishu/src/streaming-card.ts`                           | 全文                                            |
| Feishu 当前 channel.ts adapter                    | `~/openclaw/extensions/feishu/src/channel.ts`                                  | 171-227                                         |
| Feishu 当前 Typing reaction                       | `~/openclaw/extensions/feishu/src/channel.ts`                                  | 901                                             |
| QwenPaw 飞书 channel on_streaming_start/delta/end | `~/.local/lib/python3.10/site-packages/qwenpaw/app/channels/feishu/channel.py` | 2179-2278                                       |
| QwenPaw flybook typing reaction                   | `~/.local/lib/python3.10/site-packages/qwenpaw/app/channels/feishu/channel.py` | 901, 2130                                       |
| Plugin-sdk `createFinalizableDraftLifecycle` API  | `~/openclaw/src/plugin-sdk/channel-outbound.ts`                                | re-export from `channels/draft-stream-controls` |
| 本次对话调研流水                                  | `~/.openclaw/workspace/memory/2026-07-05-feishu-segment-streaming-plan.md`     | （写完后链接）                                  |

---

## 9. 实施时序（Claude 拿到 plan 后）

```
Step 0 (依赖 Raylan 修 token):
  - git fetch upstream main
  - git checkout main && git reset --hard upstream/main
  - git checkout -b feat/feishu-segment-streaming

Step 1:
  - 读 4 个 reference 文件（draft-stream.ts / streaming-card.ts / channel.ts / Discord adapter）
  - 写 extensions/feishu/src/draft-stream.ts + 单元测试
  - 在 channel.ts 加 live block capabilities

Step 2:
  - 接 Typing / DONE reaction
  - 接 tool progress（可选，先 stub）

Step 3:
  - pnpm install && pnpm vitest extensions/feishu
  - pnpm lint
  - pnpm build

Step 4:
  - git add + commit + push（feat/feishu-segment-streaming）
  - gh pr create --base openclaw:main
  - 在 PR body 里引用本 PLAN.md 的「目标」「验收标准」
```

---

## 10. 实际拿 plan 时给 Claude 的 prompt 草稿

```
你是一个 OpenClaw plugin 开发 agent。任务：为内置 @openclaw/feishu 插件加上
段级（segment-level）流式卡片支持，对齐 Discord 内置插件 + QwenPaw 飞书 channel
的体感。

工作目录：~/openclaw
基础分支：feat/feishu-segment-streaming（基于 sync 后的 openclaw:main）

严格按 PLAN.md（~/.openclaw/workspace/projects/openclaw-feishu-segment-streaming/PLAN.md）
执行。优先级：
1. 不要改 plugin-sdk / framework
2. 不要升级到 @larksuite/openclaw-lark
3. 默认开启 streaming：true，无需新 config
4. 飞书 CardKit 限制：30k char / 卡、10 QPS / 卡、token TTL 2h

完工标准 = PLAN.md 第 4 节「验收标准」全部勾选。

PR 标题：feat(feishu): segment-level draft streaming via CardKit
```

---

_生成于 2026-07-05，会话实验室群_
_小木匠 / carpenter 撰写_
