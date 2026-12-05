# Still Supported 2.2 — Epistemic Decision-Support, Redline Review & Project Drift Radar in Jira

**90-second live judge walkthrough on ANY fresh Jira project (zero hardcoded path — no Confluence or Rovo activation required):**
> **Before you start.** The core flow (steps 0–3) needs no Confluence and no Rovo activation. Atlassian MCP tools are off after install: a site or org admin enables them in Atlassian Administration (see [Atlassian MCP setup](#atlassian-mcp-setup)).
0. **Open the panel**: On any Jira work item, click the **Apps** icon (**`View app actions`**) under the issue summary and select **Still Supported** *(or open the **Release Readiness & Drift Radar** tab in your Jira project's navigation to jump to a tracked case in 1 click)*.
1. **Seed (`~20 s`)**: Assign the issue to yourself, set its status to **Done**, click **Refresh**, and click **Seed 1-Click Live Linked Demo (8D + Linked Lab Issue)** once to create and link a real upstream Jira lab ticket (title starts with `[LAB-SC20]`; the button shows its key), with a baseline of `24 cartons`. The panel shows **ALL DECISIONS SUPPORTED** (API field `releaseGate: CLEAR`).
2. **Free-edit in Jira (`~35 s`)**: Click **`Open linked lab · <KEY> ↗`** right inside the green confirmation banner (or Tab 1) to open `[LAB-SC20]` in a new tab, **edit its Description freely**—change `24 cartons` anywhere in the text, append `"Revised: only 15 cartons passed."`, replace `24 cartons` with `"a subset of cartons"`, or test `%`, signed `°C`, or `1,000 units`—and click **Save**.
3. **Inspect & Sign (`~30 s`)**: Return to your `Done` issue (click **Refresh** if the tab stayed open, or **Sync linked Jira evidence** for instant pull) to watch `avi:jira:updated:issue` append `SCAN-RUN@2` (`Actor: [jira-trigger]`), compute your exact drift, render the **Word-Level LCS Redline Diff**, flip `D6` & `D8` to `TO REVIEW` (`releaseGate: BLOCKED` in both the issue cockpit and **Project Drift Radar** while Jira stays `Done`), sign explicit human dispositions, and export the **SHA-256 Audit Evidence Pack**. Jump to the [Evaluation Guide](#evaluation-guide).

---

## Why Still Supported Exists (Specialized Regulated Industries)

In regulated quality work (CAPA in medical-device teams under ISO 13485:2016, and 8D problem solving, required in automotive OEM customer-specific requirements under IATF 16949), a Jira work item is often closed (`Done`) on the strength of laboratory or field evidence `@1`. Weeks later, an amended laboratory report `@2` narrows the verified scope (for example, only `15` of `24` cartons passed `-20 °C` conditioning).

Teams face a dangerous blind spot:
- **Jira status still reads `Done`**, masking that the evidence cited by `D6 Effectiveness`, `D8 Closure`, and historical customer acceptance has shifted underneath them.
- **Auto-reopening tickets or letting AI rewrite decisions breaks audit compliance**: regulated standards require preserving historical sign-offs verbatim, distinguishing editorial typo fixes (`0` numeric drift) from quantitative scope contractions (`-37.5%`), and requiring an attributed human reviewer to sign a new disposition on `@current`.

**Still Supported 2.2** solves this natively on Atlassian Forge.

---

## What's New in Still Supported 2.2 (Minor Upgrade on Forge Production [3.x] — Zero New Scopes)

- **Works on ANY Jira Work Item + 1-Click Cold-Install Navigation**: No `still-supported-demo` label lock. Seeding a linked demo provides a direct **`Open linked lab · <KEY> ↗`** CTA button (`router.open`) in both the confirmation banner and Tab 1, nudges Jira via `view.refresh()`, and exposes **`Decision Support` (`Support Status`)** in the right-hand issue context panel.
- **Project-Level `Release Readiness & Drift Radar` (`jira:projectPage`)**:
  - Opens as a tab in your Jira project's navigation (**Release Readiness & Drift Radar**).
  - Evaluates **`Tracked cases visible to you`** (bounded scan of up to `50` recent JQL work items + `25` indexed cases) through the exact same SHA-256 epistemic engine as the issue panel, reporting **`NOT ASSESSED`** when empty or partial (never green by default), **`RELEASE GATE: BLOCKED`** whenever any tracked case requires review or has withdrawn support, and 1-click work-item navigation.
- **Atlassian Design System (`ADS`) Light Custom UI Cockpit (`viewportSize: large` + `jira:issueContext` `Support Status` glance)**:
  - **Top Status Bar**: Live Jira status, `DECISIONS TO REVIEW` vs `ALL DECISIONS SUPPORTED`, `CUSTOMER CITES @1`, active stock holds (`HOLD H20`), and case revision `#n`.
  - **Tab 1 — Interactive 3-Column Vector SVG Support Graph**: Maps `Evidence Records & Linked Jira Issues` → `Signed Supplier Decisions` → `Customer History, Holds & Audit Pack` with solid green edges when `@cited === @current` and animated dashed crimson edges when upstream evidence advances or `D6 → D8` prerequisites break.
  - **Tab 2 — Evidence & Redline Diff**: Unified and side-by-side word-level redline, with the numeric drift of the edit (such as `24 cartons -> 15 cartons (-37.5%)`). Tab 1 shows the deterministic **Quantitative Drift Detector**, which covers multi-occurrence edits, partitive subsets (`15 of 24 cartons`), appended contradictory clauses, removed or vague quantities (`quantity removed`), signed temperatures (`-20 °C → +5 °C (+25 °C)`), percentage points (`98% → 85% (-13 pp)`) and thousands separators (`1,000` / `1 000 units`). Linked context comes from Jira issue links; a Teamwork Graph lookup is attempted and, when it returns nothing usable, the app answers from Jira links (status `fallback-jira-rest`, which is what our fresh Jira-only test site returned).
  - **Tab 3 — Examine & Sign (explicit, attributed sign-off; never auto-reaffirmed)**: The reviewer clicks **Assume Supplier Reviewer Role**, then signs `D6` (`Reaffirm / Maintain within scope on @current` or `Withdraw support (scope no longer established)`) and `D8` (`Maintain supplier closure on @current` or `Reopen closure review (prerequisite or scope broken)`) with a mandatory written justification. Drift is measured from the first evidence version (`@1`): after a numeric contraction from `@1` (such as `24 → 15 cartons`), the conservative dispositions are preselected — including on later text edits after a reaffirmation; when no number differs from `@1`, the choice starts empty. `Withdraw support` and `Reopen closure review` keep `releaseGate` at `BLOCKED`; maintaining both decisions on `@current` returns it to `CLEAR`. Sign-offs are protected against revision races. *For evaluation, one account can take the reviewer role, so a single judge can complete the flow. Known cosmetic quirk in 3.1.0: after signing, the disposition banner can stay visible and the dropdowns can return to `Withdraw support` / `Reopen closure review`; the panel header shows the recorded result.*
  - **Tab 4 — Handover, Audit Pack & Data Privacy**: Handover draft generation, a 1-click audit evidence pack (`.json`, `.md`, printable `.html`) with canonical SHA-256 verification that references the standards it is meant to support (ISO 13485, IATF 16949, SOC 2; not a certified mapping), plus evaluation-data controls: self-service account redaction (`[erased]`) and case erasure (`CASE_ERASED`).
- **Automated Upstream Jira Watcher (`avi:jira:updated:issue`, `avi:jira:commented:issue`)**: Editing a linked upstream Jira issue in the **same Jira project** or carrying the `still-supported-upstream-lab` label automatically records `@v+1` in downstream cases via conditional KVS transactions (`asApp()`)—flagging dependent decisions `TO REVIEW` and handovers `STALE` without touching Jira status *(cross-project linked issues without that label synchronize on explicit custodian click via **Sync linked Jira evidence** under `asUser()` to preserve project isolation)*.
- **Read-Only Atlassian MCP Tools (`still-supported-mcp`)**:
  - Exposes 3 read-only tools through **Atlassian MCP** once a site admin enables tool exposure (any MCP client with OAuth 2.1 and dynamic client registration): `inspect-decision-support`, `diff-evidence-versions`, and `discover-teamwork-context`.
  - Open-source Agent Skill included at [`skills/still-supported-mcp/SKILL.md`](skills/still-supported-mcp/SKILL.md).

---

## Evaluation guide

[Install Still Supported in Jira](https://developer.atlassian.com/console/install/a02e8917-1f2e-4737-a4d5-5a858b729799?signature=AYABeALhwI1nlL2IRWKPvZfDO2EAAAADAAdhd3Mta21zAEthcm46YXdzOmttczp1cy13ZXN0LTI6NzA5NTg3ODM1MjQzOmtleS83MDVlZDY3MC1mNTdjLTQxYjUtOWY5Yi1lM2YyZGNjMTQ2ZTcAuAECAQB4CxqLTo9l4lqXuFjNim1xJM%2Bp%2F3TVP9xHS2BrU5DRRucBIXV1VYLU%2BVwT%2Fxgx0HgBzgAAAH4wfAYJKoZIhvcNAQcGoG8wbQIBADBoBgkqhkiG9w0BBwEwHgYJYIZIAWUDBAEuMBEEDCBCcnGrjaBQsu84pQIBEIA70mCIO4Apy3z5CJEsbBdfx5bNzR25K0vTTtGafPUGsTfhGdZt740QBvZy8M5Iv6mPTsjuQgB2Zm2crKoAB2F3cy1rbXMAS2Fybjphd3M6a21zOmV1LXdlc3QtMTo3MDk1ODc4MzUyNDM6a2V5LzQ2MzBjZTZiLTAwYzMtNGRlMi04NzdiLTYyN2UyMDYwZTVjYwC4AQICAHi9bVMAkme4qVQX1fQHo6ePw3H40A7cGfz7yrmSfBWMXgHFfNY2OEaYAMf7BAziA1VhAAAAfjB8BgkqhkiG9w0BBwagbzBtAgEAMGgGCSqGSIb3DQEHATAeBglghkgBZQMEAS4wEQQMm8Dvs7XO0%2FPpP55%2FAgEQgDuaW2r5Ty6I4sp3%2Fxkzd9Zz5VEEndaoQXxrbjun9TA7dYrpSwHQop9yCUINC5W9PKnq643jGN3IdGt9ygAHYXdzLWttcwBLYXJuOmF3czprbXM6dXMtZWFzdC0xOjcwOTU4NzgzNTI0MzprZXkvNmMxMjBiYTAtNGNkNS00OTg1LWI4MmUtNDBhMDQ5NTJjYzU3ALgBAgIAeDYASx0XCjkny4iLV6vz%2BKtEGSGT6kdt0QRpkn6D%2FlVEAd%2BFUlInKFZH2wW97XVDZ5YAAAB%2BMHwGCSqGSIb3DQEHBqBvMG0CAQAwaAYJKoZIhvcNAQcBMB4GCWCGSAFlAwQBLjARBAxyul518gRhyZD%2BWR4CARCAO0RVEvAjss98DkLzvfIWcYMXyOnHkOYFms4vJXx8hmrn3YdE9VPkih%2B0UAoJ%2BOWJXvXtdX35V%2BRaxdm%2FAgAAAAAMAAAQAAAAAAAAAAAAAAAAAJrcMXqWhXKVIObgop%2F8ldL%2F%2F%2F%2F%2FAAAAAQAAAAAAAAAAAAAAAQAAADKfHUuvoTSzds21CXR6mkN%2FJkGgV7TENsUqNW58kJWpDxvrRBzVcowvgOJydD7mtjRU6%2BjgNiNx2eNi0nCE%2B1V583k%3D&product=jira)

*(Installs version 3.1.0 on **Jira**. Fresh install verified on 5 December 2026 on a Jira-only site with **no Confluence** and no Rovo activation.)*

### Live Judge Evaluation (`< 90 seconds` — Free Jira Edit, Zero Hardcoded Path)

0. **Step 0 (`~5 s`) — Activate the Still Supported panel on any Jira issue**
   - Open any Jira work item on your site and click the **Apps** icon (**`View app actions`**) directly under the issue summary → select **Still Supported**. *(The right-hand **Decision Support** glance gives a compact summary; reload the page to refresh it. The panel is the live view.)*
   - *(Tip: the **Release Readiness & Drift Radar** tab in your Jira project's navigation shows tracked cases and jumps to any tracked case in 1 click.)*
1. **Step 1 (`~20 s`) — Seed a live linked case on any `Done` Jira issue**
   - On a fresh `To Do` or unassigned ticket, Still Supported displays a 2-step checklist: assign the ticket to yourself, set its status to **Done**, and click **Refresh** in the panel header.
   - Click **Seed 1-Click Live Linked Demo (8D + Linked Lab Issue)**. Still Supported creates and links a real upstream Jira issue `[LAB-SC20]` in the same project (`SCAN-RUN@1`: `24 cartons` `C01–C24`, `72 hours` at `-20 °C`; `ALL DECISIONS SUPPORTED`, `releaseGate: CLEAR`). *(Prefer zero extra tickets? Click **Initialize Local 8D Case**.)*
2. **Step 2 (`~35 s`) — Open `[LAB-SC20]` in 1 click and edit its Description freely**
   - Click **`Open linked lab · <KEY> ↗`** in the green confirmation banner or in Tab 1 *(opens `[LAB-SC20]` in a new browser tab immediately; Jira's native **Linked work items** section refreshes on page reload)*.
   - Edit `[LAB-SC20]`'s **Description** freely—for example, change any `24 cartons` occurrence to **`15 cartons`** (`-37.5%`), append a new line **`"Revised: only 15 cartons passed."`**, replace `all 24 cartons` with **`"a subset of cartons"`** (`quantity removed`), shift `-20 °C` to **`+5 °C`** (`+25 °C`), or test percentages (`98% → 85%`, `-13 pp`) or thousands (`1,000 → 800 units`, `-20%`)—and click **Save** in Jira.
   - *(The manual Description edit above is the verified path: saving an edit to `[LAB-SC20]`'s Description is picked up automatically by the Jira trigger. Tab 1 also shows a **Simulate upstream lab amendment** button, which was not tested in the 5 December 2026 verification.)*
3. **Step 3 (`~30 s`) — Inspect live `avi:jira:updated:issue` drift, Redline Diff, Human Sign-Off, Project Radar & Audit Pack**
   - Return to your `Done` case issue *(if that browser tab stayed open, wait ~1–3 s for the background `avi:jira:updated:issue` event and click **Refresh** in the Still Supported top bar, or click **Sync linked Jira evidence** in Tab 1 for instant pull)*:
     - **Tab 1 (`Support Graph`)**: `SCAN-RUN@2` (`Actor: [jira-trigger]`) computes your exact drift, flags `D6-effectiveness` & `D8` `TO REVIEW` (`releaseGate: BLOCKED`), and preserves `CUSTOMER CITES @1` while Jira status remains **Done**.
     - **Tab 2 (`Evidence & Redline Diff`)**: Inspect the word-level redline and numeric drift of your exact edit.
     - **Tab 3 (`Examine & Sign`) & Tab 4 (`Handover, Audit Pack & Data Privacy`)**: Click **Assume Supplier Reviewer Role**, record explicit dispositions (`Withdraw support (scope no longer established)` / `Reopen closure review (prerequisite or scope broken)` keep the gate `BLOCKED`; `Reaffirm / Maintain within scope on @current` (D6) and `Maintain supplier closure on @current` (D8) clear it; never auto-reaffirmed when the evidence changed; after signing, the disposition banner can stay visible and the dropdowns can return to `Withdraw support` / `Reopen closure review`, a cosmetic quirk: the panel header shows the recorded result), generate and verify the **SHA-256 Audit Evidence Pack** (`.json`, `.md`, `.html`), then open the **Release Readiness & Drift Radar** project tab to inspect **`Tracked cases visible to you`**.

Additional documentation in this repository:
- [Rehearsal & Synthetic Counterexamples (`CQ-18`, `CQ-19`, `CQ-20`)](REHEARSAL.md)
- [Atlassian MCP Skill (`skills/still-supported-mcp/SKILL.md`)](skills/still-supported-mcp/SKILL.md)
- [Post-Hackathon Atlassian Marketplace Listing Specification (`MARKETPLACE-LISTING.md`)](MARKETPLACE-LISTING.md)

---

## Atlassian MCP setup

1. **Enable the tools (site admin, once).** In Atlassian Administration, open your site's **Connected apps** page, select **Still Supported**, find **Expose tools to MCP-compatible apps**, click **Enable tools** and confirm. Exposure is off after install. Atlassian warns that enabling it "gives access to perform any action the app is capable of, on behalf of users"; the app exposes only three read-only tools.
2. **Connect a client.** Use any MCP client that supports OAuth 2.1 with dynamic client registration, pointed at `https://mcp.atlassian.com/forge/a02e8917-1f2e-4737-a4d5-5a858b729799`. Configuration examples are in [`skills/still-supported-mcp/SKILL.md`](skills/still-supported-mcp/SKILL.md).
3. **Consent.** Atlassian's consent screen lists "Read, Write, and Search". `tools/list` returns only `inspect-decision-support`, `diff-evidence-versions` and `discover-teamwork-context`, all annotated `readOnlyHint: true` and `destructiveHint: false`.
4. **Call.** Pass the key of a Done issue prepared in steps 1–3. After the lab edit, `inspect-decision-support` returns `"releaseGate": "BLOCKED"`; it stays `BLOCKED` after `Withdraw support (scope no longer established)` or `Reopen closure review (prerequisite or scope broken)` and returns `"CLEAR"` once a reviewer maintains both decisions on `@current`. Its `auditDigestSha256` equals the SHA-256 of the audit pack generated in Tab 4 after the last signature.

Verified on 5 December 2026 with version 3.1.0 on a fresh Jira-only site, using a minimal OAuth 2.1 MCP client. The return to `CLEAR` was verified in a second test the same day.

---

## Privacy Notice

Effective 22 November 2026. Developer: Yann Abadie, independent personal Codegeist project. Contact: yann.abadie@gmail.com.

- **100% Runs on Atlassian (Zero External Egress)**: `permissions.external` is completely absent from `manifest.yml`. No external AI API, external database, CDN asset, telemetry, or analytics service is ever contacted.
- **Minimal Scopes & Explicit User Control**:
  - `read:jira-work` & `read:graph:issue:jira`, `read:graph:page:confluence`, `read:graph:goal:atlassian`: user-scoped reads of the current Jira issue, linked Jira evidence issues, and Teamwork Graph context.
  - `write:jira-work`: GET-only Rovo/MCP actions perform **0 AI writes**; `write:jira-work` is restricted **exclusively** to synthetic `still-supported-upstream-lab` demo tickets when an operator explicitly clicks *Seed 1-Click Live Linked Demo* or *Simulate upstream lab amendment* (enforced by server-side label verification before any `PUT`). Real Jira issues and statuses are never modified.
  - `storage:app`: stores versioned cases, SHA-256 digests, dispositions, and the GDPR account-reference register in Forge Custom Entity Store (`case-state`), isolated per tenant installation.
  - `read:chat:rovo`: powers the read-only `Still Supported Inspector` Rovo Agent.
- **Account minimization and evaluation-data erasure**: Only opaque Atlassian account IDs are stored in attribution slots, never names, email addresses or avatars; automated trigger syncs use a non-personal marker (`[jira-trigger]`). From Tab 4, you can redact your own account ID (`[erased]`) or erase the whole stored case (`CASE_ERASED` tombstone). Erasure is meant for evaluation data: an erased case also leaves the project radar, including its BLOCKED status. In production, GDPR Art. 17(3)(b) and (e) let the controller refuse erasure where EU or member-state law requires keeping the records, or where they are needed for legal claims. Dispositions are decision-support attestations; the electronic signature of record (21 CFR Part 11) stays in your validated QMS. Uninstallation follows [Atlassian's Forge hosted-storage lifecycle](https://developer.atlassian.com/platform/forge/storage-reference/hosted-storage-data-lifecycle/).

---

## Evaluation Terms

Effective 22 November 2026.

You may install and use Still Supported free of charge for evaluation and Codegeist judging with synthetic/non-confidential data. Still Supported is an epistemic decision-support and audit-trail visibility tool; it is not an automated certification engine, medical device, or substitute for qualified human engineering and quality sign-off. No warranty or SLA is implied.

Support & privacy inquiries: yann.abadie@gmail.com.
