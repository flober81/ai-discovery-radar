# ai-discovery-radar

[English](README.md) · **Deutsch** · [Italiano](README.it.md)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22178282.svg)](https://doi.org/10.5281/zenodo.22178282)

**Methode:** Wie diese Zahlen gemessen, klassifiziert und geprüft werden, steht im [Technical Report v1.0](https://doi.org/10.5281/zenodo.22769680) (CC BY 4.0, englisch). Vor dem Zitieren einer Quote lesen.

> **Diese Kennung in Ihren Protokollen gefunden?** Sie können sich mit einer
> einzigen Zeile austragen — siehe [Austragung](#austragung). Kein Konto, kein
> Kontakt, keine Begründung nötig.
>
> <!-- LAST:START -->
> **Wie oft wir vorbeikommen:** rund **16.700 Quellen (Domains) pro Monat**: das Panel von 10.000 Quellen jeden Monat, dazu ein rotierender Block des ~30.000er-Rahmens, jede Block-Quelle höchstens einmal pro Quartal. Einmal im Monat werden 1.000 der Panel-Quellen zusätzlich nach den beobachteten Routen gefragt.
>
> Dazu kommen kleine Entdeckungsläufe auf beliebten Domains außerhalb des Rahmens — höchstens rund 2.000 am Tag — mit den Routen aus den Tabellen unten und der kurzen Liste unter „Nur von den Entdeckungsläufen abgefragt“. Ihre Ergebnisse werden nie veröffentlicht; die Austragung gilt genauso.
> <!-- LAST:END -->

Ein Radar der KI-Discovery-Dateien im öffentlichen Web: welche Routen es gibt
(`robots.txt`, `llms.txt`, `ai-catalog.json`, …), wie weit sie verbreitet sind
und ob sie sich überhaupt abrufen lassen. Jeder Ausschlag ist eine Messung,
keine Meinung.

## Das Radar

<!-- RADAR:START -->
_Lauf **panel-2026-12** · 8550 erreichbare Hosts (8550 registrierbare Domains) · Regelsatz 0.5.0_

| Route | Zweck | Herausgeber | n | Verbreitung | 95 % KI | Trend |
|:--|:--|:--|--:|--:|:--|:-:|
| `/robots.txt` | Welche Bereiche automatische Abrufer betreten dürfen | IETF | 7565 | 85,06 % | 84,2–85,8 | → |
| `/sitemap.xml` | Verzeichnis aller Adressen, die eine Website anbietet | sitemaps.org | 6822 | 54,22 % | 53,0–55,4 | → |
| `/llms.txt` | Inhaltsverzeichnis für Sprachmodelle | Answer.AI | 6787 | 15,63 % | 14,8–16,5 | ↗ |
| `/.well-known/security.txt` | Wohin man eine Sicherheitslücke meldet | IETF | 6699 | 9,00 % | 8,3–9,7 | ↗ |
| `/.well-known/oauth-authorization-server` | Wie die Stelle arbeitet, die Zugangsrechte vergibt | IETF | 6594 | 5,70 % | 5,2–6,3 | ↘ |
| `/.well-known/oauth-protected-resource` | Wo ein Client seine Zugangsberechtigung holt | IETF | 6602 | 5,32 % | 4,8–5,9 | ↘ |
| `/llms-full.txt` | Der gesamte Inhalt einer Website in einer einzigen Datei | Answer.AI | 6767 | 4,48 % | 4,0–5,0 | → |
| `/.well-known/ucp` | Welche Handelsfunktionen ein Händler Agenten anbietet | Universal Commerce Protocol (UCP Tech Council) | 6262 | 3,98 % | 3,5–4,5 | → |
| `/.well-known/gpc.json` | Ob die Seite dem Widerspruch gegen Datenweitergabe folgt | W3C Global Privacy Control | 6644 | 2,81 % | 2,4–3,2 | → |
| `/security.txt` | Wohin man eine Sicherheitslücke meldet, an der Wurzel | IETF | 6872 | 1,19 % | 1,0–1,5 | → |
| `/.well-known/traffic-advice` | Ob ein Zwischenspeicher Seiten vorab laden darf | Google (Private Prefetch Proxy) | 6590 | 0,99 % | 0,8–1,3 | → |
| `/rsl.xml` | Zu welchen Lizenzbedingungen Inhalte genutzt werden dürfen | RSL Collective | 6646 | 0,62 % | 0,5–0,8 | → |
| `/.well-known/tdmrep.json` | Ob Texte und Daten automatisch ausgewertet werden dürfen | W3C TDM Reservation Protocol CG | 6647 | 0,56 % | 0,4–0,8 | → |
| `/.well-known/openid-configuration` | Wo und wie man sich bei dieser Domain anmeldet | OpenID Foundation | 6596 | 0,41 % | 0,3–0,6 | → |
| `/.well-known/api-catalog` | Verzeichnis der Schnittstellen, die eine Domain anbietet | IETF | 6631 | 0,36 % | 0,2–0,5 | → |
| `/ai.txt` | Welche Inhalte für das Training von KI gesperrt sind | Spawning | 6777 | 0,24 % | 0,1–0,4 | → |
| `/.well-known/agent-skills/index.json` | Welche Agent Skills eine Domain anbietet, mit Version und Prüfsumme | Cloudflare (Agent Skills Discovery RFC) | 6251 | 0,22 % | 0,1–0,4 | → |
| `/.well-known/mcp/server-card.json` | Selbstbeschreibung des MCP-Servers einer Site für Clients | no registered publisher — singular variant of MCP SEP-2127, checked by Cloudflare's Agent Readiness Score | 6249 | 0,22 % | 0,1–0,4 | → |
| `/.well-known/ai-catalog.json` | Was eine Domain KI-Agenten an Inhalten und Diensten bietet | AI Catalog WG (Linux Foundation), Google, Microsoft | 6560 | 0,18 % | 0,1–0,3 | → |
| `/openapi.json` | Beschreibung einer Schnittstelle für fremde Programme | OpenAPI Initiative | 6666 | 0,14 % | 0,1–0,3 | → |
| `/.well-known/ai-plugin.json` | Anleitung, damit ein Chatbot einen Dienst bedienen kann | OpenAI | 6406 | 0,09 % | 0,0–0,2 | → |
| `/.well-known/mcp.json` | Welche Werkzeug-Server eine Domain für KI bereitstellt | Model Context Protocol | 6545 | 0,09 % | 0,0–0,2 | → |
| `/.well-known/agent-card.json` | Was ein Software-Agent kann und wie man ihn anspricht | A2A Project (Linux Foundation) | 6566 | 0,06 % | 0,0–0,2 | → |
| `/.well-known/ai.txt` | Dieselben KI-Nutzungsregeln im Sammelordner der Domain | Spawning | 6443 | 0,06 % | 0,0–0,2 | → |
| `/.well-known/did.json` | Nachweisbare Identität einer Domain ohne zentrale Stelle | W3C | 6536 | 0,05 % | 0,0–0,1 | → |
| `/.well-known/dnt-policy.txt` | Zusage, Besucher nicht über Seiten hinweg zu verfolgen | EFF | 6611 | 0,03 % | 0,0–0,1 | → |
| `/.well-known/host-meta` | Verweise auf die weiteren Auskunftsstellen einer Domain | IETF | 6612 | 0,03 % | 0,0–0,1 | → |
| `/.well-known/agent.json` | Fähigkeiten eines Agenten, unter dem alten Dateinamen | A2A Project (Linux Foundation) | 6556 | 0,02 % | 0,0–0,1 | → |
| `/.well-known/llms.txt` | Inhaltsverzeichnis für Sprachmodelle im Sammelordner | Answer.AI | 6403 | 0,02 % | 0,0–0,1 | → |
| `/.well-known/mcp-server` | Wo der Werkzeug-Server einer Domain zu erreichen ist | IETF (individual draft) | 6559 | 0,02 % | 0,0–0,1 | → |
| `/.well-known/webfinger` | Wer hinter einer Adresse an dieser Domain steckt | IETF | 6483 | 0,02 % | 0,0–0,1 | → |
| `/swagger.json` | Schnittstellen-Beschreibung unter dem alten Dateinamen | SmartBear (Swagger) | 6595 | 0,02 % | 0,0–0,1 | → |
| `/.well-known/openapi.json` | Schnittstellen-Beschreibung im Sammelordner der Domain | OpenAPI Initiative | 6527 | 0,00 % | 0,0–0,1 | → |
| `/.well-known/openid-federation` | Zu welchem Verbund eine Stelle nachweislich gehört | OpenID Foundation | 6598 | 0,00 % | 0,0–0,1 | → |
| `/.well-known/x402.json` | Preis und Bezahlweg für maschinelle Abrufe | Coinbase, Cloudflare | 6546 | 0,00 % | 0,0–0,1 | → |
| `/ai-plugin.json` | Dieselbe Anleitung für Chatbots, an der Wurzel | OpenAI | 6631 | 0,00 % | 0,0–0,1 | → |
| `/mcp.json` | Maschinenlesbare Liste der MCP-Endpunkte einer Site, an der Wurzel | Anthropic et al. (MCP) — root-path variant not specified | 6623 | 0,00 % | 0,0–0,1 | → |

Verbreitung ist der Anteil der Quellen, bei denen wir wirklich nachsehen
durften und die die Route ausgeliefert haben, mit 95-%-Wilson-Intervall.
Quellen, die uns abgewiesen haben (Bot-Wall), den Abruf per robots.txt
untersagen oder nicht erreichbar waren, werden gezählt und gesondert
ausgewiesen — aber eine Nicht-Antwort ist kein „Nein" und steht deshalb
nicht im Nenner.
**`n` ist die Anzahl der Hosts, auf denen diese Route tatsächlich geprobt
wurde — sie unterscheidet sich zwischen den Routen, daher hat jede Zeile
ihren eigenen Nenner und die Zeilen sind nicht direkt miteinander
vergleichbar.**
Die Pfeile beruhen auf dem gepaarten Vergleich mit **panel-2026-11** auf denselben Hosts: Ein Pfeil erscheint nur, wenn deutlich mehr Hosts die Datei neu ausliefern, als sie verloren haben, oder umgekehrt (exakter McNemar-Test, p < 0,01); `→` bedeutet, es gibt keinen solchen Unterschied. Diese Regel gilt ab diesem Lauf; bis November verlangte ein Pfeil, dass sich die Konfidenzintervalle nicht mehr überlappen, und Routen ohne gepaarten Vergleich folgen dieser älteren Regel.
Die Trendpfeile vergleichen das Panel von 10.000 Quellen mit dem Vormonat (dieselbe Liste). Der Quartals-Zusammenzug steht als Stand da; sein erster Vergleich ist der Zusammenzug vom Februar 2027.
Der Vorlauf wurde unter Regelsatz 0.4.0 veröffentlicht, dieser Lauf unter 0.5.0 — was sich geändert hat, steht in RULESET.md. Die Pfeile berührt das nicht: Der gepaarte Vergleich rechnet beide Monate auf denselben Hosts unter 0.5.0. Anteile und `n` gegen die Tabelle des Vormonats gelesen enthalten den Regelwechsel.
**Messänderungen ab diesem Lauf** (Errata E-37–E-40): Ein Serverzertifikat ohne Zwischenzertifikat zählt jetzt als TLS-Fehler, eine Verbindung, die der Server gleich nach dem Aufbau schließt, als „geschlossen“ — beide nicht mehr als erreichbar (zusammen bis etwa 0,5 % weniger erreichbare Hosts). Ein Host, der nur den Ordner `/.well-known/` sperrt, gilt nicht mehr als abweisend: Die Routen außerhalb dieses Ordners und die Startseite werden jetzt gemessen. Das betrifft acht Routen: `/llms.txt`, `/llms-full.txt`, `/ai.txt`, `/rsl.xml`, `/openapi.json`, `/swagger.json`, `/ai-plugin.json`, `/mcp.json`. Unter demselben Regelsatz liegt ihr `n` im Panel rund 180–240 Hosts über dem November, bei den übrigen Routen rund 60–85 darunter (weniger erreichbare Hosts). Gegen die Tabelle des Vormonats gelesen kommen mit Regelsatz 0.5.0 bei `/rsl.xml`, `/openapi.json`, `/swagger.json`, `/ai-plugin.json` und `/mcp.json` weitere 140–190 Hosts hinzu. Der TLS-Aufbau entspricht jetzt einem aktuellen Browser; einige Server, die nur an den strengeren Vorgaben unserer Laufzeit scheiterten, sind jetzt erreichbar. Die Anteile bewegen sich wenig; `n` ist bei diesen Routen nicht mit dem Vormonat vergleichbar. Die gepaarten Pfeile berührt das nicht.
Von den im ganzen Monatslauf `monat-2026-12-block-a` (Panel und Block) gefundenen `/llms.txt`-Dateien (n 1.785) tragen 30,8 % die Spuren eines Werkzeugs — einen selbstgenannten Erzeuger oder Formulierungen, die sie mit anderen Seiten teilen; die Erzeuger, die sich selbst nennen, sind Erweiterungen für Redaktionssysteme (größte: yoast seo 7,1 %, rank math seo 1,2 %, all in one seo 1,0 %). Die Verbreitungszahl oben zählt Dateien, und das bleibt richtig: eine per Werkzeug ausgerollte Datei ist vorhanden und wird gelesen. Diese Fußnote beantwortet die andere Frage — wie viel an der Zahl Entscheidung ist. Sie ist ein Indiz für diesen Lauf, keine veröffentlichte Quote.
Von den im ganzen Monatslauf `monat-2026-12-block-a` (Panel und Block) gefundenen `/llms-full.txt`-Dateien (n 527) tragen 70,8 % die Spuren eines Werkzeugs — einen selbstgenannten Erzeuger oder Formulierungen, die sie mit anderen Seiten teilen. Die Verbreitungszahl oben zählt Dateien, und das bleibt richtig: eine per Werkzeug ausgerollte Datei ist vorhanden und wird gelesen. Diese Fußnote beantwortet die andere Frage — wie viel an der Zahl Entscheidung ist. Sie ist ein Indiz für diesen Lauf, keine veröffentlichte Quote.

### Hinweise zu diesem Lauf

- **Cloudflare-Eintrag hält, llms.txt und security.txt legen leicht zu.** Den Cloudflare-Eintrag tragen 7,8 % der Panel-Hosts, deren robots.txt mit Inhalt antwortete (Status 200; 95-%-KI 7,2–8,4; November 7,9 %), und die meisten Websites, die ihn im November hatten, haben ihn noch (beide Schreibweisen unten). Auf denselben Websites in beiden Monaten stieg `/llms.txt` von 14,9 % auf 16,0 % (n 6.295) und `/.well-known/security.txt` von 8,7 % auf 9,1 % (n 6.509); beide OAuth-Routen fielen um etwa einen Prozentpunkt (letzter Punkt). Weder die Pfeile noch diese Anteile hängen an der Messänderung unter der Tabelle.
- Was der neue Eintrag verlangt: im Dezember steht die neue Form bei 6,2 % der Panel-Hosts, deren robots.txt mit Inhalt antwortete. 91 % dieser Einträge nennen nur KI-Trainings-Crawler (etwa GPTBot, ClaudeBot, CCBot, Google-Extended) und lassen KI-Suche und Abrufe im Auftrag von Nutzern unberührt. 9 % bitten zusätzlich KI-Agenten, die für Nutzer abrufen, draußen zu bleiben (ChatGPT-User, Claude-User, Perplexity-User), 1 % auch KI-Such-Crawler (OAI-SearchBot, PerplexityBot, Claude-SearchBot). Die robots.txt ist eine Bitte, keine technische Sperre; wir messen nur die robots.txt-Sicht, nicht was eine Firewall tut, und nicht, wer die Einstellung gewählt hat.
- Seit Oktober 2026 umfasst das Panel 10.000 Quellen (ein Drittel des Rahmens). Das bisherige Panel von 1.000 Quellen läuft bis Dezember 2026 als Teilmenge darin weiter und wird als eigene Reihe veröffentlicht (`data/panel1000-JJJJ-MM.*`); die beiden Reihen werden nie verkettet. Dies ist ihre letzte Ausgabe als eigene Reihe; ab Januar 2027 wird sie nur noch intern für den Jahresvergleich geführt.
- Von den Panel-Quellen, die im November den von Cloudflare verwalteten robots.txt-Block trugen, tragen die mit der Marker-Form noch in 94,48 % (95-%-KI 91,9–96,3) ihrer lesbaren Dateien einen Block; die mit der reinen Präambel-Form in 92,31 % (95-%-KI 85,6–96,1).
- Bei 0,74 % der gepaarten Quellen ließ sich die Datei im Dezember nicht lesen (im ganzen Panel 19,03 %), und 0,9 % dieser Quellen waren nicht erreichbar.
- Eine Gesamtquote geben wir nicht an: Sie würde verdecken, dass sich eine Schreibweise geändert hat, während die Einstellung blieb.
- Content-Signal-Zeilen in der robots.txt: 8,34 % der Panel-Hosts mit brauchbarer robots.txt (95-%-KI 7,7–9,0; n 6.459); 6,92 % in einem vom Anbieter verwalteten Block, 1,42 % (95-%-KI 1,2–1,7) außerhalb.
- Plattform-Voreinstellung, nicht viele einzelne Entscheidungen: 2,7 % der Panel-Hosts (n 8.550) sind Shops einer E-Commerce-Plattform (Shopify, erkannt an den Namen der Antwort-Kopfzeilen), die diese Dateien ab Werk ausliefert. Anteil der Funde, der von ihnen stammt, und die Verbreitung ohne sie: `/rsl.xml` 95 % der Funde, ohne sie 0,03 % · `/.well-known/ucp` 90 % der Funde, ohne sie 0,4 % · `/.well-known/gpc.json` 89 % der Funde, ohne sie 0,33 % · `/llms-full.txt` 72 % der Funde, ohne sie 1,3 % · `/.well-known/oauth-protected-resource` 64 % der Funde, ohne sie 1,99 % · `/.well-known/oauth-authorization-server` 60 % der Funde, ohne sie 2,39 % · `/llms.txt` 21 % der Funde, ohne sie 12,75 %.
- Liefert Markdown, wenn Markdown bevorzugt wird: 2,61 % der Organisationen (95-%-KI 2,2–3,0; n 6.637).
- Eine Markdown-Fassung vorab anzukündigen ist seltener (Anteil derselben Organisationen): `rel="describedby"` 0,3 %, `rel="alternate" type="text/markdown"` unter 0,1 % (eine Untergrenze — zählbar sind nur HTTP-Link-Kopfzeilen).
- Eine einzelne Anfrage kann nicht unterscheiden, ob ein Server aushandelt oder immer Markdown liefert.
- Weil unsere eine Anfrage an die Startseite Markdown bevorzugt, antworteten 2,6 % der Startseiten ohne HTML-Kopf; ihre Link-Relationen werden nicht gelesen.
- TDMRep unter Regelsatz 0.5.0: 0,56 % im Panel mit der Regel `via: file-unset` (seit 0.4.0), 0,56 % ohne sie (siehe Versionshistorie in RULESET.md).
- Unter 0,1 % der Panel-Hosts mit brauchbarer robots.txt erklären dort eine Lizenz (`License:`); ein Teil davon verweist auf `/rsl.xml`.
- Unter 0,1 % der Panel-Hosts mit brauchbarer robots.txt kündigen dort llms.txt unter einem anderen Pfad als der Wurzel an; die Datei gehört an die Wurzel, deshalb werden sie nicht gezählt.
- DNS: 0 % der 10.000 Panel-Quellen veröffentlichen einen spezifikationskonformen `_agent`-Eintrag; `_mcp`-Antworten, die weder Wildcard noch SPF sind (Obergrenze): unter 0,1 %.
- `/.well-known/ai-catalog.json`: im festen Panel von 1.000 Quellen 0 % im November und 0 % im Dezember (n 675 bzw. 651); im Panel von 10.000 Quellen 0,18 % (95-%-KI 0,1–0,3, n 6.560). Lighthouse prüft die Datei seit 2026.
- Dasselbe Panel, im November → im Dezember, nur Hosts, die in beiden Monaten beobachtet wurden (Anteil vorher → nachher): `/sitemap.xml` 54,1 % → 54,5 % (n 6.616) · `/.well-known/oauth-protected-resource` 6,4 % → 5,4 % (n 6.405) · `/.well-known/oauth-authorization-server` 6,8 % → 5,8 % (n 6.402) · `/llms.txt` 14,9 % → 16,0 % (n 6.295) · `/robots.txt` 85,4 % → 85,4 % (n 7.422) · `/.well-known/security.txt` 8,7 % → 9,1 % (n 6.509).
- Beide OAuth-Routen auf denselben Websites: `/.well-known/oauth-authorization-server` 6,8 % → 5,8 %, `/.well-known/oauth-protected-resource` 6,4 % → 5,4 %. Von den Panel-Dateien von `/.well-known/oauth-authorization-server` aus dem November, die im Dezember fehlen, haben 91 % dieselbe Form (dieselben vier Felder in derselben Reihenfolge, etwa 550 Bytes); im Dezember antworten 65 % dieser Hosts mit 404 und 23 % mit einer HTML-Seite, die übrigen waren nicht erreichbar oder wurden nicht gemessen. Bei `/.well-known/oauth-protected-resource` haben die Dateien andere Felder, die Anteile sind aber ähnlich (90 % eine Form, 64 % antworten mit 404). Das spricht für eine verbreitete Software oder einen Dienst, der die Datei nicht mehr ausliefert, nicht für einen Messfehler; welche, haben wir nicht bestimmt.
- Zwei Routen fragen die Entdeckungsläufe seit dem 11. bzw. 16. November 2026 ab (`/.well-known/agent-capabilities`, `/.well-known/agents.txt`); die veröffentlichte Liste unten wurde erst mit dieser Ausgabe nachgetragen.
- Alle Zählungen und Nenner hinter diesen Hinweisen stehen in [`data/panel-2026-12-notes.json`](data/panel-2026-12-notes.json).



## Unter Beobachtung (23)

**Bestätigt** — registriert (IANA) oder RFC, im Feld noch kaum zu sehen:

- `/.well-known/nostr.json` — Nostr Developer Community (NIP-05). Nachweis, dass ein öffentlicher Schlüssel zu einem Namen dieser Domain gehört
- `/.well-known/vacation-rental.json` — Vacation Rental Protocol (single registrant). Entdeckungsdokument für kryptographisch signierte Buchungsangebote
- `/.well-known/xregistry` — xRegistry Authors (CNCF Sandbox). Einstiegspunkt eines erweiterbaren Registrys für Schemata und Events
- `/.well-known/host-meta.json` — IETF. JSON-Zwilling der host-meta-Verweise
- `/.well-known/open-resource-discovery` — SAP SE (Open Resource Discovery). Ein Einstiegspunkt, der die Schnittstellen und Ereignisse eines Systems zur Entdeckung auflistet

**Im Entstehen** — Feldsignale oder Entwürfe, noch ohne Registrierung:

- `/.well-known/atproto-did` — AT Protocol (Bluesky). Löst ein Domain-Handle auf eine dezentrale Identität auf
- `/server-card.json` — no nameable publisher (circulating agent spec). Vorgeschlagene Selbstbeschreibungs-Karte für Agenten-Server
- `/product.xml` — no publisher — emerging commerce convention. Produktlisten, die Shops für maschinelle Leser verlinken
- `Signposting (Link header: describedby/cite-as/linkset)` — FAIR Signposting Profile (scholarly repository community). Maschinenlesbare Verweise wissenschaftlicher Seiten auf ihre Metadaten und Volltexte
- `/.well-known/jwt-vc-issuer` — IETF (OAuth WG, draft stage). Wo ein Prüfer die Schlüssel eines Ausstellers verifizierbarer Nachweise findet
- `/.well-known/ai` — IETF draft (AI Discovery Endpoint). Vorgeschlagene maschinenlesbare Fähigkeits-Beschreibung für KI-Agenten
- `_agent (DNS TXT record, no HTTP route)` — IETF draft (Agent Identity and Discovery, AID). DNS-Eintrag, der Agenten-Identitäts-Entdeckung vorschlägt
- `Content-Usage (robots.txt directive + HTTP header, no path)` — IETF AIPREF WG (draft-ietf-aipref-attach, WG-adopted, Standards Track). Direktive, die sagt, was KI mit den Inhalten tun darf
- `Schemamap (robots.txt directive; target URL free, conventionally /schema.txt)` — SCHEMA.TXT (specification on GitHub). Direktive, die Maschinen auf die Schema-Karte einer Site verweist
- `/.well-known/did-configuration.json` — Decentralized Identity Foundation (DIF). Nachweis, der eine Domain mit dezentralen Identitäten verknüpft
- `_apertoid (DNS TXT record, no HTTP route)` — ApertoID (single vendor). DNS-Eintrag eines entstehenden Offene-Identität-Vorschlags
- `_x402 (DNS-TXT) + /.well-known/x402` — Individual draft (W. Hawkins) for the Coinbase/Cloudflare x402. DNS- und Web-Entdeckung von x402-Zahlungs-Endpunkten
- `_agents / AIDISCA+AIINDEX (new DNS RR types)` — Verisign (individual draft). Vorgeschlagene DNS-Eintragstypen für Agenten-Entdeckung
- `Link rel=client-ranges (HTTP Link header)` — Individual draft (Google/Ericsson authors). Kopfzeile, die Clients auf deklarierte IP-Bereiche verweist
- `Agentmap (robots.txt directive; target URL free)` — AI Catalog Working Group (Linux Foundation) — Agentic Resource Discovery spec. Eine robots.txt-Zeile, die Maschinen zum KI-Ressourcenkatalog einer Site fuehrt
- `Archive-Embargo / Embargo-Allow (robots.txt directives, no path)` — Individual draft (M. Nottingham, M. Thomson — HTTP WG environment). robots.txt-Zeilen, die steuern, ab wann archivierte Kopien einer Site veroeffentlicht werden duerfen
- `/agents.md` — Shopify (platform default) and the AGENTS.md convention from code repositories. Wie eine Seite sich gegenüber KI-Agenten beschreibt. Ab dem Lauf Januar 2027 im Monatslauf abgefragt.
- `/.well-known/ard.json` — ARD specification v0.91 (ards-project) — successor path of /.well-known/ai-catalog.json. Inhalte und Dienste einer Domain für KI-Agenten (ARD)

_Beobachtete Routen werden im Monatslauf nicht abgefragt, außer ihr Eintrag nennt den Lauf, ab dem sie es werden. Unsere Entdeckungsläufe (siehe unten) und eine monatliche Feldprobe auf 1.000 Quellen des Panels fragen sie ab und zählen daraus nichts für diese Seite. Jeder Eintrag trägt im Lab sein Beförderungs-Kriterium._

### Nur von den Entdeckungsläufen abgefragt (29)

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
**Was wir abfragen.** Die Listen oben sind die vollständige Liste der Routen,
die wir abfragen: die gemessenen Routen in jedem Monatslauf; die beobachteten
Routen nur in der monatlichen Feldprobe auf 1.000 Quellen des Panels und in den
Entdeckungsläufen; die Routen unter „Nur von den Entdeckungsläufen abgefragt“
nur dort. Drei Ergänzungen: Ihre Startseite, einmal, um ihre
`<link rel>`-Bekanntgaben zu lesen (die Seite selbst wird verworfen); verweisen
Dateien Ihrer eigenen Domain auf eine weitere Datei dort — etwa ein Link in
Ihrer `robots.txt` —, rufen wir diese verwiesene Datei gegebenenfalls ab,
jede verwiesene Datei höchstens einmal je Lauf, unter denselben
`robots.txt`-Regeln; und je Domain drei DNS-Namenseinträge (`_agent`, `_mcp`,
`_index._agents`): reine Namensauflösung, die Ihren Webserver nie berührt.
Nichts davon wird als Inhalt veröffentlicht — nur Anzahlen und Anteile je
Route, und aus Feldprobe und Entdeckungsläufen gar nichts.

**Wie eine Route in die Tabelle kommt.** Sie braucht einen benennbaren
Herausgeber oder einen dokumentierten Konsumenten, der sie liest — nicht bloß
ein Format, das irgendwo herumgereicht wird. Der Herausgeber steht in der
Tabelle, damit jede Zeile für sich nachprüfbar ist. Der Zweck sagt, was die
Datei an einem Server tut — er beschreibt sie, er bewertet sie nicht.

## Wie gemessen wird

Die Messung respektiert die `robots.txt`, meldet sich ehrlich mit diesem
Repository als Absender und arbeitet langsam und sparsam. Gemessen werden
ausschließlich öffentliche, für Maschinen bestimmte Konfigurationsdateien —
keine Inhalte.

Die Zahlen oben stammen aus dem **Panel von 10.000 Quellen**: Seit Oktober 2026 wird ein
geschichtetes Panel von 10.000 Quellen — ein Drittel des Rahmens von 30.000 —
jeden Monat gemessen; das bisherige Panel von 1.000 Quellen läuft darin als
eigene Reihe weiter (siehe Hinweise unter der Tabelle). Die Trendpfeile
vergleichen das Panel mit dem Vormonat; die Regel steht unter der Tabelle. Jede
übrige Quelle des Rahmens wird in jedem Durchgang von drei Monaten einmal gemessen.

**Wofür das Panel steht.** Der Rahmen ist keine Zufallsstichprobe des Webs. Er
besteht aus fünf Schichten: 8.000 Quellen, die in Deutschland, Österreich und der
Schweiz genutzt werden, 3.000 aus Italien, 5.000 aus der weltweiten Spitze,
10.000 aus der weltweiten Breite und 4.000 aus dem Long Tail (wie sie gezogen
werden: [RULESET.md](RULESET.md)). Das Panel übernimmt jede Schicht im selben
Verhältnis, und die Schichten werden nicht gewichtet. Die Zahlen beschreiben
deshalb dieses Panel — nicht „das Web" und nicht „die Top-Sites". Bei einigen
Routen unterscheiden sich die Schichten um das Dreifache und mehr, vor allem weil
sich Plattform-Voreinstellungen im Long Tail häufen; der Hinweis zur
Plattform-Voreinstellung unter der Tabelle zeigt, wie viel einer Route von einer
einzigen Plattform stammt.

Der mit dem ersten Monatsbericht angekündigte **14-Monats-Rückblick**
zur Verbreitung von KI-Direktiven liegt vor:
[REVIEW-2025-2026.md](REVIEW-2025-2026.md) — acht Common-Crawl-Stände, Juni 2025
bis Juli 2026: Antwort-Kopfzeilen von **3,6 Millionen Seiten** (2,7 Millionen
Organisationen), dazu ein separater Scan von über **270.000 robots.txt-Dateien**.

## Datendateien pro Monat

Die Tabelle oben ist das **Panel**: 10.000 feste Quellen (ein Drittel des
Rahmens), jeden Monat gemessen. Veränderung zeigt nur Panel gegen Panel, und
nur innerhalb einer Reihe: Bis Dezember 2026 (diese Ausgabe ist die letzte) erscheint das bisherige Panel von
1.000 Quellen daneben als eigene Reihe — die einzige, die bis August 2026
zurückreicht —, und die beiden Reihen werden nie verkettet. Jeden Monat wird im
selben Lauf außerdem ein **Block** der größeren Stichprobe von 30.000 gemessen —
sie ist in drei Blöcke (a, b, c) geteilt, die durch das Quartal rotieren,
sodass jede Block-Quelle einmal pro Quartal an der Reihe ist. Der erste
volle Durchgang des Rahmens lief September–November 2026; mit Block **a** im Dezember 2026 beginnt der zweite. Der Zweck des Block-Laufs ist Abdeckung, nicht Trend.

Alle Reihen liegen in [`data/`](data/): `panel-JJJJ-MM.{json,csv}`,
`panel1000-JJJJ-MM.{json,csv}` und `monat-JJJJ-MM-block-x.{json,csv}`; nach dem letzten Monat jedes Durchlaufs zusätzlich `quartal-JJJJ-qN.{json,csv}`, der volle Rahmen mit jeder Quelle genau einmal (`parts` nennt die drei Läufe, aus denen er besteht). Ab Dezember 2026 zusätzlich `panel-JJJJ-MM-notes.json`: die Zählungen und Nenner hinter den Hinweisen unter der Tabelle, die nur Anteile nennen. Jede Datei sagt selbst, wann gemessen
wurde und ob sie vollständig ist (`measurement_window.status`); wie die
Stichprobe geteilt wird, steht in [RULESET.md](RULESET.md).

## Wer dahintersteht

Betrieben wird das Radar von **Berger+Team**, einem Freelancer-Kollektiv aus
Südtirol, neben der Arbeit an [btlabs Core](https://btlabs.dev/de). Die Messung
gibt es, weil diese Arbeit Zahlen braucht statt Annahmen: welche Discovery-Wege
tatsächlich genutzt werden und über welche nur geredet wird. Veröffentlicht wird,
was gemessen wurde — auch die Wege, die bei null herauskamen.

## Austragung

Keine Rückfragen, keine Begründung nötig. Ein Weg genügt:

1. E-Mail an **florian@berger.team** mit der Domain — dafür brauchen Sie
   kein GitHub-Konto, **oder**
2. ein Issue in diesem Repository mit der Domain, **oder**
3. eine `Disallow`-Regel für unsere Kennung `ai-discovery-radar` in Ihrer `robots.txt` — das wirkt
   ganz ohne Kontakt.

Ausgetragene Domains werden übersprungen, **bevor** überhaupt eine Anfrage
gestellt wird. Kontakt, Korrekturen und die vollständige Zusage:
[SECURITY.md](SECURITY.md).

## Stichproben-Attribution

Die Domain-Stichprobe wird aus der [Tranco-Liste](https://tranco-list.eu/)
gezogen (Forschungs-Ranking; unser eingefrorener Rahmen verweist auf eine
permanente Tranco-Listen-ID) sowie aus den
[Chrome-UX-Report-Toplisten](https://github.com/zakird/crux-top-lists)
(© Google, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
Tranco selbst bündelt mehrere Quellen, darunter die Majestic Million
(© Majestic, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)).

## Lizenz

Code: MIT — siehe [LICENSE](LICENSE). Daten (der Ordner `data/` und die Ergebnistabellen in dieser README): CC BY 4.0 — siehe [LICENSE-DATA](LICENSE-DATA). Zitieren bitte wie in [CITATION.cff](CITATION.cff).
