# Oceara Robotics — O-01 technical proposal for CIIE IIT (ISM) initial review

**Prepared:** 27 November 2026  
**CIIE adaptation:** 29 November 2026  
**Applicant:** Prakash Chand Jain — Founder / individual student innovator  
**Academic status:** Full-time undergraduate B.Tech student in Information Technology at Bharati Vidyapeeth College of Engineering, Pune  
**Venture status:** Oceara Robotics is not yet incorporated; no DPIIT Startup Recognition certificate is held at present.  
**Technical stage:** Pre-prototype. Initial system architecture and top-level subsystem requirements are defined; no physical O-01 vehicle has been built or underwater-tested.  
**Contact:** p9340297@gmail.com | https://oceara-robotics.vercel.app/

## 1. Executive summary

Oceara Robotics is developing O-01, a tethered underwater robot intended to help marine and infrastructure teams find, visually inspect and document known submerged objects or obstructions in shallow water. The first alpha is deliberately narrow: operator-supervised observation, video / image capture, basic test context and a structured inspection record that can support a follow-up decision. The first proof is not a cleaning robot or an autonomous underwater worker.

The immediate request to CIIE IIT (ISM) Dhanbad is for an initial review of the O-01 concept and its bounded first experiment, guidance on a suitable pre-incubation / prototype-support route, and—where available—access or referrals to qualified engineering guidance, fabrication / electronics facilities and a supervised controlled-water test environment. The project is seeking a practical route to move from design documents to a safe, measured first physical experiment.

**First alpha boundary:** a tethered, operator-supervised inspection test of a known submerged target using a protected camera / light rig, measured site markers and repeatable observations. No unsupervised navigation, autonomous localization, gripping, debris extraction or physical intervention is claimed.

## 2. Problem hypothesis and intended output

Submerged inspection is useful only when the target, viewing conditions and observation context can be understood and compared. Oceara's hypothesis is that a low-cost tethered observation platform, paired with a simple marked-site reference and disciplined record format, could make selected repeat inspections easier to review. This is a hypothesis to test, not a claim that current operator workflows are inadequate or that savings have been demonstrated.

The proposed output is a mission record containing site / test area, date and time, observation ID, image or video reference, operator notes, target description, marker-grid / site-relative reference (where measured), test conditions and recommended follow-up.

## 3. Proposed technical scope and work packages

The six-week discovery experiment is designed to de-risk the smallest inspection workflow first. It may use a protected camera-and-light test rig with a tethered frame; the decision to include any propulsion / control component in this first experiment will be made with the engineering reviewer after requirements and safety review. Full vehicle integration is a later gate.

| Work package | Activity | Output / evidence |
|---|---|---|
| WP0 — Design and safety review | Review the test scene, enclosure approach, tether, electrical path, deployment / recovery and stop conditions. Freeze minimum alpha requirements. | Reviewed scope, risk list, equipment specification and test checklist. |
| WP1 — Test fixture and rig | Prepare a simple protected camera / light rig, tether, strain relief and frame / ballast as approved by the reviewer. Record wiring and configuration. | Bench-checked assembly record, configuration sheet and dry-test results. |
| WP2 — Enclosure and safety checks | Run engineer-defined enclosure / leak checks and electrical inspection before any wet test. Rehearse emergency stop and recovery steps. | Documented check results; wet tests proceed only after safety sign-off. |
| WP3 — Controlled-water observation | Observe a known submerged object in a tank / pool under declared visibility and lighting conditions. Use a physical marker grid or measured site reference. | Unedited video / image files, test sheet and target / observation records. |
| WP4 — Repeatability and review | Repeat the inspection from declared start positions; record setup time, usable footage, observation consistency, failures and limitations. Review findings with practitioners where possible. | Comparison table, failure log, updated requirements and next-stage go / no-go recommendation. |

## 4. Equipment and facility requirements

| Capability / facility | Items or access requested | Scope / notes |
|---|---|---|
| Mechanical design and fabrication | Engineering review of frame / guard concept; basic hand tools, fasteners, suitable small fabrication / machining route, and measuring tools as required by approved drawings. | Exact processes and materials to be selected only after engineering review; no fixed machinery specification is assumed. |
| Camera and lighting | Underwater-capable camera / protected camera housing, LED lighting, mounting brackets and a laptop / recorder for timestamped video. | Initial clear-water test envelope; report limitations rather than claim performance in turbid water. |
| Tether and electrical bench | Tether / cable, suitable connectors, cable glands, strain relief, current-limited bench supply, fused protection, multimeter and emergency-stop hardware. | Voltage, current, connector and isolation choices to be approved by qualified engineering staff. |
| Enclosure and leak-test capability | Sealed enclosure, seals / penetrators and an engineer-approved leak / pressure test arrangement. | No depth rating will be stated until enclosure design and test method are reviewed and documented. |
| Controlled-water test facility | Supervised tank / pool access, safe deployment / retrieval area, known submerged targets, marker grid, low-current test conditions and basic lighting controls. | First experiment only; no live hydropower intake or operational plant trial is proposed. |
| Logging and measurement | Laptop, video / image storage, time log, test sheet, measured target grid and basic tools for repeatable setup. | Record raw data and unsuccessful runs; distinguish measured values from operator judgement. |

Deferred from the first alpha: sonar, autonomous navigation / localization, complex manipulation, gripping, suction, debris extraction and field deployment. These may be reconsidered only after user discovery and engineering review.

## 5. Six-week schedule and acceptance evidence

| Period | Work | Deliverable |
|---|---|---|
| Weeks 1–2 | Confirm one controlled-water scene, known target, marker grid, reference measurements, preliminary safety checklist and component choices. Review enclosure / tether / power assumptions with an engineer. | Frozen experiment protocol, reviewed risk list and purchasing specification. |
| Weeks 3–4 | Fabricate / assemble the protected camera-and-light test rig and tethered frame; complete dry checks and engineer-approved enclosure checks. | Inspectable test rig, configuration record, bench video and safety checklist. |
| Week 5 | Run repeated controlled-water inspections from declared start positions and record the same known target / marker grid. | Unedited recordings, completed run sheets, repeatability and failure data. |
| Week 6 | Analyse results, document limitations and review what should be changed before adding more subsystems. | Short technical report, updated requirements, next-stage BOM plan and go / no-go decision. |

### Proposed measurement scorecard

| Measure | How it will be recorded | Interpretation boundary |
|---|---|---|
| Usable footage | Share of a run that meets a pre-agreed visibility / framing rule, with the rule written before testing. | Not a universal image-quality claim; applies only to declared test conditions. |
| Target record quality | Whether the known target receives an observation ID, media reference, operator note and marker-grid reference. | Human-reviewed; no AI detection accuracy claim. |
| Revisit consistency | Repeat the same observation from declared start positions and compare against the test grid / physical markers. | Grid-relative only; not GPS or centimetre-accurate underwater localization. |
| Setup time and reliability | Record setup duration, completed runs, faults, tether issues and all stop events. | Report failures as well as successful runs. |

## 6. Indicative budget

The figures below are planning estimates previously shared for a bounded discovery experiment. They are not supplier quotations, procurement commitments or a final engineering budget. They will be revised to match CIIE's facilities or partner referrals, technical recommendations and confirmed eligible expense heads.

### Phase A — six-week discovery experiment

| Item | Planning amount (INR) |
|---|---:|
| Camera and lighting test components | 5,000 |
| Sealed enclosure, cable glands and basic waterproofing materials | 4,000 |
| Test frame, ballast and protective guards | 3,000 |
| Tether, connectors and strain-relief materials | 4,000 |
| Basic propulsion / control test components (only if approved by reviewer) | 5,000 |
| Fabrication, controlled-water access and test consumables | 3,000 |
| Contingency | 1,000 |
| **Total requested planning ceiling for Phase A** | **25,000** |

Later integrated demonstrator: the founder has used an indicative planning envelope of approximately INR 10,00,000 for a later integrated vehicle build and controlled-water validation. This is a separate, unquoted planning target, not part of the Phase A INR 25,000 experiment and not a purchase request to CIIE. It must be rebuilt from engineering-approved requirements and comparable supplier quotations before any formal funding request.

## 7. Safety, boundaries and support requested

| Safety gate | Required practice before any wet test |
|---|---|
| Design / electrical review | A qualified engineering reviewer must confirm the power path, isolation / protection, wiring, connectors and test conditions. Do not proceed on an unreviewed electrical arrangement. |
| Enclosure / leak check | Use an engineer-defined enclosure and leak / pressure test method. Record conditions and inspect before and after every wet run. Do not claim a depth rating until validated. |
| Tether and recovery | Review strain relief, routing, snag risk, deployment and retrieval procedure. Maintain a safe recovery method and a responsible test operator. |
| Stop conditions | Stop and recover on water ingress, electrical anomaly, loss of control, tether snag, unexpected vehicle behaviour or unsafe human access. Verify emergency stop before wet operation. |
| Test environment | Begin in a controlled tank / pool with known targets and a protected perimeter. No live hydropower intake or operational plant trial is proposed in this first experiment. |

### Specific support requested from CIIE IIT (ISM) Dhanbad

- A short technical fit review of the bounded O-01 alpha and the proposed first experiment before the Evaluation Committee or a suitable technical reviewer.
- Guidance from a qualified mechanical / mechatronics / underwater-systems reviewer on frame, enclosure, tether, power and safe test boundaries.
- Advice on suitable fabrication and electronics-bench facilities, with a quote or facility-use estimate where available.
- Access to a supervised controlled-water test environment, or referral to a suitable partner facility, if CIIE's technical team considers the test safe and feasible.
- Advice on whether an unincorporated individual student innovator from Pune can enter pre-incubation or a facility-support route, and the documents needed.
- A practical recommendation for CIIE's pre-incubation route and any suitable next-step prototype grant after the scope, eligibility and cost are reviewed.

## 8. Applicant and venture status

Oceara Robotics is currently an unincorporated, founder-led project. The applicant is a full-time undergraduate B.Tech student in Information Technology at Bharati Vidyapeeth College of Engineering, Pune. No Certificate of Incorporation or DPIIT Startup Recognition certificate is available at this stage. The applicant is not representing that the college owns, sponsors or has formally validated O-01. Any institutional permission or IP / NOC arrangement required by a specific funding programme will be clarified before submission.

The founder's current strength is software systems, AI / ML and product / system architecture. Dedicated hands-on mechanical, waterproofing, propulsion and underwater-controls leadership is a capability gap being addressed through technical reviewers, facility partners and potential team formation. No physical vehicle, field test, paid pilot, signed customer commitment or Oceara revenue is claimed.

**Requested next step:** a 20–30 minute initial discussion with CIIE to confirm whether the proposed Phase A experiment is feasible, what relevant facilities / partner referrals are available, what safety conditions apply and which pre-incubation or prototype-support route is appropriate.

---

*Non-confidential. Adapted for CIIE IIT (ISM) Dhanbad's initial review from Oceara's O-01 Product & Proof Plan and current discovery-experiment planning documents. Technical assumptions and planning costs remain subject to independent engineering review and written quotations.*
