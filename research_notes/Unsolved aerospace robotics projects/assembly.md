# Unsolved robotics problems in aircraft assembly (aerostructures and final assembly), late 2026

**Evidence warning for the report writer.** Full pages could not be opened: the research session's network settings blocked the first four publisher sites tried, so page fetching was stopped. Findings below rest on search-engine extracts and summaries of the linked pages, not on full reads. Check any number against the linked page before it is used in a headline. Labels: **[Fact]** = regulator, OEM, paper or established press; **[Vendor]** = company claim about its own product; **[Patent]** = patent text, which shows intent, not use. Everything under "Inferences" is the researcher's own judgement.

## What assembly work is still manual, and why?

### Takeaway
The outside of the airframe is largely automatable, and in places automated. The manual remainder is inside closed or cluttered structure: collars and nuts, sealing, gap filling, wiring and systems, and final closure checks. It persists because of access, flexible parts, part variation, and the need to prove quality.

### Cited Findings
- **Wing box, fastening.** [Fact] An October 2025 paper says fastener installation inside the narrow wing box must be done manually because existing robotic systems do not adequately meet internal assembly requirements — [Machines 13(10):952](https://doi.org/10.3390/machines13100952)
- **Wing box, access.** [Fact, older] During box close-out, fitters climb in through a small access panel, which raises health and safety concerns — [Anscombe & Bryant, snake-arm paper](https://www.researchgate.net/publication/267690180_Snake-Arm_Robots_A_New_Approach_to_Aircraft_Assembly)
- **Fuselage fastening.** [Patent] Automation has mostly covered drilling and inserting fasteners from outside; collars are fitted by hand on the inside — [US 10,723,484](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10723484)
- **Sealing.** [Patent] Most aircraft wing sealing is performed manually — [US 11,192,137](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11192137)
- **Shimming.** [Patent] Designing and making unique shims for each aircraft is time-consuming enough to affect the speed of assembly — [US 9,599,983](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9599983)
- **Rework.** [Fact, company statement] On the Q3 2026 call Boeing's CEO cited a 40% improvement in rework in final assembly since the start of last year, and Boeing uses traveled work (work completed out of sequence, at a later station) as a rate-gating measure — [Q3 2026 call transcript](https://finance.yahoo.com/markets/stocks/articles/boeing-ba-q3-2026-earnings-184328805.html), [Leeham, May 2026](https://leehamnews.com/2026/05/27/ortberg-737max-at-47-mo-target-is-63-mo-in-the-future/)

### Inferences
- Four causes recur: access; flexible parts (wires, blankets, sealant); part-to-part variation; and the burden of proving that work nobody can see afterwards was done correctly. The fourth is the least worked on by robotics companies.

### Gaps
- No reliable public figure was found for the share of aircraft assembly hours that is manual, or for hours by task (sealing, wiring, shimming, tubing). A team should get this from a partner's work-order data first.
- Nothing usable was found specific to Spirit AeroSystems' present manual work content.

## What failed before, and what is shipping or in trial?

### Takeaway
Boeing's 777 robots failed at coordinating two sides of a real, variable structure. The replacement kept automated drilling and returned fastening to people. Current systems do one task each; humanoids remain at concept-test stage with no published results.

### Cited Findings
**Failure: Boeing 777 FAUB (Fuselage Automated Upright Build)**
- [Fact] Introduced in 2015 and dropped in November 2019. Boeing struggled to keep robots moving in sync on the inside and outside of the panels — [Fortune/Bloomberg](https://fortune.com/2019/11/14/boeing-humans-robots-777-jet/), [IndustryWeek](https://www.industryweek.com/technology-and-iiot/article/22028586/boeings-humans-step-in-after-robots-fumble-777-jet-assembly)
- [Fact] In the replacement "flex track" method, robots drill the holes and mechanics insert the fasteners. Boeing said it was more reliable and needed less hand work and rework — same sources
- No Boeing technical root-cause paper was found; the sync explanation rests on press reports.

**In service or offered for sale**
- [Fact] Airbus's Hamburg A320 fuselage line opened in 2019 with 20 robots, laser-guided positioning and digital data capture — [Assembly Magazine](https://www.assemblymag.com/articles/95389-airbus-automates-fuselage-assembly), [Airbus](https://www.airbus.com/sites/g/files/jlcbta136/files/b8a0e7fc1da7db4809627e5aa5074cbb_EN-New-A320-structure-assembly-line.pdf)
- [Vendor] Airbus CabinMarker, a 4 kg mobile robot for seat-position marking, was certified for industrial use in December 2025; first two units were due at the Toulouse A321 line in late 2026 — [Airbus, June 2026](https://www.airbus.com/en/newsroom/stories/2026-06-meet-the-versatile-airbus-robot-automating-aircraft-seat-installation). A secondary site reports seat installation time falling from 150 to 30 minutes — [Click Petroleo](https://en.clickpetroleoegas.com.br/airplanes-will-be-made-by-robots-airbus-launches-a-machine-weighing-only-4-kg-that-reduces-seat-installation-time-from-150-to-30-minutes-ach-afch/) (treat as unverified)
- [Vendor] Electroimpact "Collarbot" uses stereo vision to locate, seal, inspect, feed and collar fasteners in confined spaces including rib pockets — [Electroimpact](https://www.electroimpact.com/products/robots/specialtyrobots.aspx). The customer or aircraft was not identified.
- [Vendor] Loop Technology "Bravura": 7 axes, 1,100 mm reach, 5 kg payload, for sealing and inspection in wing boxes. It came from a four-year ATI-funded project with Spirit AeroSystems that ended in September 2022, and was still being shown at JEC 2026 — [CompositesWorld](https://www.compositesworld.com/news/loop-technology-develops-robotic-arm-for-wing-box-inspection), [CompositesWorld products](https://www.compositesworld.com/products/loop-technology-robotic-systems-address-confined-space-inspection-high-deposition-rates). No production use was found.
- [Vendor] Aerospace Sealant Application says its automatic tool sealed a flying A320 horizontal tailplane and that Airbus has started production use — [ASA](https://asa-ss.com/who-we-are/)
- [Vendor] GrayMatter's current aerospace evidence concerns sanding and finishing, not assembly — [The Robot Report](https://www.therobotreport.com/defense-manufacturing-readiness-hinges-autonomous-surface-prep-says-graymatter/)

**In trial**
- [Fact] Airbus bought a UBTech Walker S2 humanoid; Reuters-derived coverage (January 2026) calls it "early concept-testing" — [Aerospace Global News](https://aerospaceglobalnews.com/news/airbus-humanoid-robots-manufacturing-ubtech/), [eWeek](https://www.eweek.com/news/ubtech-airbus-humanoid-robots/)
- [Fact, trade blog] Airbus has since released no task, site or performance data, and Boeing has disclosed no comparable programme — [Fliegerfaust update](https://www.fliegerfaust.com/walker-s2-update-ubtech-airbus-robot-trial/), [Fliegerfaust, Boeing](https://www.fliegerfaust.com/walker-s2-airbus-trial-boeing-update/)

**Being designed out rather than automated**
- [Vendor] Airbus says the Wing of Tomorrow build approach "eradicates in-tank working" — [Airbus, 2022](https://www.airbus.com/en/newsroom/press-releases/2022-07-airbus-completes-assembly-of-first-future-wing-prototype)
- [Fact] The EU Multifunctional Fuselage Demonstrator (MFFD) built an equipped thermoplastic barrel using welding rather than drilled holes, to cut drilling debris and allow systems to be fitted before joining — [Clean Aviation](https://www.clean-aviation.eu/multi-functional-fuselage-demonstrator), [CompositesWorld](https://www.compositesworld.com/articles/assembling-the-multifunctional-fuselage-demonstrator-the-final-welds). One participant network reports about 10% weight reduction and up to 10% cost saving — [Composites United](https://www.composites-united.com/en/new-architecture-for-automated-production-of-the-worlds-largest-thermoplastic-aircraft-fuselage-demonstrated-on-a-11-scale/); other coverage cites a 20% recurring-cost figure as a target, so do not present either as a measured production result.

### Inferences
- Lesson from FAUB: do not depend on two rigid robots staying in sync across a flexible, variable wall. Use local sensing at the joint, work one-sided, or tolerate delay between sides.
- Design change is a competitor. In-tank robots are most valuable for today's A320, 737, 787, A350 and military aircraft, and less so for clean-sheet wings.

### Gaps
- No current figures were found for FAUB's hours, defect rate or cost. No results were found for Broetje or Wilson systems in this pass; their absence here is not evidence that they have nothing relevant.

## Candidate 1: Sealing that proves itself (apply, inspect and certify sealant in one pass)

### Takeaway
Strongest candidate. The 2026 FAA action shows that missing proof of a good seal is itself an airworthiness problem. Robots that dispense sealant exist; no production system was found that also generates accepted evidence of adhesion and coverage.

### Cited Findings
- **Pain.** [Fact] FAA AD 2026-22-05, effective 7 December 2026, requires sealant inspection and adhesion testing in the centre wing fuel tank of certain 787s. The required production visual and adhesion inspections were not documented as done; the stated risk is an ignition source and fuel tank explosion in a lightning strike. About 60 US-registered aircraft are affected — [Federal Register](https://www.federalregister.gov/documents/2026/11/02/2026-22318/airworthiness-directives-the-boeing-company-airplanes), [Flight Brief](https://www.theflightbrief.com/articles/faa-ad-2026-22-05-787-wing-fuel-tank-sealant)
- **Late-fix cost, related but separate issue.** [Fact] A November 2026 FAA proposal on 787-8 wing-skin fasteners lacking cap seals estimates up to 901 work-hours ($76,585) plus up to $162,970 parts, i.e. up to $239,555, for the cap-seal installation action — [Federal Register 2026-23198](https://www.govinfo.gov/content/pkg/FR-2026-11-13/pdf/2026-23198.pdf). This is a worst-case, on-condition retrofit cost, not a factory baseline.
- **Prior art, dispensing.** ASA's automatic tool [Vendor, above]; a Boeing sealant-nozzle patent granted March 2026 per search extract — [US patent](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12239214) (check number and date). Another Boeing patent claims under one minute per fastener for robotic application plus curing — [US 11,167,310](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11167310)
- **Prior art, monitoring.** [Fact] A 2023 paper measures contact force during sealing and checks fillet width and texture by camera; authors conclude that online monitoring is possible — [Springer IJAMT](https://link.springer.com/article/10.1007/s00170-023-11110-z). A systematic review of inspection in robotic sealing also exists — [ResearchGate](https://www.researchgate.net/publication/404587765_Data_technologies_in_robotic_sealing_a_systematic_review_on_inspection_and_quality_control)
- **Alternative route.** [Fact] A US defence programme notes wet-sealant fouling is the leading cause of downtime in automated systems, and develops pre-coated fasteners instead — [SERDP-ESTCP](https://serdp-estcp.mil/projects/details/0c294f12-5fe5-4cf3-aebe-14b4463689e6)

### Inferences
- **Remaining gap:** linking surface preparation, mix, temperature, force, bead geometry and cure state to a non-destructive prediction of adhesion that a quality authority will accept.
- **Why ambiguous:** a bead can look perfect and not be bonded. "Good enough evidence" has no agreed definition, and sealant behaviour drifts with age, humidity and temperature.
- **Newly feasible because:** cheap multi-sensor capture, learned process models, and learned force control allow the process signature, not only the final appearance, to be judged.
- **What to test for 10x:** time from seal to accepted inspection, and escaped defects. Tenfold on lay-down speed is not credible to promise.
- **Already-taken signals:** an Airbus or Boeing process specification accepting in-process data in place of an adhesion test; ASA or Loop offering certified inspection records.

### Gaps
- No public factory data on seal rework rate, hours per wing, or leak rate.

## Candidate 2: Robot crew for closed wing boxes (legacy wings)

### Takeaway
Real, hazardous and still manual, but the most crowded candidate. About 20 years of demonstrators exist. The opening is a multi-task system that enters through existing access holes, moves between bays by itself and finishes the work.

### Cited Findings
- **Pain.** Manual interior fastening persists as of October 2025 — [Machines paper](https://doi.org/10.3390/machines13100952)
- **Prior art.** 2006 Airbus/OC Robotics snake arm did sealing, swaging and inspection in a mock-up rib bay — [Military Aerospace](https://www.militaryaerospace.com/home/article/16722519/snake-arm-robots-give-assembly-and-inspection-access-to-insides-of-aircraft-wings); Fraunhofer's 2014 snake-like wing robot — [Fraunhofer](https://www.fraunhofer.de/en/press/research-news/2014/may/automated-assembly-of-aircraft-wings.html); patents for an inner robot placing sleeves and nuts with an outer robot — [US 8,301,302](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/8301302), [US 9,764,464](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9764464); Collarbot and Bravura (above)
- **Adjacent money.** [Fact, aggregator source] A US Air Force topic seeks a collaborative robot for confined-space inspection in aircraft wings — [HigherGov](https://www.highergov.com/contract-opportunity/collaborative-robotic-systems-for-efficient-confin-af251-d014-sbir-dcc8f/). FLX Solutions reportedly holds a $1.4M Phase II award from June 2025 — [NoAirLab listing](https://www.noairlab.ai/companies/flx-solutions-inc) (no official award record checked)
- **One-sided alternative.** A 2016 SAE paper describes drilling and fastening entirely from one side with structural blind fasteners — [SAE 2016-01-2098](https://saemobilus.sae.org/papers/new-technology-fully-automated-one-side-assembly-2016-01-2098). No evidence of primary-structure production adoption was found.

### Inferences
- **Remaining gap:** no production deployment found of a robot that enters a closed box through standard access holes, crosses ribs unaided, and does collars, sealing, inspection and debris removal in one entry.
- **Why ambiguous:** stiffness and reach conflict at small diameter; a dropped tool becomes debris; the robot needs explosion-safe design if fuel vapour is present; a stuck robot blocks the wing.
- **Newly feasible because:** compact torque-sensing joints, onboard 3D mapping without external tracking, and learned contact control.
- **10x measure:** person-hours inside the tank. This can approach zero even if the robot is slower than a mechanic.
- **Already-taken signals:** an identified aircraft programme using Collarbot or Bravura in closed bays. Ask both vendors early.

### Gaps
- Hours per wing and injury rates were not found in public sources.

## Candidate 3: Wire-harness installation inside the fuselage

### Takeaway
Most technically open candidate. Bench-building of harnesses is being automated; fitting a branched, heavy bundle into a fuselage was found only in planning papers and simulation.

### Cited Findings
- **Baseline, bench routing only.** [Fact] In a dual-arm trial in a production setting, people routed two aircraft harnesses in 2 h 31 min and 1 h 53 min; robots took 3 h 26 min and 3 h 46 min — [Assembly Magazine](https://www.assemblymag.com/articles/99559-robot-assisted-assembly-of-wiring-harnesses-for-airplanes). Robots were slower. (Pairing of times to harnesses is not confirmed.)
- **Closest installation work.** [Fact] Shah and colleagues (about 2018) planned installation of interlinked cables into a fuselage using specifications from an aircraft in production — [ResearchGate](https://www.researchgate.net/publication/324119769_Planning_for_Manipulation_of_Interlinked_Deformable_Linear_Objects_With_Applications_to_Aircraft_Assembly). A later paper plans aircraft cable assembly in narrow cabins — [ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0278612520301552)
- **Other prior art.** ARM Institute "iWired" collaborative harness project — [ARM](https://arminstitute.org/projects/iwired-intelligent-wire-harness-robotically-assembled/). Cellios plans a commercial launch of automated harness making, per 2026 coverage — [Assembly Magazine](https://www.assemblymag.com/articles/100456-machine-vision-technology-enables-automated-wire-harness-assembly)
- **What changed.** [Fact] A 2025-26 paper routes cable through clips on a real robot using reinforcement learning plus vision-language models, generalising from three clips to four and five — [arXiv 2510.19268](https://arxiv.org/html/2510.19268v2). DLO-Lab (June 2026) offers a simulation benchmark for such objects — [arXiv 2606.04206](https://arxiv.org/html/2606.04206v1)

### Inferences
- **Remaining gap:** five clips on a bench versus long, branched bundles, many clamps, bend-radius limits, chafe clearance and human co-workers. No physical demonstration at aircraft scale was found.
- **Why ambiguous:** the harness has effectively unlimited shapes; damage can be invisible; correct slack is often a craft judgement.
- **First build:** a robot that carries, pre-positions and tensions the bundle while a person clamps, then takes over clamping.
- **10x risk:** highest of the set. The only measured data shows robots slower than people. Aim at parallel, overnight and right-first-time work rather than arm speed.
- **Already-taken signals:** a filed Airbus or Boeing trial with physical clamping in a barrel; pre-equipped modules (MFFD) moving the work to a bench.

### Gaps
- No sourced installation hours per aircraft or wiring defect rate. Social-media figures for miles of wiring were rejected as unreliable.

## Candidate 4: Fixtureless joining with active gap control

### Takeaway
Largest potential structural prize, and the hardest to certify. The idea is robots that hold and gently shape large flexible parts so gaps close within limits, with the shim made or dispensed on the spot. Pieces exist; the closed loop was not found in production.

### Cited Findings
- **Pain.** [Fact] The 787 fuselage joins exceeded a flatness limit of 0.005 inch over a 5-inch span; Aviation Week associates about $5.5B in losses with rework and delivery delays — [Aviation Week](https://aviationweek.com/air-transport/new-boeing-787-fix-details-reveal-extent-gap-check-challenge). This is total programme impact, not the cost of shimming.
- [Fact] A 2026 Federal Register document covers 787-8, -9 and -10 for improper shim gaps that may lead to fatigue cracks — [Federal Register, 27 Aug 2026](https://www.federalregister.gov/documents/2026/08/27/2026-17553/airworthiness-directives-the-boeing-company-airplanes)
- **Prior art, prediction.** Machine learning with sparse measurement to predict shim gaps — [arXiv 1711.08861](https://arxiv.org/pdf/1711.08861); Boeing predictive shimming patent — [US 9,599,983](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9599983), and patents warn that large parts may not fit as virtually predicted.
- **Prior art, filling.** Robot-cell gap analysis and filling for large composite parts — [ResearchGate](https://www.researchgate.net/publication/281269383_Tolerance_Adjusted_Bonding_of_Large_CFRP_StructuresAutomated_Gap_Analysis_in_an_Offline_ProgrammedRobot_Assembly_Cell). [Vendor] 3M says its liquid shim saved the A350 wing team thousands of hours — [3M](https://www.3m.com/3M/en_US/aerospace-us/resources/insights-perspectives/full-story/?storyid=44e5b9c2-79ec-409a-99bf-fdcf5cf35b1c)
- **Prior art, fixtureless.** ARM Institute FRAME 2.0, led by Lockheed Martin with USC, Carnegie Mellon and Yaskawa, is moving towards a pilot line — [ARM](https://arminstitute.org/projects/fixtureless-robotic-assembly-and-manufacturing-environment-frame-2-0/). Mobile manipulators with light jigs that compensate for deformation — [Assembly Magazine](https://www.assemblymag.com/articles/97481-autonomous-mobile-manipulators-for-aerospace-assembly). Swarm-assembly developers also exist — [Assembly Magazine](https://www.assemblymag.com/articles/99213-robotic-swarms-will-assemble-large-aerospace-structures)

### Inferences
- **Remaining gap:** combining live measurement, force-limited shaping, residual-stress estimation and shim creation in one loop on a large primary-structure joint.
- **Why ambiguous:** pushing a gap closed hides stress in the part. The true target is an acceptable stress state, not zero gap.
- **Newly feasible because:** fast surrogate structural models can run during assembly, and multi-robot force control is improving.
- **10x measure:** measure-to-shim cycle time, and cost of fixtures per variant. Start with uncrewed aircraft or a secondary-structure panel.
- **Already-taken signals:** FRAME 2.0 results on fuselage or wing-scale joints; an OEM announcing shimless production joins by robotic shaping.

### Gaps
- No public count of shims, hours per aircraft, or current rework rate.

## Candidate 5: Robot that certifies "nothing left behind" before closure

### Takeaway
A clear, repeated failure with a narrow first product, but funded prior art exists. The challenge is proving absence, including behind objects, not merely spotting debris.

### Cited Findings
- **Pain.** [Fact] In February 2020 Boeing found debris in wing fuel tanks of undelivered 737 MAXs; about 35 aircraft had been found with debris at the time of a Reuters report — [Seattle Times](https://www.seattletimes.com/business/boeing-aerospace/boeing-finds-debris-in-wing-fuel-tanks-of-parked-737-maxs-orders-all-to-be-inspected/), [Yahoo/Reuters](https://ca.finance.yahoo.com/news/boeing-finds-debris-fuel-tanks-070912430.html)
- [Fact] KC-46 deliveries were paused in 2019 over debris, and a plastic cap was later found lodged in a tank shut-off valve — [The War Zone](https://www.thedrive.com/the-war-zone/42539/a-plastic-cap-in-a-kc-46-fuel-valve-generates-more-turbulence-for-troubled-tanker)
- **Closest prior art.** ARM Institute "FOD Finder", led by ThoughtForge with Northrop Grumman, Siemens and Airbus as partners per search extract — [ARM 25-01 selections](https://arminstitute.org/news/25-01-selections/); a mobile robot that checks installed aircraft systems and gives workers feedback — [Sensors 2022](https://www.mdpi.com/1424-8220/22/9/3362); robotic debris mapping in ship compartments — [arXiv 2207.00681](https://arxiv.org/pdf/2207.00681)

### Inferences
- **Remaining gap:** a coverage certificate (what was seen, from where, with what chance of missing an item), plus retrieval. No production deployment was found.
- **Why ambiguous:** zero is the only acceptable count, events are rare so training data is thin, and small transparent or same-colour items are hard to see.
- **Newly feasible because:** comparing dense 3D scans with the build model and synthetic defect generation reduce reliance on real examples.
- **10x measure:** missed-item rate in seeded blind trials against human inspectors, and closure time.
- **Already-taken signals:** FOD Finder publishing detection performance or being bought for a line. Partner with or differentiate from it before building.

### Gaps
- Much of the pain evidence dates from 2019-2021. No current incidence rate was found.

## Candidate 6: Roaming robot for out-of-sequence and rework tasks

### Takeaway
The most ambiguous and out-of-the-box candidate. Existing automation handles planned, repeated work; this one would take on unplanned leftover jobs inside a partly finished aircraft. The business case is attractive, but the evidence of feasibility is thin.

### Cited Findings
- **Pain.** Boeing treats traveled work as a gate on production rate and reported 40% rework improvement (links above). An example of rework exposure: more than 900 fasteners per aircraft were reported tightened from the wrong side on some undelivered 787s in 2024 — [CNBC/Reuters](https://www.cnbc.com/2024/06/13/boeing-investigates-quality-problem-on-undelivered-787s-reuters-sources-say.html), [FlightGlobal](https://www.flightglobal.com/airframers/new-production-hitch-prompts-boeing-to-inspect-fasteners-on-undelivered-787s/158774.article)
- **Closest prior art.** Airbus/UBTech humanoid concept test (above). In December 2026 it was reported that a US Air Force depot will get Digit humanoids for aircraft inspection, not repair — [Air & Space Forces](https://www.airandspaceforces.com/robins-air-force-depot-humanoid-robots-faster-aircraft-inspections/)
- **Failure detection.** Research covers predicting robotic aircraft fastener-assembly failures from imbalanced data — [arXiv 2505.03917](https://arxiv.org/pdf/2505.03917)

### Inferences
- **Remaining gap:** a system that reads a nonconformance record, reaches the spot, confirms the condition, performs one approved repair and writes the record. No production deployment was found.
- **Why ambiguous:** every job differs; the approved method may need engineering sign-off; the robot must not create a new defect.
- **Newly feasible because:** language models can turn records into proposed steps and general manipulation models can adapt skills. The plan should still be limited to approved steps and human release.
- **First build:** one job family, such as reaching, checking and re-tightening accessible fasteners, with a person approving.
- **10x measure:** days from defect found to defect closed, not minutes of wrench time.
- **Already-taken signals:** Airbus publishing a task-level humanoid scorecard; a Boeing equivalent.

### Gaps
- No public breakdown of rework hours by job type. This decides whether the concept works.

## Candidate 7: Tubing, insulation blankets and cabin systems installation

### Takeaway
Genuine white space on searched evidence, but the weakest pain data. Treat as an exploratory study, not a build commitment.

### Cited Findings
- **Pain and constraint.** [Patent] Aircraft systems are usually attached to the fuselage by devices passing through insulation blankets, creating thermal and acoustic bridges — [US 9,010,687](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9010687)
- **Prior art, cabin.** The EU ACCLAIM project built a full-scale demonstrator for automated cabin lining and overhead bin installation, using brackets redesigned to self-lock (2021) — [Fraunhofer IFAM](https://www.ifam.fraunhofer.de/content/dam/ifam/en/documents/Press_Releases/Fraunhofer_IFAM_Project_ACCLAIM.pdf)
- **Prior art, structure.** DLR's MFFD cobot aligned itself by scanning stringers and frames, removing manual measurement — [DLR Magazine](https://www.dlr.de/en/media/publications/magazines/all-digital-magazines/dlrmagazine-175/farewell-aluminium)
- **What changed.** A late-2026 paper addresses robotic routing of hoses and tubing with learned models — [arXiv 2612.11634](https://arxiv.org/pdf/2612.11634)

### Inferences
- **Remaining gap:** no robotic blanket-fitting or on-aircraft hydraulic coupling demonstration surfaced. One search per topic was run, so this is weak evidence of absence.
- **Why ambiguous:** blankets are floppy and must overlap correctly; tubes must mate without preload; leaks show up late.
- **Best route:** redesign brackets and connectors with the robot, as ACCLAIM did.
- **Already-taken signals:** search Airbus, Diehl Aviation, Safran Cabin and Boeing patents before any spending.

### Gaps
- No sourced hours, leak rates or rework rates.

## Overall ranking and what the reader should ask next

### Takeaway
Start with Candidate 1, sharing sensing and access hardware with Candidate 5. Keep Candidate 3 or 6 as the higher-risk research bet.

### Cited Findings
- The ranking uses only the evidence cited above; no external ranking was found.

### Inferences
| Rank | Candidate | Pain evidence | Openness | Main threat |
|---|---|---|---|---|
| 1 | Self-proving sealing | Strong, Nov 2026 regulator | Medium-high | Pre-coated fasteners; ASA, Loop |
| 2 | "Nothing left behind" closure check | Strong but 2019-21 | Medium | FOD Finder |
| 3 | Fixtureless joining with gap control | Strong (787) | Medium | FRAME 2.0; certification |
| 4 | Harness installation | Moderate | High | Robots slower today; pre-equipped modules |
| 5 | Roaming rework robot | Moderate | High | Job variety; humanoid vendors |
| 6 | Closed wing-box crew | Strong | Low-medium | Collarbot, Bravura; wings redesigned to avoid it |
| 7 | Tubing, blankets, cabin systems | Weak | High (thinly searched) | Unproven business case |

- No source supports a proven 10x gain for any candidate. Treat 10x as a test target on one narrow measure (inspection release time, tank entries, days to close a defect).
- Questions for the user: Is there an OEM or tier-1 partner giving access to real structure and work-order data? Commercial, defence or uncrewed aircraft? New design or existing production? What budget and time to first demonstration?

### Gaps
- Full-text verification, a formal patent search and vendor calls are all still needed before calling any concept novel.
