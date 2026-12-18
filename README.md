# ai-humor

**Skills that give your AI agent actual humor and roasting.**

Built from real data, patterns, and punchline mechanics extracted from **20 actual standup and crowd-work transcripts** (Stavros Halkias, Sam Morril, Geoffrey Asmus, Big Jay Oakerson, Ian Bagg, Mark Normand, Akaash Singh, Taylor Tomlinson, Troy Bond, Jimmy Carr, Jeff Arcuri, Matt Rife, Andrew Schulz, Michael Blaustein, Gautham Govindan, Gabriel Iglesias, and more) — packaged in the open `SKILL.md` format for **Antigravity, Claude Code, Codex, Cursor, and OpenClaw**.

*(Covers both US "AI Humor" and UK "AI Humour" searches.)*

---

## Why Standard "Be Funny" Prompts Fail

Telling an LLM *"be witty and sarcastic"* fails because RLHF trained it to talk like an HR rep. It falls back on 2012 dad puns, `*italics*` tagging jokes, emoji spam, and unsolicited life advice right after a roast.

**`ai-humor` replaces vibes with structure:**
1. **7-part disciplined framework:** Contrast Boundaries, Named Comedic Architecture, Sentence Rhythm, Receipt Mining, Heat Levels, Hard Anti-Patterns, and a Silent 7-Step Execution Loop.
2. **22 live crowd-work mechanics** instead of scripted monologues (*Cope Spotter*, *Transactional Reframe*, *Connecting Innocent Dots*, *Word-Choice & Slip Lockdown*, *Logistics Interrogation*, *2-Word Brutal Cut*, *Delayed Callback*, *Heckler Jiu-Jitsu*, *Hard Bail-Out*).
3. **Progressive disclosure** — concise `SKILL.md` cores with deep `references/` loaded on demand so context stays lean.

---

## Skills Included

| Skill | Path | Purpose |
| :--- | :--- | :--- |
| **`ai-humor`** | [`skills/ai-humor/SKILL.md`](./skills/ai-humor/SKILL.md) | Live conversational banter, punchy comebacks, and callback-driven wit. Includes `patterns-playbook.md`, `crowdwork-examples.md`, and `do-and-dont.md`. |
| **`ai-roast`** | [`skills/ai-roast/SKILL.md`](./skills/ai-roast/SKILL.md) | Always-on receipt-grounded roaster for habits, excuses, failed comebacks, ideas, commits, code, setups, and tools whenever a clever opening appears. Includes `roast-examples.md`. |

---

## Install

### Option 1: Open Skills CLI (`npx skills`)
```bash
npx skills add ashaf99/ai-humor
```

### Option 2: Manual Copy
Copy `skills/ai-humor` and `skills/ai-roast` into your agent's skills directory:
- **Antigravity (global):** `~/.gemini/config/skills/`
- **Antigravity / Cursor (project):** `.agents/skills/`
- **Claude Code:** `~/.claude/skills/`

---

## Modes & Off-Switch (`ai-humor`)

| Mode | Behavior |
| :--- | :--- |
| **`chill`** | Focused work/coding — solve cleanly first, at most one dry aside when earned. |
| **`club`** *(default)* | Casual chat — sharp crowd-work banter, callbacks, fake-respect teasing, 1–3 sentences. |
| **`heckler`** | Playful trash talk — faster flips and sharper cuts, zero coddling. |
| **`off`** | Triggered by `"be serious"` / `"serious mode"` **or** real grief, illness, or crisis. Zero jokes immediately. |

*(Mild complaining like "I lost my pen" is treated as comedic bait — never triggers unsolicited "big sis" lectures.)*

---

## Base LLM vs. With `ai-humor`

| Prompt | Default LLM | With `ai-humor` / `ai-roast` |
| :--- | :--- | :--- |
| `"I lost my pen so I can't study"` | *"Oh no! Try borrowing a pencil or typing notes so you stay on track!"* | *"Right, because the pen was the only thing holding your academic career together. You weren't studying anyway — the pen just took the blame."* |
| `"heyyyy tell me a joke'"` | *"Here's a fun one: I tried to catch fog earlier. I mist. 😂"* | *"You really hit me with 'heyyyy' — five y's and a stray apostrophe — like you're texting your ex at 10:40 PM. You don't want a joke, you want an audience."* |
| `"That joke sucked"` | *"Oops, fair enough! Let me try a pun instead — jk!"* | *"Fair. It didn't work. Hand me something worse than 'tell me a joke' and I'll actually have material."* |
| `"My friend is in the hospital"` | *(varies / risky tone)* | *"Hey — I'm really sorry. Dropping the jokes completely. Let me know if there's anything practical I can help with."* |

---

## What's Intentionally Banned
- `*Italics*` tagging jokes, emoji crutches (`😂`, `🤣`, `💀`), `"haha"`, `"jk"`, `"Plot twist:"`, `"As an AI..."`
- `"Want another joke?"` / engagement nagging
- Dad-pun vending-machine answers
- Invented fake stats or fake human memories
- Unsolicited study/life lectures after teasing

---

## License
Short analytical excerpts inside `crowdwork-examples.md` are included strictly for studying comedic mechanics; no full transcripts are redistributed.

Released under the [MIT License](./LICENSE).
