<a href="https://nokto.no/kontakt/?fra=github-banner#kontaktForm">
  <picture>
    <source media="(max-width: 600px)" srcset="bilder/banner-mobil.jpg" />
    <img src="bilder/banner.jpg" alt="Edin Nokto, Founder, Systems Architect & AI Engineer. Systemarkitektur. Programvare. Kunstig intelligens. Automatisering. Jeg bygger systemene som fjerner manuelt arbeid." width="100%" />
  </picture>
</a>

**Edin Nokto** · Founder | Systems Architect & AI Engineer

**Den dyreste integrasjonen i bedriften din har kanskje fastlønn.** Et menneske som kopierer data mellom to systemer dere allerede betaler for. Jeg bygger koblingen som mangler, eller hele systemet når det er det som trengs.

**Dette bygger jeg:** skreddersydd programvare, API-integrasjoner, AI-agenter, B2B-plattformer og netthandel. Fra systemarkitektur og fullstack-utvikling til drift.

Én time kopiering om dagen koster **207 000 kr i året**.<br><sub>Regneeksempel: 230 arbeidsdager og 900 kr per time.</sub>

<a href="https://nokto.no/kontakt/?fra=github-topp#kontaktForm"><img src="bilder/knapp.png" alt="Fortell meg hva du vil automatisere" width="320" /></a>

Svar innen én virkedag. Fast pris før oppstart. Du snakker direkte med den som bygger. · [English](README.en.md)

## Levert og i drift

<img src="bilder/eltempo.jpg" alt="Nettbutikken til Eltempo med produkter, priser og kjøpsknapper" width="400" align="right" />

### [Eltempo](https://eltempo.no/): lageret oppdaterer seg selv

**Problemet.** Lagertallene lå hos to leverandører og måtte oppdateres for hånd i nettbutikken.

**Løsningen.** En integrasjon henter tallene hos begge leverandørene og kobler dem til riktig vare.

**Resultatet.** 727 varianter gjennomgås automatisk hver dag. Et ukjent antall blir aldri skrevet som null.

<sub>Beregning, ikke måling: med 10 sekunder per variant ville samme runde tatt to timer for hånd.</sub>

<br clear="all" />

<img src="bilder/eltempo-b2b.jpg" alt="B2B-portalen til Eltempo, innlogget med en testkonto" width="400" align="right" />

### [Eltempo B2B](https://b2b.eltempo.no/): kunden bestiller selv, til riktig pris

**Problemet.** Forhandlere, bedrifter og ansatte skulle bestille sykler til hver sin pris.

**Løsningen.** En portal med innlogging, katalog, pris per kundetype og bestilling rett til Eltempo.

**Resultatet.** Innkjøpsprisen når aldri nettleseren. Samme bestilling kan ikke sendes to ganger. 63 tester kjøres ved hver endring.

<br clear="all" />

<img src="bilder/eyey.jpg" alt="Nettbutikken til EYEY med ledige telefonnumre" width="400" align="right" />

### [EYEY](https://eyey.no/): vern mot dobbeltsalg

**Problemet.** Hvert telefonnummer finnes i ett eksemplar og skal aldri kunne selges to ganger.

**Løsningen.** Nettbutikk med Vipps. Nummeret reserveres før betaling, og betalingene avstemmes automatisk.

**Resultatet.** Solgte numre fjernes automatisk fra katalogen. Over 1 300 automatiske kontroller kjøres på hver ny versjon.

<br clear="all" />

| Problemet | Det jeg bygde |
|---|---|
| **[Sykkelbryggeriet](https://www.sykkelbryggeriet.no/)**, bar og kulturscene<br>Programmet skal ut på to språk, i kalenderen og som RSS. | Arrangementet legges inn ett sted. Resten lages derfra. 66 arrangementer ligger i kalenderen. |
| **[Brygga](https://risorbrygga.no/)**, restaurant<br>Meny og åpningstider skal være lette å finne på to språk. | Nettsted på norsk og engelsk som selv viser om det er åpent nå. |

## Slik jobber jeg

1. **Du forteller hva som tar tid.** Du får svar innen én virkedag.
2. **Jeg avklarer omfanget.** Du får fast pris før jeg starter.
3. **Jeg bygger og tester.** Du får avtalt kode og dokumentasjon.

## Teknisk bevis

Koden er åpen. Kjør testene selv.

| Problemet prosjektet løser | Tester bestått |
|---|---|
| **[Agent Orchestrator](https://github.com/noktohq/nokto-agent-orchestrator)**<br>AI som skriver kode, trenger grenser. Én AI skriver, en annen kontrollerer, testene må bestå, og et menneske avgjør. | **687**<br>[![CI](https://github.com/noktohq/nokto-agent-orchestrator/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/noktohq/nokto-agent-orchestrator/actions/workflows/ci.yml) |
| **[AI Output Validator](https://github.com/noktohq/nokto-ai-output-validator)**<br>AI-svar kan mangle felt eller ha feil format. Ugyldige svar stoppes før de når neste system. | **106**<br>[![CI](https://github.com/noktohq/nokto-ai-output-validator/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/noktohq/nokto-ai-output-validator/actions/workflows/ci.yml) |
| **[Shopify Sync Core](https://github.com/noktohq/nokto-shopify-sync-core)**<br>Lager og priser ligger i et annet system enn nettbutikken. Tallene flyttes over, og feil meldes i stedet for å gjettes. | **62**<br>[![CI](https://github.com/noktohq/nokto-shopify-sync-core/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/noktohq/nokto-shopify-sync-core/actions/workflows/ci.yml) |
| **[Integration Kit](https://github.com/noktohq/nokto-integration-kit)**<br>AI-verktøy trenger tilgang til produktdata. Innlogging, tidsgrenser og feil håndteres ett sted. | **50**<br>[![CI](https://github.com/noktohq/nokto-integration-kit/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/noktohq/nokto-integration-kit/actions/workflows/ci.yml) |
| **[ADK PR Agent](https://github.com/noktohq/nokto-adk-pr-agent)**<br>Uklare bestillinger gir feil kode. Et ønske blir til en oppgave med faste grenser. Agenten kan lese kode, ikke endre den. | **26**<br>[![CI](https://github.com/noktohq/nokto-adk-pr-agent/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/noktohq/nokto-adk-pr-agent/actions/workflows/ci.yml) |

Testene er kjørt 28. desember 2026. Du får også vite hva som gjenstår: Agent Orchestrator er ikke kjørt helt gjennom med ekte AI-modeller ennå. [Les testrapporten](https://github.com/noktohq/nokto-agent-orchestrator/blob/main/TESTRAPPORT.md).

## Egne produkter

| Problemet | Produktet |
|---|---|
| Kunden spør hva som faktisk er levert. | **[DEVPROOF](https://devproof.no/)**, Windows. Lager rapporten fra GitHub og merker hvert tall som fakta, beregning eller estimat. [Se en eksempelrapport](https://devproof.no/assets/eksempel-kunderapport.pdf). |
| Meldingen ser ekte ut, men er den det? | **[AskBefore](https://play.google.com/store/apps/details?id=no.nokto.askbefore)**, Android. Vurderer meldingen, lenken eller QR-koden før du klikker. |

## Hva gjør dere fortsatt for hånd?

<a href="https://nokto.no/kontakt/?fra=github-slutt#kontaktForm"><img src="bilder/knapp.png" alt="Fortell meg hva du vil automatisere" width="320" /></a>

NOKTO · Org.nr. 929 345 029 · [nokto.no](https://nokto.no/)
