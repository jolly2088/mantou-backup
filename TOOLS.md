# TOOLS.md - Local Notes

Skills define _how_ tools work. This file is for _your_ specifics — the stuff that's unique to your setup.

## What Goes Here

Things like:

- Camera names and locations
- SSH hosts and aliases
- Preferred voices for TTS
- Speaker/room names
- Device nicknames
- Anything environment-specific

## Examples

```markdown
### Cameras

- living-room → Main area, 180° wide angle
- front-door → Entrance, motion-triggered

### SSH

- home-server → 192.168.1.100, user: admin

### TTS

- Preferred voice: "Nova" (warm, slightly British)
- Default speaker: Kitchen HomePod
```

## Why Separate?

Skills are shared. Your setup is yours. Keeping them apart means you can update skills without losing your notes, and share skills without leaking your infrastructure.

---

## 检测当前模型命令

### 查看当前模型（推荐）
```bash
openclaw status
```
输出包含 `Model: siliconflow/Pro/MiniMaxAI/MiniMax-M2.5`

### 或使用 session_status（更详细）
```bash
📊 session_status
```
可以查看模型、Token使用量、会话状态等

### 当前使用模型
- **Model**: siliconflow/Pro/MiniMaxAI/MiniMax-M2.5
- **API**: SiliconFlow (api-key)
- **上次更新**: 2026-03-19

---

## 一键切换模型命令

### 1. 切换当前会话模型（仅当前会话生效）
```
<exec>{"command":"openclaw config set agents.main.model siliconflow/Qwen/Qwen2.5-7B-Instruct"}</exec>
```
作用：只改当前会话的模型，其他会话不受影响，立即生效

### 2. 切换全局默认模型（新建会话自动用这个）
```
<exec>{"command":"openclaw config set agents.defaults.model.primary siliconflow/Qwen/Qwen2.5-7B-Instruct"}</exec>
```
作用：修改全局默认模型，以后新建会话自动用这个模型

### 3. 切换到 DeepSeek-V3.2
```
<exec>{"command":"openclaw config set agents.main.model siliconflow/Pro/deepseek-ai/DeepSeek-V3.2"}</exec>
```

### 4. 切换到 14B（只能聊天，执行命令用下面这个）
```
<exec>{"command":"openclaw config set agents.main.model siliconflow/Qwen/Qwen3-14B"}</exec>
```

### 5. 切换到 397B（可以执行命令）
```
<exec>{"command":"openclaw config set agents.main.model siliconflow/Qwen/Qwen3.5-397B-A17B"}</exec>
```

**常用模型别名：**
- 397b: siliconflow/Qwen/Qwen3.5-397B-A17B
- aliyun-m2.5: aliyun/MiniMax-M2.5
- sf-m2.5: siliconflow/Pro/MiniMaxAI/MiniMax-M2.5
- v3: siliconflow/Pro/deepseek-ai/DeepSeek-V3
- v3.2: siliconflow/Pro/deepseek-ai/DeepSeek-V3.2

---

Add whatever helps you do your job. This is your cheat sheet.
