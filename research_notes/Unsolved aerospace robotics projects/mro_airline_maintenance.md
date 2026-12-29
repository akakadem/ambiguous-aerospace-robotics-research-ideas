# Unsolved robotics problems in aircraft MRO and airline maintenance (as of late December 2026)

**Evidence quality note.** Direct page fetches were blocked by this session's network policy (e.g. aviationweek.com, oliverwyman.com, mdpi.com, airandspaceforces.com). All findings come from search-engine extracts of the linked pages, not full reads. Check any number against the linked original before quoting it externally.
Labels: **[F]** = reported fact from official, academic or trade source; **[V]** = vendor/company claim; **[I]** = my inference. Prior-art checks were single- or few-query web searches, not patent or freedom-to-operate searches. "No production deployment found" means exactly that.

## 1. Which tasks consume the most hours, turnaround time or cost, and remain manual?

### Takeaway
The two best-evidenced pain points are engine shop turnaround (180-200+ days for many narrowbody operators, against a 30-60 day norm) and a technician deficit projected in the tens of thousands. Airframe access work is a large, poorly measured labour block. Parts availability, not labour, is the top-cited engine turnaround cause, so a robot that only works faster will not fix turnaround by itself.

### Cited Findings
**Market and engine turnaround**
- [F] Oliver Wyman's 2026 forecast puts the MRO market at $139.6B, growing 3.3% a year to 2036 — [Oliver Wyman 2026-2036 forecast](https://www.oliverwyman.com/content/dam/ow/en/documents/2026/global-fleet-and-mro-market-forecast-2026-2036.pdf)
- [F] IATA/Oliver Wyman: engine shop visits rose from an industry standard of 30-60 days to upward of 300 days in some cases — [IATA/OW supply chain report](https://www.iata.org/contentassets/85b59d951fc04c1c83fa2aab47824300/reviving-the-commercial-aircraft-supply-chain.pdf)
- [F, secondary report of the survey] Oliver Wyman's April 2026 survey: narrowbody engine turnaround of 180-200 days or more for many operators; more than half of respondents expect no improvement within three years; 80% named piece-part availability as the top issue, ahead of labour — [Boston Warwick](https://www.bostonwarwick.com/blog/engine-mro-who-owns-the-queue-september-2026/); survey original: [Oliver Wyman MRO survey 2026](https://www.oliverwyman.com/content/dam/ow/en/documents/2026/mro-survey-2026.pdf)
- [F] Recovery signal: Pratt & Whitney GTF turnaround reportedly fell 23% in Q2 2026 — [Boston Warwick](https://www.bostonwarwick.com/blog/engine-mro-who-owns-the-queue-september-2026/). JetBlue said some Pratt engines still take 200-300 days — [BNN Bloomberg, Aug 2026](https://www.bnnbloomberg.ca/business/company-news/2026/08/14/airlines-get-grounded-jets-flying-again-but-engine-bills-linger/)

**Labour**
- [F] Boeing 2026 outlook: 728,000 new maintenance technicians needed worldwide 2026-2045; about two-thirds of personnel demand is replacement of leavers — [Boeing PTO 2026](https://www.boeing.com/content/dam/boeing/v2/products/pilot-technician-outlook/pdf/2026-pto-download.pdf)
- [F] North American maintenance workforce deficit (including business aviation) projected at 54,500 technicians in 2027 and over 87,000 by 2036 — [AIN, 22 Dec 2026](https://www.ainonline.com/aviation-news/general-aviation/2026-12-22/mechanic-shortfall-could-outstrip-pilot-gap-2027)
- [F] Counter-signal: the FAA issued a record 11,103 mechanic certificates in 2025, up 23.2% — [General Aviation News](https://generalaviationnews.com/2026/10/15/aviation-mechanic-certificates-reach-record-high-in-2025/). The 2025 ATEC report expected the certificated-mechanic gap to narrow to 7% (10,000 people) by 2035 — [General Aviation News 2025](https://generalaviationnews.com/2025/10/15/mechanic-shortage-expected-to-continue-at-least-through-2035/). These forecasts use different scopes; do not combine them.

**Airframe heavy check**
- [F, dated] Aircraft Commerce: A320-family access work about 1,200 man-hours per heavy check, at least 500 of them only to remove and refit main interior items — [Aircraft Commerce A320 guide, issue 44](https://www.aircraft-commerce.com/wp-content/uploads/aircraft-commerce-docs/Aircraft%20guides/A320%20FAMILY/ISSUE%2044-A320%20MTCE.pdf) (search extract blended several issues; confirm which one holds the figure)
- [F, dated] 737NG non-routine work reaches a 1.0 ratio to routine by the C5 check, with about 2,500-3,400 non-routine man-hours on the heaviest C5/C7 checks — [Aircraft Commerce issue 70, 2010](https://www.aircraft-commerce.com/wp-content/uploads/aircraft-commerce-docs/Aircraft%20guides/737NG-600-700-800-900/ISSUE70_737NG_MTCE.pdf)
- [F] Manufacturer planning man-hours can exclude access; for the 777 they cover inspection time only — [Aircraft Commerce](https://www.aircraft-commerce.com/wp-content/uploads/aircraft-commerce-docs/Maintenance/2016/104_MTCE_A.pdf)
- [F] A lean programme at FedEx cut C-check hours from 32,715 to 21,535 — [Lean Enterprise Institute](https://lean.org/?p=11744). Process change alone can deliver about a third, which is the benchmark a robot must beat.

**Aircraft-on-ground cost**
- [V/secondary, weak] $10,000-$150,000 per hour is widely attributed to Boeing, but another source gives the same range per day. No primary was found — [ActionStreamer](https://actionstreamer.com/blog/five-minutes-that-cost-airlines-millions-the-hidden-cost-of-waiting-for-an-expert), [AOG Today](https://aog.today/blog/the-real-cost-of-a-3-day-aog-nobody-shows-you-this-bill). **Recommend not using it as a headline.**
- [Secondary] Short-term lease for some newer engines above $6,500/day, against about $5,000 in 2022-23, attributed to Reuters — [AOG Today](https://aog.today/blog/the-real-cost-of-a-3-day-aog-nobody-shows-you-this-bill) (attribution to this page not individually confirmed)

### Inferences
- [I] Tasks sorted by where new robotics is most open: contact-rich work in unknown condition (seized fasteners, sealant, wire bundles, bonded joints) is open. External visual inspection, paint and clean-part assembly are not.
- [I] Because parts availability dominates engine turnaround, the stronger engine business case is **saving parts from teardown damage and scrap**, not teardown minutes.
- [I] 10x is plausible on a sub-task (touch labour, human entries into a tank, setup hours). It is not plausible on whole-check or whole-shop-visit turnaround from one robot. State targets at task level.

### Gaps
- No current, public breakdown of heavy-check hours by task (access, cleaning, inspection, rectification) was found. Aircraft Commerce data is 1999-2017. The team needs a partner's work-package data.
- No public figure for engine disassembly hours as a share of shop visit, wheel/brake change hours, lubrication hours or wiring inspection hours.

## 2. Who is active, what is already taken, and what is still unsolved?

### Takeaway
External visual inspection, painting/paint removal, clean-side engine assembly, induction photography and parts delivery already have products or production users. ST Engineering, with Singapore's A*STAR and National Robotics Programme, is openly trialling physical AI on complex, unstructured MRO tasks. It is the nearest competitor to the whole idea space.

### Cited Findings
**Crowded: avoid as a "novel" project**
- [F] Drone inspection: Airbus cleared Donecle and Mainblades for A320-family inspections; Boeing added drone inspection to the 737 maintenance manual; Delta has FAA authorisation across its fleet and United a narrower one — [Aviation Week](https://aviationweek.com/mro/emerging-technologies/aircraft-inspections-drones-accelerate-toward-next-evolution). Donecle raised EUR 10M in April 2026 — [DroneLife](https://dronelife.com/2026/04/16/donecle-raises-e10-million-to-expand-drone-based-aircraft-inspection-platform/)
- [V] Pratt & Whitney Eagle Services Asia: a cobot takes 200-300 induction photos with 90% fewer man-hours; robots stack rotors and install the core; the two-year output gain was 40% — [AIN, Feb 2026](https://www.ainonline.com/aviation-news/air-transport/2026-02-02/pratts-eagle-services-asia-engine-mro-leverages-automation), [FlightGlobal](https://www.flightglobal.com/engines/pratts-eagle-services-asia-boosts-maintenance-output-by-40-in-two-years/166156.article). The robots described are for **assembly and photography**, not teardown. Reported percentages vary by outlet.
- [F] GE Aerospace: robots with white-light scanners inspect high-pressure turbine disks — [GE Aerospace](https://www.geaerospace.com/news/articles/dance-white-light-robots-closer-look-newest-inspection-technology-mro). Its Singapore lab is training a robot to blend CFM56 compressor blades **in the shop** — [Interesting Engineering](https://interestingengineering.com/ai-robotics/ge-aerospace-robots-jet-engine-repair)
- [V] Wilder Systems lists drilling, defastening, paint strip, repaint, non-destructive inspection and washing, with Piper and the US Air Force as customers — [Wilder product page](https://wsrobots.com/product), [Wilder](https://wsrobots.com/)

**Moving into the space**
- [F] ST Engineering opened its S$170M Changi Creek hangar on 9 Oct 2026. With A*STAR and the National Robotics Programme it is **testing** embodied/physical AI for complex, unstructured MRO tasks — [Singapore government speech](https://www.meti.gov.sg/newsroom/speech-by-deputy-prime-minister-and-minister-for-energy--trade-and-industry--trade--gan-kim-yong-at-the-st-engineering-changi-creek-facility-opening-ceremony/), [Aviation Week](https://aviationweek.com/mro/aircraft-propulsion/st-engineering-opens-changi-creek-mro-hangar-new-tech-testbed). Robots retrieving parts are expected to save about 7,800 man-hours a year [V].
- [F] Warner Robins depot: Asylon and Agility won a contract to add the Digit humanoid as "hands" beside inspection drones and ground robots. Specific tasks and aircraft are undisclosed — [Air & Space Forces](https://www.airandspaceforces.com/robins-air-force-depot-humanoid-robots-faster-aircraft-inspections/)
- [F] Pilatus is testing Hexagon's Aeon humanoid on a PC-24 component-group inspection in production — [AIN, 25 Nov 2026](https://www.ainonline.com/aviation-news/business-aviation/2026-11-25/pilatus-tests-humanoid-robot-symbolic-project)

**Announced early, no evidence of service entry found**
- [F] Rolls-Royce/Nottingham remote bore-blending robot: technology readiness level 5 and tested on full-scale engines in 2018, with production then expected "within a few years" — [FlightGlobal 2018](https://www.flightglobal.com/mro/farnborough-rolls-foresees-boreblending-robot-within-few-years/128961.article). No later confirmation found.
- [F] FLARE paired snake robots for thermal barrier coating patch repair — [Nottingham](https://www.nottingham.ac.uk/engineering/research/impact/research-impact-success-stories/robots.aspx). A later undated report says material-addition repair was tested on a real engine in a laboratory — [aviator.aero](https://newsroom.aviator.aero/rolls-royce-intelligentengine-takes-further-strides-forward)
- [F] GE Sensiworm: inspection-first soft robot measuring coating thickness; repair was still "developing" — [Aviation Week](https://aviationweek.com/mro/emerging-technologies/ge-develops-worm-inspired-robot-wing-engine-inspections). No 2025-26 deployment report found.

### Inferences
- [I] The recurring pattern is impressive demonstrators (2018 bore-blending, CAIRE) that did not visibly reach routine service. That suggests approval, access and economics are the binding constraints, not robot motion. A new team should attack evidence and approval first.

### Gaps
- Nothing useful found for 2025-26 on Rollerkey, SIA Engineering, HAECO, Air France-KLM robotics, Aerones (aviation), Xyrec, Near Earth Autonomy, Gecko in airframe MRO, or current status of Invert Robotics. This is absence of evidence from a few queries, not evidence of absence.

## 3. Candidate projects: prior art, gap, difficulty, enabling technology, baseline, approval route, "already taken" test

### Takeaway
Eight candidates follow, ranked by my judgement of pain, novelty and testability by an outside team. The strongest three are (1) seized-fastener engine teardown, (2) access open/close with a per-fastener record, and (3) no-entry fuel-tank sealant repair. Candidates 4 and 8 have the most prior art; candidate 5 has the hardest approval problem.

### Cited Findings

**C1. Gentle teardown of hot-section engine modules with seized fasteners**
- [F] Pain: hot-section (combustor, high-pressure turbine) fasteners seize and loosening torque becomes unpredictable; excess torque can shear heads or cold-welded nuts — [Procedia CIRP 2024](https://www.sciencedirect.com/science/article/pii/S2212827124007686), [Univ. Hannover repository](https://repo.uni-hannover.de/server/api/core/bitstreams/3164144e-e494-45db-b815-e25eba21fc9c/content)
- [F] Closest prior art: a piezo-vibration loosening tool that adapts to measured torque, with a learned controller — [Procedia CIRP 2025](https://www.sciencedirect.com/science/article/pii/S2212827125008121). Specimen and real-engine tests in this paper series reported torque reductions up to 20%. It is described as hand-operated.
- [F] Turnaround baseline: see section 1. No robotic teardown deployment found; Pratt's reported automation is assembly and photography.
- Gap [I]: perceive fastener condition, choose a method (vibration, heat, penetrant, cut), react to stick-slip, and stop before damaging a reusable flange, across mixed engine configurations.
- Why newly feasible [I]: force-aware learned manipulation, recovery from failed attempts, and cheap logging of every torque-angle curve. Language-agent disassembly planning exists for other products — [UNMAKE, arXiv](https://arxiv.org/pdf/2611.41012)
- Approval route [I]: comparatively favourable. It is shop-floor, off-aircraft, and removed fasteners are often discarded. Work stays under the engine manual, with the tool qualified under the repair station's equipment equivalency process.
- Already taken if: GE, Safran, Pratt, MTU, Rolls-Royce or Lufthansa Technik shows a robot removing service-run hot-section fasteners at production rate, or Hannover's tool ships on a robot.

**C2. Autonomous access open/close with a digital identity for every fastener**
- [F, dated] Baseline: about 1,200 access man-hours per A320 heavy check (section 1).
- [F] Prior art: Warner Robins' 1990s Automated Aircraft Rework System workcell removed fasteners and fitted skin panels, and the paper already treated damaged fasteners as an exception — [NASA/AIAA 1994](https://ntrs.nasa.gov/api/citations/19940026069/downloads/19940026069.pdf?attachment=true). Wilder Systems holds US11995056B2 (2024), covering a fastener table in aircraft coordinates and repeat robot fastener jobs — [Google Patents](https://patents.google.com/patent/US11995056). Wilder also sells Air Force defastening [V]. **This patent needs a freedom-to-operate review before design freeze.**
- Gap [I]: a mobile robot that enters an ordinary hangar and handles mixed, painted-over, stripped or stuck fasteners overhead; removes, bags and tracks panels; then **closes** them (sealant, torque, missing-fastener proof) beside people. Wilder's public claims centre on structural defastening for repair, not the full open-and-close loop on line aircraft.
- Why hard [I]: long-tail fastener state, flexible panels, overhead reach, foreign-object control, and shared space with 20+ mechanics.
- Approval route [I]: closing panels is maintenance, so an authorised person must inspect and sign. Removal of non-structural panels is the lowest-risk entry step.
- Already taken if: Wilder, ST Engineering or the Digit/Robins programme shows unassisted open **and** close on several aircraft types.

**C3. No-entry fuel tank inspection, sealant removal and reseal**
- [F] Pain: qualified staff enter tanks in respiratory protection, exposed to toxic substances and flammable material with poor mobility — [DLR, Aerospace 2025](https://elib.dlr.de/213114/1/aerospace-12-00156.pdf)
- [F] Prior art (inspection): DLR teleoperation and motion planning (2025); a ~70 mm tracked snake robot for fighter wings — [SAE 2022](https://saemobilus.sae.org/content/2022-01-0042); Cranfield/BAE prototype 2017-21 — [Cranfield](https://www.cranfield.ac.uk/research-projects/development-of-an-inspection-system-for-confined-space-in-aircraft-fuel-tanks)
- [F] Prior art (sealant): Hong Kong's ASRC described a small arm through the manhole to remove sealant and inspect, saying sealant comes off about every six years to check structure — [ASRC newsletter 2020](https://www.asrc.hk/pdf/newsletter/PUB_ASRC%20Newsletter_JAN-MAR_2020_v2.pdf). Status unknown. Production-side automated sealant application is patented — [US 9987795](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9987795)
- Gap [I]: no deployment found that does the full loop (find leak, strip sealant without scratching the structure, prepare, reseal, leak-check) past rib bays with no person inside.
- Why hard [I]: explosive-atmosphere rating limits power and motors; no positioning signal; leaks appear far from their source; soft sealant beside fatigue-critical metal.
- Research framing: requirements paper lists locomotion, explosion-safe materials/power, and sensors with defect assessment as the three challenges — [PHM Society](https://papers.phmsociety.org/index.php/phme/article/view/2851)
- Approval route [I]: sealant repair follows the structural repair and maintenance manuals. New process parameters need approved data. Explosive-atmosphere equipment certification is separate from aviation approval. Start with a drained, vented, purged tank.
- Already taken if: ASRC/HAECO, DLR/Lufthansa Technik or a military depot publishes in-service sealant work.

**C4. On-wing engine repair that measures and proves its own result**
- [F] Prior art is strong: Rolls-Royce/Nottingham bore-blending (TRL 5, 2018) with a peer-level paper on a compressor rig — [Alatorre 2019](https://nottingham-repository.worktribe.com/preview/3422259/Alatorre%20et%20al%202019%20Remote%20Boreblending.pdf); FLARE; manual powered blending scopes are sold for on-wing use — [Richard Wolf](https://www.ndt-instruments.com/product/richard-wolf-blending-scope-tbs/)
- [F] GE says an AI-assisted borescope system finds cracks and missing coating — [Aviation Week](https://aviationweek.com/mro/aircraft-propulsion/ge-accelerates-aftermarket-technology)
- Gap [I]: prior work is teleoperated or a lab demonstration. Unresolved is the autonomous chain: measure damage in 3D through a port, compute an in-limits blend, cut, re-measure, catch the debris, and issue an engineering record.
- Why hard [I]: millimetre-scale tools, compliant arms, moving datum, lost-tool risk in a live engine, and engine-maker-owned limits.
- Baseline: no sourced cost per avoided removal. Use shop-visit turnaround only as context.
- Approval route [I]: practically needs the engine maker's manual or a delegated design approval. Outsiders should partner or licence. Weakest for an independent start-up.
- Already taken if: Rolls-Royce or GE lists robotic blending or coating patch in an engine manual or service catalogue.

**C5. Bonded composite repair with evidence of bond strength**
- [F] Pain/rule: FAA policy and EASA memo cap critical bonded repairs at the smaller of the substantiated size and the size at which limit load is still carried with the bond failed — [FAA media 34386](https://www.faa.gov/media/34386), [EASA CM-S-005 proposed](https://www.easa.europa.eu/sites/default/files/dfu/EASA%20Proposed%20CM-S-005%20Issue%2001_Bonded%20Repair%20Size%20Limits%20iaw%20CS%202x%20603%20and%20AMC%2020-29_PUBL_Rev%201.pdf). The stated reason is that inspection does not reliably find weak bonds. EASA's 2025 workshop still presents the limit as current — [EASA 2025](https://www.easa.europa.eu/sites/default/files/dfu/2.3_EASA_Rotorcraft_Structures_Workshop_2025_-_Composite_Materials_v3.3_for_publication.pdf)
- [V] Prior art: Lufthansa Technik CAIRE, a suction-mounted mobile robot tested on real aircraft for scarfs up to 1 m2 — [Lufthansa Technik](https://www.lufthansa-technik.com/en/caire-repair-robot); claimed 60% scarfing efficiency gain; portable US systems also exist — [CompositesWorld](https://www.compositesworld.com/articles/moving-toward-portable-digitized-composite-part-repair)
- Gap [I]: scarfing is largely demonstrated. What is unsolved is showing that a specific cured bond is strong. The novel project is a robot that controls and records every variable (surface chemistry, roughness, humidity, temperature, pressure) and performs a local proof test, building a statistical case.
- Why ambiguous [I]: nobody yet has an agreed definition of sufficient evidence. The deliverable is as much a certification argument as a machine.
- Approval route: AC 20-107B / AMC 20-29 plus approved repair data. The Part 145 station cannot approve this alone [I].
- Already taken if: an authority accepts process-signature evidence to exceed the size limit. None found.

**C6. Hidden-wiring robot that parts, inspects and cleans bundles**
- [F] Pain: FAA AC 25-27A says contamination can degrade wiring and prevent an effective visual inspection. It names lint, metal shavings and fluids, and sets up cleaning and inspection tasks from zonal analysis — [FAA AC 25-27A](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-27A.pdf)
- [F] Prior art: robot-acquired 3D checking of routing and bend radius around an engine — [Dolives, SPIE profile](https://ebooks.spiedigitallibrary.org/profile/Benoit.Dolives-4195557); embedded-sensor smart harness proposal — [SAE 2026](https://saemobilus.sae.org/papers/electric-health-monitoring-wiring-e-wiring-aircraft-2026-26-0785); a mobile harness anomaly patent — [US 12576986](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12576986)
- Gap [I]: prior work looks at bundles. No deployment found that reaches behind panels, gently moves bundles to see clamp and chafe points, removes lint and records before/after.
- Why hard [I]: deformable objects, aged brittle insulation, thin tool access, and the risk that the robot causes the damage. That makes "do no harm" force limits the first research question.
- Newly feasible [I]: tactile sensing, deformable-object learning, slim continuum arms, vision-language models comparing against drawings.
- Baseline: none found; must be measured. **Pain is evidenced qualitatively only.**
- Approval route [I]: enters as a supplementary inspection aid; cleaning is under the existing manual.
- Already taken if: a major MRO or defence depot shows manipulation (not just imaging) of installed harnesses.

**C7. Overnight wheel and brake change by mobile manipulator**
- [F] No aircraft wheel-change robot or prototype surfaced in two searches. Nearest is automotive: Manatop's MANI1, with tests planned Q1 2027 and a target under 15 minutes per wheel — [Profi Werkstatt](https://www.profi-werkstatt.net/en/news/changing-wheels-without-lugging-them-around-robot-supposed-take-over-heavy-work-250066.html)
- Gap [I]: approach at a wet, dark gate; align a heavy wheel onto axle and brake keys; protect axle threads and pressure sensors; torque in the prescribed rotate-and-seat sequence; fit locking devices; record it all.
- Why ambiguous [I]: mechanically simplest here, but economics are unclear because the task is short and spread over many stations. A shared base also doing tyre pressure, brake wear, lubrication and oil checks may be needed to pay back.
- Baseline: no sourced hours or injury data found.
- Approval route [I]: safety-critical task. A mechanic inspects and signs; expect independent inspection of torque and locking.
- Already taken if: military flight-line programmes (not searched in depth) or ground-equipment makers have fielded one. Search defence small-business awards next.

**C8. Piece-part inspection-to-disposition cell**
- [F] Pain: piece-part availability is the top engine constraint (section 1); manual fluorescent penetrant reading is described as slow, error-prone and inconsistent — [US 10054552](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10054552)
- [F] Prior art: AI on blade penetrant images reached 93.3% average detection accuracy on a test set, with four defect types — [J. Intelligent Manufacturing](https://link.springer.com/article/10.1007/s10845-025-02677-3); a paper on blades reports multi-robot prototypes but no model implemented in an MRO — [ResearchGate 2025](https://www.researchgate.net/publication/389965117_Development_of_Digital_NDT_Methodology_Data_Augmentation_for_Automated_Fluorescent_Penetrant_Inspection_of_Aircraft_Engine_Blades)
- Gap [I]: high-mix handling, bounce-back processing (wipe and redevelop), fusing penetrant with 3D scan and history, and recommending serviceable, repair or scrap with calibrated uncertainty. Test-set accuracy is not probability of detection, which is what approval needs.
- Why hard [I]: missed cracks are rare and catastrophic, so evidence needs many real cracked parts.
- Approval route: human makes the final determination under the current FAA draft (section 4).
- Already taken if: GE extends its disk robots to autonomous disposition, or an MRO publishes approved probability-of-detection results.
- Novelty is **medium**: many teams are working on it.

### Inferences
**My ranking (judgement, 1-5, not sourced)**

| Rank | Candidate | Pain evidence | Novelty | Outsider can test | Approval ease | 10x target that is honest |
|---|---|---|---|---|---|---|
| 1 | C1 Seized-fastener teardown | 4 | 4 | 5 (scrap modules) | 4 | 10x fewer damaged parts per module |
| 2 | C3 No-entry fuel tank | 4 | 4 | 4 (scrap wing box) | 3 | ~10x fewer human tank-entry hours |
| 3 | C2 Access open/close | 4 | 3 (Wilder patent) | 5 (retired fuselage) | 3 | up to 10x less touch labour on suited panels |
| 4 | C6 Hidden wiring | 2 | 5 | 5 | 3 | zones inspected without disturbance |
| 5 | C5 Bond evidence | 4 | 4 | 3 | 1 | larger permitted repairs, not speed |
| 6 | C7 Wheel/brake | 1 | 4 | 4 | 2 | touch labour only |
| 7 | C8 Part disposition | 4 | 2 | 3 | 2 | inspector minutes per part |
| 8 | C4 On-wing repair | 3 | 2 | 1 | 1 | avoided removals |

- [I] First kill-tests: **C1** 50 service-run seized fasteners, compare damage rate to a mechanic. **C2** 200 mixed aged panel screws overhead on a retired fuselage, count human rescues. **C3** strip sealant in a rib bay through one access hole, measure scratches. **C6** move aged scrap harness bundles, electrically test for new damage.
- [I] C1 and C2 share a core skill: a force-aware fastener policy with recovery. One platform could serve both, with C1 (indoor, fixed, no flight-line people) first.
- [I] Considered and dropped as crowded or thinly evidenced here: external drone inspection, paint strip/paint, rotor stacking, parts delivery. **Landing gear corrosion blending** is a reserve idea: automated grinding of pitting on components, including landing gear parts, exists in research — [ResearchGate](https://www.researchgate.net/publication/371044235_Automated_Grinding_for_Surface_Defect_Removal_on_Aircraft_Components); no production use found. **Cabin strip-out** is folded into C2 since it is about 500 of the 1,200 access hours.

### Gaps
- No systematic patent search beyond Wilder's. No check of US defence small-business awards, Chinese-language sources or internal engine-maker programmes, all likely places for hidden prior art.
- No sourced hours or costs for C4, C6 or C7.

## 4. What is the regulatory route, and what changed in 2026?

### Takeaway
US policy opened up in late 2026: the FAA is drafting guidance that allows drones, robots and remote tools to **supplement** inspection, but keeps the final determination with a qualified person. Design any project as robot-does, human-decides.

### Cited Findings
- [F] FAA draft guidance on drones, robotics and remote technology is open for comment to 29 January (2027). Final determinations must be made by qualified people; some checks, such as cable tension and excessive play, may still need hands — [AVweb](https://avweb.com/aviation-news/faa-guidance-for-remote-aircraft-inspectio/), [AviGo](https://avi-go.com/news/articles/591c2b41d73f3b08e471cab877543453). AviGo describes it as ruling out fully autonomous or AI-based inspection approval. The FAA-hosted draft is "Remote Technology in Aircraft Maintenance", AC 21-RTAM — [FAA draft](https://www.faa.gov/aircraft/draft_docs/afs_ac/AC_21-RTAM_Coord_Copy.pdf) (my search did not confirm these are the same document)
- [F] An October 2026 article says the FAA moved from effectively disallowing remote technology in maintenance to allowing it within limits. It does not replace required inspection methods or non-destructive testing unless approved programmes or data say so — [The Flight Brief](https://www.theflightbrief.com/articles/faa-opens-door-remote-aircraft-maintenance)
- [F] A final rule of 10 Nov 2026 amends 14 CFR 145.109 (equipment, materials and data), effective 11 Jan 2027 — [Federal Register](https://www.federalregister.gov/documents/2026/11/10/2026-22953/inspection-programs-for-single-engine-turbine-powered-airplanes-and-unmanned-aircraft-and). Full text not read.
- [V/secondary] EASA's AI roadmap is said not to foresee fully autonomous inspection decisions without human oversight before 2035 — reported by [a trade/vendor source in this search set](https://oxmaint.com/industries/aviation-management/robotics-drone-inspections-aviation-aircraft-maintenance); page attribution and claim need checking against EASA.

### Inferences
- [I] General route, from regulatory background knowledge rather than a source read here. US: Part 43 performance rules, Part 145 station with equipment shown equivalent, FAA-approved data for major repairs, certificated person returns to service. EU: Part-145 tooling and data requirements, Part-21 approval for repair design, certifying staff release.
- [I] Easiest-first order: off-aircraft teardown (C1), non-structural panel removal (C2), assisted inspection (C6), tank work under existing manual (C3), wheel/brake (C7), part disposition (C8), engine on-wing repair (C4), larger bonded repairs (C5).

### Gaps
- No EASA-specific rule or guidance on robots physically performing maintenance was found.
- Obtain a regulator pre-meeting before relying on the draft FAA circular, which may change after comments.
