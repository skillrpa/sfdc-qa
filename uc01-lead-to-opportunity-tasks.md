# UC-01 Lead-to-Opportunity Conversion — Implementation Tasks

**Source SDD:** `UC01-Lead-to-Opportunity-Test-Design.md`
**SDD scope:** single-product
**Execution autonomy:** autonomous
**Delivery model:** cloud (org `skillrpa` / `DefaultTenant`)
**Generation date:** 2026-06-24

**App type:** web (Salesforce Lightning — from §9)
**App state:** user-will-open at build time (resolved by `uipath-rpa` during live capture)
**UI targeting:** agent-builds-you-review (default)

> Tasks below are derived from the SDD. The SDD remains the architectural source of truth.
> Scope is UI-based automation only; data-driven input comes from a UiPath Data Service entity (no queues).

## Stop conditions

- Salesforce login fails and cannot be recovered with the Orchestrator Asset credentials.
- The Salesforce org lacks the required configuration to exercise a test (no Duplicate Rule, no Convert/Merge permission) AND the SDD's documented fallback (log gap / partial pass) cannot be applied.
- A Salesforce UI element cannot be captured reliably after 3 selector-improvement attempts.
- The `UC01_LeadTestData` Data Service entity cannot be created or read (Data Service unavailable / permission denied).
- A leftover test Lead/Account from a prior run blocks idempotent execution and cleanup ordering is ambiguous.

---

## Task T1 — uipath-data-fabric — Create & seed `UC01_LeadTestData` entity

**Identity:** `data-fabric:UC01:entity:UC01_LeadTestData`
**Status:** [ ] pending
**Blocked by:** none
**Skill prompt:**

> Load `uipath-data-fabric`. Create the Data Service entity `UC01_LeadTestData` with the 15 attributes and types exactly as defined in §5 "Data Service entity — `UC01_LeadTestData`" of the SDD (`ScenarioKey` unique Text key, plus the lead/opportunity fields). Then seed the entity with the three recommended variations from §17 "Data-Driven Variation Plan": `TC01_Valid` (canonical values from §17 Canonical Test Case), `TC01_DupEmail`, `TC01_AltCompany`. Optionally also create `UC01_TestRunLog` per §5 for results write-back. Use `uip df` for entity/record operations.
> Use values, mappings, and structure exactly as documented in the SDD at `UC01-Lead-to-Opportunity-Test-Design.md`. Do not infer or guess.

- [ ] Create entity `UC01_LeadTestData` with the 15 attributes/types from §5
- [ ] Seed records `TC01_Valid`, `TC01_DupEmail`, `TC01_AltCompany` with §17 values
- [ ] (Optional) Create `UC01_TestRunLog` entity per §5
- [ ] Reference the entity in the project (`project.json` `entitiesStores`)
- [ ] **Validate:** `uip df` query returns the seeded records; entity is importable into the Studio project

---

## Task T2 — uipath-rpa — Capture Salesforce Object Repository screens

**Identity:** `rpa:SalesforceAppTesting:object-repository`
**Status:** [ ] pending
**Blocked by:** none
**Skill prompt:**

> Load `uipath-rpa`. Capture the 8 Salesforce Lightning screens/element groups listed in §11 "UI Element Groups (selector inventory)" of the SDD into the project Object Repository (`.objects/`): Login, Lead New form, Lead Detail, Lead List View, Duplicate modal (Indicate — appears after Save), Convert Lead page, Account/Contact/Opportunity Detail, Global Search. Use the capture method named per row. App type is web (browser). Targeting: agent builds, user reviews.
> Use values, mappings, and structure exactly as documented in the SDD at `UC01-Lead-to-Opportunity-Test-Design.md`. Do not infer or guess.

- [ ] Capture screens 1–4 and 6–8 via `uia-configure-target`
- [ ] Capture screen 5 (Duplicate modal) via Indicate after a Save action
- [ ] Organize descriptors by screen in the Object Repository
- [ ] **Validate:** all elements resolve against the live Salesforce org; project compiles

---

## Task T3 — uipath-rpa — Reusable workflows (Login, GetTestData, CreateLead, ConvertLead, DeleteRecord)

**Identity:** `rpa:SalesforceAppTesting:Workflows`
**Status:** [ ] pending
**Blocked by:** T1, T2
**Skill prompt:**

> Load `uipath-rpa`. Author the 5 reusable workflows in §11 Workflow Inventory rows 6–10 of the SDD: `LoginSalesforce.xaml` (login with E1/E2 retry), `GetTestData.xaml` (query `UC01_LeadTestData` Data Service entity by `ScenarioKey`, return `dtLeadRow`), `CreateLead.xaml` (fill Lead form steps 3–7), `ConvertLead.xaml` (steps 21–24), `DeleteSalesforceRecord.xaml` (UI delete, child-first ordering per E11). Use the Object Repository from T2 and the in-memory data keys from §5. Wire credentials from the existing `TestFramework/Utils/InitAllAssets.xaml`.
> Use values, mappings, and structure exactly as documented in the SDD at `UC01-Lead-to-Opportunity-Test-Design.md`. Do not infer or guess.

- [ ] Implement `Workflows/LoginSalesforce.xaml` with retry per E1/E2
- [ ] Implement `Workflows/GetTestData.xaml` reading the Data Service entity
- [ ] Implement `Workflows/CreateLead.xaml`, `Workflows/ConvertLead.xaml`, `Workflows/DeleteSalesforceRecord.xaml`
- [ ] **Validate:** project compiles; `GetTestData` returns a seeded record at runtime

---

## Task T4 — uipath-rpa — Test case TC-01-01 (Lead form validation)

**Identity:** `rpa:SalesforceAppTesting:Tests/TC_01_01_LeadFormValidation.xaml`
**Status:** [ ] pending
**Blocked by:** T1, T2, T3
**Skill prompt:**

> Load `uipath-rpa`. Author the data-driven test case `Tests/TC_01_01_LeadFormValidation.xaml` covering spec steps 1–7 (§3) with the assertions in §17 "TC-01-01" and exception handling B1, B6, E1–E4. Bind test data to the `UC01_LeadTestData` entity (`GetTestData`). Use UiPath Testing assertions (Verify Element Exists / NOT Exists, Verify Expression). Reuse `LoginSalesforce.xaml` and `CreateLead.xaml`.
> Use values, mappings, and structure exactly as documented in the SDD at `UC01-Lead-to-Opportunity-Test-Design.md`. Do not infer or guess.

- [ ] Implement steps 1–7 with assertions per §17 TC-01-01
- [ ] Handle amber scenarios B1, B6 and errors E1–E4
- [ ] Bind to Data Service test row; output `LeadID`
- [ ] **Validate:** test case compiles and runs green against the live org

---

## Task T5 — uipath-rpa — Test case TC-01-02 (save & list-view verification)

**Identity:** `rpa:SalesforceAppTesting:Tests/TC_01_02_LeadSaveAndListView.xaml`
**Status:** [ ] pending
**Blocked by:** T3, T4
**Skill prompt:**

> Load `uipath-rpa`. Author `Tests/TC_01_02_LeadSaveAndListView.xaml` covering steps 8–14 (§3) with §17 "TC-01-02" assertions and exceptions E5, E6, E7, B7. Consume `LeadID` from TC-01-01. Verify list view, detail fields, inline edit Rating Hot↔Warm, and Activity Timeline.
> Use values, mappings, and structure exactly as documented in the SDD at `UC01-Lead-to-Opportunity-Test-Design.md`. Do not infer or guess.

- [ ] Implement steps 8–14 with assertions per §17 TC-01-02
- [ ] Handle E5/E6/E7 and B7 (inline-edit fallback to Edit button)
- [ ] **Validate:** test case compiles and runs green

---

## Task T6 — uipath-rpa — Test case TC-01-03 (dedup & merge)

**Identity:** `rpa:SalesforceAppTesting:Tests/TC_01_03_LeadDedupAndMerge.xaml`
**Status:** [ ] pending
**Blocked by:** T3, T5
**Skill prompt:**

> Load `uipath-rpa`. Author `Tests/TC_01_03_LeadDedupAndMerge.xaml` covering steps 15–20 (§3) with §17 "TC-01-03" assertions and exceptions B2, B3, E8. Step 19 uses the UI adaptation: filter the 'All Leads' list view by email and assert row count = 1 (no SOQL/REST). Output `LeadID2`.
> Use values, mappings, and structure exactly as documented in the SDD at `UC01-Lead-to-Opportunity-Test-Design.md`. Do not infer or guess.

- [ ] Implement steps 15–20 with assertions per §17 TC-01-03
- [ ] Implement step 19 as UI list-view count = 1 (UI adaptation)
- [ ] Handle B2 (expected duplicate modal), B3 (merge-permission partial pass), E8
- [ ] **Validate:** test case compiles and runs green

---

## Task T7 — uipath-rpa — Test case TC-01-04 (conversion & cross-object mapping)

**Identity:** `rpa:SalesforceAppTesting:Tests/TC_01_04_LeadConversionMapping.xaml`
**Status:** [ ] pending
**Blocked by:** T3, T6
**Skill prompt:**

> Load `uipath-rpa`. Author `Tests/TC_01_04_LeadConversionMapping.xaml` covering steps 21–30 (§3) with §17 "TC-01-04" assertions and exceptions B4, B5, B8, E9. Use `ConvertLead.xaml`; verify cross-object mapping per §6 (Account/Contact/Opportunity), converted-lead lock (BR-11), and double-convert block. Output `AccountID`.
> Use values, mappings, and structure exactly as documented in the SDD at `UC01-Lead-to-Opportunity-Test-Design.md`. Do not infer or guess.

- [ ] Implement steps 21–30 with assertions per §17 TC-01-04 and §6 mappings
- [ ] Handle B4, B5, B8, E9
- [ ] **Validate:** test case compiles and runs green

---

## Task T8 — uipath-rpa — Test case TC-01-05 (post-conversion integrity & audit)

**Identity:** `rpa:SalesforceAppTesting:Tests/TC_01_05_PostConversionIntegrity.xaml`
**Status:** [ ] pending
**Blocked by:** T3, T7
**Skill prompt:**

> Load `uipath-rpa`. Author `Tests/TC_01_05_PostConversionIntegrity.xaml` covering steps 31–35 (§3) with §17 "TC-01-05" assertions and exceptions B9, E10, E11. Step 33 cross-validation is satisfied via UI (steps 27+32) — no API. Step 35 deletes via UI (`DeleteSalesforceRecord.xaml`, child-first) and confirms via global search "no results". Capture evidence via `TestFramework/Utils/TakeScreenshot.xaml`.
> Use values, mappings, and structure exactly as documented in the SDD at `UC01-Lead-to-Opportunity-Test-Design.md`. Do not infer or guess.

- [ ] Implement steps 31–35 with assertions per §17 TC-01-05
- [ ] Implement step 35 as UI delete + global-search "no results" (UI adaptation)
- [ ] Handle B9, E10, E11; capture screenshot evidence
- [ ] **Validate:** test case compiles and runs green

---

## Task T9 — uipath-rpa — Testing (MANDATORY)

**Identity:** `rpa:SalesforceAppTesting:testing`
**Status:** [ ] pending
**Blocked by:** T4, T5, T6, T7, T8
**Skill prompt:**

> Load `uipath-rpa` and run its testing workflow end-to-end. Always thorough: happy path + edge cases + error scenarios for all 5 test cases, executed data-driven across the `UC01_LeadTestData` variations (`TC01_Valid`, `TC01_DupEmail`, `TC01_AltCompany`). See the skill's testing references for commands and test-case execution. Do not describe the testing procedure here — the specialist owns it.
> Use values, mappings, and structure exactly as documented in the SDD at `UC01-Lead-to-Opportunity-Test-Design.md`. Do not infer or guess.

- [ ] Run all 5 test cases against each active Data Service variation
- [ ] Confirm amber exception paths (B1–B9) and error paths (E1–E11) are handled, not failed
- [ ] **Validate:** all tests pass (or documented partial-pass per B3/B6/B8); results recorded

---

## Task T10 — uipath-test — Test Manager project, cases, sets & publishing

**Identity:** `test:SalesforceAppTesting:test-manager`
**Status:** [ ] pending
**Blocked by:** T9
**Skill prompt:**

> Load `uipath-test`. In UiPath Test Manager, create/align the test project for UC-01, register the 5 test cases (TC-01-01…TC-01-05), group them into a UC-01 test set, link the Studio automated test cases, and configure result publishing so executions report pass/fail with step logs and screenshot evidence (spec step 35). Map each Test Manager case to the corresponding `Tests/TC_01_0X_*.xaml`.
> Use values, mappings, and structure exactly as documented in the SDD at `UC01-Lead-to-Opportunity-Test-Design.md`. Do not infer or guess.

- [ ] Create the UC-01 test project and 5 test cases in Test Manager
- [ ] Group into a UC-01 test set and link automated cases
- [ ] Configure result publishing (pass/fail, step logs, evidence)
- [ ] **Validate:** a sample execution publishes results to Test Manager

---

## Task T11 — uipath-solution — Pack the `.uipx`

**Identity:** `solution:SalesforceAppTesting:pack`
**Status:** [ ] pending
**Blocked by:** T9, T10
**Skill prompt:**

> Load `uipath-solution`. Wrap the `Salesforce Application testing` Test Automation project into a deployable `.uipx` per §18 of the SDD: `uip solution init`, `uip solution project add`, `uip solution resources refresh` (includes the `UC01_LeadTestData` Data Service entity reference), `uip solution pack`. Produce the `.uipx` artefact.
> Use values, mappings, and structure exactly as documented in the SDD at `UC01-Lead-to-Opportunity-Test-Design.md`. Do not infer or guess.

- [ ] `uip solution init` + `project add` for the Test Automation project
- [ ] `uip solution resources refresh` to capture the Data Service entity reference
- [ ] `uip solution pack` → `.uipx`
- [ ] **Validate:** `.uipx` packs without error
</content>
