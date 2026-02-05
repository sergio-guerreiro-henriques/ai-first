---
name: crm-meeting-prep
description: >
  Prepare context before meeting someone. Summarizes past interactions,
  open action items, and suggests talking points.
  Also triggers on: preparar reunião com, prep meeting, briefing sobre,
  vou falar com, tenho reunião com.
---

# Meeting Prep

## Process

1. Find contact note by name in `30 Contacts/`
2. If not found → say "Contact not found in CRM."
3. Load and summarize:
   - Last 3 entries from `## Interactions`
   - All unchecked items from `## Follow-up`
   - Content from `## Notes` (interests, mutual help)
4. Check linked notes:
   - Company note → recent changes, key people
   - Other contacts at same company → recent interactions
5. Generate briefing in Portuguese:

```markdown
## Briefing: {Nome}
**Empresa:** {company} | **Papel:** {role} | **Warmth:** {warmth}

### Últimas interações
- {date} — {type}: {resumo}

### Ações pendentes
- [ ] {item}

### Sugestões de conversa
- {based on interests and past context}
```
