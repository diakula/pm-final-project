# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from your `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.

# B1 One-Click Compliance Checklist, Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** High-volume regional delivery driver running 40+ multi-stop routes across variable cellular coverage zones every day.

## 1. The Big Picture
- **Vision:** Make the driver’s compliance checklist a quick, trustworthy part of the shift—not another reason to stop, call dispatch, or lose work when signal drops.
- **Press release:** RouteLogic introduces One-Click Compliance Checklist for drivers
[Release date TBD] — RouteLogic is preparing a simpler way for delivery drivers to complete shift compliance. The One-Click Compliance Checklist brings the applicable questions onto one screen, pre-fills information the platform already knows, and lets drivers review required answers before submitting.

For drivers working across variable coverage, answers entered in the checklist will be saved on the device if connectivity drops. The app will clearly distinguish saved on device from submitted, so drivers know whether their checklist has reached RouteLogic.

The feature is designed to reduce time spent navigating compliance steps during a busy route. It does not resolve the separate Android route-crash and offline stop-list issues; those remain critical to restoring driver trust
- **Success metric:** In-App Route Completion Rate
- **Guardrail:** CSAT core dispatch.

## 2. The Details
### User stories
- As a driver, I want to open the checklist from my active route so I can complete compliance without searching through menus.
- As a driver, I want known details pre-filled so I only need to review and enter what is missing.
- As a driver, I want to review all required answers before submitting so I do not attest to incorrect or incomplete information.
- As a driver, I want my answers saved if connectivity drops so I do not have to start over.
- As a driver, I want to know whether my checklist is saved on my device or confirmed as submitted so I know if further action is needed.
### Screens to build
- Entry point — Active Route: Show a clearly labeled Compliance Checklist action and its status (Not started, Saved on device, or Submitted) without burying it in menus.
- Feature core — Checklist: Present applicable questions and trustworthy pre-filled details on one screen; let the driver correct answers, complete required fields, and review before tapping Submit.
- Success / confirmation — Submission Status: Confirm Submitted only after the server acknowledges receipt; if connectivity drops, show Saved on device—not yet submitted with a clear action to retry when online.
### Functional requirements
- From the active-route screen, the driver can open the applicable checklist in one tap.
- The checklist displays only questions applicable to the driver’s active shift or route.
- Known fields are pre-filled from existing records; unknown fields remain blank and editable.
- The driver can review and edit all answers on one screen before submitting.
- Submit is blocked until every required field is complete and every required attestation is explicitly made by the driver.
- If connectivity drops, entered answers remain available after the driver closes and reopens the checklist.
- Until the server acknowledges receipt, the checklist displays Saved on device—not submitted, never Submitted.
### Smart behaviors (Situation → Outcome)
- If the driver opens the checklist from an active route, then show the checklist applicable to that route.
- If a field has a trustworthy value in existing records, then pre-fill it for the driver to review; otherwise, leave it blank.
- If a required answer or attestation is missing, then block submission and identify what needs attention.
- If the driver edits an answer, then save the change on the device so it survives closing and reopening the checklist.
- If connectivity drops before submission, then retain the answers and show Saved on device—not submitted.
- If the driver submits while offline, then keep the answers and prompt them to retry when connected; do not claim submission succeeded.
- If the server confirms receipt, then show Submitted and update the checklist status on the active-route screen.
### Technical constraints
- Use the existing active-route context and compliance data: Do not build a new rules engine to decide which checklist applies.
- Persist answers on the device: Closing the screen or losing connectivity must not erase the driver’s work.
- Keep submission status truthful: Only a server acknowledgement can change the status to Submitted; a local save is not submission.
- Require explicit driver attestation: Pre-fill known facts, but never pre-check attestations or submit on the driver’s behalf.
- Protect against duplicate submissions: Retrying after an uncertain network response must not create a second record.
- No AI-generated answers, new checklist builder, or compliance audit export.
- No new coordinator dashboard or redesign of other shift workflows.
- No automatic background submission queue in the first sprint; show Saved on device—not submitted and let the driver retry.
- No route-crash or offline stop-list fix bundled into B1; BUG-2031 and BUG-2050 remain separate critical work.

## 3. The Logistics
### Features out
- New compliance rules engine or checklist builder.
- Compliance audit-trail export.
- AI-generated answers or submission without driver review and explicit attestation.
- New coordinator dashboard, daily-report automation, or shift-handoff redesign.
- Automatic background submission queue; drivers retry manually when connected.
- Android route-crash and offline stop-list fixes (BUG-2031 and BUG-2050)—critical, but separate from B1.
### Edge cases & safety guard
| Unhappy path | Required behavior |
|---|---|
| Signal drops while the driver is answering | Keep the draft on the device and show **Saved on device—not submitted**. |
| Driver taps Submit while offline | Preserve answers, explain that submission failed, and offer a manual retry when connected. |
| Request times out after Submit | Check the server’s status before retrying; do not create a duplicate checklist. |
| A pre-filled value is missing or appears wrong | Leave missing values blank; let the driver correct values before submission. |
| Required answer or attestation is missing | Identify the item and block submission. |
| Active route changes while a draft is open | Keep the draft tied to its original route; require review before submitting against the current route. |
| Device cannot save the draft | Warn the driver immediately; do not imply their answers are protected. |
- **It must NEVER** silently discard answers, pre-check an attestation, submit on the driver’s behalf, label a local save as **Submitted**, or attach a checklist to the wrong route.
### Decision log
- Ship a driver-facing checklist, not a new compliance platform. Reuse existing route context and compliance data; exclude a rules engine, checklist builder, audit export, and coordinator dashboard so the small team can deliver the core flow.
- Require manual submission retry, not a background sync queue. Save drafts locally and distinguish Saved on device from Submitted; defer automatic retry while ensuring the app never claims an unconfirmed submission succeeded.
### Evals
- Accuracy: ≥99% of submitted checklists are attached to the correct route, with all required fields and explicit attestations complete.
- Time-on-task: Median driver time from opening the checklist to submitting it is ≤5 minutes, measured against the stated 14.6-minute current compliance step.
- Safety: Zero false “Submitted” confirmations in pilot testing, including offline and timed-out submissions; locally saved drafts must remain clearly labeled not submitted.

## MoSCoW scope
- **Must:** Show the applicable checklist from the driver’s active shift or route without making them find it in coordinator menus.; Pre-fill only fields already known and trustworthy; leave unknown fields for the driver to complete.; Let the driver review and submit from one screen, with a clear indication of required unanswered items.; Preserve required attestations and validation; “one-click” must not mean silently agreeing on the driver’s behalf.; Save entered answers locally when connectivity drops, so a weak signal does not erase the work.; Distinguish “saved on device” from “submitted”; never show a successful submission until the server confirms it.
- **Should:** Queue submission for retry when connectivity returns, with a visible pending state and protection against duplicates.; Show submission status from the driver’s route view, so they need not reopen the checklist to check it.; Instrument starts, submissions, failures, and time spent; have the CS lead ask pilot drivers about off-app workarounds that telemetry cannot see.
- **Could:** Remember permitted recurring answers for faster review on later shifts.; Provide brief, contextual help for confusing checklist questions.; Show coordinators which checklist submissions are pending sync, without adding a new dashboard.
- **Won't (now):** A new compliance rules engine, checklist builder, or audit-export workflow.; AI-generated answers or automatic submission without driver review.; A coordinator dashboard, daily-report automation, or shift-handoff redesign.; A claim that B1 fixes Android route crashes or offline stop-list caching (BUG-2031/2050); those require separate work.

---
**Builder hook:** Build a visual prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity. Fit a phone window frame. The prototype controls can be outside.
