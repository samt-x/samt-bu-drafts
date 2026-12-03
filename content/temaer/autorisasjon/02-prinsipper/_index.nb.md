---
id: 289a2dfb-0193-40f7-a662-456a647db2e9
title: "Prinsipper"
linkTitle: "02 Prinsipper"
description: "Tolv prinsipper for autorisasjon ved deling av data mellom virksomheter."
weight: 20
status: Tidlig utkast
lastmod: 2026-12-03T02:59:59+01:00
last_editor: Erik Hagen

---

> **Utkast 1, 3. desember 2026.** [V] = kontrollert mot kilde, [A] = antakelse, [G] = gjetning eller hypotese.

Prinsippene beskriver hvordan modellen skal virke, uavhengig av hvilke produkter som brukes. De første fire handler om ansvar, de neste fire om hva en tilgangsbeslutning skal bygge på, og de siste fire om drift, innsyn og innføring.

## Oversikt

| Nr. | Prinsipp | Kort sagt |
|---|---|---|
| **Ansvar** | | |
| 1 | Kontroll og data skilles | Fagdata går direkte fra kilden til konsumenten |
| 2 | Sentral forvaltning, lokal beslutning | Fullmakter og avtaler forvaltes sentralt; oppslaget avgjøres hos kilden |
| 3 | Datakilden eier den endelige kontrollen | Ingen fellesløsning avgjør alene om et oppslag er lov |
| 4 | Hvert spørsmål har sin eier | Fullmakt, avtale og kontekst vurderes der kunnskapen finnes |
| **Beslutningsgrunnlag** | | |
| 5 | Formål og grunnlag følger hvert oppslag | Samme kilde, ulike formål, ulike regler |
| 6 | Hele kjeden er synlig | Person, system og organisasjon, etter hvert også agent |
| 7 | Sikkerheten følger dataene | Dataprodukter med delingsbetingelser som kan leses maskinelt |
| 8 | Standardisert integrasjon, men ikke grovere tilgang | Lik teknisk løsning gir ikke bredere fullmakter |
| **Drift, innsyn og innføring** | | |
| 9 | Definert nedgradert modus | Tjenesten virker videre etter forhåndsbestemte regler når sentrale tjenester faller ut |
| 10 | Sporbarhet hos begge parter | Logg hos konsument og kilde, innsyn for innbyggeren |
| 11 | Gradvis innføring etter følsomhet | Strengest krav først der dataene er mest følsomme |
| 12 | Åpne standarder og europeisk samvirke | Bygg på standarder som virker over landegrenser og sektorer |

## Ansvar

### 1 Kontroll og data skilles

**Prinsipp:** Tilgangskontrollen standardiseres og kan bruke felles tjenester. Fagdataene går direkte fra datakildens API til konsumenten.

**Begrunnelse:** Et datanav gjør fellesløsningen til databehandler for fagdata, til en flaskehals for volum og oppetid, og til et konsentrert mål for angrep. Datakilden beholder kontrollen over sitt eget API og sin egen datamodell. Prinsippet er hentet fra Tor Arild Sunnevågs forslag og videreføres uendret.

**Konsekvens:** Samhandlingsløsninger som henter og sender fagdata, for eksempel en løsning bygget i Altinn Studio, er konsumenter i modellen. De er ikke en del av kontrollen, og de må følge de samme reglene som andre konsumenter.

### 2 Sentral forvaltning, lokal beslutning

**Prinsipp:** Fullmakter, avtaler og samtykker forvaltes ett sted, slik at de er like for alle og kan ses og trekkes tilbake ett sted. Beslutningen om det enkelte oppslaget tas hos datakilden, på grunnlag av det som forvaltes sentralt og det kilden selv vet.

**Begrunnelse:** Sentral forvaltning gir én sannhet om hvem som kan opptre for hvem, og ett sted der innbyggeren ser samtykkene sine. Lokal beslutning gir robusthet og gjør det mulig å bruke kontekst som bare finnes hos partene. Det samme grepet finnes i Forsvarets målbilde for datasentrisk arkitektur (FDSA), der regler vedtas sentralt og håndheves lokalt [V], og i X-Road, der hver tjenestetilbyder forvalter tilgangen til sine tjenester [V].

**Konsekvens:** «Lokal beslutning» betyr ikke at hver datakilde må lage sin egen fullmaktsløsning. I normal drift kan datakilden fortsatt spørre Altinns beslutningspunkt om fullmakt og avtale. Prinsippet betyr at den samlede beslutningen ligger hos kilden, og at kilden kan beslutte videre i en periode uten svar fra sentrale tjenester (prinsipp 9). Kapittel 03 beskriver variantene.

### 3 Datakilden eier den endelige kontrollen

**Prinsipp:** Datakilden, som tjenesteeier, har ansvaret for at et oppslag er lovlig, og den håndhever beslutningen i sitt eget API.

**Begrunnelse:** Altinn sier selv at tjenesteeier er ansvarlig for ressursen, reglene og den endelige tilgangskontrollen, og at Altinns beslutningspunkt gir et svar som den kallende tjenesten håndhever [V]. Datakilden har også taushetsplikten og utleveringsansvaret for sine data. Fellesløsninger kan gi beslutningsgrunnlag, men ikke overta det rettslige ansvaret.

**Konsekvens:** Dokumentet beskriver ikke Altinn som instansen som «avgjør om oppslaget er lov». Altinn svarer på om fullmakt, avtale og samtykke foreligger. Datakilden avgjør om oppslaget kan gjennomføres.

### 4 Hvert spørsmål har sin eier

**Prinsipp:** En tilgangsbeslutning svarer på flere spørsmål. Hvert spørsmål vurderes av den som har kunnskapen og ansvaret.

| Spørsmål | Hvem vet svaret | Mekanisme i dag |
|---|---|---|
| Har klienten lov til å bruke API-et? | Maskinporten | Scope [V] |
| Hvem handler, og for hvem? | Altinn | Systembruker, tilgangspakke, enkelttjeneste, rolle [V] |
| Har virksomheten avtale med kilden? | Datakilden, forvaltet i Altinn | Tilgangsliste [V] |
| Har innbyggeren samtykket? | Innbyggeren, forvaltet i Altinn | Samtykke og samtykke-token [V] |
| Til hvilket formål, i hvilken sak, og hvem i virksomheten spør? | Konsumenten | Mangler som standard [A] |
| Hvilke data kan utleveres for dette formålet om denne personen? | Datakilden | Lokalt og ulikt hos hver kilde [A] |

**Begrunnelse:** Altinn Autorisasjon er finmasket når det gjelder representasjon og rettigheter [V]. Opplysninger om sak, formål og saksbehandler finnes bare hos konsumenten, og kunnskap om dataene og delingsbetingelsene finnes bare hos kilden. Ingen enkelt tjeneste kan svare på alt.

**Konsekvens:** Modellen skiller mellom tre nivåer av granularitet og seks lag (kapittel 03).

## Beslutningsgrunnlag

### 5 Formål og grunnlag følger hvert oppslag

**Prinsipp:** Konsumenten oppgir formål og rettslig grunnlag (samtykke eller hjemmel) i hvert oppslag. Datakilden vurderer oppslaget mot dette.

**Begrunnelse:** Samme datakilde betjener ofte flere konsumenter med ulike formål og grunnlag. Inkassoopplysninger kan for eksempel brukes i kommunal gjeldsrådgivning (samtykke), av NAV og i Digitalt dødsbo (trolig hjemmel, ikke samtykke) [A]. En tilgangsliste sier at virksomheten har avtale, men ikke hva oppslaget skal brukes til. Personvernforordningen krever at formålet er bestemt og at det ikke behandles mer enn nødvendig [V].

**Konsekvens:** Formål og grunnlag sendes på en standardisert måte. Det kan gjøres med OAuth Rich Authorization Requests (`authorization_details`, RFC 9396), som Maskinporten allerede bruker for systembruker [V]. Formålene beskrives med felles begreper, slik at kilden kan tolke dem maskinelt.

### 6 Hele kjeden er synlig

**Prinsipp:** Datakilden skal kunne se hvem som står bak et oppslag: personen eller agenten som utløste det, systemet som utførte det og organisasjonen det skjer på vegne av.

**Begrunnelse:** Systembruker er bevisst laget for å identifisere systemet og organisasjonen, ikke personen. Altinn sier at offentlige tjenester ikke vil kjenne identiteten til personen bak programvaren når systembruker brukes [V], og at sluttbrukersystemet selv kontrollerer personens rettigheter lokalt [V]. Det er riktig for automatisert innrapportering. Ved oppslag i taushetsbelagte personopplysninger betyr det at kontrollen på personnivå flyttes inn i leverandørens applikasjon, og at kilden ikke kan logge hvem som faktisk spurte [A].

**Konsekvens:** For oppslag i følsomme opplysninger skal personen eller agenten bak følge med, for eksempel med token exchange og `act`-claim (RFC 8693), som viser hvem som handler på vegne av hvem [V for standarden]. Identiteten kan pseudonymiseres overfor kilden når det er nok at konsumenten kan føre den tilbake til en person [A].

### 7 Sikkerheten følger dataene

**Prinsipp:** Data deles som avgrensede dataprodukter med beskrevne delingsbetingelser: hvilke data, til hvilke formål, på hvilket grunnlag og med hvilke vilkår for bruk etter utlevering. Betingelsene kan leses og håndheves maskinelt («policy som kode»).

**Begrunnelse:** Når tilgangen bare knyttes til et API, beskytter den dataene ved utlevering, men ikke etterpå. FDSA krever at sikkerhet og rettighetsstyring knyttes til dataobjektet gjennom hele livssyklusen, at data merkes maskinelt og at tilgang gis ut fra attributter vurdert mot dataenes delingsbetingelser [V]. NATO DCRA har tilsvarende tjenester for merking og datatilgang [V]. I sivil forvaltning handler merkingen mindre om gradering og mer om personvernkategorier, taushetsplikt og hvilket grunnlag som gjelder [A].

**Konsekvens:** Datakilden beskriver dataproduktene sine og delingsbetingelsene for dem. Konsumenten forplikter seg til bruksvilkårene, og vilkårene følger dataene. Merkingen starter enkelt, med datakategori og delingsbetingelser per dataprodukt, og blir finere der behovet er størst.

### 8 Standardisert integrasjon, men ikke grovere tilgang

**Prinsipp:** Det skal være enkelt for leverandører å koble seg på én gang og betjene mange kunder. Det skal ikke føre til bredere eller mer varige fullmakter enn oppgaven krever.

**Begrunnelse:** Målet om å bruke leverandørmarkedet effektivt er legitimt: lavere byttekostnader, flere leverandører og mindre manuell innhenting. Det trekker likevel mot stående fullmakter på systemnivå og brede tilgangspakker. Digdirs veiledning for å knytte tilgangspakker til tjenester sier «heller en for mye enn en for lite» [V]. Det er et rimelig valg for skjematjenester, men et svakt grunnlag for tilgang til følsomme personopplysninger [A].

**Konsekvens:** Integrasjonen standardiseres (token, beslutningsgrunnlag, API-spesifikasjon per fagområde). Tilgangen avgrenses av formål, sak og dataprodukt ved hvert oppslag, ikke bare av fullmakten.

## Drift, innsyn og innføring

### 9 Definert nedgradert modus

**Prinsipp:** Hver datakilde og hver konsument vet på forhånd hva som skjer når Maskinporten, ID-porten eller Altinn er utilgjengelig: hvor lenge den kan drive videre på bufrede bevis og regler, og om hver dataklasse skal stenges (fail-closed) eller ha nødtilgang med etterkontroll.

**Begrunnelse:** Digdirs fellesløsninger ble rammet av tre tjenestenektangrep i juni og august 2026. Maskinporten var berørt i alle tre [V]. En modell der hvert oppslag krever svar fra sentrale tjenester, stopper når disse stopper. X-Road har en innebygd frist for drift uten sentral konfigurasjon [V], og FDSA krever lokal, signert policy-cache ved brutt samband [V]. Nedgradert modus gir mindre ferske beslutninger, men ikke nødvendigvis svakere beskyttelse [A].

**Konsekvens:** Bevis for fullmakt, avtale og samtykke er signerte og tidsavgrensede, slik at de kan kontrolleres lokalt. Fristen for lokal drift og regelen per dataklasse inngår i delingsbetingelsene. Kapittel 06 utdyper dette.

### 10 Sporbarhet hos begge parter

**Prinsipp:** Både konsument og datakilde logger hvert oppslag med en felles korrelasjons-ID og hele kjeden (person, system, organisasjon, formål). Innbyggeren kan se hvem som har hentet hvilke opplysninger om henne, og hvorfor.

**Begrunnelse:** Logging hos begge parter gjør det mulig å etterprøve hendelser, også i nedgradert modus. IDSA-regelboken beskriver logging hos begge parter, med minst to kopier knyttet sammen med korrelasjons-ID [V]. En sentral logg over alle beslutninger samler samtidig metadata om hvem som slår opp hvem. Det er i seg selv sensitive opplysninger [A].

**Konsekvens:** Den sentrale loggen er ikke nødvendig for beslutningen og skal ikke bli et nytt sentralt register. Innbyggerens innsyn kan bygges ved at partenes logger kan spørres på en standardisert måte, i stedet for at alt samles ett sted [A].

### 11 Gradvis innføring etter følsomhet

**Prinsipp:** Modellen innføres i trinn. Fullmakt og avtale (dagens Altinn-mekanismer) er grunnmuren. Formål per oppslag, synlig kjede og logging hos begge parter kreves først for de mest følsomme opplysningene.

**Begrunnelse:** Ikke alle oppslag trenger samme kontroll, og få virksomheter klarer full attributtbasert styring på dataobjektnivå med en gang [A]. Smale dataprodukter knyttet til tilgangspakker eller enkelttjenester er et godt overgangsgrep. De løser likevel ikke spørsmålet om hvilken person dataene gjelder, og det spørsmålet er avgjørende for taushetsbelagte personopplysninger [A].

**Konsekvens:** Datakilden klassifiserer dataproduktene sine. Klassifiseringen bestemmer hvilke lag i modellen som kreves.

### 12 Åpne standarder og europeisk samvirke

**Prinsipp:** Modellen bygger på åpne, internasjonale standarder og skal kunne virke sammen med europeiske løsninger for identitet og datadeling.

**Begrunnelse:** Norske fellesløsninger bruker i dag nasjonale varianter, for eksempel systembruker og samtykke-token [V]. EU bygger opp lommebøker for personer og virksomheter: Norge planlegger å innføre identitetslommeboken innen 2030 [V], og EUs råd vedtok sin forhandlingsposisjon om europeiske virksomhetslommebøker 9. juni 2026 [V]. For datadeling er Dataspace Protocol (versjon 2025-1) stabil og er til behandling som ISO/IEC-standard [V]. Private datakilder og leverandører vil møte disse standardene også utenfor Norge [A].

**Konsekvens:** Tokenformater, kontekst og delingsbetingelser uttrykkes med etablerte standarder: OAuth 2.0 med RAR og token exchange, XACML eller tilsvarende for policy, ODRL for avtalevilkår og verifiserbare attester for bevis. Modellen skal kunne kobles til EUDI-lommeboken og virksomhetslommeboken når de kommer.

## Forholdet til Digdirs arkitekturprinsipper

| Digdirs prinsipp | Hvordan modellen støtter det | Prinsipper her |
|---|---|---|
| 1 Ta utgangspunkt i brukernes behov | Innbyggeren slipper manuell innhenting og får innsyn | 10 |
| 2 Planlegg for endring | Leverandørbytte endrer en fullmakt; gradvis innføring | 1, 11 |
| 3 Sørg for etterlevelse av regelverk | Formål, grunnlag og delingsbetingelser vurderes ved hvert oppslag | 3, 5, 7 |
| 4 Del og gjenbruk data | Data hentes fra kilden som dataprodukter | 1, 7 |
| 5 Del og gjenbruk løsninger | Bygger på Maskinporten, ID-porten og Altinn | 2, 4 |
| 6 Lag digitale løsninger som støtter samhandling | Standardisert integrasjon og felles begreper for formål | 8, 12 |
| 7 Sørg for tillit til oppgaveløsningen | Synlig kjede, sporbarhet hos begge parter, robusthet | 6, 9, 10 |

## Den sterkeste innvendingen

**Prinsippene gjør løsningen mer krevende enn behovet.** Altinn finnes og er i drift, og alle fagsystemleverandører må uansett ta i bruk systembruker og tilgangspakker i 2026 [V]. Tilgangspakker kombinert med smale ressurser og tjenesteeierens egen kontroll kan være godt nok i de fleste tilfeller. Krav om formål per oppslag, synlig person og logging hos begge parter gir mer arbeid for leverandørene, flere personopplysninger i token og logger og et svakere argument for rask standardisering, som var hele poenget [A].

**Svar:** Innvendingen gjelder for mange oppslag, og derfor er prinsipp 11 med. Den holder ikke der det avgjørende er hvilken person dataene gjelder og hvorfor de hentes, som i gjeldsrådgivning. Der vil en løsning som bare kjenner organisasjon og system, enten gi for bred tilgang eller flytte kontrollen inn i hver leverandørs applikasjon, der den er vanskelig å etterprøve. Prinsippene setter retningen. Innføringen kan likevel starte smalt.
