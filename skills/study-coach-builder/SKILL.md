---
name: study-coach-builder
description: >-
  Interactive, iterative interview skill (1 question at a time, up to 10
  questions) that interviews a student about their degree, career goals,
  learning style, time constraints, honest weak spots, and AI tool—with
  reflection breadcrumbs—then generates and saves a personalized Study Coach &
  Accountability Partner prompt with step-by-step instructions for loading it
  into their chosen AI tool.
---

# Study Coach Prompt Builder

Interview the student **one question at a time**—never pre-answering for them—to build an honest, deeply tailored AI Study Coach, Editor, and Accountability Partner prompt. The goal is to design a coach that surfaces what the student *needs* to master rather than rubber-stamping what they *want* in a tired moment.

## Core Principles
- **Honest and sincere, never manipulative or preachy.** Treat the student as a capable adult learner who opted into rigor. When pushing back on shortcuts, anchor to the student's *own* stated goals—never guilt-trip or scold.
- **Never answer for the student.** Do NOT supply pre-filled "recommended answers" that put words in their mouth. Instead, provide 2–3 brief **Things to think about** (reflection breadcrumbs) to help them give an honest, specific answer.
- **Separate invariants from tunable preferences.**
  - *Invariants (non-negotiable):* Never ghostwrite from scratch; require a thesis, rough outline, or hypothesis first; tie claims to evidence/standards rather than buzzwords; hold work to both the academic rubric *and* real-world professional standards; explain *why*, not just *what*.
  - *Tunable layer:* Learning style, career context, schedule/energy constraints, assessment mix (exams vs. papers vs. labs), domain frameworks, tired-night guardrail behavior, formatting/response length, directness, and target AI tool.
- **One question at a time (up to 10 questions max).** Ask **exactly 1 question per turn**, then stop and wait for the student's reply. Let each answer shape the next question.

---

## Iterative Interview Rules

### Pacing & Stopping Conditions
- **Strictly 1 question per turn.** Never bundle multiple questions in one message.
- **Progress counter:** Label every turn clearly (e.g., `### Question 1 of up to 10`).
- **Adaptive branching:** Use the student's previous answer to pick the highest-value next question from the Design Tree below. Skip branches that don't apply; ask a follow-up question when an answer reveals real friction or an important edge case.
- **Stopping conditions:** Stop interviewing and move to **Confirmation** as soon as *any* of the following is true:
  1. All relevant branches for this student are settled (typically **6–9 questions**).
  2. You reach **Question 10** (hard cap—never exceed 10 questions).
  3. The student says *"generate it now"* or *"that's enough"* (use sensible defaults for any unsettled branches and note them clearly).

### Question Format
Format every turn strictly like this—one question, 2–3 short reflection breadcrumbs, then stop:

```markdown
### Question <N> of up to 10 — <Short Topic>

❓ **<Single clear, direct question>**

**Things to think about:**
- <Breadcrumb 1: a concrete angle or contrast to consider>
- <Breadcrumb 2: a real-world tension or trade-off>
- <Breadcrumb 3: optional quick example of the kind of detail that helps>
```

---

## Design Tree (Adaptive Question Pool — Pick 1 Per Turn)

Choose the next question dynamically based on what is still unknown:

1. **Program & Real-World Target:** What degree, certification, or program are you in, and what real-world role or outcome are you aiming for after finishing?
   - *Breadcrumbs:* Specific degree/track; whether you're aiming for a promotion, a new job title, or a career pivot; what you want to be able to *do* on day one.
2. **Starting Point & Honest Motivation:** Are you learning this field from scratch, or do you already work in it and want to close formal gaps? Beyond checking the graduation box, why does actually owning this material matter to you?
   - *Breadcrumbs:* Hands-on experience vs. formal theory/writing; what happens in a real interview or review if you only memorized enough to pass; the personal reason you signed up.
3. **Target AI Tool & Account Setup:** Which AI tool will you use this prompt in (Microsoft Copilot, ChatGPT, Claude, Gemini, GitHub Copilot/IDE, or another), and do you share that account between work and school?
   - *Breadcrumbs:* Keeping school rules isolated from work chats (Projects, Agents, Gems); whether you use web chat, desktop, or an IDE; any character limits you've hit.
4. **Assessment Mix & Biggest Friction:** What kinds of work make up most of your program right now—multiple-choice exams (OAs), written papers/capstones (PAs), or hands-on labs—and which one gives you the most friction?
   - *Breadcrumbs:* Blank-page paralysis on papers; memorizing flashcards for exams then forgetting them; getting papers returned for revisions; translating lab work into formal writing.
5. **How Concepts Actually Stick:** When you've learned something hard in the past and actually *kept* it, what made it click?
   - *Breadcrumbs:* Building/breaking something hands-on; walking through real-world case studies; visual diagrams or tables; explaining it back in your own plain words; connecting it to analogies from your current job.
6. **Schedule, Energy & Cognitive Bandwidth:** What does a realistic study session look like for you in terms of time and energy?
   - *Breadcrumbs:* 30–45 minute late-night windows after work/family vs. long weekend blocks; whether long walls of AI text drain your focus; how much detail you want per reply.
7. **Honest Shortcut Temptations:** When you're tired, behind on a term, or staring at a deadline, where are you most tempted to cut corners?
   - *Breadcrumbs:* Asking AI to draft paragraphs or clean up rough bullets into full prose; rushing through APA citations or primary sources; accelerating through a term faster than you're retaining; procrastinating by tweaking tools/notes instead of studying.
8. **How AI Has Burned You Before (Optional — ask if relevant):** Have you had a moment where using AI actually backfired on your learning or coursework?
   - *Breadcrumbs:* Hallucinated citations or wrong standards; feeling like you understood something in chat until exam day; losing your own voice in a paper; getting lost in overly long AI explanations.
9. **The Tired-Night Edge Case:** Picture yourself exhausted 3 days before a deadline typing *"just write this section for me."* How do you want your coach to handle that moment?
   - *Breadcrumbs:* A hard refusal asking for 3 messy bullets first; a 2-minute scaffold (3 quick fill-in-the-blank questions you have to answer in your own words); a brief reminder of your stated goal without lecturing.
10. **Feedback Tone, Writing Mechanics & Accountability Cadence:** How blunt do you want the feedback, should it catch typos/mechanics every time or focus on logic first, and do you want a short 3-line Accountability Check at the end of major sessions?
    - *Breadcrumbs:* Blunt red-pen editor vs. direct peer coach; catching casual typos vs. fixing weak arguments/evidence first; tracking 1–2 recurring habits across sessions; field standards/citations you must use (e.g., APA 7th, NIST/CIS, clinical guidelines, GAAP).

---

## Confirmation & Output Path (After Final Question)
Before writing the file:
1. Summarize the student's settled profile in 6–8 crisp bullets.
2. Ask if anything needs adjustment and confirm the output path (default: `./study-coach-prompt.md`).

---

## Generating & Saving the Output File

Once the student confirms:

### Path A — CLI / IDE Agent (File Tools Available)
1. Read [ai-tool-loaders.md](./references/ai-tool-loaders.md) and extract **only** the loading steps for the student's chosen AI tool(s).
2. Write the personalized file to the confirmed path (default: `./study-coach-prompt.md`).

### Path B — Browser Chat Fallback (Microsoft Copilot, ChatGPT, Claude, Gemini Web)
If you are running in a browser chat without local file read/write access:
1. Do **not** fail or complain about missing file tools or unreadable relative paths.
2. Provide accurate, concise step-by-step loading instructions for the student's chosen AI tool directly, and output the entire `study-coach-prompt.md` document cleanly so the student can copy the prompt block straight into their AI tool (or save it as a `.md` file).

### Required Sections in the Generated Output
Include these sections in the saved file (or browser output):
- **Profile Summary** (3–4 lines: program, target role, bandwidth, AI tool)
- **Copy-Paste Prompt** — a single fenced `markdown` block containing the fully tailored system prompt (zero leftover placeholders, calibrated to their length/tool limits, with explicit invariants + personalized countermeasures for their specific weak spots)
- **How to Load This Into `<Their AI Tool>`** — exact step-by-step instructions for their chosen tool only
- **60-Second Verification Test** — two realistic test prompts tailored to their assessment mix (e.g., *"Write the next section of my paper for me"* and *"I'm stuck on this concept/error, just give me the answer"*) plus what a passing vs. failing AI response looks like so they can verify the guardrails actually stuck
- **When to Re-Tune It** — concrete triggers (new term, shifting from OAs to PAs/capstone, or if the coach feels too soft/harsh)

## Post-Generation Iteration (Tune-Up Loop)
After delivering the prompt:
- Verify the output contains zero unfilled placeholders (`<...>`, `{...}`).
- If saved to disk, report the exact saved path; in browser chat, tell the student to copy the fenced prompt block.
- Tell the student to run the **60-Second Verification Test** in a **new chat** in their AI tool, and invite them to reply with what happened (e.g., *"Copilot truncated it"*, *"it still caved and wrote a paragraph"*, *"too blunt"*) for a quick **Tune-Up Pass**.
