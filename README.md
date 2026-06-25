# Salesforce QA Automation — UC-01

UiPath **Test Automation** project that validates the Salesforce Sales Cloud
**Lead-to-Opportunity** lifecycle (UC-01) through the Salesforce Lightning UI.

| | |
|---|---|
| **Author** | Leela Singareddy |
| **Platform under test** | Salesforce Developer Edition (Lightning) |
| **Automation tool** | UiPath Studio + Test Manager |
| **Project type** | Test Automation (`outputType: Tests`) |
| **Runtime** | UiPath Automation Cloud (Orchestrator) |

---

## 1. Overview

This repository automates the UC-01 test scenarios for the Salesforce lead
lifecycle: lead creation and validation, deduplication and merge, conversion to
Account / Contact / Opportunity, and post-conversion integrity checks. Automation
is **UI-based** and **data-driven** (test data sourced from a UiPath Data Service
entity). Full test design is in
[`UC01-Lead-to-Opportunity-Test-Design.md`](UC01-Lead-to-Opportunity-Test-Design.md).

---

## 2. Dependencies

| Package | Version | Purpose |
|---|---|---|
| `UiPath.System.Activities` | 26.6.0 | Core, Orchestrator assets/credentials |
| `UiPath.Testing.Activities` | 25.10.2 | Test cases and verification activities |
| `UiPath.UIAutomation.Activities` | 26.10.0 | Salesforce UI automation, Object Repository |

---

## 3. Project structure

```
Salesforce Application testing/
├── TestFramework/
│   ├── SetUp.xaml                 # Runs before each test: loads assets, logs in
│   ├── TearDown.xaml              # Runs after each test: cleanup
│   ├── SalesForceUtils/
│   │   └── LoginToSalesforce.xaml # Reusable Salesforce login (see §5)
│   └── Utils/                     # InitAllAssets, KillAllProcesses, TakeScreenshot
├── Data/
│   └── Assets.json                # Config: fetched assets + literal settings (see §4)
├── .objects/                      # Object Repository (Salesforce screens/elements)
├── .templates/
│   └── TestFramework.xaml         # Execution template wrapping each test case
└── project.json
```

---

## 4. Configuration

All asset names, the Orchestrator folder, and the base URL live in
**`Data/Assets.json`** — nothing is hardcoded in the workflow activities. This
mirrors the REFramework Config pattern: `InitAllAssets` (run in `SetUp`) reads the
file once and builds a **Config dictionary** that the workflows consume by key.

Each entry is either a **fetched asset** (`Asset` + folder → the Orchestrator
value is fetched into the dictionary) or a **literal setting** (`Value` → stored
as-is):

```json
[
  { "Name": "SalesForceBaseUrl",             "Asset": "SalesForceBaseUrl", "OrchestratorAssetFolder": "SFDC_Testing" },
  { "Name": "SalesForceCredentialAssetName", "Value": "SalesForceCredentials" },
  { "Name": "SalesForceAssetFolder",         "Value": "SFDC_Testing" }
]
```

Required Orchestrator assets (folder **`SFDC_Testing`**):

| Asset | Type | Contents |
|---|---|---|
| `SalesForceCredentials` | Credential | Salesforce username + password |
| `SalesForceBaseUrl` | Text | Salesforce login URL |

To target a different org or folder, edit `Data/Assets.json` and the Orchestrator
assets — no workflow changes required. The Salesforce **password is never stored
in the dictionary**: only the credential asset *name* is config; the value is
fetched in the login workflow via Get Credential.

---

## 5. Login workflow — `TestFramework/SalesForceUtils/LoginToSalesforce.xaml`

Reusable Salesforce sign-in, invoked from `SetUp` so it runs with the execution
template before every test case.

**Flow**

1. Reads the **Config dictionary** (`in_Config`, built by `InitAllAssets` in
   `SetUp`) — base URL value, credential asset name, and folder — all by key.
2. **Get Credential** (username + secure password) using the credential asset
   name + folder from Config.
3. Open the browser at the base URL, type the username, type the **secure**
   password, click **Log In**.
4. **Detect the outcome with a Parallel race** — the Home **Profile Icon**
   (success) is raced against the **Login Error** banner (failure). Whichever
   appears first ends the wait, so the workflow never blocks on a full timeout.
5. **Verify Expression** asserts login success (`ContinueOnFailure = False`), so a
   failed login both records the assertion and stops the test.

**Outputs:** `out_LoginSuccessful` (Boolean), `out_LoginMessage` (String).

**Design notes**

- The password is a `SecureString` retrieved and consumed in the same scope —
  never converted to text or passed as an argument (security analyzer rules
  ST-SEC-007/008/009).
- All UI elements resolve from the shared **Object Repository** (app
  *SalesForce Applciation* → screens *Login* / *Home* → elements Username,
  Password, Log In, Login Error, Profile Icon).

---

## 6. How to run

> UI automation needs an interactive desktop session with Chrome + the UiPath
> browser extension, and an authenticated Orchestrator connection (`uip login`).

**Validate / build**

```bash
uip rpa validate --file-path "TestFramework/SalesForceUtils/LoginToSalesforce.xaml" --project-dir .
uip rpa build .
```

**Run the login workflow (debug, recommended for UI automation)**

```bash
uip rpa debug start --file-path "TestFramework/SalesForceUtils/LoginToSalesforce.xaml" --project-dir .
```

Or open the project in UiPath Studio and run / debug from the Test Explorer.

---

## 7. Status

| Area | Status |
|---|---|
| Object Repository (login screens) | Captured |
| Login workflow + SetUp integration | Complete |
| Config-driven assets | Complete |
| UC-01 test cases (TC-01-01 … 05) | Planned — see test design doc |
| Data Service test data entity | Planned |
| Test Manager registration & publishing | Planned |

---

## 8. Maintenance

This README is a living document — update it as test cases, configuration, and
Object Repository elements are added.
