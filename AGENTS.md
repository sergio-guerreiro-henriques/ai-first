# Obsidian Personal CRM

> **Idioma:** Este vault está inteiramente em Português de Portugal (pt-PT). Todo o conteúdo gerado deve utilizar Português Europeu.

Um CRM pessoal gerido como vault Obsidian, organizado com o sistema Johnny Decimal.

## Estrutura do Vault (Johnny Decimal)

```
30-39 People & Network
├── 30 Contacts/       → 30.XX Firstname Lastname.md
├── 31 Companies/      → 31.XX Company Name.md
├── 32 Events/         → 32.XX Event Name.md
├── 33 Follow-ups/     → 33.01 Follow-up Queue.md
└── 34 Network Map/    → 34.01 Index.md
```

## Atribuição de IDs

- Os IDs são sequenciais dentro de cada categoria (30.01, 30.02, 30.03...)
- Para encontrar o próximo ID disponível, consultar os ficheiros existentes na pasta da categoria
- Nunca reutilizar um ID, mesmo que a nota original tenha sido eliminada

## Modelos de Notas

### Contacto (30.xx)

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

### Empresa (31.xx)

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

### Evento (32.xx)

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

## Convenções

- Wikilinks para todas as referências cruzadas: `[[30.XX Nome]]`
- Frontmatter inclui sempre: jd-id, type, tags
- Escala warmth: `cold` (sem contacto recente) → `warm` (ocasional) → `hot` (relação activa)
- Tipos de interação: coffee, call, video, email, event, slack, linkedin
- Todo o conteúdo gerado DEVE estar em Português de Portugal (pt-PT)
- Datas em formato ISO: YYYY-MM-DD

## Regras de Cross-linking

- Contacto ↔ Empresa: link bidirecional
- Contacto ↔ Evento: link bidirecional (`met-at` do contacto, `people-met` do evento)
- Contacto ↔ Contacto: link na secção Notes quando apresentados por alguém

## Skills Relacionadas

Ver `.github/skills/` para tarefas específicas:

- `crm-log-interaction` — registar uma reunião, chamada, café ou conversa
- `crm-new-contact` — criar uma nova nota de contacto com todos os links
- `crm-follow-ups` — verificar quem precisa de follow-up esta semana
- `crm-meeting-prep` — preparar contexto antes de encontrar alguém
