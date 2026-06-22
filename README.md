# Awesome Tournament Suite [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of resources, tools, and integrations for the [Tournament Suite](https://tournamentsuite.com) platform — the connected platform for esports organizers, players, and developers.

> **Add a resource:** Open a [discussion](https://github.com/orgs/Tournament-Suite/discussions/categories/ideas) or submit a PR with a brief description and working URL.

---

## Contents

- [Official Resources](#official-resources)
- [Official SDKs and Tools](#official-sdks-and-tools)
- [API and Developer Docs](#api-and-developer-docs)
- [Game Integration Guides](#game-integration-guides)
- [Matchmaking and Circuits](#matchmaking-and-circuits)
- [CS2 and Server Automation](#cs2-and-server-automation)
- [Tutorials and Show and Tell](#tutorials-and-show-and-tell)
- [Organizer Resources](#organizer-resources)
- [Community Discussions](#community-discussions)
- [Contributing](#contributing)

---

## Official Resources

- [tournamentsuite.com](https://tournamentsuite.com) — Platform homepage
- [Developer Docs](https://tournamentsuite.com/developer) — API reference and guides
- [Live Player Portal Demo](https://arena.tournamentsuite.com) — Full white-label player experience: Battle Pass, Marketplace, Fantasy, LFG, match lobbies
- [GitHub Discussions](https://github.com/orgs/Tournament-Suite/discussions) — Community Q&A, announcements, ideas, polls

---

## Official SDKs and Tools

- [api-docs](https://github.com/Tournament-Suite/api-docs) — OpenAPI 3.0 spec, Postman collection, webhook event catalog (32 event types), per-domain reference docs
- [sdk-js](https://github.com/Tournament-Suite/sdk-js) — TypeScript/JavaScript SDK (`@tournamentsuite/sdk`) — REST client, WebSocket realtime, HMAC webhook verification, 8 resource classes
- [webhook-examples](https://github.com/Tournament-Suite/webhook-examples) — Copy-paste webhook handlers in Node.js/Express, Next.js, Python/FastAPI, Go, PHP/Laravel — includes 32 sample payload JSONs
- [widgets](https://github.com/Tournament-Suite/widgets) — Embeddable bracket, leaderboard, registration form, and schedule widgets (`@tournamentsuite/widgets`) — React, Vue, and plain HTML examples

---

## API and Developer Docs

- [API Reference](https://api.tournamentsuite.com/api/docs) — Live interactive Swagger UI (OpenAPI 3.0)
- [Tournaments](https://github.com/Tournament-Suite/api-docs/blob/main/docs/tournaments.md) — Create and manage tournaments, brackets, stages, seeding, standings
- [Matches](https://github.com/Tournament-Suite/api-docs/blob/main/docs/matches.md) — Match lifecycle, scoring, disputes, real-time engagement, live polls
- [Participants](https://github.com/Tournament-Suite/api-docs/blob/main/docs/participants.md) — Registration workflow, check-in, disqualification, waitlist
- [Circuits](https://github.com/Tournament-Suite/api-docs/blob/main/docs/circuits.md) — Multi-event circuits, seasons, regions, tiers, rankings, standings
- [Users](https://github.com/Tournament-Suite/api-docs/blob/main/docs/users.md) — Player profiles, social graph, leaderboard, career dashboard, game accounts
- [CS2](https://github.com/Tournament-Suite/api-docs/blob/main/docs/cs2.md) — CS2 server fleet management, rentals, match automation, plugin webhooks
- [Developer Portal](https://github.com/Tournament-Suite/api-docs/blob/main/docs/developer.md) — API keys, webhook subscriptions, sandbox, code generator
- [Matchmaking](https://github.com/Tournament-Suite/api-docs/blob/main/docs/matchmaking.md) — Skill-based queue system, party management, ready-check
- [Marketplace](https://github.com/Tournament-Suite/api-docs/blob/main/docs/marketplace.md) — Listings, bids, offers, escrow, reviews, billing
- [Webhooks](https://github.com/Tournament-Suite/api-docs/blob/main/docs/webhooks.md) — HMAC verification, retry behavior, circuit breaker, delivery envelope
- [Webhook Events Catalog](https://github.com/Tournament-Suite/api-docs/blob/main/WEBHOOK_EVENTS.md) — All 32 event types with payload shapes and real-world examples
- [Postman Collection](https://github.com/Tournament-Suite/api-docs/blob/main/postman_collection.json) — Import into Postman for instant API exploration

---

## Game Integration Guides

- [CS2 Match Automation](https://github.com/orgs/Tournament-Suite/discussions/2) — Full CS2 server automation: fleet management, match lifecycle, RCON, demo upload, plugin webhooks
- [Valorant Integration](https://github.com/orgs/Tournament-Suite/discussions/4) — Riot Games API setup, account verification, stat auto-import
- [Dota 2 Lobby Bot](https://github.com/orgs/Tournament-Suite/discussions/6) — Steam lobby management, hero bans, in-game result parsing
- [Brawl Stars OAuth2](https://github.com/orgs/Tournament-Suite/discussions/15) — Per-project Supercell token isolation, preventing cross-tenant token reuse
- [Trackmania Nadeo Auth](https://github.com/orgs/Tournament-Suite/discussions/16) — Dual-token auth deep dive (dedicated server token + club token)

---

## Matchmaking and Circuits

- [Matchmaking Queue System](https://github.com/Tournament-Suite/api-docs/blob/main/docs/matchmaking.md) — Join queues, poll status, party support, rating updates
- [Circuit and Season Management](https://github.com/Tournament-Suite/api-docs/blob/main/docs/circuits.md) — Multi-event seasons, regional standings, tier promotions
- [Ranking API v2](https://github.com/Tournament-Suite/api-docs/blob/main/docs/circuits.md#rankings) — Range-header pagination, multi-dimensional filters (entity type, region, season)

---

## CS2 and Server Automation

- [CS2 Server Fleet](https://github.com/Tournament-Suite/api-docs/blob/main/docs/cs2.md#project-scoped-server-management) — Provision, start/stop, RCON, file browser, demo listing
- [CS2 Rental Servers](https://github.com/Tournament-Suite/api-docs/blob/main/docs/cs2.md#rentals) — On-demand rental sessions with RCON, demo download, credit tracking
- [CS2 Plugin Webhooks](https://github.com/Tournament-Suite/api-docs/blob/main/docs/cs2.md#plugin-webhooks) — HMAC-signed callbacks from the in-game plugin, config serving
- [CS2 Companion Plugin](https://github.com/Tournament-Suite/api-docs/blob/main/docs/cs2.md#companion) — Heartbeat, ban check, Steam account linking, MOTD, admin list

---

## Tutorials and Show and Tell

- [Creating a tournament end-to-end](https://github.com/orgs/Tournament-Suite/discussions/19) — From draft to bracket generation to live result submission
- [What a white-label esports portal looks like](https://github.com/orgs/Tournament-Suite/discussions/20) — Custom domain, branding, CSS, portal builder walkthrough
- [How player progression and Battle Pass works](https://github.com/orgs/Tournament-Suite/discussions/21) — XP missions, seasonal rewards, AI-generated challenges
- [P2P Cloud Gaming — Become a Host](https://github.com/orgs/Tournament-Suite/discussions/22) — Node enrollment, stream setup with Wolf/Moonlight, payout tiers

---

## Organizer Resources

- [Bracket formats supported](https://tournamentsuite.com) — Swiss, Round Robin, Single Elimination, Double Elimination, Gauntlet, FFA, Group Stage
- [White-label setup](https://tournamentsuite.com/contact) — Custom domain, branding, CSS overrides
- [LAN event tooling](https://github.com/orgs/Tournament-Suite/discussions/28) — On-site check-in, QR passes, hybrid event support
- [Anti-cheat overview](https://github.com/orgs/Tournament-Suite/discussions/29) — Demo analysis, desktop client integration, dispute resolution workflow
- [Developer code generator](https://api.tournamentsuite.com/api/v1/developer/generate-code) — POST with `{ method, path, language }` to auto-generate client snippets in TypeScript, Python, PHP, or cURL

---

## Community Discussions

- [Q&A](https://github.com/orgs/Tournament-Suite/discussions/categories/q-a) — Ask questions about the API, integrations, or platform features
- [Ideas](https://github.com/orgs/Tournament-Suite/discussions/categories/ideas) — Suggest new features or integrations
- [Show and Tell](https://github.com/orgs/Tournament-Suite/discussions/categories/show-and-tell) — Share your integrations and projects
- [Announcements](https://github.com/orgs/Tournament-Suite/discussions/categories/announcements) — API updates, new features, breaking changes

---

## Contributing

This list is maintained by the Tournament Suite team and community. To add a resource:

1. Open a [discussion in the Ideas category](https://github.com/orgs/Tournament-Suite/discussions/categories/ideas) describing the resource
2. Or submit a PR to [awesome-tournamentsuite](https://github.com/Tournament-Suite/awesome-tournamentsuite) with a one-line description and working URL

**Quality guidelines:** Only include resources with working URLs, meaningful content, and clear descriptions. Outdated or broken links will be removed.
