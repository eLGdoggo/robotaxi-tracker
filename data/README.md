# Robotaxi tracker dataset (built 31 Oct 2026, Sydney time, AEDT)

Files: `metrics.csv` (tidy long format), `markets.csv`, `data.json` (`{generated_at, metrics, markets}`, with null or blank fields omitted and values numeric), `raw/` (source downloads). The build script is `../scripts/build_data.py`, and re-running it regenerates all three files.

Operators: Waymo, Tesla, Zoox, Pony.ai, Baidu Apollo Go, WeRide, plus "Human ride-hail" as a benchmark. Market `all` means a company-wide value; any other market value is a city, and Tesla also has a `Texas` row for fleet registrations.

confidence values: `reported` (regulator or media), `company-stated`, `analyst estimate`, `derived [E]`. Nothing is interpolated, so gaps are simply missing rows.

## Chart metrics
| key | definition |
|---|---|
| accidents_per_million_driverless_miles | Waymo: cumulative NHTSA-reportable in-transport crashes with no driver aboard (any severity, any fault, from the Waymo hub CSV2), divided by hub rider-only miles. Tesla: SGO ADS reports Feb–Sep 2026 divided by 3.1M unsupervised miles. Both are derived. |
| crash_reports_count | Raw NHTSA SGO ADS reports per quarter (by incident month, latest report version). Includes testing with safety drivers, and for Tesla includes the period with a safety monitor in the car. Q3 2026 is incomplete. |
| cumulative_driverless_miles | Miles with no human driver. For Tesla, only the unsupervised miles since 22 Jan 2026 (no employee in the car). FSD Supervised, Bay Area safety-driver miles and the period with a passenger-seat monitor are excluded. Baidu is converted from km. |
| markets_count | Metros with public driverless rides. Step series built from the launch dates in markets.csv. Baidu's 28 is a "global footprint" figure that includes testing. |
| geofence_area_sq_mi | robotracker.app land area only (consistent third-party series; excludes waitlist/rollout cities). |
| geofence_area_sq_mi_company_stated | Company statements (Waymo "over 1,400 sq mi across 11 cities", 13 May 2026). |
| cost_per_mile_usd | Analyst vehicle/operating cost per mile (e.g. Deutsche Bank $1.36–1.43 for the 5th-gen car, stored as the midpoint; Morgan Stanley $1.43 Waymo, $0.81 Tesla). |
| cost_per_mile_allin_usd | All-in cost per mile including overhead (Morgan Stanley 2025 Waymo ~$1.98, via AIO APEX, unverified). |
| fare_per_mile_usd | Price per mile charged to riders. [E] rows divide a per-ride fare by an assumed or route distance. CNY is converted at 6.6616 per US$ (ECB, 29 Oct 2026). Ranges are stored as midpoints. Tesla rows are Model Y (main fleet) unless noted; for Apollo Go, this key is the before-subsidy list fare. |
| fare_per_mile_usd_cybercab | Tesla Cybercab fares (Austin, Sep 2026, same route as a Model Y fare). |
| fare_per_mile_usd_after_subsidy | Fare paid after subsidy or promotion: Wuhan $0.27 (CSC's assumed CNY1.1/km, 2024) and Beijing Yizhuang $0.08 (launch fare of ~CNY2 for 5.9 km, verified on iEV China; the source prints $0.30, which is per ride). |
| population_covered | People living inside the service area. Company-wide (`all`): robotracker.app leaderboard population history (strict rules: public, no waitlist, no safety monitor, adequate fleet; Tesla = Austin only), same basis as geofence_area_sq_mi. City rows (US): Robotaxi Tracker population-coverage.json, 2020 Census blocks whose internal point is inside the published boundary, dated when the tracker recorded the boundary (from 15 Sep 2026). Wuhan (Baidu) and Guangzhou (Pony.ai, "over 7 million") are company statements. All US figures are third-party estimates. |
| population_covered_published_areas | [E] Sum of the Robotaxi Tracker city rows per company, carried forward: all published areas incl. invite-only (Waymo Denver, Las Vegas) and Zoox early-rider areas; excludes supervised Tesla Bay Area. |
| population_covered_supervised | Tesla Bay Area (safety driver) population, kept separate and excluded from Tesla totals. |
| fleet_size | Vehicles in service or operated, as stated by the company or media (e.g. Tesla Austin 300+ Cybercabs). |
| fleet_size_registrations | Tesla, market `Texas`: Texas DMV automated-vehicle registrations. **Registrations are NOT vehicles in service.** Tesla publishes no fleet count. |
| paid_rides_per_week | Company-stated weekly paid rides (Waymo, lower bounds). |
| paid_rides_per_week_peak | Company-stated PEAK week (Baidu ~350k, Mar 2026). Baidu counts "fully driverless operational rides", not necessarily paid. |
| paid_rides_per_week_avg_derived | [E] quarterly rides ÷ 13 (Baidu). This is an average, not comparable with the peak; Q2 2026 (~77k) reflects regulatory pauses. |

Human ride-hail benchmark operators: `Human ride-hail` (MS cost), `Human ride-hail (Uber)`, `Human ride-hail (Lyft)`.

The build asserts that no two rows share operator+market+metric+date.

Extra keys: fleet_size_third_party_count (sightings-based estimates, not company figures), accidents_per_million_driverless_miles_quarterly, injury_crashes_per_million_miles, injury_crashes_per_million_miles_human_benchmark, injury_crashes_count, cost_per_mile_target_usd, cost_per_mile_next_gen_usd, cumulative_rides, rides_per_quarter, other_bets_revenue_usd, other_bets_operating_income_usd, robotaxi_revenue_usd.

## Caveats
- The Tesla and Waymo crash rates are not like-for-like. Tesla's sample is small (21 reports), and Tesla publishes no per-month miles.
- Waymo's pre-2024 rider-only miles have only one point (7.1M through Oct 2023), so the crash-rate series starts in Jun 2024.
- Waymo hasn't published a fleet count since May 2025; later counts come from media and NHTSA recall populations. Tesla publishes no fleet count or per-city area.
- Only Waymo has a geofence history before 2025. robotracker counts only Austin for Tesla.
- Cost per mile is analyst-only, often from secondary sources (for example Morgan Stanley's $1.98, which couldn't be verified).

## Refresh
1. NHTSA SGO CSVs: static.nhtsa.gov/odi/ffdd/sgo-2021-01/ (current file + Archive-2021-2025/), updated monthly.
2. Waymo hub CSV1/CSV2 (links on waymo.com/safety/impact), updated quarterly. Add the new cumulative miles to `wm` in the script.
3. Tesla Robotaxi Safety Report, via robotaxistats.com/services/tesla.
4. robotracker.app/leaderboard: the embedded chart JSON gives area history (save to raw/rt_leaderboard.html).
5. Company quarterly results (Alphabet, Baidu, Pony, WeRide).
Then run `python3 scripts/build_data.py`.

## Consolidated headline series, margins and chart_config (added 31 Oct 2026)
- `fare_per_mile_usd` at market `all` is one value per operator per quarter, dated at the quarter end (or the build date for the current quarter), marked derived [E]. Tesla uses the Austin Model Y rows, averaged within the quarter. When there is no Austin row it uses the simple average of driverless cities (only Q2 2026, Dallas). The supervised Bay Area service is excluded. Waymo and Zoox use a simple average of their city rows. Baidu uses the Wuhan before-subsidy fare. These are list or quoted fares. City and variant rows stay as they are for the breakdown charts.
- `fare_per_mile_realised_usd` is Waymo's realised revenue per mile ($4.75). It used to be stored at fare_per_mile_usd/all.
- `fleet_size` Tesla/all is the sum of the same-date third-party city counts (27 Oct 2026). It is an estimate.
- `margin_per_mile_usd` is the quarterly fare at `all` minus the latest cost_per_mile_usd estimate on or before the quarter end. A cost estimate is carried forward for no more than 12 months. This is a ROUGH ESTIMATE. `_low_`/`_high_` use the highest and lowest cost estimates from the prior 12 months. For Waymo these include the Deutsche Bank $1.36–1.43 range and the Morgan Stanley all-in $1.98. Baidu is skipped because there is no cost estimate.
- `chart_config` is rebuilt automatically. It has one entry per (metric, group). `group` is `compare` (rows at `all`, across operators) or `breakdown:<operator>` (that operator's markets). `publish` is true only when there are 2 or more series and at least one series has 2 or more points.
- Tesla `fleet_size` at `all` before 2026 is the Austin third-party tracker count of unique vehicles seen (29, 32, 34 in Nov–Dec 2025). It counts as company-wide because Austin was Tesla's only robotaxi city then. These are vehicles seen, not vehicles active at once.
- Rows marked `community [C]` come from X posts that quote the community Robotaxi Tracker (robotaxitracker.com by @ethanmckanna). They fill gaps only and never replace official figures. Tesla `fleet_size_supervised` is the Bay Area fleet that runs with safety drivers.
- **Backfill on 31 Oct 2026 from tracker sources.**
  - Tesla city geofence history comes from X posts (community [C]). These are advertised app polygons, while robotracker.app reports measured land area.
  - Waymo city geofence history uses company-advertised areas from KTAR and TechCrunch. Later points are robotracker.app land area, so part of each step is a change of basis.
  - Tesla `markets_count` starts at 1 on 22 Jun 2025, the Austin launch with a safety monitor in the passenger seat. Later points count fully driverless markets.
  - Tesla has a second accident-rate point (30 Sep: 21 SGO reports over 2.0M miles). The earlier 6.77 point is now dated 18 Oct to match its 3.1M miles. Both points use the same numerator.
  - Tesla `fleet_size_third_party_count` has history for Austin and Houston.
  - Pony.ai fleet adds 961 (Nov 2025) and 1,159 (end of 2025).
  - Tesla cumulative miles adds the live-counter estimate of 4.05M on 30 Oct.
  - robotaxitracker.com's JSON API refuses automated clients, so it was not scraped.

## Weekly refresh 4 Nov 2026
- Tesla Fort Worth: unsupervised launch 2 Nov 2026 (markets_count now 7); launch geofence ~143 sq mi (media estimate from Tesla map; Robotaxi Log ~104).
- Waymo Los Angeles: company-stated 210 sq mi after South Bay expansion (3 Nov 2026).

Population raw snapshots (read 13 Nov 2026): `raw/rtt_population_coverage.json` (https://robotaxitracker.com/data/population-coverage.json) and `raw/rt_pop_hist.json` (robotracker.app leaderboard population chart).

## Weekly refresh 2 Dec 2026
- Texas DMV registrations (via robotaxistats / EVwire / Robotaxi Tracker): Tesla 1,841 as of 27 Nov 2026 PT; Waymo 1,458 as of 1 Dec 2026 PT. Registrations are authorisations, not cars in service. Tesla has now overtaken Waymo on the Texas roster (it led 1,306–1,321 on 16 Nov).
- Tesla San Antonio: unsupervised public launches 9 Nov 2026 5am CT (Tesla site lists it among live autonomous cities; earlier TechCrunch launch-day note had been unsure about monitors). markets_count moves from 7 to 8. Launch geofence 273 sq mi (robotracker land area).
- robotracker.app land area (leaderboard, read 2 Dec 2026): Waymo 1,809.9 sq mi from 27 Oct (was 1,593.8 on 14 Oct); Tesla 434.9 on 9 Nov (Austin expansion), 515.9 on 19 Nov (Dallas became active after Cybercab launch) and 583.4 on 25 Nov (Dallas expansion to 149). Tesla city rows: Austin 435 (9 Nov), San Antonio 273 (9 Nov), Miami 59 (16 Nov), Dallas 149 (25 Nov). Waymo city rows for 27 Oct updated to the same-day expansions (LA 213, Orlando 118, SF 346, San Diego 83, Nashville 78).
- robotracker population (same rules): Tesla 1,324,830 on 19 Nov and 1,655,242 on 25 Nov. Waymo company-wide population was already 10,782,349 on 27 Oct (unchanged).
- Robotaxi Tracker population-coverage.json refreshed (generated 1 Dec 2026 16:27 UTC): new Tesla Dallas, Miami and other city rows, plus Zoox test-area boundaries; published-area totals rebuild from the file.
- Waymo US fleet 4,488 from NHTSA Part 573 campaign 26E086, submitted 19 Nov 2026 (recall population of driverless-capable 5th/6th-gen ADS).
- WeRide robotaxi fleet more than 2,300 as of 31 Oct 2026 (Q3 results, 20 Nov). Robotaxi revenue “exceeded RMB100 million” is only a lower bound, so it was not stored; company FX was RMB6.7045 per US$1 (Fed H.10, 30 Sep 2026).
- Zoox CEO “about 150” robotaxis (WSJ Tech Live, 4 Nov 2026, via Driverless.news).
- NHTSA SGO ADS file replaced with the 16 Nov 2026 release (reports received through 15 Oct). Q3 counts rise (Tesla 12→19, Waymo 178→319, Zoox 15→29); Q4 2026 is present but incomplete (Waymo 17, Zoox 1, no Tesla October reports yet).
- Not added: Tesla.com/robotaxi live counter (6,591,312 “Miles Driven Autonomously” on 2 Dec 2026) still does not say unsupervised-only, and the official safety-report figure remains 3.1M through 18 Oct. Baidu’s “more than 390 million autonomous km” as of 31 Oct is not broken out as fully driverless (Q2 still had a 240 million fully driverless subset). Waymo’s 17 Nov “over half a million trips each week” restates the existing 500,000 floor. Waymo freeway rides remain paused nationwide (news, not a chart point).

## Weekly refresh 9 Dec 2026
- Texas DMV registrations (Robotaxi Tracker changelog and permits page): Tesla 1,958 on 2 Dec 2026 (Cybercab 1,224 + Model Y 734); Waymo 1,531 on 7 Dec 2026. Registrations are authorisations, not cars in service. Tesla still leads the Texas roster (1,958 vs 1,531).
- robotracker.app land area: Tesla Austin 435 to 683 sq mi on 2 Dec 2026. Tesla company-wide active land area 583.4 to 831.9 sq mi on 2 Dec 2026 (Austin + Dallas). Waymo company-wide land area unchanged at 1,809.9; robotracker leaderboard last updated 3 Dec 2026, before Waymo's 8 Dec expansion.
- robotracker population (same strict rules): Tesla company-wide 1,655,242 to 2,225,739 on 2 Dec 2026. Waymo unchanged at 10,782,349.
- Robotaxi Tracker population-coverage.json refreshed (generated 8 Dec 2026 18:25 UTC). New city population rows: Tesla Austin 1,558,335 (2 Dec), Tesla Miami 870,979 (7 Dec), Waymo Dallas 464,874, Houston 387,112, Miami 1,457,121, Orlando 501,887, Tampa 415,758 (all 8 Dec). Published-area totals rebuild from the file.
- City geofence where robotracker has not updated, from Robotaxi Tracker advertised boundaries: Tesla Miami 124.6 (7 Dec); Waymo Dallas 89.6, Houston 69.5, Miami 216.8, Orlando 170.3, Tampa 91.2 (8 Dec). These are advertised polygons. Waymo Miami and Orlando prior stored points are robotracker land area, so part of those steps is a change of basis. Waymo's own 8 Dec blog says more than 230 sq mi added across five metros; WFAA says Dallas adds 35 sq mi to span 85. Those increments/company figures were not stored as separate totals.
- Not added: Tesla shareholder meeting 3 Dec 2026 "over 10 million autonomous miles" and the tesla.com counter (about 11.1M on 6 Dec) still do not say unsupervised-only. Tesla "more than 1,000 Cybercabs in Texas" is a lower bound and overlaps the registration split (1,224 Cybercabs). Next Tesla cities Las Vegas, Jacksonville and Phoenix are not launched. NHTSA SGO ADS file last-modified 16 Nov 2026, unchanged. No new cost-per-mile estimate. Robotaxi Tracker 90-day community receipt medians (Tesla $3.43/mi, Waymo $3.67/mi, updated 8 Dec) are a rolling realised sample, not the quoted-fare series, so not stored.

## Weekly refresh 23 Dec 2026 (run 24 Dec 2026, Sydney)
- Texas DMV registrations (Robotaxi Tracker changelog; EVwire Robotaxi Tracker check 23 Dec 2026 5:44 PM CT): Tesla 2,446 on 18 Dec and 2,862 on 23 Dec 2026 (+416, all 2027 Cybercabs; VIN split Cybercab 2,128 + Model Y 734 per Drive Tesla). Waymo 1,608 on 16 Dec, 1,612 on 20 Dec and 1,615 on 23 Dec (Jaguar I-Pace 936 + Zeekr RT 679). Registrations are authorisations, not cars in service.
- NHTSA SGO ADS file replaced with the 15 Dec 2026 release (file last-modified 15 Dec 2026; incidents through Nov 2026). Q4 2026 counts: Tesla 23 (new), Waymo 17 to 182, Zoox 1 to 7. Waymo Q3 319 to 321. Counts include all ADS operation and are not normalised by miles. One Tesla October report alleges a minor injury without hospitalisation; two have unknown severity.
- Waymo Safety Impact hub, 16 Dec 2026 release (data through Sep 2026): 339.098M rider-only miles (all locations), city miles for 11 locations, cumulative in-transport crash rate 6.337 per M miles (2,149 / 339.098M), Q3 2026 quarterly rate 4.159 per M miles (282 / 67.8M), injury crash rate 0.634 per M miles vs human benchmark 3.995.
- Waymo 2026 year-in-review blog (22 Dec 2026): over 420M lifetime fully autonomous miles, more than 925,000 rides last week, fleet over 7,000 vehicles (Waymo does not say what the fleet count includes). All lower bounds, company-stated. Still 15 commercial US cities.
- robotracker.app leaderboard history (read 24 Dec 2026): Waymo company-wide land area 1,809.9 to 2,028.3 sq mi and population 10,782,349 to 11,809,004 on 8 Dec 2026; Tesla 831.9 to 956.3 sq mi and population 2,225,739 to 3,083,269 on 11 Dec 2026 (Miami became active). These were recorded after the 9 Dec read and missed by the 16 Dec refresh.
- Not added: Tesla safety-report live counter (about 17.6M on 23 Dec) still does not say unsupervised-only. The 28 Oct Waymo "more than 300M" point is a lower bound below the hub's 339.1M through 30 Sep; left as stored. Robotaxi Tracker population-coverage.json could not be re-read (site returned 403 to automated requests); the Robotaxi Tracker updates feed shows no service-area changes after 8 Dec 2026. No new cost-per-mile or fare-per-mile figures. No new Zoox, Pony.ai, Baidu or WeRide operating figures (Zoox only applied for paid SF rides on 18 Dec).

## Weekly refresh 30 Dec 2026

Run 30 Dec 2026 (Sydney). Looked for data published or observed since the 23 Dec refresh.

Added (11 fare rows, all `derived [E]`, USD so no currency conversion): same-trip app quotes posted by Robotaxi Radar on X and compiled by Learn My EV on 28 Dec 2026 (https://www.learnmyev.com/post/tesla-cybercab-miami-5-dollar-fare-ends-price-vs-waymo-uber). Per-mile value = quoted fare / the approximate trip distance given ("about X mi"). These are single quotes before tax and fees, not averages.
- Dallas, 26 Dec, about 3.7 mi: Tesla Model Y $8.13 = $2.20/mi; Tesla Cybercab $7.84 = $2.12/mi; Waymo $8.18 = $2.21/mi.
- Miami, 16 Dec (about 8 mi): Tesla Model Y $2.22/mi, Waymo $1.54/mi. 17 Dec (about 5 mi): Model Y $2.19/mi, Waymo $3.26/mi. 18 Dec (about 5 mi): Model Y $1.91/mi, Waymo $2.60/mi. The Cybercab $5 Miami promo fares on those trips are not stored.
- Austin, 8 Dec, about 15 mi: Tesla Model Y $18.29 = $1.22/mi; Cybercab $15.94 = $1.06/mi. A long trip, so per-mile is lower than on a typical 5 mi trip.
- These rows sit after the quarterly consolidation block in the build, so the Q4 2026 `all` fare headlines (dated 31 Oct) are unchanged.

Checked, nothing new or not added:
- Texas DMV registrations (EVwire check 29 Dec 2026 4:14 PM CT): Tesla 2,862 and Waymo 1,615, unchanged since 23 Dec; the Robotaxi Tracker changelog shows no updates from 24 to 29 Dec. EVwire shows Zoox at 173 against 127 in the changelog on 18 Dec. That conflicts with the changelog and Zoox registrations aren't tracked, so it's not added. Registrations are not vehicles in service.
- NHTSA SGO ADS file is still last-modified 15 Dec 2026. No new release.
- robotracker.app leaderboard was last updated 15 Dec 2026: Waymo 2,028 sq mi, Tesla 956 sq mi. Already stored.
- Tesla: the robotaxistatus.com/Tesla counter (about 19.9M on 29 Dec) still doesn't say unsupervised-only, so it's not added. Tesla ended the $5 Miami Cybercab fare on 26 Dec. The Miami quotes that day ($6.18-$15) don't give a trip distance, so they're not added.
- Waymo: Pennsylvania (PennDOT) approved Waymo's deployment application on 29 Dec, limited to selected counties. That isn't a commercial launch, so markets_count stays 15. Bay Area service paused for storms around 24 Dec, which isn't a metric. There's no Safety Impact hub update after 16 Dec.
- Zoox: co-founder Jesse Levinson (The Deep View, 29 Dec) said "well into the hundreds" of vehicles. That isn't a number, so it's not added. SF waitlist rides have been paused since 24 Dec.
- Pony.ai, Baidu Apollo Go and WeRide have no new operating figures since their Q3 results.
- No new cost-per-mile estimates.
