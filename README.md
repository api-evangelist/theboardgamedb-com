# The Board Game Database

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

The Board Game Database (BGDB) is an open, free, phone-first database of board games in seven languages, covering each game's player count, playing time, age, rules, awards, editions, designers, artists and publishers. It publishes a public read-only JSON API over HTTPS at api.theboardgamedb.com that needs no key to read (a free API token raises limits, paid Hobby, Starter, Pro and Enterprise plans add volume and commercial use), a Publisher API, an OpenAPI 3.1 description, llms.txt docs and an MCP server that gives AI assistants the same catalog.

**Areas:** Company · Board Games · Games · Tabletop · Open Data · JSON API · MCP · Catalog

## The Board Game Database on APIs.io

Everything profiled for The Board Game Database is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/theboardgamedb-com/](https://apis.io/providers/theboardgamedb-com/)** — or go straight to one of the APIs or properties below.

### APIs (22)

- [The Board Game Database Accounts API](https://apis.io/apis/theboardgamedb-com/theboardgamedb-com-accounts-api/) — Your plan, your API tokens, your tastes and the games suggested from them. Tokens are made and deleted on the website's account page.
- [The Board Game Database Artists API](https://apis.io/apis/theboardgamedb-com/theboardgamedb-com-artists-api/) — People who illustrate games.
- [The Board Game Database Awards API](https://apis.io/apis/theboardgamedb-com/theboardgamedb-com-awards-api/) — Awards, and the games each honoured, year by year: winners, nominees and other distinctions.
- [The Board Game Database Categories API](https://apis.io/apis/theboardgamedb-com/theboardgamedb-com-categories-api/) — What a game is about.
- [The Board Game Database Comments API](https://apis.io/apis/theboardgamedb-com/theboardgamedb-com-comments-api/) — What members write about a game.
- [The Board Game Database Corrections API](https://apis.io/apis/theboardgamedb-com/theboardgamedb-com-corrections-api/) — Members propose corrections to a game's facts; a moderator accepts or rejects them. Accepted corrections are listed in the game's history.
- [The Board Game Database Designers API](https://apis.io/apis/theboardgamedb-com/theboardgamedb-com-designers-api/) — People who design games.
- [The Board Game Database Enterprise API](https://apis.io/apis/theboardgamedb-com/theboardgamedb-com-enterprise-api/) — For the Enterprise plan, agreed by contract: products matched to games, similar games, popularity, critics' reviews as they come, and change alerts.
- [The Board Game Database Families API](https://apis.io/apis/theboardgamedb-com/theboardgamedb-com-families-api/) — Series and franchises a game belongs to.
- [The Board Game Database Games API](https://apis.io/apis/theboardgamedb-com/theboardgamedb-com-games-api/) — Look games up, list them, search them.
- [The Board Game Database Lists API](https://apis.io/apis/theboardgamedb-com/theboardgamedb-com-lists-api/) — Lists of games made by members. Every member has one "My Collection" (the games they own, id `<user id>:collection`), private until they make it public, and…
- [The Board Game Database Mechanics API](https://apis.io/apis/theboardgamedb-com/theboardgamedb-com-mechanics-api/) — How a game plays.
- [The Board Game Database Music API](https://apis.io/apis/theboardgamedb-com/theboardgamedb-com-music-api/) — Playlists to play games to, on Apple Music, Spotify and YouTube, rated by members. A playlist is listed once and linked to every game members added it to.
- [The Board Game Database Photos API](https://apis.io/apis/theboardgamedb-com/theboardgamedb-com-photos-api/) — Photos added by members.
- [The Board Game Database Plays API](https://apis.io/apis/theboardgamedb-com/theboardgamedb-com-plays-api/) — The plays a member logged on the website: who played, who won, where and how long. Only that member reads them.
- [The Board Game Database Publisher API](https://apis.io/apis/theboardgamedb-com/theboardgamedb-com-publisher-api-api/) — Publishers add their own games to the catalog and keep them right. Access is granted by a moderator after an application (`POST /publisher/applications`, or…
- [The Board Game Database Publishers API](https://apis.io/apis/theboardgamedb-com/theboardgamedb-com-publishers-api/) — Companies that publish games.
- [The Board Game Database Ratings and polls API](https://apis.io/apis/theboardgamedb-com/theboardgamedb-com-ratings-and-polls-api/) — Members rate games and vote on their complexity, age, player counts and language dependence, on the website. The results are fields of the game.
- [The Board Game Database Rules API](https://apis.io/apis/theboardgamedb-com/theboardgamedb-com-rules-api/) — Rulebooks uploaded by members, each tagged with its language, the editions of a game, and its rules in plain words per edition and language.
- [The Board Game Database Service API](https://apis.io/apis/theboardgamedb-com/theboardgamedb-com-service-api/) — Status and this document.
- [The Board Game Database Tutorials API](https://apis.io/apis/theboardgamedb-com/theboardgamedb-com-tutorials-api/) — How to play a game step by step, per edition and language, written by members.
- [The Board Game Database Videos API](https://apis.io/apis/theboardgamedb-com/theboardgamedb-com-videos-api/) — Videos about a game, on other sites.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Theboardgamedb Com Webhooks](https://apis.io/asyncapis/theboardgamedb-com/theboardgamedb-com-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [The Board Game Database Agentic Access](https://apis.io/agentic-access/theboardgamedb-com/theboardgamedb-com-agentic-access/)

#### JSON Schema (11)

The data models the API reads and writes.

- [Comment](https://apis.io/schemas/theboardgamedb-com/theboardgamedb-com-comment/)
- [Game](https://apis.io/schemas/theboardgamedb-com/theboardgamedb-com-game/)
- [GameRowDetails](https://apis.io/schemas/theboardgamedb-com/theboardgamedb-com-game-row-details/)
- [GameSummary](https://apis.io/schemas/theboardgamedb-com/theboardgamedb-com-game-summary/)
- [MyAnswers](https://apis.io/schemas/theboardgamedb-com/theboardgamedb-com-my-answers/)
- [Photo](https://apis.io/schemas/theboardgamedb-com/theboardgamedb-com-photo/)
- [PlayStats](https://apis.io/schemas/theboardgamedb-com/theboardgamedb-com-play-stats/)
- [PublisherApplication](https://apis.io/schemas/theboardgamedb-com/theboardgamedb-com-publisher-application/)
- [PublisherSubmission](https://apis.io/schemas/theboardgamedb-com/theboardgamedb-com-publisher-submission/)
- [RepresentedPublisher](https://apis.io/schemas/theboardgamedb-com/theboardgamedb-com-represented-publisher/)
- [Video](https://apis.io/schemas/theboardgamedb-com/theboardgamedb-com-video/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Theboardgamedb Com Context](https://apis.io/jsonld/theboardgamedb-com/theboardgamedb-com-context/)

#### Overlays (2)

OpenAPI overlays, including conversational phrasing for each operation.

- [The Board Game Database Openapi Overlay](https://apis.io/overlays/theboardgamedb-com/theboardgamedb-com-openapi-overlay/)
- [The Board Game Database Publisher Openapi Overlay](https://apis.io/overlays/theboardgamedb-com/theboardgamedb-com-publisher-openapi-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [The Board Game Database API Rules](https://apis.io/rules/theboardgamedb-com/theboardgamedb-com-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [The Board Game Database Authentication](https://apis.io/security/theboardgamedb-com/theboardgamedb-com-authentication/)
- [The Board Game Database Domain Security](https://apis.io/security/theboardgamedb-com/theboardgamedb-com-domain-security/)

#### OAuth scopes (1)

The permissions the API asks for.

- [The Board Game Database Scopes](https://apis.io/scopes/theboardgamedb-com/theboardgamedb-com-scopes/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [The Board Game Database Plans Pricing](https://apis.io/plans/theboardgamedb-com/theboardgamedb-com-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [The Board Game Database Rate Limits](https://apis.io/rate-limits/theboardgamedb-com/theboardgamedb-com-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://theboardgamedb.com/)
- [Documentation](https://docs.theboardgamedb.com/)
- [Getting started](https://docs.theboardgamedb.com/quickstart/)
- [API reference](https://docs.theboardgamedb.com/reference/)
- [Pricing](https://theboardgamedb.com/pricing)
- [Sign up](https://theboardgamedb.com/signup)
- [Support](https://theboardgamedb.com/faq)
- [Changelog](https://docs.theboardgamedb.com/changelog/)
- [Blog](https://theboardgamedb.com/blog)
- [Terms of service](https://theboardgamedb.com/terms)
- [Privacy policy](https://theboardgamedb.com/privacy)

## API Evangelist rating

**Kin Score 62.9** — strong · rubric 0.45.0 · scored 2026-12-30

| Facet | Score |
|---|---|
| Discoverability | 73.3 |
| Contract quality | 74.2 |
| Contract governance | 35.6 |
| Operational transparency | 50.0 |
| Developer ergonomics | 57.6 |
| Access clarity | 61.7 |

**Agent readiness 55.1** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | served (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | verified |
| Agent Skills | documented (partial credit) |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | partial |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |
| Oss Agent Tooling | na |
| Cli | na |
| Oss License Coverage | na |
| Usage API | yes |
| MCP Registry Listing | na |
| Model Metadata | na |
| Per Operation Cost Declared | na |
| Ratelimit Headers Declared | na |
| Billing Self Service API | na |

**Regulatory alignment 29.1** — Government & Public Sector

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/theboardgamedb-com/](https://apis.io/providers/theboardgamedb-com/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for The Board Game Database: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/theboardgamedb-com/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
