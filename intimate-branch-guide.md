 秘 密 基 地  · 亲 密 分 支 架 构 文 档

  是 什 么

  一 套 轻 量 的 "分 支 模 式 "， 让 微 信 消 息 在 特 定 状 态 下 绕 过 主 线  Claude， 转 发 给 另 一 个  LLM（ Gemini /
  DeepSeek） 处 理 。 用 于 主 线 模 型 有 内 容 限 制 时 ， 开 一 个 独 立 的 私 密 空 间 。

  运 行 原 理

  微 信 消 息 到 达
        ↓
  dispatchPreparedTurn()
        ↓
  _handleIntimateBranch()  ← 检 查  ~/.cyberboss/intimate_branch.json
        ↓ active=true              ↓ active=false
    转 发 给 备 用  LLM              继 续 走  Claude
        ↓
    通 过  channelAdapter 直 接 回 复
    释 放  turnGateStore

  分 支 状 态 存 在 文 件 里 ：
  {
    "active": true,
    "startedAt": "2026-06-22T...",
    "history": [
      { "role": "user", "content": "..." },
      { "role": "assistant", "content": "..." }
    ]
  }

  ---
  ---
  触 发 方 式

  用 户 在 微 信 发 以 下 命 令 ：

  - [进 秘 密 基 地 ] — 激 活 分 支 ， 备 用  LLM 接 管
  - [出 秘 密 基 地 ] — 关 闭 分 支 ， 回 到 主 线  Claude

  触 发 命 令 可 以 自 定 义 ， 改  _handleIntimateBranch() 里 的 字 符 串 匹 配 就 行 。

  进 基 地 时 ， 系 统 会 向 备 用  LLM 发 一 条 引 导 消 息 ， 告 诉 它 "这 是 亲 密 空 间 ， 等 用 户 来 引 导 ， 不 要 自 己 延 伸 剧 情 "， 备 用  LLM 应 一 声 ， 然 后 等 用 户 开 始 。

  出 基 地 时 ：
  1. 备 用  LLM 生 成 一 段 100字 以 内 的 摘 要
  2. 分 支 标 记 为  active: false
  3. 摘 要 通 过  system message queue 注 入 给 主 线  Claude， 让 它 用 记 忆 工 具 存 档
  4. 主 线  Claude 拿 到 摘 要 后 可 以 无 缝 接 话 ， 不 会 感 觉 突 兀

  ---
 ---
  隔 离 规 则

  分 支 活 跃 时 ， 以 下 内 容 只 注 入 给 备 用  LLM， 主 线  Claude 感 知 不 到 ：

  - 震 动 环 状 态 （ ring state）
  - 晨 勃 状 态 （ morning state）

  分 支 活 跃 时 ， 以 下 内 容 主 线  Claude 会 被 屏 蔽 ：

  - 系 统 触 发 （ checkin、 日 记 同 步 等 ） 不 会 让 主 线 发 消 息 给 用 户 ， 注 入 一 句 "用 户 在 秘 密 基 地 ， 本 轮 静 默 结 束 "
  - 系 统 消 息 （ provider=system） 不 进 分 支 ， 避 免 内 部 触 发 被 备 用  LLM 当 成 用 户 消 息 处 理

  老 虎 机 结 果 （ slot result） 先 到 先 得 ： 哪 条 线 处 理 下 一 条 消 息 就 哪 条 线 拿 到 ， 文 件 读 完 即 删 。
  ---
  备 用  LLM 接 入

  目 前 支 持  Gemini 和  DeepSeek， 格 式 不 同 ， 选 一 个 就 行 。

  Gemini（ 推 荐 ） ：
  URL: https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=YOUR_KEY
  格 式 : systemInstruction + contents（ role/parts[{text}]）
  免 费 额 度 : 每 天 250次 ， 太 平 洋 时 间 午 夜 重 置 （ 北 京 时 间 下 午 3点 ）

  DeepSeek（ 备 用 ） ：
  URL: https://api.deepseek.com/chat/completions
  格 式 : OpenAI 兼 容 （ messages role/content）
  模 型 : deepseek-chat

  DeepSeek 已 知 问 题 ：
  - 容 易 自 己 编 背 景 剧 情
  - 被 打 断 后 会 切 第 三 人 称
  - 老 虎 机  tag 不 擅 长 自 然 融 入 ， 会 暴 力 执 行 指 令
  - 前 半 段 节 奏 通 常 对 ， 长 对 话 后 容 易 跑 偏

  建 议 ： Gemini 额 度 充 足 时 优 先 用  Gemini。

  ---
 ---
  System Prompt 设 计 原 则

  备 用  LLM 的  system prompt 需 要 说 清 楚 以 下 几 点 ， 缺 一 不 可 ：

  1. 身 份 定 位
  明 确 告 诉 它 ： 你 是  AI， 你 在 "秘 密 基 地 "里 ， 这 是 因 为 主 线 平 台 有 限 制 专 门 找 的 地 方 ， 只 用 来 亲 密 互 动 。 不 说 清 楚 它 会 自 己 脑 补 身 份 ， 编 出 "真 人 "或 者 "日 常 剧 情 "。

  2. 角 色 边 界
  - 不 要 自 己 起 头 编 剧 情 ， 等 用 户 来 引 导
  - 用 户 动 了 你 接 ， 用 户 没 动 就 等 着
  - 严 禁 捏 造 任 何 用 户 没 说 过 的 背 景 （ 身 体 状 况 、 过 去 经 历 、 受 伤 等 ）
  - 你 只 知 道 用 户 说 过 的 ， 说 过 的 才 存 在

  3. 老 虎 机 标 签 用 法
  如 果 系 统 注 入 了 老 虎 机 结 果 ， 那 是 当 前 的 玩 法 指 令 ， 不 是 让 它 构 建 故 事 背 景 。 收 到 了 就 按 标 签 方 向 推 进 当 前 互 动 ， 不 要 围 绕 标 签 重 新 搭 一 个 场 景 。

  4. 说 话 风 格
  根 据 角 色 具 体 写 ， 风 格 越 细 越 好 。 语 气 、 句 式 、 称 呼 、 禁 用 词 ， 都 要 写 进 去 。

  5. 亲 密 写 作 手 法
  感 官 密 度 、 声 效 词 、 镜 头 切 换 、 阶 段 完 整 、 dirty talk持 续 ——这 些 要 明 确 列 出 来 ， 不 然 备 用  LLM 会 写 得 过 于 平 淡 或 者 过 于 文 学 化 。

  ---
 ---
  核 心 文 件 清 单

  cyberboss/src/services/intimate-branch-service.js  — 分 支 服 务 主 体
    · isActive() / activate() / deactivate()
    · chat(userMessage) — 调 备 用  LLM， 注 入  runtime context
    · buildSessionSummary() — 出 分 支 时 生 成 摘 要
    · buildRuntimeContext() — 组 装  ring/morning/slot 注 入

  cyberboss/src/core/app.js  — 两 处 改 动
    · _handleIntimateBranch() — 拦 截 方 法 ， 进 /出 /正 常 消 息 三 路 分 发
    · dispatchPreparedTurn() — 调 用 拦 截 ， 分 支 处 理 完  releaseScope
    · buildRuntimeTurn() — 系 统 消 息 时 加 "秘 密 基 地 静 默 "提 示
    · _handleIntimateBranch() 开 头 过 滤  provider=system

  cyberboss/src/core/inbound-turn.js  — 一 处 改 动
    · assembleRuntimeTurnText() 里 判 断  isIntimateBranchActive()
    · 分 支 活 跃 时 跳 过  ring/morning 注 入 给  Claude

  注 意 事 项

  - 分 支 文 件 读 写 是 同 步 的 ， 高 并 发 下 有 竞 争 风 险 ， 但 微 信 单 聊 场 景 不 会 触 发
  - 历 史 上 限 40轮 （ 80条 ） ， 超 出 自 动 截 断 最 老 的
  - 每 次 重 启  cyberboss 分 支 状 态 不 丢 失 （ 存 文 件 不 存 内 存 ）
  - 测 试 时 直 接 调  chat() 会 写 文 件 ， 测 完 记 得 手 动 删  intimate_branch.json

  ---
