---
name: crm-follow-ups
description: >
  Check pending follow-ups in Obsidian CRM. Lists contacts needing
  attention based on due dates and last contact.
  Also triggers on: quem devo contactar, follow-ups pendentes,
  who should I reach out to, check follow-ups.
---

# Check Follow-ups

## Process

1. Scan all notes in `30 Contacts/`
2. Read frontmatter of each note
3. Flag contacts where:
   - `next-follow-up` ≤ today, OR
   - `last-contact` older than 30 days AND `warmth` is `hot` or `warm`
4. Sort results: `hot` first, then `warm`, then by oldest `last-contact`
5. For each flagged contact, show:
   - Name and company
   - Last interaction date and type
   - Open follow-up checkboxes (unchecked items from `## Follow-up`)
   - Days since last contact
6. Output as a checklist in Portuguese
