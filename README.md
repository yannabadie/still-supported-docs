# Still Supported 2.2 — Epistemic Decision-Support, Redline Review & Project Drift Radar in Jira

**90-second live judge walkthrough on ANY fresh Jira project (zero hardcoded path — no Confluence or Rovo required):**
0. **Open the panel (`~5 s`)**: On any Jira work item, click the **Apps** icon (**`View app actions`**) under the issue summary and select **Still Supported** *(or open **Apps → Release Readiness & Drift Radar** in the Jira project sidebar to pick a recent work item in 1 click)*.
1. **Seed (`~20 s`)**: Assign the issue to yourself, set its status to **Done**, and click **Seed 1-Click Live Linked Demo (8D + Linked Lab Issue)** to create and link a real upstream Jira lab ticket (`[LAB-SC20]`, baseline `24 cartons`, `72 hours`, `-20 °C`, `releaseGate: CLEAR`).
2. **Free-edit in Jira (`~35 s`)**: Click **`Open linked lab · <KEY> ↗`** right inside the green confirmation banner (or Tab 1) to open `[LAB-SC20]` in a new tab, **edit its Description freely**—change `24 cartons` anywhere in the text, append `"Revised: only 15 cartons passed."`, replace `24 cartons` with `"a subset of cartons"`, or test `%`, signed `°C`, or `1,000 units`—and click **Save**.
3. **Inspect & Sign (`~30 s`)**: Return to your `Done` issue (click **Refresh** if the tab stayed open, or **Sync linked Jira evidence** for instant pull) to watch `avi:jira:updated:issue` append `SCAN-RUN@2` (`Actor: [jira-trigger]`), compute your exact drift, render the **Word-Level LCS Redline Diff**, flip `D6` & `D8` to `TO REVIEW` (`releaseGate: BLOCKED` in both the issue cockpit and **Project Drift Radar** while Jira stays `Done`), sign explicit human dispositions, and export the **SHA-256 Audit Evidence Pack**. Jump to the [Evaluation Guide](#evaluation-guide).

---

## Why Still Supported Exists (Specialized Regulated Industries)

In regulated engineering and quality workflows—**Medical Devices (ISO 13485 CAPA)**, **Automotive & Aerospace (IATF 16949 / AS9100 8D)**, **Pharma Cold-Chain**, and **SOC 2 Change Governance**—a Jira work item is often closed (`Done`) on the strength of laboratory or field evidence `@1`. Weeks later, an amended laboratory report `@2` narrows the verified scope (for example, cold-storage telemetry confirms only `12` of `24` cartons underwent `-20 °C` conditioning).

Teams face a dangerous blind spot:
- **Jira status still reads `Done`**, masking that the evidence cited by `D6 Effectiveness`, `D8 Closure`, and historical customer acceptance has shifted underneath them.
- **Auto-reopening tickets or letting AI rewrite decisions breaks audit compliance**: regulated standards require preserving historical sign-offs verbatim, distinguishing editorial typo fixes (`0` numeric drift) from quantitative scope contractions (`-50%`), and requiring an attributed human reviewer to sign a new disposition on `@current`.

**Still Supported 2.2** solves this natively on Atlassian Forge.

---

## What's New in Still Supported 2.2 (Minor Upgrade on Forge Production [3.x] — Zero New Scopes)

- **Works on ANY Jira Work Item + 1-Click Cold-Install Navigation**: No `still-supported-demo` label lock. Seeding a linked demo provides a direct **`Open linked lab · <KEY> ↗`** CTA button (`router.open`) in both the confirmation banner and Tab 1, nudges Jira via `view.refresh()`, and exposes **`Decision Support` (`Support Status`)** in the right-hand issue context panel.
- **Project-Level `Release Readiness & Drift Radar` (`jira:projectPage`)**:
  - Accessible from the Jira project sidebar (**Apps → Release Readiness & Drift Radar**) using existing `read:jira-work` + `storage:app` scopes (`0` new scopes, `0` KVS writes on scan).
  - Evaluates **`Tracked cases visible to you`** (bounded scan of up to `50` recent JQL work items + `25` indexed cases) through the exact same SHA-256 epistemic engine as the issue panel, reporting **`NOT ASSESSED`** when empty or partial (never green by default), **`RELEASE GATE: BLOCKED`** whenever any tracked case requires review or has withdrawn support, and 1-click work-item navigation.
- **Atlassian Design System (`ADS`) Light Custom UI Cockpit (`viewportSize: large` + `jira:issueContext` `Support Status` glance)**:
  - **Top Status Bar**: Live Jira status, `DECISIONS TO REVIEW` vs `ALL DECISIONS SUPPORTED`, `CUSTOMER CITES @1`, active stock holds (`HOLD H20`), case revision `#n`, and 1-click Rovo Inspector launch.
  - **Tab 1 — Interactive 3-Column Vector SVG Support Graph**: Maps `Evidence Records & Linked Jira Issues` → `Signed Supplier Decisions` → `Customer History, Holds & Audit Pack` with solid green edges when `@cited === @current` and animated dashed crimson edges when upstream evidence advances or `D6 → D8` prerequisites break.
  - **Tab 2 — Word-Level LCS Redline Diff, Redline-Span Drift Detector & Teamwork Graph Sources**: Unified and side-by-side redline (`#FFD5D2` removals / `#BAF3DB` additions), deterministic **Quantitative Drift Detector** covering multi-occurrence edits, partitive subsets (`15 of 24 cartons`), appended contradictory clauses, removed/vague quantities (`quantity removed`), signed temperatures (`-20 °C → +5 °C (+25 °C)`), percentage points (`98% → 85% (-13 pp)`), thousands separators (`1,000` / `1 000 units`), and live **Jira + Atlassian Teamwork Graph (`requestTeamworkGraph`)** source binding.
  - **Tab 3 — Examine & Sign (Strict Separation of Duties & Zero Auto-Reaffirm)**: Explicit human reviewer role assignment, `D6` / `D8` disposition signing (`Reaffirm on @current` / `Withdraw support` / `Reopen closure review`), mandatory engineering rationale, revision-race lock protection, cryptographic citation sealing, and an empty (`""`) default requiring an explicit human choice whenever evidence text changes with `0` numeric shifts.
  - **Tab 4 — Handover, SHA-256 Audit Pack & GDPR Controls**: Automatic `STALE` handover detection, 1-click **ISO 13485 / IATF 16949 / SOC 2 Audit Evidence Pack** (`.json`, `.md`, printable `.html`) with canonical SHA-256 verification, plus self-service account redaction (`[erased]`) and tombstone case erasure (`CASE_ERASED`).
- **Automated Upstream Jira Watcher (`avi:jira:updated:issue`, `avi:jira:commented:issue`)**: Editing a linked upstream Jira issue in the **same Jira project** or carrying the `still-supported-upstream-lab` label automatically records `@v+1` in downstream cases via conditional KVS transactions (`asApp()`)—flagging dependent decisions `TO REVIEW` and handovers `STALE` without touching Jira status *(cross-project linked issues without that label synchronize on explicit custodian click via **Sync linked Jira evidence** under `asUser()` to preserve project isolation)*.
- **Read-Only Rovo Agent (`Still Supported Inspector`) & Forge Remote MCP (`still-supported-mcp`)**:
  - Exposes 3 strictly read-only (`GET`) tools shared between **Rovo Chat** and **Atlassian MCP** (`Claude Code`, `Cursor`, `Rovo Studio`): `inspect-decision-support`, `diff-evidence-versions`, and `discover-teamwork-context`.
  - Open-source Agent Skill included at [`skills/still-supported-mcp/SKILL.md`](skills/still-supported-mcp/SKILL.md).

---

## Evaluation guide

[Install Still Supported in Jira](https://developer.atlassian.com/console/install/a02e8917-1f2e-4737-a4d5-5a858b729799?signature=AYABeALhwI1nlL2IRWKPvZfDO2EAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBIXV1VYLU%2BVwT%2Fxgx0HgBzgAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDCBCcnGrjaBQsu84pQIBEIA70mCIO4Apy3z5CJEsbBdfx5bNzR25K0vTTtGafPUGsTfhGdZt740QBvZy8M5Iv6mPTsjuQgB2Zm2crKoAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgHFfNY2OEaYAMf7BAziA1VhAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMm8Dvs7XO0%2FPpP55%2FAgEQgDuaW2r5Ty6I4sp3%2Fxkzd9Zz5VEEndaoQXxrbjun9TA7dYrpSwHQop9yCUINC5W9PKnq643jGN3IdGt9ygAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEAd%2BFUlInKFZH2wW97XVDZ5YAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAxyul518gRhyZD%2BWR4CARCAO0RVEvAjss98DkLzvfIWcYMXyOnHkOYFms4vJXx8hmrn3YdE9VPkih%2B0UAoJ%2BOWJXvXtdX35V%2BRaxdm%2FAgAAAAAMAAAQAAAAAAAAAAAAAAAAAJrcMXqWhXKVIObgop%2F8ldL%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADKfHUuvoTSzds21CXR6mkN%2FJkGgV7TENsUqNW58kJWpDxvrRBzVcowvgOJydD7mtjRU6%2BjgNiNx2eNi0nCE%2B1V583k%3D&product=jira)

*(Installs Forge Production deployment `[3.x]` — app release `v2.2` on **Jira** with zero additional OAuth scopes. Cold-install verified on fresh Jira-only sites with **no Confluence linked** and **no Rovo required**.)*

### Live Judge Evaluation (`< 90 seconds` — Free Jira Edit, Zero Hardcoded Path)

0. **Step 0 (`~5 s`) — Activate the Still Supported panel on any Jira issue**
   - Open any Jira work item on your site and click the **Apps** icon (**`View app actions`**) directly under the issue summary → select **Still Supported** *(in the right-hand sidebar, **Decision Support → Support Status** also provides a compact glance card)*.
   - *(Tip: From your Jira project sidebar, you can also open **Apps → Release Readiness & Drift Radar** to see tracked cases or jump to any recent work item in 1 click.)*
1. **Step 1 (`~20 s`) — Seed a live linked case on any `Done` Jira issue**
   - On a fresh `To Do` or unassigned ticket, Still Supported displays a 2-step checklist: assign the ticket to yourself, set its status to **Done**, and click **Refresh** in the panel header.
   - Click **Seed 1-Click Live Linked Demo (8D + Linked Lab Issue)**. Still Supported creates and links a real upstream Jira issue `[LAB-SC20]` in the same project (`SCAN-RUN@1`: `24 cartons` `C01–C24`, `72 hours` at `-20 °C`; `ALL DECISIONS SUPPORTED`, `releaseGate: CLEAR`). *(Prefer zero extra tickets? Click **Initialize Local 8D Case**.)*
2. **Step 2 (`~35 s`) — Open `[LAB-SC20]` in 1 click and edit its Description freely**
   - Click **`Open linked lab · <KEY> ↗`** in the green confirmation banner or in Tab 1 *(opens `[LAB-SC20]` in a new browser tab immediately; Jira's native **Linked work items** section refreshes on page reload)*.
   - Edit `[LAB-SC20]`'s **Description** freely—for example, change any `24 cartons` occurrence to **`15 cartons`** (`-37.5%`), append a new line **`"Revised: only 15 cartons passed."`**, replace `all 24 cartons` with **`"a subset of cartons"`** (`quantity removed`), shift `-20 °C` to **`+5 °C`** (`+25 °C`), or test percentages (`98% → 85%`, `-13 pp`) or thousands (`1,000 → 800 units`, `-20%`)—and click **Save** in Jira.
   - *(Optional shortcut: if you prefer a 1-click preset instead of manual editing, click **Simulate upstream lab amendment (`24 → 12 cartons`)** in Tab 1.)*
3. **Step 3 (`~30 s`) — Inspect live `avi:jira:updated:issue` drift, Redline Diff, Human Sign-Off, Project Radar & Audit Pack**
   - Return to your `Done` case issue *(if that browser tab stayed open, wait ~1–3 s for the background `avi:jira:updated:issue` event and click **Refresh** in the Still Supported top bar, or click **Sync linked Jira evidence** in Tab 1 for instant pull)*:
     - **Tab 1 (`Support Graph`)**: `SCAN-RUN@2` (`Actor: [jira-trigger]`) computes your exact drift, flags `D6-effectiveness` & `D8` `TO REVIEW` (`releaseGate: BLOCKED`), and preserves `CUSTOMER CITES @1` while Jira status remains **Done**.
     - **Tab 2 (`Evidence & Redline Diff`)**: Inspect the word-level LCS redline of your exact edit, SHA-256 digests, and live Jira / Teamwork Graph links *(or bind any custom Jira ticket via **Bind & Sync into `SCAN-RUN`** across 19 engineering/quality units including `%` and signed `°C`, thousands separators, and serial spans like `N01–N60`)*.
     - **Tab 3 (`Examine & Sign`) & Tab 4 (`Audit Pack & Privacy`)**: Click **Assume Supplier Reviewer Role**, record explicit human dispositions (`Withdraw support` / `Reopen closure review`—never auto-reaffirmed when text changes), export the canonical **SHA-256 Audit Evidence Pack** (`.json`, `.md`, `.html`), or open **Apps → Release Readiness & Drift Radar** in the project sidebar to inspect **`Tracked cases visible to you`** (bounded scan of up to `50` recent JQL work items + `25` indexed cases).

Additional documentation in this repository:
- [Rehearsal & Synthetic Counterexamples (`CQ-18`, `CQ-19`, `CQ-20`)](REHEARSAL.md)
- [Atlassian MCP Skill (`skills/still-supported-mcp/SKILL.md`)](skills/still-supported-mcp/SKILL.md)
- [Post-Hackathon Atlassian Marketplace Listing Specification (`MARKETPLACE-LISTING.md`)](MARKETPLACE-LISTING.md)

---

## Privacy Notice

Effective 22 November 2026. Developer: Yann Abadie, independent personal Codegeist project. Contact: yann.abadie@gmail.com.

- **100% Runs on Atlassian (Zero External Egress)**: `permissions.external` is completely absent from `manifest.yml`. No external AI API, external database, CDN asset, telemetry, or analytics service is ever contacted.
- **Minimal Scopes & Explicit User Control**:
  - `read:jira-work` & `read:graph:issue:jira`, `read:graph:page:confluence`, `read:graph:goal:atlassian`: user-scoped reads of the current Jira issue, linked Jira evidence issues, and Teamwork Graph context.
  - `write:jira-work`: GET-only Rovo/MCP actions perform **0 AI writes**; `write:jira-work` is restricted **exclusively** to synthetic `still-supported-upstream-lab` demo tickets when an operator explicitly clicks *Seed 1-Click Live Linked Demo* or *Simulate upstream lab amendment* (enforced by server-side label verification before any `PUT`). Real Jira issues and statuses are never modified.
  - `storage:app`: stores versioned cases, SHA-256 digests, dispositions, and the GDPR account-reference register in Forge Custom Entity Store (`case-state`), isolated per tenant installation.
  - `read:chat:rovo`: powers the read-only `Still Supported Inspector` Rovo Agent.
- **Account Minimization & Self-Service GDPR Erasure**: Only opaque Atlassian account IDs are stored in structured attribution slots—never names, email addresses, or avatars. Automated trigger syncs use a non-personal marker (`[jira-trigger]`). Any user can redact their own account ID (`[erased]`) and the assigned custodian can permanently erase an entire case (`CASE_ERASED` tombstone) directly from Tab 4. Uninstallation follows [Atlassian's Forge hosted-storage lifecycle](https://developer.atlassian.com/platform/forge/storage-reference/hosted-storage-data-lifecycle/).

---

## Evaluation Terms

Effective 22 November 2026.

You may install and use Still Supported free of charge for evaluation and Codegeist judging with synthetic/non-confidential data. Still Supported is an epistemic decision-support and audit-trail visibility tool; it is not an automated certification engine, medical device, or substitute for qualified human engineering and quality sign-off. No warranty or SLA is implied.

Support & privacy inquiries: yann.abadie@gmail.com.
