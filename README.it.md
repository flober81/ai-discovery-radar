# ai-discovery-radar

[English](README.md) · [Deutsch](README.de.md) · **Italiano**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22178282.svg)](https://doi.org/10.5281/zenodo.22178282)

**Metodo:** come questi numeri vengono misurati, classificati e verificati è documentato nel [Technical Report v1.0](https://doi.org/10.5281/zenodo.22769680) (CC BY 4.0, in inglese). Da leggere prima di citare una quota.

> **Trovato questo identificativo nei log del vostro server?** Potete escludervi
> con una sola riga — vedi [Come escludersi](#come-escludersi). Nessun account,
> nessun contatto, nessuna motivazione richiesta.
>
> <!-- LAST:START -->
> **Quanto spesso passiamo:** circa **16.700 fonti (domini) al mese**: il panel di 10.000 fonti ogni mese, più un blocco a rotazione del quadro di ~30.000 fonti, ogni fonte di blocco al massimo una volta a trimestre. Una volta al mese, a 1.000 fonti del panel vengono richieste anche le route sotto osservazione.
>
> In più, piccole rilevazioni esplorative visitano domini popolari al di fuori del quadro — al massimo circa 2.000 al giorno — con le route delle tabelle qui sotto più il breve elenco «Richieste solo dalle rilevazioni esplorative». I loro risultati non vengono mai pubblicati; vale la stessa esclusione.
> <!-- LAST:END -->

Un radar dei file di AI discovery sul web pubblico: quali route esistono
(`robots.txt`, `llms.txt`, `ai-catalog.json`, …), quanto sono diffuse e se sono
davvero scaricabili. Ogni segnale è una misurazione, non un'opinione.

## Il radar

<!-- RADAR:START -->
_Misurazione **panel-2026-12** · 8550 host raggiungibili (8550 domini registrabili) · regole 0.5.0_

| Route | Scopo | Editore | n | Diffusione | IC 95 % | Tendenza |
|:--|:--|:--|--:|--:|:--|:-:|
| `/robots.txt` | Quali aree di un sito i crawler possono visitare | IETF | 7565 | 85,06 % | 84,2–85,8 | → |
| `/sitemap.xml` | L'elenco di tutti gli indirizzi che un sito offre | sitemaps.org | 6822 | 54,22 % | 53,0–55,4 | → |
| `/llms.txt` | Un indice dei contenuti per i modelli linguistici | Answer.AI | 6787 | 15,63 % | 14,8–16,5 | ↗ |
| `/.well-known/security.txt` | Dove segnalare una vulnerabilità di sicurezza | IETF | 6699 | 9,00 % | 8,3–9,7 | ↗ |
| `/.well-known/oauth-authorization-server` | Come funziona il servizio che concede l'accesso | IETF | 6594 | 5,70 % | 5,2–6,3 | ↘ |
| `/.well-known/oauth-protected-resource` | Dove un client ottiene l'autorizzazione all'accesso | IETF | 6602 | 5,32 % | 4,8–5,9 | ↘ |
| `/llms-full.txt` | L'intero contenuto di un sito in un unico file | Answer.AI | 6767 | 4,48 % | 4,0–5,0 | → |
| `/.well-known/ucp` | Quali funzioni di commercio un venditore offre agli agenti | Universal Commerce Protocol (UCP Tech Council) | 6262 | 3,98 % | 3,5–4,5 | → |
| `/.well-known/gpc.json` | Se il sito rispetta l'opt-out sulla condivisione dei dati | W3C Global Privacy Control | 6644 | 2,81 % | 2,4–3,2 | → |
| `/security.txt` | Dove segnalare una vulnerabilità, alla radice del sito | IETF | 6872 | 1,19 % | 1,0–1,5 | → |
| `/.well-known/traffic-advice` | Se un proxy di cache può precaricare le pagine | Google (Private Prefetch Proxy) | 6590 | 0,99 % | 0,8–1,3 | → |
| `/rsl.xml` | A quali condizioni di licenza si possono usare i contenuti | RSL Collective | 6646 | 0,62 % | 0,5–0,8 | → |
| `/.well-known/tdmrep.json` | Se testi e dati possono essere estratti automaticamente | W3C TDM Reservation Protocol CG | 6647 | 0,56 % | 0,4–0,8 | → |
| `/.well-known/openid-configuration` | Dove e come si accede a questo dominio | OpenID Foundation | 6596 | 0,41 % | 0,3–0,6 | → |
| `/.well-known/api-catalog` | L'elenco delle interfacce offerte da un dominio | IETF | 6631 | 0,36 % | 0,2–0,5 | → |
| `/ai.txt` | Quali contenuti sono esclusi dall'addestramento di AI | Spawning | 6777 | 0,24 % | 0,1–0,4 | → |
| `/.well-known/agent-skills/index.json` | Quali agent skill offre un dominio, con versione e checksum | Cloudflare (Agent Skills Discovery RFC) | 6251 | 0,22 % | 0,1–0,4 | → |
| `/.well-known/mcp/server-card.json` | Autodescrizione del server MCP di un sito per i client | no registered publisher — singular variant of MCP SEP-2127, checked by Cloudflare's Agent Readiness Score | 6249 | 0,22 % | 0,1–0,4 | → |
| `/.well-known/ai-catalog.json` | Quali contenuti e servizi un dominio offre agli agenti AI | AI Catalog WG (Linux Foundation), Google, Microsoft | 6560 | 0,18 % | 0,1–0,3 | → |
| `/openapi.json` | La descrizione di un'interfaccia per altri programmi | OpenAPI Initiative | 6666 | 0,14 % | 0,1–0,3 | → |
| `/.well-known/ai-plugin.json` | Istruzioni perché un chatbot possa usare un servizio | OpenAI | 6406 | 0,09 % | 0,0–0,2 | → |
| `/.well-known/mcp.json` | Quali tool server un dominio mette a disposizione per AI | Model Context Protocol | 6545 | 0,09 % | 0,0–0,2 | → |
| `/.well-known/agent-card.json` | Cosa sa fare un agente software e come interpellarlo | A2A Project (Linux Foundation) | 6566 | 0,06 % | 0,0–0,2 | → |
| `/.well-known/ai.txt` | Le stesse regole d'uso per AI nella cartella well-known | Spawning | 6443 | 0,06 % | 0,0–0,2 | → |
| `/.well-known/did.json` | L'identità verificabile di un dominio senza enti centrali | W3C | 6536 | 0,05 % | 0,0–0,1 | → |
| `/.well-known/dnt-policy.txt` | La promessa di non tracciare i visitatori tra i siti | EFF | 6611 | 0,03 % | 0,0–0,1 | → |
| `/.well-known/host-meta` | I rimandi agli altri punti informativi di un dominio | IETF | 6612 | 0,03 % | 0,0–0,1 | → |
| `/.well-known/agent.json` | Le capacità di un agente, col vecchio nome di file | A2A Project (Linux Foundation) | 6556 | 0,02 % | 0,0–0,1 | → |
| `/.well-known/llms.txt` | Un indice per i modelli linguistici, in well-known | Answer.AI | 6403 | 0,02 % | 0,0–0,1 | → |
| `/.well-known/mcp-server` | Dove raggiungere il tool server di un dominio | IETF (individual draft) | 6559 | 0,02 % | 0,0–0,1 | → |
| `/.well-known/webfinger` | Chi sta dietro un indirizzo di questo dominio | IETF | 6483 | 0,02 % | 0,0–0,1 | → |
| `/swagger.json` | La descrizione dell'interfaccia col vecchio nome di file | SmartBear (Swagger) | 6595 | 0,02 % | 0,0–0,1 | → |
| `/.well-known/openapi.json` | La descrizione dell'interfaccia nella cartella well-known | OpenAPI Initiative | 6527 | 0,00 % | 0,0–0,1 | → |
| `/.well-known/openid-federation` | A quale federazione appartiene un soggetto, con prova | OpenID Foundation | 6598 | 0,00 % | 0,0–0,1 | → |
| `/.well-known/x402.json` | Prezzo e modo di pagamento per le richieste automatiche | Coinbase, Cloudflare | 6546 | 0,00 % | 0,0–0,1 | → |
| `/ai-plugin.json` | Le stesse istruzioni per chatbot, alla radice del sito | OpenAI | 6631 | 0,00 % | 0,0–0,1 | → |
| `/mcp.json` | L'elenco leggibile dalle macchine degli endpoint MCP, alla radice | Anthropic et al. (MCP) — root-path variant not specified | 6623 | 0,00 % | 0,0–0,1 | → |

La diffusione è la quota delle fonti che abbiamo potuto davvero consultare
e che hanno restituito la route, con intervallo di Wilson al 95 %. Le fonti
che ci hanno respinto (bot wall), che vietano il prelievo via robots.txt o
che non erano raggiungibili vengono contate e riportate a parte — ma una
non-risposta non è un «no», quindi non entra nel denominatore.
**`n` è il numero di host su cui la route è stata effettivamente testata.
Cambia da una route all'altra, quindi ogni riga ha il proprio denominatore
e le righe non sono direttamente confrontabili tra loro.**
Le frecce si basano sul confronto appaiato con **panel-2026-11** sugli stessi host: una freccia compare solo quando gli host che hanno iniziato a fornire il file sono chiaramente più di quelli che l'hanno perso, o viceversa (test esatto di McNemar, p < 0,01); `→` significa che non c'è una tale differenza. Questa regola vale da questa misurazione; fino a novembre una freccia richiedeva che gli intervalli di confidenza non si sovrapponessero più, e le route senza confronto appaiato seguono questa regola precedente.
Le frecce di tendenza confrontano il panel di 10.000 fonti con il mese precedente (stessa lista). Il consolidamento trimestrale è riportato come livello; il suo primo confronto è il consolidamento di febbraio 2027.
La misurazione precedente è stata pubblicata con le regole 0.4.0, questa con 0.5.0 — le differenze sono in RULESET.md. Le frecce non ne risentono: il confronto appaiato calcola entrambi i mesi sugli stessi host con le regole 0.5.0. Quote e `n` letti rispetto alla tabella del mese precedente includono il cambio di regole.
**Modifiche alla misurazione da questa rilevazione** (errata E-37–E-40): un certificato del server senza certificato intermedio ora conta come errore TLS, e una connessione che il server chiude subito dopo l’apertura come “chiusa” — entrambe non più come raggiungibili (insieme fino a circa lo 0,5% di host raggiungibili in meno). Un host che blocca solo la cartella `/.well-known/` non è più considerato un rifiuto: le route fuori da quella cartella e la home page ora vengono misurate. Riguarda otto route: `/llms.txt`, `/llms-full.txt`, `/ai.txt`, `/rsl.xml`, `/openapi.json`, `/swagger.json`, `/ai-plugin.json`, `/mcp.json`. Con le stesse regole il loro `n` nel panel è di circa 180–240 host più alto rispetto a novembre, mentre sulle altre route è di circa 60–85 più basso (meno host raggiungibili). Letto rispetto alla tabella del mese precedente, l’insieme di regole 0.5.0 aggiunge altri 140–190 host su `/rsl.xml`, `/openapi.json`, `/swagger.json`, `/ai-plugin.json` e `/mcp.json`. L’handshake TLS ora corrisponde a un browser attuale, quindi alcuni server che fallivano solo per le impostazioni più severe del nostro runtime ora sono raggiungibili. Le quote si muovono poco; per queste route `n` non è confrontabile con il mese precedente. Le frecce appaiate non ne risentono.
Dei file `/llms.txt` trovati nell'intera misurazione mensile `monat-2026-12-block-a` (panel e blocco; n 1.785), il 30,8 % porta i segni di uno strumento: un generatore che si dichiara o formulazioni condivise con altri siti; i generatori che si dichiarano sono estensioni per sistemi di gestione dei contenuti (i maggiori: yoast seo 7,1 %, rank math seo 1,2 %, all in one seo 1,0 %). Il dato di diffusione qui sopra conta i file, e resta corretto così: un file distribuito da uno strumento esiste e viene letto. Questa nota risponde all'altra domanda — quanta parte del numero è una decisione. È un indizio per questa misurazione, non un tasso pubblicato.
Dei file `/llms-full.txt` trovati nell'intera misurazione mensile `monat-2026-12-block-a` (panel e blocco; n 527), il 70,8 % porta i segni di uno strumento: un generatore che si dichiara o formulazioni condivise con altri siti. Il dato di diffusione qui sopra conta i file, e resta corretto così: un file distribuito da uno strumento esiste e viene letto. Questa nota risponde all'altra domanda — quanta parte del numero è una decisione. È un indizio per questa misurazione, non un tasso pubblicato.

### Note su questa rilevazione

- **La voce di Cloudflare resta, llms.txt e security.txt in lieve crescita.** La voce di Cloudflare compare nel 7,8 % degli host del panel il cui robots.txt ha risposto con un contenuto (stato 200; IC 95 % 7,2–8,4; novembre 7,9 %), e la maggior parte dei siti che l'avevano a novembre la mantiene (entrambe le notazioni più sotto). Sugli stessi siti in entrambi i mesi, `/llms.txt` è salito dal 14,9 % al 16,0 % (n 6.295) e `/.well-known/security.txt` dall'8,7 % al 9,1 % (n 6.509); entrambi i percorsi OAuth sono scesi di circa un punto percentuale (ultimo punto). Né le frecce né queste quote dipendono dalla modifica della misurazione descritta sotto la tabella.
- Che cosa chiede la nuova voce: a dicembre la nuova forma compare nel 6,2 % degli host del panel il cui robots.txt ha risposto con un contenuto. Di queste voci, il 91 % nomina solo i crawler di addestramento IA (per esempio GPTBot, ClaudeBot, CCBot, Google-Extended) e lascia intatte la ricerca IA e le richieste fatte per conto degli utenti; il 9 % chiede anche agli agenti IA che agiscono per gli utenti di restare fuori (ChatGPT-User, Claude-User, Perplexity-User), l'1 % anche ai crawler di ricerca IA (OAI-SearchBot, PerplexityBot, Claude-SearchBot). Il robots.txt è una richiesta, non un blocco tecnico; misuriamo solo la vista robots.txt, non ciò che fa un firewall, né chi ha scelto l'impostazione.
- Da ottobre 2026 il panel comprende 10.000 fonti (un terzo del quadro). Il panel precedente di 1.000 fonti prosegue al suo interno come sottoinsieme fino a dicembre 2026 ed è pubblicato come serie a sé (`data/panel1000-AAAA-MM.*`); le due serie non vengono mai concatenate. Questa è la sua ultima edizione come serie a sé; da gennaio 2027 resta solo interna, per il confronto annuale.
- Delle fonti del panel che a novembre riportavano il blocco robots.txt gestito da Cloudflare, quelle con la forma a marcatori riportano ancora un blocco nel 94,48 % (IC 95 % 91,9–96,3) dei loro file leggibili; quelle con la sola forma a preambolo nel 92,31 % (IC 95 % 85,6–96,1).
- File non leggibile a dicembre: 0,74 % delle fonti appaiate (contro 19,03 % nell'intero panel); fonti non raggiungibili: 0,9 %.
- Non indichiamo un tasso complessivo: nasconderebbe che è cambiata una notazione mentre l'impostazione è rimasta.
- Righe Content-Signal nel robots.txt: l'8,34 % degli host del panel con un robots.txt utilizzabile (IC 95 % 7,7–9,0; n 6.459); il 6,92 % in un blocco gestito dal fornitore, l'1,42 % (IC 95 % 1,2–1,7) al di fuori.
- Impostazione predefinita di una piattaforma, non molte decisioni separate: il 2,7 % degli host del panel (n 8.550) sono negozi di una piattaforma di e-commerce (Shopify, riconosciuta dai nomi delle intestazioni di risposta) che fornisce questi file di serie. Quota dei riscontri che proviene da loro, e diffusione senza di loro: `/rsl.xml` 95 % dei riscontri, senza di loro 0,03 % · `/.well-known/ucp` 90 % dei riscontri, senza di loro 0,4 % · `/.well-known/gpc.json` 89 % dei riscontri, senza di loro 0,33 % · `/llms-full.txt` 72 % dei riscontri, senza di loro 1,3 % · `/.well-known/oauth-protected-resource` 64 % dei riscontri, senza di loro 1,99 % · `/.well-known/oauth-authorization-server` 60 % dei riscontri, senza di loro 2,39 % · `/llms.txt` 21 % dei riscontri, senza di loro 12,75 %.
- Restituisce Markdown quando si preferisce Markdown: il 2,61 % delle organizzazioni (IC 95 % 2,2–3,0; n 6.637).
- Annunciare in anticipo una versione Markdown è più raro (quota delle stesse organizzazioni): `rel="describedby"` 0,3 %, `rel="alternate" type="text/markdown"` meno dello 0,1 % (un limite inferiore — sono conteggiabili solo le intestazioni HTTP Link).
- Una singola richiesta non può distinguere se un server negozia o restituisce sempre Markdown.
- Poiché la nostra unica richiesta alla home page preferisce Markdown, il 2,6 % delle home page ha risposto senza intestazione HTML; le loro relazioni di link non vengono lette.
- TDMRep con le regole 0.5.0: 0,56 % nel panel con la regola `via: file-unset` (dalla 0.4.0), 0,56 % senza (vedi la cronologia delle versioni in RULESET.md).
- Meno dello 0,1 % degli host del panel con un robots.txt utilizzabile vi dichiara una licenza (`License:`); una parte di essi rimanda a `/rsl.xml`.
- Meno dello 0,1 % degli host del panel con un robots.txt utilizzabile vi annuncia llms.txt con un percorso diverso dalla radice; il file va nella radice, quindi non vengono conteggiati.
- DNS: record `_agent` conforme alla specifica: 0 % delle 10.000 fonti del panel; risposte `_mcp` che non sono né wildcard né SPF (limite superiore): meno dello 0,1 %.
- `/.well-known/ai-catalog.json`: nel panel fisso di 1.000 fonti 0 % a novembre e 0 % a dicembre (n 675 e 651); nel panel di 10.000 fonti 0,18 % (IC 95 % 0,1–0,3, n 6.560). Lighthouse controlla il file dal 2026.
- Stesso panel, a novembre → a dicembre, solo host osservati in entrambi i mesi (quota prima → dopo): `/sitemap.xml` 54,1 % → 54,5 % (n 6.616) · `/.well-known/oauth-protected-resource` 6,4 % → 5,4 % (n 6.405) · `/.well-known/oauth-authorization-server` 6,8 % → 5,8 % (n 6.402) · `/llms.txt` 14,9 % → 16,0 % (n 6.295) · `/robots.txt` 85,4 % → 85,4 % (n 7.422) · `/.well-known/security.txt` 8,7 % → 9,1 % (n 6.509).
- Entrambi i percorsi OAuth, sugli stessi siti: `/.well-known/oauth-authorization-server` 6,8 % → 5,8 %, `/.well-known/oauth-protected-resource` 6,4 % → 5,4 %. Dei file del panel di novembre di `/.well-known/oauth-authorization-server` che mancano a dicembre, il 91 % ha la stessa forma (gli stessi quattro campi nello stesso ordine, circa 550 byte); a dicembre il 65 % di questi host risponde con 404 e il 23 % con una pagina HTML, gli altri non erano raggiungibili o non sono stati misurati. Per `/.well-known/oauth-protected-resource` i file hanno altri campi, ma le quote sono simili (90 % una sola forma, 64 % risponde con 404). Ciò indica un software o un servizio diffuso che ha smesso di fornire il file, non un artefatto di misurazione; quale, non l'abbiamo determinato.
- Due route sono richieste dalle esplorazioni dall'11 e dal 16 novembre 2026 (`/.well-known/agent-capabilities`, `/.well-known/agents.txt`); l'elenco pubblicato più sotto è stato aggiornato solo con questa edizione.
- Tutti i conteggi e i denominatori dietro queste note sono in [`data/panel-2026-12-notes.json`](data/panel-2026-12-notes.json).



## Sotto osservazione (23)

**Confermate** — registrate (IANA) o RFC, quasi assenti sul campo:

- `/.well-known/nostr.json` — Nostr Developer Community (NIP-05). Prova che una chiave pubblica appartiene a un nome di questo dominio
- `/.well-known/vacation-rental.json` — Vacation Rental Protocol (single registrant). Documento di scoperta per offerte di soggiorno firmate crittograficamente
- `/.well-known/xregistry` — xRegistry Authors (CNCF Sandbox). Punto d'ingresso di un registro estensibile per schemi ed eventi
- `/.well-known/host-meta.json` — IETF. Il gemello JSON dei rimandi host-meta
- `/.well-known/open-resource-discovery` — SAP SE (Open Resource Discovery). Un punto d'ingresso che elenca le interfacce e gli eventi che un sistema espone per la scoperta

**In formazione** — segnali dal campo o bozze, senza registrazione:

- `/.well-known/atproto-did` — AT Protocol (Bluesky). Risolve un handle di dominio in un'identità decentralizzata
- `/server-card.json` — no nameable publisher (circulating agent spec). Una proposta di scheda descrittiva per server rivolti agli agenti
- `/product.xml` — no publisher — emerging commerce convention. Elenchi di prodotti che i negozi collegano per i lettori automatici
- `Signposting (Link header: describedby/cite-as/linkset)` — FAIR Signposting Profile (scholarly repository community). Rimandi leggibili dalle macchine dalle pagine scientifiche ai loro metadati e testi integrali
- `/.well-known/jwt-vc-issuer` — IETF (OAuth WG, draft stage). Dove un verificatore trova le chiavi di un emittente di credenziali verificabili
- `/.well-known/ai` — IETF draft (AI Discovery Endpoint). Una proposta di descrizione leggibile dalle macchine per agenti IA
- `_agent (DNS TXT record, no HTTP route)` — IETF draft (Agent Identity and Discovery, AID). Un record DNS che propone la scoperta dell'identità degli agenti
- `Content-Usage (robots.txt directive + HTTP header, no path)` — IETF AIPREF WG (draft-ietf-aipref-attach, WG-adopted, Standards Track). Una direttiva che dichiara cosa l'IA può fare con i contenuti
- `Schemamap (robots.txt directive; target URL free, conventionally /schema.txt)` — SCHEMA.TXT (specification on GitHub). Una direttiva che indica alle macchine la mappa degli schemi di un sito
- `/.well-known/did-configuration.json` — Decentralized Identity Foundation (DIF). Prova che collega un dominio a identificatori decentralizzati
- `_apertoid (DNS TXT record, no HTTP route)` — ApertoID (single vendor). Un record DNS di una proposta emergente di identità aperta
- `_x402 (DNS-TXT) + /.well-known/x402` — Individual draft (W. Hawkins) for the Coinbase/Cloudflare x402. Scoperta via DNS e web degli endpoint di pagamento x402
- `_agents / AIDISCA+AIINDEX (new DNS RR types)` — Verisign (individual draft). Tipi di record DNS proposti per la scoperta degli agenti
- `Link rel=client-ranges (HTTP Link header)` — Individual draft (Google/Ericsson authors). Un'intestazione che indica ai client gli intervalli IP dichiarati
- `Agentmap (robots.txt directive; target URL free)` — AI Catalog Working Group (Linux Foundation) — Agentic Resource Discovery spec. Una riga di robots.txt che indica alle macchine il catalogo di risorse IA di un sito
- `Archive-Embargo / Embargo-Allow (robots.txt directives, no path)` — Individual draft (M. Nottingham, M. Thomson — HTTP WG environment). Righe di robots.txt che regolano da quando le copie archiviate di un sito possono essere pubblicate
- `/agents.md` — Shopify (platform default) and the AGENTS.md convention from code repositories. Come un sito si descrive agli agenti IA. Richiesta nella misurazione mensile a partire dalla rilevazione di gennaio 2027.
- `/.well-known/ard.json` — ARD specification v0.91 (ards-project) — successor path of /.well-known/ai-catalog.json. Contenuti e servizi di un dominio per agenti IA (ARD)

_Le route osservate non vengono richieste nella misurazione mensile, salvo che la voce indichi la rilevazione da cui lo sono. Le nostre rilevazioni esplorative (vedi sotto) e una sonda mensile su 1.000 fonti del panel le richiedono, senza contarne nulla per questa pagina. Ogni voce ha il suo criterio di promozione nel lab._

### Richieste solo dalle rilevazioni esplorative (29)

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
**Che cosa richiediamo.** Gli elenchi qui sopra sono l'elenco completo delle
route che richiediamo: le route misurate in ogni misurazione mensile; le route
sotto osservazione solo nella sonda mensile su 1.000 fonti del panel e nelle
rilevazioni esplorative; le route sotto «Richieste solo dalle rilevazioni
esplorative» solo in quelle. Tre aggiunte: la vostra home page, una volta, per leggere i suoi annunci
`<link rel>` (la pagina stessa viene scartata); se i file del vostro stesso dominio
rimandano a un altro file lì — per esempio un link nel vostro `robots.txt` —
possiamo recuperare quel file, una sola richiesta per ogni file indicato e per
ciclo, con le stesse regole del `robots.txt`; e tre record DNS per
dominio (`_agent`, `_mcp`, `_index._agents`): semplici interrogazioni del
servizio dei nomi, che non toccano mai il vostro server web. Nulla di ciò che
recuperiamo viene pubblicato come contenuto — solo conteggi e quote per route,
e nulla in assoluto dalla sonda mensile o dalle rilevazioni esplorative.

**Come una route entra in tabella.** Le serve un editore identificabile oppure
un consumatore documentato che la legge — non basta che un formato circoli da
qualche parte. L'editore è indicato in tabella affinché ogni riga sia
verificabile da sé. Lo scopo dice che cosa fa il file su un server: lo
descrive, non lo giudica.

## Come misuriamo

La misurazione rispetta il vostro `robots.txt`, si identifica in modo onesto
indicando questo repository come mittente e procede lentamente e con parsimonia.
Vengono richiesti soltanto file di configurazione pubblici destinati alle
macchine — nessun contenuto delle pagine.

I valori qui sopra provengono dal **panel di 10.000 fonti**: da ottobre 2026 un panel
stratificato di 10.000 fonti — un terzo del quadro di 30.000 — viene misurato
ogni mese; il panel precedente di 1.000 fonti prosegue al suo interno come
serie a sé (vedi le note sotto la tabella). Le frecce di tendenza confrontano
il panel con il mese precedente; la regola è indicata sotto la tabella. Ogni
altra fonte del quadro viene misurata una volta in ogni passaggio di tre mesi.

**Che cosa rappresenta il panel.** Il quadro non è un campione casuale del web.
È composto da cinque strati: 8.000 fonti usate in Germania, Austria e Svizzera,
3.000 usate in Italia, 5.000 dalla fascia alta mondiale, 10.000 dalla fascia
ampia mondiale e 4.000 dalla coda lunga (come vengono estratte:
[RULESET.md](RULESET.md)). Il panel riprende ogni strato nella stessa
proporzione e gli strati non sono ponderati. I valori descrivono quindi questo
panel — non «il web» e non «i siti principali». Per alcune route gli strati
differiscono di un fattore tre e oltre, soprattutto perché le impostazioni
predefinite delle piattaforme si concentrano nella coda lunga; la nota sulle
impostazioni predefinite sotto la tabella mostra quanta parte di una route
proviene da una sola piattaforma.

La **retrospettiva di 14 mesi** sulla diffusione delle
direttive AI annunciata per il primo rapporto mensile è pubblicata:
[REVIEW-2025-2026.md](REVIEW-2025-2026.md) — otto istantanee Common Crawl,
giugno 2025 – luglio 2026: intestazioni di risposta di **3,6 milioni di pagine**
(2,7 milioni di organizzazioni), più una scansione separata di oltre **270.000
file robots.txt**.

## File di dati al mese

La tabella qui sopra è il **panel**: 10.000 fonti fisse (un terzo del quadro),
misurate ogni mese. Solo panel contro panel può mostrare un cambiamento, e solo
all'interno di una serie: fino a dicembre 2026 (questa edizione è l’ultima) il panel precedente di 1.000
fonti viene pubblicato accanto come serie a sé — l'unica che risale ad agosto
2026 — e le due serie non vengono mai concatenate. Ogni mese, nella stessa
misurazione, viene misurato anche un **blocco** del campione più ampio di
30.000 — suddiviso in tre blocchi (a, b, c) che ruotano nel trimestre, così
ogni fonte di blocco viene visitata una volta per trimestre. Il primo
passaggio intero del quadro si è svolto da settembre a novembre 2026; con il blocco **a** a dicembre 2026 inizia il secondo. Lo scopo della misurazione di blocco è la
copertura, non la tendenza.

Tutte le serie sono in [`data/`](data/): `panel-AAAA-MM.{json,csv}`,
`panel1000-AAAA-MM.{json,csv}` e `monat-AAAA-MM-block-x.{json,csv}`; dopo l'ultimo mese di ogni passaggio anche `quartal-AAAA-qN.{json,csv}`, il quadro completo con ogni fonte contata una sola volta (`parts` indica le tre misurazioni da cui è composto). Da dicembre 2026 anche `panel-AAAA-MM-notes.json`: i conteggi e i denominatori dietro le note sotto la tabella, che riportano solo quote. Ogni file dichiara da sé quando è
stato misurato e se è completo (`measurement_window.status`); come viene
suddiviso il campione è definito in [RULESET.md](RULESET.md).

## Chi c'è dietro

Il radar è gestito da **Berger+Team**, un collettivo di freelance altoatesino,
accanto al lavoro su [btlabs Core](https://btlabs.dev/it). La misurazione nasce
perché quel lavoro ha bisogno di numeri anziché di supposizioni: quali percorsi
di discovery vengono davvero usati e di quali si parla soltanto. Viene
pubblicato ciò che è stato misurato — comprese le rotte risultate a zero.

## Come escludersi

Nessuna domanda, nessuna motivazione necessaria. Basta una di queste vie:

1. una e-mail a **florian@berger.team** con il dominio — per questa via
   non serve un account GitHub, **oppure**
2. una issue in questo repository con il dominio, **oppure**
3. una regola `Disallow` per il nostro identificativo `ai-discovery-radar` nel vostro `robots.txt` —
   funziona senza alcun contatto.

I domini esclusi vengono saltati **prima** che venga inviata qualsiasi richiesta.
Contatti, correzioni e l'impegno completo: [SECURITY.md](SECURITY.md).

## Attribuzione del campione

Il campione di domini è estratto dalla [lista Tranco](https://tranco-list.eu/)
(classifica per la ricerca; il nostro quadro congelato fa riferimento a un ID
permanente di lista Tranco) e dalle
[top list del Chrome UX Report](https://github.com/zakird/crux-top-lists)
(© Google, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
Tranco stessa aggrega diverse fonti, tra cui la Majestic Million
(© Majestic, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)).

## Licenza

Codice: MIT — vedi [LICENSE](LICENSE). Dati (la cartella `data/` e le tabelle dei risultati in questo README): CC BY 4.0 — vedi [LICENSE-DATA](LICENSE-DATA). Per citare, vedi [CITATION.cff](CITATION.cff).
