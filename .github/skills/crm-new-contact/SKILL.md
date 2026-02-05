---
name: crm-new-contact
description: >
  Create a new contact note in Obsidian CRM. Use when someone new is met
  at an event, introduced by a colleague, or needs to be tracked.
  Also triggers on: novo contacto, conheci alguém, adicionar pessoa,
  new person, met someone.
---

# New Contact

## Process

1. Scan `30 Contacts/` to find the next available 30.XX ID
2. Create note using the Contact template from AGENTS.md
3. Fill in all provided fields (name, company, role, channels)
4. If met at an event:
   - Link `met-at` to `[[32.XX Event Name]]`
   - Add contact to event note's `people-met` list
5. If company exists in `31 Companies/`:
   - Link `company` to `[[31.XX Company]]`
   - Add contact to company note's `## Key People`
6. If company doesn't exist → create it with next available 31.XX ID
7. Set `warmth: warm` and `next-follow-up` to today + 7 days
8. Set `last-contact` to today
