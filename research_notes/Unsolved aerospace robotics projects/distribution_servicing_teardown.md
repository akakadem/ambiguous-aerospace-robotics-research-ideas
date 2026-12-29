# Unsolved robotics problems in aerospace distribution, parts logistics, ground handling and teardown (evidence to 29 Dec 2026)

Labels used: **[Fact]** = sourced from regulator, company statement about its own activity, court/government or peer-reviewed paper. **[Vendor]** = performance or benefit claim by a seller, not independently verified. **[Inference]** = the researcher's own reasoning. "No production deployment found" means about 45 targeted searches turned none up; it is not proof of absence.

**Read depth:** these were seen only as search excerpts, not opened in full: Oliver Wyman, Tarmac Aerosave recycling page, AITIIP, Wilder, DVIDS, Oshkosh JetDock, Aurrigo PTE notice, Azalea, Machina defence page, Botminds, UpBrains, AFIT 1990, US patent 12,351,343, Lufthansa Technik, De Havilland RAY, and the Ameur review. Aviation Week Nov 2026 was read only as a contents page. Check them before quoting.

## What is manual, slow or error-prone, and how big is the pain?

### Takeaway
The best-evidenced pains are parts scarcity, forged or unlinked parts paperwork, ground damage, and manual handling. Aircraft teardown and physical part-to-record verification look less crowded with robots than the ramp does.

### Cited Findings
**Supply chain**
- [Fact: estimate] Slow aircraft and parts production was estimated to cost airlines over $11bn in 2025: ~$4.2bn excess fuel, $3.1bn extra maintenance, $2.6bn engine leasing, $1.4bn surplus inventory. IATA's remedies include expanding repair capacity, used serviceable material (USM) and advanced manufacturing — [IATA, Oct 2025](https://www.iata.org/en/pressroom/2025-releases/2025-10-13-01/). Caution: a search excerpt of the partner's own page lists inventory at $1.1b — [Oliver Wyman](https://www.oliverwyman.com/en/insights/how-to-revive-aircraft-supply-chains-to-accelerate-delivery/). Use the IATA figure and attribute it.
- [Trade press] A sharp slowdown in retirements is increasing scarcity of popular USM as suppliers compete for teardown aircraft — [Aviation Week Inside MRO, Nov 2026](https://aviationweek.com/inside-mro/2026-11-09).

**Parts fraud and paperwork**
- [Fact] AOG Technics sold over 60,000 engine parts worth £6.9m with forged release certificates (Jan 2019-Jul 2023). Estimated loss to airlines and manufacturers exceeded £39.3m. Its director got 4 years 8 months in Feb 2026. The scheme was found only after an airline asked Safran to check a part's authenticity — [UK SFO](https://www.gov.uk/government/news/sfo-secures-4-year-prison-sentence-for-aircraft-parts-fraud).
- [Fact] A TAP technician first suspected a part because it looked older than its paperwork said, i.e. a physical/paper mismatch noticed by a human — [US House Report 119-546, Mar 2026](https://www.congress.gov/committee-report/119th-congress/house-report/546/1).
- [Fact] The same report quotes a DOT task force finding that FAA documentation "is not universally accepted electronically" and that FAA relies heavily on paper or email records — [House Report 119-546](https://www.congress.gov/committee-report/119th-congress/house-report/546/1).

**Ground handling**
- [Fact: estimate] Ground damage could reach $10bn a year by 2035 without action. Moving 75% of belt loaders, cargo loaders, stairs and bridges to enhanced (anti-collision) equipment would cut expected damage cost per turn by 42% — [IATA, May 2024](https://www.iata.org/en/pressroom/2024-releases/2024-05-08-01/).
- [Fact] Most turnaround tasks are "manipulation-intensive hose/cable connection and disconnection, and hatch/panel opening and closing", while autonomous baggage tugs are close to deployment — [Univ. of Illinois, IEEE RASSE 2025](https://experts.illinois.edu/en/publications/towards-automation-of-apron-services-a-theoretical-framework-for-/).
- [Vendor] A robotics CEO cites Swissport metrics suggesting 10% of staff are injured each year; second-hand — [APEX, Jun 2026](https://apex.aero/articles/journey-robotics-automated-baggage-handling-robot-apex-fte-emea-2026/).

**Teardown**
- [Company claim] ecube quotes 3-5 weeks per aircraft and 99% accuracy on part/serial number capture — [ecube](https://www.ecube.aero/ecube-eol/).
- [Secondary source citing Aviation Week, 2019] About 8-9 people and roughly five weeks per aircraft; 1,000-1,200 components from a narrowbody, 1,500-2,000 from a widebody — [Susrac, Nov 2026](https://susracproject.com/articles/how-an-aircraft-is-parted-out/).
- [Fact] TARMAC Aerosave released 1,400 high-demand parts from each of four A320neos — [Aviator, Oct 2025](https://aviator.aero/press/tarmac-aerosave-recycles-four-a320neo-for-aerfin-).

### Inferences
- [Inference] Teardown labour: 8-9 people x 5 weeks x 40 h = 1,600-1,800 h. Over 1,000-1,200 parts that is ~1.3-1.8 h per part, including paperwork, packing and draining. This is a planning estimate only; the 2019 crew figure is dated.
- [Inference] 99% capture accuracy still means ~10-12 identity errors per 1,000-1,200 parts, if the claim is per part.

### Gaps
- No independent, primary cost for an AOG hour. "$10,000-$150,000 per hour" recurs only on vendor blogs. Do not present it as fact.
- No reliable source found for receiving-inspection minutes per part, 8130-3 rejection rate, kitting error rate, shelf-life scrap or rotable-loop labour. These must be measured with a partner.
- Enhanced equipment addresses damage; no source found splitting damage by task.

## Who is active, and what is already taken?

### Takeaway
Autonomous towing, small-parts storage, certificate reading and docking have credible incumbents. Avoid these as headline projects.

### Cited Findings
| Area | Closest work | Status |
|---|---|---|
| Airside towing | JAL Level 4 tractor at Haneda | **In commercial operation since 15 Dec 2025**; harder routes in trial from Nov 2026 — [JAL](https://press.jal.co.jp/en/release/202610/009793.html) |
| Autonomous dollies | Aurrigo | Eight live trials at the time of its PTE World 2026 notice — [Aurrigo](https://aurrigo.com/aurrigo-international-brings-auto-dolly-tug-and-auto-shuttle-to-pte-world-2026/); operational decisions expected around end-2026 — [Aurrigo investors](https://investors.aurrigo.com/2026-a-year-in-motion) |
| Parts warehouse | Satair Singapore, third AutoStore site after Hamburg and Dulles | **In production**: 23 robots, 60,000 bins, ~80% of small/medium parts — [Swisslog, 2026](https://www.swisslog.com/en-us/case-studies-and-resources/case-studies/2026/04/satair-sg-autostore-aerospace-logistics) |
| Certificate reading | Several software products, e.g. [Botminds](https://www.botminds.ai/solutions/aircraft-parts-traceability), [UpBrains](https://upbrains.ai/extractors/faa-form8130-3-esea-form1-extractor) | Commercial software |
| Digital certificates | Boeing: 2,600+ e-certificates to Southwest; GE pilot with United | In use/pilot — [DUST, citing Aviation Week, Dec 2026](https://www.dustidentity.com/blog/aviation-digitizing-paper-verify-the-part) |
| Bridge docking | Oshkosh JetDock | Marketed product — [Oshkosh](https://oshkoshaerotech.com/press-releases/oshkosh-aerotech-to-showcase-integrated-gate-and-airside-technologies-at-passenger-terminal-expo-2026) |
| FOD, chocking, marshalling | Oshkosh/Pratt Miller modular robot | Prototype; seeking 2027 operational pilots — [AviationPros, Sep 2026](https://www.aviationpros.com/ground-support-worldwide/news/55405756/oshkosh-aerotech-demonstrates-modular-autonomous-robot-for-ramp-operations) |
| Washing | Nordic Dino; Wilder Systems (F-16 washing, claims 95% time cut) | Demonstrated and marketed; [Vendor] — [Wilder](https://wsrobots.com/), [DVIDS](https://www.dvidshub.net/image/8153245/nordic-dyno-wilder-systems-demonstrates-aircraft-exterior-cleaning-robot) |
| De-icing | MSG Aviation gantry robot at Oslo, announced 2023 for use "next year" | No evidence found of regular service — [Aviation Week, 2023](https://aviationweek.com/mro/emerging-technologies/new-robotic-system-targets-automated-aircraft-de-icing-cleaning) |
| Humanoids | JAL Ground Service/GMO at Haneda, May 2026-2028: baggage, cargo, cabin cleaning | Phased trial, starting with task analysis and simulated runs — [GMO](https://ai-robotics.gmo/en/news/article/jal/) |

- [Fact] Fraunhofer IML, after three months of live tests of five cargo robots, said none was suitable for overnight implementation, and that little or no standardisation in ULD loading remains a major haptic challenge — [CargoForwarder, Feb 2026](https://cargoforwarder.eu/2026/02/15/automating-air-cargo-robo-ops-part-2/).

### Inferences
- [Inference] The frontier has moved from "vehicles that drive" to "robots that touch": connectors, latches, soft bags, seized fasteners, unknown parts.

### Gaps
- No robotics programme found for Incora, AAR, VSE, Moonware or Assaia touching these manipulation tasks; coverage of these firms was shallow. Assaia appeared only for ramp-safety content.
- Current Oslo de-icing robot status unconfirmed.

## Candidate 1: Provenance-preserving robotic teardown (harvest the part and its evidence together)

### Takeaway
**Strongest candidate.** A mobile robot pair removes a defined list of components from retired aircraft and records identity, position, fastener torque, condition and custody as it works. Retired airframes offer a lower-risk place to learn than flying ones.

### Cited Findings
- **Baseline:** 3-5 weeks — [ecube](https://www.ecube.aero/ecube-eol/). About 8-9 people — [Susrac](https://susracproject.com/articles/how-an-aircraft-is-parted-out/).
- **Closest work, engines:** a vision pipeline tested on a real engine found 69.6% of bolts could be removed autonomously; 30.4% could not — [Moroncelli et al., CIRP Annals 2025](https://www.sciencedirect.com/science/article/pii/S0007850625001106).
- **Closest work, airframes:** a BSc feasibility study on robotic fuselage disassembly — [Aethos](https://www.aethos.aero/project/intelligent-fuselage-disassembly-using-a-robot); AITIIP/HELACS robotic dismantling of composite structure — [AITIIP](https://www.aitiip.com/helacs-latest-news/aitiip-develops-a-robotic-system-to-dismantle-and-recycle-composite-materials-from-the-aircrafts-of-the-future.html). Both target structure/material recovery.
- **Closest work, production cutting:** Tarmac Aerosave cuts fuselages with a diamond-wire gantry, but qualified teams remove components per maintenance manuals — [Tarmac Aerosave](https://tarmacaerosave.aero/aircraft-recycling/).
- **Value:** Boeing says one aircraft can yield up to 6,000 recertified parts — [Boeing, Oct 2025](https://www.boeing.com/features/2025/10/transforming-retired-airplanes-into-reliable-spare-parts).
- **Regulatory route:** removed parts normally go to an approved repair station for inspection, test and an FAA 8130-3, EASA Form 1 or CAA Form 1 — [Susrac](https://susracproject.com/articles/how-an-aircraft-is-parted-out/). FAA maintenance-release instructions now sit in AC 43-9D — [MiGFlug explainer, Oct 2026](https://migflug.com/afterburner/faa-form-8130-3-airworthiness-approval-tag-explained/) (secondary; check the AC).

### Inferences
- **Exact gap:** no production deployment found of a robot that non-destructively harvests line-replaceable units across an airframe *and* generates acceptable evidence. Existing robotics is bolt-level or cuts scrap.
- **Why ambiguous/hard:** unknown modifications, corrosion, seized fasteners, hidden connectors, cramped bays, and no agreed answer to "what robot evidence raises a part's value?".
- **Why now:** foundation vision models that need few examples (the CIRP team trained its detector on ~100 images), force-aware learned manipulation, and vision-language reading of data plates and manuals.
- **10x target:** not five weeks to 2.5 days for the full aircraft at first. Aim for 10x fewer *touch-hours per part* on 20-30 accessible parts, and 10x fewer identity errors.
- **First test:** one scrapped avionics bay; compare robot and mechanic on time, damage, missed parts and record completeness.
- **Kill evidence:** a major dismantler or Airbus/Boeing showing recurring robotic component harvest; or value proving to be so engine-heavy that airframe parts do not repay it. Engines may be 80-90% of part-out value ([AerSale via Susrac](https://susracproject.com/articles/how-an-aircraft-is-parted-out/)), so an engine-module variant should be costed too.

### Gaps
- Current crew hours by task; damage rate in manual removal; price uplift from better records. A water-jet robotic dismantling paper ([Scipedia](https://www.scipedia.com/public/Review_337515504099)) could not be opened; only a search summary was seen.

## Candidate 2: Physical truth cell for incoming parts (does this object match its paper?)

### Takeaway
A robot handles an unfamiliar part, senses it several ways, and tests whether age, finish, geometry, material and markings fit the certificate. The gap is the **never-enrolled part**, not document reading.

### Cited Findings
- **Pain:** AOG Technics figures above — [SFO](https://www.gov.uk/government/news/sfo-secures-4-year-prison-sentence-for-aircraft-parts-fraud).
- **Gap stated by industry:** an authentic e-certificate can be attached to the wrong object; the coalition now has a separate working group for non-serialised parts — [DUST, vendor blog citing Aviation Week, Dec 2026](https://www.dustidentity.com/blog/aviation-digitizing-paper-verify-the-part).
- **Closest work:** Alitheon photo-fingerprints parts and claims >99.9% accuracy and zero false positives [Vendor], but it matches against a genuine part *already enrolled* — [Alitheon](https://alitheon.com/aerospace). DUST attaches a physical identity — [DUST](https://www.dustidentity.com/blog/aviation-digitizing-paper-verify-the-part).
- **Regulation:** the form certifies status at signing and does not itself authorise installation; the installer remains responsible — [MiGFlug, quoting the FAA form](https://migflug.com/afterburner/faa-form-8130-3-airworthiness-approval-tag-explained/).

### Inferences
- **Exact gap:** no production deployment found of a robotic cell doing autonomous multi-sensor plausibility checks on mixed, unenrolled parts at a distributor's dock.
- **Why ambiguous/hard:** genuine examples and confirmed fakes are scarce; legitimate process changes look like anomalies; false alarms can quarantine good stock; OEM drawings are restricted.
- **Why now:** anomaly detection from few examples, multimodal models that compare certificate to object, and cheaper general-purpose grasping.
- **Regulatory route:** easiest entry in this set. Use as decision support inside existing receiving inspection; the human still accepts or quarantines.
- **10x target:** same-shift disposition of queries that now need an OEM call; measure inspector minutes per line and detections on a blinded seeded set.
- **Kill evidence:** Alitheon, DUST or an OEM offering detection without prior enrolment; or OEM reference databases making physical inference unnecessary.

### Gaps
- No baseline time per line or number of confirmed bogus parts per year found.

## Candidate 3: One robot for all ground connections ("umbilical robot")

### Takeaway
One mobile manipulator opens panels and connects several services, such as ground power, conditioned air, water, waste and, last, fuel. **Ground power alone is already at proof-of-technology**, so novelty rests on multi-service, multi-aircraft capability.

### Cited Findings
- **Closest work:** Schiphol, KLM and NEURA's ARC picked up a cable, navigated, opened the panel and inserted the plug; Schiphol calls it a proof of technology and seeks partners for a next phase — [Schiphol, Nov 2025](https://www.schiphol.nl/en/innovation/blog/pioneering-autonomous-gpu-connection-for-a-sustainable-future/).
- **Multi-task theory:** shared manipulators are ideal because of cost, but the task mix is heterogeneous — [Illinois, 2025](https://experts.illinois.edu/en/publications/towards-automation-of-apron-services-a-theoretical-framework-for-/).
- **Fuel:** Cranfield says "autonomous refuelling has yet to be realised" despite decades of interest, and presents a dual-arm nozzle robot — [Cranfield, Dec 2025](https://dspace.lib.cranfield.ac.uk/items/8f1074c5-3616-47e8-a818-e69e456cb7e0). A robotic refuelling concept was published in [1990](https://scholar.afit.edu/facpub/2772/), so the idea is old.
- **Water/waste:** a patent granted July 2025 covers a robot arm servicing water/waste panels using aircraft data — [US 12,351,343 B2](https://patentsgazette.uspto.gov/week27/OG/html/1536-2/US12351343-20250708.html). **Freedom-to-operate review needed.**
- **Regulatory route:** FAA supports controlled testing, is still developing standards, tells Part 139 airports to coordinate early, and requires Form 7460-1 where RF emitters are used — [FAA, updated Dec 2026](https://www.faa.gov/airports/new_entrants/agvs_on_airports).

### Inferences
- **Exact gap:** no production deployment found for robotic water, waste, conditioned air or commercial fuel connection, nor for one robot performing several.
- **Why ambiguous/hard:** different panel locations and latches, stiff hoses, rain and glare, contact near fragile skin, contamination separation between waste and drinking water, and liability for damage.
- **Why now:** ARC shows the individual steps are feasible; learned contact control and simulation could generalise between fleets.
- **10x target:** 10x fewer staff-minutes per connection, *not* 10x faster turnaround; the critical path is often elsewhere.
- **First test:** panel mock-ups of two aircraft families, dry connectors only. Leave fuel until last.
- **Kill evidence:** Schiphol/NEURA announcing a multi-service product or regular live operation.

### Gaps
- No measured minutes or delay share by connection task. Fuel-zone explosion-protection and hygiene rules were not researched.

## Candidate 4: In-hold loading robot for narrowbody loose bags

### Takeaway
Severe problem, still not in production by this search, but **the most contested candidate**. Enter only with a different mechanism.

### Cited Findings
- **Closest work:** Unseq has a full-scale prototype for the hold and was raising pre-seed money in May 2026 — [IO+](https://ioplus.nl/en/posts/unseq-wants-to-remove-humans-from-one-of-aviations-toughest-jobs).
- Sarcos/RE2 ran initial narrowbody field demonstrations at Changi in Sept 2022 — [The Robot Report](https://www.therobotreport.com/sarcos-tests-robotic-baggage-handling-system/). No later deployment found.
- Journey Robotics unloads six bags/min **from ULDs**; targets an 80-90% solution [Vendor] — [APEX, Jun 2026](https://apex.aero/articles/journey-robotics-automated-baggage-handling-robot-apex-fte-emea-2026/). Azalea claims 4-6 bags/min for carts and ULDs [Vendor] — [Azalea](https://www.azalearobotics.com/).
- JAL/GMO's scope includes baggage loading — [GMO](https://ai-robotics.gmo/en/news/article/jal/).
- **Baseline:** two people in the hold; the CEO's "five years" career claim is anecdotal [Vendor] — [IO+](https://ioplus.nl/en/posts/unseq-wants-to-remove-humans-from-one-of-aviations-toughest-jobs). Human sprint rate ~12 bags/min [Vendor] — [APEX](https://apex.aero/articles/journey-robotics-automated-baggage-handling-robot-apex-fte-emea-2026/).

### Inferences
- **Exact gap:** reliable dense packing inside a cramped hold, exception recovery, and entering/leaving within a turn.
- **Why hard:** deformable bags, cramped headroom, door-sill damage risk, and no spare minutes when the robot jams.
- **Why now:** learned grasping and packing policies trained in simulation.
- **10x target:** 10x lower lifted-kilograms per worker, not 10x bag rate. Current robot rates are *below* human sprints.
- **Regulatory route:** ground equipment that leaves with the ramp crew avoids aircraft modification; anything fixed in the hold would need design approval.
- **Kill evidence:** Unseq or JAL completing repeated live turns.

### Gaps
- Outcome of the Changi project; primary injury data by task.

## Candidate 5: Fly-to-the-aircraft make-and-prove cell for stranded aircraft

### Takeaway
A transportable robotic cell measures the damage or missing part, forms/prints/machines a low-criticality replacement, inspects it and assembles the approval evidence. Military making is ahead; civil **proof and release** at the point of need is the gap.

### Cited Findings
- **Closest work:** the USAF robotically formed a C-17 nose panel that Boeing could not source; the aircraft faced at least a year in storage plus a year of repair — [NextGen Defense, 2026](https://nextgendefense.com/us-robot-aircraft-repair/).
- Machina Labs' earlier Deployable System went to Warner Robins; its RoboCraftsman went to the University of Dayton in Apr 2025 to help qualify parts — [National Defense, May 2025](https://www.nationaldefensemagazine.org/articles/2025/5/29/company-develops-robotic-vending-machine-for-aircraft-parts). It markets a "deployable factory at the point of need" [Vendor] — [Machina](https://machinalabs.ai/applications/defense).
- **Regulatory route (US):** data may be approved under 21.8(d) and parts fabricated during maintenance if the fabricator installs them; selling the part needs PMA. AC 43-18 sorts parts by criticality. AIA says polymer parts face fewer barriers because most would be Category 3 (no effect on continued safe flight and landing) — [AIA, Dec 2025](https://www.aia-aerospace.org/wp-content/uploads/Considerations-for-the-Use-of-Additive-Manufacturing-in-the-MRO-Space-Dec-2025.pdf).
- AIA lists machine-to-machine equivalency and harmonised FAA/EASA return-to-service guidance as open needs — [AIA](https://www.aia-aerospace.org/wp-content/uploads/Considerations-for-the-Use-of-Additive-Manufacturing-in-the-MRO-Space-Dec-2025.pdf).

### Inferences
- **Exact gap:** no production deployment found of a transportable civil cell closing scan-make-inspect-release at an outstation.
- **Why ambiguous/hard:** equipment must prove equivalent output after every move; reverse-engineering rights; weather; and the part, process and evidence must be approved, not just the shape.
- **Why now:** in-process sensing, automated toolpaths and AI-assembled data packs.
- **10x target:** weeks to days for cabin, fairing or bracket-type Category 3 parts only.
- **Kill evidence:** Machina or an OEM winning civil approval for a mobile cell.

### Gaps
- No airline-side data on what share of AOG events involves makeable Category 3 parts. If it is small, the project fails commercially. Verify first.

## Candidate 6: Unknown-condition rotable triage and strip robot

### Takeaway
A shop robot takes in a mixed stream of failed actuators, valves or pumps, diagnoses, dismantles without a fixed programme and predicts repair scope. Plausible and novel, but baseline evidence is thin.

### Cited Findings
- **Scale:** Lufthansa Technik says it services 400,000 parts a year — [Lufthansa Technik](https://www.lufthansa-technik.com/en/component-repair-overhaul).
- **Closest work:** the 69.6% engine-bolt result — [CIRP 2025](https://www.sciencedirect.com/science/article/pii/S0007850625001106). A 2025 review identifies planning, human-robot collaboration, vision and safety as main research themes in robotic disassembly generally — [Ameur et al.](https://pmc.ncbi.nlm.nih.gov/articles/PMC12547921/).
- **Pressure:** IATA calls for expanded repair capacity and faster repair approvals — [IATA](https://www.iata.org/en/pressroom/2025-releases/2025-10-13-01/).

### Inferences
- **Exact gap:** high variety, low volume, unknown damage. No production deployment found of one cell doing this across aerospace component families.
- **Why hard:** tiny seals, lockwire, staking, stored spring/pressure energy, residue, proprietary manuals.
- **Why now:** touch sensing plus models that can plan from maintenance manuals and revise after failure.
- **Regulatory route:** works inside a Part 145 repair station under approved data and human sign-off.
- **10x target:** decision time from receipt to confirmed work scope and parts order, rather than total overhaul time.
- **Kill evidence:** a large component shop showing robotic strip across several part families.

### Gaps
- No sourced shop hours, queue time or no-fault-found rate. Needs a repair-shop partner.

## Candidate 7: Cabin reset robot (clean, check, restock between flights)

### Takeaway
Open problem, but lowest confidence: the task is in a live humanoid trial's scope and business-case data were not found.

### Cited Findings
- JAL/GMO includes cabin cleaning through 2028 — [GMO](https://ai-robotics.gmo/en/news/article/jal/).
- Earlier robots targeted UV disinfection, e.g. De Havilland Canada's RAY, claimed under five minutes on a Dash 8 [Vendor] — [Aircraft Interiors](https://www.aircraftinteriorsinternational.com/news/airframer-news/de-havilland-working-on-cabin-cleaning-robot.html). That is not debris removal, tray wiping or belt crossing.

### Inferences
- **Exact gap:** no production deployment found of autonomous manipulation-based cabin cleaning in turnaround.
- **Why hard:** narrow aisle, clutter, lost property, liquids, and passengers' minutes-long boarding gap.
- **Why now:** general-purpose household-type manipulation is improving.
- **Regulatory route:** carry-on ground equipment, battery and cabin-material compatibility checks; exact rules not researched.
- **10x target:** overnight deep clean first, where time is less tight.
- **Kill evidence:** JAL/GMO publishing regular in-service results.

### Gaps
- No cleaning time, cost or delay source found.

## How should the reader rank these?

### Takeaway
Start with Candidate 1 and design Candidate 2 as its evidence module. Candidate 3 is the best ramp option. Treat 4 as contested, 5 as niche until demand is checked, and 6-7 as discovery projects.

### Cited Findings
- Both halves of the lead concept have industry pull: scarce USM — [Aviation Week, Nov 2026](https://aviationweek.com/inside-mro/2026-11-09) — and unresolved part-to-record linkage — [DUST](https://www.dustidentity.com/blog/aviation-digitizing-paper-verify-the-part).

### Inferences
| Candidate | Novelty | Pain evidence | Test ease | Main threat |
|---|---|---|---|---|
| 1 Teardown | High | Medium-high | High (scrap aircraft) | Engine-heavy economics |
| 2 Physical truth cell | High | High for fraud, low for labour | High | Enrolment vendors expanding |
| 3 Umbilical robot | Medium-high | Medium | Medium | Schiphol/NEURA; 2025 patent |
| 4 In-hold bags | Medium | Medium | Medium | Unseq, JAL |
| 5 Make-and-prove cell | Medium-high (civil) | Medium | Medium | Approval; small addressable share |
| 6 Rotable triage | Medium-high | Low | High | Part variety |
| 7 Cabin reset | Medium | Low | Medium | Humanoid trials |

All ratings are researcher judgement. None of the 10x targets has been demonstrated.

### Gaps
- No patent landscape was run beyond the one patent found. No interviews. EU/UK ground-handling rules for autonomous equipment were not verified.
- Questions for the user: do you have access to a retired airframe or dismantler; are you targeting civil or military; US or EU approval first; and what budget and test horizon?
