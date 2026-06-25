# Test Design Document (SDD) — UC-01 Lead-to-Opportunity Conversion with Validation Rules

> Scope of this document: UC-01 only — all 5 test cases (TC-01-01 … TC-01-05, 35 steps).
> Automation approach: **UI-based automation** against Salesforce Lightning.
> Data-driven source: **UiPath Data Service (Data Fabric entity)** — **not** Orchestrator Queues.

---

## Document History

| Date | Version | Author | Role | Comments |
|---|---|---|---|---|
| 2026-06-24 | 1.0 | Leela Singareddy | QA Lead | Initial Test Design Document for UC-01 (from UiPath_SF_TestSpec_v3.docx) |

---

## Document Control

| Field | Value |
|---|---|
| **Author** | Leela Singareddy |
| **Delivery model** | UiPath Automation Cloud |
| **Scope** | Single project — RPA Test Automation |
| **Project list section** | §11 |
| **Tasks file** | `uc01-lead-to-opportunity-tasks.md` |
| **Date** | 2026-06-24 |

---

## Key Design Decisions

| # | Decision | Picked | One-sentence reason |
|---|---|---|---|
| 1 | **Platform constraints** (Constraint Gate) | cloud; no products blocked | Resolved from `uip login status` → BaseUrl `staging.uipath.com` (org `skillrpa` / `DefaultTenant`). |
| 2 | **Scope** (Level 1) | Single-product RPA Test Automation | One application under test (Salesforce); existing project `project.json` has `outputType: "Tests"`. |
| 3 | **RPA sub-type** (Level 1.5) | Test Automation | Spec is assertion-driven UI test cases with Test Manager publishing and data-driven variations. |
| 4 | **Authoring mode** (Level 2) | XAML | All 35 steps are Salesforce Lightning UI driving (click/type/get-text/verify) with no in-scope data shaping or HTTP work. |
| 5 | **Framework** | UiPath Test Automation framework (Given/When/Then + SetUp/TearDown) | Validation suite, not a transactional process — REFramework/queues do not apply; per-row iteration is driven from a Data Service entity. |

---

## Recommended Scope

**Recommendation:** Single-product — RPA Test Automation
**Delivery model:** cloud (org `skillrpa`, tenant `DefaultTenant`)
**Blocked by platform:** none

---

## Table of Contents

1. Process Overview
2. Process Map
3. Detailed Process Steps
4. Business Rules
5. Data Definitions
6. Value Mappings
7. Exception Handling
8. Error Handling
9. Application Inventory
10. Master Project Architecture
11. Project Structure
12. Queue Architecture
13. Implementation Mode
14. Packages
15. Credentials & Assets
16. Deployment Environment
17. Testing Strategy
18. Next Steps

---

## 1. Process Overview

| Field | Value |
|---|---|
| **Process name** | UC-01 — Lead-to-Opportunity Conversion with Validation Rules |
| **Objective** | Validate the complete lead lifecycle in Salesforce Sales Cloud: create a lead with deliberate data errors to trigger validation rules, correct the data, deduplicate/merge, convert to an Opportunity with linked Account and Contact, verify all cross-object field mappings, and audit Activity History — handling real-world exceptions (network drops, session timeout, duplicate detection, browser crash, page-load failures) along the way. |
| **Salesforce module** | Sales Cloud — Leads, Opportunities, Contacts, Accounts, Activity History |
| **Department / Function** | QA / Test Automation |
| **Schedule** | On-demand + regression run (CI / Test Manager triggered) |
| **Volume** | 5 test cases × N data variations per run (data-driven from Data Service) |
| **Avg. handling time (manual)** | ~35 UI steps, ~25–35 min manual per full pass |
| **Avg. handling time (automated target)** | ~6–10 min per data variation (UI automation) |
| **Exception rate** | 9 amber exception scenarios designed into the 35 steps (must be handled, not failed) |

### Delivery Team

| Role | Name | Contact |
|---|---|---|
| Test Engineer / Developer | Resource 1 (1–2 yrs experience) | [SME REVIEW] |

> The spec assigns UC-01 to "Resource 1". No other contacts are named in the source document; rows omitted rather than invented.

### In Scope

- All 5 test cases of UC-01: TC-01-01 → TC-01-05 (35 steps).
- **UI-based automation only** — Salesforce Lightning UI (browser) driven via UiPath UI Automation.
- Data-driven execution: test data sourced from a **UiPath Data Service (Data Fabric) entity** (`UC01_LeadTestData`).
- Exception/amber-scenario handling for each step (network drop, session timeout, duplicate, browser crash, slow response, etc.).
- Assertions via UiPath Testing activities (Verify Element Exists / NOT Exists, Verify Expression, Get Text comparisons).
- Result publishing to **UiPath Test Manager**.
- Screenshot evidence capture (existing `TestFramework/Utils/TakeScreenshot.xaml`).

### Out of Scope (this phase)

- **REST / SOQL / OAuth API verification steps** from the source spec are **re-expressed as UI checks** (see §3 and §17). The raw API calls themselves (OAuth token POST, SOQL via REST, HTTP PATCH/DELETE) are **deferred** — this phase is UI-only per the engagement decision. Specifically:
  - Step 19 (SOQL count of remaining leads after merge) → UI list-view count verification.
  - Step 33 (SOQL cross-validate Opportunity) → already covered by UI assertions on the Opportunity record (Step 27) and the Account → Opportunities related list (Step 32).
  - Step 35 (delete via API + SOQL count=0) → UI delete + UI global-search "no results" confirmation.
- Orchestrator Queue-based processing (explicitly replaced by Data Service).
- UC-02 … UC-06 (other use cases in the source document).

---

## 2. Process Map

```mermaid
flowchart TD
    Start([Start: SetUp - login, read Data Service test row]) --> TC1[TC-01-01: Lead form validation - error injection & correction]
    TC1 --> TC2[TC-01-02: Lead save & list-view verification]
    TC2 --> TC3[TC-01-03: Lead deduplication & merge]
    TC3 --> TC4[TC-01-04: Lead conversion with cross-object mapping]
    TC4 --> TC5[TC-01-05: Post-conversion integrity & activity-history audit]
    TC5 --> Teardown[TearDown: delete test data, publish to Test Manager]
    Teardown --> End([End])
```

| Step | Description | Application |
|---|---|---|
| 1–7 | Lead form validation: error injection & correction | Salesforce (Leads) |
| 8–14 | Lead save & list-view / detail verification, inline edit, activity timeline | Salesforce (Leads) |
| 15–20 | Duplicate detection, force-save, merge, post-merge integrity | Salesforce (Leads) |
| 21–30 | Convert lead → Account + Contact + Opportunity, cross-object mapping, double-convert block | Salesforce (Leads/Accounts/Contacts/Opportunities) |
| 31–35 | Log activity, related-list verification, evidence capture, teardown, publish | Salesforce + Test Manager |

---

## 3. Detailed Process Steps

> One row per source-spec step. "UI adaptation" column flags steps re-expressed from API → UI per the in-scope decision.

### Step Summary

| # | TC Ref | Action | Input | Expected Result / Assertion | Amber Exception (must handle) | UI adaptation |
|---|---|---|---|---|---|---|
| 1 | TC-01-01 | Launch SF login, enter Asset credentials, click Login | Asset creds | URL contains `/lightning/` | Network drop during login → enable WiFi, retry ×3 | — |
| 2 | TC-01-01 | Navigate Leads > New; verify mandatory labels | — | New Lead form rendered; `Last Name`, `Company` labels exist | Session timeout → re-auth from Asset | — |
| 3 | TC-01-01 | Enter First/Last/Company, leave Phone blank, Save | Name+Company | Validation error references Phone; record NOT saved; URL still `/new` | Slow SF >15s → raise element wait to 30s | — |
| 4 | TC-01-01 | Enter Phone=`abc-INVALID`, Save | Invalid phone | Field-level format error on Phone | No format rule in org → log config gap | — |
| 5 | TC-01-01 | Clear Phone, enter `+1-415-555-0100`; add Email, Source=Web, Rating=Hot | Corrected data | Phone attribute = `+1-415-555-0100`; no errors | Browser crash → Try-Catch, relaunch, re-navigate | — |
| 6 | TC-01-01 | Enter Annual Revenue, Employees, Status='Open - Not Contacted' | Revenue/Emp | No `.slds-has-error` element present | Currency rejects commas → enter unformatted | — |
| 7 | TC-01-01 | Click Save; capture toast | — | Toast 'Lead was saved'; URL contains `/Lead/` | Duplicate detected → 'Save Anyway' | — |
| 8 | TC-01-02 | Extract Lead ID from URL via RegEx → `LeadID` | URL | 18-char SF record ID | URL format shift → tolerant RegEx | — |
| 9 | TC-01-02 | Open Leads > 'My Leads' list view | — | List renders ≥1 row | 0 records → switch to 'All Leads', retry | — |
| 10 | TC-01-02 | Locate 'Testerton' row; assert columns | — | Company/Email/Source/Status match test data | Row on page 2 → sort by Last Name, retry | — |
| 11 | TC-01-02 | Open record; verify all saved fields | — | Phone/Email/Rating/Revenue/Employees correct | 404 (deleted) → log, abort TC, flag dependency | — |
| 12 | TC-01-02 | Inline-edit Rating Hot→Warm, save | Warm | Rating='Warm'; inline save toast | No inline pencil → use Edit button | — |
| 13 | TC-01-02 | Revert Rating Warm→Hot inline | Hot | Rating='Hot' | — | — |
| 14 | TC-01-02 | Verify Activity Timeline ≥1 entry | — | Timeline section visible; count ≥1 | — | — |
| 15 | TC-01-03 | Create 2nd Lead, same email, Save | Same email | Duplicate Rule warning modal with email | Network drop on save → reconnect, retry | — |
| 16 | TC-01-03 | On modal click 'View Duplicates' | — | Duplicate panel shows 'John Testerton' / Acme Corp | — | — |
| 17 | TC-01-03 | Close modal, 'Save Anyway' | — | 2nd Lead saved; `LeadID2 != LeadID1` | — | — |
| 18 | TC-01-03 | Select both leads in list view > Merge; choose master | — | Merge wizard; master selected; merge confirmed | Merge button absent (no perm) → log, skip to 19, partial pass | — |
| 19 | TC-01-03 | Confirm only master lead remains | — | Exactly 1 lead with that email | OAuth 401 in original spec | **UI:** filter 'All Leads' list view by email → assert row count = 1 (replaces SOQL/REST) |
| 20 | TC-01-03 | Open merged lead; confirm master fields intact | — | Phone/Email/Rating='Hot' retained | — | — |
| 21 | TC-01-04 | Open lead, click Convert; verify Convert page | — | Convert page with Account/Contact/Opportunity sections | Convert absent → check Status, log | — |
| 22 | TC-01-04 | 'Create New Account' = 'Acme Corp'; check no dup warning | Acme Corp | New Account section shows 'Acme Corp' | Existing account → choose existing, assert selected | — |
| 23 | TC-01-04 | 'Create New Contact'; verify name pre-filled | — | First='John', Last='Testerton' pre-populated | — | — |
| 24 | TC-01-04 | 'Create New Opportunity'; set Name + Close Date; Convert | Opp name, close date | Success page with 3 record links | WiFi off mid-convert → reconnect, retry | — |
| 25 | TC-01-04 | Open created Account; verify name | — | Account='Acme Corp'; store `AccountID` | — | — |
| 26 | TC-01-04 | Open created Contact; verify fields + Account lookup | — | First/Last/Email match; Account='Acme Corp' | — | — |
| 27 | TC-01-04 | Open created Opportunity; verify Stage/Account/Close Date | — | Stage='Prospecting'; Account='Acme Corp'; Close Date set | — | — |
| 28 | TC-01-04 | Verify original lead Status='Converted' and locked | — | Status='Converted'; Edit disabled/absent | — | — |
| 29 | TC-01-04 | Attempt 2nd conversion of same lead | — | Convert button absent on converted lead | — | — |
| 30 | TC-01-04 | Set Opportunity Amount='$25,000', Save | $25,000 | Amount saved = $25,000 | Validation blocks Amount → log rule, document env-specific | — |
| 31 | TC-01-05 | Log a Call on Opportunity: 'Discovery call', 30 min, Completed | Activity | Activity row 'Discovery call' in timeline | Required 'Type' field → populate, retry | — |
| 32 | TC-01-05 | Verify Opportunity under Account > Opportunities related list | — | Opportunity 'Acme Corp – Initial Deal Q3' listed | — | — |
| 33 | TC-01-05 | Cross-validate Opportunity Stage + Account link | — | Stage='Prospecting'; Account matches | Token 401 in original spec | **UI:** verified via Step 27 (Opportunity record) + Step 32 (related list) — no API |
| 34 | TC-01-05 | Screenshot Opportunity record as evidence | — | `TC01_Opportunity_[timestamp].png` saved | Screenshot fails (minimised) → maximise, retry | Use `TestFramework/Utils/TakeScreenshot.xaml` |
| 35 | TC-01-05 | Delete test Account (cascades), publish to Test Manager | — | Records deleted; org clean; TM result posted | Delete blocked by child records → delete Opportunity first, then Account | **UI:** delete via record action menu; confirm via global search 'no results' (replaces SOQL count=0). TM publish = native Test Manager, not in-workflow API |

### Step Details

#### Step 7 — Save with duplicate-warning branch
The Save action has two outcomes: (a) success toast `Lead was saved` and navigation to `/Lead/<id>/view`; or (b) a Duplicate Rule modal. The test must branch: on the modal, click **Save Anyway** to continue, then proceed to Step 8. Both branches are valid pass conditions; only a hard error (no toast, no modal) fails the step.

#### Step 18–19 — Merge and post-merge integrity
Merge requires the **Merge Leads** permission. If the Merge button is absent, log the permission gap, mark TC-01-03 a **partial pass**, and skip to the post-merge verification using the master record directly. Post-merge "only one lead remains" is asserted via the **UI list view filtered by email** (count = 1) for this UI-only phase.

---

## 4. Business Rules

| ID | Rule Name | Description | Trigger Condition | Validation (regex / range / type / allowed values) | Affected Steps |
|---|---|---|---|---|---|
| BR-01 | Phone required | Lead Phone must not be blank on save | Save with blank Phone | non-empty string | 3 |
| BR-02 | Phone format | Phone should match a valid phone format | Save with non-numeric phone | `^\+?[0-9\-\s()]{7,20}$` (org-dependent; if no rule, document gap) | 4, 5 |
| BR-03 | Corrected phone canonical value | Accepted corrected phone | After correction | `= +1-415-555-0100` | 5, 11, 20 |
| BR-04 | Mandatory lead fields | Last Name + Company required | Lead create | non-empty strings | 2, 3 |
| BR-05 | Annual Revenue numeric | Currency entered without thousands separators when org rejects commas | Revenue entry | `decimal >= 0` (enter `500000`) | 6 |
| BR-06 | Employees numeric | Employees is an integer | Employees entry | `int >= 0` (= 250) | 6 |
| BR-07 | Rating allowed values | Rating restricted to picklist | Rating set / inline edit | allowed: `{ Hot, Warm, Cold }` | 5, 12, 13 |
| BR-08 | Duplicate detection | Same email triggers Duplicate Rule | 2nd lead, same email | email equality `john.testerton@acme-test.com` | 15, 16 |
| BR-09 | Unique record IDs | Each saved lead has distinct 18-char ID | After save | `LeadID2 != LeadID1`; `^[A-Za-z0-9]{18}$` | 8, 17 |
| BR-10 | Lead source enum | Lead Source from picklist | Lead create | allowed: `{ Web, Phone, Email, ... }`, expected `Web` | 5 |
| BR-11 | Converted lead lock | Converted lead is read-only and cannot be re-converted | After conversion | Status=`Converted`; Convert/Edit absent | 28, 29 |
| BR-12 | Opportunity defaults on convert | Opportunity Stage + Account derived from lead | Conversion | Stage=`Prospecting`; Account=`Acme Corp` | 27 |
| BR-13 | Opportunity amount | Amount saved as currency | Amount set | `= $25,000`; `decimal >= 0` | 30 |
| BR-14 | Activity logged | Logged call appears in timeline | Log a Call | subject=`Discovery call`, status=`Completed`, duration=30 | 31 |

---

## 5. Data Definitions

> Implementation Mode is **XAML** (§13) → Option B (dictionary tables). The data-driven source of truth is a **UiPath Data Service (Data Fabric) entity**, defined below; at runtime each test reads one entity record into the in-memory dictionary.

### Data Service entity — `UC01_LeadTestData` (data-driven input)

> One record per test-data variation. The 5 test cases are bound to this entity; the suite iterates active records. Created via the `uipath-data-fabric` skill (`uip df`). Default field type is Text unless noted.

| Field (entity attribute) | Type | Example | Description |
|---|---|---|---|
| `ScenarioKey` | Text (unique) | `TC01_Valid` | Unique key identifying the data variation |
| `LeadFirstName` | Text | `John` | Lead first name |
| `LeadLastName` | Text | `Testerton` | Lead last name |
| `Company` | Text | `Acme Corp` | Company / account name |
| `LeadSource` | Text | `Web` | Lead Source picklist value |
| `Email` | Text | `john.testerton@acme-test.com` | Lead email (also drives duplicate scenario) |
| `PhoneInvalid` | Text | `abc-INVALID` | Deliberately invalid phone for validation step |
| `PhoneCorrected` | Text | `+1-415-555-0100` | Corrected valid phone |
| `Rating` | Text | `Hot` | Rating picklist value |
| `AnnualRevenue` | Number (Decimal) | `500000` | Annual revenue (unformatted) |
| `Employees` | Number (Int) | `250` | Employee count |
| `OpportunityName` | Text | `Acme Corp – Initial Deal Q3` | Opportunity name on convert |
| `OpportunityStage` | Text | `Prospecting` | Expected opportunity stage |
| `Amount` | Number (Decimal) | `25000` | Opportunity amount |
| `CloseDateRule` | Text | `LastDayOfQuarter` | Rule to compute Close Date at runtime |

> 15 attributes (template cap). `Active`/`ExpectedResult` are intentionally not added to the entity to stay within the cap; the suite filters by `ScenarioKey` prefix `TC01_` and computes expected values from §17 (Canonical Test Case + Business Rules).

### Optional Data Service entity — `UC01_TestRunLog` (results write-back, replaces a reporting queue)

> Optional. Lets the suite persist per-run outcomes to Data Service instead of a queue, satisfying the "Data Service not queues" directive for results too. Recommended if a queryable run history is wanted alongside Test Manager.

| Field | Type | Description |
|---|---|---|
| `RunId` | Text | Test run / execution identifier |
| `ScenarioKey` | Text | Links back to `UC01_LeadTestData` |
| `TestCaseRef` | Text | `TC-01-01` … `TC-01-05` |
| `Status` | Text | `Passed` / `Failed` / `PartialPass` |
| `FailedStep` | Number (Int) | First failing step number, if any |
| `EvidencePath` | Text | Screenshot / log path |
| `ExecutedAt` | DateTime | Run timestamp (UTC) |

### In-memory Transaction Data (per test, XAML dictionary)

| Key | Type | Source | Description |
|---|---|---|---|
| `dtLeadRow` | `DataRow` / `Dictionary(String,Object)` | `UC01_LeadTestData` record | Current data variation under test |
| `LeadID` | `String` | SF Lead URL (Step 8) | First lead's 18-char ID |
| `LeadID2` | `String` | SF Lead URL (Step 17) | Duplicate lead's ID |
| `AccountID` | `String` | SF Account URL (Step 25) | Converted Account ID |
| `ComputedCloseDate` | `DateTime` | `CloseDateRule` | Last day of current quarter |

#### Status / Category Values

| Variable | Allowed Values |
|---|---|
| `Rating` | `Hot`, `Warm`, `Cold` |
| `LeadStatus` | `Open - Not Contacted`, `Working - Contacted`, `Converted` |
| `OpportunityStage` | `Prospecting`, `Qualification`, … |
| `TestResult` | `Passed`, `Failed`, `PartialPass` |

---

## 6. Value Mappings

### Lead → Opportunity/Account/Contact (cross-object mapping on Convert)

| Source (Lead field) | Target |
|---|---|
| `Company` | Account Name |
| `First Name` | Contact First Name |
| `Last Name` | Contact Last Name |
| `Email` | Contact Email |
| `OpportunityName` | Opportunity Name |
| (default) | Opportunity Stage = `Prospecting` |

### Close Date rule

| Source Value | Target Value |
|---|---|
| `LastDayOfQuarter` | computed: last calendar day of the current quarter at runtime |

---

## 7. Exception Handling

> "Amber" scenarios from the spec — each must be **handled**, not allowed to fail the test.

| ID | Exception Name | Trigger Step | Trigger Condition | Action |
|---|---|---|---|---|
| B1 | Duplicate lead on first save | 7 | Duplicate Rule modal instead of toast | Click 'Save Anyway', continue |
| B2 | Duplicate lead on second save (expected) | 15 | Duplicate Rule warning modal | Assert modal (this is the expected path), then 'Save Anyway' |
| B3 | Merge permission missing | 18 | Merge button absent | Log permission gap, skip to 19, mark TC-01-03 partial pass |
| B4 | Convert unavailable | 21 | Convert button absent | Check Status; if already converted, log; else flag permission |
| B5 | Existing account on convert | 22 | SF suggests existing account | Choose existing account, assert selected |
| B6 | No phone format rule in org | 4 | Record saves with invalid phone | Log config gap; document save-with-invalid-format |
| B7 | Inline edit unavailable | 12 | Pencil icon absent | Use Edit button instead |
| B8 | Amount validation rule blocks save | 30 | Validation error on Amount | Log rule name; document as environment-specific |
| B9 | Required 'Type' on activity | 31 | Save blocked, missing field | Identify field, populate `General`, retry |

**Default handler:** For any unanticipated business exception, capture a screenshot, log to Test Manager with the failing step, and continue/abort per the test-case criticality (TearDown always runs).

---

## 8. Error Handling

| ID | Error Name | Trigger Step | Trigger Condition | Retry Policy | Action |
|---|---|---|---|---|---|
| E1 | Network drop during login | 1 | SystemException on login | 3 retries | Enable WiFi via device activity, reload, retry |
| E2 | Session timeout mid-navigation | 2 | Redirect to login (>2 hr idle) | 1 re-auth | Re-authenticate using Asset credentials, resume |
| E3 | Slow SF response | 3 | Element wait timeout (>15s) | raise wait to 30s | Increase element timeout, retry |
| E4 | Browser crash mid-form | 5 | UiPath loses browser handle | 1 relaunch | Try-Catch, relaunch browser, re-navigate to New Lead |
| E5 | List view shows 0 records | 9 | Filter/sharing mismatch | 1 retry | Switch to 'All Leads', retry |
| E6 | Row not found in list | 10 | Sort/pagination mismatch | 1 retry | Sort by Last Name, retry |
| E7 | Record 404 | 11 | Lead deleted by another run | none | Log, abort TC-01-02, flag dependency break |
| E8 | Network drop on 2nd save | 15 | Connection lost | retry | Reconnect, retry save |
| E9 | WiFi off during conversion | 24 | Page freeze/timeout | retry | Reconnect, retry from Convert button |
| E10 | Screenshot failure | 34 | Browser minimised | 1 retry | Maximise browser, retry capture |
| E11 | Delete blocked by children | 35 | Dependent Opportunity/Contact | ordered retry | Delete Opportunity first, then Account |

**Default handler:** For any unanticipated system error, capture screenshot + page URL, log the exception and step, run TearDown, mark the test Failed in Test Manager.

---

## 9. Application Inventory

| # | Application | Interface | Access Method | Role | Interaction Pattern | Session Management |
|---|---|---|---|---|---|---|
| 1 | Salesforce (Developer Edition) — Sales Cloud | Web | `https://login.salesforce.com` → Lightning (browser UI) | Application under test (SOURCE/TARGET) | READ-WRITE | Per run (browser session) |
| 2 | UiPath Data Service (Data Fabric) | API / Entity store | Project entity reference `UC01_LeadTestData` (`uip df`) | Test-data source (SOURCE) | READ (write to `UC01_TestRunLog` optional) | Per run |
| 3 | UiPath Test Manager | Web / API | Native Test Automation publishing | Result sink (UTILITY) | WRITE | Per run |
| 4 | UiPath Orchestrator — Assets | API | Asset store (credentials) | Credential source (UTILITY) | READ | Per run |

> Salesforce is driven **via UI automation** (browser), not the Integration Service Salesforce connector — per the UI-only scope decision.

---

## 10. Master Project Architecture

### Option B — Single Project

**Decomposition signals matched:** 0 (Test Automation sub-type is always a single project; no queue-connected sub-projects).

§11 describes a single Test Automation project. §12 Queue Architecture is **not applicable** — data is sourced from Data Service, not queues.

---

## 11. Project Structure

### Project Type

| # | Project Name | Sub-type |
|---|---|---|
| 1 | `Salesforce Application testing` (existing) | Test Automation |

Test Automation — test cases validating Salesforce behaviour, Test Manager integration, no queue I/O. Reuses the existing `TestFramework` (SetUp / TearDown / Utils) and `.templates/TestFramework.xaml` execution template already in the project.

### Recommended Structure

```text
Salesforce Application testing/
├── project.json
├── TestFramework/
│   ├── SetUp.xaml            (existing — login, open browser, read Data Service row)
│   ├── TearDown.xaml         (existing — cleanup, delete test records, publish)
│   └── Utils/
│       ├── InitAllAssets.xaml      (existing — load Orchestrator Assets)
│       ├── KillAllProcesses.xaml   (existing)
│       └── TakeScreenshot.xaml     (existing — evidence capture)
├── Tests/
│   ├── TC_01_01_LeadFormValidation.xaml
│   ├── TC_01_02_LeadSaveAndListView.xaml
│   ├── TC_01_03_LeadDedupAndMerge.xaml
│   ├── TC_01_04_LeadConversionMapping.xaml
│   └── TC_01_05_PostConversionIntegrity.xaml
├── Workflows/                (reusable building blocks called by tests)
│   ├── LoginSalesforce.xaml
│   ├── GetTestData.xaml      (query UC01_LeadTestData via Data Service)
│   ├── CreateLead.xaml
│   ├── ConvertLead.xaml
│   └── DeleteSalesforceRecord.xaml
├── Data/
│   └── Assets.json           (existing)
└── .objects/                 (Object Repository — Salesforce screens/elements)
```

### Workflow / Test-Case Inventory

| # | Workflow / Test File | Responsibility | Spec Steps | Inputs | Outputs |
|---|---|---|---|---|---|
| 1 | `TC_01_01_LeadFormValidation.xaml` | Error injection + correction on Lead form | 1–7 | `dtLeadRow` | `LeadID` (post-save) |
| 2 | `TC_01_02_LeadSaveAndListView.xaml` | Lead ID extraction, list-view & detail verification, inline edit, timeline | 8–14 | `dtLeadRow`, `LeadID` | — |
| 3 | `TC_01_03_LeadDedupAndMerge.xaml` | Duplicate detection, force-save, merge, post-merge integrity | 15–20 | `dtLeadRow`, `LeadID` | `LeadID2` |
| 4 | `TC_01_04_LeadConversionMapping.xaml` | Convert lead → Account/Contact/Opportunity, cross-object mapping, double-convert block | 21–30 | `dtLeadRow`, `LeadID` | `AccountID` |
| 5 | `TC_01_05_PostConversionIntegrity.xaml` | Log activity, related-list verification, evidence, teardown, publish | 31–35 | `dtLeadRow`, `AccountID` | `TestResult` |
| 6 | `LoginSalesforce.xaml` | Reusable login with retry (E1/E2) | 1–2 | Asset creds | browser session |
| 7 | `GetTestData.xaml` | Query `UC01_LeadTestData` entity, return record(s) | — | `ScenarioKey` | `dtLeadRow` |
| 8 | `CreateLead.xaml` | Reusable lead creation with field fill | 3–7 | `dtLeadRow` | `LeadID` |
| 9 | `ConvertLead.xaml` | Reusable conversion routine | 21–24 | `LeadID` | record links |
| 10 | `DeleteSalesforceRecord.xaml` | UI delete with child-first ordering (E11) | 35 | record ID/type | success |

### UI Element Groups (Object Repository selector inventory)

> Captured into `.objects/` via `uia-configure-target` / Indicate. Plan capture top-to-bottom.

| # | Application | Screen | Elements (names) | Capture method |
|---|---|---|---|---|
| 1 | Salesforce | Login | Username, Password, Login button | uia-configure-target |
| 2 | Salesforce | Lead — New form | First Name, Last Name, Company, Phone, Email, Lead Source, Rating, Annual Revenue, Employees, Lead Status, Save, error toast, field-error border | uia-configure-target |
| 3 | Salesforce | Lead — Detail | field labels/values, Activity Timeline, inline-edit pencil, Edit, Convert | uia-configure-target |
| 4 | Salesforce | Lead — List View | view selector, table rows, column headers, row checkboxes, Merge | uia-configure-target |
| 5 | Salesforce | Duplicate modal | warning text, View Duplicates, Save Anyway | Indicate (appears after Save) |
| 6 | Salesforce | Convert Lead page | Account section, Contact section, Opportunity section, radios, Convert button, success links | uia-configure-target |
| 7 | Salesforce | Account / Contact / Opportunity — Detail | Name, Stage, Account lookup, Amount, Opportunities related list, Log a Call, record action menu (Delete) | uia-configure-target |
| 8 | Salesforce | Global Search | search box, results count / "no results" | uia-configure-target |

### Workflow Dependencies

```text
TC_01_01 … TC_01_05 (Tests)
├── SetUp.xaml → LoginSalesforce.xaml, GetTestData.xaml
├── TC_01_01 → CreateLead.xaml
├── TC_01_04 → ConvertLead.xaml
└── TearDown.xaml → DeleteSalesforceRecord.xaml, TakeScreenshot.xaml
```

---

## 12. Queue Architecture

**Not applicable.** This is a single Test Automation project and the engagement explicitly uses **UiPath Data Service** for data-driven input (entity `UC01_LeadTestData`) instead of Orchestrator Queues. No queues are defined.

---

## 13. Implementation Mode

**Recommendation:** XAML

**Justification:** All 35 steps in §3 are Salesforce Lightning UI driving — launch/login, navigate, type into fields, click, get text, and verify elements. There is no in-scope HTTP/REST work (the spec's API steps are re-expressed as UI checks), no JSON/CSV parsing, and no typed DTOs. XAML's Try/Catch, Retry Scope, If/Else and For Each over UIA activities cover every retry/branch/exception in §7–§8, and Studio's Object Repository capture is the most productive path for the 8 Salesforce screens in §11. The UiPath **Testing** activities (Verify Element Exists/NOT Exists, Verify Expression, assertions) are first-class in XAML test cases. None of the Coded-C# triggers (data shaping, REST client, custom DTOs, algorithmic logic) are present.

---

## 14. Packages

| Package | Version | Purpose |
|---|---|---|
| `UiPath.System.Activities` | 24.10.4 (project) / Latest | Core activities, Orchestrator Assets, data tables, workflow operators |
| `UiPath.Testing.Activities` | 24.10.1 (project) / Latest | Test cases, assertions (Verify Element Exists/Expression), Test Manager integration |
| `UiPath.UIAutomation.Activities` | 24.10.3 (project) / Latest | Browser/UI automation for Salesforce Lightning, Object Repository |
| `UiPath.DataService.Activities` | Latest | Query/read records from the `UC01_LeadTestData` Data Service entity (and optional write to `UC01_TestRunLog`) |

> The first three are already declared in `project.json`. Add the Data Service activities package to enable data-driven sourcing from the Data Fabric entity.

---

## 15. Credentials & Assets

| Asset Name | Type | Description | Notes |
|---|---|---|---|
| `SF_Login` (or per spec) | Credential | Salesforce username/password for the test org | Loaded via existing `InitAllAssets.xaml`; never logged (`excludedLoggedData` already masks `*password*`) |
| `SF_LoginUrl` | Text | Salesforce login URL | Defaults to `https://login.salesforce.com` |
| `TestManager_*` | Text/Credential | Test Manager publish target (if API-based) | [SME REVIEW] — confirm whether native Test Manager link or token is used |

---

## 16. Deployment Environment

### Robot & Runtime

| Field | Value |
|---|---|
| **Robot type** | Unattended (test execution) — interactive session required for UI automation |
| **Trigger** | Manual / CI / Test Manager-triggered regression run |
| **Orchestrator tenant / folder** | `skillrpa` / `DefaultTenant` (folder: [SME REVIEW]) |
| **UiPath Studio version** | 26.0.195.0 (from `project.json`) |
| **UiPath Robot version** | [SME REVIEW] — align with Studio 26.0 |
| **Orchestrator** | Cloud (`staging.uipath.com`) |
| **Cross-platform / Windows-only** | Windows (`targetFramework: Windows`) |
| **Recommended screen resolution** | 1920×1080 |
| **Source repository** | [SME REVIEW] |
| **Shared libraries referenced** | none |

### Development & Production Hosts

| Environment | Machine Name(s) / VM Pool | Notes |
|---|---|---|
| Development | [SME REVIEW] | UI automation needs an interactive desktop session |
| UAT | [SME REVIEW] | |
| Production (regression) | [SME REVIEW] | |

### Runtime Prerequisites

- Chrome (or Edge) browser + UiPath Browser Extension installed.
- Network access to the Salesforce org and to UiPath Cloud (Orchestrator, Data Service, Test Manager).
- Salesforce Developer Edition org with the validation rules, Duplicate Rule, and Merge/Convert permissions configured for the test user.
- `UC01_LeadTestData` Data Service entity created and populated with at least one active record.
- Interactive desktop session (unattended robot with UI automation) at 1920×1080.

### Scalability & Concurrency

| Field | Value |
|---|---|
| **Scalable (multi-robot)?** | NO (single org under test; parallel runs risk duplicate-record collisions) |
| **Concurrent job limit** | 1 |
| **Peak window** | On-demand / scheduled regression |

---

## 17. Testing Strategy

> This project **is** the test suite. This section is the test design proper: the canonical data set, per-test-case happy-path assertions, the amber exception cases, and the data-driven variation plan.

### Canonical Test Case (data variation `TC01_Valid`)

| Field | Value |
|---|---|
| Lead First Name | `John` |
| Lead Last Name | `Testerton` |
| Company | `Acme Corp` |
| Lead Source | `Web` |
| Email | `john.testerton@acme-test.com` |
| Phone (invalid) | `abc-INVALID` |
| Phone (corrected) | `+1-415-555-0100` |
| Rating | `Hot` |
| Annual Revenue | `500000` |
| Employees | `250` |
| Opportunity Name | `Acme Corp – Initial Deal Q3` |
| Stage | `Prospecting` |
| Close Date | Last day of current quarter (computed) |
| Amount | `25000` |

### Happy-Path Assertions (per test case)

**TC-01-01 — Lead form validation (steps 1–7)**
1. After login, URL contains `/lightning/`.
2. New Lead form shows `Last Name` and `Company` labels.
3. Save with blank Phone → error message contains "Phone"; URL still contains `/new`.
4. After correction, Phone attribute = `+1-415-555-0100`; no `.slds-has-error` element.
5. Final Save → success toast "Lead was saved"; URL contains `/Lead/` (or Save-Anyway branch on duplicate).

**TC-01-02 — Save & list-view verification (steps 8–14)**
1. `LeadID` matches `^[A-Za-z0-9]{18}$` (length 18).
2. List view renders ≥1 row; 'Testerton' row shows Company=`Acme Corp`, Source=`Web`.
3. Detail page fields (Phone, Email, Rating=`Hot`, Revenue, Employees) match test data.
4. Inline edit Rating → `Warm` then back to `Hot`, each asserted.
5. Activity Timeline visible with ≥1 entry.

**TC-01-03 — Dedup & merge (steps 15–20)**
1. 2nd lead, same email → Duplicate Rule modal present, contains the email.
2. 'View Duplicates' shows the existing 'Testerton' row.
3. 'Save Anyway' → `LeadID2 != LeadID1`.
4. After merge → list view filtered by email shows exactly **1** row (UI equivalent of SOQL count=1).
5. Merged lead retains master values (Phone, Email, Rating=`Hot`).

**TC-01-04 — Conversion & cross-object mapping (steps 21–30)**
1. Convert page shows Account/Contact/Opportunity sections.
2. New Account = `Acme Corp`; Contact pre-filled `John` / `Testerton`.
3. Convert success page shows Account, Contact, Opportunity links.
4. Account=`Acme Corp` (store `AccountID`); Contact Account lookup=`Acme Corp`; Opportunity Stage=`Prospecting`, Account=`Acme Corp`.
5. Original lead Status=`Converted`, Edit disabled/absent; Convert button absent on re-attempt.
6. Opportunity Amount saved = `$25,000`.

**TC-01-05 — Post-conversion integrity & audit (steps 31–35)**
1. 'Discovery call' activity (Completed, 30 min) appears in the Opportunity timeline.
2. Opportunity listed under Account → Opportunities related list.
3. Cross-validation of Stage + Account satisfied via UI (steps 27 + 32) — no API.
4. Screenshot `TC01_Opportunity_[timestamp].png` exists at output path.
5. Account deleted (Opportunity first if blocked); global search for the Account returns no results (UI equivalent of SOQL count=0); result published to Test Manager.

### Exception Test Cases (amber — must be handled)

| ID | Test Setup | Trigger | Expected Outcome |
|---|---|---|---|
| B1 | Existing lead with same email present | Save first lead | Duplicate modal → Save Anyway → lead saved |
| B2 | First lead saved | Create 2nd lead, same email | Duplicate warning modal asserted (expected path) |
| B3 | Test user without Merge Leads perm | Reach merge step | Log gap, skip to step 19, TC-01-03 = PartialPass |
| B5 | Account 'Acme Corp' already exists | Convert | Choose existing account, assert selected |
| B6 | Org without phone-format rule | Save invalid phone | Save succeeds; config gap logged |
| B7 | Page layout without inline edit | Inline edit Rating | Falls back to Edit button |
| B8 | Amount approval validation rule active | Save Amount | Rule name logged; documented env-specific |
| B9 | Activity 'Type' field required | Log a Call | Field populated `General`, retried |

### System Error Scenarios

| ID | Testable in Dev? | How to Simulate | Expected Outcome |
|---|---|---|---|
| E1 | Yes | Disable WiFi during login | Retry ×3, re-enable, login succeeds |
| E2 | Partial | Idle session / force logout | Re-auth from Asset, resume |
| E3 | Yes | Throttle / slow page | Element wait raised to 30s, step passes |
| E4 | Yes | Kill browser process mid-form | Try-Catch relaunch, re-navigate |
| E5 | Yes | Apply restrictive list filter | Switch to 'All Leads', retry |
| E7 | Yes | Delete lead between steps | Abort TC-01-02, flag dependency |
| E9 | Yes | Disable WiFi during convert | Reconnect, retry from Convert |
| E10 | Yes | Minimise browser before capture | Maximise, retry screenshot |
| E11 | Yes | Account with child Opportunity | Delete Opportunity first, then Account |

### Data-Driven Variation Plan (Data Service)

The suite iterates active records in `UC01_LeadTestData` (queried in `SetUp` via `GetTestData.xaml`). Recommended seed variations:

| ScenarioKey | Purpose |
|---|---|
| `TC01_Valid` | Canonical happy path (table above) |
| `TC01_DupEmail` | Drives the duplicate/merge path (same email as `TC01_Valid`) |
| `TC01_AltCompany` | Different Company/Opportunity name to confirm mapping is data-driven, not hard-coded |

> Each test case binds to the entity record by `ScenarioKey`; expected values are derived from §17 + §4 (not stored per-row beyond the input fields, keeping the entity within the 15-attribute cap).

---

## 18. Next Steps

This Test Design Document captures the architecture and test design. The implementation backlog is tracked in `uc01-lead-to-opportunity-tasks.md`. Build order:

1. Create + seed the `UC01_LeadTestData` Data Service entity.
2. Capture the Salesforce Object Repository screens.
3. Author the reusable workflows (login, test data, create/convert lead, delete record).
4. Author the 5 test cases (TC-01-01 … TC-01-05) with verification activities.
5. Run the full suite (data-driven across the entity variations).
6. Register the cases/sets in Test Manager and configure result publishing.
7. Package the project as a deployable `.uipx`.

### Terminal artefact — a packed `.uipx` solution

The terminal artefact of this build is a packed `.uipx`, produced with the `uip solution` CLI:

```bash
uip solution init "Salesforce Application testing Solution"
uip solution project add "Salesforce Application testing"
uip solution resources refresh
uip solution pack <SOLUTION_DIR> <OUTPUT_DIR>
```

---

**End of Test Design Document.**
