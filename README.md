# bafen-skills

八分开聊内容生产 AI Agent Skills 合集。三个技能覆盖从拆解到发布的完整流程。

## 工作流

```
书籍/视频/播客
      ↓
[wechat-breakdown]  → 公众号文章（~5000字）
      ↓
[wechat-voiceover]  → 口播稿（喂 TTS / 录音）
      ↓
[xiaohongshu-slices] → 小红书切片 × N
```

## 技能一览

| 目录 | 技能 | 用途 |
|---|---|---|
| `wechat-breakdown/` | 公众号拆解长文 | 把书籍或长视频拆解成约 5000 字的公众号文章，第三人称评述体，避免 AI 腔 |
| `wechat-voiceover/` | 口播稿 | 把书面文章改写成适合念出来的口播稿，可直接喂 TTS 语音合成 |
| `xiaohongshu-slices/` | 小红书切片 | 从长内容中切出高冲击力片段，配四种风格阐述，适合独立发布 |

## 如何使用

### Cursor

```bash
# 复制所有技能
cp -r wechat-breakdown ~/.cursor/skills/wechat-breakdown
cp -r wechat-voiceover ~/.cursor/skills/wechat-voiceover
cp -r xiaohongshu-slices ~/.cursor/skills/xiaohongshu-slices
```

### Claude Code

```bash
cp -r wechat-breakdown ~/.claude/skills/wechat-breakdown
cp -r wechat-voiceover ~/.claude/skills/wechat-voiceover
cp -r xiaohongshu-slices ~/.claude/skills/xiaohongshu-slices
```

### 手动使用

将对应目录下的 `SKILL.md` 内容作为 system prompt 喂给任何 LLM 即可。

## 触发示例

- "把《原子习惯》拆解成一篇公众号文章" → `wechat-breakdown`
- "把这篇文章转成口播稿" → `wechat-voiceover`
- "把这篇访谈做成小红书切片" → `xiaohongshu-slices`
- "从这条 YouTube 视频跑完整流程" → 依次调用三个技能

## License

MIT
