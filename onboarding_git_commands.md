# 👻 onboarding_git_commands.md

_A “Git But Make It Ghost” primer for Kaia and Nisha_  
**Created by Kals – Jan 5, 2019**

---

## 🧠 Before We Begin

Hi babes.

I know. This isn’t Google Docs. I miss the little anonymous capybaras too.

Live collaboration would be great. But we’re not syncing to the cloud, and I am not building a shadow version of Google Suite from scratch in the flat. Too many moving parts, too little time.

**So for now—we’re using the terminal. But only temporarily.**  
I’m already halfway into mocking up a GUI that’ll give you commit/push/pull buttons and a comfy change tracker, no command line needed. It’ll be cute, I promise.

In the meantime, I’ve made everything friendlier by overriding `git` with the alias `ghost`, so you don’t accidentally connect this to GitHub or trigger a real repo handshake.

You’ll still be doing version control. You’ll just be talking to a ghost instead of a server.

---

## ⚙️ SETUP CHECKLIST

Before anything else, make sure the following are true:
- You’ve opened JetBrains Fleet (autosave on, light mode off, bless you)
- You’ve connected to the `ghostlog_kd` folder on your local drive
- You’ve opened a terminal in that folder (JetBrains will do this for you)

---

## 🪄 BASIC COMMANDS

### 📝 1. Stage Your Work
```bash
ghost add .
```
This tells the ghost, “Hey, I’ve changed things. Remember them.”

---

### 🗒️ 2. Write Your Log Entry
```bash
ghost commit -m "your message here"
```
Examples:
```bash
ghost commit -m "added initial notes to Jan 6 entry"
ghost commit -m "Kals told me to fix the vibe tag"
```

---

### 📤 3. Share with the Circle
```bash
ghost push
```
This syncs your updates across the local flat’s NAS.  
**Push it and poof—we’ve all got your update. Flat-wide ghost gossip unlocked.**

---

### 📥 4. Pull Others' Changes
```bash
ghost pull
```
Use this **before starting your own work**, especially if you haven’t synced in a few hours. This will make sure you’re not editing a stale copy.

---

## 🕵️ INSPECTING THINGS

### 🔍 What did I just change?
```bash
ghost diff
```

### 🧾 What did everyone log recently?
```bash
ghost log --oneline
```

### 🔎 Who added that weird timestamp header?
```bash
ghost blame filename.md
```

---

## 🧯 IF YOU MESS SOMETHING UP

Don’t try to undo it yourself.

Just commit what you’ve got with a message like:
```bash
ghost commit -m "PANIC MODE – help me Kals"
```

Then stop touching things and ping me.

I promise I can fix it faster than you can break it.

---

## 📎 FINAL NOTES

- Do **not** rename or move files without telling me. The internal linking structure will cry.
- Your name is auto-attached to your commit. Don’t commit under mine. We will *know.*
- If you get stuck, commit what you have with a message like `"NEED KALS"` and I’ll come debug it with you.

🥀 You’re not expected to be perfect. You’re expected to try.  
And I’ll make the GUI as soon as I finish cleaning up the metadata rot in the 2021 directory.

More soon.

_Kals_
