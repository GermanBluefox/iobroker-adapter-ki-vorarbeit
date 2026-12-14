# Pull Requests an einen bestehenden Adapter

**Werkzeugneutral.** Gilt, wenn die Suche auf **MITMACHEN** hinausläuft: du arbeitest im **gleichen** GitHub-Repo weiter (Fork, Branch, PR) — Feature, Bugfix, Doku, Tests. **Kein** neues `ioBroker.*` von null.

Übersicht aller Pfade: [REGELWERK.md](REGELWERK.md). Neuer Adapter von Grund auf: [AGENTS.md](AGENTS.md).

---

## 1. Zuerst im Ziel-Repo schauen

Jedes Projekt ist anders. **Bevor** die KI loslegt:

- Gibt es `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md` oder Hinweise in der README?
- Welche Scripts gibt es? (`npm run lint`, `npm test`, `npm run release` …)
- Offene Issues / Diskussion mit Maintainer sinnvoll?

Wenn das Repo nichts vorschreibt: unten die **Minimal-Regeln** und [DrozmotiX/ioBroker-Copilot-Instructions](https://github.com/DrozmotiX/ioBroker-Copilot-Instructions) als Orientierung — **kein** Ersatz für Maintainer-Wünsche.

---

## 2. Was die KI typischerweise soll

| Thema | So |
|--------|-----|
| Umfang | **Ein PR-Thema** (ein Bugfix oder ein Feature); minimaler Diff |
| Stil | Bestehenden Code-Stil und Patterns im Repo nachahmen |
| Tests | Im Repo vorhandene Tests **grün** lassen; sinnvolle Tests nur wenn das Projekt das so macht |
| Lint | `npm run lint` (o. Ä.), wenn im Repo vorgesehen |
| Sprache | Commit-/PR-Beschreibung oft Englisch; Code-Kommentare wie im bestehenden Repo |
| Releases | **Kein** eigenständiges Version-Bump, **kein** `common.news`, **kein** Changelog-Eintrag für fremde Maintainer-Repos — nur wenn Maintainer/Projekt das ausdrücklich so will |

---

## 3. Community-Adapter (fremdes Repo)

Häufige Erwartung bei [iobroker-community-adapters](https://github.com/iobroker-community-adapters):

- PR **klein** und reviewbar; README nur anfassen, wenn nötig
- Abhängigkeiten nicht „nebenbei“ modernisieren, unless Maintainer will es
- Kein Push direkt auf `master` ohne Absprache — Fork + PR
- Maintainerliste / Hilfe gesucht: [community-adapters/info](https://github.com/iobroker-community-adapters/info)

Die [REVIEW_CHECKLIST](https://github.com/ioBroker/ioBroker.repositories/blob/master/REVIEW_CHECKLIST.md) und der [Repositories-README](https://github.com/ioBroker/ioBroker.repositories/blob/master/README.md) gelten vor allem für **neue** Adapter und **Latest** — für einen Bugfix-PR trotzdem nützlich (jsonConfig, Roles, keine Secrets im Git).

---

## 4. Vor dem Absenden des PR

- [ ] CI des Repos (GitHub Actions) verstanden — lokal oder im PR grün
- [ ] PR-Text: **was**, **warum**, wie getestet
- [ ] Keine Secrets, keine `.env`, keine Tokens im Diff
- [ ] Bei Breaking Change: im PR klar sagen (Maintainer entscheidet Release)

**Adapter Check / Repochecker** sind vor allem Pflicht auf dem Weg zu **npm + Latest** für **neue** Adapter. Für einen kleinen PR am lebenden Repo oft optional — aber `npx @iobroker/repochecker <repo>` kann trotzdem Lücken zeigen.

---

## 5. Abgrenzung

| Situation | Dokument |
|-----------|----------|
| Neues Repo, Creator, AdapterRequests, Latest | [AGENTS.md](AGENTS.md), lange Skills |
| Nur installieren | Suche → **NUTZEN**, kein PR nötig |
| Du forkst und wirst Mit-Maintainer | Wie Maintainer des Repos vereinbart |

---

## Mitarbeit an diesem Text

Abläufe aus der Praxis (z. B. aus dem [Forum-Thread](https://forum.iobroker.net/topic/86080/bevor-die-ki-einen-adapter-baut)) gern als Issue oder PR an [iobroker-adapter-ki-vorarbeit](https://github.com/crunchip77/iobroker-adapter-ki-vorarbeit) — Entwurf, keine offizielle Policy.