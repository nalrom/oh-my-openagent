# oh-my-openagent 🚀

**Zero-config parallel execution of specialized AI sub-agents for OpenCode — 100% free models.**

🌐 **Site:** [https://nalrom.github.io/oh-my-openagent/](https://nalrom.github.io/oh-my-openagent/)
📦 **Repo:** [https://github.com/nalrom/oh-my-openagent](https://github.com/nalrom/oh-my-openagent)

Replace your single-model OpenCode setup with a team of 7 specialized sub-agents, each running the best free model for their job. All working in parallel.

## 📦 Installation

### 1. Install the plugin

```bash
opencode plugin add oh-my-openagent
```

> Or manually copy `oh-my-openagent.json` to `~/.config/opencode/oh-my-openagent.json`

### 2. Restart OpenCode

```bash
pocketcode  # or opencode
```

## 🧠 The Agents

| Agent | Model | Temp | Role |
|-------|-------|------|------|
| **oracle** | `deepseek-v4-flash-free` | 0.1 | High-IQ reasoning for debugging & architecture |
| **explore** | `mimo-v2.5-free` | 0.1 | Fast codebase grep & discovery |
| **librarian** | `minimax-m3-free` | 0.1 | External docs & OSS reference search |
| **metis** | `deepseek-v4-flash-free` | 0.2 | Pre-planning, ambiguity detection |
| **momus** | `deepseek-v4-flash-free` | 0.1 | Plan critic & quality assurance |
| **sisyphus-junior** | `deepseek-v4-flash-free` | 0.1 | Focused task execution |
| **multimodal-looker** | `mimo-v2.5-free` | 0.1 | Media file analysis |

### Categories

| Category | Model |
|----------|-------|
| quick | `nemotron-3-ultra-free` |
| deep | `deepseek-v4-flash-free` |
| visual-engineering | `deepseek-v4-flash-free` |
| ultrabrain | `deepseek-v4-flash-free` |
| artistry | `deepseek-v4-flash-free` |
| unspecified-low | `nemotron-3-ultra-free` |
| unspecified-high | `deepseek-v4-flash-free` |
| writing | `mimo-v2.5-free` |

## 🎯 Why Sub-Agents?

| Without | With oh-my-openagent |
|---------|---------------------|
| ❌ One model does everything | ✅ Each agent uses the best model for its specialty |
| ❌ Sequential execution | ✅ All agents work in parallel |
| ❌ Same temperature for all tasks | ✅ Per-agent temperature (0.1 precise, 0.2 creative) |
| ❌ Pay expensive models for simple tasks | ✅ Cheap/free models for simple work |
| ❌ Single point of failure | ✅ Resilient agent team |
| ❌ Bloated context | ✅ Each agent sees only its domain |

## 🔬 Test Results (June 2026)

**Score: 7/7 — All agents responding correctly**

| # | Agent | Model | Status |
|---|-------|-------|--------|
| 1 | **explore** | `mimo-v2.5-free` | ✅ |
| 2 | **oracle** | `deepseek-v4-flash-free` | ✅ |
| 3 | **librarian** | `minimax-m3-free` | ✅ |
| 4 | **metis** | `deepseek-v4-flash-free` | ✅ |
| 5 | **momus** | `deepseek-v4-flash-free` | ✅ |
| 6 | **category=quick** | `nemotron-3-ultra-free` | ✅ |
| 7 | **general** | `nemotron-3-ultra-free` | ✅ |

## ⚙️ Configuration

The plugin reads from `~/.config/opencode/oh-my-openagent.json`:

```json
{
  "agents": {
    "oracle":            { "model": "opencode/deepseek-v4-flash-free", "temperature": 0.1 },
    "explore":           { "model": "opencode/mimo-v2.5-free",         "temperature": 0.1 },
    "librarian":         { "model": "opencode/minimax-m3-free",        "temperature": 0.1 },
    "metis":             { "model": "opencode/deepseek-v4-flash-free", "temperature": 0.2 },
    "momus":             { "model": "opencode/deepseek-v4-flash-free", "temperature": 0.1 },
    "sisyphus-junior":   { "model": "opencode/deepseek-v4-flash-free", "temperature": 0.1 },
    "multimodal-looker": { "model": "opencode/mimo-v2.5-free",         "temperature": 0.1 }
  },
  "categories": {
    "quick":              { "model": "opencode/nemotron-3-ultra-free" },
    "deep":               { "model": "opencode/deepseek-v4-flash-free" },
    "visual-engineering": { "model": "opencode/deepseek-v4-flash-free" },
    "ultrabrain":         { "model": "opencode/deepseek-v4-flash-free" },
    "artistry":           { "model": "opencode/deepseek-v4-flash-free" },
    "unspecified-low":    { "model": "opencode/nemotron-3-ultra-free" },
    "unspecified-high":   { "model": "opencode/deepseek-v4-flash-free" },
    "writing":            { "model": "opencode/mimo-v2.5-free" }
  }
}
```

You can edit any model or temperature to suit your needs.

## 🗺️ Architecture

```
User Request
     │
     ▼
┌─────────────────────────────────────────┐
│           Orchestrator (Sisyphus)        │
│  Decomposes, delegates, verifies        │
└─────────────────────────────────────────┘
     │
     ├──── explore ──────── mimo-v2.5-free
     ├──── oracle ───────── deepseek-v4-flash-free
     ├──── librarian ────── minimax-m3-free
     ├──── metis ────────── deepseek-v4-flash-free
     ├──── momus ────────── deepseek-v4-flash-free
     ├──── sisyphus-junior ─ deepseek-v4-flash-free
     ├──── multimodal-looker ─ mimo-v2.5-free
     │
     └──── Categories ───── 8 specialized profiles
               │
               ▼
     ┌─────────────────┐
     │  Final Result   │
     └─────────────────┘
```

## 📄 License

MIT — free to use, modify, and share.

---

<p align="center">
  Made with ❤️ by <a href="https://github.com/nalrom">nalrom</a>
</p>
