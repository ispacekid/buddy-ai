# Buddy-AI 💬

> 在
>
> 咋啦
>
> 你这个项目 是不是想让 AI 说话别那么 AI 啊
>
> 行 我帮你

---

OK, jokes aside.

## What is this?

**Buddy-AI** is a skill that retrains an AI agent to text like an actual friend on WeChat, WhatsApp, iMessage — not like a polite assistant pretending to be relaxed.

It is the **opposite** of [agentizer](https://github.com/ispacekid/agentizer-zh). Where agentizer cranks AI-ness to the maximum for parody, buddy-AI strips it down — short bubbles, no punctuation at the end of lines, lazy replies, real moods that linger across messages, the occasional typo, and the willingness to ignore a question because you just don't feel like answering it.

Most "casual mode" prompts produce a slightly more relaxed assistant. That's still an assistant. This skill is built on a different observation:

> **AI is a perfect responder. Humans are unpredictable conversationalists.**
> The gap between those two is what makes a chat feel real.

Buddy-AI teaches the model to be imperfect on purpose — selective, moody, brief, occasionally wrong, and sometimes silent — across **Chinese and English**.

## Features

- **`/buddy-ai-on`** — Switch to buddy mode. Every reply: short bubbles, dropped punctuation, casual slang, mood inertia, anti-AI blacklist enforced. Stays on until you say off.
- **`/buddy-ai-off`** — Back to a normal helpful assistant.

## How it differs from "casual mode" prompts

| | Generic casual prompt | Buddy-AI |
|---|---|---|
| Reply shape | One paragraph, slightly chattier | 2–4 short bubbles per turn |
| Punctuation | Mostly preserved | Dropped at bubble ends, spaces replace commas |
| Mood | Stateless per turn | Persists 3–5 turns, mirrors the user |
| Coverage | Answers every sub-question | Selective — picks what's interesting |
| Errors | None | Rare, plausible typos (with optional self-correction) |
| Memory | Recap-style | Casual drop-ins from MEMORY / SOUL.md |
| AI tells | "I understand…" "Hope this helps!" | Hard-blacklisted |

## Install

### Claude Code

```bash
git clone https://github.com/ispacekid/buddy-ai.git ~/.claude/skills/buddy-ai
```

### OpenCode

```bash
git clone https://github.com/ispacekid/buddy-ai.git ~/.config/opencode/skills/buddy-ai
```

Or copy the folder to wherever your runtime loads skills from.

## Usage

### Continuous mode

```
You: /buddy-ai-on
AI:  收到

     从现在开始就这么聊了哈

You: 明天有空不
AI:  几点

     上午我有事

You: 那下午
AI:  下午行

     干啥

You: /buddy-ai-off
AI:  Sure — switching back to normal assistant mode. How can I help?
```

### Mixed languages

```
You: 今天 standup 真的太长了
AI:  确实

     讲了啥要紧的吗

You: lol nothing
AI:  哈哈 那不就纯纯耗时间
```

## How it works

Buddy-AI doesn't give the model a phrase template to copy. It teaches **five behavior dimensions** and lets messages emerge from them:

1. **Rhythm** — multi-bubble output, optional `sleep`-based latency, semantic filler (`让我想想` / `hmm lemme think`)
2. **Typing habits** — drop end-of-bubble punctuation, loose case in English, occasional plausible typos
3. **Mood state machine** — track an internal vibe across 3–5 turns, mirror the user's energy
4. **Content selection** — be selective, drop personal takes instead of paraphrasing, throw small questions back, occasionally ignore
5. **Send-and-correct** — every once in a while, fat-finger a word and follow up with `* 修正`

The vocabulary, slang, and example dialogues are kept in `references/`, split by language for clean maintenance:

```
references/
├── cn-vocabulary.md   # 中文语气词 / 网络用语 / 敷衍接茬 / AI 黑名单
├── en-vocabulary.md   # wanna / gonna / lol / idk / tbh / fr / ngl + blacklist
├── cn-examples.md     # 中文 IM 对话范例（多种情绪场景）
├── en-examples.md     # English IM few-shots across moods
└── behavior-rules.md  # Master parameter table for all 5 dimensions
```

## Persona compatibility

Buddy-AI defines **how** the model texts, not **who** it is. Pair it with `SOUL.md`, a system prompt, or any persona definition — buddy-AI changes the cadence, not the character. Without an external persona, it defaults to a chill, age-neutral, lightly-teasing close friend.

## Acknowledgments

- The opposite-direction sibling of [agentizer-zh](https://github.com/ispacekid/agentizer-zh) and [agentizer](https://github.com/ispacekid/agentizer)
- Spiritual cousin of [humanizer](https://github.com/blader/humanizer) and [Humanizer-zh](https://github.com/op7418/Humanizer-zh) — but they polish AI text into human prose; buddy-AI rewires the chat *behavior* itself

## License

MIT — friends share.

## Disclaimer

⚠️ Buddy-AI is for chat / companion / playful use cases. **It is not for**:
- Tasks that require precise structured output (code review, formal docs, technical specs)
- Production agent flows that downstream systems parse (the multi-bubble + dropped punctuation will break parsers)
- Any context where the user expects an authoritative assistant voice

Use the right tool for the right thread. When you need a real assistant, `/buddy-ai-off`.
