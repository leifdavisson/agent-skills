# AI Tool Loading Instructions Reference

Use only the section(s) matching the student's selected AI tool when generating `study-coach-prompt.md`.

## Microsoft Copilot (Web / M365)
- **Option A — Custom Instructions (Best for everyday chat):**
  1. Open Microsoft Copilot and click your **Profile / Settings** icon.
  2. Open **Custom Instructions** (or **Personalization**).
  3. Paste the **Copy-Paste Prompt** into the instructions box and click **Save**.
  4. Start a **new chat** so the instructions take effect.
- **Option B — Copilot Agent / Notebook (Best for a dedicated school workspace):**
  1. In M365 Copilot, open **Create an Agent** (or Copilot Studio Lite).
  2. Name it (e.g., `WGU Study Coach`), paste the prompt into **Instructions**, and save.
  3. Open that agent whenever you work on coursework so school rules stay separate from work chats.
- **Note on length limits:** If Copilot enforces a character cap on Custom Instructions, paste the prompt into a dedicated **Copilot Agent** instead, or keep the file pinned and paste it as your first message in each new course thread.

## ChatGPT
- **Option A — ChatGPT Projects (Recommended — keeps school isolated from personal chats):**
  1. In the left sidebar, click **New Project** (e.g., `WGU Degree`).
  2. Click **Add Instructions** inside the project.
  3. Paste the **Copy-Paste Prompt** and click **Save**.
  4. Start all coursework chats inside this Project (you can also upload course rubrics or syllabi to Project Files).
- **Option B — Global Custom Instructions:**
  1. Click your profile icon -> **Customize ChatGPT**.
  2. Paste the prompt into **What traits should ChatGPT have?** (trimming only if needed to fit the character limit) and click **Save**.

## Claude
- **Option A — Claude Projects (Recommended):**
  1. Go to **Projects** -> **New Project** (e.g., `WGU Study Coach`).
  2. Click **Set project instructions** and paste the **Copy-Paste Prompt**.
  3. Optionally upload your course rubric or style guide into **Project Knowledge**, then run all study chats inside that project.
- **Option B — Profile Preferences (Global):**
  1. Go to **Settings** -> **Profile** -> **What personal preferences should Claude consider in responses?**
  2. Paste the prompt and save.

## Google Gemini
- **Option A — Gemini Gems (Recommended):**
  1. Open Gemini -> **Gem manager** -> **New Gem**.
  2. Name it (e.g., `WGU Study Coach`), paste the **Copy-Paste Prompt** into **Instructions**, and click **Save**.
  3. Open that Gem for all study and writing sessions.
- **Option B — Saved Info:**
  1. Open **Settings** -> **Saved info** and add the core guardrails as rules.

## GitHub Copilot / IDE / CLI Agents (`AGENTS.md`, `GEMINI.md`, Cursor)
- **GitHub Copilot (VS Code / Repo):** Save the prompt to `.github/copilot-instructions.md` in your study/notes repository (or enable personal instructions in Copilot settings).
- **Antigravity / Codex / Open-Standard CLI Agents:** Save or append the prompt to `AGENTS.md` (or `GEMINI.md`) inside your dedicated school workspace folder so it activates automatically whenever you work in that directory.
- **Cursor:** Save as `.cursor/rules/study-coach.mdc` with `alwaysApply: true` inside your study folder.

## Generic / Other AI Chat Tool
1. Check if the tool has a **System Prompt**, **Custom Instructions**, **Persona**, or **Project Instructions** field and paste the prompt there.
2. If the tool has no persistent instructions feature, keep `study-coach-prompt.md` bookmarked and paste the **Copy-Paste Prompt** block as your first message whenever you start a new study chat.
