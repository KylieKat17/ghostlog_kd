## 📄 `filename_conventions.md` – Standard Naming Protocols for ghostlog_kd

To ensure consistency, versioning, and clean diffing within the repository, the following file naming conventions are used across all branches of the ghostlog_kd system.

---

### 🔧 Modification Logs (`timeline_modifications/`)

**Format:**
```
vYYYY.MM.DD–hhmm–short_description.md
```

**Components:**
- `v` prefix indicates a versioned intervention
- `YYYY.MM.DD` = date the entry was committed/logged
- `hhmm` = 24-hour timestamp of entry (time of submission, not action)
- `short_description` = brief lowercase slug separated by underscores or hyphens

**Examples:**
- `v2019.01.04–0638-init_awake.md`
- `v2019.01.06–1837-soft_intervention_george.md`

---

### 📅 Fixed Event Files (`future_event_log/`)

**Format:**
```
YYYY.MM.DD–event_title.md
```

**Components:**
- No versioning prefix — these are factual record points
- `event_title` = concise lowercase description using hyphens

**Examples:**
- `2019.02.16-vidcon_london.md`
- `2020.05.01-lockdown_extension.md`

---

### 📌 Risk Assessments (`risk_assessments/`)

**Format:**
```
RA-YYYY.MM.DD–subject.md
```

**Components:**
- `RA` = Risk Assessment
- `subject` = short descriptor (event, person, or system)

**Example:**
- `RA-2019.01.04-initial-risks.md`

---

### 👤 Personal Logs & Directives (`personal_directives/`)

Use semantic filenames grouped by theme within subdirectories.

**Examples:**
- `education/kcl_audit_tasks.md`
- `publications/early_paper_seeding.md`
- `wellbeing_logs/grief_list.md`

---

### 🔍 Supporting Documents (`supporting_docs/`)

**Reconstructed from memory:**
```
YYYY.MM.DD–source_or_clip–recon.md
```

**From legacy archives:**
```
YYYY–source–original.md
```

**Examples:**
- `2020.07.14-stream_clip_wilbur_cats–recon.md`
- `2016-discord_chat_wrenhouse–original.md`

---

This document should be updated alongside `index.md` when structural formats change.
