---
id: eb02ce7e-ffa7-4f9a-8e4d-53251d772b88
title: "Lagmodell, roller og ansvar"
linkTitle: "03 Lagmodell"
description: "Seks lag for autorisasjon ved deling av data, hvem som har hvilken rolle, og hvordan ett oppslag går gjennom lagene."
weight: 30
status: Tidlig utkast
lastmod: 2026-12-03T02:59:59+01:00
last_editor: Erik Hagen

---

> **Utkast 1, 3. desember 2026.** [V] = kontrollert mot kilde, [A] = antakelse, [G] = gjetning eller hypotese.

## Hvorfor en lagmodell

En tilgangsbeslutning ved deling av data svarer på flere spørsmål samtidig (prinsipp 4). Lagmodellen deler beslutningen opp, slik at det er tydelig hvem som svarer på hva, hvilke mekanismer som finnes i dag og hva som mangler. Den er ikke en beskrivelse av et nytt system. De fleste byggeklossene finnes allerede.

## Tre nivåer av granularitet

Mye av diskusjonen om «grovkornet» og «finkornet» tilgang handler om at ordene betyr ulike ting. Det hjelper å skille tre nivåer:

| Nivå | Hva styres | Hvem gjør det i dag | Eksempel fra gjeldsrådgivning |
|---|---|---|---|
| **1 Tilgang til API** | Om klienten får kalle API-et i det hele tatt | Maskinporten (scope) [V] | Kommunens fagsystem kan kalle datakildens API |
| **2 Representasjon og rettighet** | Om personen eller systembrukeren har rett til en handling på en ressurs for en part, gjennom rolle, tilgangspakke, enkelttjeneste, tilgangsliste eller samtykke | Altinns beslutningspunkt [V] | Systembrukeren til kommune Y kan lese ressursen «inkassoopplysninger» for innbygger X, som har samtykket |
| **3 Kontekst og data** | Formål, sak, hvilken person i systemet som spør, hvilke dataelementer, datakategori, bruk etter utlevering | Hos konsumenten og datakilden, ulikt og lite standardisert [A] | Bare rådgiveren som har saken, bare til gjeldsrådgivning, ikke lagret ut over saken |

Altinn beskriver Maskinporten som grovkornet og systembruker som en utvidelse med finkornet tilgangsstyring kontrollert i Altinns beslutningspunkt [V]. Altinn er altså finmasket på nivå 2. Nivå 3 er ikke dekket av Altinn i dag, og det er heller ikke opplagt at det bør være det: opplysningene som trengs, finnes hos partene [A].

## Seks lag

Nivåene sier *hva slags* spørsmål som stilles. Lagene sier *hvem som gjør hva*.

| Lag | Spørsmål | Mekanisme i dag | Rolle | Retning |
|---|---|---|---|---|
| **1 Identitet og tillit** | Hvem er virksomheten, systemet og personen? | Maskinporten og ID-porten [V] | Digdir | Etter hvert EUDI-lommebok og virksomhetslommebok; agenter som egne aktører |
| **2 Representasjon og rettighet** | Hvem kan opptre for hvem, og på hvilken ressurs? | Systembruker, tilgangspakker, enkelttjenester, roller, klientforhold, vergemål [V] | Altinn forvalter og beslutter; virksomheten og innbyggeren delegerer | Signerte, tidsavgrensede bevis som kan kontrolleres lokalt |
| **3 Avtale og samtykke** | Har virksomheten avtale med kilden? Har innbyggeren samtykket? | Tilgangsliste og samtykke i Altinn [V] | Datakilden eier avtalen, innbyggeren samtykket; Altinn forvalter | Maskinlesbare avtalevilkår (for eksempel ODRL) knyttet til dataprodukter |
| **4 Kontekst og formål** | Til hvilket formål, på hvilket grunnlag, i hvilken sak, og hvem spør? | Ingen felles mekanisme [A] | Konsumenten oppgir | Formål og grunnlag i `authorization_details` (RFC 9396), kjeden i `act`-claim (RFC 8693) |
| **5 Beslutning og håndheving** | Kan dette oppslaget gjennomføres, og hvilke data utleveres? | Datakildens API (PEP) med kall til Altinns beslutningspunkt for lag 2 og 3 [V] | Datakilden | Policy som kode mot dataproduktenes delingsbetingelser; definert nedgradert modus |
| **6 Bruksvilkår og sporbarhet** | Hva kan dataene brukes til etterpå, og hvem har hentet hva? | Altinns beslutningslogg [V]; logger hos partene, ulikt [A] | Begge parter; innsyn for innbyggeren | Vilkår som følger dataene; logg hos begge parter med korrelasjons-ID; standardisert innsyn |

Lag 1 svarer til nivå 1, lag 2 og 3 til nivå 2, og lag 4 til 6 til nivå 3.

## Roller og ansvar

| Rolle | Eksempel | Ansvar i modellen |
|---|---|---|
| **Innbygger** | Personen som får gjeldsrådgivning | Gir og trekker samtykke; har innsyn i hvem som har hentet hva |
| **Konsument** | Kommunen eller NAV-kontoret | Behandlingsansvarlig for sin oppgave; delegerer til systemet; oppgir formål og grunnlag; logger |
| **Fagsystem eller SaaS** | Kommunens saksbehandlingssystem | Opptrer for konsumenten som systembruker; sender med hele kjeden; håndhever bruksvilkår i egen løsning |
| **Datakilde (tjenesteeier)** | Virksomheten som har inkassoopplysningene | Beskriver dataprodukter og delingsbetingelser; forvalter tilgangslisten; beslutter og håndhever; logger |
| **Altinn (Digdir)** | Altinn Autorisasjon | Forvalter representasjon, rettigheter, tilgangslister og samtykker; beslutningspunkt og informasjonskilde for lag 2 og 3; tillitsanker |
| **Maskinporten og ID-porten (Digdir)** | | Identitet for virksomheter, systemer og personer; utsteder token |
| **Fagfellesskap** | KS og KS Digital for kommunesektoren | Felles API-spesifikasjoner, felles begreper for formål, veiledning |
| **Tilsyn** | Datatilsynet, statsforvalteren | Etterprøver på grunnlag av partenes logger |

En SaaS-leverandør kan ha to roller: som **fagsystem** for konsumenten, eller som **datakilde** når den selv tilbyr data eller fagtjenester gjennom et API. I den andre rollen gjelder de samme kravene som for andre datakilder. Det samme gjelder samhandlingsløsninger, for eksempel en løsning bygget i Altinn Studio. Den er konsument når den henter data fra andre, og må da oppgi formål og følge bruksvilkårene som alle andre (prinsipp 1).

## Ett oppslag gjennom lagene

Eksempelet viser normal drift i gjeldsrådgivning, med samtykke som utleveringsgrunnlag hos datakilden. Kommunens eget behandlingsgrunnlag er oppgaven etter sosialtjenesteloven § 17 (kapittel 08).

{{< mermaid >}}
sequenceDiagram
    autonumber
    actor I as Innbygger
    actor R as Rådgiver
    participant F as Fagsystem (kommunen)
    participant MP as Maskinporten
    participant A as Altinn Autorisasjon
    participant K as Datakilde (PEP og PDP)

    Note over I,A: Gjort på forhånd: kommunen har gitt systembruker til fagsystemet,<br/>og datakilden har kommunen på tilgangslisten
    I->>A: Samtykker til utlevering for gjeldsrådgivning (ID-porten)
    R->>F: Åpner saken og ber om inkassoopplysninger
    F->>MP: Ber om token med systembruker, samtykke,<br/>formål, grunnlag og saksbehandler (pseudonym)
    MP-->>F: Signert, tidsavgrenset token
    F->>K: Oppslag med token og korrelasjons-ID
    K->>A: Fullmakt og tilgangsliste i orden? (lag 2 og 3)
    A-->>K: Permit / Deny
    K->>K: Vurderer formål, grunnlag og dataprodukt (lag 4 og 5)
    K-->>F: Data som formålet tillater, med bruksvilkår
    K->>K: Logger med korrelasjons-ID (lag 6)
    F->>F: Logger med korrelasjons-ID og viser data i saken (lag 6)
{{< /mermaid >}}

Merknader:

- Trinn 3 til 4: Maskinporten legger systembruker og samtykke i tokenet i dag [V]. At formål, grunnlag og saksbehandler kan legges inn på samme måte, er en antakelse som må avklares med Digdir [A]. Alternativet er at fagsystemet sender dem i et eget, signert element i forespørselen.
- Trinn 6 til 7: Datakilden kan i dag kalle Altinns beslutningspunkt med XACML-forespørsel [V]. Samtykke-tokenet inneholder det som trengs for å kontrollere og logge samtykket lokalt [V].
- Trinn 8: Vurderingen av formål og dataprodukt skjer hos datakilden. Det er her granulariteten på nivå 3 ligger.

## Hvor beslutningen om fullmakt og avtale tas

Prinsipp 2 kan realiseres på tre måter. De utelukker ikke hverandre, og en datakilde kan bruke ulike varianter for ulike dataprodukter.

| Variant | Hvordan | Styrker | Svakheter |
|---|---|---|---|
| **A Altinn beslutter lag 2 og 3 per kall** | Datakilden spør Altinns beslutningspunkt ved hvert oppslag og vurderer lag 4 og 5 selv | Finnes i dag [V]; tilbaketrekking virker straks | Hvert oppslag avhenger av Altinn og Maskinporten i kjøretid [V] |
| **B Kortvarig bufring hos datakilden** | Som A, men svar bufres en kort periode | Tåler korte avbrudd | Forsinker tilbaketrekking; Altinn har ikke dokumentert anbefalinger for bufring [V for at det mangler] |
| **C Lokal beslutning med Altinn som informasjonskilde** | Datakilden henter signerte øyeblikksbilder av delegeringer, tilgangslister og regler, og beslutter selv innenfor en gyldighetsfrist | Tåler lengre avbrudd; samme grep som X-Road og FDSA [V] | Krever at Altinn tilbyr slike øyeblikksbilder, noe som ikke er funnet dokumentert [G]; mer ansvar hos datakilden |

**Forslag:** Variant A er utgangspunktet og brukes i piloten. Variant B og C utredes som del av en definert nedgradert modus (kapittel 06). Hvilken variant en datakilde skal bruke, avhenger av hvor kritisk det er at tjenesten virker under avbrudd, og hvor raskt tilbaketrekking må få virkning.

## Hva finnes, og hva mangler

| Lag | Finnes i dag | Mangler eller er uavklart |
|---|---|---|
| 1 | Maskinporten og ID-porten [V] | Agenter som egne aktører; kobling til EUDI-lommeboken og virksomhetslommeboken [A] |
| 2 | Systembruker, tilgangspakker, enkelttjenester, roller, klientforhold, vergemål [V] | Tilgangspakker defineres sentralt og kan være brede [V]; instansdelegering i Altinn 3 er uavklart [V] |
| 3 | Tilgangslister og samtykke [V] | Private datakilder kan ikke være tjenesteeiere i dag [V]; avtalevilkår er ikke maskinlesbare ut over medlemskap i listen [A] |
| 4 | Ingenting felles [A] | Felles begreper for formål og grunnlag; måte å sende dem på; synlig kjede ved systembruker |
| 5 | Datakildens API med kall til Altinn [V] | Om Altinn kan bruke egne attributter som formål [A, spørsmål til Altinn]; policy som kode hos kilden; nedgradert modus |
| 6 | Altinns beslutningslogg [V] | Logg hos begge parter etter felles mønster; standardisert innsyn for innbyggeren; bruksvilkår som følger data |

## Den sterkeste innvendingen

**Seks lag gir mange steder der noe kan gå galt, og ansvaret kan pulveriseres.** Med ett sentralt kontrollpunkt er det tydelig hvem som har sagt ja. Med en lagdelt modell må hver datakilde drive en sikker beslutnings- og håndhevingsløsning, og datakildene har svært ulik sikkerhetsmodenhet. Det kan gi dårligere kontroll i praksis enn en enklere, sentral løsning [A].

**Svar:** Ansvaret ligger allerede hos datakilden, både rettslig og etter Altinns egen modell (prinsipp 3). Lagmodellen gjør ansvaret synlig i stedet for å skjule det bak et sentralt «ja». Risikoen for ulik modenhet bør møtes med felles komponenter og maler for lag 4 til 6, for eksempel en referanseimplementasjon av beslutnings- og håndhevingspunkt, og med gradvis innføring etter følsomhet (prinsipp 11). Det bør være en del av piloten.
