---
name: crm-log-interaction
description: >
  Log an interaction with a contact in Obsidian CRM. Use when recording
  a meeting, call, coffee, email, or event conversation with someone.
  Also triggers on: registar interação, log de reunião, adicionar conversa,
  tive café com, falei com.
---

# Log Interaction

## Process

1. Find contact note by name in `30 Contacts/`
2. If not found → STOP. Say: "Contact not found. Use crm-new-contact skill to create it first."
3. Append interaction under `## Interactions` heading:

```markdown
### YYYY-MM-DD — {type}
- Contexto: {o que aconteceu}
- Pontos-chave: {insights}
- Ações: {próximos passos}
```

4. For each action item, add checkbox under `## Follow-up`:

```markdown
- [ ] {ação} — prazo {date}
```

5. Update frontmatter fields:
   - `last-contact` → today's date
   - `next-follow-up` → earliest action item due date
   - `warmth` → `hot` if in-person (coffee/event), `warm` if call/video, keep current if email/slack/linkedin

6. Cross-link any mentioned people, companies, or events using wikilinks

## Interaction Types

coffee | call | video | email | event | slack | linkedin
