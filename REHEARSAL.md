# Rehearsal & Synthetic Counterexamples — Still Supported `2.2` (`Forge Production [3.x]`)

All records, issue summaries, lot identifiers, environmental parameters, approvals, and amendments below are synthetic demonstration inputs for evaluating **Still Supported `2.2`** (minor Forge upgrade on **Production `[3.x]`** with zero additional OAuth scopes). Still Supported never infers quality dispositions or modifies Jira workflow statuses; AI inspection tools (**Rovo `Still Supported Inspector`** and **`still-supported-mcp`**) and the project-level **Release Readiness & Drift Radar** are strictly read-only (`0` AI writes, `0` KVS writes on scan), and all post-closure dispositions are signed explicitly by an attributed human reviewer.

---

## 1. Live Linked Rehearsal on Any `Done` Jira Issue (`CQ-20` — Free Jira Edit + Project Drift Radar)

0. **Step 0 — Open the Still Supported issue panel (`View app actions`)**
   - On any Jira work item, click the **Apps** icon (**`View app actions`**) beneath the issue summary and select **Still Supported** *(or open the **Release Readiness & Drift Radar** tab in your Jira project's navigation to inspect project readiness or jump to a tracked case in 1 click)*.
   - The core flow works on a brand-new **Jira-only** project with **no Confluence linked** (`discover-teamwork-context` answers from Jira issue links when Teamwork Graph returns nothing usable) and **no Rovo activation** (the Rovo header button did not appear in our 5 December 2026 test). Atlassian MCP tools need a site admin to click **Enable tools** first (see the README's *Atlassian MCP setup*).
1. **Prepare any closed (`Done`) Jira work item assigned to your account**
   - No custom Jira label or workflow scheme is required. If you open a fresh unassigned or `To Do` ticket first, Still Supported displays a 2-item readiness checklist (**1. Assigned Custodian** + **2. Closed Work Item (`Done`)**); assign the issue to yourself, transition it to **Done**, and click **Refresh** in the Still Supported top bar.
2. **Seed the baseline case and linked laboratory ticket (`@1`)**
   - Click **Seed 1-Click Live Linked Demo (8D + Linked Lab Issue)**.
   - Still Supported creates and links a synthetic upstream Jira issue (`[LAB-SC20] Cold-storage barcode scan report — 24 cartons`) in the same project carrying the safety label `still-supported-upstream-lab`, nudges Jira via `view.refresh()`, binds it to evidence record `SCAN-RUN@1` (`24 cartons` `C01–C24` conditioned at `-20 °C` for `72 hours`, active stock hold `H20`), and initializes `CQ20-LIVE`:
     - Supplier decisions (`D6-implementation`, `D6-effectiveness`, `D8`) are `SUPPORTED` (`@cited === @current`).
     - Historical customer acceptance (`customer-CL20`) is `CURRENT`.
     - `releaseGate` is `CLEAR` (`ALL DECISIONS SUPPORTED`).
     - *(Optional)* Open **Tab 4 (`Handover, Audit Pack & Data Privacy`)** and click **Build Handover Draft** to snapshot a baseline handover at the current revision.
3. **Trigger a post-closure laboratory amendment (`SCAN-RUN@1 → @2`)**
   - **Option A — Recommended Judge Verification: Free Manual Edit in Jira (`avi:jira:updated:issue`)**
     1. Click **`Open linked lab · <PROJECT>-<N> ↗`** directly in the green confirmation banner or in **Tab 1 (`Support Graph`)** to open `[LAB-SC20]` in a new browser tab *(Jira's native **Linked work items** section refreshes on reload)*.
     2. Edit `[LAB-SC20]`'s **Description** freely—for example, change any `24 cartons` occurrence to **`15 cartons`** (`-37.5%`), write **`15 of 24 cartons`** (`-37.5%`), append **`"Revised: only 15 cartons passed."`** at the bottom, replace `all 24 cartons` with **`"a subset of cartons"`** (`quantity removed`), or change `-20 °C` to **`+5 °C`** (`+25 °C`) or `72 hours` to **`48 hours`** (`-33.3%`)—and click **Save** in Jira.
     3. Return to your closed (`Done`) case issue. If that tab remained open in your browser, wait ~1–3 seconds for the background `avi:jira:updated:issue` event to write `SCAN-RUN@2` (`Actor: [jira-trigger]`) and click **Refresh** in the Still Supported top bar *(automatic `asApp()` trigger sync covers linked tickets in the **same Jira project** or carrying `still-supported-upstream-lab`; cross-project linked tickets without that label synchronize on explicit custodian click via **Sync linked Jira evidence** under `asUser()`)*.
   - **Option B — Optional 1-Click Shortcut**
     - In **Tab 1 (`Support Graph`)**, click **Simulate upstream lab amendment on `<ISSUE-KEY>` (24 → 12 cartons)** to apply the preset `-50%` contraction (`12 cartons` `C01–C12` verified at `-20 °C`; `12 cartons` `C13–C24` at room temperature).
   - **Immediate deterministic state transition (Jira status remains `Done`)**:
     - `D6-effectiveness` and `D8` flip to `TO REVIEW` (`status: "DECISIONS_REQUIRE_REVIEW"`, `2 DECISIONS TO REVIEW`); `D6-implementation` remains `SUPPORTED` (`LABEL-WORK@1` is unchanged).
     - `customer-CL20` displays `CITES @1` (`CITES EARLIER VERSION`), preserving historical customer acceptance verbatim.
     - Any previously built handover snapshot is flagged `STALE` until explicitly regenerated via **Rebuild Handover Draft**.
     - The work-item panel flags `2 DECISIONS TO REVIEW`, the project-level **Release Readiness & Drift Radar** shows `RELEASE GATE: BLOCKED`, and MCP returns `releaseGate: "BLOCKED"`. *(The right-hand Decision Support glance refreshes on page reload.)*
4. **Inspect read-only via Redline Diff, Project Drift Radar & Atlassian MCP**
   - **Tab 2 (`Evidence & Redline Diff`)**: Inspect the word-level LCS redline (`#FFD5D2` removals / `#BAF3DB` additions) highlighting your exact Jira text edit, its numeric drift (such as `24 cartons -> 15 cartons (-37.5%)`; the **Quantitative Drift Detector** itself is in Tab 1), UTF-8 SHA-256 version digests, `Actor: [jira-trigger]`, and linked Jira issues (a Teamwork Graph lookup is attempted; on our fresh Jira-only test site it answered from Jira issue links, status `fallback-jira-rest`).
   - **Project tab (`Release Readiness & Drift Radar`)**: Inspect **`Tracked cases visible to you`** (bounded scan of up to `50` recent JQL work items + `25` indexed cases: `Issue`, `Jira Status`, `Release Gate`, `Decisions To Review`, `Latest Drift` ordered by newest receipt timestamp, and 1-click navigation; empty or partial scans report `NOT ASSESSED`, never falsely green).
   - **Atlassian Remote MCP (`still-supported-mcp`)**: After a site admin clicks **Enable tools** (README, *Atlassian MCP setup*), any MCP client with OAuth 2.1 can invoke the read-only tools `inspect-decision-support`, `diff-evidence-versions`, and `discover-teamwork-context` (see [`skills/still-supported-mcp/SKILL.md`](skills/still-supported-mcp/SKILL.md)).
5. **Sign explicit human dispositions (`Tab 3 — Examine & Sign`)**
   - Click **Assume Supplier Reviewer Role** to take the reviewer role. For evaluation, one account can hold every role: separation of duties is not enforced.
   - Select both decisions under review and record explicit dispositions on `@current` (`SCAN-RUN@2`):
     - **`D6-effectiveness`** → **`Withdraw support (scope no longer established)`** (`withdraw-support`)
       - *Sample rationale*: `SCAN-RUN@2 narrows verified -20 °C cold-storage coverage below the 24-carton baseline cited at closure. Withdraw support for the 24-carton cold-storage effectiveness claim while keeping LABEL-WORK@1 and hold H20 in place.`
     - **`D8`** → **`Reopen closure review (prerequisite or scope broken)`** (`reopen-review`) *(enforced prerequisite rule: `D8` cannot maintain closure while `D6-effectiveness` support is withdrawn)*
       - *Sample rationale*: `Closure CL20 depended on 24-carton D6 effectiveness under cold storage. Reopen supplier closure review pending re-conditioning of remaining cartons; Jira Done history, customer-CL20 (@1), and stock hold H20 remain untouched.`
   - Click **Sign & Record Explicit Dispositions**.
   - **Resulting state**: Top bar displays `SUPPORT WITHDRAWN · CLOSURE REOPENED`, and `inspect-decision-support` returns `status: "SUPPORT_WITHDRAWN_OR_REOPENED"` with `releaseGate: "BLOCKED"` (`supplierToReviewCount: 0`, `supplierWithdrawnOrReopenedCount: 2`).
6. **Export the SHA-256 Audit Evidence Pack & verify GDPR controls (`Tab 4`)**
   - Click **Generate / Verify Audit Pack** to generate and verify the canonical SHA-256 audit pack (`.json`, `.md`, printable `.html`). It references the standards it is meant to support (ISO 13485, IATF 16949, SOC 2); it is not a certified mapping.
   - Exercise self-service privacy controls:
     - **Erase my account ID (`[erased]`)**: replaces your Atlassian `accountId` with `[erased]` across stored case events while keeping the technical audit evidence intact.
     - **Erase this stored case (`CASE_ERASED`)**: purges all case data from Forge KVS, removes the case from the project radar index, and leaves an empty cryptographic tombstone rejecting stale browser tabs.

### Deterministic Quantitative Drift Extractor (`v2.2`) — Redline-Span & Contradiction Rules

Still Supported's numeric drift detector is 100% deterministic (zero LLM guesswork), projecting word-level LCS redline edit spans (`remove` / `add`) onto `@cited` (`@1`) and `@current` **Description** texts:
- **Multi-occurrence, partitive subsets & appended contradictions**: Detects edits on the 1st, 2nd, 3rd, or Nth occurrence of a metric, partitive phrasing such as `"Verified 15 of 24 cartons"` (`-37.5%`), and newly appended contradictory lines (for example adding `"Revised: only 15 cartons passed."` below an untouched `"all 24 cartons"` paragraph).
- **Deleted or vague-quantifier replacements**: Deleting a sentence carrying a baseline quantity or replacing it with a non-numeric phrase (e.g. `"all 24 cartons"` → `"a subset of cartons"`) is flagged as a contraction (`24 cartons → quantity removed`).
- **19 canonical units, signed temperatures, percentage points, thousands & serial spans**:
  - **Standard count/mass/time units** (`cartons`, `units`, `samples`, `labels`, `batches`, `lots`, `vials`, `devices`, `pallets`, `items`, `cycles`, `hours`, `days`, `ppm`, `mg`, `ml`, `kg`, with comma or space thousands separators such as `1,000 units → 800 units (-20%)` and `1 000 units → 800 units (-20%)`). Multi-unit edits with identical values (e.g. `24 cartons → 12 cartons` and `24 hours → 12 hours`) are reported as distinct shifts.
  - **Signed temperatures (`°C`)**: Reported as signed degree deltas rather than misleading relative percentages (`-20 °C → -18 °C (+2 °C)`, `-20 °C → +5 °C (+25 °C)`).
  - **Percentages (`%`)**: Reported in percentage points (`98% → 85% (-13 pp)`).
  - **Alphanumeric serial ranges**: `[A-Z]{1,4}\d{1,4}[–-]\d{1,4}` (e.g. `C01–C24 → C01–C15 (-37.5%)`).
- **Textual / editorial-only edits (`0 NUMERIC SHIFTS`, zero auto-reaffirm)**: Editing text without altering or removing any baseline quantity records `@v+1`, highlights the word-level LCS redline, flags dependent decisions `TO REVIEW`, and leaves `Examine & Sign` unselected (`""`) until a human reviewer explicitly chooses whether to reaffirm or withdraw support.

---

## 2. Synthetic Counterexamples (`CQ-18`, `CQ-19`, `CQ-20`)

This walkthrough outlines three synthetic scenarios: a supported baseline, a typo fix with no prior numeric shift from version 1 (0 numeric shifts, still sent to a reviewer with nothing preselected), and a numeric scope contraction (the CQ-18 and CQ-19 fixtures below were not replayed live; the isolated typo-fix path was verified manually on a seeded case):

| Case | How to Load on a `Done` Issue | Evidence Shift | Quantitative Drift | Expected Epistemic & Release-Gate Outcome |
|---|---|---|---|---|
| **`CQ-18`** *(Supported Baseline & Instrument Check)* | Add Jira label `cq18` → **Initialize Labelled Fixture (`CQ18`)** | At `@1`: `E-BASE@1`, `E-WORK@1`, `E-VERIFY@1`, `R-DECISIONS@1` all match signed citations *(optional staged `@2`: `PG-7` position gauge → `DG-2` diameter-only gauge)* | `@1`: none (`@cited === @current`) | **At `@1` (Supported Baseline)**: `ALL DECISIONS SUPPORTED`, `releaseGate: CLEAR`. *(If staged `E-VERIFY@2` is received: `D3`–`D7` stay `SUPPORTED` while `D6-effectiveness` & `D8` move to `TO REVIEW`, `releaseGate: BLOCKED`.)* |
| **`CQ-19`** *(Editorial / Typo Amendment)* | Add Jira label `cq19` → **Initialize Labelled Fixture (`CQ19`)** → **Receive post-closure evidence amendment** | `E-MEASURE19@1 → @2`: report title typo `"Follow-up verificaton"` → `"Follow-up verification"` (`12` units `N01–N12`, lot `N9`, method `MP9` unchanged) | **`0` numeric shifts** (`hasQuantitativeDrift: false`) | Word-level LCS redline isolates the title typo with **`0 NUMERIC SHIFTS`** (zero false quantitative alarm); **Examine & Sign** leaves dispositions unselected (`""`) until the human reviewer explicitly selects **Reaffirm / Maintain within scope on `@current`** (`maintain-within-scope` / `maintain`), restoring `ALL DECISIONS SUPPORTED` and `releaseGate: CLEAR`. |
| **`CQ-20`** *(Material Scope Contraction)* | **Seed 1-Click Live Linked Demo** + **free manual edit of `[LAB-SC20]` in Jira** *(or optional **Simulate upstream lab amendment** shortcut; **Initialize Local 8D Case** for zero-ticket offline mode)* | `SCAN-RUN@1 → @2` (`[LAB-SC20]`): `-20 °C` verified cold-storage coverage drops below `24 cartons` (`C01–C24`) under hold `H20` (free edit, appended contradiction, vague replacement, or `-50%` `12 cartons` shortcut) | Custom `%` / `°C` / `pp` / `quantity removed` (e.g. **`-37.5%`** on `24 → 15 cartons`, **`+25 °C`** on `-20 → +5 °C`, or **`-50%`** on `24 → 12 cartons`) | Breaks `SCAN-RUN@2 → D6-effectiveness → D8` (`DECISIONS_REQUIRE_REVIEW`, `releaseGate: BLOCKED`); after human sign-off (`D6: Withdraw support`, `D8: Reopen closure review`), transitions to `SUPPORT_WITHDRAWN_OR_REOPENED` while keeping `releaseGate: BLOCKED`. |

*(Note: **Initialize Local 8D Case (No Extra Ticket)** seeds the standalone offline `CQ20` definition directly in Forge KVS without creating a second Jira ticket, using a pre-staged local amendment record for zero-ticket rehearsals.)*

[Return to the installation and evaluation guide](README.md#evaluation-guide).
