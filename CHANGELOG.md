# Changelog

Changes to the public finwire API (`https://public-api.finwire.pl`) visible to API consumers.
All endpoints are under `/v1`. Breaking changes are marked **Breaking**.

## 2026-12-25

### Added

- `GET /v1/series` - catalog of series families for the new dataset `series-compare`: `families` (`family`, `exampleId`, `label`, `shortLabel`, `description`, `unit`, `unitKind`, `freq`, `aggregation`, `perPeriod`, `decimals`, `inWages`, `areaDomain`, `areas`, `firstPeriod`, `firstPeriodByArea`, `flags`, `source` with `name`, `url`, `license`, `termsUrl`, `sourceDataset`, `sourceUrl`, `pageUrl` or `pageUrlTemplate`), `areas` (`slug`, `name`, `level`, `parent`), `transforms`, `refusalCodes`. Only series that may be redistributed (no GPW Benchmark data).
- `GET /v1/series/areas?domain=gmina&q=` - municipalities for families with `areaDomain` `gmina`: `slug` (`g` + 7-digit TERYT code), `name`, `parent`.
- `GET /v1/series/compare?a=&b=&t=&lag=&base=&f=&area=&from=&to=` - one or two series side by side, or one series changed: `t` = `none`, `pct_change` (`lag` `prev` or `yoy`), `real` (CPI of GUS at `base`), `in_wages` (average gross wages of the enterprise sector of the nearest area with wage data), `ratio` (needs `b`), `index100`. Response: `ok`, `request`, `freq`, `firstPeriod`, `lastPeriod`, `cpiBase`, `wageArea`, `series` (`role` `a`, `b` or `result`, `id`, `label`, `unit`, `decimals`, `area`, `source`, `pageUrl`, `points` with `period`, `value`, `flag`). A comparison that cannot be made returns HTTP 200 with `ok: false` and `refusal` (`code`, `message`, `series`); an unknown series or area returns 404, invalid parameters 400.
- `POST /v1/money-counter` - dataset `money-counter`: how much money a person in Poland misses in the next 12 months from the numbers in the JSON body (`numbers`, all optional, not stored; `date`). Input fields: `salaryGross`, `pensionGross`, `age`, `sex`, `childrenAges`, `partner`, `partnerSalaryGross`, `married`, `singleParent`, `housing` (`tenure`, `areaM2`, `monthlyCosts`), `account` (`monthlyFee`), `electricity` (`kwhPerYear`, `group`, `operator`, `cheaperZoneSharePct`), `received` (right id: `tak` or `nie`); an unknown field or right id is ignored and listed in `meta.warnings`, a wrong type or a value out of range is a 400. Response: `totals` (`automaticPln`, `onApplication.confirmedPln`, `onApplication.toCheckPln`, `overpayingPln`), `missedPln`, `totalPln`, `items` (`bucket`, `mode`, `yearlyPln`, `received`, `reason`, `legalBasis`, `office`, `form`, `pageUrl`), `depends`, `overpaying` (bank account and electricity only; `status`, `yearlyPln`, `minPln`, `maxPln`, `missing`, `notes`), `marketAsOf`, `assumptions`, `nextQuestion` (`field`, `subfield`, `options` with values in the input fields, `mayAddPln`), `nextRuleChange`.
- MCP server 1.87.0: new tool `compare_series`.
- MCP server 1.88.0: new tool `calc_missed_money`.

### Changed

- `GET /v1/entitlements`: new field `excludes` on each right (`id`, `basis`) - rights that exclude it by law.
- `GET`/`POST /v1/entitlements/evaluate`: new field `excludedBy` on results (`id`, `basis`; `null` when not excluded). Of rights that exclude each other only the one with the highest yearly amount stays; the others have `excludedBy`.
- **Breaking** (behaviour change) `POST /v1/entitlements/evaluate`: an adult member without any income field has unknown income, and income-tested rights come back as `zalezy` without an amount (before: computed as no income); send `grossMonthlyPay: 0` (or another income field with 0) for no income. New member field `wheelchairOrSeparateRoom` (housing allowance: larger area norm).
- `POST /v1/entitlements/evaluate`, `POST /v1/money-counter`: new `meta.warnings` - an unknown input field at any level (and an unknown right id in `received`) is ignored and listed, for example `household.members[0].grossPay: unknown field, ignored`; empty list = every field was used. A wrong type or a value out of range is still a 400.
- MCP server 1.88.0: `check_entitlements` and `calc_missed_money` ignore unknown input fields and return them as `WARNING` lines and in `structuredContent.warnings`.
- `GET`/`POST /v1/entitlements/evaluate`: amounts of some rights changed after fixes of the income rules (housing allowance, social assistance, family benefits, Aktywny rodzic, zero PIT, joint PIT filing, 14th pension, widow pension).
- **Breaking** `GET /v1/housing-opportunities`, `GET /v1/housing-opportunities/{id}`: field `lastCut` (and its entry in `units`) is no longer returned until the price-cut assessment passes a new check of the price history; it comes back with the same shape.
- MCP server 1.86.1: `get_housing_opportunities` no longer gives the latest price cut assessment.
- `GET`/`POST /v1/entitlements/evaluate`: the single parent supplement (`dodatek-samotny-rodzic`) only for a child without awarded alimony because the other parent died, the father is unknown or the court dismissed the claim; awarded alimony (also unpaid) excludes it. New member field `alimonyNotAwarded` (`rodzic-zmarl`, `ojciec-nieznany`, `powodztwo-oddalone`, `inny`); a child of a single parent without `alimony` or `alimonyNotAwarded` gives `zalezy` for the supplement, and family benefits are computed without it. Child tax relief (`ulga-na-dzieci`) of a single parent is capped by the tax of the single parent filing plus contributions, including the health contribution deducted from a pension.
- `POST /v1/money-counter`: new input field `childAlimony` (`zasadzone`, `rodzic-zmarl`, `ojciec-nieznany`, `powodztwo-oddalone`, `koszty-jeden-rodzic`, `opieka-naprzemienna`, `inny`); without it family allowance with its supplements is in `depends` with the question `alimenty`.
- `GET`/`POST /v1/entitlements/evaluate`: family allowance (`zasilek-rodzinny`) and its supplements of a single parent only for a child with alimony set by a court or without it because the other parent died, the father is unknown, the court dismissed the claim, put the whole cost of the child on one parent or ordered alternating care; other reason = `nie`. New `alimonyNotAwarded` values `koszty-jeden-rodzic`, `opieka-naprzemienna`; `inny` now means a reason outside these. A child of a single parent without `alimony` or `alimonyNotAwarded` gives `zalezy` without an amount for family benefits, and for social assistance when its result depends on them. Amounts after fixes: relative's rehabilitation relief, child tax relief and single parent filing of a parent with zero PIT for families 4+ or seniors, family income with zero PIT revenue.

## 2026-12-24

### Added

- `GET /v1/housing-opportunities`, `GET /v1/housing-opportunities/{id}`: new field `lastCut` on items - the latest price cut of the unit in the last 90 days with its assessment against the lowest price in the 30 days before the cut: `date`, `verdict` (`real` = below that lowest price, `return` = back to it or above it after an earlier raise, `file_error` = a short wrong price in the price list or a switch between two prices), `reason` (`new_low`, `back_to_low`, `above_low`, `dip`, `spike`, `flip_flop`, `jump`), `final`, `prevPrice`, `price`, `min30`; `null` without a cut in the window and for kinds other than `dev_drop`. Units whose latest cut is `file_error` are no longer listed. `summary.fakeDropsRejected` now counts units whose price is not below the first price and whose latest cut is `return`.
- MCP server 1.86.0: `get_housing_opportunities` gives the latest price cut and its assessment for each opportunity.

- `GET /v1/listed-developer-exits?company=<id>` - dataset `listed-developer-exits`: flats leaving the price lists of WSE-listed developers (such as ATAL and Dom Development), computed by finwire.pl from the daily developer price-list files on dane.gov.pl. Per company: `current` (`quarter`, `start`, `end`, `dataThrough`, `exitsToDate`, `provisional`, `daysElapsed`, `daysTotal`, `samePointPrevQuarter`), `weeks` (`weekStart`, `exits`, `provisional`), `segments` (regions), `forecasts` (`quarter`, `segment`, `frozenAt`, `dataThrough`, `sha256`, `revealed`; `point`, `low`, `high`, `exitsToDate` are null until the company report; `result` with `units`, `publishedOn`, `sourceUrl`; `errorPct`, `inInterval`, `baselines`) and `reported` net sales by quarter from the company current reports (`quarter`, `units`, `publishedOn`, `sourceUrl`).
- MCP server 1.83.0: new tool `get_listed_developer_exits`.
- `GET /v1/grid-queue`, `GET /v1/grid-queue/dropped`, `GET /v1/grid-queue/stations`, `GET /v1/grid-queue/stations/{key}` - dataset `grid-queue`: the grid connection queue of PSE S.A. (monthly list under art. 7(8l) of the Energy Law), compared version by version. Summary: `operators` (list date, projects and MW in the queue), `periods` (`from`, `to`, `droppedCount`, `droppedMw`, `droppedByKind`, `addedCount`, `addedMw`, `activeCount`, `activeMw`, `matchRate`, `scopeChange`), `latestDroppedByTechnology`. Dropped: projects that dropped out (`kind`: `conditions_expired`, `application_withdrawn`, `agreement_terminated`, `vanished`) with `installedMw`, `connectionMw`, `stationKeys`, dates; filters `operator`, `since`, `station`, `technology`, `kind`, `q`, `limit`, `offset`. Stations: MW in the queue and dropped out per station, coordinates when known. Every response has `attribution` required by the PSE terms. Released capacity is not free grid capacity. `entity` is `null` for natural persons and farmers.
- MCP server 1.84.0: new tool `get_grid_connection_queue`.
- `GET /v1/macro/nowcast`: five new indicators with first GUS releases estimated 3 working days before publication: `retail` (retail sales at constant prices, % y/y), `industry` (industrial sold production, % y/y), `construction` (construction and assembly output, % y/y), `wages` (average gross enterprise-sector wage, % y/y; amount in PLN in `drivers.level`), `wage_economy_q` (quarterly average wage in the national economy, PLN). New `gate` per indicator (`published`, `reason`, `reasonText`, `n`, `mae`, `naiveMae`, `hits`, `from`, `to`): when the gate is closed, `current.point`, `lo80` and `hi80` are `null`. New drivers kind `gus` (`previousValue`, `yearAgoValue`, `calendarEffectPp`, `workdays`, `level`, `releaseDateApproximate`).
- MCP server 1.86.0: `get_nowcast` accepts the new indicators and reports the publication gate.
- `GET /v1/housing-opportunities/tender-results?scope=all|przetarg|egzekucja` - dataset `housing-tender-results`: flats sold in public tenders and in bailiff or tax enforcement sales in the last 24 months (RCN), each compared with the nearest free-market deeds of similar flats: `total`, `withComparables`, `ratio` (quartiles of price per m2 to the median of comparable deeds), `cheaperThanMostShare`, `aboveMedianShare`, `sellers`, `voivodeships`, `indices` (`finwire_bailiff_sale_to_deeds`, `finwire_public_tender_to_deeds`: latest month, a year earlier, history). Past sales, not offers.
- `GET /v1/housing-opportunities`: without `kind` the list leaves out `public_tender_result` (past tender results); `kind=public_tender_result` returns them.
- MCP server 1.82.0: `get_housing_opportunities` accepts `view=tender_results` and `scope`; the description of the default view gives the nearest-deeds method with time-adjusted prices.
- New finwire indices `finwire_bailiff_sale_to_deeds` and `finwire_public_tender_to_deeds` in `/v1/finwire-indices`.
- `GET /v1/housing-opportunities`: new kind `state_tender` - sale tenders of State Treasury property from the schedules of 17 KOWR branches. Items have a new `tender` object (`branch`, `date`, `time`, `powiat`, `gmina`, `obreb`, `parcels`, `parcelId`, `tenderType`, `restricted`, `propertyType`, `areaHa`, `agriAreaHa`, `priceHa`, `sourceUrl`, `comparables` with deeds of agricultural plots in the gmina per hectare); `tender` is `null` for other kinds. New sort `soonest`, new `summary.stateTenders`. Without `kind` the list now also has `state_tender` items; use `kind=dev_drop` for developer price drops only.
- `GET /v1/entitlements` - catalog of rights to money from the Polish state (family benefits, tax reliefs, pension supplements, care benefits, money after a death, social assistance, work): `id`, `name`, `group`, `office`, `form`, `legalAct` (name, journal, url, article), `applicationWindow`, `pageUrl`, `questions`, `related`, `changes` (`last`, `next` change of the dated amounts) and `typicalHouseholds`. Optional `group` and `id`.
- `GET /v1/entitlements/evaluate?household=<id>` and `POST /v1/entitlements/evaluate` (household in the JSON body, not stored) - every right for one household on a `date`: `eligible` (`tak`, `nie`, `zalezy`) with `reason`, `amount` (`valuePln`, `minPln`, `maxPln`, `per`, `range`), `window` (`from`, `to`), office, form, act and `pageUrl`; `counts`. Dates from 2024-01-01 to two years after today.
- `GET /v1/entitlements/compare?id=<right>` - one right on two days (`before`, `after`, or the next announced change when both are omitted) for 12 typical households: `rows` with `before`, `after`, `diffPln`, `summary` (gainers, losers, largest gain and loss), `effectiveFrom`.
- `POST /v1/death-deadlines` - deadlines after a death in Poland for the case in the JSON body (not stored): each item with `applies`, `start`, `deadline`, `daysLeft`, `status` (`open`, `passed`, `no-deadline`, `not-applicable`) and `legalBasis`; `nearest`, `open`, `passed`. Same engine as `https://finwire.pl/po-smierci-bliskiej-osoby`.
- `GET /v1/housing-opportunities`, `GET /v1/housing-opportunities/{id}` - dataset `housing-opportunities`: price drops of new flats in developer price lists (dane.gov.pl) checked against the nearest notarial deeds of similar flats (RCN, primary market, prices adjusted for the price change in the county). Verdict "cheaper than N of M similar deeds", deed price range for the flat area (price level nearby, not a forecast for this flat), first and highest price from the history, risk factors, down payment and transaction costs, summary numbers, `method` (radius, months, number of deeds, range multipliers in use) and `calibration` (latest monthly test: coverage of the range, width, sample).
- MCP server 1.81.0: new tool `get_housing_opportunities`.
- MCP server 1.80.0: new tools `get_entitlements`, `check_entitlements`, `compare_entitlement_rule`, `calc_deadlines_after_death`.

## 2026-12-23

### Added

- `GET /v1/business-poland/start`: optional path parameters `activity`, `description` (up to 400 characters, not stored), `clients` (`firmy`, `osoby`, `mieszane`), `history` (`pierwsza`, `dawno`, `niedawno`), `former_employer`, `employed`, `eu`, `spouse` (`tak`, `nie`, `brak`), `home_office`, `voluntary_vat`, or `path=true`. With any of them the response has a new `path` block: activity from the catalogue (PKD 2025 code, ryczałt rate with legal basis and alternatives, advisor note), `guess` (matches of the description with score), `lumpSumRate`, `taxOptions` (tax scale, flat tax, ryczałt for the first 12 months, with the reason when a form is not available), `recommendedTax`, `tax`, `zusStage`, `vatActive`, `vatReason`, `filing`, `account`, `ceidg1` and `vatR` (answers for the form fields), `calendar` (first 90 days) and `advisor` (points the tool cannot decide). Texts in `path` are in Polish. Same engine as `https://finwire.pl/jak-zalozyc-dzialalnosc`. With path parameters, the 3-year plan fields (`tax`, `steps`, `stages`, `segments`, `years`, `totals`, `vat`, `cashRegister`) describe the same case: the tax form is the recommended one when `tax` is not given. Requests without path parameters return the same fields as before.
- MCP server 1.79.0: `plan_business_start` accepts `activity_description`, `clients`, `history`, `former_employer`, `employed_min_wage`, `eu_clients`, `spouse_joint_property`, `voluntary_vat`; the summary gives the PKD code, ryczałt rate and basis, recommended tax form, ZUS, VAT, the number of CEIDG-1 fields and the advisor notes.

- `GET /v1/agri/weekly` - weekly purchase prices of wheat, rapeseed, pigs, cattle and other products in Poland (Ministry of Agriculture, ZSRIR), with the typical range of price changes and the Finwire Agrocast forecast of the pig price for 8 weeks.
- `GET /v1/metals/prices` - monthly prices of copper and aluminium in USD per tonne and PLN per kg (World Bank, NBP), with the typical range of price changes and the World Bank forecast.
- `GET /v1/scrap-prices` - average prices of copper, aluminium and steel scrap in Poland's foreign trade (Eurostat Comext), with the finwire estimate for the months not published yet. These are wholesale prices at the border, not scrapyard prices.
- `GET /v1/energy/power-forecast` - Finwire Powercast: forecast of the average daily electricity market price (RCE) for the days after the last published prices, with 80% ranges and the test on past data.
- `GET /v1/collective-dismissals` - collective redundancies in Poland by month (Statistics Poland): announced, workplaces, people dismissed.
- `GET /v1/currencies/forecast`: new currencies CZK, JPY and HUF, and `nextTable` - estimate of the next NBP mid rate from the ECB reference rates.
- `GET /v1/tenders`, `GET /v1/tenders/{id}`, `GET /v1/tenders/scoreboard` - dataset `tenders`: open Polish public tenders with the probability of a single bid, similar past awards and the results of the forecasts.
- `GET /v1/forecasts/scoreboard` accepts `predictor=agrocast` and `predictor=powercast`.
- `GET /v1/macro/indicators`: new field `staleAfter` - date after which the reading is late (period end + usual publication delay of the source). MCP `freshness` uses it, so quarterly Eurostat series (house prices, government debt) are no longer marked `stale` before Eurostat's normal release.
- MCP server 1.76.0: new tools `get_agri_weekly_prices`, `get_metal_prices`, `get_scrap_prices`, `get_power_price_forecast`, `get_collective_dismissals`.
- MCP server 1.77.0: new tool `get_public_tenders`.
- `POST /v1/tax-rulings/answer` - dataset `tax-ruling-answers`: a question about Polish taxes in your own words, answered with similar individual tax rulings of KIS: links to EUREKA. For common questions (`comparison` = `checked`) also rulings good and bad for the taxpayer, each with the fact that decided in it (`condition`) and a short literal quote; for other questions `suggestedQuestions` gives up to 3 common questions with similar words; with `facts` and `position` also the probability that KIS agrees. The question is in the request body and is not stored.
- `GET /v1/tax-rulings/agreement` - dataset `tax-ruling-agreement`: how often KIS agrees with the applicant, by tax and in total, with the period.
- `GET /v1/tax-rulings/exam` - dataset `tax-ruling-exam`: weekly public test of the finwire forecast of KIS rulings against four simple rules.
- MCP server 1.78.0: new tools `ask_tax_rulings` and `get_tax_ruling_scoreboard`.
- `GET /v1/tax-rulings/agreement`: new field `byMonth` - individual KIS rulings published in each month (from the EUREKA list) and, for days with every ruling read, the outcomes in total and by tax.

### Changed

- **Breaking** `GET /v1/legal-limits`: `buildingPermit.setback` follows the new technical conditions regulation of 20 November 2026 (in force from 2026-12-01). Field `narrowPlotMaxWidthM` is replaced by `narrowPlotSquareM` (side of the square that does not fit on the plot). `setback` stays after the art. 102a transition period; `transitionUntil` is `null` after it.

## 2026-12-22

### Added

- `GET /v1/legal-changes/president-vetoes` - dataset `bills-president-vetoes`: acts vetoed by the current President of Poland since the start of the term (title, print, initiator, day the Sejm passed the act, day of the veto, outcome in the Sejm: `overridden`, `upheld`, `pending`, with the override vote), summary of decisions since the start of the term (signed, vetoed, referred to the Constitutional Tribunal, share of vetoes, vetoes overridden) and decisions month by month; `finance=true` keeps only vetoed acts on personal finance topics. Portal page `https://finwire.pl/ustawy/zawetowane`.
- MCP server 1.73.0: new tool `get_president_vetoes`.
- `GET /v1/forecasts/scoreboard` - dataset `forecast-scoreboard`: track record of finwire forecasts saved before the result (exchange rates, gold, inflation, RPP decisions, deposit rates, fuel): settled forecasts and hits of the 80% range by model and horizon, forecasts waiting for a result, backtest coverage as a separate field, the latest results and misses; optional `predictor`.
- MCP server 1.74.0: new tool `get_forecast_scoreboard`.
- `GET /v1/legal-changes/president-desk`: each awaiting act has `forecast` (Finwire Lexcast): 80% ranges for the day of the President's decision, publication in the Journal of Laws and entry into force, with the result of the test on past acts; the constitutional deadline stays in `deadline`. `GET /v1/forecasts/scoreboard` accepts `predictor=lexcast` (unit: days from issue).
- MCP server 1.75.0: `get_bills_awaiting_president` gives the prediction next to the deadline.
- `GET /v1/currencies/forecast?currency=`: each currency has `path` - 50% and 80% ranges around the latest NBP mid rate day by day (`daily`, working days up to 1 month) and at the end of each following month (`monthly`, up to the longest published horizon), with the forward rate, and `direction`: the share of past periods of 1 week, 1 month and 3 months that ended with a higher or lower rate, with the median rise and fall. The MCP tool `get_currency_forecast` returns the same fields for one currency.

## 2026-12-20

### Changed

- MCP server 1.72.1: server description "Poland's financial data hub: live rates, FX, housing prices, credit, legal limits and macro data." (MCP server card, AI catalog, `server.json`). Tools and responses unchanged.

## 2026-12-19

### Added

- `GET /v1/articles/search` - dataset `articles`: full-text search over finwire.pl articles (`q`, 2-120 characters; `limit`, 1-20, default 5) with title, link, publication time, category, lead and up to 2 text fragments with the matched words; spelling fix in `corrected` when the query has no results.
- MCP server 1.71.0: new tool `search_articles`.
- A2A agent (protocol 1.0, JSON-RPC): `POST /a2a` (`SendMessage`; `message/send` for A2A 0.3 clients) and the Agent Card at `/.well-known/agent-card.json`. Text searches articles and datasets; a data part `{"tool": "<name>", "arguments": {...}}` runs one MCP tool.
- CORS: `POST` allowed from any origin on `/mcp` and `/a2a` (browser agents and WebMCP).
- New finwire index `finwire_fxcast_sek_3m` (Finwire FXcast: Swedish krona range in 3 months) in `/v1/currencies/forecast` (`indexId` of SEK) and `/v1/finwire-index/finwire_fxcast_sek_3m`; portal page `https://finwire.pl/prognoza-kursu-korony-szwedzkiej`.
- MCP server 1.71.1: `get_currency_forecast` without `currency` lists SEK next to EUR, USD, GBP, CHF and NOK and links the SEK page.
- `GET /v1/gold/forecast` - dataset `gold-forecast`: finwire gold price forecast in PLN per gram of gold, 1000 fineness (Finwire Goldcast): gold in USD per ounce times the Finwire FXcast USD/PLN rate, 50% and 80% ranges for the next NBP price, 1 week, 1, 3, 6 and 12 months (only horizons that passed the backtest accuracy gate), split of the change into gold in USD and the dollar rate, market valuation (forward gold price x FXcast) for every horizon with its backtest error, World Bank Commodity Markets Outlook annual gold and silver forecasts with the previous edition, the latest monthly silver price. New finwire index `finwire_goldcast_3m`, also in `/v1/finwire-index/finwire_goldcast_3m`. Client: `goldForecast()`.
- MCP server 1.72.0: new tool `get_gold_forecast`.

## 2026-12-13

### Added

- `GET /v1/business-poland/health-contribution` - dataset `health-contribution`: yearly health contribution settlement of a sole proprietor in Poland on the tax scale, flat tax and lump-sum tax: contribution due, top-up or refund, deadline and comparison of the three forms.
- `GET /v1/forecasts/banks` - dataset `bank-forecasts`: point forecasts of Polish bank research departments (NBP rate at the end of the year, CPI inflation, GDP, EUR/PLN) with median, spread, publication date and link to each publication.
- `meta.citationHtml` and `meta.portalPage` in every `/v1` response; `citationHtml` in `/v1/finwire-index/{id}`. Client: optional `citationHtml` and `portalPage` in `ResponseMeta`.
- MCP server 1.70.0: new tools `calc_health_contribution` and `get_bank_forecasts`; `citation_html` in the results of data, business and macro tools.

### Changed

- `meta.citation` points to the finwire.pl dataset page instead of the API documentation page. The field type is unchanged.

## 2026-12-09

### Added

- `GET /v1/gdp`: new fields `nominal` (nominal GDP of Poland in PLN million at current prices from GUS: latest year, previous year, latest quarter, the same quarter a year earlier, sum of the last four quarters, yearly and quarterly series) and `worldRank` (rank of the Polish economy in the world by GDP in US dollars from the World Bank World Development Indicators, CC BY 4.0: rank year, rank, number of economies, share of world GDP, top 10, neighbours in the ranking, latest Polish value). Both `null` without data.
- `GET /v1/fuel-yard/prices` - dataset `fuel-yard-prices`: typical price per tonne of wood pellets, eco-pea coal, coal (nut, pea, cobble, fines) and coke at Polish storage yards from the price comparison of cieplo.gov.pl, daily: Poland and 16 voivodeships with percentiles, number of offers and storage yards (`enough`; below the threshold prices are null), daily history for Poland (`days`, 1-400, default 90), filter `fuel`. Aggregates only.
- `GET /v1/heat-price` - dataset `heat-price`: new finwire index `finwire_heat_price` (finwire Heat Price): cost of 1 kWh of heat from pellets, eco-pea coal, coal, gas, a heat pump and heating oil, ranked from the cheapest, with fuel prices, periods, sources, assumptions and daily history (`days`); also in `/v1/finwire-index/finwire_heat_price`.
- MCP server 1.68.0: new tools `get_fuel_yard_prices` and `get_heat_price`.
- Client: `fuelYardPrices()`, `heatPrice()`.
- `GET /v1/lease-notice` - dataset `lease-notice`: last day of a flat lease in Poland after notice by the tenant (`party=najemca`: notice period from the contract, otherwise the statutory period of the Civil Code art. 688 or art. 673 § 2; fixed-term and occasional lease only in the cases written in the contract; defects that threaten health without notice) or the landlord (`party=wynajmujacy`, `landlordReason`: reasons and periods of the Tenants Protection Act art. 11, occasional lease art. 19d-19e); rent payment dates and rent to pay until the last day (`monthlyRent`), deposit return deadline, required form, warnings and the landlord reasons available for `kind`.
- MCP server 1.69.0: new tool `calc_lease_notice`.

## 2026-12-06

### Added

- `GET /v1/agri/prices` - dataset `agri-prices`: average procurement prices of farm products in Poland from GUS, monthly (wheat, rye, barley, oats, triticale, maize, potatoes, cow milk, pigs, cattle, poultry) with month and year changes, the 120-month average, the highest monthly price and history (`months`, 1-240, default 36); price relations from the latest month (units of product a farmer sells for one unit of fertiliser, feed, diesel, coal, herbicide or machinery) and `suspectRelationPeriods`.
- `GET /v1/agri/profitability` - dataset `agri-profitability`: new finwire index `finwire_agri_profitability` (finwire Farm Profitability Index) with sector subindices, weights from the GUS value of farm procurement, coverage, history, correlation with the GUS farm business climate survey and the GUS price scissors; also in `/v1/finwire-index/finwire_agri_profitability`.
- MCP server 1.67.0: new tools `get_agri_prices` and `get_agri_profitability`.
- Client: `agriPrices()`, `agriProfitability()`.

## 2026-12-06

### Added

- `GET /v1/activation-allowance` - dataset `activation-allowance`: activation allowance (dodatek aktywizacyjny) under art. 233 of the Act on the labour market and employment services - 50% of the unemployment benefit from the Minister of Labour announcements for half of the benefit period left on the first day of work, monthly payments (part month = amount / 30 x days) and total, the benefit to the end of the period, the pay for the same days and the difference, a table by benefit day, exclusions under art. 233 sec. 5. Parameters `benefitStart`, `jobStart`, `period`, `seniorityBonus`, `monthlyGross`, `work`.
- MCP server 1.66.0: new tool `calc_activation_allowance`; `get_oecd_comparison` accepts `topic` `retirement-age` and gives the retirement age of every country now and after reforms with a link to the finwire.pl retirement age page.

### Changed

- `GET /v1/oecd/comparison`: new `topic=retirement-age` and new block `retirementAge` (OECD Pensions at a Glance, DSD_PAG@DF_PAG): current and future normal retirement age of men and women with a full career from age 22 (`currentMale`, `currentFemale`, `futureMale`, `futureFemale`), effective labour market exit age (`exitAgeMale`, `exitAgeFemale`) and expected years after exit (`yearsAfterExitMale`, `yearsAfterExitFemale`) for every country with `euMember`, Poland, the OECD and EU averages, and `exitAgeHistory` of Poland and the OECD average since 2000. Without `topic` the response has all three blocks.
- `GET /v1/labour-office-support`: the act in `acts.labourMarket.journal` and the dataset source is now the consolidated text Dz.U. 2026 poz. 1575 (was the original act Dz.U. 2025 poz. 620); `baseEli` stays `DU/2025/620`.

## 2026-12-04

### Changed

- MCP server 1.65.0: tool descriptions of `plan_parental_leave`, `calc_estonian_cit`, `calc_business_suspension`, `plan_business_start` and `plan_business_entry` reworded (leave pay, składka zdrowotna, owner status); inputs and results unchanged.
- MCP server 1.64.0: no health information in eligibility checks. Tool `calc_accident_compensation` removed from MCP (dataset `accident-compensation` not in `search_datasets` / `get_dataset`); `get_labour_office_support` drops the sickness benefit check (parameters `employment_end`, `sickness_start`, `sickness_end`, `long_incubation`, `pregnancy_or_tb`). `/v1` is unchanged.
- MCP server 1.63.0: no Polish public health insurance guidance. `get_business_guide` drops NFZ eligibility, voluntary enrollment and EHIC facts; topic `health` is now `social-security` (A1 certificate, EU coordination). `get_legal_limits` and `get_dataset` (legal-limits) drop the `voluntaryHealth` block; `finwire_health_contribution_forecast` is not available in MCP. `/v1` is unchanged.
- `POST /mcp` rate limit (600/minute per IP) now counts each JSON-RPC message in a batch, not one per HTTP request. Single-message requests are unchanged.

## 2026-12-03

### Added

- `GET /v1/care-benefits` - dataset `care-benefits`: care benefits in Poland with the legal act and the date each amount applies from - care benefit (zasiłek pielęgnacyjny) with the date since which it has not changed and the next review, nursing benefit (świadczenie pielęgnacyjne) this year and next year computed from the minimum wage with the minister announcement, special care allowance, care supplement to the pension (dodatek pielęgnacyjny), social pension (renta socjalna) gross and net with the survivor pension cap and the earning limits, support benefit range.
- New finwire index `finwire_care_benefit_real` (finwire Real Care Benefit): the care benefit in prices of the month since which its amount has not changed, GUS CPI month on month; `/v1/finwire-index/finwire_care_benefit_real`.
- MCP server 1.62.0: new tool `get_care_benefits` (see also Changed).
- Client: `careBenefits()`.
- finwire indices `finwire_gold_avg_change` (change of the annual average NBP gold price vs the previous year, %), `finwire_gas_region_spread` (price of 1 kWh of household gas, tariff W-1.1, in the most expensive minus the cheapest province, Statistics Poland), `finwire_eur_12m_percentile` (share of NBP table A fixings of the previous 365 days with a lower EUR mid rate than the latest one) and `finwire_teacher_median_ratio` (base pay of a chartered teacher with a master degree as % of the national median gross wage). All four are in `/v1/finwire-index`.

### Changed

- `GET /v1/series/gold`: new block `yearly` - year by year from all NBP quotes (`avgPln`, `min`, `max`, `first`, `last`, `quotes`, `avgChangePct`, `lastChangePct`, `partial` for the current year) and `avgChangeIndex` with `finwire_gold_avg_change`; `null` when not available.
- `GET /v1/coal-waste-prices`: new value `series=gas` - price of 1 kWh of natural gas from the grid for households (tariff W-1.1), Poland and 16 provinces, with `spreadIndexId` and `spread` (per year: cheapest and most expensive province and the difference, `finwire_gas_region_spread`). For `series=gas` the field `id` is `null`.
- `GET /v1/wages`: new fields `medianMonthly` (national median and mean gross wage from each monthly GUS release with `medianMomPct` and `medianYoyPct`, newest first), `teacherMedianRatio` (`finwire_teacher_median_ratio`) and `teacherRates` (teacher base pay by level and education with % of the median).
- `GET /v1/currencies/forecast?currency=`: new fields per currency `monthly` (NBP mid rate month by month: `openPln`, `minPln`, `maxPln`, `closePln`, `lastDate`, `changePct`, `partial`, `tables`) and `yearPosition` (latest fixing against the previous 365 days: `belowSharePct`, `aboveSharePct`, `tables`, `from`, `min`, `max`; for EUR `indexId` `finwire_eur_12m_percentile`). Only when `currency` is given.
- MCP server 1.62.0: `get_currency_rates` (gold) gives the annual average and `finwire_gold_avg_change`; `get_coal_waste_prices` accepts `series` `gas` with `finwire_gas_region_spread`; `get_regional_data` with `topic` `wages` gives the national median month on month and year on year and `finwire_teacher_median_ratio`; `get_currency_forecast` with `currency` gives the rate against the last 12 months (`finwire_eur_12m_percentile` for EUR) and the last months.

## 2026-12-02

### Changed

- `GET /v1/family-benefits`: new block `familyBenefitAmounts.activeParent` - Aktywny Rodzic from the act (`act`, `checkedOn`): monthly amounts of the three benefits (`atWork`, `inNursery` with the maximum, `atHome`), full-period totals, child age in months, end of the nursery benefit (school year of the 3rd or 4th birthday), contribution threshold of the parents in % and PLN of the minimum wage (`contributionThreshold`), decision deadline in months, nursery payment day, and `pagePath` of the finwire.pl calculator.
- MCP server 1.61.0: `get_family_benefits` gives the Aktywny Rodzic amounts, conditions and deadlines with a link to the calculator.
- `GET /v1/legal-changes/president-desk`: new field `pageUrl` in `awaiting` and `decisions` - finwire.pl page of the act (`/ustawy/druk-{print}`: status today, stages in the Sejm, Senate and with the President, changes quoted from the print, entry into force from the Journal of Laws). Only finance acts covered by at least one finwire.pl note or article have a page; otherwise `null`.
- MCP server 1.60.0: `get_bills_awaiting_president` gives the finwire.pl page of the act next to each act that has one.

## 2026-12-01

### Added

- `GET /v1/currencies/exchange-offices` (optional `currency`) - dataset `exchange-offices`: cost of currency exchange against PLN in online exchange offices Walutomat (user-to-user market) and InternetowyKantor.pl (instant exchange rate) compared with the NBP table A mid rate, without raw office rates; PLN cost of buying and PLN received for selling 1000 units with the office commission, difference against the NBP mid rate, round-trip spread, time of reading and `stale` (last valid reading older than 3 hours).
- Client: `exchangeOffices()`.
- MCP server 1.59.0: new tool `get_exchange_office_rates` (optional `currency`); `exchange-offices` in `search_datasets` and `get_dataset`.
- `GET /v1/market/account-costs?group=kids` - aggregates of accounts for children and teenagers only (the `young` group still covers young people and children together).
- `get_bank_rates` with `product` `accounts` accepts `group` `kids`; results for `young`, `kids` and `fx` link to the new finwire.pl rankings of accounts for young people, children and foreign currency accounts.
- `GET /v1/energy/prosumer?months=1-120` - dataset `prosumer-prices`: monthly market price of electricity RCEm published by PSE (value of energy fed into the grid under net billing, PLN/MWh excl. VAT, after corrections) with publication date and history, simple monthly average of RCE, 12-month averages (plain and weighted by PV output), the latest RCE day by hour with the cheapest and the most expensive 3 hours, and the finwire index `finwire_prosumer_gap` (RCEm as % of the average household price of 1 kWh in the G-11 tariff, Statistics Poland).
- Client: `prosumerPrices()`.
- `GET /v1/business-poland/estonian-cit?profit=` - dataset `estonian-cit`: monthly net to the owner from a monthly profit under Estonian CIT (ryczałt od dochodów spółek, CIT Act chapter 6b, flat tax on the distributed profit with the dividend PIT credit of PIT Act art. 30a(19)), standard CIT with the dividend tax and a sole proprietorship (JDG: flat tax, lump-sum tax, tax scale), with the ZUS and health contribution of a sole shareholder; optional `costs`, `small`, `sole`, `lumpSumRate`, `employees` (staff hired only for the employment condition, at the employer cost of the minimum wage), `year`. Returns `options`, `best`, `bestJdg`, `rates` (including `estonianPerDividend` and `classicPerProfit`) and `breakEven` (monthly profit from which Estonian CIT wins vs the JDG flat tax, the best JDG form and standard CIT; `null` when not up to `scanMax`).
- `GET /v1/debt-limitation` - dataset `debt-limitation`: limitation date of a debt (claim) in Poland under the Civil Code art. 117-125 and 554 (`kind` general, periodic, business, sale, judgment, judgmentPeriodic; `due`; `consumer`; `creditorConsumer`), with the end-of-year rule, 2018 transitional rules, interruption by acknowledgment, lawsuit and enforcement and suspension by mediation (`acknowledged`, `lawsuitFiled`, `lawsuitFinal`, `enforcementFrom`, `enforcementTo`, `mediationFrom`, `mediationTo`), days left, effect of each event and a timeline; optional deadline for a statement of opposition (sprzeciw) or objections (zarzuty) against a payment order (`order`, `servedOn`, `servedPlace`).
- `GET /v1/inheritance-confirmation` - dataset `inheritance-confirmation`: confirming an inheritance in Poland by a court decision (stwierdzenie nabycia spadku) or a notarial certificate of inheritance (akt poświadczenia dziedziczenia) for a given family (`heirs`, `will`, `willOpened`, `allAgree`, `unknownHeirs`, `separateConsents`, `property`, `copies`, `pagesPerCopy`, `deathDate`): cost items of both routes with legal basis (Court Costs in Civil Cases Act art. 42, 49, 77, 95; Inheritance Register fee; maximum notary fees § 10a, § 12, § 15c with VAT), totals, cheaper route, availability of the notary route (Notary Act art. 95a, 95c, 95e), visits, time, documents, the earliest date (Civil Code art. 1026) and Ministry of Justice statistics (notarial certificates per year since 2013, average duration of non-contentious cases in district courts; dane.gov.pl, CC0 1.0).
- MCP server 1.57.0: new tools `get_prosumer_prices`, `calc_estonian_cit`, `calc_debt_limitation` and `calc_inheritance_confirmation`.

### Changed

- `GET /v1/series/bond-yields`: new block `spreadIndex` with the finwire index `finwire_pl_de_yield_spread` (Polish minus German 10-year yield in percentage points for the latest common month, Eurostat irt_lt_mcby_m): Polish, German and euro-area yields, previous month, a year earlier, average, lowest and highest month and the share of months with a lower gap since the start of the series. The index is also in `/v1/finwire-index`.
- MCP server 1.58.0: `get_europe_data` with `topic` `bond-yields` returns `finwire_pl_de_yield_spread`.

## 2026-11-29

### Added

- `GET /v1/series/silver` and `GET /v1/series/silver/history?range=1y|5y|10y|max` - dataset `silver`: monthly average silver price in USD per troy ounce (World Bank Commodity Price Data, The Pink Sheet, CC BY 4.0), in PLN per ounce and per 1 g at the monthly average of NBP table A USD mid rates; 1m/1y/3y/5y/10y changes in PLN and USD, all-time highs in PLN and USD, 12-month average and the finwire index `finwire_gold_silver_ratio` (troy ounces of silver per troy ounce of gold, same-month averages).
- Client: `silver()` and `silverHistory()`.
- MCP server 1.56.0: `get_currency_rates` with `code` `XAG` (or `SILVER`) returns the silver price and the gold/silver ratio.

### Changed

- `GET /v1/fuel-forecast` (method version 2): every horizon 1-12 is now returned; a horizon below the accuracy gate is no longer hidden but flagged. New fields per horizon: `passedGate`, `accuracy` (`ok`, `below_naive`, `uncalibrated`, `insufficient`), `accuracyNote`, `errorVsPriceUnchanged` (backtest error divided by the "price unchanged" error) and `changeBreakdownPln.season` (calendar-month effect). New per fuel: `flaggedHorizons`. `hiddenHorizons` is kept and is always empty. `brentPath` is `steo_spliced` (EIA Short-Term Energy Outlook path scaled to the current spot); the USD/PLN rate is the NBP rate of the forecast day (no Finwire FXcast). Gate: error at most 1.05 x "price unchanged" and 80% range coverage 70-90%.
- `finwire_fuelcast_pb95_3m`, `finwire_fuelcast_diesel_3m`, `finwire_fuelcast_lpg_3m` in `/v1/finwire-index` always have a value; `accuracy`, `passedGate` and both errors are in `extra`.
- MCP server 1.55.0: `get_fuel_forecast` returns every horizon with the accuracy flag note.

## 2026-11-28

### Added

- `GET /v1/healthcare/regions` (optional `voivodeship`: TERYT code, slug or `PL`) - dataset `healthcare`: finwire Healthcare Index (`finwire_healthcare_index`, 0-100), finwire Access to Care Index (`finwire_care_access_index`, median forecast waiting time in days for 11 benefits) and finwire Care Funding Index (`finwire_care_funding_per_capita`, PLN of NFZ contracts per inhabitant) for 16 voivodeships and Poland, doctors and nurses per 10,000, healthy life years, deaths under 65, monthly trend, rank correlation of money and waiting time, health expenditure of EU countries (Eurostat) and the statutory minimum of public health spending in % of GDP. New indices in `/v1/finwire-index`: `finwire_healthcare_index`, `finwire_care_access_index`, `finwire_care_funding_per_capita`; group `zdrowie` (health).
- `GET /v1/healthcare/queues` (optional `benefit`, `voivodeship`, `case` 1 or 2) - dataset `healthcare-queues`: waiting times for NFZ treatment from the NFZ API Terminy Leczenia (https://api.nfz.gov.pl/): median and quartiles of the forecast waiting time (PCUŚ) in days per benefit and voivodeship, facilities, patients waiting and removed, stable and urgent cases; monthly history with `benefit` and `voivodeship`. Aggregates only, no facilities or doctors.
- Client: `healthcareRegions()` and `healthcareQueues()`.
- MCP server 1.54.0: new tool `get_healthcare_data`; `list_finwire_indices` accepts group `zdrowie`.
- `GET /v1/ranking-market/{product}` (optional `days`, 1-400) - dataset `ranking-market`: daily market reading of four finwire rankings from offers of banks and lenders in partner networks, with daily history and the change vs the reading 30 days earlier. New indices in `/v1/finwire-index`: `finwire_business_account_cost` (median monthly fee for a business account and card without meeting the waiver condition), `finwire_business_loan_fee` (median arrangement fee in PLN for the ranking business loan scenario), `finwire_credit_card_rate` (median credit card interest rate against the statutory maximum interest), `finwire_free_loan_limit` (highest amount of a first loan at 0 PLN, with the number of lenders). Aggregates only.
- MCP server 1.51.0: new tool `get_ranking_market` (`product` required, optional `history`).
- `GET /v1/gdp` (optional `quarters`, 1-200, default 20) - dataset `gdp`: GDP of Poland by quarter from GUS (earlier quarters from Eurostat namq_10_gdp): real growth quarter on quarter (seasonally adjusted) and year on year with the EU and the euro area, the technical recession test (two consecutive quarters of falling GDP), past recessions with depth, yearly growth (AMECO) and the latest GDP forecasts of the European Commission, OECD and NBP. New index in `/v1/finwire-index`: `finwire_quarters_without_recession` (quarters since the last technical recession in Poland, 0 during a recession).
- `GET /v1/oil-prices`: new fields `data.litreToday` (`date`, `brentDate`, `brentPln`, `crudePlnPerLitre`, `maxPriceFrom`, `maxPricePb95`, `maxPriceDiesel`, `crudeShareMaxPb95Pct`, `crudeShareMaxDieselPct`: crude oil per litre today next to the maximum price in force) and `data.crudeShareIndex` (`id` `finwire_crude_share_pb95`, `name` 'finwire Crude Oil in the Petrol Price', `date`, `value`, `unit`). ORLEN wholesale prices are not redistributed, as in `/v1/fuel/retail-estimate`. New index in `/v1/finwire-index`: `finwire_crude_share_pb95` (Brent crude per litre as a percentage of the average Pb95 pump price of the same week, weekly).
- `GET /v1/oil-prices`: new field `data.polandFuelWeeks[]` (`weekDate`, `pb95`, `diesel`, `lpg`, `heatingOil`; up to 104 weeks of average pump prices in Poland in PLN per litre with taxes, European Commission Weekly Oil Bulletin), `data.stationWeeks[].stationLpg` and `stationHeatingOil`, `data.stationYear.stationLpgPct` and `stationHeatingOilPct`. New index in `/v1/finwire-index`: `finwire_lpg_share_pb95` (average LPG pump price as a percentage of the average Pb95 pump price of the same week, weekly).
- MCP server 1.52.0: new tool `get_gdp` (optional `quarters`); `get_fuel_prices` with topics `lpg` and `heating_oil` (year change from the weeks of that fuel, `finwire_lpg_share_pb95` for LPG), topic `all` and `oil` add the latest LPG and heating oil prices, topic `oil` adds crude per litre today next to the maximum price and `finwire_crude_share_pb95`, result link to `/cena-ropy`.
- `GET /v1/fuel-forecast` (optional `fuel`: `pb95`, `diesel`, `lpg`; optional `horizon`, 1-12) - dataset `fuel-forecast`: finwire forecast of the monthly average pump price of petrol 95, diesel and LPG in Poland (European Commission Weekly Oil Bulletin prices with taxes) 1-12 months ahead (Finwire Fuelcast): point with VAT, excise and fuel surcharge under the law known on the forecast day, point with tax cuts extended, 50% and 80% ranges, breakdown of the change per litre, price per litre on the EIA Brent path, backtest accuracy and accuracy of resolved frozen forecasts. Only horizons that passed the accuracy gate. New indices in `/v1/finwire-index`: `finwire_fuelcast_pb95_3m`, `finwire_fuelcast_diesel_3m`, `finwire_fuelcast_lpg_3m` (forecast 3 months ahead; empty while that horizon is below the accuracy gate).
- `GET /v1/oil-forecasts` - dataset `oil-forecasts`: Brent crude oil forecast of the latest EIA Short-Term Energy Outlook by month in USD per barrel with yearly averages, Brent spot monthly averages for the last 5 years and past EIA forecasts 12 months ahead against the actual monthly average with the error in percent.
- MCP server 1.53.0: new tool `get_fuel_forecast` (optional `fuel`, `horizon`).

## 2026-11-27

### Added

- MCP server 1.50.0: new tools `calc_occasional_leave`, `calc_court_case_costs`, `calc_vat_refund`, `calc_accident_compensation`; `calc_net_income` with `under_26`; `get_legal_limits` with building permit rules.
- `GET /v1/occasional-leave` - dataset `occasional-leave`: occasional leave (urlop okolicznościowy) under § 15-16 of the regulation on justifying absence from work and granting employees time off: paid days off for the employee's wedding, the birth of a child, the wedding of a child and the death and funeral of a relative by degree of kinship (2 days or 1 day, 0 for persons not on the list), pay per day and for all days from `gross`, table of all events. Parameters `event`, `relation`, `gross`.
- MCP server: new tool `calc_occasional_leave`.
- `GET /v1/court-case-costs` - dataset `court-case-costs`: cost of a divorce with property division (`case=divorce`, `estate`, `division` none/disputed/agreed, `noFault`) or of a consumer bankruptcy (`case=consumer-bankruptcy`) for one party, without a lawyer and with a lawyer at the statutory minimum rates: court fees (Court Costs in Civil Cases Act art. 26, 38, 76a, 79), lawyer rates (§ 2, § 4, § 8 of the Minister of Justice regulations), stamp duty on the power of attorney, trustee fee range (Bankruptcy Law art. 491^9).
- MCP: new tool `calc_court_case_costs`.
- `GET /v1/business-poland/vat-refund` - Polish VAT refund deadline (VAT act art. 87) for the JPK_V7 filing date (`filed`): every refund type (`standard` 40 days, `vat-account` and `accelerated` 25 days, `retail` 15 days from the return deadline for online cash register sellers, `no-sales` 180 days, `no-sales-secured` 60 days) with the count start, nominal end, last day after the Saturday and public holiday shift (Tax Ordinance art. 12) and its reason; optional `variant` (fills `selected`), `deductionMonth` and `quarterly` for the input VAT deduction window (art. 86(10)-(13)): periods with return deadlines and the correction years.
- MCP: new tool `calc_vat_refund`.
- `GET /v1/business-poland/accident-compensation` - dataset `accident-compensation`: one-off compensation from ZUS for an accident at work or an occupational disease (Act on social insurance for accidents at work and occupational diseases, art. 11-15): `mode=injury` PLN per percent of health impairment, the increase after a worsening (`previousPercent`) and for total incapacity (`incapacity`); `mode=death` compensation for the family of a deceased insured (`spouse`, `children`, `others`, `paidToDeceased`) with the equal share; amounts in force on the decision `date` from the yearly ministerial notice in Monitor Polski (or the statutory formula from the GUS average wage before the notice), with the notice used and the history of periods.
- MCP: new tool `calc_accident_compensation`.
- `GET /v1/legal-limits`: block `buildingPermit` (dataset `legal-limits`) - building a house without a building permit under the Construction Law: footprint and storey limits of a small house on a notification with building from delivery (art. 29 ust. 1 pkt 1a), objection period for a notification with design, permit decision deadline, recreation cabin limits (art. 29 ust. 1 pkt 16), completion objection period, and setback distances from the plot boundary usable in the transition period of art. 102a (`setback`, null after `transitionUntil`).
- MCP: `get_legal_limits` summarises the rules for building a house without a building permit.
- finwire Health Contribution Forecast (`finwire_health_contribution_forecast`) in the finwire index register: `GET /v1/finwire-index/finwire_health_contribution_forecast` - the minimum monthly voluntary NFZ health insurance contribution for the quarter whose base GUS has not announced yet, with range and accuracy of the method; history of ex ante forecasts per quarter. `GET /v1/legal-limits`: `voluntaryHealth.current`, `next` and `lastAnnounced` have `indexId` (set on forecast quarters). MCP server 1.49.0: `get_legal_limits` names the index in the forecast line.

## 2026-11-26

### Changed

- **Breaking** (names only): finwire index names are now in English everywhere in the API and MCP, e.g. `finwire Mortgage Barometer`, `finwire Suburban Discount`. `GET /v1/finwire-index` and `/v1/finwire-index/{id}`: `name`, `shortName`, `description`, `periodLabel` and `citation` in English, new field `namePl` with the name used on finwire.pl; group labels in English. Ids (`finwire_*`), values and periods are unchanged. MCP server 1.48.0.

### Added

- `GET /v1/housing/suburban-discount` - dataset `suburban-discount`: finwire Suburban Discount (`finwire_suburban_discount`), how much cheaper per m² flats are in the municipalities bordering each of 16 voivodeship cities than in the city (median price per m² from notarial deeds, RCN, last 4 full quarters, medians from 30 deeds): city and ring medians, discount in % and PLN per m², a year earlier, every bordering municipality with its median and discount; index value (median of the city discounts, from 12 cities) with history from rolling 4-quarter windows. Dataset `municipality-flat-prices` now links to https://finwire.pl/najtansze-mieszkania-w-polsce#gminy.
- MCP server 1.47.0: `get_municipality_flat_prices` with `around` (a voivodeship city) returns the suburban discount.
- `GET /v1/housing/municipalities` and `GET /v1/housing/municipalities/{teryt}` - dataset `municipality-flat-prices`: flat transaction prices per m² from notarial deeds (RCN) in every municipality (gmina) with deeds, as a local government unit (Warsaw districts and city delegations merged into the city): last 4 full quarters of the county (earlier when the county enters deeds late, `windowShifted`), deeds, median and quartiles from 30 deeds (`smallSample` = count only), median flat area and price, primary and secondary market, year-over-year change, deeds per 1000 residents; one municipality with quarterly history since 2010. Filters `voivodeship` and `q` (name); pages with `limit` (1-500, default 100) and `offset`, sorting with `sort` (`teryt`, `name`, `deeds`, `median`) and `order`; `total` and `next` (URL of the next page).
- MCP server 1.45.0: new tool `get_municipality_flat_prices`.
- `GET /v1/foreign-income-pit` - dataset `foreign-income-pit`: Polish income tax of a Polish resident on a salary from an employment contract in Germany, Netherlands, United Kingdom, Norway, Ireland, Belgium, Denmark, Austria, Spain, France, Czechia, Sweden, Italy or the United States: treaty method for the tax year after the MLI (exemption with progression or proportional credit), each monthly payment converted at the NBP table A rate of the last business day before the payment (PIT act art. 11a), 30% of the foreign per diem exempt for each day abroad (art. 21 sec. 1 pt 20), employee costs, credit for the foreign tax, abolition relief with its cap (art. 27g), tax due, surcharge or refund, return forms and filing deadline.
- MCP server 1.44.0: new tool `calc_foreign_income_pit`.
- `GET /v1/business-poland/start` - starting a sole proprietorship (JDG) and its first 3 years: steps with dates (CEIDG application, NIP and REGON, ZUS registration within 7 days under art. 36(4) of the social insurance act, VAT registration, business account, cash register), ZUS stages (start relief 6 months, Entrepreneurs' Law art. 18; preferential base 24 months, art. 18a; small ZUS plus, art. 18c; full ZUS) with monthly social and health contributions from the bases of each year, VAT exemption and cash register limits pro rata in the start year (VAT act art. 113(9)).
- MCP server 1.43.0: new tool `plan_business_start`.
- `GET /v1/business-poland/suspension` - suspending a sole proprietorship (zawieszenie działalności, Entrepreneurs' Law art. 22-25): ZUS contributions for the partial month (base divided by the days of the month, art. 18(9) of the social insurance act), minimum health contribution, earliest end of suspension, latest end for childcare suspension (art. 36aa), resumption month, ZUS/PIT/VAT deadlines moved to the next business day, VAT deregistration after 6 months.
- `GET /v1/business-poland/seniority-bonus` - seniority bonus (dodatek stażowy) by employee group (civil service, local government, teachers, budget sector): percent per year, cap, first year, amount from the base salary and the date of the next increase, with the legal basis per group.
- `GET /v1/business-poland/pay-transparency` - pay transparency obligations (Labour Code art. 18^3ca-18^3d, in force since 24 December 2025) and the transposition status of Directive (EU) 2023/970 with obligations by headcount.
- `GET /v1/labour-office-support` - labour office support under the labour market act (Dz.U. 2025 poz. 620): start-up grant, training and education loans as multiples of the GUS average wage, PFRON grant, and the sickness benefit after the end of employment (optional `employmentEnd`, `sicknessStart`, `sicknessEnd`: entitlement and end date under art. 7 of the sickness benefits act).
- `GET /v1/cash-loan-prepayment` - dataset `cash-loan-prepayment`: early repayment of a consumer cash loan (consumer credit act art. 48-50): interest saved with a shorter term or a lower instalment, maximum fee (1% or 0.5% of the repaid amount, fixed rate only, capped at the interest due, applicable only above 3 times the average wage in 12 months).
- `GET /v1/energy/appliance-costs` - household electricity use: kWh and monthly and yearly cost of appliances at the G11 marginal price from URE tariffs (average or selected operator).
- `GET /v1/series/fx-cross?base=EUR&quote=USD&range=1Y` - dataset `fx-cross`: cross rates computed from NBP table A mid rates, with history.
- MCP server 1.42.0: new tools `calc_business_suspension`, `calc_seniority_bonus`, `get_pay_transparency`, `get_labour_office_support`, `calc_cash_loan_prepayment`, `calc_electricity_usage`.

### Changed

- `GET /v1/income/counties`: new list `provinces` (dataset `municipal-income`) - 16 provinces (wojewodztwa) ranked by residents income per capita, the sum of income and population of all their municipalities (the same measure as municipalities and counties). MCP `get_regional_data` with `topic=income level=powiat` lists the provinces.
- `GET /v1/legal-limits`: block `civilLawTaxes.inheritance` gets the cost of confirming who inherits (`certificateCourtFee`, court fees act art. 49(1)(1); `certificateNotaryNet` and `certificateNotaryGross`, notarial inheritance certificate and protocol, notary fee regulation § 10a), the SD-Z2 deadline for close family (`groupZeroReportMonths`, inheritance tax act art. 4a) and the holding period for an inherited flat (`inheritedPropertySaleTestYears`, PIT act art. 10(5), counted from the end of the year in which the deceased acquired it); `get_legal_limits` summarises them.
- `get_build_cost` (MCP): with `area_m2` the summary names the estimate as the reference sum insured for the building in home insurance (walls and fixtures, contents separately).
- `GET /v1/legal-limits`: new block `civilLawTaxes` (dataset `legal-limits`) - tax on prizes (PIT art. 30(1)(2) and exemptions art. 21(1)(6a) and (68)), tax on civil law transactions for loans (0.5%) and sale of movable property (2%) with exemptions (PCC art. 9) and the PCC-3 filing deadline, renunciation of inheritance vs disclaimer (Civil Code art. 1048 and 1012-1020) with notary fees.
- MCP server 1.42.0: `get_legal_limits` summarises `civilLawTaxes`; `get_currency_rates` takes `quote` and `range` for cross rates (e.g. `code=EUR quote=USD`).
- `GET /v1/legal-limits`: block `civilLawTaxes` gets `privateLoan` (dataset `legal-limits`) - private loan rules from the Civil Code: documentary form above 1000 zł (art. 720 § 2), cap on costs other than interest for a loan to a consumer (art. 720^2: 20% a year, 25% in total), repayment 6 weeks after notice without a date (art. 723), 6-year limitation (art. 118), 19% PIT on interest for the lender (PIT act art. 30a(1)(1)). `privateLoan` is null when unavailable.
- MCP server 1.43.0: `get_legal_limits` summarises private loan rules.
- `GET /v1/jst-budget/ranking?metric=debt`: each entry gets `debtToAnnualSpendingPct` (debt at the end of the quarter as % of total spending of the last full year), the response gets `zeroDebtSharePct` (share of units without debt) and `spendingYear`.
- MCP server 1.43.1: `get_municipal_budget` with `metric=debt` reports debt as % of annual spending and the share of municipalities without debt.
- `GET /v1/pension-payment-dates`: new block `pensionSupplements` (dataset `pension-payment-dates`) - monthly supplements to the pension from 1 March with the amount from the announcement in Monitor Polski, eligibility and legal basis: care supplement, complete orphan supplement, veteran supplement (Veterans Act art. 15), compensatory supplement (15% of the veteran supplement, art. 20(2)(2)), energy lump sum (art. 20(2)(3)) and secret teaching supplement (Teachers' Charter art. 90). Amounts update from the ZUS and Office for Veterans announcements.
- MCP server 1.46.0: `get_pension_stats` (payment dates) lists the monthly pension supplements; `get_regional_data` with `level=powiat` lists provinces; `get_legal_limits` summarises the cost of confirming who inherits; `get_build_cost` names the reference sum insured.

## 2026-11-25

### Changed

- `GET /v1/family-benefits`: new block `socialAssistance` (dataset `family-benefits`, MCP `get_family_benefits`) - social assistance from municipalities under the act on social assistance (pomoc społeczna): income criteria for a single person and per person in a family with the maximum permanent allowance from the Council of Ministers regulation under art. 9(8) (`criteria`, `criteriaUpcoming` when announced), rules of the permanent, periodic and purpose allowances (art. 37-41), housing allowance income limits as 40% and 30% of the GUS average wage with own share, normative floor area and minimum payout, the energy allowance for persons with the housing allowance from the latest minister announcement in Monitor Polski (`current` = whether its period covers today), and heating and energy vouchers (`vouchers.open`, `upcoming`, `lastEnded`) with income limits, amounts and application windows. `socialAssistance` is null when the amounts are unavailable.
- MCP server 1.41.0: `get_family_benefits` also answers on social assistance, housing allowance, energy allowance and heating vouchers.

### Added

- `GET /v1/pension-payment-dates`: new block `supplementaryBenefit` (dataset `pension-payment-dates`) - supplementary benefit for persons unable to live independently (świadczenie uzupełniające, Act of 31 July 2019): gross public benefits threshold in force from 1 March (`thresholdPln`, ZUS announcement, art. 2(2)-(4)) and from the next 1 March when announced or computed from the pension indexation rate (`nextThresholdPln`), maximum 500 PLN a month (art. 4(1)), the amount rule (the lower of the maximum and the threshold minus the gross benefits; care supplement, care allowance and earned income not counted), age 18+, PIT exemption.
- MCP server 1.41.0: `get_pension_stats` summarises the supplementary benefit threshold and maximum.
- `GET /v1/life-insurance` - dataset `life-insurance`: life insurance market from the quarterly KNF bulletin "Rynek ubezpieczeń" (part D, tables D.1a and D.1c, domestic life insurers, class I) since Q1 2017: average annual gross written premium per individual contract over 4 quarters for the class I total and groups 1-5 (life, marriage and birth assurance, unit-linked, annuity, accident and sickness supplementary to life cover) with change vs a year earlier, group premium per person covered by group insurance, individual and group contracts in force and insured persons at the quarter end, premium by individual and group contracts and single-premium share, gross claims and benefits paid and paid per 100 PLN of premium, year-to-date values and quarterly history. Market averages in PLN, not a quote for a specific person. New finwire index `finwire_life_avg_premium` (finwire Average Life Insurance Premium): individual premium of class I over 4 quarters divided by the average number of individual contracts in force at the start and end of those quarters, first value Q1 2018.
- MCP server 1.40.0: new tool `get_life_insurance_market`; `life-insurance` in `search_datasets` and `get_dataset`.
- `GET /v1/legal-limits`: new block `voluntaryHealth` (dataset `legal-limits`) - voluntary health insurance in the Polish NFZ (art. 68 of the health care services act): minimum monthly contribution for the current quarter, 9% of the average monthly wage in the enterprise sector including profit payouts from the previous quarter (Prezes GUS announcement in Monitor Polski, `status` `announced`), and for the next quarter as a finwire prediction (`finwire_prediction`: last quarter times the seasonal change a year earlier, range from the largest error in 8 backtest quarters, expected announcement date); last announced quarter, one-off surcharge for a gap in insurance (20, 50, 100, 150, 200% of the base, art. 68 ust. 8) with the NFZ instalments, bases for volunteers (minimum wage) and non-EU students (special care allowance), due day.
- MCP server 1.39.0: `get_legal_limits` summarises the voluntary NFZ health insurance contribution now and in the next quarter and the gap surcharge.
- `GET /v1/currencies/forecast` (optional `currency`, `horizon`: 1d, 1w, 1m, 3m, 6m, 12m) - dataset `currency-forecast`: finwire exchange rate forecast against PLN for 12 NBP table A currencies (Finwire FXcast): 50% and 80% ranges for the next NBP table, 1 week, 1, 3, 6 and 12 months, point ("no change" unless the forward rate won the 10-year backtest) and forward rate from the central bank rate difference; backtest accuracy (coverage of the ranges, mean error of no change and of the forward rate), accuracy of resolved forecasts frozen on the day they were made, unpublished horizons below the accuracy gate, next NBP table and next RPP, ECB and Fed decisions. New finwire indices `finwire_fxcast_eur_3m`, `finwire_fxcast_usd_3m`, `finwire_fxcast_gbp_3m`, `finwire_fxcast_chf_3m`, `finwire_fxcast_nok_3m` (half-width of the 80% range for 3 months, % of the rate).
- MCP server 1.38.0: new tool `get_currency_forecast` (optional `currency`, `horizon`); `currency-forecast` in `search_datasets` and `get_dataset`.
- `GET /v1/business-poland/mandate-vs-employment` (`gross`; optional `sickness`, default true, `student`, `sickDays` 1-33, default 10, `year`) - dataset `business-poland`: mandate contract (umowa zlecenia) vs employment contract (umowa o pracę) for the same monthly gross pay: take-home pay, social security, health contribution, income tax and cost to the payer on both contracts, statutory paid leave days (`paidLeaveDays`, `paidLeaveDaysFrom10y`) and their value at a fixed salary, gross (`paidLeaveValue`) and take-home (`paidLeaveValueNet`), from the working days of the year, the yearly take-home balance employment minus mandate (`annualNetBalance`: net pay difference x 12 plus paid leave net, sick leave not included), sick pay for `sickDays` days with the payer and the waiting period (employer sick pay at 80% after 30 days of insurance vs ZUS sickness benefit only with voluntary sickness insurance after 90 days), notice period (Labour Code by tenure vs termination at any time) and whether the mandate counts towards length of employment (`seniority.status`, dates in `seniorityFrom`), with the ids of the legal facts used.
- MCP server 1.37.0: new tool `compare_mandate_vs_employment` (`monthly_gross`; optional `voluntary_sickness`, `student_under_26`, `sick_days`, `year`).
- `GET /v1/business-poland/notice-period` (`served` YYYY-MM-DD; optional `by`: `employee`, `employer`, `agreement`; `contract`: `indefinite`, `fixed`, `replacement`, `trial`; `start`, `trial`, `contractEnd`, `agreedEnd`, `employerReasons`, `payday`, `salary`, `unusedLeaveDays`, `lang`) - dataset `business-poland`: end of a Polish employment contract after notice or by mutual agreement under the Labour Code: notice period from the length of service (art. 34, 36), termination date (weeks end on Saturday, months on the last day of a month; a fixed-term contract ends earlier on its own end date), last payday (art. 85), holiday equivalent pay-out date and amount (art. 171), paid days off to look for a job when the employer gives notice (art. 37), severance pay in months of pay with the cap (collective dismissals act, art. 8 and 10), employment certificate day (art. 97), legal facts with verification date. New MCP tool `calc_notice_period`.
- `GET /v1/parental-leave-plan` (optional `birthDate` YYYY-MM-DD, `children` 1-5, `prenatalWeeks` 0-6, `motherParentalWeeks` and `fatherParentalWeeks` 0-43, `paternityWeeks` 0-2, `motherGross` and `fatherGross` 0-1000000 PLN, `request815` true or false) - dataset `parental-leave-plan`: plan of maternity, parental and paternity leave for both parents in Poland from the birth date (Labour Code art. 180-183, sickness and maternity benefits act art. 29a-31, rules in force now): periods with dates, weeks, rate, daily benefit and amount, maternity benefit per month for each parent, totals and the family total of the other payment variant (81.5% on the mother's request vs 100% and 70%), deadlines (81.5% request, paternity leave, parental leave and its 21-day notice), unused non-transferable weeks, benefit base and the parental allowance floor.
- MCP server 1.37.0: new tool `plan_parental_leave` (optional `birth_date`, `children`, `prenatal_weeks`, `mother_parental_weeks`, `father_parental_weeks`, `paternity_weeks`, `mother_gross`, `father_gross`, `request_815`); `parental-leave-plan` in `search_datasets` and `get_dataset`.

## 2026-11-24

### Added

- `GET /v1/series/gold/fineness` (optional `range`: `1y`, `5y`, `max`, default `1y`) - dataset `gold-fineness`: price of 1 g of gold of each fineness legal in Poland (Prawo probiercze art. 24: 999, 960, 750, 585, 500, 375, 333) with karats, from the NBP price of 1 g of gold of fineness 1000 (gold content only, no margin or workmanship); price of a troy ounce of pure gold in USD at the NBP table A USD mid rate of the quote day or the last earlier day; latest, previous and year-ago quote, all-time high and history (`pricePerGramPln`, `ounceUsd`, at most 500 points, `thinned`). Attribution "NBP".
- `GET /v1/series/fx-ranking` (optional `limit` 1-200) - dataset `fx-ranking`: most expensive currencies against PLN from NBP tables A and B of the same day (the day of the latest weekly table B), PLN per 1 unit and units per 1 PLN, place and rate 52 weeks earlier, places gained or lost and the change in %. SDR (XDR) excluded; equal rates share a place.
- `GET /v1/series/fx/{code}`: history of NBP table B currencies (weekly mid rates, e.g. `RUB`, `AED`, `EGP`, `BYN`); before, table B codes returned an empty history.
- MCP server 1.36.0: `get_currency_rates` takes `fineness=true` for the gold price by fineness and the troy ounce in USD, now and a year ago, and `ranking=true` (optional `code`) for the most expensive currencies or the place of one currency; `gold-fineness` and `fx-ranking` in `search_datasets` and `get_dataset`.
- `GET /v1/energy/regulated-prices`: new field `gas.distribution.refGcvKwhM3` (dataset `energy-tariffs`) - calorific value of high-methane gas E in kWh/m3 that the PSG tariff uses to convert m3 to kWh (Taryfa PSG nr 14, pkt 1.11); invoices use the factor of their billing period.
- `GET /v1/pension-payment-dates`: new fields `socialPension` (renta socjalna in force, PLN gross: 100% of the minimum total disability pension, art. 6(1) of the Social Pension Act) and `minimumPensionTopUp` (conditions of the ZUS top-up to the minimum pension, art. 87 of the FUS pension act: minimum age and years of contributory and non-contributory periods for women and men, non-contributory periods counted up to 1/3 of contributory periods, exclusions for earned income above the top-up and for a concurrent military, police or KRUS pension).
- `GET /v1/cumulative-inflation` (optional `from`, `to`: YYYY or YYYY-MM) - dataset `cumulative-inflation`: cumulative CPI inflation in Poland between two months or years since 1982 from the chain of GUS consumer price indices (December on December for full years, month on month within a year): cumulative %, price factor, average per year, number of months and base month; every year with December-on-December inflation and the GUS yearly average index; cumulative inflation from January of each year to the latest published month.
- `GET /v1/fuel/retail-estimate` (optional `weeks` 1-104, default 12) - dataset `fuel-retail-estimate`: finwire estimate of the average pump price of petrol 95 and diesel in Poland for the next day (`finwire_hurtcast_pb95`, `finwire_hurtcast_diesel`): wholesale price of the last 4 days plus the station margin of the 2 latest European Commission Weekly Oil Bulletin weeks with the same VAT regime, plus VAT, not above the maximum price of the Minister of Energy while it applies; VAT rate, maximum price, backtest accuracy (mean absolute error per litre over up to 104 weeks, share of weeks within 10 groszy) and recent backtest weeks. Derived numbers only; wholesale prices are not redistributed.
- MCP server 1.35.0: new tool `calc_gas_bill` (`annualKwh` or `annualM3`, optional `factor`, `area`, `group`) - household gas bill from the URE tariffs in force today, split into energy, distribution and fixed fees with VAT, per PSG tariff area, and the same use in the next tariff once URE has approved it; `get_pension_stats` summarises the social pension and the top-up conditions; new tool `get_cumulative_inflation` (optional `from`, `to`, `years`); `cumulative-inflation` in `search_datasets` and `get_dataset`; new tool `get_fuel_retail_estimate` (optional `weeks`); `fuel-retail-estimate` in `search_datasets` and `get_dataset`.

## 2026-11-23

### Added

- `GET /v1/credit-market/banking-sector` (optional `group`: `sector`, `commercial`, `branches`, `cooperative`; `months` 1-240) - dataset `banking-sector`: Polish banking sector from KNF monthly data (FINREP): household housing loans (also by currency) and consumer loans with stage 2 and impaired loans (IFRS 9 stage 3), provisions and ratios, household deposits by currency, and the profit and loss account (`profit`): net and gross profit, tax, net interest and fee income, total operating income, operating costs and impairment year-to-date (as published by KNF), a year earlier, in the month and over 12 months (derived by finwire.pl), tax as % of gross profit, costs as % of income, monthly history, and the finwire index finwire Interest Share of Bank Income (`finwire_bank_interest_share`: net interest income / total operating income over 12 months). Attribution "KNF".
- MCP server 1.34.0: new tool `get_banking_sector` (optional `group`, `history`); `banking-sector` in `search_datasets` and `get_dataset`.
- `GET /v1/finwire-index/finwire_poland_rating` - finwire Poland Rating: average notch of the current long-term foreign-currency ratings of Poland by Fitch, Moody's, S&P, Morningstar DBRS and Scope Ratings on a common scale (AAA = 20, A- = A3 = A (low) = 14), yearly history (end of year, current year as of today), `extra` with the rating closest to the average and the outlook balance. Only the derived index; the ratings of the agencies are not redistributed.

## 2026-11-21

### Changed

- `GET /v1/world/policy-rates`: Poland's CPI and real rate now use the GUS reading when its month is at least as recent as the BIS long CPI series (BIS publishes Poland later and from its own index); new field `poland.cpiSource` (`label`, `url`) names the source of `poland.cpiYoyPct`.

### Added

- `GET /v1/daily-price-index` - new field `storeComparison` (dataset `daily-price-index`, MCP `get_daily_price_index`): the same Daily price index finwire computed from the quotes of each online shop only (`value`, `changeSinceBasePct`, `changeMonthAgoPct` vs the reading about a month earlier), category changes per shop (`basis`: `gus` = completed month m/m next to GUS CPI of the same category in `gusCpi`, `mom` = month to date, `base` = since the base month; `changePct` null when the shop has fewer than `minProducts` products in the category) and the daily index per shop (`series`). Price changes only, no prices; covers only the listed shops, not the whole market.
- `GET /v1/cost-of-living` - dataset `cost-of-living`: finwire City Cost of Living (`finwire_city_cost_of_living`), monthly cost of housing and living of a family of 2 adults and 1 child in 17 Polish cities, renting a 3-room flat and owning it without a mortgage, with each component and its period (asking rent of 3-room listings, GUS running costs, property tax at the upper limit, GUS household budget expenses outside housing indexed with CPI, flat price from RCN deeds, years of rent to buy).
- `GET /v1/car-costs` (optional `days`) - dataset `car-costs`: daily cost of driving 100 km in Poland (`finwire_car_cost_100km`, finwire Cost of 100 km) with petrol 95, diesel, LPG and electricity (home G12 night zone, public AC and DC median ad hoc price) for the ICCT reference compact car; petrol and diesel at the maximum price while the cap applies, then at the Weekly Oil Bulletin average; daily prices with sources, the same day a year earlier, NBP EUR and USD mid rates; legal constants: customs duty for cars from outside the EU (TARIC, US-origin preference), import VAT and the order duty, excise, VAT, PCC on a used car with the exemption threshold, toll motorway sections for cars up to 3.5 t with announced changes, speeding fines and penalty points.
- `GET /v1/family-benefits`: new block `familyBenefitAmounts` (dataset `family-benefits`, MCP `get_family_benefits`) - family benefits paid by municipalities from the Council of Ministers regulation under art. 19(4) of the family benefits act: family allowance by age of the child, supplements, income thresholds per person, birth grant, care benefit and special care allowance with the legal basis of each amount (`current`, `upcoming` when new amounts are announced, `history` since 2018), benefit period and income year, the reduction rule above the threshold, next review dates (`nextReview`), the nursing benefit świadczenie pielęgnacyjne for the current and next year computed from the minimum wage (`careAllowance`), Dobry Start, and the finwire index `finwire_family_allowance_real` (finwire Real Family Allowance: family allowance per child aged 5-18 in prices of the month of the last review, GUS CPI month on month, monthly history). `familyBenefitAmounts` is null when the amounts are unavailable.
- `GET /v1/rkm-price-limits`: new block `housingPrograms` - state of Polish government housing programmes (family housing loan with its statutory deadline, Safe Loan 2% only for applications filed before 22 August 2025, withdrawn government bills Pierwsze klucze and #naStart, draft amendment of the family housing loan act); `state` one of `active`, `ended`, `closed`, `withdrawn`, `draft`, `parliament`, `enacted`, `in-force`, `rejected`, bill stage from the Sejm process card. MCP `get_rkm_price_limits` returns the same block in the summary.
- `GET /v1/oil-prices` (optional `history`: `1y`, `5y`, `max`) - dataset `oil-prices`: Brent (RBRTE) and WTI (RWTC) crude oil spot prices from the U.S. Energy Information Administration in USD per barrel and in PLN at the NBP mid USD rate of the trading day or the last earlier day, week, month and year change, 52-week high and low, position of the PLN price in its history, Brent-WTI spread, finwire index `finwire_brent_pln` (finwire Brent Oil in PLN), recent weeks of Polish pump prices (European Commission Weekly Oil Bulletin) and the maximum price (Minister of Energy) next to the crude cost per litre and its share in the pump price.
- `GET /v1/market/account-costs` (optional `group`: `all`, `young`, `fx`) - dataset `account-costs`: median and percentiles of the annual cost of a personal account and debit card (with and without meeting the fee waiver conditions) for all accounts of the finwire.pl ranking or for accounts for young people and children, and monthly fees of foreign currency accounts from the KNF comparison (account, debit card, SEPA transfer). Aggregates only, no single offers.
- `GET /v1/ofe` (optional `months`) - dataset `ofe`: open pension funds (OFE) from KNF monthly data since October 2017 (gaps where KNF search has no file): members, member and inactive accounts, contributions from ZUS, accounting unit value and net assets by fund and total; net rates of return over 12, 36, 60 and 120 months by fund and weighted average (KNF, April and October); 100 PLN in OFE vs 100 PLN on the ZUS subaccount over the same window (yearly indexation from 1 June); yearly ZUS subaccount indexation; finwire index `finwire_ofe_vs_subaccount_10y` (finwire OFE vs ZUS Subaccount Gap). Attribution "KNF" and "ZUS".
- `GET /v1/build-cost` (optional `voivodeship`, `quarters`, `months`) - dataset `build-cost`: replacement cost of 1 m2 of a residential building announced by voivodes every half year (average of the two latest announcements, derived from the BGK family housing loan limits) for 52 locations and 16 voivodeships with the change year on year, a 120 m2 house per voivodeship, finwire index `finwire_house_build_cost` (finwire House Building Cost) with quarterly history, GUS construction and assembly price indices by division of section F (monthly since 2010, m/m and y/y, preliminary flag).
- MCP server 1.32.0: new tools `get_car_costs` (optional `distance_km`, `energy`, `consumption`, `persons`, `round_trip` for a trip cost) and `get_cost_of_living` (optional `city`); `get_daily_price_index` returns the store comparison (`storeComparison`); `get_family_benefits` returns the family benefit amounts (`familyBenefitAmounts`); datasets `car-costs` and `cost-of-living` in `search_datasets` and `get_dataset`.
- MCP server 1.33.0: new tools `get_ofe_stats` (topics `market`, `returns`, optional `fund`) and `get_build_cost` (optional `voivodeship`, `area_m2`, `location`, `history`); `get_fuel_prices` accepts `topic` (`all` default, `max`, `oil`: Brent and WTI from `/v1/oil-prices`); `get_bank_rates` accepts `product: accounts` with optional `group` (`all`, `young`, `fx`); `get_rkm_price_limits` returns the housing programmes (`housingPrograms`); datasets `oil-prices`, `account-costs`, `ofe` and `build-cost` in `search_datasets` and `get_dataset`.

## 2026-11-20

### Added

- `GET /v1/housing/cities` - dataset `city-flat-prices`: flat prices per m² in Polish cities from notarial deeds (RCN, GUGiK), last 4 full quarters, cities with at least 200 deeds and no quarter gaps, from the cheapest median: quartiles, median area and price, secondary and primary market, year-over-year change, developer price-list median (dane.gov.pl) in the same city.
- `GET /v1/housing/cities/{city}` - one city with a finwire.pl page: rank, latest quarter with enough deeds, quarterly medians since 2010 (all markets, secondary, primary).
- `GET /v1/housing/land-prices` and `GET /v1/housing/land-prices/{voivodeship}` - dataset `land-prices`: median price per m² of building plots from notarial deeds (RCN) by province and county, rural vs urban areas, quarterly trend, price of a 10-are plot per county.
- `GET /v1/deposits/history` - dataset `deposit-rate-history`: yearly average rate on new household term deposits (NBP MIR) since 2005 by maturity, annual CPI (GUS) and the real result, finwire index `finwire_real_avg_deposit_rate` (finwire Real Average Deposit Rate).
- `GET /v1/household-inflation` - dataset `household-inflation`: GUS inflation by household group (personas, GUS groups) and the retiree and pensioner inflation block (monthly readings since 2018, year-to-date averages, the index used by the pension indexation formula).
- `GET /v1/wages/enterprise`: new field `officialAverages` - official average wages (GUS) with amount, period, announcement and application dates and legal uses.
- `GET /v1/legal-limits`: new blocks `zfss` (company social benefits fund allowance base and rates) and `lifeExpectancy` (GUS life expectancy tables for ages 55-75, current and previous edition).
- `GET /v1/series/fx-customs` (optional `code`) - dataset `fx-customs`: customs exchange rates, the NBP table A mid rate of the penultimate Wednesday of a month applied in the next calendar month, for the current and next month (`currentMonth`, `nextMonth` with `status` `ok`, `pending` or `no-table`) and every table A currency with the difference to the latest NBP mid rate (`diffPct`).
- `GET /v1/pension-payment-dates` - dataset `pension-payment-dates`: ZUS old-age and disability pension payment calendar for 12 months from the current month. Payment days from ZUS announcements (`rule.paymentDays`); a date on a Saturday, Sunday or public holiday is paid on the last working day before it (`shifted`, `shiftDays`, `shiftReason`, `holiday`, `paidInPreviousMonth`). Next payment for each payment day (`nextPayments`), 800+ payment deadlines by filing date (art. 21 sec. 4-5c of the Act on state aid in raising children), minimum pension and minimum partial disability pension in force, number of ZUS pension recipients and average amounts from the latest monthly ZUS publication (`recipients`, null without ZUS data).
- `GET /v1/local-fees` - dataset `local-fees`: upper limits of Polish local fees per tax year from the Minister of Finance announcements in Monitor Polski (market fee, tourist and spa fee per day until 2026, dog fee, advertising fee fixed and per m², tax on trucks, tractor units, trailers and buses); tourist and spa fee per night from 1 January 2027 (act Dz.U. 2026 poz. 1354), positions repealed for a year flagged `inForce: false`; finwire Family Week Resort Fee (`finwire_resort_fee_family_week`, maximum fee for 7 nights of 2 adults and 2 children by resort type); agricultural and forest tax per hectare from GUS rye and wood prices.
- `GET /v1/prices/retail` - new field `excise` (dataset `retail-prices`, MCP `get_retail_prices`): excise duty and VAT in the price of a pack of 20 cigarettes, vodka 0.5 l, beer 0.5 l and wine 0.75 l (GUS Local Data Bank P1467, yearly prices for Poland and provinces) and a litre of petrol 95 and diesel (GUS monthly prices) at the rates in force on `asOf`, the next announced rate with the excise at the same price (`pendingJournal` = law signed, not yet in the Journal of Laws), current and next rates of all excise goods, and the index finwire Excise Share in Cigarette Prices (`finwire_cigarette_excise_share`, share of excise in the average pack price, yearly). `excise` is null when the data is missing.
- MCP server 1.30.0: new tools `get_city_flat_prices` and `get_household_inflation`; `get_housing_prices` accepts `property: land` and `voivodeship`; `get_deposit_bank_average` accepts `view=history`; `get_regional_data` (topic `wages`) returns official averages; `get_legal_limits` returns the ZFSS allowance and life expectancy tables.
- MCP server 1.31.0: new tool `get_local_fees` (optional `nights`, `persons`, `resort_type` for the maximum fee for a stay); `get_currency_rates` accepts `customs` (customs exchange rates of the current and next month); `get_pension_stats` returns the ZUS payment calendar (`paymentCalendar`) and accepts `payment_day`; `get_retail_prices` returns the `excise` block; `get_legal_limits` returns the `business` block and `get_next_year_limits` the euro business limits and the petty fiscal offence threshold; datasets `fx-customs`, `pension-payment-dates` and `local-fees` in `search_datasets` and `get_dataset`.

### Changed

- `GET /v1/legal-limits/next-year`: the `ryczalt_limit` note separates the limit in force from a law passed by Parliament but not yet published.
- `GET /v1/legal-limits`: new `business` block - euro-denominated limits (small VAT, PIT and CIT taxpayer, VAT agent commission, flat-rate tax eligibility, de minimis one-off depreciation, full accounting threshold) in PLN for the previous, current and next year at the NBP mid rate of the first business day of October (`eurRates`, `eurLimits` with the rounding rule of each law), fiscal penal code fines, daily rates and value thresholds from the minimum wage (`taxOffences.current`, `taxOffences.next`) and monthly company car private use amounts (`companyCarPrivateUse`). MCP `get_legal_limits` returns them.
- `GET /v1/legal-limits/next-year`: new items `vat_small_taxpayer`, `pit_small_taxpayer`, `depreciation_de_minimis`, `full_accounting_threshold` and `kks_offence_threshold` (MCP `get_next_year_limits`).

## 2026-11-19

### Added

- `GET /v1/deposits/bank-average` (optional `months`) - dataset `deposit-bank-average`: NBP MIR average rate on new household term deposits in PLN by original maturity (`byTerm`: rate, value of new deposits and share) and history since 2005 (`avgNewDepositHistory`), average rate and APRC (RRSO) of new consumer loans (`newConsumerLoans`), and the index finwire Deposit Choice Premium (`finwire_deposit_choice_premium`): finwire deposit index minus the average new 1-3 month deposit in pp and in PLN per year on PLN 10,000 after tax (`latest`, `live`, `history`).
- `GET /v1/deposits/forecast` (optional `months`) - dataset `deposit-forecast`: Finwire Depocast (`finwire_deposit_rate_forecast`), forecast of the average new deposit rate (NBP MIR) 1, 3 and 6 months after the latest NBP month with an 80% interval, assumed NBP reference rate and walk-forward backtest accuracy; only horizons that passed the accuracy gate (`hiddenHorizons` counts the others); `settled` earlier forecasts with NBP readings.
- `GET /v1/household-savings` - dataset `household-savings`: financial assets of households in Poland at the end of each quarter since Q4 2003 (NBP quarterly financial accounts published by the ECB, QSA) by group (cash, deposits, debt securities, equity, investment funds, life insurance, pension entitlements, other), finwire index `finwire_household_invested_share` (share outside cash and deposits), Poland among countries in the OECD financial dashboard, investment funds, PPK, IKE and IKZE and retail savings bond sales from other datasets. `quarters` limits the history.
- `GET /v1/world/policy-rates` - dataset `world-policy-rates`: central bank policy rates of BIS economies (euro area as one bank), real rates (policy rate minus annual CPI), place of the NBP reference rate with monthly history since 2000 as the finwire index finwire NBP Rate Position (`finwire_policy_rate_rank`), BIS real effective exchange rate of the zloty. `history` trims the rank history.
- `GET /v1/world/house-prices` - dataset `world-house-prices`: BIS residential property prices by country (real and nominal annual change, place of Poland), real price index of Poland (2010 = 100), OECD price-to-income and price-to-rent ratios of Poland and the OECD average (2015 = 100).
- `GET /v1/world/credit-cycle` - dataset `world-credit-cycle`: BIS credit-to-GDP gap, ratio and trend of Poland and the debt service ratio of the private non-financial sector, quarterly.
- `GET /v1/world/housecast` - dataset `housecast`: Finwire Housecast (`finwire_housing_valuation_gap`), housing valuation gap of Poland and panel countries, model forecast of real house prices 4 and 8 quarters ahead with 80% interval and rolling backtest on the panel and on Poland; horizons below the accuracy gate have no numbers.
- `GET /v1/oecd/comparison` - dataset `oecd-comparison`: Poland compared with OECD countries (OECD, CC BY 4.0). Pension replacement rates from Pensions at a Glance (net and gross, men and women, average wage, full career from age 22, mandatory schemes) with the rank of Poland and the index finwire Polish Pension vs OECD (`finwire_oecd_pension_gap`, Poland minus the OECD average, percentage points). Tax wedge from Taxing Wages for 6 household profiles (`profile`, default `single_100`) in every OECD country with an EU membership flag, history of Poland and the OECD average since 2000, and the index finwire Polish Tax Wedge vs OECD (`finwire_oecd_tax_wedge_gap`). `topic` = `pension` or `tax-wedge` (default both).
- `GET /v1/tourism` and `GET /v1/tourism/municipalities?q=` - dataset `tourism`: finwire Tourism Pressure (`finwire_tourism_pressure`), bed places in tourist accommodation on 31 July per 1000 residents for Poland and every municipality with its rank; nights spent, tourists and nights of foreign tourists per year for Poland, provinces and counties; nights and bed occupancy per month for Poland and provinces (GUS BDL P2017, P3186, P2882).
- `GET /v1/pension-systems` - dataset `pension-systems`: average ZUS old-age pension vs average KRUS pension and disability benefit of farmers (GUS BDL P2860, P2503), yearly since 1999 for Poland and 16 provinces, latest year-to-date period with the previous year.
- `GET /v1/bank-penalties` (optional `bank`, bank page slug) - dataset `bank-penalties`: UOKiK and KNF fines of Polish banks described on finwire.pl from the last 5 years, count and sum per bank (`finwire_bank_penalty_count`, group companies counted separately) with monthly history; with `bank` the fines of that bank with the link to the UOKiK press release or the KNF list.
- `GET /v1/forecasts/poland` - dataset `poland-forecasts`: every edition (vintage) of forecasts for Poland from the European Commission (AMECO, since spring 2011), OECD Economic Outlook (since No 114), NBP projections and Finwire Nowcast annual CPI: real GDP growth, inflation, unemployment, deficit and debt, revisions and finwire Forecast Accuracy (`finwire_forecast_accuracy`).
- `GET /v1/new-companies` (optional `months`) - dataset `new-companies`: new commercial companies registered in KRS per month by legal form (KRS API daily bulletin and current extracts) and new CEIDG sole proprietorship applications, finwire New Companies Pulse (`finwire_new_companies_pulse`, year-on-year change).
- MCP server 1.28.0: new tools `get_deposit_bank_average`, `get_deposit_forecast`, `get_bank_penalties`, `get_household_savings`, `get_poland_forecasts`, `get_world_comparison`, `get_oecd_comparison`, `get_new_companies`, `get_tourism_pressure` and `get_pension_systems`; their datasets in `search_datasets` and `get_dataset`.
- `GET /v1/us-economy` (optional `months`) - dataset `us-economy`: US CPI inflation (all items and core, y/y from the index not seasonally adjusted, m/m seasonally adjusted, as in BLS releases) with Polish CPI (GUS) since 2011; BLS jobs report (nonfarm payrolls change, unemployment rate, average hourly earnings, preliminary flag) with finwire US Real Wages (`finwire_us_real_wage_growth`, wage growth y/y minus CPI y/y, pp); US Treasury par yield curve now and a year earlier, 10Y-2Y and 10Y-3M spreads, inverted days in the last 365 days, weekly history since 2010; US public debt (Debt to the Penny) with finwire US Debt Counter (`finwire_us_debt_per_second`, USD and PLN per second at the NBP mid rate). A block is null when its source has no data yet.
- MCP server 1.29.0: new tool `get_us_economy` (topics `inflation`, `labor`, `yields`, `debt`); dataset `us-economy` in `search_datasets` and `get_dataset`.

### Changed

- `GET /v1/pension-forecast`: the OECD benchmark comes from the OECD Pensions at a Glance dataset loaded by finwire.pl instead of a fixed edition; `benchmarks[].id` of the OECD point is `oecd_pag` (was `oecd_pag_2025`) and the label names the year of system parameters.

## 2026-11-18

### Changed

- MCP server: `get_broker_fees` no longer returns broker promotions (text and `data.brokers[].promos`); `/v1/reference/brokers` unchanged. Tool results label the finwire.pl link "Full table and chart"; server instructions ask for the source page link once per answer instead of with every value.

## 2026-11-16

### Added

- `GET /v1/legal-changes/president-desk` - dataset `bills-president-desk`: all acts passed by parliament and presented to the President without a decision, with the day of presentation, the deadline (21 days, art. 122 ust. 2 of the Constitution; 7 days for the budget act, art. 224 ust. 1), days left and a personal finance flag; decisions of the last 30 days (signature, veto, referral to the Constitutional Tribunal) with the announcement of the Chancellery of the President when known. `finance=true` keeps only acts on personal finance topics.
- MCP server 1.27.0: new tool `get_bills_awaiting_president`; `bills-president-desk` in `search_datasets` and `get_dataset`.
- `GET /v1/bonds/next-rate`: new field `wait` - Ministry of Finance offer for the current month (`offers`: type, code, first-period rate, margin) and for the next month once announced (`nextOffers`, otherwise null), Finwire savings account index and deposit index (`savingsAccountIndex`, `depositIndex`), RPP decisions in the next 3 months with Finwire Nowcast probabilities for the nearest one (`rppDecisions`). New field `inputs.cpiPath`: Finwire Nowcast CPI path 2 and 3 readings ahead (published only for horizons more accurate than the naive benchmark in the backtest); periods based on it have `basis` `nowcast_path`.
- MCP server 1.26.0: `get_bond_next_rate` returns the current and next offer, savings account and deposit indices and the CPI path.

## 2026-11-15

### Added

- `GET /v1/macro/nowcast`: new field `track` per indicator - live track record of Finwire Nowcast, newest first: every forecast published before the reading (`status` `settled` = frozen 3 working days before publication and scored, `expired` = not frozen in time, shown but not scored) with the first official reading (`actual`: GUS flash estimate for CPI, NBP for core inflation, RPP decision), `error`, the naive benchmark and `naiveError`, `inInterval` and, for CPI, `fullRelease` (reading from the full GUS release). No backtest rows.
- `GET /v1/statutory-interest` - dataset `statutory-interest`: Polish interest rates set by law and computed from NBP rates: statutory and late payment interest (Civil Code art. 359 and 481), maximum interest, interest on tax arrears with the reduced rate (Tax Ordinance art. 56 and 56a), late payment interest in commercial transactions (Late Payments Act art. 4 and 11b). Each rate has `validFrom` and `next` (`rate`, `from`, `certain`): announced after an RPP decision, or the commercial rate for the next half-year, settled or a finwire.pl estimate.
- `GET /v1/legal-limits/local-tax/next-year` - dataset `local-tax-next-year`: upper limits of the local property tax for the next tax year from the formula in art. 20 of the local taxes act (this year limit x GUS CPI index for the first half-year, rounded up to full grosz): estimate from the monthly CPI readings of the half-year with 80% interval, final figure after the GUS notice in Monitor Polski, official values after the Minister of Finance announcement; all 9 categories of art. 5 ust. 1, estimate path and accuracy on past years. Index finwire Residential Property Tax Cap (`finwire_property_tax_cap`).
- `GET /v1/pension-earning-limits` - dataset `pension-earning-limits`: income thresholds for working pensioners in Poland (art. 104 of the act on pensions from FUS): 70% (benefit reduced by the excess, up to the maximum reduction) and 130% (benefit suspended) of the average wage for the quarter, from the announcements of the President of ZUS in Monitor Polski with the date they apply from, history since 2016; before the ZUS announcement a finwire estimate from the GUS announcement with the statutory formula and its match with every earlier ZUS announcement; maximum reductions and annual thresholds. `quarters` trims the history.
- `GET /v1/bonds/next-rate` (optional `series`, e.g. `EDO1235`) - dataset `bond-next-rate`: Finwire Bondcast, interest rate of Polish retail savings bonds in the next interest period from the rules in the Ministry of Finance issue letters: COI, EDO, ROS, ROD from the 2nd year = margin + GUS CPI y/y for month M-2 (zero if negative), ROR and DOR = NBP reference rate on the 10th working day before the month + margin. Each period has `state` (`announced`, `known`, `estimate` with an 80% interval or RPP scenarios, `unknown` with `knownFrom`) and `basis`. Index `finwire_bond_next_rate` (2nd year of EDO bought 12 months before next month) with `indexHistory`, `upcoming` periods by type and month, `inputs`, `mfReaction` (how the Ministry of Finance changed first-period rates after RPP decisions), `series`; with `series`, `seriesDetail` with all periods. Unknown series: 404.
- MCP server 1.25.0: new tool `get_bond_next_rate` (by `series` or by `type` and `purchase_month`); `bond-next-rate` in `search_datasets` and `get_dataset`.
- MCP server 1.24.0: new tools `get_statutory_interest`, `get_property_tax_next_year` and `get_pension_earning_limits`; `get_nowcast` returns the Finwire Nowcast track record; new datasets in `search_datasets` and `get_dataset`.

## 2026-11-14

### Changed

- `GET /v1/housing/supply` and `GET /v1/housing/supply/{city}`: new fields `populationDensityPerKm2` (population per km2, GUS BDL P2425) and `medianAge` (median age of the population, GUS BDL P3814), each with `year` and `value`, stock as of 31 December, for Poland, 16 voivodeships and 17 cities.

## 2026-11-13

### Added

- `GET /v1/developer-parking-prices` - dataset `developer-parking-prices`: asking prices of parking spaces from the daily developer price lists on dane.gov.pl: weekly median, quartiles and counts of single spaces for Poland and cities above the publication threshold, underground or garage-hall vs outdoor vs garage, storage rooms and bike boxes, square metres of a new flat in the same city one space costs, change vs 4 weeks earlier, weekly trend, and the finwire index finwire Parking Space Price Index (`finwire_dev_parking_price`). `city` selects a city and its trend, `weeks` trims the trend.
- MCP server 1.23.0: new tool `get_parking_prices`; `developer-parking-prices` in `search_datasets` and `get_dataset`.

## 2026-11-12

### Added

- `GET /v1/pit/national` - dataset `pit-national`: PIT settlement in the whole of Poland for every tax year since 2019 from the yearly Ministry of Finance information on the personal income tax settlement and on the lump-sum tax on recorded revenue: taxpayers on the tax scale and returns by form (PIT-36, PIT-36L, PIT-37, PIT-38, PIT-39, PIT-28), taxpayers in the first and second bracket with the threshold and the second bracket share in income and tax due, reliefs deducted from income with taxpayers, amount and average, child relief, overpayments, flat tax, capital gains and crypto, property sale, and the finwire index finwire Top PIT Bracket Multiplier (`finwire_pit_top_bracket_multiplier`). Query `years` limits the yearly list.
- MCP server 1.22.0: new tool `get_pit_settlement_stats`; `pit-national` in `search_datasets` and `get_dataset`.
- `GET /v1/rkm-price-limits` - dataset `rkm-price-limits`: price limits per m2 in the Polish family housing loan (rodzinny kredyt mieszkaniowy, mortgage without down payment with a BGK guarantee) from the quarterly lists of Bank Gospodarstwa Krajowego since Q1 2023: 52 locations (voivodeship city, neighbouring municipalities, other municipalities), primary market (first buyer from the developer) and secondary market or cooperative right, change against the previous quarter and a year earlier, statutory coefficients, and the finwire index Mieszkania w limicie RKM finwire (`finwire_rkm_offer_fit`, share of developer price-list flats in voivodeship cities within the primary-market limit). `location` filters by city, voivodeship or key, `quarters` trims the history. Attribution to BGK required (no reuse terms stated, not CC BY).
- MCP: new tool `get_rkm_price_limits` (optional check of a price per m2 against the limit); `rkm-price-limits` in `search_datasets` and `get_dataset`.
- `GET /v1/family-benefits` - dataset `family-benefits`: monthly ZUS statistics of the 800+ child benefit and the three Aktywny Rodzic variants (payments, amounts, Poland and voivodeships; optional `gmina` for one municipality with payments per 1000 residents) + index `finwire_child_benefits_payout`.
- MCP: new tool `get_family_benefits`; `family-benefits` in `search_datasets` and `get_dataset`.

## 2026-11-11

### Changed

- `GET /v1/retail-bond-premium`: new month fields `retailBondsSalesMln` (retail savings bonds sold in the month, Ministry of Finance) and `retailBondsNewCashMln` (sold for cash, excluding exchange of maturing bonds). `salesResponse` correlations now use sales for cash instead of the monthly change of retail bond debt; `retailBondsChangeMln` stays.
- MCP server 1.21.1: `get_retail_bond_premium` reports sales for cash in the monthly history and the sales response test.

### Added

- `GET /v1/savings-bond-sales` - dataset `savings-bond-sales`: retail savings bonds of the State Treasury sold in Poland per month since January 2015 from the Ministry of Finance statistics (gov.pl): total in PLN million with month-on-month and year-on-year change, series shares and amounts (OTS, ROR, DOR, TOS, COI, EDO, ROS, ROD), exchange of maturing bonds and new money, IKE/IKZE purchases, sales channels, buyer age, sum since January with rank among years, yearly totals and the finwire index finwire Savings Bond Counter (`finwire_savings_bond_sales`, 12-month sum in PLN billion). Attribution to the Ministry of Finance required.
- MCP server 1.21.0: new tool `get_savings_bond_sales`; `savings-bond-sales` in `search_datasets` and `get_dataset`.
- `GET /v1/europe/fuel-prices` - dataset `eu-fuel-prices`: prices of Euro-super 95 petrol, diesel, LPG and heating oil at filling stations in the 27 EU countries with EU and euro area weighted averages from the European Commission Weekly Oil Bulletin (weekly since 2005), in EUR and PLN per litre (NBP EUR mid rate), without taxes and tax share, weekly change, a year earlier, rank from the cheapest, and the finwire index finwire Poland-EU Fuel Price Gap (`finwire_eu_fuel_price_gap`).
- MCP server 1.20.0: new tool `get_eu_fuel_prices`; `eu-fuel-prices` in `search_datasets` and `get_dataset`.
- `GET /v1/europe/inflation` - dataset `eu-inflation`: Eurostat HICP inflation (annual rate) in the 27 EU countries, the EU and the euro area, monthly since 2000: latest ranking with core, food, energy, services and industrial goods, Poland, history with a comparison country, price growth since the same month of a chosen year (`since`), the finwire index finwire Poland-EU Inflation Gap (`finwire_eu_inflation_gap`, Polish HICP minus EU HICP in percentage points) and the euro area flash estimate; `country` adds that country's component history.
- MCP server 1.20.0: new tool `get_eu_inflation`; `eu-inflation` in `search_datasets` and `get_dataset`.
- `GET /v1/europe/unemployment` - dataset `eu-unemployment`: Eurostat monthly unemployment rate (une_rt_m, seasonally adjusted, ILO definition) since January 2010 for the 27 EU countries, the EU and the euro area (EA21): total and under 25, rank from the lowest rate, changes in percentage points, rank of Poland each month, history of Poland, the EU, the euro area and a comparison country, and the finwire index finwire Youth Unemployment Multiplier (`finwire_eu_youth_unemployment_ratio`).
- MCP server 1.20.0: new tool `get_eu_unemployment`; `eu-unemployment` in `search_datasets` and `get_dataset`.
- `GET /v1/europe/net-earnings` - dataset `eu-net-earnings`: annual net earnings in EU countries by household type from Eurostat (earn_nt_net) since 2010, in EUR and PPS, with gross pay, income tax, employee social contributions and family allowances, hourly labour cost (lc_lci_lev), the tax wedge of a low-wage single earner (earn_nt_taxwedge) and the finwire index finwire Polish Wage vs EU Average (`finwire_eu_net_wage_gap`). Optional `salary` (monthly net PLN) compares the amount with the average in every EU country.
- MCP server 1.20.0: new tool `get_eu_earnings`; `eu-net-earnings` in `search_datasets` and `get_dataset`.
- `GET /v1/europe/gdp-per-capita` - dataset `eu-gdp-per-capita`: GDP per capita of the 27 EU countries from Eurostat (nama_10_pc, prc_ppp_ind_1, namq_10_gdp): ranking in purchasing power standards (EU27 = 100), PPS and EUR per inhabitant, real growth per capita (last year, 5- and 10-year averages), actual individual consumption and price level, latest quarter of real GDP growth, history since 1995 of Poland, the EU and one country, and the finwire index finwire EU Catch-Up Counter (`finwire_eu_convergence_years`): years until Poland reaches the EU average at the 10-year pace.
- MCP server 1.20.0: new tool `get_eu_gdp`; `eu-gdp-per-capita` in `search_datasets` and `get_dataset`.
- `GET /v1/europe/public-debt` - dataset `eu-public-debt`: general government gross debt, deficit and interest as % of GDP in the 27 EU countries, the EU and the euro area from Eurostat (gov_10dd_edpt1 annual since 2000, gov_10q_ggdebt quarterly since 2010): latest quarter and year with ranks, countries above the 3% deficit and 60% debt reference values in the data, annual history of Poland, the EU and a comparison country (`compare`, default `DE`) and the finwire index finwire Poland Debt vs 60% of GDP (`finwire_eu_debt_threshold_gap`).
- MCP server 1.20.0: new tool `get_eu_public_debt`; `eu-public-debt` in `search_datasets` and `get_dataset`.
- `GET /v1/europe/living-conditions` - dataset `eu-living-conditions`: Eurostat EU-SILC survey (yearly since 2005) for the 27 EU countries, the EU and the euro area: share of people living in their own home without a mortgage, with a mortgage or housing loan, in market rent and in reduced rent or free (ilc_lvho02), people who cannot face an unexpected expense from own resources (ilc_mdes04), median and mean equivalised disposable income in EUR, PPS and national currency (ilc_di03), ranks, history of Poland, the EU and a comparison country (`compare`, default `DE`), and the finwire indices finwire Homeowners with a Mortgage (`finwire_eu_mortgaged_owners`) and finwire Polish Household Income vs EU (`finwire_eu_household_income_gap`).
- MCP server 1.21.0: new tool `get_eu_living_conditions`; `eu-living-conditions` in `search_datasets` and `get_dataset`.

## 2026-11-10

### Added

- `GET /v1/coal-waste-prices` - dataset `coal-waste-prices`: annual average price of a tonne of hard coal (`finwire_coal_price_pl`) and fee for sorted waste collection per person (`finwire_waste_fee_pl`), Poland and 16 provinces, from GUS BDL.
- MCP server 1.18.0: new tool `get_coal_waste_prices`; `coal-waste-prices` in `search_datasets` and `get_dataset`.
- `GET /v1/car-insurance` - dataset `car-insurance`: car insurance market from the quarterly KNF bulletin "Rynek ubezpieczeń" (part D, tables D.2a and D.2c) since Q1 2017: average gross written premium per policy for OC (motor third-party liability, class 10) and autocasco (class 3) over 4 quarters and in the quarter, policies written and in force, claims paid per 100 PLN of premium, claims paid per settled claim, 18 non-life insurance classes and the finwire index finwire Average Motor TPL Premium (`finwire_oc_avg_premium`).
- MCP server 1.19.0: new tool `get_car_insurance_market`; `car-insurance` in `search_datasets` and `get_dataset`.
- `GET /v1/consumer-bankruptcies` - dataset `consumer-bankruptcies`: monthly number of people declared bankrupt as consumers in Poland since January 2015, compiled by COIG from court announcements (KRZ, MSiG): month, year to date, 12-month sum, change year on year, rank of the month in the series and the finwire index finwire Consumer Bankruptcy Counter (`finwire_consumer_bankruptcies`). Attribution to COIG required.
- MCP server 1.19.0: new tool `get_consumer_bankruptcies`; `consumer-bankruptcies` in `search_datasets` and `get_dataset`.

### Changed

- MCP server 1.17.0: server instructions are shorter than 2048 characters. Each tool description now starts with when to use the tool. Tool names, arguments and results did not change.

## 2026-11-08

### Added

- `GET /v1/pension-forecast` - dataset `pension-forecast`: Pension forecast finwire (`finwire_pension_forecast`), model of the first gross ZUS pension by birth year 1966-2006, sex and retirement age and wage level (minimum wage, median, average, twice the average): replacement rate vs own last wage and vs the average wage, pension in today's money, P10/P50/P90 from simulations, fan by retirement year, effect of the shrinking workforce and longer life, OECD and European Commission benchmarks.
- MCP server 1.16.0: new tool `get_pension_forecast`; `pension-forecast` in `search_datasets` and `get_dataset`.

## 2026-11-07

### Added

- `GET /v1/daily-price-index` - dataset `daily-price-index`: Daily price index finwire (`finwire_daily_price_index`, experimental), online shelf prices of a fixed basket of food, drinks, household and personal care products in Frisco.pl, Rossmann.pl and zakupy.biedronka.pl; unit prices per kg, l or piece, Jevons within COICOP 2018 subclasses, GUS CPI weights, base month = 100. Daily series with categories, monthly readings with `changeMomPct`, `movers`, `gusFoodComparison` (food part vs GUS CPI food and non-alcoholic beverages, same completed month), `collection` (state before the first reading, `expectedFirstReading`) and `basket` (generic product names and pack sizes). No prices of single products or shops.
- MCP server 1.15.0: new tool `get_daily_price_index`; `daily-price-index` in `search_datasets` and `get_dataset`.

### Changed

- Plain HTTP requests are redirected to HTTPS (308); responses carry `Strict-Transport-Security`.
- MCP server 1.15.0: every tool parameter has a description.

## 2026-11-06

### Added

- `GET /v1/jst-budget/municipalities`, `/municipalities/{teryt}` and `/ranking` (`metric`, `family`, `period`) - dataset `jst-budget`: budgets of every municipality and city with county rights - executed spending per resident by category (Ministry of Finance Rb-28S) vs neighbours, similar municipalities and Poland, investment share, plan execution, debt per resident at quarter end (Rb-Z), EU funding per resident 2021-2027 and 2014-2020 with largest projects (projects located in one municipality; natural persons not named). Index `finwire_gmina_spending_per_capita`.
- `GET /v1/average-pole` - dataset `average-pole`: Average Pole (`finwire_average_pole`), a profile of the typical person in Poland from the latest readings - median age (Eurostat `demo_pjanind`), median gross wage with its net amount (GUS), median price per m2 of flats (GUS), average new mortgage (BIK), model monthly payment (annuity at the average rate on new housing loans), average ZUS pension, spending per person (GUS household budgets), passenger cars by age class (Eurostat `road_eqs_carage`) and the most registered car brand over 12 months. Each trait has `measure` (`median`, `mean`, `model`, `distribution`, `mode`), `period` and `source`.
- MCP server 1.14.0: new tools `get_municipal_budget` (one municipality by name or TERYT, national figures or a ranking) and `get_average_pole`; `jst-budget` and `average-pole` in `search_datasets` and `get_dataset`.
- `GET /v1/ev-charging/networks` and `/networks/{slug}`: field `pointsWithPowerFromMaps` (`openStreetMap`, `openChargeMap`) - count of points whose power class finwire.pl completes from OpenStreetMap (ODbL) or Open Charge Map (CC BY 4.0) because the operator did not report power to EIPA (mostly Tesla Superchargers). Aggregate only; `pointsByPowerClass`, `hpcPoints` and other aggregates include these points and `attribution` then names both sources. New power class key `dc_unknown` (direct current, power not reported). `GET /v1/ev-charging/chargers` and `/chargers/{id}` keep power and class from EIPA only.
- `GET /v1/ev-charging/growth` (optional `network` or `city`) - dataset `ev-charging-growth`: growth of public EV charging - EIPA month ends since December 2019 (locations, stations, points, CNG/LNG) with monthly change, year on year and records; daily snapshots since the start of measurement of sites and points by power class, province and network, or for one network or city. Index `finwire_ev_infrastructure_growth` (charging points year on year, monthly).
- MCP server 1.13.0: `get_ev_charging` adds growth year on year (`finwire_ev_infrastructure_growth`), growth records and daily growth by power class; `ev-charging-growth` in `search_datasets` and `get_dataset`.
- `GET /v1/ev-charging`: new field `powerClasses` - charging sites on the EIPA map by maximum power class (EU AFIR, Regulation (EU) 2023/1804: up to 22 kW, 23-49, 50-149, 150-349, 350+ kW) and connector family (CCS, Type 2, CHAdeMO), DC, fast (>= 50 kW) and ultra-fast (>= 150 kW) sites, top counties by ultra-fast sites, top networks by fast sites. Aggregates only.
- `GET /v1/electric-vehicles`: field `tesla` - Tesla in first registrations of passenger cars (Ministry of Digital Affairs brand files, new and used imports): monthly counts and share of all passenger cars, brand rank, last 12 months, provinces, years with `newBevMaxSharePct` (Tesla registrations / brand-new BEV from Eurostat, an upper bound of Tesla's share of new electric cars). Months without a consistent brand file are `null` and listed in `gapPeriods`.
- EV charging from the UDT register EIPA read with an end-user data account (attribution "Źródło: Ewidencja Infrastruktury Paliw Alternatywnych (UDT)"):
  - `GET /v1/ev-charging/chargers` (`city` or `lat`+`lon` with `radiusKm`; `minKw`, `free`, `available`, `network`, `connector`, `limit`) and `GET /v1/ev-charging/chargers/{id}` - dataset `ev-chargers`: sites with AFIR power class, maximum kW, points, points free now (status younger than 2 hours), lowest ad hoc price per kWh; one site with stations, points, connectors, prices and status age. No operator contact details.
  - `GET /v1/ev-charging/prices` - dataset `ev-charging-prices`: ad hoc price per kWh by power class, AC vs DC, networks and cities (medians with point counts), recent price changes. Index `finwire_ev_charging_price_index`.
  - `GET /v1/ev-charging/networks` and `GET /v1/ev-charging/networks/{slug}` - dataset `ev-charging-networks`: networks with stations, points, median prices, reliability, reach and a weighted ranking; one network price list and price changes. Index `finwire_ev_charger_reliability`.
  - `GET /v1/ev-charging/occupancy` - dataset `ev-charging-occupancy`: status now, weekday x hour heatmap, busiest sites and cities. Index `finwire_ev_charger_occupancy` (published after 14 days of readings).
  - `GET /v1/ev-charging/coverage` (optional `counties=all`) - dataset `ev-charging-coverage`: nearest site from 150 kW per county. Index `finwire_ev_fast_coverage`.
  - `GET /v1/ev-charging/gas` - dataset `alt-fuel-stations`: CNG, LNG and hydrogen stations with prices.
- MCP server 1.12.0: tools `find_ev_chargers` and `get_ev_charging_prices`; `get_ev_charging` summarises power classes with median prices, counties with the most ultra-fast sites and the largest networks, with a link to the charging map [finwire.pl/mapa-ladowarek](https://finwire.pl/mapa-ladowarek); `get_electric_vehicles` reports Tesla.

### Changed

- Passenger-car brands (`/v1/vehicle-registrations`): "TESLA MOTORS" is counted as "TESLA".
- `GET /v1/ev-charging/occupancy`: occupancy is measured from the last known status of points whose network sent any status change in the last 24 hours (a point occupied with no change for more than 7 days counts as no reading); new fields `method`, `measuredNow`, `weekly`, `byNetwork`, `index.previous`; `byCity` adds `averagePointsMeasured`. `finwire_ev_charger_occupancy` is now the value of the last full week (Monday to Sunday) instead of a rolling 7 days (method version 2). `now` keeps the 2-hour "free now" rule of the map.

## 2026-11-05

### Added

- `GET /v1/credit-judgments` (optional `category`, `limit`) - rulings of Polish common courts in consumer credit disputes from the Court Rulings Portal of the Ministry of Justice (via SAOS, ICM UW), classified by finwire.pl into CHF mortgages, other currencies, free credit sanction, early repayment refunds, WIBOR and unit-linked policies: counts by publication month, share ruled for the borrower at least in part, instance I vs II, median time from claim to judgment, newest rulings with case number, court, outcome and a link to the full text. Dataset `credit-judgments`. Index `finwire_borrower_win_share`.
- Heating season, `GET /v1/heating-season` (optional `city`, `history`) and `GET /v1/heating-season/seasons` (optional `city`) - dataset `heating-season`: heating degree days since 1 July from IMGW-PIB synoptic stations (Eurostat method, 18/15 C) vs the 20-season norm for Poland and 17 cities, finwire indices `finwire_heating_season_index` (cold index, 100 = norm) and `finwire_heating_season_cost` (season heating cost of a 100 m2 house on gas with an 80% interval, published only when the backtest gate passes), cost scenarios (gas, heat pump, coal, district heating), monthly means vs norm, season totals and records since 1966/67, inland gas consumption (Eurostat). Aggregates only; mandatory IMGW-PIB attribution in `attribution`.
- `GET /v1/vehicle-registrations` (optional `months`, `period`, `province`) - first registrations of vehicles in Poland from the Ministry of Digital Affairs files with CEPiK data (dane.gov.pl datasets 440 and 487, yearly brand datasets): passenger cars and all vehicles monthly since January 2014, 17 vehicle types, provinces per 1000 residents, months held back by the consistency check (`quarantine`), passenger-car brands of the month and of 12 months with the share of brands from China (from January 2023). Dataset `vehicle-registrations`; attribution "Ministerstwo Cyfryzacji". Indices `finwire_car_registrations_pulse`, `finwire_chinese_brands_share`. MCP tool `get_vehicle_registrations`.
- `GET /v1/electric-vehicles` (optional `counties=all`) - BEV and PHEV passenger cars: fleet and new cars by year (Eurostat road_eqs_carpda, road_eqr_carpda), fuel mix of new cars, provinces and counties per 1000 passenger cars (GUS BDL, `countySource` says whether available), correlation of charging sites and EV adoption across counties. Dataset `electric-vehicles`. Index `finwire_ev_share_new_cars`. MCP tool `get_electric_vehicles`.
- `GET /v1/ev-charging` (optional `months`) - public EV charging from the UDT register EIPA: locations, stations and points today and at month ends since December 2019, sites and fast sites (>= 50 kW) by province and county. Dataset `ev-charging`. Index `finwire_ev_charging_coverage`. MCP tool `get_ev_charging`.
- MCP server 1.10.0: tools `get_credit_judgments`, `get_heating_season`, `get_vehicle_registrations`, `get_electric_vehicles`, `get_ev_charging`. New datasets in `search_datasets` and `get_dataset`.

### Changed

- Discovery manifest moved to `GET /.well-known/ard.json` (Agentic Resource Discovery) with `displayName`, `description`, `representativeQueries` and `capabilities` (tool names); `/.well-known/ai-catalog.json` returns the same manifest.
- MCP server 1.9.1: website of the server is now [finwire.pl/mcp](https://finwire.pl/mcp) (English: [finwire.pl/en/mcp](https://finwire.pl/en/mcp)) with how to connect, a coverage table and example questions; tools unchanged.

### Added

- Business in Poland, `GET /v1/business-poland/*` - calculations and verified legal facts for someone starting or running a business in Poland, also from abroad. Dataset `business-poland`; finwire.pl calculations from the PIT, CIT and social security acts (CC BY 4.0), facts with act, article, link to the official text (ELI) and verification date. Informational, not tax or legal advice.
  - `net-income` (`form` uop, zlecenie, dzielo, b2b; `gross`; optional `costs`, `tax`, `lumpSumRate`, `zus`, `ppk`, `student`, `year`) - monthly take-home pay with ZUS, health contribution, PIT and the cost to the payer.
  - `compare-forms` (`revenue`; optional `costs`, `lumpSumRate`, `zus`, `dividendTax`, `year`) - sole proprietorship (tax scale, flat tax, ryczałt) vs sp. z o.o. with one or many shareholders: yearly ZUS, health, PIT, CIT (small taxpayer test at the NBP EUR rate of the first working day of October of the previous year), dividend tax and net to the owner.
  - `zus-schemes` - ZUS of a sole proprietor: start relief, preferential, full.
  - `forms` (`status`) - every business form with available yes/no for the owner status (EU/EEA, Swiss, non-EU with a listed permit, other non-EU, foreign company), reason and legal basis.
  - `treaty` (optional `country`) - withholding tax on dividends, interest and royalties: statutory rate, tax-treaty rate, MLI, EU parent-subsidiary exemption; without `country`: covered countries and the NBP ranking of direct investors.
  - `compliance` (`form`; optional `vat`, `employees`, `year`) - yearly calendar of tax, ZUS, VAT and reporting deadlines computed from statutory rules with the working-day shift.
  - `plan` (`status`, `revenue`; optional `country`, `costs`, `employees`, `vat`, `lumpSumRate`) - forms available to the owner, taxes and net per form with the treaty dividend rate of the owner country, setup steps, residence facts and the calendar.
  - `net-income`, `compare-forms`, `zus-schemes` and `plan` return `basis`: whether the PIT scale comes from a bill that is not law yet, and for each driver (minimum wage, forecast average wage, average enterprise wage) whether it is official, a finwire estimate from `finwire_next_year_limits` with 80% interval and stage, or taken from the previous year until announced.
  - `guide` (optional `topic`, `q`), `topics`, `glossary` - verified facts by topic (selling into Poland and VAT, residence, PESEL, documents, forms, setup, PKD and regulated activities, withholding tax, treaties, tax residence, health and A1, property for foreigners, contracts, labour law, hiring foreigners, deadlines, accounting, incentives, closing) and a Polish-English glossary. All accept `lang` (`en`, `pl`).
- MCP server 1.9.0: tools `plan_business_entry`, `get_business_forms`, `calc_net_income`, `compare_business_forms`, `calc_employer_cost`, `calc_zus_contributions`, `get_tax_treaty`, `get_compliance_calendar`, `get_business_guide`, `get_business_glossary`; prompt `doing_business_in_poland`.

## 2026-11-04

### Added

- `GET /v1/housing/carry` - housing carry by city: net rental yield of a typical two-room flat minus the variable mortgage rate, in percentage points, monthly. Index `finwire_housing_carry`. MCP tool `get_housing_carry`.
- `GET /v1/credit-market/rate-risk` (optional `days`) - chance that a variable-rate mortgage payment rises by more than 5% in 12 months, payment range with 80% interval in 3, 6 and 12 months, backtest since 2008; premium of a 5-year fixed rate over the expected variable rate, daily and monthly (ECB MIR). Indices `finwire_rate_risk_gauge`, `finwire_fixed_rate_premium`. MCP tool `get_rate_risk`.
- `GET /v1/retail-bond-premium` (optional `months`) - retail savings bonds vs best bank deposits and savings accounts after tax, per series, monthly. Index `finwire_retail_bond_premium`. MCP tool `get_retail_bond_premium`.
- `GET /v1/fixed-cost-burden` (optional `region`, `months`) - share of household net income taken by mortgage payment, admin fee, utilities and TV licence, Poland and 16 provinces, monthly. Index `finwire_fixed_cost_burden`. MCP tool `get_fixed_cost_burden`.
- `GET /v1/legal-limits/next-year` (optional `path=false`) - next-year pension indexation, minimum wage, IKE/IKZE limits, ZUS bases and caps computed from the statutory formulas before the act, with 80% interval, stage (estimate, government proposal, announced, in force) and backtest. Index `finwire_next_year_limits`. MCP tool `get_next_year_limits`.
- `GET /v1/housing/balance` (optional `city`) - new residents per new dwelling (index `finwire_housing_pressure`), completions forecast from building permits with 80% interval and accuracy per horizon (index `finwire_housing_pipeline`), rent forecast status (index `finwire_rent_forecast`, published after passing the accuracy threshold). MCP tool `get_housing_balance`.
- `GET /v1/macro/lead-forecasts` (optional `index`: `cost-pressure`, `npl`) - core inflation in 6 and 12 months (index `finwire_cost_pressure`) and impaired housing and consumer loans in 2 and 4 quarters (index `finwire_npl_forecast`), 80% intervals and backtest; a horizon below the accuracy threshold is returned without the forecast. MCP tool `get_lead_forecasts`.
- `GET /v1/local-tax-squeeze` and `GET /v1/local-tax-squeeze/municipalities` (optional `voivodeship`) - reliance of municipal budgets on property tax (planned property tax vs PIT share, Rb-27S), country, provinces, cities with county rights, municipalities in the squeeze, Ministry of Finance upper rate. Index `finwire_local_tax_squeeze`. MCP: `get_regional_data` topic `local-tax`.
- `GET /v1/housing/location-premium` and `GET /v1/housing/location-premium/{city}` - district price from notarial deeds vs price explained by neighbourhood quality, premium per district, fit and leave-one-out check. Index `finwire_location_premium`. MCP: `get_housing_prices` view `location-premium`.
- MCP server 1.8.0: tools `get_housing_carry`, `get_rate_risk`, `get_retail_bond_premium`, `get_fixed_cost_burden`, `get_next_year_limits`, `get_housing_balance`, `get_lead_forecasts`; `get_regional_data` topic `local-tax`; `get_housing_prices` view `location-premium`. New datasets in `search_datasets` and `get_dataset`.
- `GET /v1/pit/summary`, `GET /v1/pit/municipalities` and `GET /v1/pit/municipalities/{teryt}` (optional `year`) - PIT returns by municipality from the yearly Ministry of Finance release on dane.gov.pl (dataset 3497): PIT due, taxpayers and revenue by type of return, PIT due per resident with GUS population, rank of all municipalities, provinces, revenue per PIT-37 taxpayer and PIT-38 returns per 1000 residents, all tax years since 2022. Dataset `pit-returns`; attribution "Ministerstwo Finansów". Index `finwire_pit_per_capita` (national PIT due per resident, yearly).
- MCP: `get_regional_data` accepts `topic: "pit"` (national summary, or one municipality year by year with `name`).
- `GET /v1/bfg-guarantee` and `GET /v1/bfg-guarantee/search?q=` - banks and credit unions covered by the BFG deposit guarantee: counts of commercial banks, cooperative banks, credit unions and entities in bankruptcy for every change of the list since 2019, latest additions, removals, moves to bankruptcy and renames, EUR limit with its PLN equivalent at the latest NBP rate, lookup by name or website. Dataset `bfg-guarantee`; attribution "BFG, lista podmiotów objętych gwarancjami". Index `finwire_bfg_guarantee_monitor`.
- MCP tool `check_bfg_guarantee`.
- `GET /v1/tax-rulings` (optional `topic`, `limit`) - individual tax rulings of KIS, changes of rulings and municipal rulings from the EUREKA database of the Ministry of Finance by personal finance topic: weekly counts, most cited provisions in the last 52 weeks, newest rulings with signature, authority, dates, shortened thesis and a link to EUREKA. Dataset `tax-rulings`; attribution "Ministerstwo Finansów, EUREKA". Index `finwire_tax_rulings_pulse` (rulings on personal finance topics per full week).
- MCP: tool `get_tax_rulings`; dataset `tax-rulings` in `search_datasets` and `get_dataset`.
- `GET /v1/ppk` (optional `months`) - PPK (Employee Capital Plans) from the monthly PFR Portal PPK bulletin: net assets of target date funds, active accounts, participants, employers, participation rate, average management fee and number of institutions, monthly since October 2021. Dataset `ppk`; attribution "PFR Portal PPK". Index `finwire_ppk_avg_account` (net assets per active account, PLN). MCP tool `get_ppk_stats`.
- `GET /v1/business-registrations` (optional `months`) - applications filed in CEIDG (Ministry of Development and Technology, dane.gov.pl dataset 745): registrations, closures, suspensions, resumptions and changes of sole proprietorships, registrations minus closures, same month in earlier years, share of women, monthly since November 2019. Dataset `business-registrations`; attribution "MRiT". Index `finwire_new_business_ratio` (registrations per 100 closures, sum of 12 months). MCP tool `get_business_registrations`.
- `GET /v1/ike-ikze` - IKE and IKZE (individual retirement accounts) market from KNF half-yearly data: accounts, assets, opened accounts, contributions and withdrawals by institution type, women and men, age groups, since June 2020. Dataset `ike-ikze`; attribution "KNF". Index `finwire_ike_ikze_avg_balance` (assets per account, half-yearly). MCP tool `get_ike_ikze_stats`.
- MCP server 1.7.0: tools `get_business_registrations`, `check_bfg_guarantee`, `get_tax_rulings`, `get_ppk_stats`, `get_ike_ikze_stats`; `get_regional_data` topic `pit`. New datasets in `search_datasets` and `get_dataset`.

## 2026-11-03

### Added

- `GET /v1/investment-funds` - Polish investment funds market from IZFiA monthly data: assets, purchases, redemptions and net flows by fund group (equity, bond, mixed, money market, PPK), monthly since 2020. Dataset `investment-funds`; attribution "IZFiA". Index `finwire_fund_flows_index` (12-month net flows as % of assets a year earlier).
- `GET /v1/subsidies/clean-air` - Czyste Powietrze programme statistics from NFOŚiGW: applications, contracts and payouts (count and amount), payouts as % of contracted, heat source shares. Dataset `clean-air`; attribution "NFOŚiGW". Index `finwire_clean_air_payout_rate`.
- `GET /v1/public-debt` - State Treasury debt (monthly, domestic and foreign), public debt and EDP general government debt (quarterly, % of GDP), debt per person and the state budget execution estimate (revenue, expenditure, balance vs plan) from the Ministry of Finance. Dataset `public-debt`; attribution "Ministerstwo Finansów". Index `finwire_public_debt_per_capita`.
- `GET /v1/europe/energy-prices` and `GET /v1/europe/minimum-wages` - household electricity and gas prices in EU countries (EUR, PPS, national currency, with and without taxes, half-yearly) and statutory minimum wages (half-yearly) from Eurostat. Index `finwire_eu_power_price_gap` (price in Poland as % of the EU average in PPS).
- MCP server 1.6.0: tools `get_investment_funds`, `get_subsidy_stats`, `get_public_debt`; EU energy prices and minimum wages in `get_europe_data`. New datasets in `search_datasets` and `get_dataset`.

## 2026-11-02

### Added

- `GET /v1/prices/retail` (optional `product=<GUS position id>`) - average retail prices of 30 goods and services in Poland from GUS (food, energy, fuel, transport, services), monthly since 2018, with month and year changes, minutes of work at the average net wage and the finwire shopping basket. Dataset `retail-prices`; GUS data CC BY 4.0, attribution "GUS".
- `GET /v1/pensions` - average ZUS old-age pension gross and net, disability, survivor, bridging and social pensions, recipients, payouts, sickness and maternity allowances, pension to wage ratio and monthly history. Dataset `zus-benefits`; preliminary ZUS data, attribution "ZUS".
- `GET /v1/credit-market/demand` (optional `months`) - BIK housing loan demand index (value of inquiries y/y per working day), applicants, average requested amount, granted loans by product, next to NBP new mortgage lending and the NBP lending survey. Dataset `bik-credit-demand`; attribution "BIK" with a link to each press release.
- `GET /v1/knf-warnings` and `GET /v1/knf-warnings/search?q=` - KNF public warnings list (entities reported by KNF for suspected offences), verbatim KNF columns, statistics by legal basis and prosecutor, new entries per week. Dataset `knf-warnings`; attribution "KNF, lista ostrzeżeń publicznych".
- New indices in `/v1/finwire-index`: `finwire_shopping_basket_index` (cost of a 10-item basket of basic food from GUS prices, monthly), `finwire_pension_wage_ratio` (average ZUS pension as % of the average enterprise sector wage, monthly), `finwire_knf_warnings_monitor` (new entries on the KNF warnings list per full week, from 9 November 2026).
- MCP server 1.5.0: tools `get_retail_prices`, `get_pension_stats` and `check_knf_warnings`; `get_credit_market` accepts `topic: "demand"` (BIK). Datasets `retail-prices`, `zus-benefits`, `bik-credit-demand` and `knf-warnings` in `search_datasets` and `get_dataset`.

## 2026-11-01

### Added

- `GET /v1/housing/nbp/{city}` - average offer and transaction prices per sqm on the primary and secondary market in 16 voivodeship capitals and Gdynia, quarterly since Q3 2006 (secondary transactions since 2000 where NBP reports them), from the NBP residential property price database (BaRN), with `primaryMethodBreak` where NBP changed the method (Gdynia). Dataset `nbp-housing-prices`; public NBP data, attribution "NBP, Baza cen nieruchomości mieszkaniowych BaRN".
- `GET /v1/housing/nbp-gap` (optional `market=pierwotny|wtorny`) - offer vs transaction price gap by city and for the NBP 10-city average, quarterly since 2006. MCP: dataset `nbp-housing-prices` in `search_datasets` and `get_dataset`.
- `GET /v1/finwire-index` - registry of all indices computed by finwire.pl, each under a stable id `finwire_*` (also the CSV `series_id` and JSON-LD `identifier` on finwire.pl): latest and previous reading with periods, change and change kind (`pp`, `pct`, `abs`), method version, sources, `stale` flag (last valid reading shown when the source did not respond), `pageUrl`, `methodologyUrl` and a ready `citation`. Indices in preparation are listed with `status: "planned"` and no reading. CC BY 4.0, attribution finwire.pl.
- `GET /v1/finwire-index/{id}` (optional `limit=1-600`, default 120, and `from=YYYY-MM`) - one index with history. Old dataset ids (`credit-market-index`, `credit-stress`, `entry-threshold`, `borrowing-power`, `credit-cost`, `housing-affordability`, `real-deposit-rate`, `purchasing-power`, `nowcast`) are accepted as aliases; `requestedId` echoes the id used. Indices computed from WIBOR publish only the result.
- Field `seriesId` (the `finwire_*` id) in `/v1/index`, `/v1/index/{slug}`, `/v1/index/credit-stress`, `/v1/index/entry-threshold` and `/v1/index/credit-market`.
- MCP server 1.4.0: tools `list_finwire_indices` and `get_finwire_index`; dataset `finwire-index` in `search_datasets` and `get_dataset`. Descriptions of `get_credit_market` and `get_nowcast` name the `finwire_*` id they return.
- `GET /v1/legal-calendar` (optional `kategorie`, `od`, `do`) - legal calendar for personal finance, series `finwire_legal_calendar`: PIT, ZUS and VAT deadlines, year end for IKE and IKZE contributions, changes of statutory values, acts entering into force, RPP meetings and retail bond sales, with the number of changes in acts and values in the next 30 days. ICS subscription: `https://finwire.pl/kalendarz-zmian.ics`. CC BY 4.0, attribution "finwire.pl".
- MCP `get_legal_changes` returns `calendar` (next 30 days of `finwire_legal_calendar`); dataset `legal-calendar` in `search_datasets` and `get_dataset`.
- New indices in `/v1/finwire-index`: `finwire_mortgage_barometer` (lowest, typical and list mortgage margin, rate and APRC, twice a day), `finwire_credit_capacity_index` (median mortgage amount for 5 model households, monthly), `finwire_deposit_rate_index` and `finwire_savings_rate_index` (average of the best term deposits and savings accounts, monthly with a daily reading), `finwire_account_cost_index` (average yearly cost of the cheapest personal account with a card in each bank, monthly), `finwire_rcn_price_index` (transaction prices from notarial deeds, quarterly), `finwire_price_gap_index` (developer list price vs deed price on the primary market, quarterly), `finwire_offer_ticker` (daily count of offer changes), `finwire_demand_index` (median loan amount and flat price entered in finwire.pl calculators, monthly, published above a sample threshold), `finwire_legal_calendar`.
- Existing indicators under `finwire_*` ids: `finwire_credit_market_index`, `finwire_credit_stress_index`, `finwire_entry_threshold_index`, `finwire_nowcast`, `finwire_borrowing_power_barometer`, `finwire_mortgage_cost_barometer`, `finwire_housing_affordability_barometer`, `finwire_real_deposit_rate_barometer`, `finwire_purchasing_power_barometer`.
- `/v1/index/entry-threshold`: `methodVersion` and per city `pricePerM2`, `priceSource` (`rcn` or `gus`), `priceDeeds`, `priceFrom`, `priceTo`, `m2ForMedianWage` (flat size financed by the median wage); `/v1/index/entry-threshold/history`: `methodVersion` and `m2ForMedianWage` per point.
- Docs home and `llms.txt`: section "finwire indices" with every `finwire_*` id, its cadence and aliases, read from the live registry.

### Changed

- Entry threshold (`finwire_entry_threshold_index`) method 2: price per m² from notarial deeds in the Real Estate Price Register (4-quarter window weighted by deeds), GUS RCiWN median only as a flagged fallback for small samples; history recomputed with method 2.
- MCP server instructions point to `list_finwire_indices` and `get_finwire_index` for finwire indices; descriptions of `get_bank_rates`, `get_housing_prices` and `get_legal_changes` name the `finwire_*` ids available through `get_finwire_index`.
- `GET /v1/legal-calendar` documented in OpenAPI (`LegalCalendarResponseDto`).

## 2026-10-29

### Added

- `GET /v1/macro/nowcast` - Finwire Nowcast, the finwire.pl model of the next CPI and core inflation readings (point and 80% interval) and the next RPP decision (probabilities of cut, hold, hike): target period, release and freeze date, status (`live`, `frozen`, `settled`, `expired`), model inputs, settled history against actual readings and backtest and live accuracy scores. CC BY 4.0, attribution "finwire.pl (Finwire Nowcast)".
- `GET /v1/energy/regulated-prices` (optional `date=YYYY-MM-DD`) - household electricity (G11, G12, G12w) and gas (W-1.1 to W-4) tariffs approved by the President of URE in force on the day: default-seller energy prices, distribution rates per operator and gas tariff area, fees, cheaper-zone hours; net amounts with the VAT rate, each row with the URE decision, decision date and PDF. `inForce: false` marks a tariff past its `validTo` with no newer one known yet.
- `GET /v1/brokers` - brokerage account fees from official fee tables: online commission on GPW, US and German stocks, account and currency conversion fees, IKE/IKZE, investor protection, promotions valid today, fee table URL with its effective date and the status of a weekly automatic check.
- MCP server 1.3.0: tools `get_nowcast`, `get_energy_prices` and `get_broker_fees` over the endpoints above; the datasets are also available through `search_datasets` and `get_dataset` (`nowcast`, `energy-tariffs`, `broker-fees`).
- MCP server 1.2.0: 14 new tools over the `/v1` datasets, with the same source whitelist (no WIBOR/POLSTR, no single bank offers): `get_interest_rates`, `get_currency_rates` (incl. gold), `get_fuel_prices`, `get_housing_prices` (RCN cities and districts, or GUS), `get_rents` (with rental yield), `get_housing_costs`, `get_credit_market`, `get_bank_rates` (offer aggregates and retail bonds), `get_legal_limits` (incl. local tax limits), `get_legal_changes`, `get_regional_data`, `get_europe_data`, `search_datasets` and `get_dataset` (any dataset by id). Each result has `outputSchema`, Polish-formatted values, `license`, `citation` and `url` to the finwire.pl page (`utm_source=mcp&utm_medium=assistant&utm_campaign=<tool>`).
- MCP resources `finwire://datasets` and `finwire://dataset/{id}`; prompts `city_housing_report` and `personal_finance_limits`.
- MCP protocol version `2025-11-25` accepted in `initialize`.
- Discovery: `GET /mcp/server-card` (MCP Server Card, `application/mcp-server-card+json`), `GET /.well-known/ai-catalog.json`, `GET /.well-known/mcp.json` and `/.well-known/mcp/server-card.json` (same card). `server.json` manifest for the MCP Registry in this repository.

### Changed

- MCP `tools/list`: `annotations` of every tool now include `title` (same as the top-level `title`).
- Text results of the macro tools end with a "Zobacz na finwire.pl" link. `structuredContent` of existing tools is unchanged.

## 2026-10-28

### Added

- MCP server upgrade: new tools `get_macro_snapshot`, `compare_macro_indicators` (2-4 series of the same frequency, aligned by period) and `get_macro_changes`; every indicator now has ready-made `display`, `periodLabel`, `changeDisplay`, `freshness` (`new`/`current`/`stale`) and `daysToNextRelease`; `list_macro_indicators` takes `include_descriptions`, matches Polish and English words and no longer caps results; unknown keys return "Did you mean" hints; tool results declare `outputSchema`; resources `macro://about`, `macro://catalog`, `macro://indicator/{key}`; prompts `macro_briefing` and `explain_indicator`; links in results carry `utm_source=mcp`. `/mcp` has its own rate limit (600 requests/minute per IP) because AI connectors share cloud IPs.
- `POST /mcp` - Model Context Protocol server (Streamable HTTP, stateless, no key). Tools: `list_macro_indicators` (filter by `group` or `query`), `get_macro_indicator` (latest reading plus history, optional `from=YYYY-MM`), `get_macro_calendar` (optional `limit`). Same data and source whitelist as `/v1/macro` and `/v1/calendar`; each result carries `asOf`, `source` and `citation`.
- `GET /v1/macro/indicators` and `/{key}/history` - about 40 headline indicators of the Polish economy in one table (GDP, retail sales, industrial and construction output, CPI and core inflation, unemployment, wages, NBP rates, FX, household credit, sentiment, legal limits) with the latest reading, change, sparkline and source; full history per indicator, optional `from=YYYY-MM`. WIBOR and POLSTR rows are excluded.
- `GET /v1/macro/consumer-sentiment` - GUS consumer confidence (BWUK, WWUK) and 13 components, monthly history since 2010.
- `GET /v1/wages/enterprise` - GUS average gross wage in the enterprise sector: monthly, real change, employment, by province.
- `GET /v1/series/gold` and `/history?range=1m|1y|5y|max` - NBP gold price: latest quote, 1m/6m/1y/3y/5y changes, all-time high, 12-month average, history.
- `GET /v1/fuel-prices` - maximum fuel prices (Pb95, Pb98, diesel) from the announcements of the Minister of Energy: in force today, announced for tomorrow, history.
- `GET /v1/legal-changes` (optional `days`) and `/process/{term}/{number}` - acts of Dz.U. and Monitor Polski on finance, tax, labour and housing entering into force, and open bills in the Sejm with their last stage.
- `GET /v1/income/municipalities` and `/counties` (optional `year`) - residents income per capita by municipality and county from the local-government share in PIT (Ministry of Finance Rb-27S, GUS BDL), with rank and change vs the previous year.
- `GET /v1/housing/upkeep` and `/{city}` - monthly running costs of a flat in 20 cities (GUS BDL): charges, heating, electricity, gas, water, waste.
- `GET /v1/housing/europe`, `/overburden` and `/overcrowding` - Eurostat house price index ranking (Poland, EU, euro area) and housing cost overburden and overcrowding rates by country.
- `GET /v1/credit-market/survey` (optional `quarters`) - NBP bank lending survey: credit criteria, demand, housing loan terms and drivers.
- `GET /v1/credit-market/monetary` (optional `months`) - NBP household loans, deposits and new loans, monthly.
- `GET /v1/credit-market/ecb-rates` (optional `product`, `period`) and `/ecb-rates/series` (optional `product`, `areas`, `from`) - ECB MIR average interest rate on new loans by country.
- Invalid optional parameters of the new endpoints return `400` with a short message.

## 2026-10-19

### Removed

- **Breaking** - WIBOR and POLSTR are no longer available. finwire.pl has no license to redistribute GPW Benchmark data; the earlier license note ("Public NBP / GPW Benchmark data") was wrong.
  - `/v1/series/interest-rate` and `interestRates` in `/v1/snapshot` return NBP policy rates only.
  - `/v1/series/interest-rate/wibor-*` and `/polstr-*` return 404.
  - `rates` (WIBOR 3M) removed from `/v1/index/credit-stress` and `creditStress` in `/v1/snapshot`.
  - Barometer `methodology` no longer lists the current interest rate.
  - To use WIBOR or POLSTR, contact GPW: dystrybucja.informacji@gpw.pl.

## 2026-10-15

### Added

- `GET /v1/series/bond-yields` - latest 10-year government bond yields for Poland, Germany, the euro area and the EU, with PL-DE and PL-EA spreads in basis points (Eurostat).
- `GET /v1/series/bond-yields/{geo}` - monthly yield history for `PL`, `DE`, `EA` or `EU27_2020`, optional `since=YYYY-MM`.
- `GET /v1/housing/transactions` - flat transaction prices per m² from notarial deeds (Real Estate Price Register, RCN) in 17 cities: median, quartiles, primary vs secondary market, transaction count, YoY change, quarterly trend.
- `GET /v1/housing/transactions/{city}` - 12-month median price per m² by district, with the difference vs the city median.
- `GET /v1/rent` and `GET /v1/rent/{city}` - asking rents per city and district: median, mean, per m², month-over-month change.
- `GET /v1/rent/yield` - gross and net rental yield and payback period per city.
- `GET /v1/calendar` - upcoming Polish macro releases and Monetary Policy Council (RPP) decisions, with Warsaw time, category and importance.
- `GET /v1/index/entry-threshold` and `/history` - the gross monthly wage needed for a mortgage on a model flat within KNF DSTI limits in 17 cities, the installment and the share of employees earning at least that; daily history for a single person or a couple.
- `GET /v1/series/unemployment`, `/counties` and `/history` - GUS registered unemployment rate for Poland and the 16 provinces, counties with the lowest and highest rate, monthly history since 2011.
- `GET /v1/wages/occupations` and `/{code}` - GUS wages by occupation: mean, median, deciles, by gender and sector, gender pay gap.
- `GET /v1/housing/supply` and `/{city}` - GUS housing supply and demand: dwellings per 1000, completions, permits, population and migration, yearly since 2010.
- `GET /v1/legal-limits/local-tax` - upper limits of property tax rates per tax year with the announcing act.
- POLSTR history: `/v1/series/interest-rate/polstr-*` now go back to 2021 (GPW Benchmark yearly files; values before June 2025 are the administrator's pre-production history). Previously the series started in September 2026.
- NBP exchange rate history: `/v1/series/fx/{code}` returns up to 10 years (`days` up to 3650); previously the history started in 2021.
- Barometers (`/v1/index`, `/v1/index/{slug}`): `history` with the best and worst month since 2015 and `betterThanPct`, public `id` and `ref`, and `pageUrl` linking to the barometer page.

### Changed

- **Breaking** - `/v1/index/{slug}`, `/v1/index` and `barometry` in `/v1/snapshot` return a fixed, documented set of data fields:
  - the internal `slug` (e.g. `oplacalnosc-lokat`) is replaced by the public `id` (e.g. `real-deposit-rate`) and `ref`;
  - `methodology` items are `{ term, definition }` (were `{ k, v }`);
  - `series` items are `{ month, value }`;
  - page-only content is no longer included (FAQ, intro texts, calls to action, calculator and scenario data).
  The OpenAPI schema now matches the responses (it previously documented `headline` and an object `gauge`, which were never returned).
- **Breaking** - `/v1/series/housing` and `/v1/series/housing/{city}` return a fixed set of price fields: `secondaryM2`, `primaryM2`, `secondaryYoyPct`, `primaryYoyPct`, `secondaryRealYoyPct`, `history` of the latest quarters and `priceSource`. Page-only content (verdict, scores, FAQ) is no longer included. The data source is GUS; documentation previously named NBP BaRN. For a longer price trend use `/v1/housing/transactions`.

### Fixed

- Documentation examples used the invalid indicator id `nbp_rate`; the NBP reference rate id is `stopa-referencyjna`.

## 2026-09-25

### Fixed

- Unknown identifiers and invalid parameters (e.g. a typo in `{indicator}`) return `404` instead of `503`.
- `days` below 7 on history endpoints is raised to 7 instead of failing.
- `/v1/series/interest-rate/{indicator}` documentation lists the valid ids.

## 2026-06-23

### Fixed

- `meta.sourceUrl` of the barometer datasets points to the current barometer pages on finwire.pl.

## 2026-06-06

### Added

- First public release: interest rates (NBP, WIBOR, POLSTR), CPI, NBP FX rates, housing prices, retail government bonds, GUS wages, IKE/IKZE limits, deposit, savings, mortgage and cash loan rate aggregates, the credit stress map, barometers and `/v1/snapshot`.
- `{ data, meta }` envelope with the source, license, `asOf` and a ready-to-use `meta.citation` in every response.
- OpenAPI 3 specification with field-level response schemas, interactive reference, dataset pages and `llms.txt`.

### Fixed

- `meta.asOf` of `/v1/snapshot` is the date of its oldest component instead of the request time.
