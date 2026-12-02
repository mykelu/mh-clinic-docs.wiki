# FAQ and Troubleshooting

> **Navigation:** [Home](Home) · [Getting Started](Getting-Started) · [Role Guides](Role-Guides) · [FAQ](FAQ) · [Glossary](Glossary)
>
> **Doc ID:** `MHD-WIK-14` · **Type:** Reference · **Audience:** Everyone, grouped by role · **Revised:** 2 December 2026 · All examples use synthetic data.

Questions real users ask, grouped by role. Each answer is short and links to the full procedure. Jump to: [Everyone](#everyone) · [Patient and guardian](#patient-and-guardian) · [Front desk](#front-desk) · [Clinician](#clinician) · [Administrator](#administrator) · [Case manager](#case-manager) · [Corporate sponsor](#corporate-sponsor) · [Helpline](#helpline)

## Everyone

**Does saving a session note finalize it, and can I correct a locked note?**
Saving a draft or draft changes is separate from **Finalize and lock**. The author’s **Append addendum** action records a reasoned correction while preserving earlier versions; the [Short Deck Library](Short-Deck-Library) shows these as separate tasks for six professional personas.

**Does statutory page access or a reviewer designation make an edition ready?**
No. The [Short Deck Library](Short-Deck-Library) separates actual book grants, owner-only designation and missing setup or review prerequisites. A payroll-only bookmark can show **Accounting record not found.**; check the selected book and session before asking about appropriate access.

**Can I choose a short guide for my role and task?**
Yes. Open the [Short Deck Library](Short-Deck-Library). Exported guides have HTML, PDF, editable PowerPoint and Markdown versions.

**Does importing a bank statement reconcile it?**
No. Import, matching and independent reconciliation are separate actions. The [Short Deck Library](Short-Deck-Library) also separates reopening a reconciliation from removing a match.

**Do saved accounting close checks show current readiness?**
No. Saved checks describe the selected historical close; a later reopening and current readiness need separate review. The [Short Deck Library](Short-Deck-Library) separates these paths and explains the combined access needed to close or reopen.

**Does statutory module acceptance release an edition or file it externally?**
No. The fictional example remains **Acceptance recorded · awaiting release**. The [Short Deck Library](Short-Deck-Library) separates independent review, current-designation signoff and acceptance from release or filing.

**Are all guides in the current plan finished?**
Yes. The current Clinic, Accounting and CRM plan has 1,968 checked paths. Open the [Short Deck Library](Short-Deck-Library) for the guide formats and its checked outcomes.

**I signed in but see "no access". What now?**
Ask the administrator for the application you use to confirm your account’s scope and role. Check the selected company and brand in Clinic, your selected book in Accounting, or your workspace in CRM.

**My MFA code is rejected.**
Check that your phone's clock is set automatically, then use the newest code. If you lost your device, contact your administrator; do not share codes with anyone. See [Manual 01](https://github.com/mykelu/mh-clinic-docs/blob/main/manuals/01-getting-started-and-mfa.md).

**The screen locked while I was working.**
Shared workstations lock after 15 minutes idle. Sign in again to continue, and lock your screen when you step away.

**Is any data in these docs real?**
No. Every example is synthetic.

## Patient and guardian

**I can't find my clinic's sign-in page.**
Use the brand link your clinic gave you, `/client-access/[brand]`. Each brand has its own page.

**How do I join a video visit?**
Follow the visit instructions from your clinic. The native telehealth route showed an unavailable notice in the checked January 2027 pilot. Contact the clinic to confirm how to attend. [Check the pilot notice](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/decks/persona-features/0023-adult-client-not-available-in-the-january-2027-pilot.md).

**Where are my prescription and certificate?**
In your portal's documents. Certificates carry a QR code anyone can check without seeing clinical details.

**Can I manage my child's appointments?**
Ask the clinic to verify your authority and explain the supported process for the child. A staff-reviewed guardian case and the child’s portal access are separate. See the [Client, Patient and Guardian Guide](Patient-and-Guardian-Guide).

**Who do I contact about my personal data?**
The Data Protection Officer: see [Security and Privacy](Security-and-Privacy).

## Front desk

**The booking won't save and shows a gate message.**
One of the 8 booking checks failed (hours, shift, room, credential match, buffer, double-booking, HMO eligibility or age/consent). Read the gate named in the message, fix that item or pick another slot. See [Manual 02](https://github.com/mykelu/mh-clinic-docs/blob/main/manuals/02-scheduling-and-hmo-operations.md).

**The HMO patient arrived but the LOA is still pending.**
Keep the visit on hold until the LOA is approved, or offer self-pay with the client's consent, following your clinic's policy.

**Someone cancelled. How do I fill the slot?**
Open `/staff/waitlist` and offer the slot to the next matching client.

**Why can't I see the clinical note?**
By design: front desk roles never see clinical notes.

## Clinician

**I can't sign the prescription.**
Check that your PRC licence and PTR are current (and S2 for regulated medicines) in your profile; an administrator maintains these. Only verified psychiatrists sign prescriptions. See [Manual 03](https://github.com/mykelu/mh-clinic-docs/blob/main/manuals/03-clinical-workflows-and-prescribing.md).

**I saved a note and got a conflict message.**
Someone else changed the record first. Reload, review their change, then re-apply yours. This protects against overwriting.

**A `C-SSRS` screen came back positive. What happens next?**
It goes to risk triage and the safety follow-up list. Complete or update the collaborative safety plan with the client.

**The evaluation report won't release.**
Under RA 10029 a psychologist (`RPsy`) must co-sign the psychometrician's (`RPm`) scoring packet before release. See [Manual 04](https://github.com/mykelu/mh-clinic-docs/blob/main/manuals/04-assessments-and-specialty-tracks.md).

**The acupuncture session won't close.**
The needle-count safety lock requires inserted and removed counts to match.

## Administrator

**A new staff member can't be booked.**
Check, in order: invitation accepted, role granted at `/admin/team-access`, credentials valid at `/admin/professional-credential-validity`, shift and services assigned. Run the booking simulator from the configuration page to see which gate fails.

**How do I see who opened a chart in an emergency?**
Every `break_glass` access is in `/admin/audit` with the stated reason.

**A report shows `*` instead of a number.**
That cell has fewer than 5 people and is suppressed to protect privacy.

## Case manager

**A high-risk client missed their appointment.**
Follow your clinic’s missed-appointment and outreach procedure. If your role has the active triage designation, sign in with the required verification and check the worklist for the designated brand. See the [Case Manager and Safety Responder Guide](Case-Manager-and-Safety-Responder-Guide).

**How do I bring in other disciplines?**
Open or update a case episode at `/case-manager/episodes` and add the referral.

## Corporate sponsor

**Why can't I see which employees used the program?**
Sponsors only ever see aggregates. Individual names, dates and diagnoses are never shown.

**Some departments are blank or show `*`.**
Groups with fewer than 5 people are suppressed. Widen the date range or combine departments.

## Helpline

**I'm a caller. Do I have to give my name?**
No. Helpline sessions are anonymous (`ANON-xxxx`). You only share details if you choose a warm referral to the clinic.

**The helpline asks for a passcode or token.**
The helpline is a benefit for members of a participating program. Use the passcode or member token from your employer or plan. Without one, the page shows national crisis resources instead. In an emergency, call **911**.

**I'm a responder and the desk won't give me the next call.**
After closing an `L1` (imminent life safety) session you have a mandatory 15-minute cooldown.


Not answered here? See the repository [FAQ](https://github.com/mykelu/mh-clinic-docs/blob/main/FAQ.md) or ask your administrator.

## Does a service comparison save the change?

No. **Review service change** prepares the comparison; **Confirm reviewed service change** submits it. Check the success notice and catalog card. Editing requires fresh review, and a duplicate brand-and-code conflict keeps the draft rather than creating another service. See the [Short Deck Library](Short-Deck-Library) for separate paths.


## Does Continue submit an intake?

No. Section navigation keeps answers in the current tab. Review before selecting **Submit intake** or **Save updated intake**, then wait for the submission receipt and timestamp. Questions are optional. Saving is separate from completed professional review; see the [Short Deck Library](Short-Deck-Library).


## Is a reserved booking already confirmed?

No. Check the current appointment status. A recorded decline reserves no time, and acceptance may produce **Awaiting clinic confirmation**. Review changed dates and times before confirming. See the [Short Deck Library](Short-Deck-Library) for separate paths.

## Is submitting an assessment the same as professional review?

No. Assignment, client submission and saved professional observations are separate actions. The client task and coordinator panel show their respective status views. The short decks use an invented exercise rather than a licensed clinical questionnaire.

## CRM users: which role applies to this workspace?

Check the selected workspace name and **Your access**. Standalone CRM has its own email/password sign-in; the [Short Deck Library](Short-Deck-Library) shows separate Administrator, Manager, Member and Read-only views. A role in one workspace does not grant access to another.

## CRM administrators: is a preview the saved result?

No. Review the import rows or exact merge pair before the separate save action, then check the receipt. A retention request also needs a separate reviewed outcome; the illustrated **Declined** outcome keeps the contact active. Confirm retention and legal decisions with a lawyer or the Data Protection Officer.

## Accounting owners: can ownership do all financial work?

No. Check **Your access to this book** and its available work areas. Ownership and Finance administrator access provide configuration and role management; ledger and payroll work need separate grants. The [Short Deck Library](Short-Deck-Library) shows seven distinct book-access examples.

## Payroll reviewers: why does the example show two grants?

It combines **Finance approver** with **Payroll operator** in the selected book so the reviewer has both journal approval and payroll reading permissions. The preparer cannot approve their own pay run; an empty work queue does not demonstrate a completed review.

## Bookkeepers: is a balanced preview a posted journal?

Preview, draft saving, independent approval and posting are separate actions. Check the receipt and current journal state; approval can still leave a journal displaying **draft** before eligible posting. See the [Short Deck Library](Short-Deck-Library) for the separate actions and validation outcomes.

## Payroll users: what do the example amounts mean?

The input rows use **minor units**: salary `1000` plus allowance `250`, less deduction `100`, gives net `1150`, or PHP 11.50 in the example. Independent review checks the employee and journal details, while linkage requires an already posted matching journal. Use your team’s reviewed figures for the selected period.


## Does a pending specialty profile activate bookable hours?

No. The [specialty prerequisite decks](Short-Deck-Library#specialty-prerequisites) distinguish preparation, reviewed credential evidence and revocation; access, scheduling and signing remain separate. The recent-verification example stops at the identity challenge.

## Does saving a nutrition draft sign it or share it with the client?

No. The [nutrition chart decks](Short-Deck-Library#nutrition-chart-drafts) show an unsigned draft and its retained entries after reload. Signing, consultation completion and client sharing are separate.

## Does saving a specialty draft make it ready for signing?

No. The [neurology and acupuncture examples](Short-Deck-Library#neurology-and-acupuncture-drafts) show retained fictional drafts with incomplete-signing limits. Matching count values alone do not establish a reviewed screening decision; the examples do not demonstrate chart signing or consultation completion.

## Does saving a protocol draft publish a chart reference?

No. The [protocol-reference decks](Short-Deck-Library#protocol-reference-decisions) separate administrator preparation from clinical publication and retirement. A selected reference does not record consent, counts or a performed procedure.

## Does a calendar completion entry prove an agency accepted a filing?

No. The [obligation calendar decks](Short-Deck-Library#obligation-calendar-roles-and-dated-views) show internal dates and evidence with separate role, filter and cutoff views. The calendar does not calculate legal deadlines or submit filings.

## Does an internal invoice number prove customer issuance?

No. The [invoice-state decks](Short-Deck-Library#posted-documents-and-internal-invoice-states) distinguish an unissued draft, cancelled numbering and a saved internal accounting copy. Confirm statutory issuance requirements with a lawyer or the Data Protection Officer.

## Why did a refund increase the open receivable?

A refund allocation adds its amount back after a recorded cash settlement. The [settlement decks](Short-Deck-Library#settlement-allocations-and-remaining-balances) distinguish credits, receipts, refunds and rejected attempts while preserving the original internal invoice total. They allocate posted evidence rather than initiating transfers.

## Does accepting a Finance Intake receipt post its journal?

No. The [Finance Intake decks](Short-Deck-Library#finance-intake-and-evidence-corrections) separate staging, independent source review and a saved link to eligible posted evidence. Earlier journal relationships remain available after a reviewed correction.

## Does pausing Finance Intake delete earlier receipts?

No. The [source-control guides](Short-Deck-Library#source-pause-and-resumption) show retained earlier receipts, separate pause and resume reasons, and a two-entry history. Reopening does not demonstrate automatic retry or delivery.

## Does a successful opening import check save a journal?

No. The [opening-import guides](Short-Deck-Library#opening-imports-and-independent-reconciliation) separate row checking, draft saving, independent approval, posting and retained reconciliation evidence. Equal totals do not prove that changed source rows match the imported batch.

## Is a receipt-period reconciliation a historical cash snapshot?

No. The [receipt-period guides](Short-Deck-Library#receipt-periods-and-export-scope) show event-date groups with current review states and separate collection/refund amounts. Read access and export access remain distinct, and staged events do not prove completed cash settlement.

## Does owning a book give independent Finance Intake review access?

The [isolated-access guides](Short-Deck-Library#isolated-finance-intake-access) show source configuration without preparation or independent source review under owner-only access. The Finance administrator and Auditor examples each show their own exact grants and offered controls.

## Does saving an HMO settlement draft post it?

No. The [settlement-stage guides](Short-Deck-Library#hmo-settlement-stages) separate preparation, independent evidence review and posting. The example’s matching file and evidence references are fictional.

## What changes when the reviewed HMO settlement records zero withholding?

The [separate no-withholding example](Short-Deck-Library#separate-no-withholding-hmo-example) has no selected withholding account, a reason-only independent review and one posted payment allocation. Its fictional matching file does not determine legal withholding treatment or authenticate a real deposit.

## Does HMO sign-in select any available contract?

No. The [entry guides](Short-Deck-Library#hmo-entrances-and-program-selection) distinguish the intended assigned program from an unmatched branch that leaves the program empty. Check the clinic-provided branch and program before entering patient details; signing in does not itself grant a contract or confirm a consultation.

## Does applying pasted referral text submit an HMO request?

No. The [request guides](Short-Deck-Library#hmo-referral-preparation-and-request-review) separate preview, field application, validation and the explicit submit action. The saved example remains **Requested**, without a scheduled appointment or invitation.

## What should I do with an empty request search or missing statement link?

Clear the nonmatching search and refresh to check the existing request. For a statement review, use the exact link supplied by the clinic; the missing-link example does not load or confirm a statement.

## Does reviewing or downloading an HMO statement confirm it?

No. The [statement guides](Short-Deck-Library#hmo-statement-preparation-and-payer-confirmation) separate clinic preview, explicit save and submission from the assigned payer’s review, download and **Confirm statement** action. The fictional confirmation remains after reload but does not issue an invoice or record payment.

## Does payer confirmation or recorded remittance evidence establish payment?

No. The [invoice and evidence guides](Short-Deck-Library#hmo-invoice-issuance-and-remittance-evidence) separate confirmation, explicit invoice issuance, evidence recording and retained file downloads. The fictional examples do not authenticate financial documents, verify bank settlement or post an Accounting settlement; the simplified uploads illustrate retention, and readable PDF contents are not demonstrated.

## Can an administrator review their own HMO terms draft?

The captured author sees a requirement for another company administrator and has no exact-review control for that draft. The [terms guides](Short-Deck-Library#hmo-service-rate-and-document-terms-review) separately show native service-rate and document-setting proposals, another administrator’s review and retained revision 1 after reload; all values are fictional.

## Are case readiness, episode access and the care-gap summary interchangeable?

No. The [case guides](Short-Deck-Library#case-episodes-and-care-gap-review) use distinct coordinator and assigned-episode accounts, preserve saved episode revisions and separate an empty queue filter from privacy-withheld summary counts. The revoked-assignment example shows unavailable access, not restored access or clinical-note authority.

## Does sharing a care plan grant editing or milestone-evidence access?

The [shared-plan guides](Short-Deck-Library#shared-care-plans-and-milestone-history) show the selected treating psychologist reading the goal, stages and assigned task without those controls. Clearing membership also unassigns that person’s task in the draft; after save, the recipient has no plan readback, while the manager retains the changed plan and milestone history.

## Does checking integration status post or deliver a source?

No. The [current-status guides](Short-Deck-Library#current-integration-status-lookup) read the selected brand’s exact fictional collection, refund or referral evidence. Separate validation and simulated retry examples do not execute financial actions, authenticate a real transfer or establish a clinical outcome.

## Does recording an appointment-outreach request contact the client?

No. The [request guides](Short-Deck-Library#appointment-outreach-request-records) distinguish **Recorded in Clinic** from downstream delivery, attempted contact and client contact. The simulated lost-response example uses **Retry same request** and retains one entry; the illustrated appointment fields remain unchanged.

## Does a current outreach status read contact the client or reopen an appointment?

No. The [current-status and closed-appointment guides](Short-Deck-Library#current-outreach-status-and-closed-appointments) read existing fictional evidence. They separate recorded contact outcomes and CRM task closure from care or appointment closure, and keep a simulated browser-read retry distinct from an uncertain-save retry.

## Do saved Accounting setup values verify registration or issue documents?

No. The [configuration guides](Short-Deck-Library#accounting-book-configuration) retain fictional settings, branch rows, numbering examples, dimensions and declared filing fields for two separate access scopes. Preparing fields and correcting a rejected time zone remain separate from saving, and the examples do not issue invoices, post journals or verify official registration or filing acceptance.

## Does an Accounting rule draft or sample comparison publish a policy?

No. The [posting-rule guides](Short-Deck-Library#posting-rule-authors-and-reviewers) separate retained Draft, below/at-threshold samples, author withdrawal and a different Finance approver’s explicit publication of a separate replacement. Empty current review queues preserve version history. Fictional thresholds and source references are not real policy advice or journal posting.

## Does a covered CRM control illustrate every outcome?

No. The [CRM control mappings](Short-Deck-Library#crm-control-coverage) reuse three exact Administrator examples: granting Manager access, merging a reviewed contact pair and recording a declined retention outcome. Other role combinations and disposition choices remain separate work.

## Does CRM directory search or ownership change workspace access?

No. The [directory guides](Short-Deck-Library#crm-directory-records-and-search) separate organization/contact creation, matching and empty searches, and retained contact ownership from workspace membership. Clearing an unmatched query restores saved records. The current Read-only example retains search without creation or assignment controls; public IDs must not be copied as real identifiers.

## Does creating a CRM workspace change my existing workspace role?

No. The [standalone workspace guides](Short-Deck-Library#separate-crm-workspace-creation) show the creator as Administrator in a separately created workspace while retaining the original Administrator, Manager or Member role. Check the selected workspace before using its controls; Clinic-connected creation and adding members remain separate.

## Do CRM queue filters or new workspaces change my original access?

The [pipeline guides](Short-Deck-Library#crm-pipeline-scopes-and-queues) keep team and owned-lead scopes explicit; filtering changes only the displayed UTC queue. A Read-only user can create a separate standalone workspace as its Administrator while remaining Read-only in the original workspace. Lead recording does not establish contact or a completed follow-up.

## Which CRM roles have import or retention-recording controls?

The [contact-data guides](Short-Deck-Library#crm-contact-data-and-role-boundaries) show Manager import preview and commit, with Member and Read-only examples lacking import controls. Retention recording is absent in the checked Manager and Member views; ask an Administrator through your organization’s process if a separate request is needed. Manager pair preview and explicit merge are documented as separate tasks.

## Do CRM activity dates change current lead totals?

The [scoped reporting guides](Short-Deck-Library#crm-scoped-pipeline-reports) distinguish present totals from selected-period activity. An empty earlier activity period can retain current lead and overdue totals; native CSV downloads preserve those separate measures. Exact role and selected-owner scope remain explicit.

## Does a CRM connection or party reference complete an integration?

The [connection and handoff guides](Short-Deck-Library#crm-connections-and-party-handoff) separate retained configuration, record associations and current reference issuance from actual source delivery or Accounting redemption. Native handoff guidance requires use within 15 minutes and separate Accounting book access. Public identifiers and generated values are minimized placeholders.

## Does Accounting chart access include configuration or journal posting?

The [chart and access guides](Short-Deck-Library#accounting-chart-and-access) separate owner/Finance administrator setup from three reader roles and their control boundaries. The blank Bookkeeper preparation form still requires book currency before guided amounts. Fictional account and period saves do not create or post journals.

## Does an Accounting preview, approval or register read post a journal?

The [isolated-role guides](Short-Deck-Library#isolated-journal-and-register-paths) separate preview and draft saving from another actor’s approval and a later explicit posting. Register reads leave the posted journal unchanged. Empty results describe the selected date/account scope, and a register journal total is not an account balance.

## Can Accounting reports show opening balances without income activity?

The [five-type report guides](Short-Deck-Library#financial-reports-and-unsaved-previews) separate the ledger, trial balance, income statement, balance sheet and cash-flow purposes under exact Bookkeeper, Finance approver and Auditor access. Their opening-only fixture retains PHP 100.00 cash/equity balances with zero income and expense activity. A separate PHP 25.00 guided preview creates no journal.

## Can invoice readers record or issue an invoice from the illustrated view?

The [exact-reader guides](Short-Deck-Library#exact-reader-subledgers-and-invoices) separate Finance approver and Auditor draft reads from a later retained internal copy. The readers do not record the internal number or change the open receivable. Printing and customer issuance remain separate tasks; confirm statutory issuance requirements with a lawyer or the Data Protection Officer.

## Does a linked payroll run mean wages were paid?

The [payroll-core guides](Short-Deck-Library#exact-grant-payroll-core) separate operator preparation, combined-grant independent review, a separate Bookkeeper’s matching posting and explicit journal linking. The retained **linked** state and selected annual accounting totals are distinct from wage payment, bank movement or agency remittance. All amounts and employee details are fictional.

## Do the remittance guides send money or determine contributions?

The [contribution and remittance guides](Short-Deck-Library#contribution-previews-and-remittance-evidence) use fictional supplied schedules, amounts and receipt references. Comparisons do not record receipts; allocations do not pay agencies; saved receipts and corrections do not execute or correct bank transactions. The correction retains the original amount and a reason. The successful saved-receipt reconciliation explicitly uses both reviewer grants. Confirm applicable legal or regulatory requirements with a lawyer or the DPO.

## Can a reviewed contribution preview be available without an active module?

The [reviewed-schedule guides](Short-Deck-Library#reviewed-schedules-and-current-designation) show a synthetic preview after independent configuration review and current designated signoff, while SSS still has **No active edition**. Acceptance is separately retained as **awaiting release**. Revocation removes preview eligibility; redesignation alone does not restore it, while fresh signoff does. All inputs and qualification references are fictional. Confirm legal or regulatory requirements with a lawyer or the DPO.

## Do empty tax reports and worksheet previews establish tax due?

The [new-book tax-review guides](Short-Deck-Library#book-income-and-tax-review-prerequisites) show available activity only, with before-opening coverage warnings and missing current filing setup. The local worksheet’s fictional adjustments save no journal and calculate no tax rate. Reviewer older-certificate lookup and Bookkeeper receipt lookup are separate prerequisites; no certificate or credit use is recorded. Confirm legal or regulatory requirements with a lawyer or the DPO.

## Do published-rule reads or new organization ownership expand the original grant?

The [reader and organization-scope guides](Short-Deck-Library#published-rule-readers-and-separate-organization-scope) show that exact Bookkeeper and Auditor accounts can read a dated published rule but have no sample-comparison, drafting or publication controls. A standalone Finance administrator creates a separate organization and becomes its Organization owner; its original book grant stays unchanged. Missing-name feedback sends no creation request, and settings for the new book remain separate.

## Does Accounting password recovery prove delivery or change my book role?

The [standalone recovery guides](Short-Deck-Library#standalone-accounting-password-recovery) use a synthetic email relay; the conditional acknowledgement does not confirm account existence or real inbox delivery. Correcting a mismatch sends no reset request until an explicit save. After saving, the earlier session ends and a new sign-in retains the original book grant; this is separate from Clinic sign-in.

## Does an invitation or a member-ID read grant Accounting book access?

The [invitation and explicit-grant guides](Short-Deck-Library#book-invitations-and-explicit-member-role-grants) keep those actions separate from a confirmed Bookkeeper grant. Owner and Finance administrator each have distinct send, duplicate-request and pending-invitation revocation guides. Synthetic-relay acknowledgement does not establish real inbox delivery, and revoking an invitation does not revoke an existing role.

## How are Clinic connected entry and standalone Accounting different?

The [Clinic entry guides](Short-Deck-Library#clinic-connected-entry-and-standalone-continuity) separate five exact-role destination mappings, an explicit-role mismatch, six missing-handoff returns, and owner opt-in/disconnect. Returning to Accounting retains an existing standalone grant and does not create connected access. Clinic source launch, mapping approval and identity challenges are not pictured.

## Can a standalone Finance administrator enable or disconnect Clinic book access?

The [two setting guides](Short-Deck-Library#standalone-finance-administrator-clinic-book-settings) independently check the nonowner Finance administrator’s explicit actions and retained reload states. Original grants remain unchanged. Connected viewer entry and source-side approval are separate tasks.

## Does an Accounting invitation create book access?

The [invitation-recipient guides](Short-Deck-Library#standalone-invitation-recipient-identity-setup) create an identity, then show separate sign-in with no assigned books. Reading the member ID grants nothing; an authorized administrator must separately assign the intended book role. Missing links, password mismatches and a known used-link rejection have separate guides.

## Does the empty Accounting controls page establish readiness to close?

The [three exact-role fresh-book entry guides](Short-Deck-Library#exact-role-reconciliation-entry-in-a-fresh-book) show no imported statements, configured bank accounts or periods. Empty selections are not reconciliation, close readiness or export authority. The Bookkeeper’s missing bank-account prerequisite is separate from preparation permission.

## Can an Auditor link a CRM party to a receivable here?

The [exact-role reference guides](Short-Deck-Library#crm-party-references-on-selected-receivables) show an Auditor reading known selected unlinked and linked records without an entry form or link control. The Bookkeeper performs the separate link action. Those examples preserve balances and use synthetic inputs that begin at Accounting.

## Can any book owner or Finance administrator download an encrypted close pack?

The [exact-grant guides](Short-Deck-Library#statement-review-and-closed-period-access) show Owner-only and Finance administrator-only unavailable views for a known closed period, while an isolated Auditor completes the separate download. Check the actual grant combination; these examples do not describe accounts with additional roles. The Bookkeeper’s selected-statement timing boundary is also documented separately.

## Does a supplier withholding link settle Payables or remit tax?

The [supplier-withholding guides](Short-Deck-Library#supplier-withholding-and-payables-application) separate the reviewer’s evidence link from Bookkeeper’s Payables application. Applying an existing reviewed journal allocates cash and withholding credit to the registered bills; it does not remit withholding to a tax authority or file a return. The already-applied example creates no duplicate allocation.

## Does recording a withholding certificate post or apply credit automatically?

No. The [received-certificate guides](Short-Deck-Library#received-certificates-and-credit-usage) separate Bookkeeper evidence recording from a different reviewer’s link to an existing posted credit line. Duplicate references and excessive usage are refused in separate guides; neither recording nor linking creates another journal, payment allocation, return filing or tax remittance.

## Why does a specialist’s saved generic notes link show an unavailable page?

The [specialist routing guides](Short-Deck-Library#specialist-schedule-and-chart-routing) show a known confirmed appointment with a dedicated chart link in **My schedule**, while generic **Session notes** is absent. Return to the schedule and select the actual **Neurological exam**, **Nutrition chart** or **Acupuncture chart** link. The captured Professional plus reviewed-specialty booking setup has no additional general clinical qualification or broad care access. Other grants and clinical chart actions remain unverified.

## Does the Clinical history Session notes link save or sign anything?

No. The [own-note reading guides](Short-Deck-Library#own-note-reading-in-clinical-history) use the section link to read already saved versions for the assigned client. The original wording and reasoned addendum remain unchanged after reload. The four earlier basic-note saves are separate prerequisites, and another author’s record requires its own approved access.

## Why is a specialist’s Clinical history unavailable while the appointment remains visible?

The [specialist history-access guides](Short-Deck-Library#specialist-clinical-history-availability) capture Professional access plus a matching reviewed specialty booking, without additional general qualification or broad client care access. The existing history link retains a general unavailable page. Return to **My schedule** and use the actual offered chart for the known appointment. Other qualification/care grants and chart editing/signing remain unverified.

## Are authenticator enrollment and later password verification separate tasks?

Yes. The [four authenticator guides](Short-Deck-Library#authenticator-setup-and-inline-sign-in) independently show Company administrator and Coordinator setup, then a fresh password sign-in’s inline **Verify your sign-in** challenge. Accepted codes return to the retained workspace with unchanged roles; private authentication values and external device screens are absent from the public images.

## Why does my workspace show Coordinator when I am assigned as Case manager?

The verified synthetic account displayed **Coordinator** in **Your workspace** and could open **Case episodes** for its assigned brand. [Case manager identity guides](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/manuals/01-getting-started-and-mfa.md#checked-case-manager-identity-paths) show the verification flow and where to check that access. Ask your administrator to confirm the case assignment if Case episodes is missing.

## Why did a staff authenticator link return me to My schedule?

In the [checked Coach and Counselor examples](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/manuals/01-getting-started-and-mfa.md#checked-coach-and-counselor-identity-paths), the signed-in accounts had no pending authenticator requirement. The generic setup and verification links returned to **My schedule**. Follow the prompts for your own account, since additional duties or a pending identity check can change the flow.

## Does Verify MFA again create a passkey?

No. The [two identity-recheck guides](Short-Deck-Library#identity-recheck-for-staff-passkeys) follow **Verify MFA again** through **Verify your identity** and back to **Staff passkeys**; the empty passkey list remains after reload. They cover only the authenticator path for Company administrator and Coordinator, with existing staff scope unchanged.

## Are passkey registration, sign-in and removal separate tasks?

Yes. The [six passkey guides](Short-Deck-Library#staff-passkey-lifecycle) independently check these three tasks for Company administrator and Coordinator, including retained native credentials/sessions and removal followed by password plus authenticator access. They use a virtual training device; real device, chooser, biometric and browser confirmation-dialog screens are not pictured.

## Where does a Company oversight viewer go after authentication?

The [six oversight authentication guides](Short-Deck-Library#company-oversight-viewer-authentication) retain **Cross-brand oversight** with **COMPANY OVERSIGHT / READ ONLY** and the account’s existing company-wide grant. They distinguish authenticator and virtual training passkey tasks; full oversight/client workflows and real device or confirmation-dialog images remain separate.

## Which guide covers company oversight client records?

Use the [Company oversight viewer guide](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/12-company-oversight-viewer.md) for the checked read-only client reader, matching/empty filters, exact evidence and Next/Previous record pages. Overview filters reset on reload, the exact-evidence disclosure collapses, and the selected record-page offset remains; the fictional client/history stay unchanged.

## Can the platform reader edit a saved note by refreshing?

The [checked platform-only examples](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/13-platform-administrator-clinical-review.md) retain the plain training note and its saved versions, with no editing or Request access workflow. **Reload notes** refreshes that saved view; a known empty client retains its no-notes message without creating a record or changing permissions.

## Why are grant and reactivation unavailable in the checked company-access example?

The [checked company-access tasks](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/14-platform-company-administrator-access.md) show an empty recipient picker, so **Grant access** stays disabled even with a reason filled. Only the reasoned native revocation of a prepared fictional company grant and its actual recent **revoked** event are demonstrated. No grant/reactivation success or onboarding remedy is claimed; the company picker does not filter recent history.

## Does every HMO account have the staff authenticator check?

The [checked HMO-only identity](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/manuals/01-getting-started-and-mfa.md#checked-hmo-only-password-and-passkey-access) uses its actual **Sign out and verify again** action and a fresh password session. It has no required authenticator enrollment or MFA receipt. Accounts with additional roles can differ. Virtual passkey registration, sign-in and removal are checked separately; real-device prompts and recovery are not pictured.

## Does signing in as Branch administrator grant company-wide or clinical access?

The [checked account](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/15-branch-administrator-authentication.md) retains its one explicit branch grant through its six authentication tasks. It has no company-wide administrator or clinical role; configuration saves and delegation remain separate workflows.

## Is a reviewed branch draft already saved?

The [checked branch tasks](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/16-branch-configuration.md) show that **Back to draft** retains unsent fields without a save request; confirmed discard/reload keeps the original profile. The separate profile/policy save guides use **Confirm reviewed save**, the verified-receipt notice and reopened retained values after reload. Booking/cancellation outcomes and uncertain-save recovery remain separate tasks.

## Does a zero service override inherit the branch rule?

The [checked service edit](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/17-branch-services.md) retains an explicit zero-hour override; blank inherits the branch rule. Its separate archived-service example stays listed after reload, while existing appointments remain unchanged. No new booking, cancellation outcome or reactivation is demonstrated.

## Does the location time-zone example reschedule appointments?

The [checked location edit](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/18-branch-locations.md) retains its revised name and UTC after reload, while existing appointment rows, availability rules and calendar blocks stay unchanged. Its synthetic location has no linked appointments, and the existing Online definition stays separate. Linked-record behavior and actual bookings need separate checks.

## Is a saved consent draft already published or accepted?

The [checked consent tasks](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/19-branch-consent.md) keep a saved draft unpublished until a separate explicit publication. Publication retains the fictional version/content but does not prove client delivery or acceptance; existing decisions stay unchanged. Real wording needs the clinic’s responsible review, including a lawyer or Data Protection Officer (DPO) for legal/privacy requirements.

## Does selecting an Intake question create a client answer?

The [checked Intake definition](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/20-branch-intake.md) selects one optional question and retains it through draft save and publication. Its administrative preview answer stays empty and disabled, while existing client answers stay unchanged. After a full page reload, reselect Intake before checking its definition.

## Does retiring a consult reason remove its existing notes?

The [checked Branch catalog retirement](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/21-branch-consult-reasons.md) keeps the definition listed as Retired while its note/version tables remain empty; populated historical notes are not exercised. Save reason submits directly; actual clinician selection and uncertain outcomes require separate checked examples.

## Does branch formulary preparation publish a product?

The [checked branch tasks](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/22-branch-formulary-preparation.md) retain Awaiting review entries, not published versions. Reselect the saved entry after a full reload; worksheet preview is local and its separate preparation action still requires clinical review. All product examples are fictional and do not verify regulatory evidence.

## Does copying professional hours save or reserve them?

The [checked branch tasks](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/23-branch-professional-configuration.md) copy local draft hours; review and explicit confirmation are still required. Keep skips occupied target days and Replace changes matching target-day intervals. No appointment, reservation or actual payment is created.

## Does cancelling a coordinator review clear its selection or change access?

The [checked branch workflow](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/24-branch-coordinator-access.md) retains the local selected brand after **Cancel unsent review**; a separate reload/discard clears it without an access command. Confirmed grant, revoke and same-assignment reactivation retain history, while other roles and brands stay unchanged. The target’s MFA enrollment and actual coordinator use remain separate.

## Does the brand profile preview publish a visitor page?

The [administrator-only preview](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/25-company-brand-profiles.md) explicitly does not publish a visitor page or change access. Brand profile saves are direct; the preview shows saved address/phone but omits configured email, while closing an unsent editor and reopening restores saved values.

## Do color suggestions save automatically or change every brand?

The [checked theme workflows](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/26-company-brand-themes.md) keep accessible-color suggestions unsent until **Save theme**. Company and brand saves/resets target separate records, and editor swatches do not establish visitor appearance, publication or inheritance.

## Do private issuer defaults approve payer documents or clear every brand?

The [checked private-header workflows](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/27-company-document-headers.md) save defaults separately from payer proposal approval and invoice issuance. Brand inheritance creates no local override, and the company-clear example affects an already-cleared brand’s fallback without writing a new brand revision.

## Does the Company administrator location editor use a separate review screen?

The [checked company location tasks](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/28-company-locations.md) save directly with a fixed reason. Selecting a brand targets a location definition while the account remains company-wide; deactivation retains the row/history, but the empty appointment fixture does not establish populated historical preservation or actual booking-choice behavior.

## Does saving a room demonstrate appointment booking or overlap enforcement?

The [checked room guides](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/29-company-rooms.md) verify configuration under one selected fictional brand and preconfigured physical location. Actual bookings, room assignment, buffers, overlap enforcement, populated historical preservation and active-appointment rejection require separate checked workflows.

## Can I clear an equipment tag without deleting or disabling the item?

The [checked equipment tasks](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/30-company-equipment.md) separately remove the current optional tag and later deactivate unused equipment, retaining its saved definition and history. Fictional labels do not verify actual inventory or appointment reservations.

## Does Keep editing save or discard booking-policy changes?

The [checked review-return task](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/31-company-booking-policies.md) closes review while retaining unsent windows. Saving requires a separate explicit confirmation; appointment and financial outcomes are not demonstrated by configuration alone.

## Does an empty service rule list restore brand inheritance?

The [checked cancellation-policy tasks](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/32-company-cancellation-policies.md) retain a separately saved empty override and its history. Brand inheritance requires having no local override; actual case decisions and financial actions remain separate.

## Do policy scope selectors narrow the financial queues?

The [cancellation-policy guide](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/32-company-cancellation-policies.md) distinguishes policy-editor scope from the separate company-wide financial queues. This batch uses empty queues; populated case filtering is not demonstrated.

## Does failed refund follow-up discard the original evidence?

The [checked cancellation-case tasks](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/33-company-cancellation-cases.md) retain the original external reference, date/time and amount through failed follow-up, resume and reconciliation. The app records fictional manual evidence rather than transferring money; an explicit verified-zero review is separate from missing receipt records.

## Does a domain-eligibility rule grant staff or clinical access?

The [checked staff-domain tasks](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/34-company-staff-domain-eligibility.md) save separate company/role eligibility rules without creating accounts or grants. The same fictional domain can retain different Coordinator and Professional rules and histories.

## Does a case-management assignment replace a staff role?

The [checked assignment tasks](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/35-company-case-management-assignments.md) grant, revoke or restore a separate operational designation while retaining the preconfigured brand staff role. Clinical note access and the colleague’s operational workspace are separate from these administrator examples.

## Are Case manager episode tiers clinical recommendations?

The [operational episode examples](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/36-case-manager-operational-episodes.md) use fictional clients and existing staff/case-management access. They illustrate recorded status and review windows, not clinical recommendations, performed follow-up care or notifications. Reopening starts a new window; On hold/Closed have no review scheduled.

## Does a withheld care-gap cell mean zero?

No. The [care-gap summary examples](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/37-case-manager-care-gap-summary.md) show that empty, small and complementary cohorts can be withheld. Reported values count active episodes that passed the distinct-client privacy gate; they are not unique-client totals. These are read-only synthetic examples, with closed records excluded from the active projection.

## Does cancelling a branch-administrator review clear the selected brands?

No. The [branch-access examples](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/38-company-administrator-branch-access.md) show that cancelling an unsent review retains the checkbox choices without recording a grant. Accepting the separate reload-discard confirmation clears them. Explicit confirmation and fresh current-access checks are separate from unsent choices and historical receipts.

## Does an audit-view count of 50 mean 50 clients?

No. The [read-audit examples](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/39-company-administrator-read-audit.md) distinguish a current 50-entry page from an earlier viewer read’s returned metadata count. The source directory example counts 3 returned objects. Audit viewing records metadata of its own while staff, business and clinical data stay unchanged.

## Does saving draft scoring activate an assessment?

No. The [original fictional draft examples](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/40-company-administrator-assessment-drafts.md) retain one inactive v1 with all four review types pending. Draft configuration does not establish real instrument rights, clinical validity or a final safety classification.

## Does a source-rights record apply to a revised assessment draft?

The [checked original practice example](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/41-company-administrator-assessment-rights.md) keeps the original v1 and rights record while creating a separate inactive v2 with no scoring or reviews. Professional review and real instrument reuse terms remain separate.

## Why does my assessment workspace show no drafts or recording controls?

The checked [Counselor and Coach examples](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/46-counselor-coach-assessment-workspaces.md) show empty draft, progress and assigned-response sections for two separate accounts with only their own verified qualification. A prepared original draft remains stored, so the empty text does not prove global absence; additional qualifications, assignments and account scope can change availability.

## Why does a saved workplan record still show Withheld for privacy?

The register can retain an individual record while the annual total remains withheld. A released total depends on the applicable evidence and privacy conditions. [Workplan register walkthroughs](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/53-company-administrator-institutional-workplan-registers.md).

## How do staff set up or reset a password?

Use the private setup or reset link sent to the invited or staff mailbox. Password setup and staff access review have separate results. [Invited staff guide](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/63-invited-staff-password-entry.md) · [Coordinator guide](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/64-coordinator-password-recovery.md).

## Where should a Lifestyle medicine physician check intake follow-up?

Check entry-point availability for a physician with only the reviewed Lifestyle medicine specialty. [Walkthroughs](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/61-lifestyle-medicine-physician-intake-followup.md).

## Where should a Institutional counselor check intake follow-up?

Find confirmed and pending visits in **IHC Today**, and add intake follow-up to the assigned confirmed appointment. [Walkthroughs](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/62-ihc-professional-intake-followup.md).

## Where can a Psychiatrist add intake follow-up?

Open **Session notes** for the assigned appointment from **Schedule**. **Clinical history** shows the read-only intake record. Use **Save current draft** after adding and reviewing the follow-up. [Walkthroughs](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/60-psychiatrist-intake-followup.md).

## Where can a Psychotherapist add intake follow-up?

Open **Session notes** for the assigned appointment from **Schedule**. **Clinical history** shows the read-only intake record. Use **Save current draft** after adding and reviewing the follow-up. [Walkthroughs](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/58-psychotherapist-intake-followup.md).

## Where can a Psychologist add intake follow-up?

Open **Session notes** for the assigned appointment from **Schedule**. **Clinical history** shows the read-only intake record. Use **Save current draft** after adding and reviewing the follow-up. [Walkthroughs](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/59-psychologist-intake-followup.md).

## Where can a Counselor add intake follow-up?

Open **Session notes** for the assigned appointment from **Schedule**. **Clinical history** provides the read-only intake record. Use **Save current draft** after adding and reviewing the follow-up. [Counselor walkthroughs](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/57-counselor-intake-followup.md).

## Where can a Coach add intake follow-up?

Open **Session notes** for the assigned appointment from **Schedule**. **Clinical history** provides the read-only intake record. Use **Save current draft** after adding and reviewing the follow-up. [Coach walkthroughs](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/56-coach-intake-followup.md).

## Does Preview roster replace the current roster?

**Preview roster** shows the proposed replacement. **Apply reviewed roster** is the separate action that saves the replacement for the selected brand. [Roster walkthroughs](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/55-company-administrator-institutional-roster-training.md).

## What does Print workplan include?

It uses the saved quantitative preview for the selected brand and Manila year. The checked print output includes annual deliverables and actual states. The editor, unsent target values and evidence registers stay out of the printout. [Workplan print examples](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/54-company-administrator-institutional-workplan-print.md).

## Which annual targets appear in the institutional workplan preview?

The preview reads the saved targets for the selected brand and year. Close it to return to any unsent edit still in the editor. [Workplan walkthrough](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/52-company-administrator-institutional-workplan.md).

## Where can engineering see confusing flows and missing variations?

Use the [process findings register](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/PROCESS_FINDINGS.md) for observations, evidence, suggested actions and resolution status. Its linked observation ledger records one process note for each of the 1,968 checked guides in the current plan. The coverage tracker records task and export status.

## Does Review plan save a membership or grant benefits?

**Review plan** shows the chosen terms before a separate **Confirm save** decision. The [membership draft examples](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/51-company-administrator-membership-draft-reviews.md) leave every review unsent, so they create no plan, funded membership, learning entitlement or helpline access; returning to editing retains only the local draft.

## Does saving a self-pay plan issue credits or helpline access?

The [checked self-pay catalog examples](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/50-company-administrator-self-pay-plans.md) save commercial terms and exact-revision late-credit choices. They create no purchase, payment, usable client credits, funded membership, learning grant or helpline token; issuer-key **Sign and save** is a separate pending workflow.

## Why does program verification retain my draft while browser Reload clears it?

The [checked brand-program examples](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/49-company-administrator-brand-programs.md) show that **Verify account and reload current programs** rechecks the account and current configuration while retaining the mounted local draft. Full browser Reload, after its native leave-page confirmation, discards the unsent draft or clears the local reason while loading the published current values.

## Why did the previous assessment version disappear after publication or retirement?

In the checked [Company administrator examples](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/48-company-administrator-assessment-publication.md), publishing a newer same-brand/code version automatically retires the earlier active version, and explicit retirement also removes that card from the refreshed list. The version rows and review records remain stored; an absent card does not mean deletion.

## Does revoking a patient-result release delete an existing download?

The checked [Psychologist revocation examples](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/47-psychologist-patient-result-release.md) remove the fixture result from eligibility for future approved exports while retaining the original release history. The exercise creates no patient download and does not demonstrate deleting any existing file; export authorization and delivery are separate workflows.

## Does an assessment draft review release a patient result?

The checked Psychiatrist, Psychologist, Psychotherapist and [Psychometrician practice tasks](https://github.com/mykelu/mh-clinic-docs/blob/docs/persona-feature-visual-decks-20261129/personas/45-psychometrician-assessment-reviews.md) retain separate exact-version draft reviews while their practice forms stay inactive, without client answers or scores. Patient-result release/revocation and administrator rights/activation remain separate workflows.

---

← Previous: [Getting Started](Getting-Started) · [Home](Home) · [Getting Started](Getting-Started) · [FAQ](FAQ) · Next: [Glossary](Glossary) →
