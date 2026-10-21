
# 🕸️ ghostlog_kd

_A private digital archive of intervention events, foreknowledge files, and Course Correction actions._

**Initialized:** January 4, 2019  
**Maintainers:** Kalliope Dekker (primary), Kaia Lynden, Nisha Kelani  
**Access Level:** Restricted. Requires local NAS sync, token authentication, and contributor clearance.

---

## 🧠 What is this?

This is a **local-only timeline modulation archive**: a chronologically structured, memory-driven change log for redirecting the future.

There is no physical time travel involved.  
I woke up on **January 4, 2019**, with **five years of future memory** embedded in my brain.

This archive was created to:
- Track changes made to the timeline
- Preserve known data before events can rewrite themselves
- Plan strategic emotional and public interventions
- Avoid memory degradation of long-term future arcs

---

### 🧬 What kind of time travel is this?

> **Mental-Only Temporal Displacement via Future-Embedded Consciousness**
> *(Allegedly.)*

On the morning of **January 4, 2019**, I woke up in my own body—with my own limbs, my own voice, and my own damn timetable—but now with **five years of extra data crammed into my skull** like some postmodern fever dream of Google Calendar meets psychic breakdown. The date? January 4. The memory cutoff? **August 28, 2024**.
Cool. Great. I did not ask for this.

There’s no time machine. No glowing portal. No cryptic old man whispering “it’s up to you now.”
There’s just me, my brain, and a rapidly expanding horror spreadsheet.

So.
What the hell *is* this?

We still don’t know.

* Maybe it’s a straight line and I can change the outcomes.
* Maybe everything I do has already happened and this is just the universe speedrunning its own bootstrap paradox.
* Maybe we’re in a new branch entirely and I’ve just forked the multiverse with my sleep cycle.

I have no idea.
And neither does anyone else.

This repo exists because we need to **track** it.
To see what plays out like it “should,” what veers off course, and what explodes if I sneeze on it wrong.
The goal isn’t to rewrite the world. It’s to **make things better**—where we can—**without losing the future we still want.**

I want my academic career. My research, my publications.
Will needs his 2020 lockdown. That’s when everything takes off.
Nisha deserves to not sleep with that guy from the club.
COVID still needs to happen. (Unfortunately.)
The **point** is to preserve what matters, correct what hurts, and keep as many people breathing as possible.

Start here if you want the emotional meltdown in full detail:

* [`timeline_modifications/v2019.01.04–1324–init_awake.md`](timeline_modifications/v2019.01.04–1324–init_awake.md)

Start here if you want to help figure this out:

* [`supporting_docs/theories/working_hypotheses.md`](supporting_docs/theories/working_hypotheses.md)
* [`supporting_docs/summary/what_we_know_so_far.md`](supporting_docs/summary/what_we_know_so_far.md)

Start here if you’re just trying to log something without nuking my folder tree:

* [`onboarding_git_commands.md`](onboarding_git_commands.md)

We are **not** gods.
We are **not** immune to chaos.
We are just three exhausted girls in a flat with a repo full of maybe-magic and a whole lot of tea.

*Except maybe one time. Just one. Because no one should die at twenty-three.*

---

## 📁 Core Folder Structure

```plaintext
ghostlog_kd/
├── README.md
├── glossary.md
├── markdown_for_dummies.md
├── onboarding_git_commands.md
├── timeline_modifications/
│   ├── templates/
│   ├── vYYYY.MM.DD–hhmm–description.md
│   └── ...
├── personal_notes/
│   ├── kalliope/
│   ├── kaia/
│   ├── nisha/
│   └── jack/                # (added Feb 2019)
├── future_evidence/
│   ├── 2019/
│   ├── 2020/
│   ├── 2021/
│   └── ...
├── supporting_docs/
│   ├── raw_memory_transcripts/
│   ├── source_confirmed_records/
│   └── flagged_discrepancies/
└── misc/
    └── gui_notes/
```

---

## 🗓️ File Naming Conventions

All timestamped logs (in `timeline_modifications/` and elsewhere) follow:

```bash
vYYYY.MM.DD–hhmm–description.md
```

Example:
```bash
v2019.01.06–1837–soft_intervention_george.md
```

This ensures **temporal clarity**, ease of sorting, and compatibility with our `ghost log` diffing tools.

---

## ⚠️ Access & Commit Protocols

- All pushes must be staged, committed, and logged using our `ghost` alias (see [`onboarding_git_commands.md`](onboarding_git_commands.md))
- Each log must indicate:
  - **Who logged it**
  - **What was changed**
  - **When the intervention happened** (if different from commit time)

Do **not** revert or reset commits without my approval. If you break something, make a panic commit and step away.

---

## 🖮 GUI Support

> “Yes, I’m building you a GUI. No, it’s not done yet. Use the terminal until then.” – K

---

## 🔐 ACCESS NOTES

**Encryption:**
- Repo is locally mirrored via Syncthing with full AES-256 encryption.
- Each contributor authenticates via SSH keypair and local vault token.

**IDE Guidance:**
- We DO NOT use VSCode.
- Recommended: JetBrains Fleet or any Markdown editor with Git integration and autosave enabled.
- Kaia and Nisha: if this line is confusing, ping me. I’ll explain it in English. Maybe. With tea.

---

## 💾 Local-Only Reminder

This is **not hosted on GitHub**. All changes sync via:
- Local NAS at the Bloomfield Square flat
- Encrypted offline backup drives
- Authorized devices only

Collaboration is terminal-based (for now), GUI to follow.

---

## 🧹 Want More Context?

- [glossary.md](glossary.md) – For all project-specific and time-travel-adjacent terms
- [markdown_for_dummies.md](markdown_for_dummies.md) – Formatting crash course for non-coders
- [onboarding_git_commands.md](onboarding_git_commands.md) – Your “ghost not git” starter pack

---

> _“The goal is simple: save the future, fix what can be fixed, protect Will.  
> The timeline is flexible. But some things—some people—are non-negotiable.”_  
> – Kalliope Dekker
