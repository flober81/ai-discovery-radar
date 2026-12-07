# Contact, opt-out and corrections

**English** · [Deutsch](#deutsch) · [Italiano](#italiano)

This file carries all three languages in full. The way out is the point of the
document, so nobody should have to follow a link to find it in their own
language.

## English

### If you landed here because our crawler visited you

The user agent `ai-discovery-radar/…` belongs to a research project that measures which
machine-readable discovery files exist on the web and whether AI agents can fetch them at
all. We request public machine-readable files (`robots.txt`, `llms.txt`,
`security.txt`, `ai-catalog.json` and the like), your home page once (we keep its links and its
`agent:` announcements, not the page) and three DNS records. Responses go into a private archive; **we publish no page
content and no personal data** — only counts and shares per route.

**How we behave:**

- Your `robots.txt` first, evaluated for our own token. Whatever it forbids us, we do
  **not** fetch.
- We identify ourselves honestly and **never** pose as another bot. The requests come from
  one fixed address that explains itself: http://145.223.96.128
- One request at a time per host, a pause in between — **at least as long as a
  `Crawl-delay` in your `robots.txt` asks for** — backoff on 429/503, and we stop
  after six rejections. Your site sees a few dozen requests per measurement run — one per
  measured route from the table in the [README](README.md). The observed routes listed
  below that table are not requested in the monthly run, unless their entry
  names the run from which they are (at present `/agents.md`, from the January
  2027 run); a monthly field probe asks
  1,000 of the panel sources for them, and the discovery runs (next point) ask for them
  too — never counted, never published. Beyond those routes we request exactly two
  things, once each:
  - **Your home page** — because a site may announce its agent catalogue there with a
    `<link rel>` instead of a well-known file, or announce an endpoint for agents with a
    `<meta name="agent:…">` line. We keep the link names, the names of these lines and the
    path of an announced endpoint on your own site, and discard the page itself.
  - **A linked file** — any file your `robots.txt` or one of these routes points to, to
    check that the link leads somewhere.

  Nothing else, apart from the three DNS lookups, which never touch your web server.
- **Discovery runs.** Small runs visit popular domains outside our sample frame — at most
  about 2,000 a day, each domain once — with the same routes plus the short list in the
  README under “Requested only by discovery runs”. The same rules apply: your
  `robots.txt` first, the same user agent, the same pauses, the same opt-out. Their
  results are never published.
- We publish observations, not assessments — we do not hand out grades.

### Opt out

No questions asked, no reason needed: (1) an email to **florian@berger.team** with
the domain, (2) an issue in this repository with the domain, or (3) a `Disallow` rule for
our token in your `robots.txt`:

```
User-agent: ai-discovery-radar
Disallow: /
```

(The older token `ai-discovery-audit` keeps working too.) For (1) you do not need a GitHub account. Excluded domains
are skipped **before** any request is made.

### Something wrong with our figures?

A published number is incorrect? Email or issue — we correct it and document the
correction.

### Security vulnerabilities in this project

Please report these through this repository's GitHub Security Advisories, not through a
public issue.

---

## Deutsch

### Wenn Sie hier gelandet sind, weil unser Crawler Sie besucht hat

Der User-Agent `ai-discovery-radar/…` gehört zu einem Forschungsprojekt, das misst, welche
maschinenlesbaren Discovery-Dateien im Web existieren und ob sie für KI-Agenten abrufbar sind.
Abgerufen werden öffentliche maschinenlesbare Dateien (`robots.txt`, `llms.txt`,
`security.txt`, `ai-catalog.json` und ähnliche), einmal Ihre Startseite (wir behalten die
Verweise und ihre `agent:`-Angaben, nicht die Seite) und drei DNS-Einträge. Die Antworten liegen in einem privaten
Archiv; **veröffentlicht werden keine Seiteninhalte und keine personenbezogenen Daten** —
nur Anzahlen und Anteile je Route.

**Wie wir uns verhalten:**

- Zuerst Ihre `robots.txt`, ausgewertet für unser eigenes Token. Was dort für uns gesperrt ist,
  rufen wir **nicht** ab.
- Wir geben uns ehrlich zu erkennen und **niemals** als ein anderer Bot aus. Die Abrufe kommen
  von einer festen Adresse, die sich selbst erklärt: http://145.223.96.128
- Eine Anfrage zur Zeit pro Host, Pause dazwischen — **mindestens so lang, wie ein
  `Crawl-delay` in Ihrer `robots.txt` es wünscht** — Backoff bei 429/503, Abbruch nach sechs
  Abweisungen. Ihre Seite sieht wenige Dutzend Anfragen pro Messlauf — je eine je gemessene
  Route aus der Tabelle in der [README](README.de.md). Die beobachteten Routen unter dieser
  Tabelle werden im Monatslauf nicht abgefragt, außer ihr Eintrag nennt den Lauf, ab dem
  sie es werden (derzeit `/agents.md`, ab dem Lauf Januar 2027); eine monatliche Feldprobe fragt 1.000
  Quellen des Panels danach, und die Entdeckungsläufe (nächster Punkt) fragen ebenfalls
  danach — nie gezählt, nie veröffentlicht. Über diese Routen hinaus rufen wir genau zwei
  Dinge ab, je einmal:
  - **Ihre Startseite** — weil eine Seite ihren Agenten-Katalog dort per `<link rel>`
    bekanntgeben kann statt über eine eigene Datei, oder per `<meta name="agent:…">` eine
    Schnittstelle für Agenten ankündigt. Wir behalten die Namen der Verweise, die Namen dieser
    Zeilen und den Pfad einer angekündigten Schnittstelle auf Ihrer eigenen Seite und
    verwerfen die Seite selbst.
  - **Eine verlinkte Datei** — jede Datei, auf die Ihre `robots.txt` oder eine dieser Routen
    zeigt, um zu prüfen, ob der Verweis irgendwohin führt.

  Sonst nichts, abgesehen von den drei DNS-Abfragen, die Ihren Webserver nie berühren.
- **Entdeckungsläufe.** Kleine Läufe besuchen beliebte Domains außerhalb unserer
  Stichprobe — höchstens rund 2.000 am Tag, jede Domain einmal — mit denselben Routen und
  der kurzen Liste in der README unter „Nur von den Entdeckungsläufen abgefragt“. Es gelten
  dieselben Regeln: zuerst Ihre `robots.txt`, derselbe User-Agent, dieselben Pausen,
  dieselbe Austragung. Ihre Ergebnisse werden nie veröffentlicht.
- Wir veröffentlichen Beobachtungen, keine Bewertungen — eine Note vergeben wir nicht.

### Austragung

Keine Rückfragen, keine Begründung nötig: (1) E-Mail an **florian@berger.team** mit der
Domain, (2) ein Issue in diesem Repository mit der Domain oder (3) `Disallow` für unser Token in
Ihrer `robots.txt`:

```
User-agent: ai-discovery-radar
Disallow: /
```

(Das ältere Token `ai-discovery-audit` gilt weiterhin.) Für Weg 1 brauchen Sie kein GitHub-Konto. Ausgetragene Domains werden **vor**
dem Abruf übersprungen.

### Fehler in unseren Zahlen

Eine veröffentlichte Zahl ist falsch? E-Mail oder Issue — wir korrigieren und dokumentieren die
Korrektur.

### Sicherheitslücken in diesem Projekt

Bitte über die GitHub Security Advisories dieses Repositories melden, nicht über ein
öffentliches Issue.

---

## Italiano

### Se siete arrivati qui perché il nostro crawler ha visitato il vostro sito

Lo user agent `ai-discovery-radar/…` appartiene a un progetto di ricerca che misura quali
file di discovery leggibili dalle macchine esistono sul web e se gli agenti AI riescano
davvero a scaricarli. Richiediamo file pubblici leggibili dalle macchine
(`robots.txt`, `llms.txt`, `security.txt`, `ai-catalog.json` e simili), una volta la vostra
home page (teniamo i rimandi e le sue indicazioni `agent:`, non la pagina) e tre record DNS. Le risposte restano in un
archivio privato; **non pubblichiamo alcun contenuto delle pagine né alcun dato personale** —
solo conteggi e quote per route.

**Come ci comportiamo:**

- Prima di tutto il vostro `robots.txt`, interpretato per il nostro identificativo. Ciò che
  ci viene vietato lì **non** lo richiediamo.
- Ci identifichiamo in modo onesto e **mai** ci spacciamo per un altro bot. Le richieste
  arrivano da un unico indirizzo fisso che si spiega da sé: http://145.223.96.128
- Una richiesta alla volta per host, con pausa tra una e l'altra — **lunga almeno quanto
  chiede un `Crawl-delay` nel vostro `robots.txt`** — backoff su 429/503 e
  interruzione dopo sei rifiuti. Il vostro sito riceve poche decine di richieste per
  misurazione — una per ogni route misurata della tabella nella [README](README.it.md).
  Le route osservate elencate sotto quella tabella non vengono richieste nella
  misurazione mensile, salvo che la voce indichi la rilevazione da cui lo sono
  (attualmente `/agents.md`, dalla rilevazione di gennaio 2027); una sonda mensile le
  richiede a 1.000 fonti del panel, e anche le
  rilevazioni esplorative (punto seguente) le richiedono — mai conteggiate, mai
  pubblicate. Oltre a queste route richiediamo esattamente due cose, una volta ciascuna:
  - **La vostra home page** — perché un sito può annunciare lì il proprio catalogo per agenti
    con un `<link rel>` invece che con un file dedicato, oppure annunciare un punto di accesso
    per agenti con una riga `<meta name="agent:…">`. Teniamo i nomi dei rimandi, i nomi di
    queste righe e il percorso di un punto di accesso annunciato sul vostro sito, e scartiamo
    la pagina stessa.
  - **Un file collegato** — qualsiasi file a cui rimanda il vostro `robots.txt` o una di
    queste route, per verificare che il rimando porti da qualche parte.

  Nient'altro, a parte le tre interrogazioni DNS, che non toccano mai il vostro server web.
- **Rilevazioni esplorative.** Piccole rilevazioni visitano domini popolari al di fuori
  del nostro campione — al massimo circa 2.000 al giorno, ogni dominio una volta sola —
  con le stesse route più il breve elenco nella README «Richieste solo dalle rilevazioni
  esplorative». Valgono le stesse regole: prima il vostro `robots.txt`, lo stesso user
  agent, le stesse pause, la stessa esclusione. I loro risultati non vengono mai
  pubblicati.
- Pubblichiamo osservazioni, non valutazioni — non assegniamo voti.

### Come escludersi

Nessuna domanda, nessuna motivazione necessaria: (1) una e-mail a
**florian@berger.team** con il dominio, (2) una issue in questo repository con il
dominio oppure (3) una regola `Disallow` per il nostro identificativo nel vostro
`robots.txt`:

```
User-agent: ai-discovery-radar
Disallow: /
```

(Anche il vecchio identificativo `ai-discovery-audit` continua a valere.) Per la prima via non serve un account GitHub. I domini esclusi vengono
saltati **prima** che venga inviata qualsiasi richiesta.

### Errori nei nostri dati

Un dato pubblicato è sbagliato? E-mail o issue — lo correggiamo e documentiamo la
correzione.

### Vulnerabilità di sicurezza in questo progetto

Segnalatele tramite i GitHub Security Advisories di questo repository, non con una issue
pubblica.
