# Namma Atlas: AltMetro comparison and improvement roadmap

Status: proposed roadmap; no application changes or data refresh included.
Reviewed: 1 December 2026 (Asia/Kolkata).

## Recommendation

Develop Namma Atlas into a useful Bengaluru transport explorer with three clear modes: **Today**, **Being built**, and **Future scenarios**. Make current, sourced information dependable, add practical journey and station tools, then introduce an engaging scenario experience.

AltMetro currently has substantially more analytical and interactive depth. Its strongest additions are measured ridership, a transport model, multimodal coverage, animated movement, and shareable scenarios. Our existing evidence panels, station search, line links, geographic rendering and WebGL fallback provide a useful foundation.

The first release should correct freshness and section modelling. A transport simulation depends on a trustworthy baseline.

## What was reviewed

- Namma Atlas main at [6ee2c73](https://github.com/anzar00/namma-atlas/tree/6ee2c73d7f5f953c347d68a6843065e027ffe9af).
- AltMetro main at [00ad2bb](https://github.com/sandeepkelvadi/altmetro/tree/00ad2bbf3acf5d5eb998c67f45cc3cf4075fd92d).
- Both READMEs and repository trees; relevant map, interaction, simulation, data, validation, city-pack, animation and hosting files.
- Both public pages. Namma Atlas rendered through its Canvas compatibility path; selecting Pink updated the URL and opened its evidence panel. AltMetro's UI data loaded, but its map remained behind a WebGL initialization error because the review browser disables WebGL. Its advanced visual features are verified in source, not visually tested here.
- Namma Atlas's existing data validator passed: eight corridors, 185 mapped nodes, 83 nodes with Purple/Green/Yellow memberships, and resolved evidence references. Its application JavaScript syntax check passed.
- AltMetro's full tests, simulation accuracy and graphics performance were not independently validated. Test coverage below describes checked-in tests.

## Feature comparison

| Area | AltMetro | Namma Atlas now | Recommended response |
| --- | --- | --- | --- |
| Coverage | Documents 32 future options across six groups, including official projects, citizen requests and outward extensions; includes suburban rail | Eight metro corridors | Add official K-RIDE corridors first. Keep citizen ideas explicitly separate from sanctioned projects |
| Station information | Historical boardings/exits, weekday/weekend and hourly charts, station-pair flows | Names, line memberships, coordinates and sourced corridor/platform status | Add dated ridership and useful station details with field-level provenance |
| Scenario analysis | Line toggles, fares, frequency, population, jobs, parking, road capacity, buses and other assumptions; resulting ridership, traffic, emissions and cost | Displays the researched network snapshot | Introduce future-network comparison after the current network is reliable |
| Visual movement | Timetable-based train sprites, road vehicles, pedestrians and population/job representations | Tilted geographic network, station/track extrusions and WebGL buildings | Add optional train animation, a journey fly-through and better selected-line emphasis |
| Time | Future-world year controls and sequential opening animation | One dated snapshot | Add actual milestone history and a visibly distinct target-date view |
| Street works | Flyover/underpass and metro-work layers with modelled road impacts | No street-work layer | Add sourced project footprints and dates before attempting traffic-delay estimates |
| Sharing | Scenario and world settings encoded in URL; community plan submission and summary | Existing `?line=` links | Extend sharing to stations, journeys, map position, layers and scenarios |
| Phone and discovery | Five-tab bottom sheet, collapsible panels, guided tour, missions, extensive shortcuts | Responsive panel, station search, layers and basic shortcuts | Improve the phone sheet, map-only mode, legibility and onboarding |
| Engineering | Separate model, city packs, calibration, worker calculations, demo city, logic and plan-box tests | Geography/evidence separation, integrity validation, one main UI module and fallback renderer | Separate domain rules, renderers and features; add meaningful regressions for new behaviour |
| Agent access | Read-only MCP, browser WebMCP and generated discovery/knowledge exports | Downloadable geography and evidence JSON | Add documented, versioned static exports first; agent protocols can follow demonstrated demand |
| Maintenance | Reproducible collection/calibration scripts; research files and source links | On-demand geography candidate; manually researched status; deploy-only workflow | Build source change detection, review candidates, freshness reporting and history |
| Hosting | Static assets plus a Cloudflare Worker/D1 for plan submissions | Static GitHub Pages deployment | Keep the frontend on Pages; shared submissions or a live proxy would require a separate service |

A larger catalogue does not mean 32 approved projects. Likewise, a moving train represents a simulation unless a real position feed is documented.

## Findings that should shape our implementation

### 1. Our published Pink status needs refreshing

The live atlas still says “Inauguration scheduled · 13 Nov” and reports the pre-inauguration network totals. The checked-in snapshot is dated 13 November 2026.

Newer official evidence is available:
- [JICA, 13 November 2026](https://www.jica.go.jp/english/overseas/india/information/press/2026/1587234_70871.html) identifies the 7.5 km Kalena Agrahara–Tavarekere elevated section as operational.
- [PMO/PIB, 13 November 2026](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2335840&lang=1&reg=3) records the inauguration as completed.

The refresh must reconcile the public-service start and station names against current BMRCL passenger information. Preserve inauguration and passenger-service dates separately. Update totals from the reviewed segment/station registry, rather than copying a rival's headline count.

### 2. Current status is partly embedded in rendering code

[Our app](https://github.com/anzar00/namma-atlas/blob/6ee2c73d7f5f953c347d68a6843065e027ffe9af/dist/app.js) contains:
- Pink station classification by latitude, at 12.9296° N.
- Pink and Blue section boundaries selected by route vertex indices 108 and 206.
- Snapshot wording and operating totals repeated in HTML/JavaScript.
- Line-wide filtering even where sections have different service status.

A geography refresh can invalidate those assumptions. Create stable section IDs with explicit station/platform memberships and geometry references. Derive displayed labels, filters and totals from the same records.

### 3. “Measured”, “estimated” and “planned” must remain visible

AltMetro uses historical BMRCL ridership released through RTI and republished by Vonter. Its [source documentation](https://github.com/sandeepkelvadi/altmetro/blob/00ad2bbf3acf5d5eb998c67f45cc3cf4075fd92d/research/bmrcl/DATA.md) covers station counts from August/September 2025 and station-pair data from August 2025.

Its [Pink definition](https://github.com/sandeepkelvadi/altmetro/blob/00ad2bbf3acf5d5eb998c67f45cc3cf4075fd92d/scripts/build_data.py#L122) explicitly says that Pink opened after those data were collected, so its ridership comes from the model. We should preserve this distinction in cards, charts, exports and screenshots.

Our recommended labels:
- **Official status**: published by the responsible authority, with the section and evidence date.
- **Measured history**: observed counts with the collection period and republisher.
- **Estimate**: derived value with method and assumptions.
- **Scenario**: a user-selected hypothetical network or future world.

An absence of historical ridership is missing data, not zero riders.

### 4. AltMetro provides a working model, not independently established forecasts

The [model](https://github.com/sandeepkelvadi/altmetro/blob/00ad2bbf3acf5d5eb998c67f45cc3cf4075fd92d/src/model.js) includes trip distribution, mode choice, rail assignment, crowding and road feedback. Its [calibration file](https://github.com/sandeepkelvadi/altmetro/blob/00ad2bbf3acf5d5eb998c67f45cc3cf4075fd92d/cities/bengaluru/calibration.json) distinguishes several fit/check measures, and its documentation acknowledges substantial limitations.

We can learn from this architecture. A match to data used in calibration is not independent validation. Initial scenario outputs should focus on explainable connectivity, interchange and travel-time changes. Add demand, traffic, cost or emissions outputs only when their assumptions, units, source periods and sensitivity are published.

### 5. Our compatibility path is worth retaining

AltMetro could not show its map in the WebGL-disabled review browser; Namma Atlas still rendered and supported corridor selection. Preserve the common feature model across WebGL and Canvas, with optional visual effects disabled on limited devices. This observation is specific to this browser, not a claim about general device reliability.

## Ordered releases

### Release 1 — A current, maintainable atlas
Priority: P0. Dependency: none.

Deliver:
1. Refresh all eight corridors from original official sources, beginning with Pink. Show unresolved claims as unresolved.
2. Introduce canonical station complexes, line-specific platforms, sections, geometry references and an evidence register.
3. Replace latitude/vertex status heuristics and duplicated snapshot labels. Support partially operating corridors.
4. Show last review date, measurement period, expected/actual milestone dates, and stale/unknown states where appropriate.
5. Add an explicit change history and a source-check workflow that produces a review candidate or draft PR. Deploy only the reviewed snapshot.
6. Add regression checks for mixed-status interchanges, unique station totals, missing sources and past-due targets.

Acceptance:
- Pink elevated/underground sections can carry different status in the list, map, station card and totals.
- A past target date never automatically promotes a project to passenger operation.
- Refreshing geometry does not silently change station service status.
- A failed source check preserves the last reviewed data and exposes the failed check separately.
- Validation catches malformed references and inconsistent derived totals; graphics checks cover both renderers.

### Release 2 — Useful for an actual trip
Priority: P1. Dependency: Release 1.

Deliver:
- Origin/destination selection, operating-network route highlighting, interchange instructions and station sequence.
- A reviewed interchange graph; resolve distinct OSM nodes belonging to one physical station complex explicitly.
- Journey time and fare only where backed by maintained inputs, with estimates and validity dates stated.
- Per-line service hours and frequency bands; station-and-direction departure boards, first/last trains, day-specific schedules and sourced service advisories. See the timing integration specification below.
- A realtime-arrivals adapter when a documented official or authorised provider feed is available; scheduled and estimated results remain useful independently.
- Station cards for names/aliases, lines, status, documented facilities, parking and official information.
- Dated station ridership charts and an optional heat layer using the RTI-derived dataset.
- Full station/journey links, saved views and a phone bottom sheet with Explore, Journey, Selected and Sources.
- Larger task-critical text, accessible patterns, keyboard operation and clearer English/Kannada labels.

Acceptance:
- The default journey graph cannot route through unopened sections or future interchange links.
- Missing fare, timetable, facility or ridership information is displayed as unavailable.
- A shared journey link restores the same endpoints and selected route.
- Representative cross-line journeys and mixed operating/future interchanges pass domain and UI checks.
- Every timing carries its source class, service date, direction and freshness. Expired live predictions lose the Live label; timetable calculations remain Scheduled or Estimated.
- Monday/weekend/holiday exceptions, short-turn services, midnight boundaries and final-transfer feasibility are covered by targeted checks.

### Release 3 — A more compelling 3D experience
Priority: P1. Dependency: Release 1; journey fly-through uses Release 2.

Deliver:
- Optional trains following route geometry; distinguish illustrative/scheduled animation from actual vehicle positions.
- Guided corridor and journey fly-throughs, selected-station emphasis and progressive label detail.
- A historical opening timeline, with actual events visually separated from future target dates.
- Map-only mode, a short optional introduction, motion controls and device-appropriate visual quality.
- Consistent elevated/underground styling based on section data. Continue to disclose illustrative heights/depths.

Acceptance:
- Reduced-motion preferences stop nonessential animation.
- Map controls, selection and sources remain usable with animation disabled and without WebGL.
- Simulated vehicles never appear on unopened sections in Today mode.
- Graphics are checked on a WebGL-enabled device before release; phone performance is measured on a named device.

### Release 4 — Bengaluru's wider network and future scenarios
Priority: P2. Dependency: Releases 1–2; richer visuals can ship independently.

Deliver:
- Source-backed K-RIDE suburban corridors, documented metro connections and project milestones.
- A Future mode with official-project presets, a clearly identified citizen-idea layer and line toggles.
- Baseline-versus-scenario comparison: connected stations, new interchanges, route options and estimated journey-time changes.
- Versioned assumptions and reproducible shareable scenario links.
- Computation in a worker when needed, with stale-result protection.

Acceptance:
- Changing a scenario cannot change Today-mode official status.
- A future target remains a target, including when the selected year passes it.
- Connectivity calculations use explicit interchange/access assumptions.
- Identical data, assumptions and scenario inputs produce the same results.

### Release 5 — Optional analytical and community depth
Priority: P3. Dependency: validated Release 4.

Candidates:
- Calibrated demand, crowding, road relief, emissions and cost comparison, with sensitivity ranges and holdout checks.
- Sourced construction footprints and street-work timelines; modelled delay introduced only with a documented method.
- Shareable comparison summaries and educational challenges.
- Versioned data catalogue, static agent-readable summaries and, if useful, WebMCP.
- Public plan submissions and aggregate preferences, only after deciding on a backend and moderation/retention rules.

Acceptance:
- Observed counts, calibration targets, validation results and scenario estimates are distinguishable.
- Results round to a precision justified by their inputs.
- Community preferences are labelled as participant responses, not representative city opinion.
- Every new layer includes its source, period, licence and limitations.

## Metro timings and live arrivals

Added to Release 2 as a P1 requirement on 1 December 2026. Timings belong in the everyday travel experience, alongside routing.

### Passenger experience

- Each operating line: first/last departures from each terminus, published frequency bands by time of day, direction, calendar exceptions and timetable validity.
- Each station: choose a direction and see the next departures, destination/short-turn endpoint, first/last service and the source/update time. Platform numbers appear only where verified.
- Journey planning: include waiting and transfer time, and flag when the last connecting train cannot be reached under the available schedule. Use scheduled-service wording when actual running status is unknown.
- Service notices: show dated official changes, suspensions or special operating hours where available. The absence of an alert is not confirmation that trains are running normally.
- Cover Purple, Green, Yellow and the operating Pink section through independently checked inputs. Future sections show their project status and have no current departure board.

### Source findings

| Source | Verified finding | Integration role |
| --- | --- | --- |
| [BMRCL metro timings](https://www.bmrc.co.in/metro-timings/) | Official timetable publication page; its text warns that service can change and additional trains may operate | Primary schedule authority; verify the original timetable assets and subsequent official notices |
| [Vonter/bmrcl-gtfs](https://github.com/Vonter/bmrcl-gtfs) | Explicitly unofficial, derived from BMRCL timetable images; intermediate stop times are estimated and short-loop coverage is incomplete | Possible schedule input with its provenance and approximation labels preserved |
| [Upstream schedule directory at f402c4c](https://github.com/Vonter/bmrcl-gtfs/tree/f402c4c69a5d314320024f84620fa83e909c4188/schedule) | Retrieved schedule files cover Purple, Green and Yellow; no Pink schedule file was present | Check actual feed coverage and validity before importing; verify Pink separately |
| [BMRCL station facilities](https://www.bmrc.co.in/facilitites-at-stations/) | Describes realtime passenger-information displays inside stations | Confirms an in-station capability; does not establish a reusable public arrivals API |

This review did not verify a documented public BMRCL realtime-arrival endpoint or GTFS-Realtime feed. That is an unresolved integration dependency, not proof that no feed exists. A timetable, a refreshed webpage and a simulated moving train do not establish live train telemetry.

### Delivery sequence and architecture

1. Normalize reviewed official timetable facts into a versioned schedule snapshot served from GitHub Pages. Keep original publication links, effective dates, retrieval/review dates, source hashes, covered lines and any known omissions.
2. Provide line service information and station/direction departure boards. Preserve the difference between explicit departures and frequency-only operation: a headway alone supports a waiting-time estimate, not an exact next-train countdown.
3. Where unofficial GTFS supplies intermediate times, mark them Estimated even when represented as explicit GTFS trips. A separate source/provenance field distinguishes official facts from republished and synthesized data. Do not fill gaps with assumed service.
4. Define a replaceable arrivals provider for an official or authorised feed. Verify its documentation, permitted use, line/platform identifiers, timestamps, coverage and refresh limits before enabling it.
5. If the feed supports browser access, the Pages app can read it directly. If it requires a secret or a server-side proxy, add a small separately hosted service; keep credentials out of the frontend. GitHub Actions can refresh schedule snapshots, but is not a realtime arrivals server.
6. Feed failure leaves the reviewed timetable available with its proper label. Expired predictions show their observation time or become unavailable; no refresh attempt can make old data appear newly observed.

The timing result should retain:
- Canonical line, section, station/platform, direction and destination identifiers.
- Operating service date and timezone (Asia/Kolkata), including times that belong to the previous service day after midnight.
- Scheduled time or frequency interval; estimated/predicted time where actually supplied or derived.
- Provider/source, provenance class, validity, observation timestamp, retrieval timestamp and expiry.
- A display mode of Scheduled, Estimated, Live or Unavailable, with cached/stale state recorded independently.

Only fresh provider predictions or observations justify Live. A genuine live feed may supply arrivals without vehicle positions; availability of one must not imply the other.

### Acceptance checks

- Timetables and synthesized stop times cannot acquire a Live label.
- Frequency-only data produces a labelled estimate/range, rather than a fabricated precise departure.
- Source and line coverage, validity periods, calendar exceptions, direction and short-turn endpoints are checked.
- Times and service windows are calculated in IST, with overnight operation handled correctly.
- An expired or failed feed never reports a zero delay, a false normal-service status or a fresh Live countdown.
- Closed platforms and unopened sections cannot receive current departures.
- Waiting and final-transfer calculations respect the operating graph, transfer allowance and service calendar.
- New timing data and provider coverage are documented in the repository README when implemented.

## Technical shape

Keep MapLibre and the static GitHub Pages frontend. Split the current application into small ES modules as features arrive:
- Domain: canonical network, section status, evidence selection, station complexes and journey graph.
- Data: loading, schema/version checks, history and freshness calculations.
- Presentation: WebGL and Canvas adapters consuming the same derived features.
- Features: search, station/journey panels, timeline and URL state.
- Simulation: separate deterministic engine and optional worker; independent of official-status derivation.

Use distinct dates for publication, measurement, effective operation, retrieval, review and future target. Preserve progress scope: a project-wide completion figure must not become a station percentage.

The data path should be:

**Original publication → retrieved candidate → evidence review → validated versioned snapshot → GitHub Pages.**

Periodic retrieval can run outside the browser through GitHub Actions. It should detect document changes and prepare a review, rather than infer operation from a keyword or date. The initial releases need no application server. Persistent community submissions, secret-bearing requests, a realtime proxy or a hosted MCP endpoint would require a separate service; GitHub Pages itself serves static content.

Reuse AltMetro ideas or suitable MIT-licensed code selectively. Keep copyright/licence notices for reused code. Its combined OSM/RTI data has separate ODbL obligations, with additional source licences documented in the repository. Do not treat the MIT code licence as a licence for every dataset.

## First implementation slice

The next implementation PR should deliver Release 1's data foundation and freshness correction:

- Canonical sections/station memberships and evidence-date fields.
- Reviewed Pink update, derived totals and mixed-section filtering.
- Removal of Pink/Blue vertex and latitude status assumptions.
- Freshness display and change history.
- Targeted validation/domain regressions and both-renderer QA.

It should not introduce a demand model at the same time. Subsequent PRs can then add journey planning, richer station data and the first visual/timeline improvements with a dependable baseline.

## Additional primary code references

- [AltMetro station panels](https://github.com/sandeepkelvadi/altmetro/blob/00ad2bbf3acf5d5eb998c67f45cc3cf4075fd92d/src/panels.js#L78)
- [AltMetro animations](https://github.com/sandeepkelvadi/altmetro/blob/00ad2bbf3acf5d5eb998c67f45cc3cf4075fd92d/src/fx.js)
- [AltMetro state, sharing and worker orchestration](https://github.com/sandeepkelvadi/altmetro/blob/00ad2bbf3acf5d5eb998c67f45cc3cf4075fd92d/src/app.js)
- [AltMetro city-pack contract](https://github.com/sandeepkelvadi/altmetro/blob/00ad2bbf3acf5d5eb998c67f45cc3cf4075fd92d/docs/CITY-PACK.md)
- [AltMetro tests](https://github.com/sandeepkelvadi/altmetro/blob/00ad2bbf3acf5d5eb998c67f45cc3cf4075fd92d/scripts/test.mjs)
- [AltMetro submission backend](https://github.com/sandeepkelvadi/altmetro/blob/00ad2bbf3acf5d5eb998c67f45cc3cf4075fd92d/server/README.md)
- [Namma Atlas evidence snapshot](https://github.com/anzar00/namma-atlas/blob/6ee2c73d7f5f953c347d68a6843065e027ffe9af/dist/data/status.json)
- [Namma Atlas integrity checks](https://github.com/anzar00/namma-atlas/blob/6ee2c73d7f5f953c347d68a6843065e027ffe9af/scripts/validate_data.py)
