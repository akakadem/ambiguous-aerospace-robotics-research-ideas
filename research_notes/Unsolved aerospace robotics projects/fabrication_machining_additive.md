# Aerospace fabrication, machining and additive manufacturing: unsolved robotics projects

**Read first: evidence quality.** The session network blocked opening full pages (Oliver Wyman, BCG, SAE and CORE were tried and refused), so every finding below comes from search-result excerpts and summaries, not full-text reading. Links are to the page each excerpt came from. Labels: [FACT] = sourced from research/government/trade text; [VENDOR] = company claim, unverified; [INFER] = this researcher's reasoning. "No production deployment found" means not found in ~30 searches; it is not proof of absence. No patent search was run beyond incidental hits.

## Which steps remain manual or slow, and why?

### Takeaway
The best-evidenced pain sits after the headline process: casting rework, vacuum bagging, distortion correction, and AM powder/support removal plus proof of cleanliness. They share a cause: each part arrives in a different, partly unobservable state, so a fixed robot program does not work.

### Cited Findings
**Castings and forgings**
- [VENDOR, via secondary forum post citing a 2026 article] Fabri's founder says wax mold assembly is about one-third of labor in a conventional foundry, and rework after casting is more than half — [Land Offset](https://forum.landoffset.com/t/fabri-mit-spinout-discloses-13-5m-in-cumulative-funding-for-automated-investment-casting/362). Best labor split found, but from an interested party.
- [FACT, trade commentary, moderate-to-weak] Items that once had 4-6 week lead times now routinely quote 20-40 weeks; more than 3,500 engines said to be stalled awaiting castings/forgings — [FastenerShows](https://fastenershows.com/news/17000-aircraft-on-backlog-aviations-supply-chain-crisis/145609/). Not a primary dataset.
- [FACT] GE Aerospace is acquiring casting supplier CPP to secure capacity; GE expects airfoil demand to rise about 30% by 2030 — [Leeham News, Sept 2026](https://leehamnews.com/2026/09/09/ge-aerospace-moves-to-secure-critical-engine-casting-capacity/).
- [FACT] BCG names raw-material constraints, shortage of experienced people and supplier reluctance to invest as causes — [BCG 2024](https://www.bcg.com/publications/2024/fixing-aerospaces-supply-chain-for-casting-and-forging).

**Composites**
- [FACT] Existing automated bagging systems were described as optimized for one geometry and not easily adapted to others — [CORE paper](https://core.ac.uk/download/335014113.pdf).
- [FACT] Current Layup Parts technician postings list placing plies, building and installing vacuum bags, leak testing, demolding, trimming and bonding by hand — [Lever job post](https://jobs.lever.co/layup/d7014326-cb56-4566-847d-808bbca0fe0e). Significant because this is an automation-first startup.
- [FACT] Manual labor estimated at about 42% of cost for a helicopter composite part — [ERAU paper](https://commons.erau.edu/cgi/viewcontent.cgi?article=1153&context=ijaaa). Single part family; bagging not split out.
- [FACT] Pleats are needed at inside corners and around the periphery to prevent film bridging — [CompositesWorld](https://www.compositesworld.com/articles/vacuum-bagging-the-basics).

**Machining and distortion**
- [FACT, old] A 2001 Boeing report put rework and scrap from residual-stress machining distortion at $290M across four aircraft types — [Springer review, 2025](https://link.springer.com/article/10.1007/s00170-025-17251-7). Conflict: [Fraunhofer IPT](https://www.ipt.fraunhofer.de/en/Press/Pressreleases/221024-fraunhofer-ipt-reduces-part-distortion-during-milling.html) presents the same figure as an annual estimate. Do not state "per year" without checking the original. No modern equivalent found.
- [FACT] Bulk initial stock stress has more influence than machining-induced stress on final distortion of large metallic parts — [Springer review](https://link.springer.com/article/10.1007/s00170-025-17251-7).
- [FACT] Correction or flattening of distorted components is generally manual and relies on operator skill — [US 11498183](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11498183).
- [FACT, vendor-authored] CloudMilling's founders say 4/5-axis parts still need CAM experts because of collisions, tilt and kinematics — [Digital Engineering](https://www.digitalengineering247.com/article/blending-automation-and-human-wisdom-in-cam/additive-manufacturing). Undated.
- [FACT, wide range] Titanium buy-to-fly typically 3:1 to 10:1 — [US 11498128](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11498128); one DED-arc hybrid study reached 2.5:1 — [MDPI](https://doi.org/10.3390/engproc2026133185).

**Additive**
- [FACT] Post-processing is roughly 30% of metal AM part cost; some companies say nearer 60% — [Fraunhofer IAPT](https://iapt.fraunhofer.de/content/dam/iapt/flyer/Fraunhofer_IAPT_Flyer_Supportstudy_A4.pdf).
- [FACT] NASA Marshall reported that inadequate powder removal had caused blocked channels in AM components — [NASA, 2017](https://ccmpp.gsfc.nasa.gov/2017_presentations/15_Edwards.pdf).
- [FACT, patent text] CT for verifying powder removal is expensive, slow and not necessarily accurate — [US 11161156](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11161156).
- [FACT] NASA material says even a qualified in-situ monitoring method cannot be a complete replacement for NDE — [NASA NTRS, 2023](https://ntrs.nasa.gov/api/citations/20230008450/downloads/F2F_TDT_NDE.pdf).

### Inferences
- [INFER] The common hard part is estimating hidden state (stress, trapped powder, subsurface defects, seal quality) and then acting on it. That is where a new project can be novel; adding another vision-guided arm is not.

### Gaps
- No recent, independent hours-per-part figure for bagging, straightening, casting rework or CAM/fixture setup. A plant time study is needed before promising 10x.
- No published aerospace scrap rate for first-article titanium parts found.

## Who is already active, and what is still unsolved?

### Takeaway
Sheet forming, external surface finishing, external support removal, flat/simple-ply layup, CAM assistance and AI-run machine shops are crowded. A new entrant should avoid these as headline projects.

### Cited Findings
| Area | Who | Status found | Still open |
|---|---|---|---|
| Robotic sheet forming | [Machina Labs (SAE, 2026)](https://saemobilus.sae.org/articles/machina-labs-reshaping-defense-manufacturing-ai-driven-7-axis-robotics-26aerp05_01) | [VENDOR] $124M raise, facility of up to 50 cells; laser scan feeds corrections to next pass; most use is aluminum and steel | Springback accuracy and thinning: a [2026 paper](https://www.sciencedirect.com/science/article/pii/S0007850626000545) calls low accuracy the main barrier to adoption; ML models [extrapolate poorly](https://www.mdpi.com/2076-3417/16/16/8010) |
| External support removal | [Rivelin with GKN](https://3dprinting.com/news/uk-company-using-robots-to-remove-3d-printing-support-materials/) | [VENDOR] claims 10x lower operating cost | Internal features; no independent results found |
| Surface finishing | [GrayMatter](https://factory.graymatter-robotics.com/robotic-surface-finishing-systems-what-manufacturers-need-to-know-about-physical-ai-automation/) | [VENDOR] 30M+ sq ft processed; aerospace customers | Finishing coupled to subsurface defect decisions |
| Welding | [Path Robotics, GrayMatter with HII](https://www.hii.com/news/hii-signs-performance-based-production-agreements-with-path-robotics-and-graymatter-robotics) | Performance-based deal, shipbuilding | No aerospace casting-repair deployment found |
| Composites | [Layup Parts $42M](https://www.citybiz.co/article/856743/layup-parts-raises-42m-as-demand-grows-for-faster-composite-manufacturing/), [Helicon](https://www.compositesworld.com/news/helicon-raises-165m-to-automate-carbon-fiber-part-production), [Holy Technologies](https://www.compositesworld.com/news/holy-technologies-secures-43-million-to-build-autonomous-factory-for-composite-components) | Funded, scaling | Bagging and debagging of varied geometry |
| Complex ply draping | [SwRI/USC two-robot cell](https://www.swri.org/what-we-do/internal-research-development/2022/manufacturing-construction/autonomous-composite-layup-aerospace-10-r6118), [FlexDraper](https://vbn.aau.dk/ws/files/331490077/design_of_automated_robotic_system_for_draping_prepreg_composite_fabrics.pdf) | Demonstrated in R&D | Deep recesses, speed, production proof |
| Investment casting | [Fabri](https://indefencemag.com/fabri-automated-casting-bottlenecks/) | $13.5M raised; printed wax patterns plus automation | Post-cast rework loop |
| AI machine shops | [Isembard](https://www.automation.com/article/isembard-raises-50-million-usd-series-a-open-25-ai-powered-factories-aerospace-defense), [Hadrian](https://research.contrary.com/reports/hadrian) | $50M Series A, 25 factories planned; Hadrian heavily funded | No evidence found on how setups and first articles are automated |
| Iterative forging | [Ohio State / ARM / AFRL](https://arminstitute.org/projects/autonomous-robotic-iterative-forging-phase-2/) | Phase 2 completed 2024 | Property control and qualification |
| Near-net wire DED | [Norsk Titanium with Airbus, Rolls-Royce](https://titaniumseller.com/news/norsk-titanium-rpd-airbus-rolls-royce-aerospace-supply-chain-update-2026/) | Commercial activity (trade blog, verify) | Not a novelty play |

### Inferences
- [INFER] Machina Labs is close enough to forming, trimming and composite tooling that any sheet-forming idea should assume it is taken.

### Gaps
- Divergent, Relativity, Electroimpact and CloudNC were not separately researched; do not infer anything from their absence. Company figures are self-reported.

## Seven candidate projects (ranked by novelty, evidence and robotics fit)

### Takeaway
Strongest three: (1) casting rework loop, (2) geometry-general bagging and leak repair, (3) distortion-correction robot. All 10x figures are targets to test, not forecasts.

### Cited Findings

#### 1. "Casting surgeon": closed-loop rework of structural and engine castings
- **Concept [INFER]:** one cell registers X-ray/FPI indications to the part, decides excavate vs accept, grinds, re-inspects, weld-fills, blends and straightens, then writes the record.
- **Baseline:** rework reportedly more than half of foundry labor ([Land Offset](https://forum.landoffset.com/t/fabri-mit-spinout-discloses-13-5m-in-cumulative-funding-for-automated-investment-casting/362), VENDOR).
- **Closest prior art:** robotic grinding of an aerospace casting cut cycle time from ~30 min to 7-18 min and typically removes 80%+ of the material needed ([Foundry Mag / Weiler](https://foundrymag.com/finishing/media-gallery/55296326/automated-foundry-grinding-improves-productivity-and-efficiency-for-aerospace-manufacturer-weiler-abrasives), VENDOR). For steel castings, a research system has the *operator* mark the defect, then a robot scans and repairs by wire arc ([UT Austin SFF](https://utw10945.utweb.utexas.edu/sites/default/files/2023/125%20WireArcAdditiveManufacturinginSteelFoundries.pdf)). CSIRO describes scan-to-toolpath for castings ([CSIRO](https://csiro.au/en/work-with-us/industries/manufacturing/Future-Digital-Manufacturing-Fund/Automated-Robot-Tool-Path-Calculation)).
- **Gap:** pieces exist; no production deployment found of the full inspect-decide-excavate-weld-blend loop on aerospace castings.
- **Why ambiguous:** every defect has a unique position and shape; the 2D X-ray does not give depth; each weld adds new distortion and possibly new defects.
- **Newly feasible [INFER]:** 3D reconstruction from few X-ray views, force-controlled learned grinding, and models that predict weld distortion.
- **Would show it is taken:** Howmet, PCC, CPP/GE or Fabri disclosing closed-loop weld repair in production; Path or GrayMatter announcing a foundry repair cell.

#### 2. "Bag-and-prove" robot: vacuum bagging, leak hunting and debagging for any contour
- **Concept [INFER]:** bimanual robot places release film, breather, sealant tape and bag, forms pleats, pulls vacuum, finds and reseals leaks, then strips everything after cure.
- **Baseline:** no reliable general figure. DLR interviewee: automating auxiliaries could bring bagging to about an hour, roughly 10x faster than manual, but cost is a major obstacle ([CompositesWorld](https://www.compositesworld.com/articles/automated-aerocomposites-production-liquid-molding-or-welded-thermoplastic)).
- **Closest prior art:** DLR's multi-kinematic gripper on a ~4 m rear pressure bulkhead demonstrator ([paper](https://www.researchgate.net/publication/339116677_Automated_Handling_of_Auxiliary_Materials_using_a_Multi-Kinematic_Gripping_System)); reusable silicone bags remove some of the need; Boeing-linked compressed-air debagging patent ([US 10974467](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10974467); that exact patent number to be checked, since two related patents surfaced).
- **Gap:** 10x has been claimed for one large, smooth, dedicated geometry. Not found: one cell handling many shapes with pleats, tape sealing, leak repair and robotic debagging.
- **Why ambiguous:** transparent, floppy film; sticky tape; success is invisible until vacuum is drawn; a bad bag can scrap a high-value part.
- **Newly feasible [INFER]:** bimanual imitation learning on deformables; adjacent work covers adhesive tape handling ([arXiv 2510.06127](https://arxiv.org/pdf/2510.06127)) and bag manipulation ([arXiv 2304.04558](https://arxiv.org/pdf/2304.04558)). Vacuum decay gives a free, objective success signal for learning.
- **Would show it is taken:** DLR/Airbus production use on multiple part numbers; Layup Parts or Helicon showing robotic bagging. Also kill the project if reusable bags or press-cured thermoplastics cover the target parts.

#### 3. "Digital straightener": robot that reads a warped part and corrects it
- **Concept [INFER]:** scan a machined, welded or printed part, probe it with small loads to infer hidden stress, choose hammer peening or pressing moves, re-measure, and stop inside tolerance with a fatigue-safe record.
- **Baseline:** $290M rework and scrap across four Boeing programs (2001 report, see above). Current hours unknown.
- **Closest prior art:** hammer peening shown to correct distortion on 7475-T7351 aluminum ([Madariaga et al.](https://www.osti.gov/biblio/2205053)); closed-loop shot peen *forming* thesis at Polytechnique Montreal ([thesis](https://publications.polymtl.ca/10171/1/2022_WassimeSiguerdidjane.pdf)), which says in-process stress measurement was impractical; portable peening/straightening equipment from [SONATS](https://sonats-et.com/en/needle-peening/aerospace-peen-forming/); on-the-fly force-displacement straightening of aluminum forgings ([Springer 2023](https://link.springer.com/content/pdf/10.1007/s00170-023-11948-3.pdf)); patented automated peening arm (US 11498183, above).
- **Gap:** physics is proven and tools exist; no production deployment found of an autonomous planner working across part numbers.
- **Why ambiguous:** many stress states produce the same shape; each correction changes the state; [press bending can leave harmful residual stress](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7869962).
- **Newly feasible [INFER]:** fast surrogate simulation plus Bayesian "poke and update" inference. Cheap to prototype: a robot arm, scanner, hammer peening tool and scrap coupons.
- **Would show it is taken:** SONATS, Curtiss-Wright or an OEM offering autonomous part-agnostic correction. Patent freedom-to-operate search is essential here.

#### 4. "Channel crawler": clear, finish and *prove* internal passages in printed parts
- **Concept [INFER]:** robot manipulates the part and a flexible tool or medium through internal channels, senses remaining powder or roughness, and issues evidence of cleanliness without full CT.
- **Baseline:** post-processing ~30-60% of part cost (Fraunhofer, above); not split for internal channels.
- **Closest prior art:** Solukon automated depowdering, including an ultrasonic model for very long channels, with software predicting whether a part can be cleaned; first SFM-AT850 deliveries expected by end Q3 2027 ([3D ADEPT](https://3dadept.com/depowdering-3d-printed-parts-up-to-1000-kg-with-ultrasonics-or-not-hello-sfm-at850/), VENDOR); ultrasonic polishing cleared long channels that grit blasting could not ([Birmingham, 2020](https://research.birmingham.ac.uk/en/publications/assessment-of-trapped-powder-removal-and-inspection-strategies-fo/)).
- **Gap:** removal is commercial. Standard checks are still weighing, borescope and CT; no production deployment found that senses residue and adapts cleaning until proven clean.
- **Why ambiguous:** no line of sight; sintered powder behaves like a solid; the acceptance limit is part-specific.
- **Newly feasible [INFER]:** vibration/acoustic/flow signature models trained against CT ground truth.
- **Would show it is taken:** Solukon or an engine maker shipping closed-loop cleanliness proof (Solukon trend text already mentions robot-integrated inspection as a possibility: [HDC](https://hdc3d.com/portfolio-item/automated-depowdering-these-are-the-trends-in-2026/)). Risk: this could become a Solukon feature.

#### 5. "Property-aware robot blacksmith": die-free forging with certified strength, not only shape
- **Concept [INFER]:** robot moves hot titanium or nickel in a press, choosing each hit for both shape and local microstructure, and outputs a thermomechanical history as qualification evidence.
- **Baseline:** AFRL's stated aim is years to weeks for hard-to-find spares ([AFRL](https://afresearchlab.com/afrl-successfully-field-tests-ai-robot-to-improve-daf-manufacturing-capability/)); goal, not result. Secondary commentary quotes 20-40 week lead times generally.
- **Closest prior art (strong):** AI-FORGE ran autonomously 6+ hours at Warner Robins in January 2023 (AFRL, above); [Phase 2](https://arminstitute.org/news/project-highlight-autonomous-forging/) targeted productivity; Ohio State licenses path planning ([OSU](https://innovate.osu.edu/available_technologies/75600/Autonomous-Path-Planning-for-Robotic-Incremental-Forging-Operations)); [Freiberg](https://www.cmms.agh.edu.pl/public_repo/2025_2_1018.pdf) has a separate concept.
- **Gap:** shaping is demonstrated. Not found: titanium/nickel flight parts, microstructure-targeted planning or an accepted qualification route.
- **Why ambiguous:** grain structure cannot be seen during forging; alloy temperature windows are narrow; allowables assume fixed processes.
- **Newly feasible [INFER]:** reinforcement learning on fast surrogates of forging simulation, thermal imaging feedback. Capital-heavy and slow to certify; partner rather than build alone.
- **Would show it is taken:** an OSU/AFRL Phase 3 or spinout delivering qualified parts.

#### 6. "No-fixture, first-part-right" thin-wall machining
- **Concept [INFER]:** robots replace custom fixtures by moving support behind the cut, measure wall deflection and part movement as stock is removed, and replan the toolpath mid-job.
- **Baseline:** no dependable fixture-hours or first-article scrap figure found.
- **Closest prior art:** dual-robot mirror milling research, with one lab study reporting 98% lower vibration amplitude using a flexible support head ([Springer](https://link.springer.com/article/10.1007/s00170-019-04728-5) and related papers; exact paper for the 98% figure needs checking); ideal mirror constraints cannot be held consistently in practice ([SAGE 2025](https://journals.sagepub.com/doi/10.1177/09544054251351674), attribution to be checked); adaptive fixture tested on Ti-6Al-4V ([Fraunhofer](https://publica.fraunhofer.de/entities/publication/5713fb27-7e9b-46ba-9056-f4c79d2e1fb3)). CloudNC/Autodesk claim up to 95% faster toolpath programming in Fusion ([Autodesk](https://www.autodesk.com/products/fusion-360/blog/?p=69468), VENDOR).
- **Gap:** no production deployment found combining moving support, stress-aware replanning and one-off titanium parts. Mirror milling of skins as a machine class is established, so do not claim the principle as new.
- **Why ambiguous:** robot compliance, chatter and moving part datum interact; tolerance is tight.
- **Newly feasible [INFER]:** real-time digital twins and learned chatter detection.
- **Would show it is taken:** machine builders or Hadrian/Isembard showing fixture-free one-off titanium production.

#### 7. "Detect, heal, prove" printing: repair the layer, then earn inspection credit
- **Concept [INFER]:** detect a flaw while printing, remelt or mill-and-refill it, re-verify, and use that record to reduce CT.
- **Baseline:** no trustworthy qualification cost figure found.
- **Closest prior art:** 2026 study healed defects up to 7 layers deep, but detection and healing were not yet joined in a closed loop ([Materials & Design 2026](https://www.sciencedirect.com/science/article/pii/S0264127526003990)); powder-bed (not part) defects corrected in closed loop with reported 100% success in tests ([VPP 2025](https://www.tandfonline.com/doi/full/10.1080/17452759.2024.2449171)); [2026 review](https://link.springer.com/article/10.1007/s00170-026-19351-4) says true closed-loop control remains challenging.
- **Gap:** acceptance, more than control. An April-May 2026 NIST workshop was still working on enablers for authorities to accept in-situ metrology for flight-critical parts ([NTRS](https://ntrs.nasa.gov/api/citations/20260003240/downloads/NIST%20041826.pdf)).
- **Why ambiguous:** must prove that a healed region is as good as an unflawed one, with no agreed standard for that found.
- **Weakness:** less robotics, more machine control and certification; needs open machine access. Lowest fit for a robotics team.
- **Would show it is taken:** an FAA/EASA approval granting NDE credit for in-situ repair.

### Inferences
- [INFER] Best first build: #3 (cheap bench, clear measurable outcome) or #2 (vacuum decay is a clean success metric). Highest business value: #1. Hardest to finance and certify: #5 and #7.
- [INFER] Combination play: #1 and #3 share scanner, force control, hidden-state inference and distortion models, so #3 can be the first milestone toward #1.
- [INFER] Suggested early proof tests: #1, 20 scrapped castings, compare indication removal in one pass against a skilled worker; #2, five different tool shapes with no reprogramming, pass a set leak-rate limit; #3, unseen warped parts to tolerance in fewer hits than an expert, with fatigue coupons unchanged; #4, blind trials with seeded powder checked by CT.

### Gaps
- Full texts unread; prior-art checks are English-language web searches only. Chinese mirror-milling and foundry automation, OEM in-house work and defense programs are likely under-represented.
- Questions for the team that change the ranking: access to a foundry or composites shop? Metals or composites skills? Budget and horizon (12 vs 36 months)? Flight-critical, or tooling/non-critical parts first?
