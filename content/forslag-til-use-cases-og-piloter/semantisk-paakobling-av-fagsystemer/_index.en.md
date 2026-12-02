---
id: be54a9cb-f3ef-4fc0-85f5-5698d98ffaf5
title: "Proposal: AI-assisted semantic onboarding of line-of-business systems (inspired by Istat's SIS)"
linkTitle: Semantic onboarding of line-of-business systems (Istat SIS)
weight: 10
status: New
# Valid values: New | Early draft | In progress | For QA | Approved | Cancelled
lastmod: 2026-12-02T02:45:53+01:00
last_editor: Erik Hagen

---
Input to phase 2 of Pilot 1 and to Pilot 10, based on the winner of the *Administrative innovation* category in the Public Sector Tech Watch Best Cases Award 2026 (SEMIC 2026, Dublin, 30 November 2026): Istat's **SIS – Semantic Intelligence Services**.

## SIS in brief

- Istat (the Italian National Institute of Statistics) has developed a multi-agent AI solution that wraps semantics around existing APIs and datasets without rewriting the legacy systems. Istat itself describes it as a **pilot project**.
- The principle is "AI proposes, standards verify and decide": specialised agents propose links between incoming data and shared ontologies (Catalogo Nazionale Dati / [schema.gov.it](https://schema.gov.it), DCAT-AP, CPSV-AP, JSON-LD), and a deterministic validation layer decides what is let through.
- Starting point: about 14,500 e-services on the Italian data platform PDND, more than 90% of which are syntactically correct but have no explicit semantics.
- The project states that the solution has been verified on 5,000 real cases with 22 administrations, and that integration time was reduced by 70%. The figures are the project's own. We have not found any public source code.

## The foundation under SIS – the most transferable part

- **A national semantics catalogue** ([schema.gov.it](https://schema.gov.it)) with ontologies, controlled vocabularies and data schemas. This is what "standards" in "standards verify" refers to.
- **Low-threshold semantic annotation of APIs**: OpenAPI/JSON Schema is tagged with `x-jsonld-type` and `x-jsonld-context` (the IETF draft "REST API Linked Data Keywords", registered in the OpenAPI Extension Registry). Two fields make an ordinary JSON API liftable to RDF without the vendor needing to know semantics. There is an open schema editor for this.
- **Ontology-based virtual access (OBDM)**: Istat, together with OBDA Systems, has described how SPARQL is rewritten into queries against the sources via mappings, in other words a virtual knowledge graph.

## Why this is relevant for SAMT-BU

- The architecture points towards a virtual knowledge graph with a federated, layered ontology and ownership of data products. The hard part is getting existing line-of-business systems connected without custom work per system and municipality.
- Pilot 1 showed that data from the municipalities' line-of-business systems is difficult and costly to get out, that the sector already has good information models (FINT and OneRoster), and that the POC transformed data from Vigilo to FINT v4 via KS Digital's data platform. Pilot 1 has also started a person model in SHACL.
- Most of the line-of-business systems are SaaS services where we do not get access to the databases. The SIS variant (semantics at API level) is therefore more realistic than classic OBDA against databases. Both can produce the same virtual graph.
- The pattern corresponds to automating the fulfilment of the *vocabulary contract* for existing systems: AI proposes a mapping, SHACL and the shared ontology decide, and only approved mappings are put into use.

## Proposal A – input to Pilot 1, phase 2

- Annotate the FINT v4 model and the Norwegian OneRoster profile with `x-jsonld-type`/`x-jsonld-context` against the SAMT-BU ontology and the person model. The purpose is to test whether the Vigilo → FINT transformation can be expressed as declarative, versioned mappings instead of code.
- Use the SHACL shapes from the person model as the deterministic validation boundary.
- Measure the effort of connecting a new source system or a new municipality, with and without annotation. This directly addresses the cost problem Pilot 1 uncovered.
- No AI is needed in the first step. This is the foundation that any later AI assistance must rest on.

## Proposal B – experiment in Pilot 10 (sandbox, synthetic data)

- Let an AI assistant propose mappings from two or three line-of-business system APIs (synthetic or publicly documented schemas) to the shared ontology, and let SHACL validation and a human domain expert decide.
- Measure the share of proposals that are correct, how many errors get through validation, and the time spent compared with manual mapping.
- Run this in Pilot 10's sandbox with synthetic data, so that personal data about children and young people is not touched before the method has been assessed.

## Objections and limitations

- **The validation is no stronger than the standards.** Without rich ontologies and SHACL shapes, syntactically correct but semantically wrong mappings get through. Norway lacks a counterpart to [schema.gov.it](https://schema.gov.it) at ontology level. That may be the real bottleneck, more than the AI technology.
- **Personal data about children and young people.** "Zero-touch" translation is problematic when a wrong mapping can have consequences for individuals. Human approval of mappings should be a requirement. Semantic translation also does not resolve questions of legal basis and confidentiality.
- **The knowledge base is thin.** SIS is a pilot with self-reported figures and no public code. The experiences must be verified before we build on them.
- **The vendor side.** Annotation requires the vendors (or an intermediate layer) to expose and maintain the schemas. The costs of "unlocking" data with the vendors are not solved by semantics alone.

## Possible next steps

- Contact the Istat team (coordinator Fabrizio Davide) for architecture documentation, evaluation method and questions about code sharing.
- Test the Italian schema editor and the IETF draft on an excerpt of FINT v4 / the OneRoster profile.
- Discuss the proposal in the architecture council (Novari, KS Digital, KS, Digdir) in connection with the description of the intermediate layer.

## Sources

- [Istat: Istat wins the Public Sector Tech Watch Best Cases Award 2026 with the SIS project](https://www.istat.it/en/news/istat-wins-the-public-sector-tech-watch-best-cases-award-2026-with-the-sis-project/)
- [inno3: Davide (Istat), primo premio EU al progetto Sis](https://inno3.it/2026/11/30/istat-premio-ue-al-progetto-sis-sui-dati-pa/) (in Italian)
- [IETF draft: REST API Linked Data Keywords](https://www.ietf.org/archive/id/draft-polli-restapi-ld-keywords-07.html)
- [OpenAPI Extension Registry: x-jsonld-context](https://spec.openapis.org/registry/extension/x-jsonld-context)
- [W3C JSON-LD list: Italian annotation and schema editor](https://lists.w3.org/Archives/Public/public-json-ld/2025Nov/0005.html)
- [Aracri et al.: Empowering e-services through the Semantic Web (Ital-IA 2024)](https://ceur-ws.org/Vol-3762/520.pdf)
- [Guide to the National Catalogue of Data Semantics](https://docs.italia.it/projects/dati-semantic-guida-ndc-docs/downloads/epub/versione-corrente/) (in Italian)
- [Pilot 1 – Results and the way forward](/en/pilotering/pilot-1/resultater-og-veien-videre/)
- [Pilot 10 – MVP for a data space](/en/pilotering/pilot-10/)
