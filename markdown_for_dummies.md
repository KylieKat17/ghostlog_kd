# 🧠 markdown_for_dummies.md

_A Guide for Kaia and Nisha, who are brilliant scientists but cannot be trusted with plain text files until proven otherwise._

---

## 📘 WHAT EVEN IS MARKDOWN?

Markdown is the chill cousin of HTML. It makes plain text files look clean and structured **without requiring a single brain cell of styling knowledge**. You write stuff in a `.md` file, and it renders nicely. It’s what powers this repo. It's how the changelogs work. It's *also* how I’m going to know if one of you accidentally tries to bold something using Comic Sans (don’t).

> **Kaia.** You’ve done formatting on AO3.  
> This is *basically* the same thing—but with fewer `<` and `>` gremlins, and no terrifying WYSIWYG toolbar trying to possess your mouse.

> **Nisha.** It’s like formatting a lab notebook. But instead of impressing a prof, you’re impressing your emotionally unwell best friend who is actively fighting God with a local Git repo.

---

## ✏️ BASIC FORMATTING CHEAT SHEET

| Action            | Markdown Syntax                 | Example                        |
|-------------------|----------------------------------|--------------------------------|
| Heading 1         | `#`                              | `# Main Title`                |
| Heading 2         | `##`                             | `## Subheading`               |
| Bold              | `**bold**`                       | `**Don’t Touch This Button**` |
| Italic            | `*italic*`                       | `*emotional damage*`          |
| List (bulleted)   | `-` or `*`                       | `- Kaia’s herbal backups`     |
| Numbered List     | `1.`                             | `1. Step One`                 |
| Link              | `[text](url)`                    | `[this one](https://google.com)` |
| Inline Code       | `` `code` ``                     | `` `git commit -m "help"` ``  |
| Code Block        | Triple backticks (```), language optional | ```bash
cd folder```        |
| Horizontal Line   | `---`                            | (just like this line here →)  |

---

## 🪓 RULES I WILL COME BACK FROM THE DEAD TO ENFORCE

1. **NO DOUBLE-SPACES AFTER PERIODS.** This isn’t a typewriter.
2. **DO NOT RICH TEXT EDIT.** Use plain text only. You *will* mess it up otherwise.
3. **NO TABS.** Use 2 spaces for indentation. Tabs break rendering on diff previews.
4. **NO STYLING IN ALL CAPS.** Unless you’re *really* screaming. Or it’s a section header. Or you’re me.
5. **NO COMIC SANS.** It’s not supported natively by Markdown and I am *not* about to introduce it.  
   If your soul is that cursed, find a better font or talk to me about your childhood trauma.

---

## 🗂️ FILES YOU’RE ALLOWED TO TOUCH

You have write access to the following:
- `timeline_modifications/` – **Only your own logs unless helping me debug**
- `supporting_docs/` – **Only if Kals tags you in a TODO**
- `personal_directives/` – **Your own folder. You’re allowed to feel feelings. Just markdown them.**

Leave everything else alone unless I say otherwise or I've permanently vanished into the wall.

---

## 💬 MARKDOWN STYLE TIPS FROM KALS

- **Use hyphen `-` for lists** even if GitHub says `*` is fine. I like `-`. Fight me.
- **Use code blocks** for terminal commands, file paths, or emotional devastation.
- **Don’t force line breaks.** Markdown wraps lines automatically unless you need a new paragraph (in which case, just leave a line of space).
- **Comment things for future you.** Put `<!-- like this -->` to leave invisible notes.

---

## 🧪 PRACTICE TIME – TRY THIS

Copy this and paste it into your personal `sandbox/kaia_notes.md` or `sandbox/nisha_fieldnotes.md`:

```md
# 🌿 Kaia’s Field Notes – Jan 7, 2019

## Entry 01 – Timeline Weirdness & Lavender Sprigs

- Asked Kals what would happen if I just... *let George fall down a well.*
- Kals did not say no. She said “Not yet.”
- Started planting emotional support rosemary near the modem.
```

---

## 🤯 FINAL NOTE

This file will autosave. Your brain will not. Use this as your safety net.

If something renders weirdly, it’s probably because you left a space in the wrong place or forgot to close a bold tag. If you panic, commit your changes anyway with a message like:

```bash
git commit -m "pls fix it Kals I broke the layout again"
```

I’ll fix it.

You’re doing great.

And if this feels overwhelming—take a break, make tea, then come back and format it like you’re leaving a trail for your future self. Because you are.

---

_– Kals (🦇 Admin of the Repo, Keeper of Chaos, Guardian of Semantic Line Breaks)_
