---
id: be54a9cb-f3ef-4fc0-85f5-5698d98ffaf5
title: "Forslag: KI-assistert semantisk påkobling av fagsystemer (inspirert av Istats SIS)"
linkTitle: KI-assistert semantisk påkobling av fagsystemer ref. Istats i Italia
weight: 10
status: Ny
# Gyldige verdier: Ny | Tidlig utkast | Pågår | Til QA | Godkjent | Avbrutt
lastmod: 2026-12-02T02:28:40+01:00
last_editor: Erik Hagen

---
Innspill til fase 2 av Pilot 1 og til Pilot 10, basert på vinneren av kategorien *Administrative innovation* i Public Sector Tech Watch Best Cases Award 2026 (SEMIC 2026, Dublin, 30. november 2026): Istats **SIS – Semantic Intelligence Services**.

## Kort om SIS

- Istat (Italias statistikkbyrå) har utviklet en multi-agent KI-løsning som legger semantikk rundt eksisterende API-er og datasett uten å skrive om legacy-systemene. Istat omtaler den selv som et **pilotprosjekt**.
- Prinsippet er «AI proposes, standards verify and decide»: spesialiserte agenter foreslår koblinger mellom innkommende data og felles ontologier (Catalogo Nazionale Dati / [schema.gov.it](http://schema.gov.it), DCAT-AP, CPSV-AP, JSON-LD), og et deterministisk valideringslag avgjør hva som slippes gjennom.
- Utgangspunkt: ca. 14 500 e-tjenester på den italienske dataplattformen PDND, der over 90 % er syntaktisk korrekte, men uten eksplisitt semantikk.
- Prosjektet oppgir at løsningen er verifisert på 5 000 reelle tilfeller med 22 forvaltninger, og at integrasjonstiden ble redusert med 70 %. Tallene er prosjektets egne. Vi har ikke funnet offentlig kildekode.

## Grunnmuren under SIS – det mest overførbare

- **Nasjonal semantikk-katalog** ([schema.gov.it](http://schema.gov.it)) med ontologier, kontrollerte vokabularer og dataskjema. Det er dette «standards» i «standards verify» viser til.
- **Lavterskel semantisk annotering av API-er**: OpenAPI/JSON Schema merkes med `x-jsonld-type` og `x-jsonld-context` (IETF-utkastet «REST API Linked Data Keywords», registrert i OpenAPI Extension Registry). To felt gjør et vanlig JSON-API løftbart til RDF uten at leverandøren må kunne semantikk. Det finnes en åpen skjemaeditor for dette.
- **Ontologibasert virtuell tilgang (OBDM)**: Istat har sammen med OBDA Systems beskrevet hvordan SPARQL omskrives til spørringer mot kildene via mappinger, altså en virtuell kunnskapsgraf.

## Hvorfor dette er relevant for SAMT-BU

- Arkitekturen peker mot en virtuell kunnskapsgraf med føderert, lagdelt ontologi og eierskap til dataprodukter. Det vanskelige er å få eksisterende fagsystemer koblet på uten skreddersøm per system og kommune.
- Pilot 1 viste at data fra kommunenes fagsystemer er vanskelig og kostbart å få ut, at sektoren allerede har gode informasjonsmodeller (FINT og OneRoster), og at POC-en transformerte data fra Vigilo til FINT v4 via KS Digitals dataplattform. Pilot 1 har også startet en personmodell i SHACL.
- De fleste fagsystemene er SaaS-tjenester der vi ikke får tilgang til databasene. Derfor er SIS-varianten (semantikk på API-nivå) mer realistisk enn klassisk OBDA mot databaser. Begge kan gi samme virtuelle graf.
- Mønsteret svarer til å automatisere oppfyllelsen av *vokabularkontrakten* for eksisterende systemer: KI foreslår mapping, SHACL og felles ontologi avgjør, og bare godkjente mappinger tas i bruk.

## Forslag A – innspill til Pilot 1, fase 2

- Annotere FINT v4-modellen og den norske OneRoster-profilen med `x-jsonld-type`/`x-jsonld-context` mot SAMT-BU-ontologien og personmodellen. Formålet er å teste om transformasjonen Vigilo → FINT kan uttrykkes som deklarative, versjonerte mappinger i stedet for kode.
- Bruke SHACL-formene fra personmodellen som den deterministiske valideringsgrensen.
- Måle innsatsen for å koble på et nytt kildesystem eller en ny kommune, med og uten annotering. Det adresserer direkte kostnadsproblemet Pilot 1 avdekket.
- Ingen KI er nødvendig i første steg. Dette er grunnmuren som en eventuell KI-assistanse senere må stå på.

## Forslag B – eksperiment i Pilot 10 (sandkasse, syntetiske data)

- La en KI-assistent foreslå mappinger fra to–tre fagsystem-API-er (syntetiske eller offentlig dokumenterte skjema) til den felles ontologien, og la SHACL-validering og en menneskelig fagperson avgjøre.
- Måle andelen forslag som er korrekte, hvor mange feil som slipper gjennom validering, og tidsbruk sammenlignet med manuell mapping.
- Kjøre dette i Pilot 10s sandkasse med syntetiske data, slik at personopplysninger om barn og unge ikke berøres før metoden er vurdert.

## Innvendinger og avgrensninger

- **Valideringen er ikke sterkere enn standardene.** Uten rike ontologier og SHACL-former slipper syntaktisk riktige, men semantisk gale mappinger gjennom. Norge mangler et motstykke til [schema.gov.it](http://schema.gov.it) på ontologinivå. Det kan være den egentlige flaskehalsen, mer enn KI-teknologien.
- **Persondata om barn og unge.** «Zero-touch»-oversettelse er problematisk når en feilmapping kan få konsekvenser for enkeltpersoner. Menneskelig godkjenning av mappinger bør være et krav. Semantisk oversettelse løser heller ikke spørsmål om hjemmel og taushetsplikt.
- **Kunnskapsgrunnlaget er tynt.** SIS er en pilot med egenrapporterte tall og uten offentlig kode. Erfaringene må etterprøves før vi bygger på dem.
- **Leverandørsiden.** Annotering krever at leverandørene (eller et mellomlag) eksponerer og vedlikeholder skjemaene. Kostnadene for å «låse opp» data hos leverandørene løses ikke av semantikk alene.

## Mulige neste steg

- Ta kontakt med Istat-teamet (koordinator Fabrizio Davide) for arkitekturdokumentasjon, evalueringsmetode og spørsmål om kodedeling.
- Teste den italienske skjemaeditoren og IETF-utkastet på et utsnitt av FINT v4 / OneRoster-profilen.
- Drøfte forslaget i arkitekturrådet (Novari, KS Digital, KS, Digdir) i sammenheng med beskrivelsen av mellomlaget.

## Kilder

- [Istat: Istat wins the Public Sector Tech Watch Best Cases Award 2026 with the SIS project](https://www.istat.it/en/news/istat-wins-the-public-sector-tech-watch-best-cases-award-2026-with-the-sis-project/)
- [inno3: Davide (Istat), primo premio EU al progetto Sis](https://inno3.it/2026/11/30/istat-premio-ue-al-progetto-sis-sui-dati-pa/)
- [IETF-utkast: REST API Linked Data Keywords](https://www.ietf.org/archive/id/draft-polli-restapi-ld-keywords-07.html)
- [OpenAPI Extension Registry: x-jsonld-context](https://spec.openapis.org/registry/extension/x-jsonld-context)
- [W3C JSON-LD-liste: italiensk annotering og skjemaeditor](https://lists.w3.org/Archives/Public/public-json-ld/2025Nov/0005.html)
- [Aracri m.fl.: Empowering e-services through the Semantic Web (Ital-IA 2024)](https://ceur-ws.org/Vol-3762/520.pdf)
- [Guida al Catalogo nazionale della semantica dei dati](https://docs.italia.it/projects/dati-semantic-guida-ndc-docs/downloads/epub/versione-corrente/)
- [Pilot 1 – Resultater og veien videre](/pilotering/pilot-1/resultater-og-veien-videre/)
- [Pilot 10 – MVP for dataområde](/pilotering/pilot-10/)
