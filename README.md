# ai-discovery-radar

**English** · [Deutsch](README.de.md) · [Italiano](README.it.md)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22178282.svg)](https://doi.org/10.5281/zenodo.22178282)

**Method:** how these numbers are measured, classified and verified is documented in the [Technical Report v1.0](https://doi.org/10.5281/zenodo.22769680) (CC BY 4.0). Read it before citing a share.

> **Found this in your server logs?** You can opt out in one line — see
> [Opt out](#opt-out) below. No account, no contact, no reason required.
>
> <!-- LAST:START -->
> **How often we visit:** about **16,700 sources (domains) per month**: the 10,000-source panel every month, plus a rotating block of the ~30,000-source frame, each block source at most once per quarter. Once a month, 1,000 of the panel sources are also asked for the routes under observation.
>
> In addition, small discovery runs visit popular domains outside the frame — at most about 2,000 a day — with the routes in the tables below plus the short list under “Requested only by discovery runs”. Their results are never published; the same opt-out applies.
> <!-- LAST:END -->

A radar of the AI discovery files on the public web: which routes exist
(`robots.txt`, `llms.txt`, `ai-catalog.json`, …), how widely they are used, and
whether they can be fetched at all. Every blip is a measurement, not an opinion.

## The radar

<!-- RADAR:START -->
_Run **panel-2026-12** · 8550 reachable hosts (8550 registrable domains) · ruleset 0.5.0_

| Route | Purpose | Publisher | n | Adoption | 95% CI | Trend |
|:--|:--|:--|--:|--:|:--|:-:|
| `/robots.txt` | Which parts of a site automated clients may enter | IETF | 7565 | 85.06% | 84.2–85.8 | → |
| `/sitemap.xml` | An index of every address a website offers | sitemaps.org | 6822 | 54.22% | 53.0–55.4 | → |
| `/llms.txt` | A table of contents for language models | Answer.AI | 6787 | 15.63% | 14.8–16.5 | ↗ |
| `/.well-known/security.txt` | Where to report a security vulnerability | IETF | 6699 | 9.00% | 8.3–9.7 | ↗ |
| `/.well-known/oauth-authorization-server` | How the service that grants access rights works | IETF | 6594 | 5.70% | 5.2–6.3 | ↘ |
| `/.well-known/oauth-protected-resource` | Where a client obtains authorization for access | IETF | 6602 | 5.32% | 4.8–5.9 | ↘ |
| `/llms-full.txt` | A whole website's content in a single file | Answer.AI | 6767 | 4.48% | 4.0–5.0 | → |
| `/.well-known/ucp` | Which commerce capabilities a merchant offers agents | Universal Commerce Protocol (UCP Tech Council) | 6262 | 3.98% | 3.5–4.5 | → |
| `/.well-known/gpc.json` | Whether the site honors the data-sharing opt-out | W3C Global Privacy Control | 6644 | 2.81% | 2.4–3.2 | → |
| `/security.txt` | Where to report a vulnerability, at the site root | IETF | 6872 | 1.19% | 1.0–1.5 | → |
| `/.well-known/traffic-advice` | Whether a caching proxy may prefetch pages | Google (Private Prefetch Proxy) | 6590 | 0.99% | 0.8–1.3 | → |
| `/rsl.xml` | The license terms under which content may be used | RSL Collective | 6646 | 0.62% | 0.5–0.8 | → |
| `/.well-known/tdmrep.json` | Whether text and data may be mined automatically | W3C TDM Reservation Protocol CG | 6647 | 0.56% | 0.4–0.8 | → |
| `/.well-known/openid-configuration` | Where and how to sign in at this domain | OpenID Foundation | 6596 | 0.41% | 0.3–0.6 | → |
| `/.well-known/api-catalog` | An index of the interfaces a domain offers | IETF | 6631 | 0.36% | 0.2–0.5 | → |
| `/ai.txt` | Which content is withheld from AI training | Spawning | 6777 | 0.24% | 0.1–0.4 | → |
| `/.well-known/agent-skills/index.json` | Which agent skills a domain offers, with version and digest | Cloudflare (Agent Skills Discovery RFC) | 6251 | 0.22% | 0.1–0.4 | → |
| `/.well-known/mcp/server-card.json` | Self-description of a site's MCP server for clients | no registered publisher — singular variant of MCP SEP-2127, checked by Cloudflare's Agent Readiness Score | 6249 | 0.22% | 0.1–0.4 | → |
| `/.well-known/ai-catalog.json` | What content and services a domain offers AI agents | AI Catalog WG (Linux Foundation), Google, Microsoft | 6560 | 0.18% | 0.1–0.3 | → |
| `/openapi.json` | A description of an interface for other programs | OpenAPI Initiative | 6666 | 0.14% | 0.1–0.3 | → |
| `/.well-known/ai-plugin.json` | Instructions for a chatbot to operate a service | OpenAI | 6406 | 0.09% | 0.0–0.2 | → |
| `/.well-known/mcp.json` | Which tool servers a domain provides for AI | Model Context Protocol | 6545 | 0.09% | 0.0–0.2 | → |
| `/.well-known/agent-card.json` | What a software agent can do and how to address it | A2A Project (Linux Foundation) | 6566 | 0.06% | 0.0–0.2 | → |
| `/.well-known/ai.txt` | The same AI usage rules in the well-known folder | Spawning | 6443 | 0.06% | 0.0–0.2 | → |
| `/.well-known/did.json` | A domain's provable identity without a central party | W3C | 6536 | 0.05% | 0.0–0.1 | → |
| `/.well-known/dnt-policy.txt` | A pledge not to track visitors across sites | EFF | 6611 | 0.03% | 0.0–0.1 | → |
| `/.well-known/host-meta` | Pointers to a domain's other points of information | IETF | 6612 | 0.03% | 0.0–0.1 | → |
| `/.well-known/agent.json` | An agent's capabilities, under the older file name | A2A Project (Linux Foundation) | 6556 | 0.02% | 0.0–0.1 | → |
| `/.well-known/llms.txt` | A table of contents for language models, in well-known | Answer.AI | 6403 | 0.02% | 0.0–0.1 | → |
| `/.well-known/mcp-server` | Where to reach a domain's tool server | IETF (individual draft) | 6559 | 0.02% | 0.0–0.1 | → |
| `/.well-known/webfinger` | Who is behind an address at this domain | IETF | 6483 | 0.02% | 0.0–0.1 | → |
| `/swagger.json` | An interface description under the older file name | SmartBear (Swagger) | 6595 | 0.02% | 0.0–0.1 | → |
| `/.well-known/openapi.json` | An interface description in the well-known folder | OpenAPI Initiative | 6527 | 0.00% | 0.0–0.1 | → |
| `/.well-known/openid-federation` | Which federation a party provably belongs to | OpenID Foundation | 6598 | 0.00% | 0.0–0.1 | → |
| `/.well-known/x402.json` | The price and payment route for machine requests | Coinbase, Cloudflare | 6546 | 0.00% | 0.0–0.1 | → |
| `/ai-plugin.json` | The same chatbot instructions, at the site root | OpenAI | 6631 | 0.00% | 0.0–0.1 | → |
| `/mcp.json` | A machine-readable list of a site's MCP endpoints, at the root | Anthropic et al. (MCP) — root-path variant not specified | 6623 | 0.00% | 0.0–0.1 | → |

Adoption is the share of sources we were actually allowed to inspect that
served the route, with a 95% Wilson interval. Sources that turned us away
(bot wall), forbade the fetch via robots.txt, or could not be reached are
counted and reported separately — but a non-answer is not a "no", so they
are not part of the denominator.
**`n` is the number of hosts on which this route was actually probed. It
differs between routes, so each row has its own denominator and the rows
are not directly comparable with one another.**
Arrows use the paired comparison with **panel-2026-11** on the same hosts: an arrow appears only where clearly more hosts gained the file than lost it, or the reverse (exact McNemar test, p < 0.01); `→` means no such difference. This rule is new from this run; until November an arrow required that the confidence intervals no longer overlap, and routes without a paired comparison keep that older rule.
Trend arrows compare the 10,000-source panel with the previous month (same list). The quarterly roll-up is shown as a level; its first comparison is the February 2027 roll-up.
The previous run was published under ruleset 0.4.0, this one under 0.5.0 — see RULESET.md for what changed. The arrows are not affected: the paired comparison computes both months on the same hosts under 0.5.0. Shares and `n` read against last month's table do include the change of rules.
**Measurement changes from this run** (errata E-37–E-40): a server certificate without its intermediate certificate now counts as a TLS error, and a connection the server closes right after it is opened as "closed" — both no longer as reachable (together up to about 0.5% fewer reachable hosts). A host that blocks only the `/.well-known/` folder is no longer treated as turning us away: the routes outside that folder and the home page are now measured. This concerns eight routes: `/llms.txt`, `/llms-full.txt`, `/ai.txt`, `/rsl.xml`, `/openapi.json`, `/swagger.json`, `/ai-plugin.json`, `/mcp.json`. Under the same ruleset their panel `n` is about 180–240 hosts higher than in November, while on the other routes it is about 60–85 lower (fewer reachable hosts). Read against the table of the previous month, ruleset 0.5.0 adds another 140–190 hosts on `/rsl.xml`, `/openapi.json`, `/swagger.json`, `/ai-plugin.json` and `/mcp.json`. The TLS handshake now matches a current browser, so a few servers that only failed under the stricter defaults of our runtime are now reachable. Adoption shares move little; `n` is not comparable with the previous month for these routes. The paired arrows are not affected.
Of the `/llms.txt` files found in the whole monthly run `monat-2026-12-block-a` (panel and block; n 1,785), 30.8% carry the marks of a generator — a self-declared producer or wording shared with other sites; the producers that name themselves are content-management plugins (largest: yoast seo 7.1%, rank math seo 1.2%, all in one seo 1.0%). The adoption figure above counts files, and that stays right: a file rolled out by a plugin exists and is read. This footnote answers the other question — how much of the number is a decision. It is an indication for this run, not a published rate.
Of the `/llms-full.txt` files found in the whole monthly run `monat-2026-12-block-a` (panel and block; n 527), 70.8% carry the marks of a generator — a self-declared producer or wording shared with other sites. The adoption figure above counts files, and that stays right: a file rolled out by a plugin exists and is read. This footnote answers the other question — how much of the number is a decision. It is an indication for this run, not a published rate.

### Notes on this run

- **Cloudflare's entry holds; llms.txt and security.txt edge up.** Cloudflare's entry is in 7.8% of the panel hosts whose robots.txt answered with content (status 200; 95% CI 7.2–8.4; November 7.9%), and most sites that had it in November still do (both notations below). On the same sites in both months, `/llms.txt` rose from 14.9% to 16.0% (n 6,295) and `/.well-known/security.txt` from 8.7% to 9.1% (n 6,509); both OAuth routes fell by about one percentage point (last point). Neither the arrows nor these shares depend on the measurement change described under the table.
- What the new entry asks: in December the new form is in 6.2% of the panel hosts whose robots.txt answered with content. 91% of these entries name AI training crawlers only (for example GPTBot, ClaudeBot, CCBot, Google-Extended), which leaves AI search and requests made on a user's behalf untouched. 9% also ask AI agents acting for users to stay away (ChatGPT-User, Claude-User, Perplexity-User), 1% also AI search crawlers (OAI-SearchBot, PerplexityBot, Claude-SearchBot). robots.txt is a request, not a technical block; we measure only the robots.txt view, not what a firewall does, and not who chose the setting.
- From October 2026 the panel has 10,000 sources (a third of the frame). The earlier 1,000-source panel continues inside it as a subset until December 2026 and is published as its own series (`data/panel1000-YYYY-MM.*`); the two series are never chained. This is its last edition as a separate series; from January 2027 it is kept internally for the year-on-year comparison only.
- Of the panel sources that carried Cloudflare's managed robots.txt block in November, those using the marker form still carry a block in 94.48% (95% CI 91.9–96.3) of their readable files; those using the preamble-only form in 92.31% (95% CI 85.6–96.1).
- For 0.74% of the paired sources the file could not be read in December (against 19.03% across the panel), and 0.9% of these sources were unreachable.
- We give no combined rate: it would hide that one notation changed while the setting stayed.
- Content-Signal lines in robots.txt: 8.34% of panel hosts with a usable robots.txt (95% CI 7.7–9.0; n 6,459); 6.92% sit inside a provider-managed block, 1.42% (95% CI 1.2–1.7) outside it.
- Platform default, not many separate decisions: 2.7% of panel hosts (n 8,550) are shops of one e-commerce platform (Shopify, recognised by response header names) that ships these files by default. Share of the finds that come from them, and the adoption without them: `/rsl.xml` 95% of finds, without them 0.03% · `/.well-known/ucp` 90% of finds, without them 0.4% · `/.well-known/gpc.json` 89% of finds, without them 0.33% · `/llms-full.txt` 72% of finds, without them 1.3% · `/.well-known/oauth-protected-resource` 64% of finds, without them 1.99% · `/.well-known/oauth-authorization-server` 60% of finds, without them 2.39% · `/llms.txt` 21% of finds, without them 12.75%.
- Delivers Markdown when Markdown is preferred: 2.61% of organisations (95% CI 2.2–3.0; n 6,637).
- Announcing a Markdown version beforehand is rarer (share of the same organisations): `rel="describedby"` 0.3%, `rel="alternate" type="text/markdown"` less than 0.1% (a lower bound — only HTTP Link headers are countable).
- A single request cannot tell whether a server negotiates or always serves Markdown.
- Because our one home-page request prefers Markdown, 2.6% of home pages answered without an HTML head; their link relations are not read.
- TDMRep under ruleset 0.5.0: 0.56% of the panel counting the `via: file-unset` rule introduced in 0.4.0, 0.56% without it (see the version history in RULESET.md).
- Less than 0.1% of the panel hosts with a usable robots.txt declare a licence there (`License:`); some of them point to `/rsl.xml`.
- Less than 0.1% of the panel hosts with a usable robots.txt announce llms.txt there under a path other than the root; the file belongs at the root, so they are not counted.
- DNS: 0% of the 10,000 panel sources publish a specification-conformant `_agent` record; `_mcp` answers that are neither a wildcard nor SPF (an upper bound): less than 0.1%.
- `/.well-known/ai-catalog.json`: in the fixed 1,000-source panel 0% in November and 0% in December (n 675 and 651); in the 10,000-source panel 0.18% (95% CI 0.1–0.3, n 6,560). Lighthouse has checked the file since 2026.
- Same panel, in November → in December, only hosts observed in both months (share before → after): `/sitemap.xml` 54.1% → 54.5% (n 6,616) · `/.well-known/oauth-protected-resource` 6.4% → 5.4% (n 6,405) · `/.well-known/oauth-authorization-server` 6.8% → 5.8% (n 6,402) · `/llms.txt` 14.9% → 16.0% (n 6,295) · `/robots.txt` 85.4% → 85.4% (n 7,422) · `/.well-known/security.txt` 8.7% → 9.1% (n 6,509).
- Both OAuth routes, on the same sites: `/.well-known/oauth-authorization-server` 6.8% → 5.8%, `/.well-known/oauth-protected-resource` 6.4% → 5.4%. Of the November panel files of `/.well-known/oauth-authorization-server` that are missing in December, 91% share one format (the same four fields in the same order, about 550 bytes); in December 65% of these hosts answer 404 and 23% with an HTML page, the rest were not reachable or not measured. For `/.well-known/oauth-protected-resource` the files have other fields, but the shares are similar (90% one format, 64% answering 404). This points to one widely used software or service that stopped serving the file, not to a measurement artefact; which one, we have not determined.
- Two routes have been requested by the discovery runs since 11 and 16 November 2026 (`/.well-known/agent-capabilities`, `/.well-known/agents.txt`); the published list below was only updated with this edition.
- All counts and denominators behind these notes are in [`data/panel-2026-12-notes.json`](data/panel-2026-12-notes.json).



## Under observation (23)

**Confirmed** — registered (IANA) or RFC, barely seen in the field yet:

- `/.well-known/nostr.json` — Nostr Developer Community (NIP-05). Proof that a public key belongs to a name at this domain
- `/.well-known/vacation-rental.json` — Vacation Rental Protocol (single registrant). Discovery document for cryptographically signed stay offers
- `/.well-known/xregistry` — xRegistry Authors (CNCF Sandbox). Entry point of an extensible registry for schemas and events
- `/.well-known/host-meta.json` — IETF. JSON twin of the host-meta pointers
- `/.well-known/open-resource-discovery` — SAP SE (Open Resource Discovery). An entry point listing the APIs and events a system exposes for discovery

**Emerging** — field signals or drafts, no registration yet:

- `/.well-known/atproto-did` — AT Protocol (Bluesky). Resolves a domain handle to a decentralized identity
- `/server-card.json` — no nameable publisher (circulating agent spec). A proposed self-description card for agent-facing servers
- `/product.xml` — no publisher — emerging commerce convention. Product listings that shops link for machine readers
- `Signposting (Link header: describedby/cite-as/linkset)` — FAIR Signposting Profile (scholarly repository community). Machine-readable pointers from scholarly pages to their metadata and full texts
- `/.well-known/jwt-vc-issuer` — IETF (OAuth WG, draft stage). Where a verifier finds an issuer's keys for verifiable credentials
- `/.well-known/ai` — IETF draft (AI Discovery Endpoint). A proposed machine-readable capability description for AI agents
- `_agent (DNS TXT record, no HTTP route)` — IETF draft (Agent Identity and Discovery, AID). A DNS record proposing agent identity discovery
- `Content-Usage (robots.txt directive + HTTP header, no path)` — IETF AIPREF WG (draft-ietf-aipref-attach, WG-adopted, Standards Track). A directive stating what AI may do with the content
- `Schemamap (robots.txt directive; target URL free, conventionally /schema.txt)` — SCHEMA.TXT (specification on GitHub). A directive pointing machines to a site's schema map
- `/.well-known/did-configuration.json` — Decentralized Identity Foundation (DIF). Proof linking a domain to decentralized identifiers
- `_apertoid (DNS TXT record, no HTTP route)` — ApertoID (single vendor). A DNS record for an emerging open-identity proposal
- `_x402 (DNS-TXT) + /.well-known/x402` — Individual draft (W. Hawkins) for the Coinbase/Cloudflare x402. DNS and web discovery of x402 payment endpoints
- `_agents / AIDISCA+AIINDEX (new DNS RR types)` — Verisign (individual draft). Proposed DNS record types for agent discovery
- `Link rel=client-ranges (HTTP Link header)` — Individual draft (Google/Ericsson authors). A header pointing clients to declared IP ranges
- `Agentmap (robots.txt directive; target URL free)` — AI Catalog Working Group (Linux Foundation) — Agentic Resource Discovery spec. A robots.txt line pointing machines to a site's AI resource catalog
- `Archive-Embargo / Embargo-Allow (robots.txt directives, no path)` — Individual draft (M. Nottingham, M. Thomson — HTTP WG environment). robots.txt lines controlling when archived copies of a site may be published
- `/agents.md` — Shopify (platform default) and the AGENTS.md convention from code repositories. How a site describes itself to AI agents. Requested in the monthly run from the January 2027 run on.
- `/.well-known/ard.json` — ARD specification v0.91 (ards-project) — successor path of /.well-known/ai-catalog.json. Content and services a domain offers AI agents (ARD)

_Observed routes are not requested in the monthly run, unless their entry names the run from which they are. Our discovery runs (see below) and a monthly field probe on 1,000 of the panel sources request them, and count nothing from them for this page. Each entry names its promotion criterion in the lab._

### Requested only by discovery runs (29)

- `/.well-known/api-catalog.json`
- `/.well-known/http-message-signatures-directory`
- `/.well-known/signature-agent-card`
- `/.well-known/sail`
- `/.well-known/agent-trust`
- `/.well-known/agent-trust-keys`
- `/.well-known/aicp`
- `/.well-known/ahp.json`
- `/.well-known/ahp/reputation`
- `/.well-known/botcentral.txt`
- `/.well-known/llm-context`
- `/.well-known/acp.json`
- `/.well-known/terms.txt`
- `/.well-known/ai.json`
- `/llms-small.txt`
- `/llms-ctx.txt`
- `/llms-ctx-full.txt`
- `/trust.txt`
- `/.well-known/trust.txt`
- `/.well-known/agent`
- `/.well-known/ucap`
- `/.well-known/ucap-access`
- `/.well-known/ucap-delegation`
- `/.well-known/aauth-access.json`
- `/.well-known/aauth-resource.json`
- `/.well-known/idmandat.json`
- `/.well-known/agents.json`
- `/.well-known/agent-capabilities`
- `/.well-known/agents.txt`
<!-- RADAR:END -->
**What we request.** The lists above are the complete list of routes we
request: the measured routes in every monthly run; the routes under
observation only in the monthly field probe on 1,000 panel sources and in the
discovery runs; the routes under “Requested only by discovery runs” only in
those. Three additions: your home page, once, to read its `<link rel>`
announcements (the page itself is discarded); when files on your own domain
point to another file there — a link in your `robots.txt`, say — we may fetch
that referenced file, one request per referenced file and run, under
the same `robots.txt` rules; and three DNS records per domain (`_agent`, `_mcp`,
`_index._agents`): plain name-service lookups that never touch your web server.
Nothing we fetch is published as content — only counts and shares per route,
and nothing at all from the field probe or the discovery runs.

**How a route gets into the table.** It needs a nameable publisher or a
documented consumer that reads it — not merely a format being passed around
somewhere. The publisher is in the table so that every row can be checked on
its own. The purpose says what the file does on a server; it describes the
file, it does not judge it.

## How we measure

The measurement obeys your `robots.txt`, identifies itself honestly with this
repository as the sender, and works slowly and sparingly. Only public
configuration files meant for machines are fetched — no page content.

The figures above come from the **10,000-source panel**: since October 2026 a
stratified panel of 10,000 sources — a third of the 30,000-source frame — is
measured every month; the earlier 1,000-source panel continues inside it as its
own series (see the notes below the table). Trend arrows compare the panel with
the previous month; the rule is stated below the table. Every other source of
the frame is measured once in each three-month pass through it.

**What the panel stands for.** The frame is not a random sample of the web. It
is built from five strata: 8,000 sources used in Germany, Austria and
Switzerland, 3,000 used in Italy, 5,000 from the global top, 10,000 from the
global breadth and 4,000 from the long tail (how they are drawn:
[RULESET.md](RULESET.md)). The panel takes every stratum in the same proportion,
and the strata are not weighted. The figures therefore describe this panel —
not "the web" and not "the top sites". For some routes the strata differ by a
factor of three and more, mostly because platform defaults concentrate in the
long tail; the note on platform defaults below the table shows how much of a
route comes from one platform.

The **14-month
review** of AI directive adoption announced for the first monthly report is
published: [REVIEW-2025-2026.md](REVIEW-2025-2026.md) — eight Common Crawl
snapshots, June 2025 to July 2026: response headers of **3.6 million pages**
(2.7 million organisations), plus a separate scan of more than **270,000
robots.txt files**.

## Data files per month

The table above is the **panel**: 10,000 fixed sources (a third of the
frame), measured every month. Only panel against panel can show change, and
only within one series: until December 2026 (this edition is the last) the earlier 1,000-source panel is
published alongside as its own series — the only one that reaches back to
August 2026 — and the two series are never chained. Every month one **block**
of the wider 30,000-source frame is measured in the same run — the frame is
split into three blocks (a, b, c) that rotate through the quarter, so each
block source is visited once per quarter. The first full pass of the frame ran September–November 2026; with block **a** in December 2026 the second pass begins. The
block run's purpose is coverage, not trend.

All series are published in [`data/`](data/): `panel-YYYY-MM.{json,csv}`,
`panel1000-YYYY-MM.{json,csv}` and `monat-YYYY-MM-block-x.{json,csv}`; after the last month of each pass also `quartal-YYYY-qN.{json,csv}`, the full frame with every source counted once (its `parts` name the three runs it is built from). From December 2026 also `panel-YYYY-MM-notes.json`: the counts and denominators behind the notes under the table, which give shares only. Each file states when it was
measured and whether it is complete (`measurement_window.status`); how
the frame is split is defined in [RULESET.md](RULESET.md).

## Who runs this

The radar is operated by **Berger+Team**, a freelancer collective in South
Tyrol, Italy, alongside its work on [btlabs Core](https://btlabs.dev/en). The
measurement exists because that work needs numbers instead of assumptions:
which discovery routes are actually in use, and which are merely being
discussed. What is published here is what was measured — including the routes
that came back at zero.

## Opt out

No questions asked, no reason needed. Any one of these is enough:

1. Email **florian@berger.team** with the domain — you do not need a
   GitHub account for this, **or**
2. open an issue in this repository with the domain, **or**
3. put a `Disallow` rule for our token `ai-discovery-radar` in your `robots.txt` — this
   works without contacting us at all.

Excluded domains are skipped **before** any request is made. Contact,
corrections and the full policy: [SECURITY.md](SECURITY.md).

## Sample attribution

The domain sample is drawn from the [Tranco list](https://tranco-list.eu/)
(research ranking; our frozen frame references a permanent Tranco list ID) and
the [Chrome UX Report top lists](https://github.com/zakird/crux-top-lists)
(© Google, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
Tranco itself aggregates several providers, including the Majestic Million
(© Majestic, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)).

## License

Code: MIT — see [LICENSE](LICENSE). Data (the `data/` directory and the result tables in this README): CC BY 4.0 — see [LICENSE-DATA](LICENSE-DATA). Please cite as in [CITATION.cff](CITATION.cff).
