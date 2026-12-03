# Haalbaarheid van flitshandel, scalping en intraday momentum voor een particuliere belegger met een zelfgebouwde (LLM-)agent

Onderzoeksnotities, stand 3 december 2026. Perspectief: Nederlandse particulier, klein testkapitaal.

Opmerking over verificatie: de meeste cijfers komen uit zoekresultaat-samenvattingen van de genoemde primaire bronnen. Het rechtstreeks openen van afm.nl, euronext.com, alexandria.unisg.ch en concretumgroup.com was in deze sessie niet mogelijk (hosts geblokkeerd in de netwerkinstellingen). Waar een cijfer alleen via een secundaire bron is bevestigd, staat dat erbij. Rekenvoorbeelden staan onder "Inferences" en zijn eigen berekeningen op basis van de geciteerde invoer.

## 1. Wat zeggen empirische studies over de winstgevendheid van particuliere daytraders?

### Takeaway
In elke grote dataset verliest de ruime meerderheid: 97% van de volhardende daytraders in Brazilië, minder dan 1% structureel winstgevend in Taiwan, 74-89% verliezende CFD-rekeningen in de EU en 68% verliezende turbobeleggers in Nederland. Vaker handelen vergroot de kans op verlies; er is geen bewijs dat mensen het door oefening leren.

### Cited Findings

Brazilië (Chague, De-Losso & Giovannetti, "Day Trading for a Living?")
- Van de personen die in 2013-2015 daytraden in de Braziliaanse aandelenfuturesmarkt en dit minstens 300 dagen volhielden, verloor 97% geld. — [Working paper abstract](https://repositorioslatinoamericanos.uchile.cl/handle/2250/5040005)
- Slechts 0,4% verdiende meer dan een bankbediende; de beste individu verdiende circa US$310 per dag, met hoge volatiliteit. — [Working paper abstract](https://repositorioslatinoamericanos.uchile.cl/handle/2250/5040005)
- De SSRN-versie noemt iets andere cijfers: 1,1% verdiende meer dan het Braziliaanse minimumloon en 0,5% meer dan het startsalaris van een bankbediende. Het zijn twee versies van dezelfde analyse. — [SSRN 3423101](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=3423101)
- De auteurs vinden geen bewijs dat individuen beter worden door te daytraden. — [Working paper abstract](https://repositorioslatinoamericanos.uchile.cl/handle/2250/5040005)
- Vervolgstudie (2025, Brazilian Review of Finance): tijdens COVID liep het aantal actieve daytraders in Brazilië op tot circa 100.000 per dag; conclusie is dat daytraden systematisch vermogen overdraagt van particulieren naar financiële instellingen. — [RBFin](https://periodicos.fgv.br/rbfin/article/view/94291)

Taiwan (Barber, Lee, Liu & Odean)
- "The Cross-Section of Speculator Skill: Evidence from Day Trading" (Journal of Financial Markets 2014, vol. 18, p. 1-24) gebruikt de volledige transactiedata van de Taiwanese beurs over 15 jaar (1992-2006). Minder dan 1% van de daytraders verdient voorspelbaar en betrouwbaar een positief rendement na kosten. — [IDEAS/RePEc](https://ideas.repec.org/a/eee/finmar/v18y2014icp1-24.html)
- De 500 best gerangschikte daytraders verdienden 61,3 basispunten per dag vóór kosten en 37,9 bp per dag na kosten; de laagst gerangschikte verdienden -11,5 bp vóór en -28,9 bp na kosten. — [IDEAS/RePEc](https://ideas.repec.org/a/eee/finmar/v18y2014icp1-24.html)
- Werkversies noemen verschillende absolute aantallen voorspelbaar winstgevende traders (ongeveer 1.000 per jaar in de ene versie, de 4.000 meest winstgevende in een andere); het aantal hangt dus af van de versie. — [Working paper Odean, Berkeley](https://faculty.haas.berkeley.edu/odean/papers/day%20traders/Day%20Trading%20Skill%20110523.pdf)
- Vervolgpaper "Learning, Fast or Slow" (Review of Asset Pricing Studies 2020, vol. 10(1), p. 61-93; eerder "Do Day Traders Rationally Learn About Their Ability?"): het geaggregeerde resultaat van daytraders is negatief, 74% van het daytrade-volume komt van traders met een verlieshistorie, en de bevindingen passen bij overmoed en vertekend leren, niet bij rationeel leren. — [IDEAS/RePEc](https://ideas.repec.org/a/oup/rasset/v10y2020i1p61-93..html)
- Een werkversie meldt dat 80% van alle daytraders binnen twee jaar stopt. — [Working paper Odean, Berkeley](https://faculty.haas.berkeley.edu/odean/papers/day%20traders/day%20trading%20and%20learning%20110217.pdf)

EU: CFD's (ESMA)
- Analyses van nationale toezichthouders lieten zien dat 74-89% van de particuliere CFD-rekeningen doorgaans geld verliest, met gemiddelde verliezen per klant van €1.600 tot €29.000. — [ESMA persbericht 27 maart 2018](https://www.esma.europa.eu/node/84933)
- Sinds de productinterventie moeten aanbieders een aanbiederspecifiek verliespercentage in een standaardwaarschuwing tonen. — [ESMA notice](https://www.esma.europa.eu/sites/default/files/library/esma35-43-1135_notice_of_pi_decisions_on_cfds_and_binary_options.pdf)

Nederland: turbo's (AFM)
- AFM-onderzoek (transactiedata van vier grote Nederlandse aanbieders, juni 2017 tot juni 2018, gepubliceerd maart 2020): gemiddeld 68% van de beleggers lijdt verlies op turbo's. — [AFM factsheet](https://www.afm.nl/~/profmedia/files/onderwerpen/turbo/afm-turbos-factsheet-ned.pdf)
- Het gemiddelde verlies was €2.680 per belegger; het gemiddelde resultaat per transactie was -2,9%. — [AFM nieuwsbericht maart 2020](https://www.afm.nl/en/nieuws/2020/mrt/turbos-risico)
- Hoe vaker beleggers handelen, hoe groter de kans op verlies: 88% van de beleggers met meer dan 500 transacties leed verlies. — [AFM factsheet](https://www.afm.nl/~/profmedia/files/onderwerpen/turbo/afm-turbos-factsheet-ned.pdf)
- Het onderzoek leidde tot de Nederlandse turbobeperkingen, waaronder een verplichte risicowaarschuwing met het verliespercentage per aanbieder. — [AFM besluit turbo's](https://www.afm.nl/~/profmedia/files/publicaties/2021/turbos-beperking-besluit-nl.pdf?la=nl-NL)

### Inferences
- De cijfers zijn opvallend consistent over drie continenten, vier productsoorten (futures, aandelen, CFD's, turbo's) en ruim dertig jaar. Dat maakt het onwaarschijnlijk dat de uitkomst een eigenaardigheid van één markt is.
- De Braziliaanse en AFM-cijfers laten beide zien dat meer activiteit slechter uitpakt (97% bij 300+ dagen; 88% bij 500+ transacties). Een agent die veel korte posities achter elkaar inneemt, zit per constructie in de slechtst presterende groep.
- De beste 500 Taiwanese daytraders hielden netto 37,9 bp per dag over. Dat is minder dan de retourkosten van één transactie van €1.000 bij een Nederlandse vasteprijsbroker (zie vraag 4). De lat voor een klein account ligt dus hoger dan wat de absolute top in Taiwan haalde.
- Deze studies gaan over menselijke, discretionaire traders. Ze bewijzen niet dat een systematische agent verliest, maar ze tonen wel dat de tegenpartij (professionele partijen) structureel wint en dat kosten de doorslag geven.

### Gaps
- Geen studie gevonden die specifiek de resultaten van particuliere algoritmische of API-handelaren meet; al het bewijs gaat over particuliere daytraders in het algemeen.
- De exacte formulering van het "97% verliest"-cijfer in het Taiwanese leerpaper was in de zoekresultaten afgekapt; alleen de 74%-volumebevinding is bevestigd.
- Recente AFM-cijfers (na 2020) over Nederlandse particuliere daytraders of over verliespercentages per turboaanbieder zijn niet gevonden. afm.nl kon niet rechtstreeks worden geopend.
- Geen bijgewerkt ESMA-breed verliespercentage voor CFD's na 2018 gevonden.

## 2. Hoe werkt professionele HFT en waarom kan een particulier met broker-API en LLM niet op snelheid concurreren?

### Takeaway
Professionele snelheidsraces worden beslist in 5-10 microseconden door een handvol firma's met co-locatie en eigen hardware. Een retailopstelling met een LLM is ruwweg honderdduizend keer trager, dus elke strategie die van snelheid afhangt is uitgesloten.

### Cited Findings
- Aquilina, Budish & O'Neill (Quarterly Journal of Economics 2022, 137(1), p. 493-564), op basis van berichtendata van de London Stock Exchange: de typische snelheidsrace wordt beslist in 5-10 microseconden. — [NBER w29011](https://www.nber.org/papers/w29011)
- De zes grootste firma's zijn betrokken bij meer dan 80% van alle gewonnen en verloren races. — [BIS working paper 955](https://www.bis.org/publ/work955.pdf)
- Circa 22% van het FTSE 100-handelsvolume vindt plaats in zulke races; de gemiddelde race is iets meer dan een halve tick waard (ongeveer 2 GBP); de "latency arbitrage tax" is circa 0,42 bp van het totale volume. — [Harvard Law School Forum](https://corpgov.law.harvard.edu/2021/11/05/quantifying-the-high-frequency-trading-arms-race)
- Euronext biedt co-locatie aan in een Aruba-datacenter in Bergamo (Italië), gericht op latency in het microsecondebereik, voor banken, brokers, market makers en HFT-firma's, met dedicated glasvezel tot 10 Gbps. — [Euronext colocation services](https://euronext.com/en/technology/colocation-services)
- Optiver (Amsterdam, 1986) bouwt met low-latency C++, FPGA's en eigen hardware. — [Optiver technology blog](https://www.optiver.com/insights/technology-blog/fpga-hardware-at-optiver-making-impact-at-speed-and-scale/)
- IMC (Amsterdam, 1989) handelt volgens een brancheoverzicht in meer dan 200.000 effecten op ruim 100 handelsplatformen; Flow Traders is een aan Euronext genoteerde market maker in ETP's met hoofdkantoor in Amsterdam. Dit is een secundaire bron. — [Built In](https://builtin.com/articles/top-high-frequency-trading-companies)
- AFM, State of the Capital Markets 2025: gemiddeld staan de top-3 firma's 58% van de tijd "at the touch" (op de beste bied- of laatprijs) in aandelen; concentratie aan de touch hangt positief samen met de spread. — [AFM State of the Capital Markets 2025](https://www.afm.nl/~/profmedia/files/rapporten/2025/state-of-the-capital-markets-2025.pdf)
- In 2020 onthulde een Nederlandse krant dat Euronext Amsterdam via het Optiq-systeem sommige handelaren eerder handelsinformatie gaf; handelsplatformen moeten verschillen in latency publiceren. — [Oxford Business Law Blog](https://blogs.law.ox.ac.uk/business-law-blog/blog/2021/03/informational-advantages-euronexts-trading-system-colocation-and)
- AFM-rapport over HFT (2010) beschrijft latencyreductie via co-locatie en sponsored access, en stelt dat HFT op zichzelf geen marktmisbruik is. — [AFM HFT-rapport](https://www.afm.nl/~/profmedia/files/rapporten/2010/hft-report-engels.pdf)

### Inferences
- Een race van 5-10 microseconden tegenover een LLM-beslissing van 1-10 seconden (vraag 3) is een verschil van vijf tot zes ordes van grootte. Dit is niet in te halen met een betere server of een snellere broker.
- De winst per race is klein (circa 2 GBP) en wordt verdiend door schaal: miljoenen races, minimale kosten per transactie, eigen beurslidmaatschap. Een particulier betaalt per transactie een veelvoud van die winst aan commissie.
- Market making (aan beide kanten quoten en de spread verdienen) vereist dat je bovenaan de wachtrij staat en quotes binnen microseconden kunt intrekken. Zonder dat wordt een particuliere limietorder vooral geraakt wanneer de prijs er doorheen gaat (adverse selection).
- De particulier is in deze markt de klant van de market makers, niet hun concurrent.

### Gaps
- Geen primaire bron gevonden met concrete latencycijfers (nanoseconden) van Optiver, IMC of Flow Traders zelf.
- Geen gecontroleerde resultaten over 2025 voor de drie Amsterdamse firma's gevonden; de omzetcijfers in blogs spreken elkaar tegen en zijn daarom weggelaten. De jaarverslagen van Flow Traders (beursgenoteerd) zijn de aangewezen bron.

## 3. Welke latency is realistisch voor een retailopstelling, en welke tijdshorizonnen volgen daaruit?

### Takeaway
Een retailketen (marktdata, LLM, order) kost in totaal ruwweg één tot enkele tientallen seconden per beslissing, met marktdata die al gebundeld en vertraagd binnenkomen. Realistisch zijn daarom horizonnen van minuten tot dagen, niet seconden.

### Cited Findings
- Interactive Brokers TWS API: top-of-book data worden als snapshots geleverd, elke 250 ms voor aandelen, futures en indices en elke 100 ms voor opties; het is geen tick-voor-tick feed. — [IBKR TWS API documentatie](https://www.interactivebrokers.com/docs/tws-api/doc/market-data-live/top-of-book-l-1/market-data-update-frequency)
- IBKR Web API (v1.0): 500 ms snapshotinterval voor alle producten. — [IBKR Web API documentatie](https://www.interactivebrokers.com/docs/web-api/v1/endpoints/market-data/market-data-update-frequency)
- Orderlatency, anekdotisch: een ontwikkelaar mat mediaan 180 ms uitvoeringstijd voor Amerikaanse aandelen vanaf een server in Northern Virginia. — [DEV Community review](https://dev.to/pickuma/interactive-brokers-api-review-what-retail-traders-actually-get-1n6d)
- Orderlatency, anekdotisch: circa 620 ms van PlaceOrder tot PreSubmitted, met de server in een andere regio dan het account. — [QuantConnect forum](https://www.quantconnect.com/forum/discussion/19382/significant-delays-in-interactive-brokers-live-trading-when-placing-multiple-orders-sequentially/)
- LLM-latency, test van één ontwikkelaar (maart 2026, drie runs per promptgrootte): Claude Haiku 4.5 circa 597 ms tot het eerste token; Claude Sonnet 4 circa 900 ms tot het eerste token en ongeveer 53 tokens per seconde. — [DEV Community latencytest](https://dev.to/kunal_d6a8fea2309e1571ee7/5-llm-apis-tested-for-latency-real-data-2026-3e4o)
- De totale responstijd hangt af van zowel de tijd tot het eerste token als de doorvoersnelheid; een snel eerste token garandeert geen snel volledig antwoord. — [DEV Community latency-overzicht](https://dev.to/kunal_d6a8fea2309e1571ee7/llm-latency-benchmarks-2026-6-levers-to-hit-sub-500ms-ttft-386o)

### Inferences
- Rekenvoorbeeld keten: marktdata tot 250-500 ms oud, plus LLM circa 0,9 s tot het eerste token en bij 53 tokens/s nog eens circa 4-6 s voor een antwoord van 200-300 tokens, plus 0,2-0,6 s orderroute. Totaal ongeveer 5-8 seconden per beslissing; met een redenerend model of meerdere tool-aanroepen eerder tientallen seconden.
- Daarmee is alles onder ongeveer een minuut onhaalbaar als de LLM in de beslislus zit. Werkbare horizonnen: posities van tientallen minuten tot uren (intraday swing) of dagen tot weken.
- Praktische architectuur die hieruit volgt: de LLM beslist traag (plan, selectie, parameters), en vooraf geplaatste limiet-, stop- en bracketorders bij de broker handelen de snelle uitvoering af. De LLM hoort niet in het snelle pad.
- Op een horizon van uren of dagen doet latency er nauwelijks toe; daar verschuift het probleem volledig naar de vraag of er een voorspellend voordeel is dat de kosten overtreft (vraag 4 en 5).

### Gaps
- Geen officieel cijfer van IBKR voor de round-trip orderlatency van particuliere accounts gevonden; de genoemde waarden zijn metingen van individuele gebruikers.
- Geen gezaghebbende, onafhankelijke LLM-latencybenchmark voor de modellen van eind 2026 gevonden; de cijfers komen uit een blogtest met kleine steekproef en oudere modellen. Eigen meting met de werkelijke prompts is nodig.
- Geen documentatie gevonden over API-latency of API-beschikbaarheid bij Nederlandse retailbrokers zoals DEGIRO.

## 4. Kostendrempels: hoe bepalen spread, commissie en slippage de break-even bij kleine accounts?

### Takeaway
Bij een positie van €1.000 domineert de vaste commissie: retourkosten lopen van circa 0,08% (IBKR, Amerikaanse large-cap) tot circa 0,64% (DEGIRO, AEX-aandeel). Bij winstdoelen van 0,5-1% per trade is dan een trefkans van 58% tot ruim boven 80% nodig, of is winst rekenkundig onmogelijk.

### Cited Findings
- Spread AEX-aandelen op Euronext: gemiddeld 3,9 bp in een rustige markt en 4,6 bp tijdens de verkoopgolf van begin augustus 2024; het gemiddelde op alternatieve platformen (MTF's) was toen 8,2 bp. Spread is gedefinieerd als de gemiddelde bied-laatspread van de dag in basispunten van de midprijs. — [Euronext, "Volatility spikes and market quality resiliency since August 2024"](https://www.euronext.com/en/news/volatility-spikes-and-market-quality-resiliency-august-2024)
- Hetzelfde rapport bevat een interne inconsistentie voor de CAC 40 (4,0 bp in de tekst, 5,5 bp in de tabel); de AEX-cijfers zijn consistent. — [Euronext rapport (download)](https://euronext.com/en/media/12388/download)
- DEGIRO, tarieven per 1 januari 2026 volgens een reviewsite: aandelen op Euronext Amsterdam €2 commissie plus €1 handelingskosten; Amerikaanse aandelen €1 plus €1 handelingskosten. — [Financer.nl](https://financer.nl/investeren/beleggen-degiro/)
- DEGIRO rekent daarnaast €2,50 aansluitkosten per beurs per jaar, volgens een review. — [Curvo](https://curvo.eu/nl/artikel/degiro-review)
- Interactive Brokers, Europese aandelen (tiered): 0,05% van de transactiewaarde met een minimum van €1,25 per order en een maximum van €29. — [IBKR commissies Europa](https://www.interactivebrokers.ie/en/pricing/commissions-stocks-europe.php)
- Interactive Brokers, vast tarief: €3 per transactie voor West-Europese aandelen bij gangbare ordergroottes; boven €6.000 geldt 0,05%. — [IBKR Ierland](https://www.interactivebrokers.ie/en/trading/products-stocks.php)
- Interactive Brokers, Amerikaanse aandelen (tiered): USD 0,0035 per aandeel in de laagste volumeschijf. — [IBKR commissies VS](https://www.interactivebrokers.com/en/pricing/commissions-stocks.php?region=americas)
- Ter vergelijking, wat professionals aan snelheidsraces kwijt zijn: circa 0,42 bp van het volume. — [Harvard Law School Forum](https://corpgov.law.harvard.edu/2021/11/05/quantifying-the-high-frequency-trading-arms-race)

### Inferences

Formule. Bij een symmetrisch winstdoel en stop van g% en retourkosten van c% geldt voor break-even: p x (g - c) = (1 - p) x (g + c), dus p = 0,5 + c / (2g). Retourkosten = 2 x commissie + de volledige spread (een halve spread bij instap en een halve bij uitstap, bij marktorders). Extra slippage is hier op nul gezet, dus dit zijn ondergrenzen.

Voorbeeld A: €1.000 in een AEX-aandeel
- DEGIRO: 2 x €3 = €6,00 commissie (0,60%) plus spread 3,9 bp = €0,39. Totaal circa €6,39 = 0,64%.
- IBKR tiered: 2 x €1,25 = €2,50 (0,25%) plus €0,39 spread. Totaal circa €2,89 = 0,29%. Beurs- en clearingkosten komen bij tiered nog bovenop.
- IBKR vast: 2 x €3 = €6,00 plus €0,39 = circa 0,64%.

Voorbeeld B: circa €1.000 (rond USD 1.000) in een Amerikaanse large-cap
- DEGIRO: 2 x €2 = €4,00 (0,40%) plus spread. Totaal circa 0,41%, exclusief valutakosten voor EUR/USD-omwisseling (niet onderbouwd, zie Gaps).
- IBKR tiered: bij een aandeel van USD 200 zijn dat 5 aandelen; per aandeel USD 0,0035 geeft minder dan het minimum per order. Met een aangenomen minimum van USD 0,35 per order: 2 x 0,35 = USD 0,70 (0,07%) plus circa 1 bp spread. Totaal circa 0,08%. Het minimum en de spread van 1 bp zijn aannames, zie Gaps.

Vereiste trefkans bij symmetrisch winstdoel/stop:

| Retourkosten | Doel 0,25% | Doel 0,5% | Doel 1% | Doel 2% |
|---|---|---|---|---|
| 0,64% (AEX via DEGIRO) | onmogelijk | onmogelijk (114%) | 82% | 66% |
| 0,41% (VS via DEGIRO, excl. valuta) | onmogelijk | 91% | 70,5% | 60% |
| 0,29% (AEX via IBKR tiered) | onmogelijk (108%) | 79% | 64,5% | 57% |
| 0,08% (VS via IBKR tiered) | 66% | 58% | 54% | 52% |

- Kostenlast bij één retourtransactie per handelsdag (circa 250 dagen): 0,64% wordt circa 160% van de positie per jaar; 0,29% circa 72%; 0,08% circa 20%. Zoveel bruto voordeel moet de strategie leveren om op nul uit te komen.
- De spread zelf (circa €0,39 op €1.000) is bij AEX-aandelen verwaarloosbaar naast de commissie. Voor kleine accounts is de brokerkeuze de grootste kostenhefboom, niet de marktkwaliteit.
- Vaste kosten per order schalen omgekeerd met positiegrootte: de €6 retour bij DEGIRO is 0,60% op €1.000 maar 0,06% op €10.000. Testen met klein kapitaal geeft dus een structureel te somber kostenbeeld ten opzichte van een groter account, en omgekeerd is een backtest zonder vaste kosten voor een klein account veel te rooskleurig.
- Scalping (doelen van 0,1-0,3%) is bij alle Nederlandse retailkosten rekenkundig uitgesloten, behalve bij de laagste IBKR-tarieven op Amerikaanse aandelen, en vereist daar nog steeds 66% trefkans bij een doel van 0,25%.
- Turbo's en CFD's verlagen de zichtbare commissie maar verplaatsen de kosten naar spread, financiering en hefboom; de verliescijfers uit vraag 1 (68% en 74-89%) gaan juist over die producten.

### Gaps
- Geen officiële DEGIRO-tariefkaart kunnen openen; de tarieven komen van reviewsites en moeten in de actuele prijslijst worden gecontroleerd.
- De valutakosten bij DEGIRO en IBKR voor EUR/USD zijn niet onderbouwd met een bron en ontbreken in de berekening; ze verhogen de kosten van voorbeeld B.
- Het minimum van USD 0,35 per order bij IBKR tiered is niet bevestigd door de zoekresultaten; een IBKR-pagina noemt USD 0,35 alleen als rekenvoorbeeld voor 100 aandelen. Als het vaste tarief met een hoger minimum geldt, liggen de kosten in voorbeeld B hoger.
- Geen bron gevonden voor de typische spread van Amerikaanse large-caps; de 1 bp is een aanname.
- Geen empirische cijfers gevonden over werkelijke slippage bij particuliere marktorders op Euronext Amsterdam.
- De regel dat Euronext in de IBKR-commissietabel onder het tarief van 0,05% valt, is niet expliciet bevestigd.

## 5. Is er academisch bewijs dat intraday momentum of andere korte-termijnstrategieën na kosten werken?

### Takeaway
Er is één degelijk peer-reviewed effect (Gao e.a.: het eerste halfuur voorspelt het laatste halfuur), maar de voorspelkracht is klein (R² 1,6%). De spectaculaire backtests van Zarattini e.a. zijn working papers van auteurs met een commercieel belang, gebruiken hefboom en zeer lage kostenaannames, en onafhankelijke replicaties vallen zwakker uit of komen na kosten op nul.

### Cited Findings

Gao, Han, Li & Zhou, "Market Intraday Momentum" (Journal of Financial Economics 2018, 129(2), p. 394-414)
- Op basis van hoogfrequente data van de S&P 500-ETF over 1993-2013 voorspelt het rendement van het eerste halfuur (gemeten vanaf het slot van de vorige dag) het rendement van het laatste halfuur. — [EconPapers](https://econpapers.repec.org/RePEc:eee:jfinec:v:129:y:2018:i:2:p:394-414)
- De voorspellende R² is 1,6% in-sample en 1,2% out-of-sample. — [Working paper, Notre Dame](https://www3.nd.edu/~zda/intramom.pdf)
- Een eerdere versie gebruikte de periode 4 januari 1999 tot 31 december 2012; de steekproef verschilt dus per versie. — [Alpha Architect](https://alphaarchitect.com/2014/08/attention-prop-traders-the-first-half-hour-of-trading-predicts-the-last-half-hour/)
- Latere studies vinden het patroon ook in grondstoffenfutures en Chinese ETF's. — [Springer, Review of Quantitative Finance and Accounting 2024](https://link.springer.com/article/10.1007/s11156-024-01319-8)
- Een secundaire samenvatting stelt dat het effect statistisch en economisch significant blijft na handelskosten. — [QuantConnect research](https://www.quantconnect.com/research/15348/intraday-etf-momentum/p1)

Zarattini, Aziz & Barbon, "Beat the Market: An Effective Intraday Momentum Strategy for S&P500 ETF (SPY)" (Swiss Finance Institute Research Paper 24-97; working paper, eerste versie mei 2024)
- Gerapporteerd resultaat over 2007 tot begin 2024: totaalrendement 1.985% na kosten, 19,6% per jaar, Sharpe-ratio 1,33. — [SFI publicatiepagina](https://www.sfi.ch/de/publications/n-24-97-beat-the-market-an-effective-intraday-momentum-strategy-for-s-p500-etf-spy)
- Maximale terugval -25% over mei 2007 tot april 2024. — [CXO Advisory](https://www.cxoadvisory.com/momentum-investing/complex-intraday-time-series-momentum-strategy-applied-to-spy/)
- De backtest rekent volgens een secundaire bron met USD 0,0035 commissie per aandeel (het instaptarief van Interactive Brokers); de Sharpe-ratio loopt op tot 3,50 als de VIX boven 40 staat. — [Quantified Strategies](https://quantifiedstrategies.substack.com/p/systematic-intraday-trend-following)
- De regels: een "noise area"-band rond de openingskoers op basis van de gemiddelde beweging per tijdstip over de voorgaande 14 dagen, met VWAP als tweede voorwaarde; een open implementatie hanteert een maximale hefboom van 4. — [QuantConnect backtest](https://quantconnect.com/terminal/cache/embedded_backtest_32f62726550888da5f2a06694ac37930.html)
- Gebruikers die de strategie nabouwden melden lagere rendementen en een zeer lage Sharpe-ratio dan in het paper. — [TradingView script](https://in.tradingview.com/script/gJeM3LZ5-Out-of-the-Noise-Intraday-Strategy-with-VWAP-YuL)
- De auteurs zijn verbonden aan Concretum Research, Peak Capital Trading en Bear Bull Traders (een handelsfirma en een daytrade-opleider) naast de Universiteit van St. Gallen. — [Paper, Universiteit St. Gallen](https://alexandria.unisg.ch/server/api/core/bitstreams/a99aba00-f967-49b3-aceb-f544dc386e0b/content)

Zarattini & Aziz, "Can Day Trading Really Be Profitable?" (opening range breakout, SSRN 4416622)
- Een 5-minuten opening-range-breakout op QQQ haalde 33,2% per jaar tegenover 14,9% voor buy-and-hold over januari 2016 tot februari 2023, met 1.795 trades en nul slippage aangenomen. — [CXO Advisory](https://www.cxoadvisory.com/technical-trading/day-trading-with-an-opening-range-breakout-strategy)
- Dezelfde signalen geven 676% op QQQ en 1.484% op het gehefboomde TQQQ; het verschil komt uit de hefboom van het fonds. Volgens dezelfde analyse maakt het weglaten van één maandag de klassieke variant verlieslatend. — [QuantInsti](https://www.quantinsti.com/articles/opening-range-breakout-strategy/)
- Een replicatie op vijf indices (NQ, SPX, Dow, DAX, FTSE via CFD's) reproduceerde het brutoresultaat, maar netto kwam het uit op nul. Dit is een blog, geen peer-reviewed weerlegging. — [MQL5 blog](https://www.mql5.com/en/blogs/post/776235)

LLM-handelsagenten
- FINSABER (Li, Kim, Cucuringu & Ma, arXiv 2505.07078): eerder gerapporteerde voordelen van LLM-strategieën verslechteren aanzienlijk bij een bredere aandelenselectie en een langere evaluatieperiode (20 jaar). Eerdere evaluaties gebruikten smalle perioden en kleine universa en overschatten de effectiviteit door survivorship- en data-snooping-bias. — [arXiv 2505.07078](https://arxiv.org/abs/2505.07078v5)
- LLM-strategieën presteren ondermaats in stijgende markten door overmatige voorzichtigheid en lijden onevenredige verliezen in dalende markten door gebrekkige risicobeheersing. — [arXiv 2505.07078](https://arxiv.org/html/2505.07078v4)

### Inferences
- Een R² van 1,6% betekent dat ruim 98% van de variatie in het laatste halfuur onverklaard blijft. Het effect kan statistisch echt zijn en toch te klein om bij retailkosten op €1.000 (0,08-0,64% retour) iets over te houden.
- Het Gao-effect is gedocumenteerd op een indexproduct met extreem lage kosten (SPY). Er is geen bewijs gevonden dat het op individuele AEX-aandelen na Nederlandse retailkosten werkt.
- De Zarattini-resultaten zijn kwetsbaar op vier punten: niet peer-reviewed, commercieel belang van de auteurs, hefboom tot 4x die voor een EU-particulier op aandelen niet zomaar beschikbaar is, en kostenaannames die voor een klein account niet gelden (per-aandeeltarief zonder minimum, nul of minimale slippage).
- De ORB-backtest begint in 2016 en valt grotendeels in een periode van stijgende, volatiele techaandelen; de periode is kort en regimegebonden.
- Publicatie zelf ondergraaft een voordeel: iedereen met een broker-API kan deze regels nabouwen, inclusief partijen met lagere kosten.

### Gaps
- De volledige tekst van beide Zarattini-papers kon niet worden geopend; de exacte commissie-, slippage- en hefboomaannames en de kostengevoeligheid zijn alleen via secundaire bronnen bevestigd.
- Geen peer-reviewed, onafhankelijke out-of-sample replicatie van de Zarattini-strategieën gevonden.
- De robuustheidstabellen van Gao e.a. (welke kostenniveaus, welke subperioden) zijn niet rechtstreeks geraadpleegd.
- Geen studie gevonden naar intraday momentum op AEX-aandelen of de AEX-index na particuliere transactiekosten.
- Geen studie gevonden die een LLM-agent live (niet in backtest) over een lange periode op intraday-horizon evalueert.

## 6. Veelvoorkomende valkuilen: overfitting, look-ahead bias, survivorship, regimewissel

### Takeaway
Een goed uitziende backtest is zwak bewijs: wie genoeg varianten probeert vindt altijd een "winnende" strategie, en zelfs gepubliceerde effecten verliezen na publicatie ongeveer de helft van hun rendement. Voor LLM-agenten komt daar een eigen vorm van look-ahead bij, omdat het model het verleden al kent.

### Cited Findings
- Bailey, Borwein, López de Prado & Zhu, "The Probability of Backtest Overfitting" (Journal of Computational Finance): een raamwerk om de kans op backtest-overfitting (PBO) te schatten met combinatorially symmetric cross-validation (CSCV). — [SSRN 2326253](https://papers.ssrn.com/abstract=2326253)
- Het doorzoeken van grote parameterruimtes levert "optimale" strategieën op die statistische luchtspiegelingen zijn en in de praktijk slecht presteren. — [Significance (Royal Statistical Society)](https://academic.oup.com/jrssig/article/18/6/22/7038278)
- McLean & Pontiff, "Does Academic Research Destroy Stock Return Predictability?" (Journal of Finance 2016, 71(1), p. 5-32): 97 voorspellers uit 79 papers, vergeleken over de oorspronkelijke steekproef, de periode daarna tot publicatie, en na publicatie; conclusie is dat beleggers van publicaties leren en het rendement afneemt. — [EconPapers](https://econpapers.repec.org/RePEc:bla:jfinan:v:71:y:2016:i:1:p:5-32)
- Replicaties vinden dat Sharpe-ratio's na publicatie met ongeveer de helft dalen en dat rendementen na publicatie circa 50% lager liggen dan in de oorspronkelijke steekproef. — [arXiv 2105.01380](https://arxiv.org/pdf/2105.01380)
- Chen & Zimmermann betogen dat publicatiebias maar een klein deel van de daling verklaart, wat wijst op wegarbitreren van echte mispricing. — [Federal Reserve FEDS 2018-033](https://www.federalreserve.gov/econres/feds/files/2018033pap.pdf)
- FINSABER corrigeert expliciet voor survivorship-, look-ahead- en data-snooping-bias en ziet de LLM-voordelen daarna verdwijnen; veel eerdere conclusies berustten op selectieve of fragiele opzetten. — [arXiv 2505.07078](https://arxiv.org/abs/2505.07078v5)
- Regimegevoeligheid in de praktijk: de intraday-momentumstrategie op SPY haalt een Sharpe van 3,50 bij VIX boven 40 tegenover 1,33 gemiddeld, dus een groot deel van het resultaat komt uit crisisperioden. — [Quantified Strategies](https://quantifiedstrategies.substack.com/p/systematic-intraday-trend-following)
- Een enkel weggelaten handelsdag kan een ORB-backtest van winst naar verlies kantelen. — [QuantInsti](https://www.quantinsti.com/articles/opening-range-breakout-strategy/)

### Inferences
- Specifieke valkuilen voor een zelfgebouwde LLM-agent:
  - Look-ahead via trainingsdata: een LLM die wordt getest op een periode vóór zijn kennisgrens "kent" de koersen en het nieuws al. Alleen een test op data van ná de kennisgrens, of live paper trading, is geldig.
  - Uitvoeringsaannames: backtests op slotkoersen of minuutbalken nemen aan dat de order tegen de signaalprijs wordt gevuld; met 5-8 seconden vertraging en marktorders is dat niet zo.
  - Vaste kosten weglaten: een per-aandeeltarief zonder minimum of een procentuele kostenaanname onderschat de werkelijke kosten op €1.000 met een factor van enkele tot tientallen.
  - Veel promptvarianten proberen en de beste kiezen is hetzelfde als parameteroptimalisatie en geeft dezelfde overfitting.
  - Korte testperioden: enkele weken paper trading met tientallen trades kan geluk niet van kunde onderscheiden. Bij een trefkans rond 55% zijn honderden trades nodig voor een betrouwbaar oordeel.
  - Survivorship: testen op de huidige AEX-samenstelling negeert aandelen die uit de index zijn verdwenen.
- Werkbare toetsvolgorde: eerst volledige kosten in de backtest, dan out-of-sample na de kennisgrens van het model, dan paper trading, dan pas klein echt geld, met vooraf vastgelegde stopcriteria.
- Het halveren van rendementen na publicatie is gemeten op maand-anomalieën bij aandelen. Voor intraday-effecten met lage capaciteit is sneller wegarbitreren aannemelijk, maar dat is niet rechtstreeks aangetoond in de gevonden bronnen.

### Gaps
- De exacte cijfers uit McLean & Pontiff (vaak aangehaald als 26% daling out-of-sample en 58% na publicatie) zijn door de zoekresultaten niet bevestigd; alleen de orde van grootte (circa de helft) via replicaties, plus een in het paper genoemde ondergrens van circa 32% voor het publicatie-effect waarvan de context ontbrak.
- De zinsnede "pseudo-mathematics" (titel van een verwant artikel van Bailey e.a.) is niet met een bron bevestigd en daarom niet opgenomen.
- Geen kwantitatieve studie gevonden die het effect van de kennisgrens (geheugenlek) op intraday-backtests van LLM-agenten meet.
