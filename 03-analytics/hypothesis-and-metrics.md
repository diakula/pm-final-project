# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> Do the lab in the **Module 3 · Exercise Guide** (linked from the Module 3 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** High-volume regional delivery driver running 40+ multi-stop routes across variable cellular coverage zones every day.
- **Goal , what this user is ultimately trying to achieve:** Complete scheduled deliveries efficiently, safely, and on time without having technology disrupt their physical workflow or delay their shift end
- **Friction / moment of misery , the specific pain blocking their goal:** While mid-shift in a weak-signal pocket, the Android app crashes or wipes the active route completely (BUG-2031, BUG-2050), turning the screen blank and forcing them to sit stranded on the roadside for 20 minutes calling dispatch to have remaining stops read aloud—a routine failure that makes them distrust the app and rely entirely on morning screenshots and paper manifests to survive their shift (UXR-03, UXR-06, UXR-12).
- **Current workaround , the external tool or manual process they rely on (M2):** External tools: Camera Roll / Mobile Screenshot Gallerery, Physical Paper Manifests & Clipboards, Direct Voice Calls to Dispatch, SMS & Consumer Chat (WhatsApp) , Consumer Navigation Apps (Google Maps / Waze)
Steps in workaround: Pre-Shift Defensive Prep, The Mid-Shift Collapse, Emergency Roadside Triage, Voice Dispatch Rescue, Disconnected Navigation & Manual Delivery, End-of-Shift Reconciliation
- **Problem Hook , your one-sentence framing of the business crisis (M1):** Drivers can lose their route mid-shift, work from stale assignments, or find the app unusable when connectivity drops. These failures—compounded by slow, hard-to-find core workflows—push teams back to calls, WhatsApp, screenshots, and paper. The result is a product with valuable capabilities but declining frontline trust, adoption, and renewal confidence.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** A dependable delivery platform that keeps routes and stop details available—even when connectivity drops—and keeps drivers and dispatchers aligned as plans change. Drivers can complete essential tasks and confirm proof of delivery quickly, with clear feedback that actions succeeded. By making everyday delivery work reliable and simple, the platform helps teams spend less time on workarounds and more time completing stops with confidence.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** _(not filled in)_
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** _(not filled in)_
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** _(not filled in)_
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** Yes, the real estate of the apps seems spent on unused features. Not to mention the cost of ownership. I picked to focus on the driver persona - the dailures around dispatch and route are more critical.
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** Yes, screenshots and messages do confirm that compliance and reports are a problem.
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** Drivers, reporting (1.1) and compliance (2.8).

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** A driver juggling packages in the rain (UXR-01) cannot safely or realistically juggle physical paper, a camera roll, a phone dialer, and a steering wheel. The manual workaround introduces immense friction and increases road-safety risks.
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** Adoption by role 3 featuers under 25%; Daily time lost 3-4x higher than benchmark; CSAT low for drivers in Reporting (1.1) and Compliance (2.8)
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** Role: High-volume regional delivery driver running 40+ multi-stop routes across variable cellular coverage zones every day. Goal: Complete scheduled deliveries efficiently, safely, and on time without having technology disrupt their physical workflow or delay their shift end. Friction confirmed: loosing time on crucial steps of the bookkeeping of the process.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** The manual workaround introduces immense friction and increases road-safety risks and low productivity.
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** Higher productivity and no fear for safety.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** In-App Route Completion Rate - the percentage of scheduled daily routes and stops completed and confirmed entirely within the app without reverting to manual workarounds (paper, WhatsApp, or dispatch phone calls).
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** CSAT core dispatch.
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** 2 weeks after rollout.
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Based on the strugglest to compensate by many workarounds, as evidenced by the lost time measured, and low CSAT on reporting and scheduling, I believe that solving the productivity and safety problems will result in reversing the trend. I will make sure that the core dispatch CSAT should remain good levels within the 2 weeks.


## Finalized product hypothesis

Based on the strugglest to compensate by many workarounds, as evidenced by the lost time measured, and low CSAT on reporting and scheduling, I believe that solving the productivity and safety problems will result in reversing the trend. I will make sure that the core dispatch CSAT should remain good levels within the 2 weeks.

## Success metrics

**In-App Route Completion Rate** - The percentage of scheduled daily routes and stops completed and confirmed entirely within the app without reverting to manual workarounds (paper, WhatsApp, or dispatch phone calls).

| Metric | Type | Target | Why it matters |
|---|---|---|---|
| _North-star_ | Adoption | 60% | In-App Route Completion Rate |
| _Leading indicator_ | CSAT | 3.5 | Direct measure of the dislike |
| _Guardrail_ | Core dispatch | 4 | Without this the core mission disolves |
