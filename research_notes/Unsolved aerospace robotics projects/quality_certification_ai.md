# Unsolved robotics problems in aerospace quality, inspection/NDT and certification, plus robot-AI capability (to 29 Dec 2026)

**How to read these notes**
- Labels: [FACT] = regulator, investigator, standards body or paper; [VENDOR] = company's own number; [INFERENCE] = researcher's reasoning, unsourced.
- **Access limit:** direct page fetching was blocked by the session network. All findings come from search-tool summaries/excerpts of the linked pages, NOT full-document reading. Treat paraphrases as paraphrases; do not present them as verbatim quotes. Regulatory wording and headline numbers should be opened and checked before publication.
- Prior-art checks were web searches, not a patent or freedom-to-operate search. "No production deployment found" means only that.

## 1. What quality work is manual, slow or weak, and what did the 737 MAX 9 door plug reveal?

### Takeaway
The door plug failure was not a missed defect but missed *work*: nobody recorded that the plug was opened, so no inspection was triggered. Elsewhere the weak points are human interpretation of penetrant, bond strength that NDT cannot confirm, missing/hidden hardware, and paperwork-heavy first article and nonconformance flows.

### Cited Findings
**Door plug (Alaska 1282)**
- [FACT] NTSB (24 June 2025) attributed the blowout to Boeing's inadequate training, guidance and oversight; FAA oversight was also cited — [NTSB release](https://www.ntsb.gov/news/press-releases/pages/nr20250624.aspx); full report [AIR-25-04](https://www.ntsb.gov/investigations/AccidentReports/Reports/AIR2504.pdf)
- [FACT] Workers opened the plug (Renton, 18 Sept 2023, for rivet repair) without generating the removal record required by Boeing's parts-removal instruction; it was closed without bolts secured, and no QA inspection of the closure happened — [Manufacturing Dive](https://www.manufacturingdive.com/news/boeing-faa-inadequate-training-oversight-737-max-doorplug-blowout-ntsb/752872/); [Flying](https://www.flyingmag.com/ntsb-releases-final-report-on-alaska-door-plug-failure/)
- [FACT] The bolts were never found, and there is no record of who did the work — [NPR](https://www.npr.org/2025/06/24/nx-s1-5442564/ntsb-boeing-737-max-door-plug-alaska-airlines)

**Fluorescent penetrant inspection (FPI)**
- [FACT] A US DTIC literature review found significant variability in penetrant inspection performance, including between facilities — [DTIC ADA560011](https://apps.dtic.mil/sti/pdfs/ADA560011.pdf)
- [FACT] One research paper puts defects in new manufacture at roughly 1 in 1,000 parts, which makes sustained human vigilance hard — [Automated FPI with Random Forest, ScienceDirect](https://www.sciencedirect.com/science/article/abs/pii/S0963869518305590)
- [FACT] An automated-FPI patent describes manual reading as subjective: one inspector may reject what another would pass — [US 10726543](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10726543)

**Bond strength**
- [FACT] An FAA-authored paper says structural bond quality cannot be assured by non-destructive inspection techniques — [FAA/NIAR composite meeting paper](https://faa.niar.wichita.edu/Portals/0/CompositeMtg_FAAFile(8)_AC-Content_2015.pdf)
- [FACT] NASA (SPIE 2026 record) still describes certification of adhesively bonded structure as a challenge — [NASA NTRS](https://ntrs.nasa.gov/citations/20260003245)

**First article, fasteners, logging**
- [VENDOR] Ballooning and AS9102 Form 3 transcription: 4-8 engineer hours per part (software seller's estimate) — [Inteliscience](https://inteliscience.net/services/automated-first-article-inspection-as9102-for-siemens-nx/)
- [FACT] An academic fuselage-inspection paper reported 0% detection of missing fasteners because they were small and hard to see — [Applied Sciences 15, 3584](https://eprints.soton.ac.uk/500478/1/applsci-15-03584.pdf). (Result of one system; other work reports >95% on screws.)
- [VENDOR] Airbus/Acubed says workers spend about 10 minutes per shift on manual activity logging — [Acubed](https://acubed.airbus.com/blog/adam/airbus-martin-bolton-talks-artificial-intelligence-and-manufacturing/)

### Inferences
- A better defect detector would not have caught the door plug, because no inspection was ever called. The valuable capability is *detecting that the physical aircraft changed with no matching record*.
- Digital buy-off of recorded steps alone has the same hole: it verifies what was logged.

### Gaps
- No independent baseline found for FPI minutes per part, MRB cycle time, FAI total hours, or cost of FOD/tool-control events. Do not quote "10x" against these; the first project task should be a time study.
- NTSB's exact findings on the frequency and history of parts-removal noncompliance were not retrieved.

## 2. Candidate projects

### Takeaway
Six candidates. The two strongest on novelty plus pain are (1) an unrecorded-work detector and (2) a bond-strength assurance robot. No production deployment of any full concept was found, but every one has partial prior art.

### Cited Findings

**C1. "Ghost work" detector: a mobile robot plus fixed cameras that continuously compares the aircraft's physical state with its records**
- Closest prior art: [VENDOR] Airbus AVIA uses cameras to recognise tools, parts and technician actions and auto-log completed tasks — [Acubed](https://acubed.airbus.com/blog/acubed/when-every-minute-counts-how-computer-vision-helps-technicians-focus-on-what-matters/). [VENDOR] Accenture/Airbus China proof of concept timestamps major assembly steps from video — [Accenture](https://www.accenture.com/us-en/case-studies/technology/airbus)
- Maturity: AVIA was described as planned for test at the Alabama line — [Acubed](https://acubed.airbus.com/blog/adam/introducing-avia/). Current production status not confirmed.
- Remaining gap: published descriptions cover logging *expected* work and planning accuracy; none found that claims to catch *unexpected* work (opened panel, removed bolt) with no work order, or to open a hold automatically.

**C2. Bond "birth certificate" robot: prepares the surface, measures every patch, bonds, then proof-loads locally with a laser**
- Closest prior art: Laser bond inspection is a local proof test developed around Boeing/AFRL; fluence must be tuned to adhesive, thickness and geometry — [CompositesWorld](https://www.compositesworld.com/articles/laser-bondline-inspection-becomes-reality); [Boeing/AFRL paper](https://Compositesworld.com/cdn/cms/laser-bondline-inspection-iccm22-storage.pdf)
- Its supplier LSP Technologies reportedly ceased operations in Aug 2023 by court-appointed receiver (Wikipedia; verify) — [Wikipedia](https://en.wikipedia.org/wiki/LSP_Technologies)
- EU project reached a claimed TRL 6 demonstrator combining laser shock and guided waves for kissing bonds — [CORDIS 831882](https://cordis.europa.eu/project/id/831882)
- Robotic pieces exist: UDRI robotic laser surface prep — [UDRI, 2025](https://udri.udayton.edu/news/articles/2025/02/safer-more-affordable.php); plasma-prep end effector with tool change to inspection — [US 12318916](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12318916); surface-prep verification — [Brighton Science](https://www.mfgconnected.com/products/surface-intelligence-platform-targets-surface-preparation-verification-for-composites-bonding); in-line pre-bond measurement framework — [NASA](https://ntrs.nasa.gov/api/citations/20190001860/downloads/20190001860.pdf)
- Remaining gap: no closed-loop robot found that links all steps to a predicted strength accepted as certification evidence. Even LBI gives a relative, not absolute, strength per the supplier.

**C3. Penetrant robot that investigates, not just photographs**
- Closest prior art: multi-robot FPI image capture with neural nets, authors report accuracy comparable to a human — [Procedia Manufacturing record](https://katalog.lib.cas.cz/KNAV/EdsRecord/edsair,edsair.doi...........5722bc2493a371e6caeef6ccb1d9b29d); robotic bleed-back motion patent — [US 10060857](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10060857); SAE paper says USAF and Pratt & Whitney use fully automated FPI *processing* with manual visual inspection — [SAE](https://saemobilus.sae.org/content/983124) (appears to be 1998-era; verify); blade detection paper reports recall 23.9% above YOLOv10 — [J. Intelligent Manufacturing 2026](https://ideas.repec.org/a/spr/joinma/v37y2026i8d10.1007_s10845-025-02677-3.html)
- Remaining gap: physical adjudication (reorient, wipe, watch bleed-back, decide relevant vs false) across mixed part shapes, with proven probability of detection. No such unattended production deployment found. **Most crowded candidate.**

**C4. First article inspection of a part the cell has never seen**
- Closest prior art: AI ballooning/form filling is commercial — [GroundControl](https://gndctl.com/solutions/first-article-inspection-software/), [1factory](https://www.1factory.com/fai-ballooning-software.html). Research: tolerance extraction from drawings — [arXiv 2411.03707](https://arxiv.org/pdf/2411.03707); mapping drawing notes to 3D CAD features — [arXiv 2602.18296](https://arxiv.org/pdf/2602.18296); language-guided inspection trajectories — [arXiv 2506.02917](https://arxiv.org/pdf/2506.02917)
- Remaining gap: the physical half. Choosing gauges, fixturing an unknown part, measuring, estimating uncertainty and handing over a signed-ready package. No end-to-end system found.

**C5. Nonconformance-to-rework loop: robot measures the defect, agents simulate it, engineer signs, robot reworks and re-inspects**
- Closest prior art: vendors describe AI drafting reports and searching past dispositions with a human gate — [NeuralChain](https://neuralchainai.com/blog/ai-in-aerospace-manufacturing-quality-drawings-data/). Multi-agent FEA tool reports 88.3% accuracy on 60 solid-mechanics problems, with a companion for composite impact damage (preprint) — [Research Square](https://www.researchsquare.com/article/rs-11951206/v1)
- Remaining gap: joining measured geometry, allowables, analysis, approval and physical rework. No aerospace deployment data found. 88.3% is far too low to act on without checking.

**C6. Feel-and-verify robot for blind fasteners, sealant and FOD in closed bays**
- Closest prior art: Airbus UK/OC Robotics snake arm for wing rib bays, roughly a decade old — [Vision Systems](https://www.vision-systems.com/factory/robotics/article/16749803/snake-arm-robots-speed-aircraft-assembly); fuel-tank teleoperation research — [Aerospace 2025](https://doi.org/10.3390/aerospace12020156); vision-plus-touch inspection of large aerospace parts, perfect recall in 70x less inspection than touch alone (authors' result) — [arXiv 2309.04590](https://ar5iv.labs.arxiv.org/html/2309.04590); [VENDOR] GelSight/Hexagon markets sub-micron surface analysis including fastener flushness — [flyer 2026](https://volumegraphics.hexagon.com/_Resources/Persistent/5/2/8/e/528e90bd87b1b31663105ade51d29596af033110/Hexagon_x_GelSight_VG_Flyer_2026.pdf)
- Remaining gap: touch sensing carried on a slender arm, with position known well enough to say *which* fastener was checked. No production use found.

### Inferences
| | Why ambiguous / hard | Newly feasible because | Baseline | "Already taken" evidence | Kill test |
|---|---|---|---|---|---|
| C1 | Infinite ways to deviate; occlusion; labour privacy/union issues; false alarms kill trust | Video-language models, cheap 3D capture, digital records | 10 min/shift logging [VENDOR]; escape rate unknown | AVIA or an OEM announcing holds raised on unrecorded work | Seed hidden removals on a mock fuselage; count misses and false alarms per shift |
| C2 | Ground truth requires destructive tests; contamination types open-ended; proof load could itself harm bond | Robotic laser prep, surface maps, multi-sensor learning | None found | An authority accepting process data + LBI in place of fasteners/redundant load paths | Blind coupons with graded contamination; predict pull strength before destruction |
| C3 | Defects rare; false indications; new shapes; must prove small-flaw detection | Better manipulation, synthetic defects | ~1/1,000 defects | Engine maker reports unattended accept/reject in production | POD study versus qualified inspectors on the same parts |
| C4 | Datum intent, fixturing and measurement error are judgement calls | Multimodal models reading drawings + CAD | 4-8 h paperwork [VENDOR]; physical time unknown | Metrology vendor ships no-programming cell for unseen parts | 20 unseen parts versus expert CMM result |
| C5 | Disposition carries legal authority; sparse, proprietary history | Agents that run FEA tools; robotic scan/rework | None found | OEM reports agent-prepared dispositions with cycle-time data | Replay closed cases blind; compare with signed dispositions |
| C6 | No line of sight, poor localisation, contact risk, sealant variability | High-resolution touch sensors, slender arms, learned contact control | None found | Airframer ships in-bay touch inspection | Mock rib bay with seeded loose, missing and unsealed fasteners |

- Suggested order: C1 first (advisory-only, does not touch product, least certification friction); C2 as the high-risk moonshot; C5 as software-first; C3 only with an engine partner because of crowding.
- All ratings, tests and order above are researcher judgement.

### Gaps
- OEM-internal programmes (Boeing, Airbus, GE Aerospace, Pratt, Rolls-Royce, Lockheed) may already cover parts of these; public search cannot rule that out. Patent search needed.

## 3. What can frontier robot AI do today?

### Takeaway
It can do short, repetitive tasks at high success with help nearby. It cannot yet show the unattended reliability, accuracy or evidence base aerospace needs. Best published factory result: 98% completion *with* a person stepping in about every 20 minutes.

### Cited Findings
| System | Real task | Result | Caveat |
|---|---|---|---|
| Boston Dynamics Atlas, Hyundai Georgia, Dec 2026 | Week-long parts sequencing | 98% completion; 9.5% intervention rate, about every 20 min; about half required speed | [VENDOR] 98% includes helped runs. Production readiness target 2027, deployment 2028 — [Robot Report](https://www.therobotreport.com/boston-dynamics-targets-2x-speed-improvement-after-atlas-pilot/), [eWeek](https://www.eweek.com/news/boston-dynamics-atlas-hyundai-parts-sequencing-test/), [Humanoids Daily](https://www.humanoidsdaily.com/news/boston-dynamics-atlas-hmgma-end-to-end-sequencing-pilot) |
| Figure 02, BMW Spartanburg, reported Nov 2025 | Loading sheet metal in fixtures | 90,000+ parts, 1,250 h, 30,000+ cars; targets 84 s cycle, >99% placement per shift, zero interventions | [VENDOR] Interventions actually needed were not found — [Figure](https://figure.ai/news/production-at-bmw); BMW confirms the car count over 10 months, Figure says 11 — [BMW](https://www.press.bmwgroup.com/global/article/detail/T0444265EN/successful-test-of-humanoid-robots-at-bmw-group-plant-spartanburg?language=en) |
| Physical Intelligence RLT, Mar/Apr 2026 | M3 screw, zip tie, charger, Ethernet | Up to 3x faster in the critical phase; full-task success improved by 40% (screw) and 60% (zip tie) | [VENDOR paper] Full-task success is lower because errors compound. Secondary summary gives screw 20% to 65% — [arXiv 2604.23073](https://arxiv.org/html/2604.23073v1), [notes](https://davidlxu.github.io/posts/2026/03/rlt-paper-notes) |
| Generalist GEN-1, Apr 2026 | Folding, packing, servicing robot vacuums | 99% average success after ~1 h robot data per task | [VENDOR] Company itself says some tasks need more than 99% — [Robot Report](https://www.therobotreport.com/generalist-introduces-gen-1-general-purpose-model-for-physical-ai/), [Generalist](https://generalistai.com/blog/gen-1) |
| Sanctuary AI | Wire plugging, Tier 1 auto supplier | 99.5%+ at 2.54 s | [VENDOR] Only 313 trials over 40 min — [Robot Report](https://www.therobotreport.com/sanctuary-ai-validates-physical-ai-performance-tier-1-automotive-supplier/) |
| pi0 tested by outside researchers, 2025 | Industrial grasp and place | ~40-60% grasp success; placement error up to 2.2 cm and 12.4 degrees | [FACT] Older model — [arXiv 2509.23121](https://arxiv.org/html/2509.23121v1) |

- [FACT] IndustrialVLA-Bench (2026) compares six open models in simulation only; authors say it does not validate industrial deployment, contact, safety or long-term reliability — [arXiv 2609.25562](https://arxiv.org/html/2609.25562)
- [FACT] In aerospace, Airbus bought UBTech Walker S2 humanoids for early experimentation, not line deployment — [Aerospace Global News](https://aerospaceglobalnews.com/news/airbus-humanoid-robots-manufacturing-ubtech/)
- [FACT] Airbus's own June 2026 robot story features a small purpose-built cabin-marking robot, not a humanoid — [Airbus](https://www.airbus.com/en/newsroom/stories/2026-06-meet-the-versatile-airbus-robot-automating-aircraft-seat-installation)

### Inferences
- **Statistics:** with zero failures, roughly 3,000 consecutive trials are needed to claim 99.9% success at 95% confidence (rule of three: 3/n). 313 trials therefore cannot establish 99.9%.
- **Volume:** at 99% per step, 100 independent steps finish without error only about 37% of the time (0.99^100). Aircraft have far more steps than that.
- **Accuracy:** 2.2 cm placement error is about two orders of magnitude from tenths-of-a-millimetre work. Newer models are better, but no comparable measured-accuracy result was found.
- **Design rule:** use learned models for perception, planning, search and recovery; use calibrated metrology, force limits and deterministic control for the final contact; use an independent measurement to accept the result.
- **Form factor:** nothing found justifies a humanoid for precision inspection. Choose arms, crawlers or snake arms unless human-only access is the actual constraint.

### Gaps
- No published success rates on real industrial tasks found for Gemini Robotics or NVIDIA GR00T; Agility was not researched in depth. No independent factory reliability study found for any foundation model.
- World models and sim-to-real: no aerospace-tolerance evidence found.

## 4. Certification path

### Takeaway
There is no approved route today for an AI to be the final accept/reject authority on aircraft work. The practical route is to qualify the *process* and keep AI advisory, frozen and independently checked.

### Cited Findings
**FAA**
- [FACT, secondary source] 2024 AI safety roadmap separates "learned" (frozen) from "learning" (adapts in service) AI, with extra oversight for the latter — [MDPI paper](https://www.mdpi.com/2673-4591/132/1/7). It is a roadmap, not a standard; no 2026 revision found — [AI Assurance Directory](https://aiassurancedirectory.com/articles/faa-easa-ai-certification-timelines/)
- [FACT] Draft advisory circular on drones, robots and remote technology in maintenance: comments close 29 Jan 2027 (date inferred from Dec 2026 article). AVweb says qualified humans must make final determinations and AI-based approvals are *prohibited* — [AVweb](https://avweb.com/aviation-news/faa-guidance-for-remote-aircraft-inspectio/). **Conflict:** another summary says only that it *does not establish procedures* for autonomous/AI approvals — [Avi-Go](https://avi-go.com/news/articles/591c2b41d73f3b08e471cab877543453). Check the draft — [FAA PDF](https://www.faa.gov/aircraft/draft_docs/afs_ac/AC_21-RTAM_Coord_Copy.pdf). It is draft, voluntary guidance.
- [FACT] Production certificate holders must maintain a written quality system ensuring each product conforms to approved design — [14 CFR 21.137](https://www.ecfr.gov/current/title-14/chapter-I/subchapter-C/part-21/subpart-G/section-21.137)

**EASA**
- [FACT] NPA 2025-07 (10 Nov 2025) proposes AI trustworthiness specifications for high-risk, Level 1 (assistance) and Level 2 (human-AI teaming) systems. Online learning is excluded where failure matters to safety — [NPA text](https://www.easa.europa.eu/en/downloads/142701/en). Consultation closed 10 Mar 2026 — [NPA page](https://www.easa.europa.eu/document-library/notices-of-proposed-amendment/npa-2025-07)
- [FACT] Next step: a second proposal with updated first part, planned Q2 2027 — [EASA paper to ICAO 2026](https://www.icao.int/sites/default/files/APAC/Meetings/2026/2026%20DGCA61/Agenda%20Item03-Aviation%20Safety/61-DP-03-06_EASA_EASA-APPROACH-TO-ARTIFICIAL-INTELLIGENCE-IN-AVIATION.pdf). Some secondary sources say 2026; prefer EASA's. Nothing is adopted law.

**SAE G-34 / EUROCAE ARP6983 / ED-324**
- [FACT, secondary] Issue 1 covers non-adaptive supervised learning; still listed as draft with a 31 Dec 2026 target; consensus reported Aug 2026. Publication not confirmed — [status page](https://aiassurancedirectory.com/articles/sae-g-34-arp6983-status/); EASA slides — [EASA AI Days 2026](https://www.easa.europa.eu/en/downloads/144162/en)

**Quality and NDT standards**
- [FACT] IA9100:2026 (AS9100 successor) published 18 Dec 2026 — [IAQG release](https://www.morningstar.com/news/pr-newswire/20261218ph24365/iaqg-publishes-ia91002026). AS9100D certificates are not invalidated; transition plan expected 2027 — [Apex](https://apexqualityassurance.com/ia9100-transition-timeline/). (One consultant cites a Sept 2029 deadline; unconfirmed.)
- [Consultant reports] It adds AI as a defined term and strengthens product safety, information security, APQP and measurement system analysis — [QualityGuru](https://qualityguru.net/ia9100-2026-published-key-changes-transition/)
- [FACT] ASTM E3327 separates *assisted* defect recognition from *automated* and covers assisted systems with fixed parameters for digital radiography — [ASTM listing](https://standards.iteh.ai/catalog/standards/astm/254e05cb-5d34-4476-b051-4a0b9878db88/astm-e3327-e3327m-21)
- [FACT] ASNT paper expects first AI use in NDT to be assisted analysis, validated together with the inspector — [ASNT](https://source.asnt.org/best-practices-for-validation-of-ndt-techniques-incorporating-ai-ml)

**Worker and machine safety**
- [FACT] ISO 10218:2025 adds explicit functional safety, collaborative-robot content and cybersecurity — [MMH](https://www.mmh.com/article/iso-updates-industrial-robot-safety-standards-2025/Technology)
- [FACT] ISO 25785-1 (balancing robots such as humanoids) was at committee draft, comment period closing 8 July 2026; not published as far as found — [ISO](https://www.iso.org/standard/91469.html), [Genorma](https://genorma.com/en/standards/iso-cd-25785-1)
- EU Machinery Regulation 2023/1230 applies from 20 Jan 2027 — [arXiv 2602.17822](https://www.arxiv.org/pdf/2602.17822)

### Inferences
Routes that avoid certifying the AI itself (researcher's synthesis; confirm with the authority and customer):
1. **Advisory only.** AI flags; a qualified person decides. C1, C3 and C5 can start here.
2. **AI proposes, deterministic check disposes.** Accept on calibrated measurement, torque/angle trace or proof load, not model confidence.
3. **Fixed-process qualification.** Freeze model, software and settings; qualify the process on representative parts; re-qualify on change.
4. **Offline use.** AI writes the program or inspection plan; humans approve; a conventional machine runs it.
5. **Additional inspection.** Run in parallel with the existing inspection. It earns data without taking credit.
6. **Independence by design.** The robot that did the work must not be sole judge of it: use separate sensor, separate model/data and separate approval authority.

Suggested ladder: shadow mode -> second-reader -> human reviews exceptions only (needs authority/customer agreement) -> autonomous accept (no route found today).

### Gaps
- No Nadcap or AS13100 position on AI was found; ask PRI's NDT task group and the engine customer directly.
- Whether ISO 10218:2025 says anything on machine learning was not confirmed.
- Rules on inspector independence for a robot buy-off were not found; treat as an open regulatory question.
- Whether NPA 2025-07 will reach factory inspection tools (versus airborne, ATM and drone uses) was not established.

## 5. Questions to put to the user

### Takeaway
These answers would change the ranking.

### Cited Findings
- None (project-scoping questions).

### Inferences
- Which seat: OEM, tier supplier, engine shop, MRO or airline? (Changes the approval route.)
- Is there access to real parts, scrap and historical nonconformance records? (Without these C2, C3 and C5 stall.)
- What is the goal: product in 12-18 months, or a multi-year moonshot?
- Which metric gets 10x: labour hours, flow time, escapes or cost? No single project will do all.
- Commercial or defence (export control and data limits)?

### Gaps
- User context unknown.
