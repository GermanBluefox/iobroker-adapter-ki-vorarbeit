# Regelwerk — wo welche Anweisung liegt

**Keine ioBroker-Policy.** Bei Widerspruch gilt [iobroker.dev](https://www.iobroker.dev/), [ioBroker.repositories](https://github.com/ioBroker/ioBroker.repositories/blob/master/README.md) und der [AI Developer Guide](https://github.com/Jey-Cee/iobroker-ai-developer-guide).

---

## Nach der Suche: drei Wege

| Empfehlung | Du willst … | Anweisung hier |
|------------|-------------|----------------|
| **NUTZEN** | vorhandenen Adapter installieren | [SKILL-KURZ.md](SKILL-KURZ.md) / lange Skills — kein neues Repo |
| **MITMACHEN** | im **bestehenden** Adapter-Repo weiterbauen (Feature/Bug, Fork/PR) | [pr-bestehende-adapter.md](pr-bestehende-adapter.md) |
| **NEU** | neues Gerät/API, neues `ioBroker.*`-Repo | [AGENTS.md](AGENTS.md) · [SKILL-KURZ.md](SKILL-KURZ.md) · lange Skills |

„Mitmachen“ in der Suche heißt: **dasselbe Projekt**, nicht „irgendwie bei ioBroker helfen“.

---

## Schichten (Chat → Repo → offiziell)

| Schicht | Datei | Wofür |
|---------|--------|--------|
| Chat (kopieren) | [SKILL-KURZ.md](SKILL-KURZ.md) | Eine Seite für jede KI |
| Ausführlich | [skill-ai-adapter-entwicklung.md](skill-ai-adapter-entwicklung.md) / [skill-ai-adapter-development.md](skill-ai-adapter-development.md) | Vollständiger Skill DE/EN |
| Agent im Projekt | [AGENTS.md](AGENTS.md) | Tools, die `AGENTS.md` / `CLAUDE.md` im Repo lesen — Schwerpunkt **neuer** Adapter |
| PR am bestehenden Repo | [pr-bestehende-adapter.md](pr-bestehende-adapter.md) | Fremdes oder eigenes **bestehendes** Adapter-Repo, Pull Request |
| Offiziell | Portal, Guide, repositories-README | Maßgeblich für Aufnahme und Review |

**Ziel (Forum / Maintainer):** eine **gepflegte** Variante davon direkt im [create-adapter](https://github.com/ioBroker/create-adapter)-Output — nicht jeder baut sich Regeln zusammen.

---

## Entwürfe für offizielle Kanäle

| Thema | Hier |
|--------|------|
| AdapterRequests (Suche + Claim) | [github/ISSUE_TEMPLATE-adapter_requests.yml](github/ISSUE_TEMPLATE-adapter_requests.yml) |
| Latest-PR (Transparenz) | [github/PULL_REQUEST_TEMPLATE-latest-repo.md](github/PULL_REQUEST_TEMPLATE-latest-repo.md) |
| Roadmap | [PLANUNG.md](PLANUNG.md) |