# Agent Skills

A collection of open, reusable AI agent skills designed to work both in **browser-based AI chats** (Microsoft Copilot, ChatGPT, Claude, Google Gemini) and **CLI / IDE agents** supporting the open `SKILL.md` format.

## Available Skills

| Skill | Description | Direct File |
| :--- | :--- | :--- |
| **`study-coach-builder`** | Interactive 1-question-at-a-time interview (up to 10 questions) with reflection breadcrumbs that builds a personalized, anti-ghostwriting **Study Coach & Accountability Partner** prompt, complete with loading steps and a 60-second verification test for your chosen AI tool. | [`skills/study-coach-builder/SKILL.md`](./skills/study-coach-builder/SKILL.md) |

---

## How to Use a Skill

### Option 1: Browser Chat (No Git or CLI Needed)
Works in [Microsoft Copilot](https://copilot.microsoft.com/), [ChatGPT](https://chatgpt.com/), [Claude](https://claude.ai/), and [Google Gemini](https://gemini.google.com/):

1. Open the skill file you want—for example, [`skills/study-coach-builder/SKILL.md`](./skills/study-coach-builder/SKILL.md).
2. Click **Raw** (or the **Copy** button) and paste the entire text into a new chat with this line at the top:
   > `Follow these instructions and start Question 1 now:`
3. Answer one question at a time. When finished, the AI will generate your personalized prompt, loading steps for your tool, and a 60-second verification test.

### Option 2: CLI / IDE Agent (`SKILL.md` Compatible)
Works with agentic editors and CLIs that load `.agents/skills/` (such as [Google Antigravity](https://antigravity.google/), [Claude Code](https://docs.anthropic.com/en/docs/claude-code), [OpenAI Codex CLI](https://github.com/openai/codex), [Cursor](https://www.cursor.com/), and [GitHub Copilot](https://docs.github.com/en/copilot)):

1. Clone this repository or copy the specific skill folder you want into your workspace's `.agents/skills/` directory:
   ```bash
   git clone https://github.com/leifdavisson/agent-skills.git
   cp -r agent-skills/skills/study-coach-builder /path/to/your/workspace/.agents/skills/
   ```
2. Invoke the skill in your agent (e.g., `/study-coach-builder` or *"Run the `study-coach-builder` skill"*).

---

## Repository Layout

```text
agent-skills/
├── LICENSE
├── README.md
└── skills/
    └── study-coach-builder/
        ├── SKILL.md
        └── references/
            └── ai-tool-loaders.md
```

## License

This project is licensed under the **GNU Affero General Public License v3.0 (AGPLv3)** — see [`LICENSE`](./LICENSE) for full terms.
