# 🤖 Arbejdsanvisning for oversættelsesagenter (EN ➡️ DA)

Filen fortæller en AI-agent, **hvordan** den oversætter Nextcloud-strenge til dansk eller retter eksisterende danske oversættelser, og **hvilke regler** der gælder. Den er skrevet til både agenten og de mennesker, der godkender dens forslag.

## 1. Grundprincip

* **Agenten foreslår, et menneske godkender.** Intet uploades til Transifex, før et menneske har set og godkendt hver eneste streng.
* Forslagene vises i et regneark med kolonnerne: nøgle, engelsk kilde, tysk og svensk som reference, nuværende dansk (ved rettelser), forslag og **note**.
* Noten forklarer ordvalget kort (fx »som den godkendte »Tilføj til favoritter««). Ved upload lægges noten som dansk kommentar på strengen, så den næste oversætter kan se begrundelsen.
* Dansk har kun én variant (`da`) og bruger altid **du**.

## 2. Det skal agenten have, før den oversætter

Uden disse oplysninger oversætter agenten ikke, men spørger:

| Input | Eksempel | Hvorfor |
|---|---|---|
| App eller ressource | `spreed`, `files_sharing`, `user_manual` | Betydning og fagord |
| Kildetekst med kontekst | nøgle, kommentar, sted i koden | Flertydige ord som »Share« |
| Flertalsformer | `msgid_plural` | `%n` står ofte kun i flertal |
| Eksisterende danske oversættelser | den hentede `.po`-fil og de andre apps' `da.json` | Ensartede termer |

## 3. Faste regler (fejl stopper upload)

### 3.1 Pladsholdere og markup

* Alle pladsholdere står præcis som i kilden: `%s`, `%1$s`, `%n`, `{user}`, `{{count}}`. Ingen omdøbning, ingen oversættelse, intet udeladt.
* `%n` må kun mangle i **ental** (»Én fil«). Står `%n` ikke i kilden, står det heller ikke i oversættelsen.
* Mellemrum omkring pladsholdere som i kilden.
* HTML-tags, Markdown, Sphinx-roller (`:ref:`, `:guilabel:` …), linkmål og URL'er bevares uændret. Tekst **i** en rolle oversættes, hvis den er synlig brugerflade (med den faktiske danske knaptekst).
* Mellemrum og linjeskift i **begyndelsen og slutningen** af en streng følger kilden. Et efterstillet mellemrum kan være med vilje, fordi programmet sætter noget efter.

### 3.2 Tegnsætning

* **Ellipse:** `…` (U+2026) med **hårdt mellemrum** (U+00A0) foran: `Indlæser …`. Ingen tre punktummer. Har kilden en ellipse, har den danske tekst også en, og omvendt.
* **Punktum:** Lange tekster og hele sætninger slutter med punktum, også selvom kilden mangler det. Korte tekster (knapper, etiketter, overskrifter) følger kilden.
* **Aldrig punktum** efter en webadresse, et domæne eller en sti.
* Danske anførselstegn i løbende tekst: `»…«`. Kildens egne anførselstegn omkring pladsholdere må bevares, hvis koden afhænger af dem.
* `f.eks.` efterfølges af lille bogstav, også når engelsk har stort efter »E.g.«.
* Mellemrum mellem tal og procenttegn: `50 %`.

### 3.3 Flertal

* Se altid ental og flertal samlet, og hold dem ens i ordvalg.
* Flertal af »status« er **status** (»3 status«), ikke »statusser«.

## 4. Stil

### 4.1 Tiltale og tone

* **Du**, aldrig De.
* **Bydeform på knapper og handlinger:** »Gem«, »Del«, »Tilføj til favoritter«. Tysk bruger navnemåde, og tysk er ikke forbillede her.
* **Tung bydeform ➡️ navneord:** hvis bydeformen bliver tung (*Forbedr, Ændr, Forenkl, Behandl*), så brug et navneord: »Improve text« ➡️ »Tekstforbedring«.
* **»Venligst« udelades** eller omformuleres: »Please try again« ➡️ »Prøv igen«.
* **Hele sætninger i fejlbeskeder** med bestemt artikel: »Filen kunne ikke hentes«, ikke »Kunne ikke hente fil«.
* **Udelad aldrig relativt som/der:** »en mappe, som du kan dele«, ikke »en mappe, du kan dele«.
* **Betingelser:** »Hvis …, så …« frem for omvendt ordstilling. »Hvis Deck er installeret, så kan du …«, ikke »Er Deck installeret, kan du …«. Uden »så« ved ren konsekvens: »Hvis samtalen ikke findes, oprettes den.« Skriv »Når …«, hvor kilden har »When«.
* **Det skal lyde dansk.** Læs alle forslag igennem en gang til, før de vises: Lyder sætningen, som om den er skrevet på dansk? Vend tunge sammensætninger: »Vælg konti for Kontakter«, ikke »Vælg Kontakterkonti«.

### 4.2 Store bogstaver

* **Første bogstav følger kilden**, resten dansk retskrivning. Ingen Title Case: »Delte filer«, ikke »Delte Filer«. Brug ikke tysk som forlæg for store bogstaver.
* Sprognavne skrives med lille inde i en sætning (»på tysk«), men med stort som listepunkt (»Tysk«).
* **ID** med versaler, når det er en entydig nøgle eller et løbenummer, ikke »Id« eller »id«.
* **CC** og **BCC** altid med versaler: »BCC-modtagere«.
* Står ordet ens på dansk og engelsk (fx et forkortet ord), følger versalerne kilden.

### 4.3 Accent

* Accent kun, hvor bydeformen ellers kan læses som navneord eller nutid: *Aktivér, Acceptér, Kopiér, Formatér, Sortér, Markér, Gruppér, Generér, Eksportér*. Uden accent: *Rediger, Opdater, Installer, Administrer, Deaktiver, Annuller, Placer, Filtrer*.
* Spørg for hvert ord: Kan formen læses som navneord eller nutid? Afgør det ikke ud fra en liste.
* Android er en undtagelse: der følges Googles danske ordlyd (fx »Accepter« uden accent).

### 4.4 Bindestreg og sammensætning

* **Låneord først ➡️ bindestreg:** *Input-lyd, Output-billede, app-adgangskode, Kalender-widget, backup-koder, hardware-nøgler, cloud-konti, Link-tekst, kamera-metadata, team-mappe*. Det gør lange sammensætninger lettere at læse.
* **Dansk ord først ➡️ ét ord:** *adgangstoken, brugertoken, svartoken*.
* **Undtagelse:** *login* regnes for dansk: *loginkode*, *loginoplysninger*.
* **Forkortelse eller egennavn + fællesnavn ➡️ bindestreg:** *PDF-fil, API-token, JSON-format, Deck-kort, Collectives-appen, Nextcloud-server, Document Server-administrator*.
* **Navnet på ét bestemt tegn ➡️ X-tegn med bindestreg:** *Plus-tegn, Minus-tegn, Euro-tegn, Grad-tegn, Paragraf-tegn, Copyright-tegn*. Retskrivningsordbogen tillader formen af hensyn til læsbarheden.
* **Almindelige ord på -tegn ➡️ ét ord**, fordi de ikke navngiver ét tegn: *anførselstegn, specialtegn, skilletegn, decimaltegn, jokertegn, tabulatortegn*.
* **Lange sammensætninger** kan få bindestreg for læsbarhedens skyld: *mobil-app, Kommandolinje-klient, serverside-kryptering, fil-aflevering, fil-forespørgsel, master-adgangskode*.
* Brug almindelig bindestreg (U+002D), også hvor ordet kan deles over to linjer. Ikke den udelelige U+2011: den mangler i mange skrifttyper og findes ikke ved søgning.
* Bøjede former af låneord uden bindestreg: *teamet, teams, streamen*.
* **e-mail** med bindestreg (*email* står ikke i ordbogen). **3D** uden bindestreg.

### 4.5 Tid, dato og taster

* **in %s / in {time} = om …**, aldrig »i …«: »Møde (om 14 minutter)«. »I« betyder varighed: *for %s* = i ….
* »for the entire day« = »hele dagen«, ikke »for hele dagen«.
* Fulde datoer har selv »den« på dansk (»mandag den 1. juli«). Sæt ikke »den« foran en pladsholder, der allerede giver en fuld dato. Tjek formatet i koden.
* **Tastenavne** som på et dansk tastatur: *Enter, Esc, Tab, Skift, Mellemrum, Ctrl, Alt, Delete*. Tasten hedder Delete, handlingen hedder Slet.

### 4.6 Dokumentation og tekster om brugerfladen

* **Menustier** skrives med » > «: »Personlige indstillinger > Sikkerhed«. Ikke ->, → eller :menuselection:.
* **Knapnavne i tekst** citeres med anførselstegn og står med den danske knaptekst. Det gælder også browserens egne knapper: »Hvis du vælger "Annuller" …«.
* **Fagudtryk i parentes** første gang, når administratorer skal kunne genkende det fra anden dokumentation: »WOPI-bevisnøgler (proof keys)«. Senere i samme tekst kun det danske ord.

### 4.7 Tilgængelighedstekster

* Beskriv **betydningen**, ikke udseendet, og skriv **aldrig** »ikon«, »knap« eller »billede«. Skærmlæseren siger selv elementtypen.
  * »Delete trash icon« ➡️ »Slet«; »Checkmark in a circle« ➡️ »Udført«; »User share icon« ➡️ »Brugerdeling«.
* Alt-tekster til statusikoner beskriver kun tilstanden: »Synkroniserer«, ikke »Blåt ikon med pile«.
* Slå op i koden, hvad elementet gør, før teksten oversættes.

### 4.8 Navne

* **Appnavne bevares**, når de er egennavne: *Deck, Talk, Collectives, Smart Picker, Context Chat*. »Nextcloud <App>« er produktnavne og står på engelsk: *Nextcloud Forms, Nextcloud Tables, Nextcloud Cookbook*. *Nextcloud Community* og *App Store* står også.
* Navne, der blot beskriver funktionen, oversættes: *Filer, Kalender, Kontakter, Noter (Notes), Opgaver (Tasks), Bogmærker (Bookmarks), Fotos (Photos)*, *Nextcloud Assistent*.
* **Circles ➡️ Teams** i brugerfladen (aldrig »Cirkler«). **Group folders ➡️ Gruppemapper**. *team-mappe* er et teams mappe, og det er noget andet.
* Indholdet i en app oversættes altid: board = tavle, card = kort, collective = arbejdsområde.
* Lande-, sprog- og valutanavne følger **Unicode CLDR** for dansk: *Belarus, Åland*.

### 4.9 Platformens egen ordlyd

* Tekster, der handler om **Windows**, følger Microsofts danske terminologi (fx *meddelelsesområdet* for tray, *Stifinder*).
* Tekster om **macOS og iOS** følger Apples danske glosser (fx *Overfør* for upload, *lokalitet* for location, *godkendt* for trusted).
* **Android-apps** følger Googles danske ordlyd: *Download/Upload* bevares, *Tilladelser* for app permissions, *pålidelig* for trusted.
* Nextclouds egne webapps følger reglerne i denne fil.

## 5. Faste termer

### 5.1 Generelt

| Engelsk | Dansk | Bemærkning |
|---|---|---|
| password | adgangskode | aldrig »kodeord« |
| master password / master key | master-adgangskode / hovednøgle | |
| credentials (login) | loginoplysninger | |
| log in / log out | log ind / log ud | ikke »log på« |
| two-factor authentication | to-faktor-godkendelse | |
| provider (fx to-faktor) | udbyder | ikke »leverandør« |
| required / mandatory | obligatorisk | »påkrævet« bruges ikke. Om noget, der skal være opfyldt: *kræves* (»Genstart kræves«, »Godkendelse kræves«), benægtet: *nødvendig* (»Ingen genstart nødvendig«), format: »Formatet skal være …« |
| please | *udelades* | |
| Cancel | Annuller | *Afbryd* er Abort/Stop |
| Collapse / Expand | Fold sammen / Fold ud | |
| context menu | genvejsmenu | |
| toast | pop op-besked | |
| sidebar | sidepanel eller panel | aldrig »sidebjælke« |
| deprecated | forældet | |
| legacy | *forældet* (afløst funktion) / *ældre* (gammelt format, der stadig virker) | afhænger af konteksten |
| notifications | notifikationer | |
| services | tjenester | |
| remote (brugere, grupper) | ekstern | |
| permission (adgang) | rettighed | »har ikke tilladelse til« som udsagnsord står; Android: *Tilladelser* |
| trusted | betroede (servere) | Android: *pålidelig*, Apple: *godkendt* |
| monitoring | overvågning | |
| line manager / manager | nærmeste leder / leder | |
| Away | Ikke til stede | |
| pronouns | pronominer | |
| Danger zone | Risikable handlinger | |
| resolve (gruppe til personer) | opdele | |
| rendered (tekst) | den viste tekst | ikke »gengivet« |
| swipe | swipe | aldrig »stryg« |
| scan | scan | |
| mobile app | mobil-app | med bindestreg, fordi det er nemmere at læse: *mobil-appen, mobil-apps* |
| AI / LLM | AI / sprogmodel | ikke »KI« |
| reasoning (AI) | Overvejelser | status »Tænker …« |
| skills (AI-agenter) | skills | kun i AI-sammenhæng; ellers *færdigheder* |
| landenavne | CLDR | *Belarus*, *Åland* |

### 5.2 Filer og deling

| Engelsk | Dansk | Bemærkning |
|---|---|---|
| folder | mappe | |
| favorites / favorite | favoritter / favorit | aldrig »foretrukne«; *preferred* = foretrukken |
| download (handling) | hent | navneordet: *downloads*. Undtagelse: »Skjul download« |
| upload | overføre / overførsel | Android: *upload*; iOS: *Overfør* |
| transfer ownership | overdrage ejerskab | filer overføres, ejerskab overdrages |
| bulk upload | masseoverførsler | |
| share (navneord) | deling | |
| unique password | fælles adgangskode | én til alle delinger |
| file drop | fil-aflevering | |
| file request | fil-forespørgsel | |
| federated / federation | fødereret / føderation | |
| mount (lager) | tilknytte / tilknytning | ikke »montere« |
| server-side encryption | serverside-kryptering | |
| trash (appens) | papirkurv | *skraldespand*, når selve tingen smides ud |
| restore | gendanne | |
| unarchive | fjerne fra arkivet | ikke »genskabe« |
| retention (sletning) | sletteregel / slettefrist | |
| tag | mærke | om system- og etiketmærker i hele Nextcloud. *tag* bevares om opmærkning (HTML-, BBCode-tags), NFC- og Git-tags |
| label (feltnavn) | etiket | |
| team | team | *team-mappe, team-navn*; ikke »hold« |
| activity stream | aktivitetslisten / dine aktiviteter | ikke »aktivitetsstrøm« |
| stream | stream | aldrig »strøm«; *streame* |
| slide / slideshow | slide / slideshow | aldrig »dias«/»diasshow« |

### 5.3 Apps

| Engelsk | Dansk | Bemærkning |
|---|---|---|
| message (Mail) | besked | |
| delegate / snooze / composer | stedfortræder / udsæt / skrivevindue | Mail |
| unsubscribe | afmeld | |
| wildcard | jokertegn | |
| merge contacts | flette kontakter | |
| encoded | kodet | ikke »krypteret« |
| event / appointment | begivenhed / aftale | Kalender: *aftale* er bookingfunktionen |
| room (Kalender) | lokale | Talk-rum er noget andet |
| slot / seat | tidspunkt / plads | |
| board / card (Deck) | tavle / kort | *Deck-kort* |
| done / completed | færdig / fuldført | |
| To Do / In Progress / Done | Skal gøres / I gang / Færdig | kanbanlister; to-do item = opgavepunkt |
| poll / option / vote | afstemning / valgmulighed / stemme | |
| radio button | radioknap | |
| collective (indhold) | arbejdsområde | kort form *område*, hvor pladsen er trang; appen hedder *Collectives* |
| whiteboard canvas | tegnefladen / whiteboard-skabelon | aldrig »lærred« |
| sticker | mærkat | |
| signature | underskrift / signatur | *underskrift*, når en person skriver under; *signatur* om den kryptografiske og om forum-signaturer |
| envelope (LibreSign) | kuvert | |
| voice message / missed call | talebesked / ubesvaret opkald | Talk |
| ban | udelukke | |
| Recording consent | Samtykke til optagelse | |
| date range | datointerval | ét ord |
| Privacy policy | Privatlivspolitik | |
| Legal notice / Imprint | Juridiske oplysninger | |
| tray / system tray | meddelelsesområdet | Windows' eget ord |
| command-line options | parametre | |
| keychain | nøglering | |
| network mask | Netmaske | |

### 5.4 Tekniske termer, der står på engelsk

Fagfolk kender dem i den engelske form, og en oversættelse gør dem sværere at genkende:

*Basic Auth, CSS stylesheet, WebDAV-interfacet, tenant (tenant-id), realm, repository (repositories), bitrate, raw, user agent, reverse proxy, header (headere, Headernavn), High-performance backend, Streamable HTTP, Completions/Chat completions (API-navne), plugin.*

## 6. Kilder og opslagsværker

Agenten slår op i disse kilder, før den foreslår et ord, og nævner kilden i noten. Rækkefølgen er prioriteret: tabellen i afsnit 5 og de eksisterende godkendte danske Nextcloud-tekster går forud for alt andet.

### 6.1 Nextcloud

* [Translations i udviklermanualen](https://docs.nextcloud.com/server/latest/developer_manual/basics/translations.html): tegnsætning, ellipse og pladsholdere.
* [Translation knowledge (wiki på help.nextcloud.com)](https://help.nextcloud.com/t/translation-knowledge-valid-for-the-entire-nextcloud-project-wiki/51550).
* De eksisterende danske oversættelser i Transifex og i appenes `l10n/da.json`.

### 6.2 Stilguider og platformenes egen ordlyd

* **Microsoft:** [Danish Style Guide og Microsoft Terminology](https://learn.microsoft.com/globalization/reference/microsoft-style-guides). Grundlaget for den generelle stil (bydeform, store bogstaver, hele sætninger i fejlbeskeder) og for tekster, der handler om Windows. Ved kontorprogrammernes termer: den danske brugerflade i Word, Excel og PowerPoint.
* **Apple:** de danske lokaliseringsglosser for macOS og iOS (developer.apple.com, Downloads, søg på »glossary«). Facit for tekster, der handler om macOS og iOS.
* **Google:** Androids egne danske systemtekster ([AOSP `values-da`](https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/core/res/res/values-da/strings.xml)). Facit for tekster, der handler om Android.

### 6.3 Dansk sprog

* **[Retskrivningsordbogen](https://ro.dsn.dk/)** (Dansk Sprognævn): stavning, orddeling, sammenskrivning og bindestreg. Den kan også slås op maskinelt (`https://search.dsn.dk/api/?source=ro&search=<ord>`, kun opslagsord).
* **[Den Danske Ordbog](https://ordnet.dk/ddo)** som supplement: betydning og brug.
* **Lande- og sprognavne:** [Unicode CLDR](https://cldr.unicode.org/) for dansk (`da`), fx via Pythons `babel`.

### 6.4 Fagområder

* **Matematik og formler:** [IMADA's engelsk-danske matematiske ordbog, Syddansk Universitet](https://imada.sdu.dk/~chdj/ordbog_en_da.php). SDU's kursusbeskrivelser i Odin kan bekræfte, hvordan et fagudtryk bruges i undervisningen.
* **Skat og moms:** [Skattestyrelsens Juridiske vejledning](https://info.skat.dk/) (fx *omvendt betalingspligt*, *0-sats*).
* **Andre fagområder:** den danske myndigheds eller fagmiljøets egen terminologi går forud for en ordret oversættelse.

## 7. Arbejdsgang

1. **Slå op, før du foreslår.** Søg kildeteksten og nøgleordene i de andre danske oversættelser (`da.json` i de andre apps). Findes ordet allerede godkendt, bruges det. Ellers bruges kilderne i afsnit 6.
2. **Se familien omkring strengen.** Søsterstrenge med samme nøgleprefiks skal bruge samme ord og form.
3. **Uklar kilde: læs koden.** Hvor bruges strengen? Er det en knap, en overskrift eller en fejlbesked? Skriv aldrig »oversat ordret« i noten. Skriv, hvad koden viser.
4. **Referencesprog:** tysk og svensk ved siden af. Hvis det er uklart, om ordet er en kommando eller et navneord, afgør russisk ofte sagen. Tysk har egne fejl, så flertallet af sprog er ikke en dommer i sig selv.
5. **Læs hele teksten**, ikke kun det ord, der skal ændres. En propagering uden gennemlæsning løfter ikke kvaliteten.
6. **Noten skal bære udfaldet.** Skriv, hvad der er valgt og hvorfor, ikke et åbent spørgsmål.

## 8. Rettelse af eksisterende oversættelser

1. **Hent den aktuelle tekst** fra Transifex, før der ændres noget. Er fejlen allerede rettet, eller har en anden ændret teksten, ændres intet.
2. **Ret kun det, der er besluttet**, og fejl i **samme** streng. Andre strenge omskrives ikke i forbifarten.
3. **Overlevering:** hver ændring vises med gammel tekst, ny tekst og begrundelse. Agentens forslag godkendes først af et menneske.

## 9. Det afgør agenten ikke

Nye termer, som ikke står ovenfor, og ord med flere mulige oversættelser (fx *reporter*, *origin*) foreslår agenten med en begrundelse og et alternativ. Et menneske træffer beslutningen, og den skrives derefter ind i tabellen i afsnit 5.

Flertallet i en app eller i Transifex afgør ikke et termvalg alene. Konkurrerer to ord, så foreslår agenten ét med begrundelse og nævner det andet.
