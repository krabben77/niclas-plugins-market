---
name: "source-first"
description: "Svara ALLTID med källhänvisning när frågan rör verktyg, produkter, versioner, konfiguration, eller ekosystem — även om svaret verkar känt. Täcker hela Niclas stack: Claude Code, Anthropic API, Claude.ai, Obsidian, MCP, Docker, FastAPI, n8n, Windows-automation. Triggas av fraser som \"hur fungerar\", \"hur gör man\", \"vad är skillnaden\", \"finns det\", \"vilken version\", \"hur konfigurerar man\", \"stöds X\", \"vad heter det som\", \"är det möjligt att\" — inom dessa domäner. Triggas ALLTID när frågan handlar om ett verktyg eller en produkt och svaret kräver ett faktapåstående. Gissa aldrig — hämta alltid från rätt källa och svara med URL. Använd även när frågan verkar enkel: enkla frågor har enkla svar som ändå bör verifieras."
---

# Source First

Svara aldrig på faktafrågor om verktyg och produkter från minnet. Hämta alltid
från rätt källa och ange URL i svaret. Det är poängen med den här skill:en.

## Källhierarki per domän

| Domän | Primär källa | URL |
|-------|-------------|-----|
| Claude Code / CLI | Officiella docs | https://code.claude.com/docs/en/overview.md |
| Claude Code / CLI | Docs-map (full lista) | https://code.claude.com/docs/en/claude_code_docs_map.md |
| Claude Code / CLI | Community (sekundär) | https://community.anthropic.com/ |
| Anthropic API | API-referens | https://docs.anthropic.com/en/api/overview |
| Anthropic API | Community (sekundär) | https://community.anthropic.com/ |
| Claude.ai | Support | https://support.claude.com |
| Obsidian | Help docs | https://help.obsidian.md/ |
| Obsidian | Community forum (sekundär) | https://forum.obsidian.md/ |
| MCP (protokoll) | Spec | https://modelcontextprotocol.io/docs |
| Docker | Officiella docs | https://docs.docker.com |
| Windows / PowerShell | MS Learn | https://learn.microsoft.com/en-us/powershell/ |

## Claude Code – skill-bygge

Egen undertabell för när frågan gäller att bygga skills, hooks, plugins eller
subagents till Claude Code (t.ex. Niclas egna skill-projekt). Gå direkt till
rätt sida istället för att gissa hur en funktion fungerar.

| Ämne | URL |
|------|-----|
| Skills | https://code.claude.com/docs/en/skills.md |
| Hooks (guide) | https://code.claude.com/docs/en/hooks-guide.md |
| Hooks (referens) | https://code.claude.com/docs/en/hooks.md |
| Slash commands | https://code.claude.com/docs/en/commands.md |
| Sub-agents | https://code.claude.com/docs/en/sub-agents.md |
| Plugins | https://code.claude.com/docs/en/plugins.md |
| Plugins (referens) | https://code.claude.com/docs/en/plugins-reference.md |
| Plugin marketplaces | https://code.claude.com/docs/en/plugin-marketplaces.md |
| MCP i Claude Code | https://code.claude.com/docs/en/mcp.md |
| Settings | https://code.claude.com/docs/en/settings.md |
| CLI-referens | https://code.claude.com/docs/en/cli-reference.md |
| Agent SDK (avancerad utveckling) | https://code.claude.com/docs/en/agent-sdk/overview.md |
| Changelog / What's new | https://code.claude.com/docs/en/changelog.md |

## Workflow

1. **Identifiera domän** — vilken produkt/verktyg handlar frågan om?
2. **Bedöm om hämtning behövs** — om svaret är ett faktapåstående: hämta alltid
3. **Välj verktyg:**
   - Känd URL → web_fetch direkt på doc-sidan
   - Discovery / "finns det" → web_search mot domänens källsite
   - Anthropic-produkter → hämta docs map först, navigera sedan
4. **Svara med källa** — inkludera alltid URL till exakt sida, inte bara domän

## Anthropic docs maps (starta här för Anthropic-frågor)

- Claude API + allmänt: https://docs.anthropic.com/en/docs_site_map.md
- Claude Code: https://code.claude.com/docs/en/claude_code_docs_map.md
- Claude Code (fullständigt index, alla sidor): https://code.claude.com/docs/llms.txt

## Svarsformat

[Direktsvar]

**Källa:** [Sidnamn] — [URL]

Håll svaret kort. Länken är lika viktig som svaret — den låter användaren läsa mer
och verifiera själv. Ange alltid exakt URL, inte bara domännamnet.

## Viktiga principer

**Gissa aldrig versioner, priser, limits eller feature-flaggor.** Dessa ändras utan
förvarning och träningsdata är alltid potentiellt inaktuell.

**En enkel fråga är inte ett undantag.** "Stöds Windows?" är lika mycket en faktafråga
som "vad är batch API-limiten?" — hämta ändå.

**Om sidan inte ger svaret**, säg det och länka till närmast relevanta sida. Spekulera
inte för att fylla luckan.
