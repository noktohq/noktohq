<a href="https://nokto.no/en/kontakt/?fra=github-en-banner#kontaktForm">
  <picture>
    <source media="(max-width: 600px)" srcset="bilder/banner-mobile.en.jpg" />
    <img src="bilder/banner.en.jpg" alt="Edin Nokto, Founder, Systems Architect & AI Engineer. Systems architecture. Software. Artificial intelligence. Automation. I build the systems that remove manual work." width="100%" />
  </picture>
</a>

**Edin Nokto** · Founder | Systems Architect & AI Engineer

**The most expensive integration in your company may be on a salary.** A person copying data between two systems you already pay for. I build the missing connection, or the whole system when that is what you need.

**What I build:** custom software, API integrations, AI agents, B2B platforms and e-commerce. From systems architecture and full-stack development to operations.

One hour of copying a day costs **NOK 207,000 a year**.<br><sub>Example calculation: 230 working days at NOK 900 per hour.</sub>

<a href="https://nokto.no/en/kontakt/?fra=github-en-topp#kontaktForm"><img src="bilder/button.en.png" alt="Tell me what you want to automate" width="320" /></a>

Reply within one business day. Fixed price before I start. You talk directly to the person who builds. · [Norsk](README.md)

## Delivered and in operation

<img src="bilder/eltempo.jpg" alt="The Eltempo online store with products, prices and buy buttons" width="400" align="right" />

### [Eltempo](https://eltempo.no/): stock that updates itself

**The problem.** Stock levels sat with two suppliers and had to be updated by hand in the online store.

**The solution.** An integration fetches the numbers from both suppliers and matches them to the right product.

**The result.** 727 variants are checked automatically every day. An unknown quantity is never written as zero.

<sub>Calculation, not a measurement: at 10 seconds per variant, the same round would take two hours by hand.</sub>

<br clear="all" />

<img src="bilder/eltempo-b2b.jpg" alt="The Eltempo B2B portal, signed in with a test account" width="400" align="right" />

### [Eltempo B2B](https://b2b.eltempo.no/): customers order on their own, at the right price

**The problem.** Dealers, companies and employees all had to order bikes at different prices.

**The solution.** A portal with login, catalog, pricing per customer type and orders sent straight to Eltempo.

**The result.** Purchase prices never reach the browser. The same order cannot be sent twice. 63 tests run on every change.

<br clear="all" />

<img src="bilder/eyey.jpg" alt="The EYEY online store with available phone numbers" width="400" align="right" />

### [EYEY](https://eyey.no/): protection against double sales

**The problem.** Each phone number exists in a single copy and must never be sold twice.

**The solution.** An online store with Vipps payments. The number is reserved before payment, and payments are reconciled automatically.

**The result.** Sold numbers are removed from the catalog automatically. More than 1,300 automated checks run on every new version.

<br clear="all" />

| The problem | What I built |
|---|---|
| **[Sykkelbryggeriet](https://www.sykkelbryggeriet.no/)**, bar and venue<br>The program has to be published in two languages, in the calendar and as RSS. | Each event is entered once. Everything else is generated from it. The calendar holds 66 events. |
| **[Brygga](https://risorbrygga.no/)**, restaurant<br>The menu and opening hours must be easy to find in two languages. | A site in Norwegian and English that shows whether the restaurant is open now. |

## How I work

1. **You tell me what takes time.** You get a reply within one business day.
2. **I define the scope.** You get a fixed price before I start.
3. **I build and test.** You get the agreed code and documentation.

## Technical proof

The code is open. Run the tests yourself.

| The problem it solves | Tests passed |
|---|---|
| **[Agent Orchestrator](https://github.com/noktohq/nokto-agent-orchestrator)**<br>AI that writes code needs limits. One AI writes, another reviews, the tests must pass, and a person decides. | **687**<br>[![CI](https://github.com/noktohq/nokto-agent-orchestrator/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/noktohq/nokto-agent-orchestrator/actions/workflows/ci.yml) |
| **[AI Output Validator](https://github.com/noktohq/nokto-ai-output-validator)**<br>AI answers can miss fields or arrive in the wrong format. Invalid answers are stopped before the next system. | **106**<br>[![CI](https://github.com/noktohq/nokto-ai-output-validator/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/noktohq/nokto-ai-output-validator/actions/workflows/ci.yml) |
| **[Shopify Sync Core](https://github.com/noktohq/nokto-shopify-sync-core)**<br>Stock and prices live in another system than the store. The numbers are moved across, and errors are reported instead of guessed. | **62**<br>[![CI](https://github.com/noktohq/nokto-shopify-sync-core/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/noktohq/nokto-shopify-sync-core/actions/workflows/ci.yml) |
| **[Integration Kit](https://github.com/noktohq/nokto-integration-kit)**<br>AI tools need access to product data. Login, timeouts and errors are handled in one place. | **50**<br>[![CI](https://github.com/noktohq/nokto-integration-kit/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/noktohq/nokto-integration-kit/actions/workflows/ci.yml) |
| **[ADK PR Agent](https://github.com/noktohq/nokto-adk-pr-agent)**<br>Unclear requests produce the wrong code. A request becomes a task with fixed limits. The agent can read code, not change it. | **26**<br>[![CI](https://github.com/noktohq/nokto-adk-pr-agent/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/noktohq/nokto-adk-pr-agent/actions/workflows/ci.yml) |

Tests run on December 28, 2026. You also get to know what remains: Agent Orchestrator has not yet completed a full run with real AI models. [Read the test report](https://github.com/noktohq/nokto-agent-orchestrator/blob/main/TESTRAPPORT.md) (Norwegian).

## My own products

| The problem | The product |
|---|---|
| The client asks what was actually delivered. | **[DEVPROOF](https://devproof.no/)**, Windows. Builds the report from GitHub and labels every number as fact, calculation or estimate. [See a sample report](https://devproof.no/assets/eksempel-kunderapport.pdf). |
| The message looks real, but is it? | **[AskBefore](https://play.google.com/store/apps/details?id=no.nokto.askbefore)**, Android. Assesses the message, link or QR code before you click. |

## What do you still do by hand?

<a href="https://nokto.no/en/kontakt/?fra=github-en-slutt#kontaktForm"><img src="bilder/button.en.png" alt="Tell me what you want to automate" width="320" /></a>

NOKTO · Org. no. 929 345 029 · [nokto.no](https://nokto.no/en/)
