# Brokers en exchanges met een officiële handels-API voor een Nederlandse particuliere belegger (stand december 2026)

> **Betrouwbaarheid van deze notities (lees dit eerst).** Onderzoek uitgevoerd op 3 december 2026. In deze sessie konden de officiële pagina's NIET rechtstreeks worden geopend (alle directe page-fetches faalden op netwerkniveau: o.a. interactivebrokers.ie, alpaca.markets, docs.trading212.com, bitvavo.com, saxobank.zendesk.com, eupersonalfinance.eu). Alle bevindingen hieronder komen daarom uit **zoekresultaat-samenvattingen/snippets** van die pagina's, niet uit de volledig gelezen pagina. Bedragen zijn waar mogelijk gemarkeerd als "officiële bron (snippet)" of "secundaire bron". Meerdere kernbedragen (IBKR Euronext-commissie, IBKR Euronext-marktdata, DEGIRO-transactietarieven, Alpaca-dataplan, Trading 212 FX-fee) konden NIET worden geverifieerd en staan onder Gaps. De schrijver van het rapport moet deze tarieven als indicatief presenteren en de lezer naar de officiële tariefpagina verwijzen.

## 1. Interactive Brokers (IBKR Ireland voor NL-klanten): API, commissies, marktdata, paper account, minimum

### Takeaway
IBKR is de enige grote "echte" effectenbroker voor NL-particulieren waarvan in dit onderzoek zowel een officiële API (TWS API en Web API/Client Portal) als gedocumenteerde rate limits zijn bevestigd; de API zelf kost niets extra bij de standaardverbinding. De exacte Euronext-commissie voor kleine orders is niet eenduidig bevestigd: bronnen noemen 0,05% met een minimum van EUR 1,25 óf EUR 3 per order, wat voor orders van EUR 500–2.000 de dominante kostenpost is.

### Cited Findings
- Europese aandelen & ETF's: 0,05% van het transactiebedrag, min. EUR 1,25, max. EUR 29 per transactie (secundaire bron, NL-review) — [eupersonalfinance.eu – Interactive Brokers kosten](https://www.eupersonalfinance.eu/nl/articles/interactive-brokers-kosten); een andere review noemt "0,05% van de handelswaarde met EUR 3 min." — [financieelonafhankelijkblog.nl – IBKR Nederland review](https://www.financieelonafhankelijkblog.nl/interactive-brokers-nederland-review). Deze twee bronnen spreken elkaar tegen over het minimum.
- IBKR's eigen Europese commissiepagina toont (in snippet, zonder kolomlabels) 0,05% van de handelswaarde met minima van EUR 1,25, EUR 3,00 en EUR 4,00 over drie kolommen; de kolomkoppen van de Nederland-sectie zijn "Tiered", "Fixed – IB SmartRouting" en "Fixed – Direct Routing". Een snippet noemt ook een tiered minimum van EUR 1,25 en een fixed-maximum van EUR 29,00 per order — [IBKR – Commissions Stocks Europe](https://www.interactivebrokers.com/en/pricing/commissions-stocks-europe.php); [IBKR Ireland – Commissions Stocks](https://www.interactivebrokers.ie/en/pricing/commissions-stocks-europe.php?re=europe)
- Tiered-commissies zijn gemaximeerd op 0,5% van de transactiewaarde (IBKR Ireland, snippet) — [IBKR Ireland – Commissions Stocks](https://www.interactivebrokers.ie/en/pricing/commissions-stocks-europe.php?re=europe)
- Bij Tiered komen beurs- en clearingkosten bovenop de commissie — [financieelonafhankelijkblog.nl](https://www.financieelonafhankelijkblog.nl/interactive-brokers-nederland-review)
- Secundaire analyse (zegt gecontroleerd in november 2026 tegen IBKR Ireland-pagina's): op Euronext is de tiered ETF-beursfee 0,006% van de waarde met min. EUR 1,20 per order, plus EUR 0,10 clearing; er is een beursfee van EUR 0,75 per executie op Euronext-ETF's bij SmartRouting; Tiered is goedkoper dan Fixed onder circa EUR 4.900 per Euronext-ETF-order en weer boven circa EUR 64.000 — [eupersonalfinance.eu – IBKR tiered vs fixed](https://www.eupersonalfinance.eu/articles/ibkr-tiered-vs-fixed)
- Valutaconversie: een NL-review noemt 0,002% (= 0,2 basispunt) — [eupersonalfinance.eu – Interactive Brokers kosten](https://www.eupersonalfinance.eu/nl/articles/interactive-brokers-kosten). De banner op IBKR Ireland's eigen pagina luidt "Trade with low 0.03% FX rates" — [IBKR Ireland – Required Minimums](https://interactivebrokers.ie/en/accounts/required-minimums.php). Onduidelijk of dit twee verschillende producten (IDEALPRO-commissie vs. automatische conversie) betreft.
- API-kosten: IBKR's "Required Minimums"-pagina vermeldt voor Trader Workstation en de TWS API een minimale maandelijkse commissie van USD 0,00 bij de standaardverbinding (USD 500/maand bij een andere, dedicated verbindingsvariant) — [IBKR – Required Minimums](https://www.interactivebrokers.com/en/accounts/required-minimums.php)
- Web API (Client Portal) rate limits: nieuwere docs noemen een globale limiet van 50 requests/seconde per geauthenticeerde gebruikersnaam; via de CP Gateway-tool 10 requests/seconde; oudere docs noemen 10 req/s totaal. Per endpoint gelden aanvullende limieten, bv. /iserver/marketdata/snapshot 10 req/s en /iserver/trades en /iserver/orders elk 1 request per 5 seconden. Overschrijding geeft HTTP 429; oudere docs: overtredende IP's 15 minuten in een "penalty box" — [IBKR Web API – Pacing Limitations](https://www.interactivebrokers.com/docs/web-api/trading/usage-and-availability/pacing-limitations); [IBKR Web API v1 – Pacing Limitations](https://www.interactivebrokers.com/docs/web-api/v1/pacing-limitations)
- TWS API pacing: (aantal market data lines / 2) requests per seconde; bij de standaard 100 lines dus 50 berichten/seconde — [IBKR TWS API – Pacing Limitations](https://www.interactivebrokers.com/docs/tws-api/doc/pacing-limitations)
- Marktdata algemeen: snapshot quotes kosten USD 0,01 per request voor US-genoteerde aandelen/ETF's en USD 0,03 voor overige instrumenten; elk account krijgt USD 1,00 per maand aan snapshots kwijtgescholden; als de snapshotkosten in een maand gelijk worden aan de prijs van de streaming-dienst wordt automatisch geüpgraded naar streaming voor die maand — [IBKR – Market Data Pricing](https://www.interactivebrokers.com/en/pricing/market-data-pricing.php)
- "US Securities Snapshot and Futures Value Bundle": USD 10,00 per maand, kwijtgescholden bij USD 30 aan maandelijkse commissies — [IBKR – Market Data Pricing](https://www.interactivebrokers.com/en/pricing/market-data-pricing.php)
- Level 2/depth: per 100 market data lines één uniek symbool met depth-of-book (min. 3, max. 60 tegelijk); extra lines via Quote Booster packs à USD 30 per maand, bruikbaar in desktop én API — [IBKR – Market Data Pricing](https://www.interactivebrokers.com/en/pricing/market-data-pricing.php)
- Marktdata-abonnementen worden gefactureerd vanaf de dag van inschrijving en daarna in de eerste drie werkdagen van elke maand; niet-professionele status geldt voor particulieren die niet bij een toezichthouder geregistreerd zijn en niet als adviseur optreden — [IBKR – Market Data Pricing](https://www.interactivebrokers.com/en/pricing/market-data-pricing.php)

### Inferences
- Voor orders van EUR 500–2.000 bepaalt het minimumtarief de kosten volledig (0,05% van EUR 1.000 is maar EUR 0,50). Een round-trip op Euronext kost bij IBKR dus naar schatting EUR 2,50 (als het minimum EUR 1,25 is en er geen extra beurskosten bijkomen) tot circa EUR 6 (minimum EUR 3 of tiered incl. beurs-/clearingfees), d.w.z. 0,25%–0,6% per round-trip op EUR 1.000.
- De cijfers uit de "tiered vs fixed"-analyse (ETF-beursfee min. EUR 1,20) laten zich niet volledig rijmen met de genoemde omslagpunten; ze zijn dus niet geschikt om exact na te rekenen zonder de officiële tabel.
- Omdat de API geen eigen kosten heeft, zijn de vaste maandlasten bij IBKR in de praktijk gelijk aan de gekozen marktdata-abonnementen.

### Gaps
- **Exacte NL/Euronext Amsterdam-commissietabel (tiered vs fixed, incl. beurs- en clearingfees) niet geverifieerd** – officiële pagina niet te openen; bronnen conflicteren (min. EUR 1,25 vs EUR 3).
- **Prijs van Euronext-realtime data (level 1 / level 2) bij IBKR niet gevonden** in de zoekresultaten. Te controleren op de IBKR market data pricing-pagina (filter Euronext).
- **US-aandelencommissies niet uit bron bevestigd.** Uit mijn geheugen (ongeverifieerd, mogelijk verouderd): Fixed USD 0,005/aandeel min. USD 1,00; Tiered vanaf USD 0,0035/aandeel min. USD 0,35 plus beurs-/regulatory fees.
- **Paper trading account en minimumstorting niet uit bron bevestigd.** Uit geheugen (ongeverifieerd): IBKR biedt een gratis paper-account naast een geopend live-account, bruikbaar via dezelfde API's, en hanteert geen minimumstorting voor een cash-account.
- **FIX-toegang** voor particulieren: niet onderzocht; de USD 500/maand-variant op de minimums-pagina hoort vermoedelijk bij een dedicated verbinding (FIX/CTCI), maar dat is niet bevestigd.
- Geen bron gevonden over een verbod op geautomatiseerd handelen bij IBKR; het bestaan van officiële API-documentatie impliceert dat het is toegestaan.

## 2. DEGIRO: officiële API? Voorwaarden rond onofficiële API's; kosten

### Takeaway
DEGIRO heeft geen officiële publieke API en ondersteunt geen bots of externe scripts; er bestaan alleen onofficiële community-libraries die de interne web-endpoints nabootsen, met een (door de library-makers zelf gemeld) risico op accountblokkade. DEGIRO is daarmee ongeschikt voor een zelfgebouwde handelsagent.

### Cited Findings
- DEGIRO publiceert geen officiële publieke API; het platform gebruikt interne REST-achtige endpoints voor web- en mobiele app — [apis.io – DEGIRO](https://apis.io/providers/degiro/)
- "DEGIRO does not offer the MetaTrader platform ... and does not provide API access either" (pagina gedateerd mei 2026) — [BrokerChooser – DEGIRO automated trading](https://brokerchooser.com/broker-reviews/degiro-review/automated-trading-systems)
- NL-gids: "volledig automatisch transacties plaatsen kan niet. DEGIRO ondersteunt ook geen externe scripts of trading bots voor automatische orders" — [financer.nl – Beleggen bij DEGIRO 2026](https://financer.nl/investeren/beleggen-degiro/)
- Onofficiële libraries bestaan (bv. degiro-connector voor Python, degiro-api voor Node); een README waarschuwt: "DeGiro could block your account if they catch you using automation scripts" — [PyPI – degiro-connector](https://pypi.org/project/degiro-connector); [npm – degiro-api](https://www.npmjs.org/package/degiro-api)
- Aansluitingskosten: EUR 2,50 per jaar per beurs buiten Euronext Amsterdam en Euronext Brussel (tarievenoverzicht Custody van 29 oktober 2026, nagekeken 30 november 2026); van 32 vergeleken aanbieders rekent alleen DEGIRO zulke kosten — [Trade.nl – aansluitingskosten](https://trade.nl/nieuws/aansluitingskosten-buitenlandse-beurs-januari-broker/)

### Inferences
- Het accountsluitingsrisico is gebaseerd op waarschuwingen van derden, niet op een geciteerde contractbepaling; toch is gebruik van reverse-engineerde endpoints voor echt geld onverstandig omdat de endpoints zonder aankondiging kunnen wijzigen en er geen sandbox is.

### Gaps
- **De letterlijke tekst van DEGIRO's Klantenovereenkomst/Voorwaarden Beleggingsdiensten over geautomatiseerde toegang is niet gevonden.** Of er een expliciet verbod in staat, is dus niet bevestigd.
- **Actuele DEGIRO-transactietarieven niet geverifieerd.** Uit geheugen (ongeverifieerd): NL-aandelen circa EUR 2 commissie + EUR 1 afhandelingskosten per order, valutakosten 0,25%.

## 3. Saxo Bank (Saxo OpenAPI; voormalig BinckBank)

### Takeaway
Saxo heeft een officiële OpenAPI die directe particuliere klanten voor persoonlijk gebruik mogen gebruiken, met een gratis simulatie-omgeving; live-toegang vereist een gefinancierd account. Kosten voor live API-gebruik en premium marktdata zijn niet openbaar gevonden.

### Cited Findings
- "Direct retail [clients] of Saxo Bank may use the OpenAPI for personal use" — [Saxo support – Can I use OpenAPI for personal use](https://saxobank.zendesk.com/hc/en-us/articles/4416505486481-Can-I-use-OpenAPI-for-personal-use)
- Het live-account moet gefinancierd zijn voordat een live-applicatie kan worden aangemaakt — [Saxo developer portal – live credentials voor directe klanten](https://www.developer.saxo/openapi/learn/direct-clients-request-for-openapi-application-credentials-for-the-live-environ)
- Gratis simulatie-omgeving: demo-account direct aan te maken op het developer-portaal; standaard gratis streaming-koersen voor forex en circa 5.000 obligaties (dus niet standaard voor aandelen) — [apis.io – Saxo plans](https://apis.io/plans/saxo/plans/)
- Prijs van live API-toegang en premium marktdata is niet openbaar en moet met Saxo worden afgestemd — [apis.io – Saxo plans](https://apis.io/plans/saxo/plans/)
- Een derde-partij-review beweert "API access: Yes — OpenAPI for clients with EUR 100k+"; niet bevestigd door een Saxo-bron — [freenance review (onbetrouwbaar)](https://freenance-landing.pages.dev/products/saxo-bank-review-european-investors-2026/); in tegenspraak met [Saxo support](https://saxobank.zendesk.com/hc/en-us/articles/4416505486481-Can-I-use-OpenAPI-for-personal-use)
- Saxo-productpagina voor API/"Advanced Solutions" — [home.saxo – API](https://www.home.saxo/en/platforms/api)

### Inferences
- Saxo is een reëel alternatief voor IBKR als officiële API-broker voor NL-particulieren, maar de onduidelijkheid over realtime aandelendata via de API en over tarieven maakt het minder geschikt voor een kleine intraday-test.

### Gaps
- Saxo-transactietarieven voor NL-klanten (Euronext, VS), valutakosten, minimumstorting, rate limits en beperkingen aan geautomatiseerd handelen zijn niet gevonden.
- Of realtime Euronext-/US-aandelendata via OpenAPI beschikbaar is voor particulieren en tegen welke maandprijs: niet gevonden.

## 4. LYNX (introducing broker van IBKR in NL)

### Takeaway
Over LYNX is weinig bevestigd: een vergelijkingssite meldt geen minimumstorting; API-toegang en tarieven ten opzichte van IBKR direct zijn in dit onderzoek niet uit bronnen bevestigd.

### Cited Findings
- LYNX hanteert volgens BrokerChooser geen minimale stortingseis; storten per bankoverschrijving kost bij LYNX zelf niets — [BrokerChooser – LYNX minimum deposit](https://brokerchooser.com/nl/broker-reviews/lynx-review/lynx-minimum-deposit)

### Inferences
- Omdat LYNX op de IBKR-infrastructuur (TWS) draait, is TWS API-gebruik technisch aannemelijk, maar dit is niet door een LYNX-bron bevestigd in dit onderzoek.

### Gaps
- LYNX API-beleid, LYNX-tarieven (uit geheugen, ongeverifieerd: hoger dan IBKR direct, met hogere minima per order) en de historisch hogere minimumstorting (in tegenspraak met de BrokerChooser-claim?) zijn niet geverifieerd. Navragen bij lynx.nl.

## 5. Alpaca: open voor NL-ingezetenen? Kosten, data, paper trading, MCP-server

### Takeaway
Alpaca heeft een officiële MCP-server en gratis paper trading, maar de Europese uitrol (EEA-paspoort naar 29 landen incl. Nederland, 2026) lijkt primair B2B via de Broker API; of een Nederlandse particulier rechtstreeks een live Trading API-account kan openen is niet bevestigd.

### Cited Findings
- Alpaca voltooide in 2026 EEA-passporting naar 29 landen, waaronder Nederland, vanuit een Spaanse hub (CNMV-geregistreerd) — [Alpaca blog – EEA passporting](https://alpaca.markets/blog/alpaca-completes-eea-passporting-to-29-countries-expanding-access-to-regulated-investment-services-across-europe/); [Finance Magnates](https://www.financemagnates.com/forex/alpaca-passports-investment-services-into-29-eea-countries-from-spanish-hub/)
- De Europese Broker API is bedoeld voor "Fintech Referral Partners (such as neobanks and wealth apps) and European Investment Services Firms" die handel inbedden voor hun Europese eindklanten — [Alpaca EU docs – About Broker API](https://docs.alpaca.markets/eu/docs/about-broker-api)
- Alpaca Europe opent accounts initieel als margin-accounts (individueel en zakelijk, execution-only); Europese aandelen starten met Xetra, Euronext-markten en LSE "expected to follow"; US-aandelen/ETF's in hele en fractionele stukken — [Alpaca EU docs](https://docs.alpaca.markets/eu/docs/about-alpaca); [Alpaca blog – expansie Europa/WealthKernel](https://alpaca.markets/blog/alpaca-expands-into-europe-and-launches-european-equities-trading/)
- Alpaca's landenpagina (feb 2026) verwijst voor landondersteuning naar support — [Alpaca – countries](https://alpaca.markets/support/countries-alpaca-is-available); er bestaat een gids voor niet-Amerikaanse ingezetenen om een live-account te openen, en de eerdere USD 30.000-minimumstorting voor internationale gebruikers is geschrapt (datum onbekend) — [Alpaca – live trading account non-US](https://alpaca.markets/learn/live-trading-account-non-us)
- Officiële MCP-server: github.com/alpacahq/alpaca-mcp-server, installatie via uvx met ALPACA_API_KEY/ALPACA_SECRET_KEY; werkt met Claude Desktop, Claude Code, Cursor, VS Code, Gemini CLI e.a.; standaard paper trading, live vereist ALPACA_PAPER_TRADE=false met live-keys — [GitHub – alpacahq/alpaca-mcp-server](https://github.com/alpacahq/alpaca-mcp-server); [Alpaca docs – MCP server](https://docs.alpaca.markets/docs/alpaca-mcp-server)
- Sommige realtime data en de meest recente 15 minuten aan data vereisen het "Algo Trader Plus"-abonnement — [Alpaca docs – Trading API MCP](https://docs.alpaca.markets/docs/trading-api-mcp)

### Inferences
- Alpaca is de makkelijkste omgeving om een agent (gratis, paper) te ontwikkelen, juist vanwege de officiële MCP-server; voor live handel vanuit Nederland moet eerst bij Alpaca-support worden bevestigd of een individueel account mogelijk is.
- Alpaca biedt (nog) geen Euronext Amsterdam; het is primair een US-aandelenbroker, dus valutarisico en USD-funding spelen mee.

### Gaps
- **Live-geschiktheid voor NL-particulieren niet definitief bevestigd.**
- Prijzen niet uit bron bevestigd. Uit geheugen (ongeverifieerd): commissievrije US-aandelen, gratis dataplan met alleen IEX-realtime, Algo Trader Plus (volledige SIP-feed) circa USD 99/maand, rate limit basisplan 200 API-calls/minuut.
- Funding-/FX-kosten voor EUR-stortingen niet gevonden.

## 6. Trading 212, BUX, Tradier, tastytrade, eToro, Capital.com, IG

### Takeaway
Trading 212 heeft een officiële (bèta, v0) REST-API met demo- en live-omgeving, maar live alleen market orders en zonder bevestigde realtime koersstreaming; Capital.com heeft een volwaardige officiële REST+WebSocket-API met demo (CFD's); eToro heeft sinds kort publieke API's met landafhankelijke toegang; BUX heeft geen officiële API.

### Cited Findings
**Trading 212**
- Officiële Public API, versie 0, nog in bèta (stand september 2026); alleen voor Invest- en Stocks ISA-accounts (dus niet CFD) — [Trading 212 API docs](https://docs.trading212.com/); [financialexpertclass – T212 API](https://financialexpertclass.com/?p=13080)
- Aparte paper trading (demo) en live omgeving met eigen base-URL — [Trading 212 docs – API environments](https://docs.trading212.com/api/section/general-information/api-environments)
- In de live-omgeving worden via de API momenteel alleen market orders ondersteund — [Trading 212 docs – equity orders](https://docs.trading212.com/api/equity-orders)
- Rate limits per account (niet per key of IP), per endpoint verschillend (bv. 1 request per seconde op een orders-endpoint); maximaal 50 openstaande orders per ticker per account — [Trading 212 docs – API limitations](https://docs.trading212.com/api/section/general-information/api-limitations)
- Er zijn aparte API Terms ("Trading 212 API is currently in beta testing"), aanvullend op de Invest-/CFD-voorwaarden — [Trading 212 – API Terms (PDF)](https://trading212.com/legal-documentation/API-Terms_EN.pdf); een forumgebruiker leest hierin een verbod op algoritmisch handelen, maar dat is geen officiële uitspraak — [Trading 212 community](https://community.trading212.com/t/trading-212-api-automating-an-existing-intraday-trading-strategy/93804)

**BUX**
- Geen officiële publieke developer-API of SDK; alleen onofficiële, experimentele libraries (libbux) — [apis.io – BUX](https://apis.io/providers/bux/); [GitHub – libbux](https://github.com/burningtree/libbux)

**tastytrade**
- Nederland staat op de lijst van ondersteunde landen voor internationale accounts (individueel margin/cash en gezamenlijk) — [tastytrade – international account](https://tastytrade.com/learn/accounts/account-types/international-account/)

**Tradier**
- Kondigde in 2021 digitale onboarding voor klanten uit 75 landen aan; internationale accounts betalen USD 20 per maand inactiviteitsfee bij minder dan twee trades per maand; oudere bronnen zeggen juist dat alleen US-klanten worden geaccepteerd (conflict) — [Tradier persbericht](https://tradier.com/company/press/tradier-brokerage-announces-a-new-digital-onboarding-process-for-customers-of-75-countries-to-enhance-the-experience-for-the-global-active-trading-community-and-its-marketplace-of-platforms); [BrokerChooser – Tradier](https://brokerchooser.com/broker-reviews/tradier-review)

**eToro**
- eToro lanceerde publieke API's (base URL public-api.etoro.com, portal api-portal.etoro.com) met endpoints voor echt handelen en realtime marktdata (REST-snapshots plus streaming); toegang vereist een geverifieerd account en hangt af van het land van verblijf; opnames kunnen niet via de API — [eToro help – Does eToro offer an API](https://www.etoro.com/help/investing-and-trading/does-etoro-offer-an-api/); [eToro API portal](https://api-portal.etoro.com/); [eToro builders – market data](https://builders.etoro.com/products/market-data-realtime); [eToro persbericht](https://www.etoro.com/news-and-analysis/press-releases/etoro-marks-15-years-of-social-investing-with-launch-of-public-apis-and-expansion-of-copytradertm-to-the-us/)

**Capital.com (CFD)**
- Officiële REST-API voor orders/accountdata/historische koersen plus WebSocket voor realtime streaming; demo-omgeving met eigen base-URL (demo-api-capital.backend-capital.com) — [Capital.com Open API](https://open-api.capital.com/); [Capital.com help – API op demo](https://help.capital.com/hc/en-us/articles/6630827886226-Can-I-use-Capital-com-API-on-the-Demo-account)
- Limieten: maximaal 10 requests per seconde; POST /session 1 request/seconde per API-key; POST /positions en POST /workingorders 1.000 requests per uur op demo — [Capital.com help – API limitations](https://help.capital.com/hc/en-us/articles/6630830103058-Do-you-have-any-limitations-on-your-API); [Capital.com – API general information](https://capital.com/api-general-information)

### Inferences
- Trading 212 is door "alleen market orders live" en bèta-status hooguit geschikt voor laagfrequente strategieën; voor intraday is het ontbreken van limietorders en (voor zover bevestigd) koersstreaming een serieuze beperking.
- Capital.com/IG zijn CFD-aanbieders: kosten zitten in de spread en financieringsrente, en CFD's zijn hefboomproducten met ander risicoprofiel dan aandelen.

### Gaps
- Trading 212: tarieven voor NL-klanten niet bevestigd (uit geheugen, ongeverifieerd: commissievrij, 0,15% FX-fee); of realtime koersen via de API leverbaar zijn, niet bevestigd.
- IG: geen bruikbare informatie gevonden over de IG REST/streaming-API, limieten of NL-beschikbaarheid (uit geheugen, ongeverifieerd: IG heeft een officiële REST + Lightstreamer-API via IG Labs met demo).
- tastytrade: API-details en kosten niet gevonden (uit geheugen, ongeverifieerd: officiële open API bestaat; alleen US-markten).
- eToro: of NL-ingezetenen de handels-API mogen gebruiken en de rate limits zijn niet bevestigd; kosten (spreads, USD-conversie) niet onderzocht.
- Capital.com: beschikbaarheid voor NL-particulieren en spreads niet uit bron bevestigd.

## 7. Crypto-exchanges met API in NL: Bitvavo, Kraken, Coinbase, Binance

### Takeaway
Bitvavo (Nederlands, AFM-vergunning onder MiCA) heeft de laagste gevonden instaptarieven (0,15% maker / 0,25% taker) en een goed gedocumenteerde officiële REST/WebSocket-API met ruime limieten; Kraken en Coinbase zijn MiCA-vergunde alternatieven met hogere instaptarieven; Binance is in Nederland niet beschikbaar en heeft geen MiCA-vergunning.

### Cited Findings
**Bitvavo**
- Basistier 0,15% maker / 0,25% taker; vanaf EUR 100.000 30-dagenvolume 0,10% / 0,20%; aflopend tot 0,00% maker / 0,02% taker bij zeer hoog volume — [Bitvavo – fees](https://www.bitvavo.com/en/fees); [Bitvavo blog – nieuwe maker/taker-tier](https://bitvavo.com/en/blog/new-maker-taker-fees)
- Aparte, lagere tarieven voor stablecoin-paren: USDC-markten starten op 0,05% maker en taker; USDC/EUR en EURC/EUR starten op 0,10% — [Bitvavo – fees](https://www.bitvavo.com/en/fees); [Bitvavo – reduced fees stablecoin pairs](https://bitvavo.com/en/news/reducedfees-usdc-usdt)
- Taker-fee geldt voor orders die direct matchen (alle market orders); maker-fee voor limietorders die liquiditeit toevoegen — [Bitvavo support – trading fee](https://support.bitvavo.com/hc/en-us/articles/4405175148689)
- API-limiet: standaard 1.000 weight points per minuut voor REST-requests en WebSocket-acties; geauthenticeerd geteld over het account, ongeauthenticeerd per IP; bij overschrijding 1 minuut blokkade (geauthenticeerd) of 15 minuten (ongeauthenticeerd) — [Bitvavo docs – rate limits](https://docs.bitvavo.com/docs/rate-limits/)
- De API heeft REST- en WebSocket-varianten, incl. endpoint voor de eigen fee-tier — [Bitvavo docs – get account fees](https://docs.bitvavo.com/docs/websocket-api/get-account-fees/)
- Bitvavo is een Nederlandse aanbieder met AFM-vergunning — [cryptoticker.io – Binance-alternatieven met MiCA-vergunning](https://cryptoticker.io/nl/binance-nederland-alternatieven-mica-vergunning/)

**Kraken**
- Kraken Pro basistier (Belgische pagina): 0,20% maker / 0,35% taker spot; laagste tier 0,00% maker / 0,07% taker; tariefschema's verschillen per regionale pagina, geen NL-specifiek schema gevonden — [Kraken Pro fees (BE)](https://www.kraken.com/be/pro/fees); [Kraken Pro fees](https://www.kraken.com/pro/fees)
- De Kraken+-feekorting geldt niet voor API-transacties op Kraken Pro — [Kraken support (NL) – handelsvergoedingen](https://support.kraken.com/nl/articles/201893638-how-trading-fees-work-on-kraken)
- Spot WebSocket v2 (wss://ws.kraken.com/v2) is aanbevolen voor nieuwe integraties; spot-limieten gelden op accountniveau gedeeld over REST, WebSocket en FIX; handelslimieten zijn teller-gebaseerd per valutapaar en afhankelijk van verificatieniveau — [Kraken docs – spot WS intro](https://docs.kraken.com/api/docs/guides/spot-ws-intro); [Kraken docs – rate limits](https://docs.kraken.com/exchange/guides/general/ratelimits); [Kraken support – trading rate limits](https://support.kraken.com/hc/en-us/articles/360045239571-Trading-rate-limits)

**Coinbase**
- Coinbase Advanced gebruikt een maker/taker-model met tiers op basis van volume; het exacte tarief per land is pas na inloggen zichtbaar — [Coinbase help – Advanced fees](https://help.coinbase.com/en/coinbase/trading-and-funding/advanced-trade/advanced-trade-fees)
- Secundaire bronnen (2026): EU-instaptier sinds september 2026 0,25% maker / 0,50% taker, MiCA-vergunning via Luxemburg (CSSF); oudere vergelijkingen noemen 0,40% / 0,60% (conflict) — [cryptoticker.io – Coinbase Advanced review](https://cryptoticker.io/nl/coinbase-advanced/review/); [Datawallet – Coinbase fees](https://www.datawallet.com/crypto/coinbase-fees)

**Binance**
- Binance verliet Nederland in 2023 na het niet verkrijgen van registratie — [The Block](https://www.theblock.co/amp/post/235084/binance-exits-the-netherlands)
- Per 14 oktober 2026 staat Binance niet in het ESMA-register van MiCA-vergunde aanbieders; sinds 1 juli 2026 (einde overgangsperiodes) mogen alleen CASP-vergunde beurzen EU-klanten bedienen — [cryptoticker.io](https://cryptoticker.io/nl/binance-nederland-alternatieven-mica-vergunning/)
- Binance diende in januari 2026 een MiCA-aanvraag in Griekenland in; bronnen melden voor juni 2026 afwijzing dan wel intrekking; Binance zegt de EU niet te willen verlaten — [Fortune](https://fortune.com/2026/01/22/binance-files-for-crucial-eu-wide-license-creates-greek-holding-company); [Dutch IT Channel, 25 juni 2026](https://www.dutchitchannel.nl/news/754249/binance-wil-eu-niet-verlaten-ondanks-afgekeurde-vergunningsaanvraag)

### Inferences
- Crypto-exchanges zijn de enige categorie waar 24/7-handel, een officiële API, geen minimum-ordertarief in euro's en (naar algemene praktijk) gratis publieke WebSocket-marktdata samenkomen; daardoor zijn de kosten per trade procentueel en niet door een minimumtarief gedomineerd.
- Binance valt voor een NL-ingezetene af.

### Gaps
- Dat publieke WebSocket-marktdata gratis is bij Bitvavo/Kraken/Coinbase is gangbaar maar niet expliciet in een bron bevestigd in dit onderzoek. Een aggregator noemt voor Kraken 50 publieke subscripties/seconde per verbinding en 150 verbindingen per IP ([apis.io](https://apis.io/rate-limits/kraken/kraken-rate-limits/)) – niet bevestigd door Kraken.
- Sandbox/paper trading bij crypto-exchanges: niet gevonden (uit geheugen, ongeverifieerd: Bitvavo en Kraken spot hebben geen volwaardige spot-sandbox; Coinbase heeft een beperkte sandbox).
- Minimumstorting, minimale ordergrootte en EUR-stortingskosten (iDEAL/SEPA) niet bevestigd.
- Een NL-specifiek Kraken-tarief niet gevonden; uit geheugen (ongeverifieerd) is het gangbare instaptarief 0,25% maker / 0,40% taker, wat afwijkt van de Belgische pagina.

## 8. Goedkoopste realistische optie voor veel kleine intraday-trades met EUR 500–2.000 (rekenvoorbeelden per round-trip)

### Takeaway
Op basis van de gevonden tarieven is voor veel kleine trades een crypto-exchange met procentuele fee (Bitvavo: 0,30%–0,50% per round-trip, of 0,10% op USDC-markten) goedkoper in euro's dan een aandelenbroker met minimumtarief (IBKR: circa EUR 2,50–6 per round-trip, ongeacht de ordergrootte); voor aandelen is IBKR de enige bevestigde officiële-API-route met Euronext, en paper trading (IBKR, Alpaca, Trading 212 demo, Capital.com demo) is de goedkoopste manier om te testen.

### Cited Findings
- Bitvavo basistier 0,15% maker / 0,25% taker; USDC-markten 0,05% — [Bitvavo – fees](https://www.bitvavo.com/en/fees)
- Kraken Pro basistier 0,20% maker / 0,35% taker (BE-pagina) — [Kraken Pro fees (BE)](https://www.kraken.com/be/pro/fees)
- Coinbase Advanced EU-instap 0,25% maker / 0,50% taker (secundair) — [cryptoticker.io](https://cryptoticker.io/nl/coinbase-advanced/review/)
- IBKR Europese aandelen 0,05% met minimum EUR 1,25 (bron A) of EUR 3 (bron B) per order — [eupersonalfinance.eu](https://www.eupersonalfinance.eu/nl/articles/interactive-brokers-kosten); [financieelonafhankelijkblog.nl](https://www.financieelonafhankelijkblog.nl/interactive-brokers-nederland-review)
- IBKR US Securities Snapshot and Futures Value Bundle USD 10/maand (vrijgesteld bij USD 30 commissie) — [IBKR – Market Data Pricing](https://www.interactivebrokers.com/en/pricing/market-data-pricing.php)

### Inferences
Rekenvoorbeelden (eigen berekening op basis van bovenstaande tarieven; exclusief spread/slippage, die bij intraday vaak groter is dan de fee):

| Platform | Aanname | Positie EUR 500 | Positie EUR 1.000 | Positie EUR 2.000 | Round-trip % (bij EUR 1.000) |
|---|---|---|---|---|---|
| Bitvavo, 2x taker | 0,25% per kant | EUR 2,50 | EUR 5,00 | EUR 10,00 | 0,50% |
| Bitvavo, 2x maker | 0,15% per kant | EUR 1,50 | EUR 3,00 | EUR 6,00 | 0,30% |
| Bitvavo, USDC-markt | 0,05% per kant | EUR 0,50 | EUR 1,00 | EUR 2,00 | 0,10% (plus eenmalig EUR<->USDC à 0,10%) |
| Kraken Pro, 2x taker | 0,35% per kant | EUR 3,50 | EUR 7,00 | EUR 14,00 | 0,70% |
| Kraken Pro, 2x maker | 0,20% per kant | EUR 2,00 | EUR 4,00 | EUR 8,00 | 0,40% |
| Coinbase Advanced, 2x taker | 0,50% per kant | EUR 5,00 | EUR 10,00 | EUR 20,00 | 1,00% |
| IBKR Euronext, min. EUR 1,25 | minimum bindend t/m EUR 2.500 | EUR 2,50 | EUR 2,50 | EUR 2,50 | 0,25% |
| IBKR Euronext, min. EUR 3 | minimum bindend t/m EUR 6.000 | EUR 6,00 | EUR 6,00 | EUR 6,00 | 0,60% |

- Bij IBKR zijn de kosten per trade vast, dus hoe groter de positie hoe lager het percentage; bij 10 round-trips per dag met EUR 1.000 kost dat EUR 25–60 per dag (2,5%–6% van het kapitaal per dag), wat veel kleine intraday-trades met dit startbedrag feitelijk onrendabel maakt. Daar komen maandelijkse datakosten bij.
- Bij Bitvavo kosten 10 taker-round-trips per dag met EUR 1.000 circa EUR 50 (5%); met maker-orders EUR 30; op USDC-markten EUR 10. Ook dit vergt een strategie met een verwachte bruto-edge ruim boven 0,1%–0,5% per trade.
- Conclusie voor de testfase: eerst (gratis) paper trading; voor live met EUR 500–2.000 zijn weinig, grotere trades goedkoper dan veel kleine. Laagste variabele kosten: Bitvavo (crypto, vooral maker/USDC-paren). Voor aandelen met officiële API: IBKR, mits het EUR 1,25-minimum klopt.
- Commissievrije routes (Trading 212 API, eventueel Alpaca) zouden op papier goedkoper zijn voor aandelen, maar zijn beperkt door respectievelijk alleen-market-orders/bèta en onbevestigde NL-toegang; de kosten zitten daar in spread en valutaconversie.

### Gaps
- Spreads en slippage zijn niet gekwantificeerd; voor intraday op kleine NL-aandelen of illiquide cryptoparen kunnen die de fee overtreffen.
- IBKR-minimum (EUR 1,25 vs EUR 3) en eventuele beurs-/clearingtoeslagen moeten op de officiële tariefpagina worden gecontroleerd voordat de tabel als hard wordt gepresenteerd.
- Belasting (box 3) en eventuele stortings-/opnamekosten zijn buiten beschouwing gelaten.
- Trading 212- en Alpaca-kosten per round-trip niet doorgerekend wegens ontbrekende geverifieerde tarieven.
