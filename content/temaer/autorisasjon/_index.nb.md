---
id: 6ba6d957-f1ce-4f3c-af71-65a6e991646f
title: "Autorisasjon ved deling av data: sentral forvaltning, lokal beslutning"
linkTitle: "Autorisasjon"
description: "Forslag til en lagdelt modell for autorisasjon når fagsystemer, også SaaS, henter data fra offentlige og private datakilder. Altinn forvalter fullmakter, avtaler og samtykker. Datakilden beslutter og håndhever."
weight: 50
status: Tidlig utkast
lastmod: 2026-12-03T02:59:59+01:00
last_editor: Erik Hagen

---

> **Utkast 1, 3. desember 2026.** Bygger på Tor Arild Sunnevågs forslag «Altinn som autorisasjonsnav for integrasjoner mot offentlige og private datakilder og SaaS» (rev. 17, 2. desember 2026). Skrevet av Erik Hagen (Digdir) med Claude. Ikke behandlet i noe organ.
>
> Påstander er merket **[V]** (kontrollert mot kilde), **[A]** (antakelse) eller **[G]** (gjetning eller hypotese). Merkingen fjernes eller gjøres om til kildehenvisninger før dokumentet sendes bredt.

## Sammendrag for ledelsen

### Problemet

Når et fagsystem i en kommune eller statlig virksomhet skal hente opplysninger fra en annen virksomhet, bygges koblingen i dag som et eget prosjekt. Partene må hver gang bli enige om API, sikkerhet, hvordan avtalen skal sjekkes og hvordan innbyggerens samtykke dokumenteres. Antallet koblinger vokser som *fagsystemer × datakilder*. Det gir høye byttekostnader, høye terskler for nye leverandører og ulik og lite etterprøvbar kontroll. Når koblingene mangler, må innbyggeren selv hente utskrifter og ta dem med seg.

Behovet er ikke nytt. NAV og kommunene skisserte i 2019 en løsning for gjeldsrådgivning der rådgiveren skulle hente data fra mange kilder med innbyggerens samtykke i Altinn [V]. Sju år senere er inkassoopplysningene fortsatt ikke på plass.

### Forslaget

Vi foreslår **én standardisert måte å styre tilgang på**, bygget på fellesløsninger som finnes, men delt i lag med tydelig ansvar:

- **Altinn forvalter** hvem som kan opptre for hvem (fullmakter, tilgangspakker og systembrukere), hvilke virksomheter som har avtale med datakilden (tilgangslister) og innbyggerens samtykker. Altinn er tillitsankeret.
- **Konsumenten oppgir formål og grunnlag ved hvert oppslag,** og hvem som står bak: person, system og organisasjon.
- **Datakilden beslutter og håndhever.** Den kombinerer fullmakt og avtale fra Altinn med formål, grunnlag og hvilke data og hvilken person oppslaget gjelder. Datakilden eier den endelige tilgangskontrollen, slik Altinns egen modell forutsetter [V].
- **Dataene går direkte** fra datakilden til konsumenten, ikke gjennom Altinn eller et annet nav.

Ved hvert oppslag skal tre spørsmål besvares:

1. **Hvem handler, og for hvem?** Svaret forvaltes i Altinn.
2. **Har virksomheten avtale eller rett til denne datatjenesten?** Svaret forvaltes i Altinn (tilgangsliste) og etter hvert som maskinlesbare avtalevilkår.
3. **Er akkurat dette oppslaget lov,** for denne personen, dette formålet og denne saken, og hvilke data kan utleveres? Svaret gis av datakilden.

Kortversjonen er: **standardisert integrasjon, men ikke grovere tilgang.**

### Hva modellen tilfører

Sammenlignet med å bruke Altinn som eneste kontrollpunkt gir modellen fire ting:

- **Formål og grunnlag følger hvert oppslag.** Det trengs når samme kilde har flere konsumenter med ulike formål, for eksempel kommunen, NAV og Digitalt dødsbo.
- **Sikkerheten følger dataene.** Data tilbys som avgrensede dataprodukter med delingsbetingelser som kan leses maskinelt. Det er samme retning som Forsvarets målbilde for datasentrisk arkitektur og NATOs referansearkitektur [V].
- **Tjenestene virker også når sentrale tjenester er nede,** innenfor en definert frist og etter regler fastsatt på forhånd. Tjenestenektangrepene mot Digdirs fellesløsninger sommeren 2026 viste at dette må planlegges [V].
- **Sporbarhet hos begge parter** og innsyn for innbyggeren, uten at det bygges opp en ny sentral samling av opplysninger om hvem som slår opp hvem.

### Hva forslaget ikke er

- Ikke et datanav. Fagdata går ikke gjennom Altinn.
- Ikke en ny plattform. Modellen bruker Maskinporten, ID-porten og Altinn Autorisasjon, og legger til krav til konsumenter og datakilder.
- Ikke et krav om at alt må være på plass fra start. Modellen innføres gradvis, og de strengeste kravene gjelder først for de mest følsomme opplysningene.

### Pilot

Vi foreslår en pilot med **inkassoopplysninger i kommunal økonomisk rådgivning** (sosialtjenesteloven § 17), i to trinn:

1. **Trinn 1:** fullmakt, avtale og samtykke med dagens Altinn-mekanismer.
2. **Trinn 2:** formål og grunnlag per oppslag, med flere konsumenter av samme kilde (kommunen, NAV og eventuelt Digitalt dødsbo), og logging hos begge parter.

### Beslutninger vi ber om

> Utkast. Formuleringene må avstemmes med KS, KS Digital og Digdir.

- **KS og KS Digital:** stille seg bak modellen som retning for kommunesektoren, eie piloten og arbeidet med en felles API-spesifikasjon for gjelds- og inkassoopplysninger.
- **Digdir:** avklare om private virksomheter kan være tjenesteeiere i Altinn, om formål og andre egne attributter kan brukes i Altinns tilgangsbeslutninger, og hvordan Altinn kan støtte lokal beslutning og en definert nedgradert modus.
- **I fellesskap:** få en juridisk vurdering av behandlingsgrunnlag og utleveringsgrunnlag før piloten starter.
- **Datakilde og fagsystemleverandør:** delta i piloten med noen få kommuner og NAV-kontorer.

## Leseveiledning

| Kapittel | Innhold | For hvem | Status |
|---|---|---|---|
| [01 Problem og behov](01-problem-og-behov/) | Dagens situasjon, gevinster per aktør, historikk fra 2019 | Ledelse | Ikke skrevet |
| [02 Prinsipper](02-prinsipper/) | Tolv prinsipper modellen bygger på | Ledelse og arkitekter | Utkast 1 |
| [03 Lagmodell](03-lagmodell/) | Seks lag, roller og ansvar, flyten i ett oppslag | Arkitekter | Utkast 1 |
| [04 Altinn Autorisasjon](04-altinn-autorisasjon/) | Hva Altinn gir, og Altinns rolle i modellen | Arkitekter | Ikke skrevet |
| [05 Datasentrisk og kontekstbasert tilgang](05-datasentrisk-og-kontekst/) | Dataprodukter, merking, formål per oppslag, FDSA og NATO DCRA | Arkitekter | Ikke skrevet |
| [06 Robusthet](06-robusthet/) | Nedgradert modus, erfaringer fra 2026, X-Road og Dataspace Protocol | Arkitekter og drift | Ikke skrevet |
| [07 Tillit og dataromsamarbeid](07-tillit-og-dataromsamarbeid/) | Tillitsrammeverk, private aktører, EU-sporet, logging | Arkitekter og jurister | Ikke skrevet |
| [08 Pilot: gjeldsrådgivning](08-pilot-gjeldsraadgivning/) | Piloten i to trinn, juridiske forhold | Pilotteam | Ikke skrevet |
| [09 Alternativer](09-alternativer/) | Alternativene vurdert likt | Ledelse | Ikke skrevet |
| [10 KI-agenter](10-ki-agenter/) | Overordnet, med henvisning til fordypning | Arkitekter | Ikke skrevet |
| [11 Veikart og beslutninger](11-veikart-og-beslutninger/) | Faser, beslutningsporter, hvem eier hva | Ledelse | Ikke skrevet |
| [12 Åpne spørsmål](12-aapne-spoersmaal/) | Til Altinn-teamet, juridisk og piloten | Alle | Ikke skrevet |

**Har du bare ti minutter:** Les sammendraget over og prinsippene i kapittel 02.

## Begreper i korthet

| Begrep | Betydning her |
|---|---|
| Konsument | Virksomheten som henter data, for eksempel en kommune, og fagsystemet den bruker |
| Datakilde | Virksomheten som har dataene og tilbyr dem gjennom et API. Kan være offentlig eller privat. I Altinn kalles den tjenesteeier eller ressurseier |
| Oppslag | Ett kall fra konsumenten til datakilden |
| PEP | Håndhevingspunkt (Policy Enforcement Point): stedet der et oppslag slippes gjennom eller stoppes |
| PDP | Beslutningspunkt (Policy Decision Point): tjenesten som vurderer regler og svarer ja eller nei |
| PIP | Informasjonspunkt (Policy Information Point): kilde til opplysninger som beslutningen trenger, for eksempel fullmakter |
| Dataprodukt | Et avgrenset og beskrevet datasett eller en datatjeneste, med vilkår for deling og bruk |
| Nedgradert modus | Forhåndsdefinert måte å drive videre på når sentrale tjenester er utilgjengelige |
