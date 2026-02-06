# CRM Pessoal com Skills no VS Code

Um CRM pessoal em linguagem natural, construido como vault Obsidian e operado atraves de skills no VS Code. Basta escrever frases como "conheci a Maria na conferencia" e o agente cria, atualiza e liga notas automaticamente.

Este repositorio serve como exemplo pratico de como utilizar [Agent Skills](https://code.visualstudio.com/docs/copilot/customization/agent-skills) para criar interfaces conversacionais sobre ficheiros Markdown.

## Pre-requisitos

- [VS Code](https://code.visualstudio.com/) com a extensao [GitHub Copilot](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot)
- [Obsidian](https://obsidian.md/) (opcional, para visualizacao e navegacao do vault)

## Como funciona

```
Utilizador                  VS Code Chat                 Vault
   |                            |                          |
   |-- "conheci o Rui na       |                          |
   |    conferencia Flutter" -->|                          |
   |                            |-- (carrega skill         |
   |                            |    crm-new-contact)      |
   |                            |                          |
   |                            |-- cria 30.XX Rui.md ---->|
   |                            |-- atualiza 32.XX      -->|
   |                            |    evento (people-met)   |
   |                            |-- cria/liga 31.XX     -->|
   |                            |    empresa               |
   |                            |                          |
   |<-- "Contacto criado com   |                          |
   |     follow-up a 7 dias" --|                          |
```

1. O utilizador escreve uma frase natural no chat do VS Code
2. O agente identifica a skill mais adequada com base na `description` do `SKILL.md`
3. A skill executa o processo definido: cria/edita ficheiros Markdown com frontmatter YAML e wikilinks
4. O resultado e apresentado ao utilizador e fica disponivel no vault Obsidian

## Estrutura do projeto

O vault segue o sistema [Johnny Decimal](https://johnnydecimal.com/) para organizar todas as notas:

```
ai-first/
├── AGENTS.md                          # Convencoes, templates e regras do vault
├── README.md                          # Este ficheiro
├── .github/
│   └── skills/
│       ├── crm-new-contact/SKILL.md   # Criar novo contacto
│       ├── crm-log-interaction/SKILL.md # Registar interacao
│       ├── crm-meeting-prep/SKILL.md  # Preparar reuniao
│       └── crm-follow-ups/SKILL.md    # Verificar follow-ups
└── 30-39 People & Network/
    ├── 30 Contacts/                   # 30.XX Firstname Lastname.md
    ├── 31 Companies/                  # 31.XX Company Name.md
    ├── 32 Events/                     # 32.XX Event Name.md
    ├── 33 Follow-ups/                 # 33.01 Follow-up Queue.md
    └── 34 Network Map/               # 34.01 Index.md
```

Cada categoria tem IDs sequenciais (30.01, 30.02, ...) que nunca sao reutilizados.

## Skills disponiveis

| Skill | Triggers | Descricao |
|-------|----------|-----------|
| `crm-new-contact` | "novo contacto", "conheci alguem", "adicionar pessoa", "met someone" | Cria nota de contacto, liga a empresa e evento, define follow-up a 7 dias |
| `crm-log-interaction` | "registar interacao", "tive cafe com", "falei com", "log de reuniao" | Adiciona interacao ao contacto, atualiza warmth e follow-ups |
| `crm-meeting-prep` | "preparar reuniao com", "briefing sobre", "vou falar com" | Gera briefing com ultimas interacoes, acoes pendentes e sugestoes de conversa |
| `crm-follow-ups` | "follow-ups pendentes", "quem devo contactar", "check follow-ups" | Lista contactos que precisam de atencao com base em datas e warmth |

## Exemplos de utilizacao

```
> Conheci a Maria Sousa na Startup Weekend. Trabalha na CloudBase como Product Manager.

> Tive cafe com o Joao Silva ontem. Falamos sobre a proposta de parceria.

> Prepara-me para a reuniao com a Ana Costa.

> Quem devo contactar esta semana?
```

## Modelo de dados

Cada nota utiliza frontmatter YAML para metadados estruturados e wikilinks para referencias cruzadas.

**Contacto** (simplificado):

```yaml
---
jd-id: "30.01"
type: contact
name: "Joao Silva"
company: "[[31.01 TechWave]]"
role: "CTO"
met-at: "[[32.01 Flutter Meetup Lisboa Jan 2026]]"
warmth: warm
last-contact: 2026-01-15
next-follow-up: 2026-01-22
tags: [contact, active]
---
```

Os wikilinks (`[[...]]`) permitem navegacao bidirecional no Obsidian entre contactos, empresas e eventos.

## Como ativar as skills no VS Code

1. Instalar a extensao [GitHub Copilot](https://marketplace.visualstudio.com/items?itemName=GitHub.copilot) no VS Code
2. Abrir as Settings do VS Code e ativar:
   ```
   chat.useAgentSkills: true
   ```
3. Abrir o vault como pasta no VS Code

As skills sao ativadas **automaticamente**. Nao e necessario invoca-las manualmente. O agente analisa o prompt do utilizador e carrega a skill relevante com base no campo `description` de cada `SKILL.md`.

Basta escrever frases naturais no chat (em portugues ou ingles) e o agente decide qual a skill a utilizar.

Referencia: [Agent Skills - VS Code Docs](https://code.visualstudio.com/docs/copilot/customization/agent-skills)

## Como criar novas skills

Cada skill e uma pasta em `.github/skills/` com um ficheiro `SKILL.md`.

### Estrutura de ficheiros

```
.github/skills/<nome-da-skill>/SKILL.md
```

### Anatomia do SKILL.md

O ficheiro tem duas partes: frontmatter YAML (metadados) e o processo em Markdown.

```yaml
---
name: nome-da-skill
description: >
  Descricao do que a skill faz. Incluir triggers em linguagem natural
  para que o agente saiba quando ativar.
  Also triggers on: trigger pt-PT, trigger en, outra frase.
---
```

- `name` — Identificador unico da skill
- `description` — Texto que o agente usa para decidir quando carregar a skill. Incluir frases-chave tanto em portugues como em ingles

### Exemplo completo: criar `crm-search-contact`

**1. Criar a pasta:**

```
.github/skills/crm-search-contact/
```

**2. Criar o ficheiro `SKILL.md`:**

```markdown
---
name: crm-search-contact
description: >
  Search for a contact in Obsidian CRM by name, company, or tags.
  Returns matching contacts with summary information.
  Also triggers on: procurar contacto, encontrar pessoa, search contact,
  quem trabalha na, contactos com tag.
---

# Search Contact

## Process

1. Receber criterios de pesquisa (nome, empresa, tags)
2. Percorrer todas as notas em `30 Contacts/`
3. Ler o frontmatter de cada nota e filtrar por:
   - Nome (parcial ou completo)
   - Empresa (via campo `company`)
   - Tags (via campo `tags`)
4. Para cada resultado, apresentar:
   - Nome e empresa
   - Role e warmth
   - Data do ultimo contacto
5. Ordenar por relevancia e apresentar em portugues
6. Se nenhum resultado → sugerir criacao com crm-new-contact
```

### Boas praticas

- Manter os processos simples e sequenciais
- Incluir triggers em portugues e ingles no campo `description`
- Referenciar o `AGENTS.md` para manter consistencia com as convencoes do vault
- Utilizar wikilinks (`[[...]]`) para cross-linking entre notas
- Ao adicionar uma nova skill, verificar que nao duplica funcionalidade existente

## Licenca

MIT
