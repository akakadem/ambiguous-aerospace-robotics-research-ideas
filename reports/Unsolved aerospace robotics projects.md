# Twelve aerospace robot projects nobody has finished

**Start with a robot that removes stuck fasteners from scrap engine modules. Next, build a system that notices aircraft work nobody recorded, then sealing that proves its own quality.** All three have documented pain, a cheap first test, and no full production deployment that we found. They share one feature: the hard part is judging something hidden, not moving an arm. On the 10x goal, **no source we found proves a 10x gain for any project here.** Treat 10x as a target on one narrow measure, such as damaged parts per engine module or hours people spend inside a fuel tank. Do not promise it for a whole aircraft check. The ranking is our judgement. The evidence comes from search extracts, not full pages, and no patent search was done. "Not found in production" therefore does not mean "new".

## Three picks to start with

We scored projects on five things: strength of the pain evidence, how open the field looks, whether an outsider can test it on scrap, how hard approval is, and whether success can be measured objectively.

| Pick | Why it leads | First 10x target | Biggest threat |
|---|---|---|---|
| 1. Stuck-fastener robot | Works off the aircraft, on scrap parts, with a clear pass or fail | 10x fewer parts damaged during teardown | Engine makers working in private; too little value per part saved |
| 2. Unrecorded-work detector | Advises only and never touches the aircraft | 10x fewer unrecorded changes reaching closure | Airbus's camera system; false alarms; worker privacy |
| 3. Self-proving sealing | Backed by a recent US safety order | 10x less time from seal applied to seal accepted | Pre-coated fasteners; existing sealing-tool makers |

This assumes a small, well-funded team, commercial aviation, the US first, a prototype in 6-12 months, and no aircraft or repair certificate. Pick 1 also needs an engine shop to supply scrap parts. **With no partner yet, start with project 5 or 6 instead.** The last section shows how the order changes if that is wrong.

"Better" is the most believable 10x, followed by "less hands-on labor". "Faster overall" is the least believable. In one 2026 survey, **80% of respondents named piece-part availability as the top engine-shop issue**, ahead of labor ([Boston Warwick on the Oliver Wyman survey](https://www.bostonwarwick.com/blog/engine-mro-who-owns-the-queue-september-2026/)). A faster robot does not fix a missing part. A gentler one may save the part you have.

There is also a non-robot benchmark to beat. FedEx cut one heavy check from 32,715 to 21,535 hours by improving the process alone ([Lean Enterprise Institute](https://lean.org/?p=11744)). That is about a third.

## What "highly ambiguous" means: five tests

A project belongs on this list if it passes all five:

1. **Hidden state.** The robot must infer something it cannot see, such as stress, bond strength or a seized thread.
2. **No fixed script.** Each part arrives in a different condition.
3. **No agreed proof.** Nobody has settled what evidence is good enough.
4. **No full deployment found.** Pieces may exist, but the complete loop does not appear in production.
5. **A cheap, honest test.** You can learn within weeks whether the idea fails.

The fifth test separates an ambitious project from a vague one.

## The shortlist: 12 projects

These are in rough priority order. "Open" always means "we found no production deployment". The 10x measures and kill tests are our proposals. A kill test is the cheapest experiment that could end the project.

### 1. Stuck-fastener robot (engine teardown, then access panels)

- **What:** A robot feels how a bolt or screw responds, chooses vibration, heat, penetrant or cutting, and stops before it harms the part.
- **Pain:** Hot-section engine fasteners seize, and excess torque can shear them ([Procedia CIRP 2024](https://www.sciencedirect.com/science/article/pii/S2212827124007686)). On airframes, an older guide puts A320 access work at about 1,200 hours per heavy check ([Aircraft Commerce](https://www.aircraft-commerce.com/wp-content/uploads/aircraft-commerce-docs/Aircraft%20guides/A320%20FAMILY/ISSUE%2044-A320%20MTCE.pdf)).
- **Closest work:** A hand-operated vibration tool with a learned controller ([Procedia CIRP 2025](https://www.sciencedirect.com/science/article/pii/S2212827125008121)). A vision study on a real engine judged 69.6% of bolts removable by robot ([CIRP Annals 2025](https://www.sciencedirect.com/science/article/pii/S0007850625001106)).
- **Open:** Choosing the method, recovering from failure and protecting the part, across mixed engines. For panels, the open step is closing them again with a record for every fastener.
- **Hard because:** Each fastener's condition is unknown until you load it.
- **10x measure:** Damaged reusable parts per module.
- **Kill test:** 50 service-run seized fasteners, robot against mechanic.
- **Watch:** Engine shop MTU Maintenance Hannover is the industry partner in a German research project on vibration-assisted bolt removal ([DFG](https://gepris.dfg.de/gepris/projekt/504682644)). Check how far it has got. Wilder Systems holds a [2024 patent](https://patents.google.com/patent/US11995056) on robot fastener jobs. Get a legal review before fixing the panel design.

### 2. Unrecorded-work detector and closure check

- **What:** Cameras and a mobile robot compare the real aircraft with its records. They flag an opened panel, a missing bolt or a tool left inside. Debris like this is called FOD, for foreign object debris.
- **Pain:** Before the 2024 737 MAX 9 door-plug blowout, workers opened the plug without creating the required removal record. No quality inspection of the closure followed ([Manufacturing Dive](https://www.manufacturingdive.com/news/boeing-faa-inadequate-training-oversight-737-max-doorplug-blowout-ntsb/752872/)). A better defect detector would not have helped, because nobody called an inspection.
- **Closest work:** Airbus's AVIA cameras log expected tasks ([Acubed](https://acubed.airbus.com/blog/acubed/when-every-minute-counts-how-computer-vision-helps-technicians-focus-on-what-matters/)). A funded FOD Finder project includes Northrop Grumman ([ARM Institute](https://arminstitute.org/news/25-01-selections/)).
- **Open:** Catching *unexpected* work, and stating what was and was not seen.
- **Hard because:** Work can deviate in endless ways, views are blocked, and false alarms destroy trust.
- **10x measure:** Unrecorded changes that reach closure.
- **Kill test:** Hide seeded removals and objects in a mock fuselage. Count misses and false alarms per shift.

### 3. Self-proving sealing (new wings and fuel-tank repair)

- **What:** A robot prepares the surface, applies sealant, records every condition, and predicts whether the seal has bonded. A later version strips and reseals tanks with nobody inside.
- **Pain:** An airworthiness directive (a mandatory safety order) from the US regulator, the FAA, requires sealant checks in the center fuel tank of certain 787s, because required production inspections were not documented. **About 60 US-registered aircraft are affected** ([Federal Register](https://www.federalregister.gov/documents/2026/11/02/2026-22318/airworthiness-directives-the-boeing-company-airplanes)). Repair staff also enter tanks in breathing gear, exposed to toxic and flammable material ([DLR](https://elib.dlr.de/213114/1/aerospace-12-00156.pdf)).
- **Closest work:** A maker of automatic sealing tools says Airbus has started production use ([ASA](https://asa-ss.com/who-we-are/), vendor claim). Researchers have monitored force and bead shape during sealing ([IJAMT 2023](https://link.springer.com/article/10.1007/s00170-023-11110-z)).
- **Open:** Evidence of adhesion that a quality authority accepts without a destructive test.
- **Hard because:** A bead can look perfect and not be bonded.
- **10x measure:** Time from seal to accepted inspection. For repair, human hours in the tank.
- **Kill test:** Make coupons with hidden contamination and predict which fail before pulling them.

### 4. Teardown robot that keeps each part's history

- **What:** Robots harvest useful parts from retired aircraft and record identity, position, torque and condition. A second cell checks whether any incoming part matches its paperwork.
- **Pain:** One UK fraud case involved **over 60,000 engine parts sold with forged certificates** ([UK Serious Fraud Office](https://www.gov.uk/government/news/sfo-secures-4-year-prison-sentence-for-aircraft-parts-fraud)). One dismantler quotes 3-5 weeks per aircraft ([ecube](https://www.ecube.aero/ecube-eol/)).
- **Closest work:** Tarmac Aerosave cuts fuselages with a wire gantry, but teams remove components by hand ([Tarmac Aerosave](https://tarmacaerosave.aero/aircraft-recycling/)). Alitheon recognizes parts it has already enrolled ([Alitheon](https://alitheon.com/aerospace)).
- **Open:** Harvesting without damage while creating accepted evidence, and checking parts nobody has enrolled.
- **Hard because:** Corrosion, hidden connectors and undocumented changes are normal.
- **10x measure:** Touch-hours per part on 20-30 accessible parts.
- **Kill test:** Strip one scrapped avionics bay and compare time, damage and records with a mechanic.
- **Watch:** Engines may be 80-90% of part-out value ([Susrac, citing AerSale](https://susracproject.com/articles/how-an-aircraft-is-parted-out/)). Airframe parts may not repay the robot.

### 5. Digital straightener, growing into a casting repair cell

- **What:** A robot scans a warped part, pokes it to infer hidden stress, then peens or presses it true. Peening means many small controlled hits. Later, the same cell grinds, welds and re-inspects castings.
- **Pain:** Correcting distorted parts is generally manual and depends on operator skill ([US 11498183](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/11498183)). A casting start-up's founder says post-casting rework is more than half of foundry labor ([Land Offset](https://forum.landoffset.com/t/fabri-mit-spinout-discloses-13-5m-in-cumulative-funding-for-automated-investment-casting/362), interested party, secondhand).
- **Closest work:** Hammer peening has corrected distortion in aerospace aluminum ([Madariaga et al.](https://www.osti.gov/biblio/2205053)). Robots already grind aerospace castings ([Foundry Mag](https://foundrymag.com/finishing/media-gallery/55296326/automated-foundry-grinding-improves-productivity-and-efficiency-for-aerospace-manufacturer-weiler-abrasives), vendor).
- **Open:** One planner that handles parts it has not seen, and the full find-decide-grind-weld-check loop.
- **Hard because:** Many stress patterns give the same shape, and each fix changes the next.
- **10x measure:** Skilled hours per part brought into tolerance.
- **Kill test:** Correct unseen warped coupons in fewer hits than an expert, with no loss of fatigue life.

### 6. Bag-and-prove robot for composites

- **What:** A two-armed robot seals a vacuum bag over any composite part, finds leaks, fixes them, and strips the bag after curing.
- **Pain:** Even an automation-first start-up advertises for technicians to build, leak-test and remove bags by hand ([Layup Parts job post](https://jobs.lever.co/layup/d7014326-cb56-4566-847d-808bbca0fe0e)). No reliable labor-hours figure was found.
- **Closest work:** A German research team worked on one large part. An interviewee said automation could make bagging **about 10x faster, but at high cost** ([CompositesWorld](https://www.compositesworld.com/articles/automated-aerocomposites-production-liquid-molding-or-welded-thermoplastic)). It is an expectation for one shape, not proof.
- **Open:** Many shapes, pleats, leak repair and bag removal in one cell.
- **Hard because:** The film is clear and floppy, the tape is sticky, and a bad bag can scrap the part.
- **10x measure:** Hands-on time per accepted bag.
- **Kill test:** Five different tool shapes, no reprogramming, and a set leak limit.

### 7. Bond "birth certificate" robot

- **What:** A robot controls and records each step of a glued joint, then applies a local proof load.
- **Pain:** An FAA paper says inspection cannot assure bond quality ([FAA/NIAR](https://faa.niar.wichita.edu/Portals/0/CompositeMtg_FAAFile(8)_AC-Content_2015.pdf)). Critical bonded repairs therefore face size limits ([FAA](https://www.faa.gov/media/34386)).
- **Closest work:** Laser proof testing ([CompositesWorld](https://www.compositesworld.com/articles/laser-bondline-inspection-becomes-reality)) and Lufthansa Technik's mobile robot, which cuts the repair area ([CAIRE](https://www.lufthansa-technik.com/en/caire-repair-robot)).
- **Open:** Linking all steps to a strength that authorities accept.
- **Hard because:** True strength is known only by breaking the joint. This is as much a certification argument as a machine.
- **10x measure:** Share of weak bonds missed. Speed is not the prize.
- **Kill test:** Predict the strength of blind, contaminated coupons before breaking them.

### 8. Wiring robot for tight spaces

- **What:** A robot fits floppy wire bundles in new fuselages, or gently parts and cleans old bundles behind panels.
- **Pain:** FAA guidance says contamination can degrade wiring and block effective visual inspection ([AC 25-27A](https://www.faa.gov/documentLibrary/media/Advisory_Circular/AC_25-27A.pdf)). No hours data was found.
- **Closest work:** In one bench trial, people routed two harnesses in about 2 to 2.5 hours. **Robots took over 3 hours for each** ([Assembly Magazine](https://www.assemblymag.com/articles/99559-robot-assisted-assembly-of-wiring-harnesses-for-airplanes)). A recent lab robot handled up to five clips ([arXiv](https://arxiv.org/html/2510.19268v2)).
- **Open:** Physical work at aircraft scale.
- **Hard because:** The bundle can take endless shapes, and damage can be invisible.
- **10x measure:** Zones inspected without disturbance, or right-first-time clamps.
- **Kill test:** Move aged scrap bundles, then test electrically for new damage.

### 9. First-article cell for a part it has never seen

- **What:** The cell reads the drawing, chooses gauges, holds the part, measures it and drafts the report. First article inspection is the full check of the first part made.
- **Pain:** A software seller estimates 4-8 engineer hours per part for the paperwork alone ([Inteliscience](https://inteliscience.net/services/automated-first-article-inspection-as9102-for-siemens-nx/), vendor).
- **Closest work:** Drawing-markup and form-filling software is already sold ([1factory](https://www.1factory.com/fai-ballooning-software.html)).
- **Open:** The physical half: holding, probing and stating measurement uncertainty.
- **Hard because:** The designer's intent and the fixturing are judgement calls.
- **10x measure:** Engineer hours from finished part to reviewable report.
- **Kill test:** 20 unseen parts against an expert's results.

### 10. Defect-to-rework robot

- **What:** A robot measures a defect and AI agents draft the analysis. An engineer signs, then the robot does one approved repair and rechecks it.
- **Pain:** More than 900 fasteners per aircraft were reported tightened from the wrong side on some undelivered 787s ([CNBC/Reuters](https://www.cnbc.com/2024/06/13/boeing-investigates-quality-problem-on-undelivered-787s-reuters-sources-say.html)).
- **Closest work:** An AI engineering-analysis tool reports 88.3% accuracy on 60 problems ([preprint](https://www.researchsquare.com/article/rs-11951206/v1)). That is far too low to use unchecked.
- **Open:** Joining record, measurement, approval and physical repair.
- **Hard because:** Every job differs, and approval carries legal authority.
- **10x measure:** Days from defect found to defect closed.
- **Kill test:** Replay closed cases blind and compare with the signed decisions.

### 11. Channel crawler for 3D-printed parts

- **What:** A robot cleans internal passages in printed metal parts, then proves they are clear.
- **Pain:** Finishing is **roughly 30% of metal printing cost, and some firms say nearer 60%** ([Fraunhofer IAPT](https://iapt.fraunhofer.de/content/dam/iapt/flyer/Fraunhofer_IAPT_Flyer_Supportstudy_A4.pdf)). NASA has reported blocked channels from leftover powder ([NASA 2017](https://ccmpp.gsfc.nasa.gov/2017_presentations/15_Edwards.pdf)).
- **Closest work:** Solukon sells powder-removal machines ([3D ADEPT](https://3dadept.com/depowdering-3d-printed-parts-up-to-1000-kg-with-ultrasonics-or-not-hello-sfm-at850/)).
- **Open:** Sensing leftover powder and adapting until the part is proven clean, without a full CT (3D X-ray) scan.
- **Hard because:** There is no line of sight, and fused powder acts like solid metal.
- **10x measure:** CT hours per accepted part.
- **Kill test:** Seed parts with powder, predict blockages blind, then check by CT.
- **Watch:** This could become a feature of someone else's machine.

### 12. One robot for all gate connections

- **What:** A mobile arm opens panels and connects power, air, water and waste. Fuel comes last.
- **Pain:** Researchers say most turnaround tasks involve handling hoses, cables and hatches ([University of Illinois](https://experts.illinois.edu/en/publications/towards-automation-of-apron-services-a-theoretical-framework-for-/)). No minutes-per-task data was found.
- **Closest work:** A Schiphol, KLM and NEURA (a robot maker) project has plugged in ground power as a proof of technology ([Schiphol](https://www.schiphol.nl/en/innovation/blog/pioneering-autonomous-gpu-connection-for-a-sustainable-future/)). A [2025 patent](https://patentsgazette.uspto.gov/week27/OG/html/1536-2/US12351343-20250708.html) covers water and waste.
- **Open:** Several services and several aircraft types from one robot.
- **Hard because:** Panels vary, hoses are stiff, weather interferes and the skin is fragile.
- **10x measure:** Staff-minutes per connection, not turnaround time.
- **Kill test:** Dry connectors on panel mock-ups from two aircraft families.

## The longlist: 13 more candidates

MRO below means maintenance, repair and overhaul: the shops that keep aircraft flying.

| Area | Project | Why it is not on the shortlist |
|---|---|---|
| Assembly | Robot crew inside closed wing boxes | About 20 years of demonstrators; [Collarbot](https://www.electroimpact.com/products/robots/specialtyrobots.aspx) and [Bravura](https://www.compositesworld.com/news/loop-technology-develops-robotic-arm-for-wing-box-inspection) exist |
| Assembly | Fixtureless joining that closes gaps safely | Large prize, but hard to certify; [FRAME 2.0](https://arminstitute.org/projects/fixtureless-robotic-assembly-and-manufacturing-environment-frame-2-0/) is well placed |
| Assembly | Tubing, insulation and cabin fitting | Looks open, but the pain data is weak |
| Quality | Touch robot for hidden fasteners and seals | Better as a sensor module for projects 2 and 3 |
| Quality and MRO | Dye-penetrant crack inspection and part sorting | Crowded; must prove detection of rare cracks |
| Machining | Fixture-free thin-wall machining | Mirror milling is established; no scrap baseline found |
| Fabrication | Robot blacksmith that controls metal strength | The US Air Force's [research lab](https://afresearchlab.com/afrl-successfully-field-tests-ai-robot-to-improve-daf-manufacturing-capability/) and Ohio State lead; capital-heavy |
| 3D printing | Printer that detects, heals and proves flaws | More machine control than robotics; acceptance is unsettled |
| MRO | On-wing engine repair | [Rolls-Royce](https://www.flightglobal.com/mro/farnborough-rolls-foresees-boreblending-robot-within-few-years/128961.article) tested this by 2018; needs the engine maker |
| MRO | Overnight wheel and brake change | No prototype found, but no cost data either |
| MRO | Diagnose and strip failed components | Plausible, but shop baselines are missing |
| Distribution | Mobile make-and-prove cell for stranded aircraft | Demand for simple printable parts is unknown |
| Servicing | Narrowbody bag loading or cabin reset | [Unseq](https://ioplus.nl/en/posts/unseq-wants-to-remove-humans-from-one-of-aviations-toughest-jobs) and [JAL/GMO](https://ai-robotics.gmo/en/news/article/jal/) are already in |

## Crowded areas to avoid as headline projects

- **Drone visual inspection.** Airbus has cleared two suppliers, and Delta has FAA authorization across its fleet ([Aviation Week](https://aviationweek.com/mro/emerging-technologies/aircraft-inspections-drones-accelerate-toward-next-evolution)).
- **Engine photos and clean assembly.** Pratt & Whitney reports robots doing both in Singapore ([AIN](https://www.ainonline.com/aviation-news/air-transport/2026-02-02/pratts-eagle-services-asia-engine-mro-leverages-automation)).
- **Robotic sheet forming.** Machina Labs is well funded ([SAE](https://saemobilus.sae.org/articles/machina-labs-reshaping-defense-manufacturing-ai-driven-7-axis-robotics-26aerp05_01)).
- **Sanding and surface finishing.** GrayMatter already serves aerospace ([GrayMatter](https://factory.graymatter-robotics.com/robotic-surface-finishing-systems-what-manufacturers-need-to-know-about-physical-ai-automation/)).
- **AI-run machine shops.** Isembard plans 25 factories ([Automation.com](https://www.automation.com/article/isembard-raises-50-million-usd-series-a-open-25-ai-powered-factories-aerospace-defense)).
- **Parts warehouses and airside tugs.** Satair runs 23 storage robots in Singapore ([Swisslog](https://www.swisslog.com/en-us/case-studies-and-resources/case-studies/2026/04/satair-sg-autostore-aerospace-logistics)). JAL has run a driverless tractor commercially since December 2025 ([JAL](https://press.jal.co.jp/en/release/202610/009793.html)).

One rival deserves special attention. ST Engineering is testing physical AI on complex, unstructured maintenance tasks with Singapore's research agencies ([Aviation Week](https://aviationweek.com/mro/aircraft-propulsion/st-engineering-opens-changi-creek-mro-hangar-new-tech-testbed)). It could be your strongest competitor or your best partner.

## Robot AI can plan and recover, but cannot vouch for itself

Today's best robots do short, repeated tasks well with help nearby. Boston Dynamics reported 98% completion in a week-long factory pilot. **A person still stepped in about every 20 minutes, and the robot ran at about half the needed speed** ([The Robot Report](https://www.therobotreport.com/boston-dynamics-targets-2x-speed-improvement-after-atlas-pilot/)). Outside testing of an older general-purpose model found placement errors up to 2.2 cm ([arXiv](https://arxiv.org/html/2509.23121v1)).

The arithmetic is unforgiving. At 99% success per step, 100 independent steps all succeed only about 37% of the time. To claim 99.9% success with 95% confidence, you need roughly 3,000 straight successes.

Boeing's history adds a second warning. It dropped its 777 fuselage robots in 2019 after trouble keeping the inside and outside robots in sync. Robots kept drilling, and people went back to inserting fasteners ([Fortune/Bloomberg](https://fortune.com/2019/11/14/boeing-humans-robots-777-jet/)).

**The design rule that follows:**

- Use learned AI to see, plan, search and recover from failure.
- Use calibrated sensors, force limits and fixed control for the final contact.
- Use a separate, independent measurement to accept the result.

Skip humanoids unless human-only access is the real constraint. We found no evidence that favors them for precision work.

## Certification: the robot does, a person decides

We found no approved route today for AI to make the final accept-or-reject call on aircraft work. The practical path is to qualify the process and keep the AI advisory.

**The FAA is opening the door part way.** Draft guidance would let drones, robots and remote tools support maintenance inspection. Qualified people must still make the final determination, and comments close on January 29, 2027 ([AVweb](https://avweb.com/aviation-news/faa-guidance-for-remote-aircraft-inspectio/)). Sources conflict on one point. AVweb says AI-based approvals are prohibited, while another summary says the draft [sets no procedure for them](https://avi-go.com/news/articles/591c2b41d73f3b08e471cab877543453). Read the official draft before relying on either summary. A [related FAA draft, AC 21-RTAM](https://www.faa.gov/aircraft/draft_docs/afs_ac/AC_21-RTAM_Coord_Copy.pdf), covers remote technology more broadly and may be a separate document. Drafts may change.

**Europe is moving too, but slowly.** EASA, the EU regulator, has proposed AI trust rules covering assistance and human-AI teaming ([NPA 2025-07](https://www.easa.europa.eu/document-library/notices-of-proposed-amendment/npa-2025-07)). A second proposal is planned for Q2 2027 ([EASA paper](https://www.icao.int/sites/default/files/APAC/Meetings/2026/2026%20DGCA61/Agenda%20Item03-Aviation%20Safety/61-DP-03-06_EASA_EASA-APPROACH-TO-ARTIFICIAL-INTELLIGENCE-IN-AVIATION.pdf)).

Our suggested ladder is below. Confirm it with the regulator and your first customer:

1. **Shadow mode.** The robot runs beside the normal process and its output is not used.
2. **Second reader.** It flags issues and a person decides.
3. **Fixed process.** Freeze the software, qualify it on real parts, and requalify after any change.
4. **Exception review.** People check only the flagged cases. This needs explicit agreement.

Without a certificate, you need a partner. In the US that is usually a certified repair station, known as a Part 145 station. Off-aircraft teardown looks easiest to start. Large bonded repairs look hardest.

## A 12-month plan for the stuck-fastener robot

**This is a proposal.** The thresholds are starting points to agree with your partner, not sourced standards.

| Months | Work | Go/no-go gate |
|---|---|---|
| 0-2 | Sign a partner. Get scrap hot-section modules. Time and score mechanics doing teardown. Run a patent search. | **Go** if the partner supplies parts and measured damage costs justify a product. **Stop** if damage is rare or cheap. |
| 2-4 | Build a bench cell: arm, force-torque sensing, cameras, one vibration tool. Log every torque-angle curve. Run the 50-fastener test. | **Go** if damage is no worse than the mechanic's and the robot always stops within its force limit. |
| 4-7 | Add heat, penetrant and cutting. Train the system to choose a method and recover. Hold back whole modules as unseen tests. | **Go** if it frees most unseen fasteners without help, and correctly hands over the rest. |
| 7-10 | Work on full modules with mixed fasteners. Count every human rescue. Have a separate sensor check for damage. | **Go** if hands-on time falls clearly and rescues keep dropping. |
| 10-12 | Run a blind side-by-side trial at the partner. Build the evidence file. Meet the regulator. | **Scale** if the data supports a large cut in damage. **Pivot** to retired-aircraft teardown if the tool works but engine value is weak. |

Do not oversell the 50-fastener test. Zero failures in 50 tries shows only that the damage rate is probably below about 6%. Showing it is below 1% takes about 300 clean tries. **So month 4 can kill the idea, but it cannot prove 10x.** Budget for enough scrap parts from day one.

Keep one track separate: seal coupons for pick 3 are cheap to make. Running them alongside gives you a fallback.

## What we are missing

**Questions for you. The answers could change the order:**

| If this is true | Then lead with |
|---|---|
| You have an engine-shop partner | Stuck-fastener robot (no change) |
| You have an aircraft maker or major supplier | Unrecorded-work detector or self-proving sealing |
| You have an airframe MRO or airline | Access panels, then no-entry fuel-tank repair |
| You have a dismantler or parts distributor | Teardown with part history |
| You have no partner yet | Digital straightener or bag-and-prove; both can start on a bench |
| You have 3 years or more | Bond birth certificate or fixtureless joining |
| You target defense | Fixtureless joining, robot forging or the mobile repair cell; expect export controls |

Also tell us your budget, your in-house skills, and which single measure matters most: hours, flow time, defects or cost.

**Evidence gaps to close before spending heavily:**

- **Real hours.** We found no current public breakdown by task for sealing, wiring, bagging, access or teardown. Start with a time study.
- **Prior art.** No systematic patent search was done. Company-internal, defense and Chinese-language work is probably under-counted.
- **Full documents.** Open every key source before quoting it outside the team. Many performance figures are vendor claims.
- **Demand.** We ran no customer interviews. Ten calls to repair shops may teach you more than another month of reading.
- **Numbers we left out as too weak.** These are the hourly cost of a grounded aircraft, casting lead times, and an old $290M distortion-cost figure whose time period is disputed.
- **Not researched in depth.** Helicopters, space hardware, worker injury data, liability insurance, and union or privacy rules for camera monitoring.

**Suggested next step:** pick one partner type from the table, then run the two-month baseline. It will tell you more about 10x than any published source we found.
