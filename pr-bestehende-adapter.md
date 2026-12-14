# Pull Requests an einen bestehenden Adapter

**Werkzeugneutral.** Gilt, wenn die Suche auf **MITMACHEN** hinausläuft: du arbeitest im **gleichen** GitHub-Repo weiter (Fork, Branch, PR) — Feature, Bugfix, Doku, Tests. **Kein** neues `ioBroker.*` von null.

Übersicht aller Pfade: [REGELWERK.md](REGELWERK.md). Neuer Adapter von Grund auf: [AGENTS.md](AGENTS.md).

---

## 1. Zuerst im Ziel-Repo schauen

Jedes Projekt ist anders. **Bevor** die KI loslegt:

- Gibt es `AGENTS.md`, `CLAUDE.md`, `CONTRIBUTING.md` oder Hinweise in der README?
- Welche Scripts gibt es? (`npm run lint`, `npm test`, `npm run release` …)
- Offene **und geschlossene** Issues zum Thema (ältere Anfragen → im PR verlinken)
- Diskussion mit Maintainer sinnvoll, wenn unklar?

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
| Changelog (ioBroker-Adapter) | README: unter `## Changelog` eine Zeile bei **`### **WORK IN PROGRESS**`** (englisch), wenn die Änderung changelog-relevant ist — **Standard** bei Repos mit `@alcalzone/release-script`, sofern das Ziel-Repo nichts anderes sagt |
| Release-Metadaten | **Kein** `common.version`-Bump und **keine** `common.news` in `io-package.json` im PR — Version und News setzt das **Release-Skript** des Maintainers |

---

## 3. Community-Adapter (fremdes Repo)

Häufige Erwartung bei [iobroker-community-adapters](https://github.com/iobroker-community-adapters):

- PR **klein** und reviewbar; README nur anfassen, wenn nötig
- Abhängigkeiten nicht „nebenbei“ modernisieren, es sei denn der Maintainer will es
- Feature-/Bugfix-PR: README-**WORK IN PROGRESS** wie oben; **nicht** selbst versionieren
- Kein Push direkt auf `master` ohne Absprache — Fork + PR
- Maintainerliste / Hilfe gesucht: [community-adapters/info](https://github.com/iobroker-community-adapters/info)

Die [REVIEW_CHECKLIST](https://github.com/ioBroker/ioBroker.repositories/blob/master/REVIEW_CHECKLIST.md) und der [Repositories-README](https://github.com/ioBroker/ioBroker.repositories/blob/master/README.md) gelten vor allem für **neue** Adapter und **Latest** — für einen Bugfix-PR trotzdem nützlich (jsonConfig, Roles, keine Secrets im Git).

---

## 4. Vor dem Absenden des PR

- [ ] **Lokal:** `npm run lint` / `npm test` (o. Ä.) — bei Fork-PRs laufen GitHub Actions oft **erst nach Freigabe** durch den Maintainer; vorher lokal mit Node.js/npm (inkl. Integrationstest, wenn das Repo das vorsieht)
- [ ] CI des Repos verstanden — im PR nach Freigabe grün werden lassen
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

Danke an [Forum #20](https://forum.iobroker.net/topic/86080/bevor-die-ki-einen-adapter-baut/20) (Changelog-WIP, Fork-CI, geschlossene Issues). Weitere Abläufe gern als Issue oder PR an [iobroker-adapter-ki-vorarbeit](https://github.com/crunchip77/iobroker-adapter-ki-vorarbeit) — Entwurf, keine offizielle Policy.