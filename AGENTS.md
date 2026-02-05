# Obsidian Personal CRM

A personal CRM managed as an Obsidian vault, organized with the Johnny Decimal system.

## Vault Structure (Johnny Decimal)

```
30-39 People & Network
├── 30 Contacts/       → 30.XX Firstname Lastname.md
├── 31 Companies/      → 31.XX Company Name.md
├── 32 Events/         → 32.XX Event Name.md
├── 33 Follow-ups/     → 33.01 Follow-up Queue.md
└── 34 Network Map/    → 34.01 Index.md
```

## ID Assignment

- IDs are sequential within each category (30.01, 30.02, 30.03...)
- To find the next available ID, scan existing files in the category folder
- Never reuse an ID, even if the original note was deleted

## Note Templates

### Contact (30.xx)

```markdown
---
jd-id: "30.XX"
type: contact
name: "Full Name"
company: "[[31.XX Company Name]]"
role: "Job Title"
met-at: "[[32.XX Event Name]]"
channels:
  linkedin: ""
  email: ""
  twitter: ""
tags: [contact, active]
last-contact: YYYY-MM-DD
next-follow-up: YYYY-MM-DD
warmth: cold | warm | hot
---

# Full Name

> One-line context: how I know them and why they matter

## Interactions

## Notes

- Interests:
- Can help me with:
- I can help with:

## Follow-up
```

### Company (31.xx)

```markdown
---
jd-id: "31.XX"
type: company
name: "Company Name"
sector: ""
contacts: ["[[30.XX Person]]"]
tags: [company]
---

# Company Name

## Key People

## Notes
```

### Event (32.xx)

```markdown
---
jd-id: "32.XX"
type: event
name: "Event Name"
date: YYYY-MM-DD
location: ""
people-met: ["[[30.XX Person]]"]
tags: [event]
---

# Event Name

## People Met

## Key Takeaways

## Follow-ups Created
```

## Conventions

- Wikilinks for all cross-references: `[[30.XX Name]]`
- Frontmatter always includes: jd-id, type, tags
- Warmth scale: `cold` (no recent contact) → `warm` (occasional) → `hot` (active relationship)
- Interaction types: coffee, call, video, email, event, slack, linkedin
- All generated content MUST be in Portuguese (pt-PT)
- Dates in ISO format: YYYY-MM-DD

## Cross-linking Rules

- Contact ↔ Company: bidirectional link
- Contact ↔ Event: bidirectional link (contact's `met-at`, event's `people-met`)
- Contact ↔ Contact: link in Notes section when introduced by someone

## Related Skills

See `.github/skills/` for specific tasks:

- `crm-log-interaction` — record a meeting, call, coffee, or conversation
- `crm-new-contact` — create a new contact note with all links
- `crm-follow-ups` — check who needs follow-up this week
- `crm-meeting-prep` — prepare context before meeting someone
