# OMABASE

> Personligt Dataoperativsystem inspirerat av Palantir Foundry — byggt på OpenFoundry,
> körs på OmaTerm (ThinkPad X1 Nano headless).

## Vision

OMABASE är ett personligt Dataoperativsystem som fungerar som **Single Source of Truth**
för data från alla mina projekt (CONDUCT, NOUS-trading, JUSTICE, ONCE, OSINT m.fl.).
Plattformen aggregerar, strukturerar och möjliggör djupgående analyser baserat på den data
jag väljer att integrera — och utgör därmed grunden för AI-assistenter, agent-arbetsflöden
och strategiskt beslutsfattande.

Inspirerat av Palantir Foundrys ontology-modell men i privat skala och under egen kontroll.

## Teknisk grund

OMABASE bygger på det open source-projekt som närmast matchar Foundry-arkitekturen:
**[DioCrafts/OpenFoundry](https://github.com/DioCrafts/OpenFoundry)** —
en Go-monorepo med 41+ mikroservicer + React-frontend, organiserad runt
Foundrys kapabilitetsmodell: ontology, datasets, applications, AI/ML,
governance, observability.

OpenFoundry är teknisk substrate. OMABASE är min egen platform-identitet, med
egna anpassningar, ontologier och integrationer. OpenFoundry-källkod importeras
i ett separat commit-steg så att vi har audit-trail mellan "ren upstream" och
"OMABASE-anpassningar".

## Driftmiljö

- **Server (host):** ThinkPad X1 Nano med **OmaTerm** — headless Arch Linux optimerad för 24/7-drift
- **Klient (commando):** ThinkPad X1 Carbon med Omarchy
- **Nätverk:** Tailscale (mesh-VPN) — OMABASE-tjänster bindas till Tailscale-interface, inte publika
- **Åtkomst:** Browser eller CLI från carbon mot `http://nano.<tailnet>:3000/`

Plattformen är headless. All verifiering sker via filer, loggar, `curl` och
`docker compose` — ingen GUI-baserad testning på server-sidan.

## Datalagring (Storage-strategi)

Plattformen designas så att **compute** (kraftiga services som körs på X1 Nano) är
separerat från **storage** (data som kan växa till TBs och flyttas senare).

**Fas 1 (bootstrap):** Alla bind-mounts pekar mot `/var/lib/omabase/<service>/`.
Ren tydlig namespace direkt på Nanos interna NVMe.

**Fas 2 (när data >200GB):** rsync av `/var/lib/omabase/` till extern
Thunderbolt-NVMe → uppdatera bind-mount-prefix i `infra/compose/`. Inga
kod-ändringar.

**Fas 3 (cold storage):** Cloudflare R2 / S3-kompatibel storage för dokument,
raw datasets, backups. Postgres/Vespa-index stannar lokalt.

Se `docs/STORAGE_STRATEGY.md` (kommer i FAS 2) för detaljer.

## Status

Repository skapat 2026-05-17 som **skelett**. Faktisk implementation följer när
OmaTerm-värden (X1 Nano) är åtkomlig via Tailscale.

## Repo-relationer

| Repo | Roll | URL |
|---|---|---|
| `1Beekeeper/OMABASE` (detta repo) | OMABASE-platform-källkod (private) | `git@github.com:1Beekeeper/OMABASE.git` |
| `DioCrafts/OpenFoundry` | Upstream teknisk grund (public, väl-underhållen) | `https://github.com/DioCrafts/OpenFoundry.git` |
| `1Beekeeper/OpenFoundry` | Public fork använd för PRs till upstream | `https://github.com/1Beekeeper/OpenFoundry.git` |

Idag (2026-05-17) har 4 PRs (#43-#46) från `1Beekeeper/OpenFoundry` mergeats till
upstream DioCrafts-main — bug-fixar för deployment-compose, build-context,
identity-migration och gateway-routing.

## Licens

TBD — beror på hur OpenFoundry-källkod inkorporeras (AGPL-3.0).
Privat repo tills licens-implications är genomgångna.
