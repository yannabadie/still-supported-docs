---
name: still-supported-mcp
description: Inspect whether signed decisions on a closed Jira work item are still supported by their current evidence, compute word-level evidence redlines with quantitative drift, and list linked Jira context, through the Forge-native `still-supported-mcp` (`rovo:mcp`) server. Use with any MCP client that supports OAuth 2.1 when reviewing CAPA or 8D closure records in Jira.
---

# Still Supported MCP Skill (`still-supported-mcp`)

Still Supported exposes a native Atlassian Forge MCP server (`rovo:mcp` module key: `still-supported-mcp`, app ID: `a02e8917-1f2e-4737-a4d5-5a858b729799`) running 100% inside Atlassian Cloud (`Runs on Atlassian`).

## Core Epistemic Safety Invariant ("AI Inspects, Humans Sign")

All three MCP tools are **strictly read-only (0 AI writes)** and execute under the signed-in user's Jira permissions:
1. **Zero silent Jira writes**: MCP tools never transition Jira status, overwrite descriptions, or post unapproved comments.
2. **Zero AI sign-offs**: MCP tools never record or renew supplier quality dispositions (`D6-effectiveness`, `D8`) or customer acceptances. Only an authenticated human reviewer inside Jira can sign a disposition on `@current` evidence.
3. **Re-verifiable digests**: The audit summary carries a SHA-256 digest (`auditDigestSha256`), an explicit `releaseGate` (`CLEAR` or `BLOCKED`) on initialized cases, and `@version` citations. Digests are not portable across Jira languages: for the same case revision, an English-language and a French-language Jira account got different digests.

---

## Connecting an MCP client

**MCP exposure is off after install.** A site admin must enable it once: in Atlassian Administration, open your site's **Connected apps** page, select **Still Supported**, find **Expose tools to MCP-compatible apps**, click **Enable tools** and confirm. Atlassian then warns that this "gives access to perform any action the app is capable of, on behalf of users"; the app exposes only the three read-only tools below.

On first use, your MCP client completes Atlassian's OAuth 2.1 consent (PKCE, dynamic client registration; `resource: https://mcp.atlassian.com/forge/a02e8917-1f2e-4737-a4d5-5a858b729799`). The consent screen lists "Read, Write, and Search"; `tools/list` returns only the three read-only tools below, each annotated `readOnlyHint: true` and `destructiveHint: false`.

### Client configuration examples (not yet verified on a fresh site)

#### Claude Code CLI (1-liner)
```bash
claude mcp add --transport http still-supported https://mcp.atlassian.com/forge/a02e8917-1f2e-4737-a4d5-5a858b729799
```

#### Standard `.mcp.json` / Cursor MCP Configuration
```json
{
  "mcpServers": {
    "still-supported": {
      "type": "http",
      "url": "https://mcp.atlassian.com/forge/a02e8917-1f2e-4737-a4d5-5a858b729799"
    }
  }
}
```

---

## Available MCP Tools (3 Read-Only `GET` Tools)

### 1. `inspect-decision-support`
Returns the complete epistemic support and release-gate projection for a Jira work item.
- **Input**:
  - `issueKey` (`string`; pass explicitly in external MCP clients, e.g. `"KAN-3"`).
- **Returns**:
  - `status`: `"ALL_DECISIONS_SUPPORTED"` | `"DECISIONS_REQUIRE_REVIEW"` | `"SUPPORT_WITHDRAWN_OR_REOPENED"` | `"UNINITIALIZED"` | `"CASE_ERASED"`
  - `releaseGate`: `"CLEAR"` | `"BLOCKED"` on an initialized case. It is `"BLOCKED"` both when evidence advances past signed citations (`DECISIONS_REQUIRE_REVIEW`) and after a reviewer signs `Withdraw support (scope no longer established)` or `Reopen closure review (prerequisite or scope broken)` (`SUPPORT_WITHDRAWN_OR_REOPENED`). It returns to `"CLEAR"` (`ALL_DECISIONS_SUPPORTED`) once a reviewer maintains both D6 and D8 on `@current`. **If `releaseGate` is missing from a response, treat the issue as NOT ASSESSED, never as clear.**
  - `supplierToReviewCount` & `supplierWithdrawnOrReopenedCount`.
  - `decisions[]`: each supplier and customer decision with `review` (`"CURRENT"`, `"TO REVIEW"`, or `"CITES EARLIER VERSION"`), `basisComparison` (`citedVersion` vs `currentVersion`), `brokenPrerequisites` (e.g. `D6-effectiveness` breaking `D8`), and `currentDisposition`.
  - `changedEvidence[]`: multi-version records with SHA-256 digests and `quantitativeDrift` (`24 cartons -> 15 cartons (-37.5%)`).
  - `handover`: `{ status: "CURRENT" | "STALE" | "NOT_GENERATED", stale, snapshotRevision, currentRevision }`.
  - `auditDigestSha256`: canonical SHA-256 digest of the ISO 13485 / IATF 16949 / SOC 2 Audit Pack (not a certified mapping).

### 2. `diff-evidence-versions`
Computes a deterministic word-level Longest Common Subsequence (LCS) redline diff and quantitative scope shift between the cited version and current version of an evidence record.
- **Inputs**:
  - `issueKey` (`string`, e.g. `"KAN-3"`).
  - `recordId` (`string`, optional — defaults to the latest amended record such as `"SCAN-RUN"`).
- **Returns**:
  - `fromVersion`, `toVersion`, `before` & `after` bodies + `sha256` digests.
  - `inlineRedline`: compact inline redline (`[-removed-]{+added+}`) optimized for LLM token efficiency.
  - `quantitativeDrift`: `{ hasQuantitativeDrift, shiftCount, headline, shifts: [{ metric, before, after, delta, pctChange }] }` — cleanly separating edits with `0` numeric shifts (such as a typo fix) from quantitative scope contractions (`24 -> 15`, `-37.5%`).

### 3. `discover-teamwork-context`
Lists the Jira work items linked to the issue, then queries Atlassian Teamwork Graph. When Teamwork Graph returns nothing usable, the tool answers from Jira links and reports `teamworkGraph.status: "fallback-jira-rest"`. That is what our fresh Jira-only test site returned on 5 December 2026. Report graph context only when the status is `"connected"`.
- **Input**:
  - `issueKey` (`string`, e.g. `"KAN-3"`).
- **Returns**:
  - `teamworkGraph`: `{ status: "connected" | "connected-empty-fallback-rest" | "fallback-jira-rest", queriedAri, graphObjectCount, jiraIssueLinkCount, confluenceRemoteLinkCount }`
  - `jiraIssues[]` (indicating `boundRecordId` when already tracked as versioned evidence), `confluencePages[]`, and `atlassianGoals[]`.

---

## Recommended Agent Workflow

When a user asks *"Is KAN-3 still safe to ship / close?"* or *"What changed after closure on KAN-3?"*:

1. Call **`inspect-decision-support`** with `{ "issueKey": "KAN-3" }`.
2. Check `releaseGate` (`"CLEAR"` vs `"BLOCKED"`), `status` (`"DECISIONS_REQUIRE_REVIEW"` vs `"SUPPORT_WITHDRAWN_OR_REOPENED"` vs `"ALL_DECISIONS_SUPPORTED"`), and `blockingReasons`.
3. If `changedEvidence.length > 0`, call **`diff-evidence-versions`** for each changed `recordId` (e.g. `"SCAN-RUN"`).
4. Call **`discover-teamwork-context`** with `{ "issueKey": "KAN-3" }` to check linked laboratory Jira tickets.
5. Report clearly:
   - Whether `releaseGate` is `CLEAR` or `BLOCKED` (distinguishing unreviewed `TO REVIEW` decisions from explicitly signed `WITHDRAWN / REOPENED` dispositions).
   - Whether historical customer acceptance (`CITES EARLIER VERSION`) predates the latest evidence.
   - Exact quantitative shifts (`24 cartons -> 15 cartons (-37.5%)`) vs revisions with `0` numeric shifts, and SHA-256 digests.
   - Remind the human reviewer to open the **Still Supported** cockpit in Jira (`Examine & Sign` tab) when a human disposition is needed.

---

## Troubleshooting

- **No tools returned or the server refuses the call**: check that a site admin has clicked **Enable tools** (see *Connecting an MCP client*).
- **Authentication error**: reconnect the client and complete the OAuth consent again.

Example (fresh Jira-only site, version 3.1.0, 5 December 2026), after the lab edit and the reviewer's Withdraw / Reopen signature:
`inspect-decision-support` → `status: "SUPPORT_WITHDRAWN_OR_REOPENED"`, `releaseGate: "BLOCKED"`, `auditDigestSha256` equal to the SHA-256 of the audit pack generated in the panel's Tab 4 after that signature. `diff-evidence-versions` → `inlineRedline` containing `"[-24-]{+15+}"`. Before the signature, the status is `"DECISIONS_REQUIRE_REVIEW"` and `releaseGate` is already `"BLOCKED"`. In a second test the same day, after the reviewer maintained both decisions on `@current` instead: `status: "ALL_DECISIONS_SUPPORTED"`, `releaseGate: "CLEAR"`.
