# Oceara Robotics — CIIE IIT (ISM) recorded design walkthrough

**Prepared:** 29 November 2026  
**Target duration:** 5–6 minutes  
**Format:** Narrated slide/design walkthrough — not a physical hardware demo  
**Audience:** CIIE IIT (ISM) initial evaluation / pre-incubation review

## Recording rules

- Put this sentence on the opening slide and keep it visible: **“O-01 is pre-prototype. No physical vehicle has been built or underwater-tested.”**
- Do not use a rendered concept visual in a way that looks like prototype photography. Label every concept drawing as an illustration.
- Do not show simulated performance, depth ratings, test footage, customer sites or measured results unless they genuinely exist and are clearly attributed.
- Use the existing investor overview and technical proposal as the source of truth. The presenter should say “proposed”, “intended” or “to be validated” for unproven capability.
- Do not describe O-01 as autonomous, AI-enabled underwater navigation, a cleaning robot, a debris-extraction system or a field-ready ROV.

## Slide-by-slide walkthrough and voiceover

### 0:00–0:35 — Title and current status

**On screen:** Oceara Robotics / O-01 — Underwater inspection with repeatable evidence. Add a status strip: “Concept and requirements stage | No physical prototype | No underwater test results”.

**Voiceover:**

“Hello, and thank you to the CIIE IIT (ISM) team for considering Oceara Robotics. I’m presenting O-01, a proposed tethered, operator-supervised underwater inspection platform for submerged hydropower intake structures and trash racks.

I want to be clear about the current stage. We have developed an initial system architecture, top-level requirements and a proposed validation plan. We have not built or underwater-tested a physical vehicle. This presentation is a design and experiment walkthrough, not a hardware demonstration.”

### 0:35–1:20 — The problem hypothesis

**On screen:** A simple workflow diagram: submerged asset → operator inspection → images/video → inspection record → maintenance review. Label it “Problem hypothesis — to be validated with operators”.

**Voiceover:**

“The problem we are investigating is not simply how to capture more underwater video. It is whether selected submerged inspections can produce a more consistent and reviewable record.

At present, a video may be difficult to compare across visits without a clear target reference, timestamps, observation notes and declared test conditions. We have not yet validated how large this problem is at different hydropower sites, how operators solve it today, or whether they would pay for a different workflow. That is why operator and contractor interviews are an important part of the programme.

Our first buyer hypotheses are hydropower operations and maintenance teams, and specialist underwater-inspection contractors.”

### 1:20–2:05 — What O-01 is intended to do

**On screen:** Concept block diagram, each block labelled “proposed”: tethered platform / operator control / camera and lighting / basic telemetry subject to sensor selection / surface recording and inspection record.

**Voiceover:**

“O-01 is scoped as a tethered inspection platform with the operator making the decisions. The intended observation system uses a camera and lighting for close-up visual evidence. A tether and surface station provide a managed control and recovery path. Basic depth or orientation context may be included after the sensor selection is reviewed.

The other important output is the inspection record: a timestamped media reference, target or zone identifier, operator notes, marker-grid or site-relative reference where measured, and the conditions under which the observation was made.

The exact frame geometry, propulsion, electrical architecture, enclosure, sensors and interfaces are not frozen. These need review by people with mechanical, electrical and underwater-systems experience.”

### 2:05–2:50 — Scope boundaries

**On screen:** Two columns: “Rev A focus” and “Not in Rev A”.

**Voiceover:**

“The first version is deliberately narrow. It is intended to prove operator-supervised visual observation and repeatable evidence capture under controlled conditions.

It does not include autonomous navigation, autonomous localization, AI defect diagnosis, sonar, manipulation, gripping, debris extraction, cleaning or repair. We are not claiming that it can replace divers or specialist inspection methods. These features are outside the present proof and would require separate user evidence, engineering and safety validation.”

### 2:50–3:45 — The first experiment

**On screen:** Six-week sequence: review and freeze requirements → prepare protected camera/light rig → dry checks and enclosure review → controlled-water observation → repeat from declared start positions → compare records and decide next step.

**Voiceover:**

“Our immediate experiment is not a full vehicle build. It is a bounded six-week discovery experiment. The smallest practical version may be a protected camera-and-light rig with a tethered frame, strain relief and a known submerged target. Whether any propulsion or control component is included will be decided with the engineering reviewer after the requirements and safety review.

We would use a measured marker grid and repeat observations from declared start positions. We would retain the original media and record the test conditions, setup time, faults and unsuccessful runs.

The measures are deliberately simple: the proportion of footage that meets a pre-agreed usability rule, whether the target can be identified consistently in the inspection record, repeatability against the physical marker grid, setup time, completed runs and fault events. The acceptance thresholds will be agreed before the test. No results have been achieved yet.”

### 3:45–4:35 — Safety and test gates

**On screen:** Five gates: qualified design/electrical review; enclosure and leak-test method; tether/strain relief and recovery; emergency stop and stop conditions; supervised tank/pool only.

**Voiceover:**

“Safety is a gate, not a slide at the end. Before any wet test, a qualified reviewer must check the electrical path, isolation and protection, enclosure approach, seals and penetrators, tether routing, strain relief, deployment and recovery method, and emergency-stop procedure.

A test must stop on water ingress, electrical anomaly, loss of control, tether snag or unsafe human access. We will not state a depth rating until an appropriate enclosure design and test method have been reviewed and documented.

The first experiment is limited to a supervised controlled tank or pool. No live hydropower intake or operational plant trial is proposed at this stage.”

### 4:35–5:15 — Budget and development sequence

**On screen:** Two separate budget boxes:
- Phase A: ₹25,000 planning ceiling, six-week discovery experiment, subject to review/quotes.
- Later integrated demonstrator: approximately ₹10 lakh unquoted planning envelope, not the immediate request.

**Voiceover:**

“The bounded Phase A experiment has a planning ceiling of ₹25,000. This is not a supplier quotation or a request for unconditional funding. We will revise the scope against the facility, engineering recommendations and dated quotations.

A later integrated demonstrator has an indicative planning envelope of approximately ₹10 lakh. It is a separate stage, not part of the Phase A experiment and not the immediate ask. We will rebuild that budget only after the first review, requirements freeze and evidence gates.”

### 5:15–5:55 — What we are asking CIIE to evaluate

**On screen:** Four requests: technical review; pre-incubation guidance; engineering/fabrication mentor or referral; supervised controlled-water test route or referral.

**Voiceover:**

“We are asking CIIE IIT (ISM) to evaluate whether this is a suitable pre-incubation project and what the next practical step should be. Specifically, we would value a technical review of the bounded experiment, guidance on mechanical and mechatronics expertise, advice on fabrication and electronics facilities, and—if feasible—a supervised controlled-water test route or referral to a suitable partner.

We would also appreciate clear guidance on applicant eligibility, institutional NOC and IP requirements, fees or equity, and any founder time-commitment conditions before entering a programme.

Our next milestone is not a large build. It is an independently reviewed, safe first experiment with documented evidence and real operator feedback. Thank you.”

## Final slide — disclosures

**Display clearly:**
- Founder-led and currently unincorporated.
- Pre-prototype; no physical vehicle built or underwater-tested.
- No field performance, customer commitment, signed pilot, revenue or grant award claimed.
- All costs are planning estimates, not supplier quotations.
- All future capabilities are subject to engineering review, safety gates and user validation.

## Recording checklist

- [ ] Use the CIIE-specific proposal: `docs/O01_CIIE_INITIAL_REVIEW_PROPOSAL_2026-11-29.md`.
- [ ] Use the updated investor overview: `docs/O01_INVESTOR_DECK_2026-11-27.md`.
- [ ] Verify the founder's current academic-year wording in all external documents (Issue #83). The older 20 November email says second-year; the 27 November technical proposal and investor overview say third-year.
- [ ] Check that every illustration is labelled as a concept.
- [ ] Do one final read-through against the latest safety and requirements documents.
- [ ] Record the narration over slides; do not stage a physical demo or imply that one exists.
- [ ] Review the recording for accidental claims, private information and unverified performance.
- [ ] Share only after CIIE confirms that a narrated design walkthrough is an acceptable substitute for a physical demo.

## Related files

- CIIE proposal: `docs/O01_CIIE_INITIAL_REVIEW_PROPOSAL_2026-11-29.md`
- Investor overview: `docs/O01_INVESTOR_DECK_2026-11-27.md`
- REP technical proposal (original recipient-specific version): `docs/O01_REP_TECHNICAL_PROPOSAL_2026-11-27.md`
- Main project hub: https://github.com/Prakash-codeMaker/oceara-robotics/issues/64
