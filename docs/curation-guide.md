# Curation guide

> Approved by Paul, the maintainer, on 29 Dec 2026. Send changes to Paul. A one-off decision becomes a rule here only if Paul agrees.

For anyone adding, reviewing or proposing to remove a list entry.

## Which document wins

Paul's explicit decision always wins. After that:

- This guide wins on curation assessment, inclusion, removal flagging and reporting.
- [CONTRIBUTING.md](../CONTRIBUTING.md) still defines what contributors must do, and the [curator skill](../skills/awesome-list-curator/SKILL.md) remains the guide for search, scoring and formatting.

This guide never silently overrides CONTRIBUTING.md. If they should differ, change CONTRIBUTING.md first; until that is merged, CONTRIBUTING.md applies.

The [original design spec](superpowers/specs/2026-08-17-awesome-agent-client-protocol-design.md) is background only. If in doubt about removing something, keep it and ask Paul.

## Rules

**Scope.** Resources directly related to the Agent Client Protocol (ACP): official resources, SDKs, editor and client implementations, agent implementations, documentation, articles and guides, and related protocols that help explain where ACP fits. A general AI coding tool needs a specific, checkable ACP connection. A companion tool (one that watches or supports another application, such as a dashboard for its sessions) is out of scope unless the tool itself uses or teaches ACP. A tool that itself drives ACP agents uses ACP, so it remains in scope.

**Quality and maturity.** An entry has a clear purpose and value, is not a duplicate or spam, and, for tools and libraries, is actively maintained. The curator skill's assessment criteria apply; only A or B is added. There is no minimum age, star count or release number. Being early or paid does not rule something out; say so in the entry where it matters.

**Placement.** One URL, one section, at the bottom. Older repeats stay unless Paul decides otherwise. Don't start a section for a single item.

**Check before you judge.** Open the URL and confirm it supports the description. Call anything you could not check "not verified".

**Outside and self-promotional submissions.** Same bar and same assessment as curator picks. Self-submission is allowed. Disclosure is welcome and neither helps nor hurts; verify the claims either way. An automated review is not approval. **Only Paul approves merges.**

**Dead, archived or stale entries.** Agents, curators and reviewers only flag them; only Paul removes. A flag gives the URL, date, what was checked and the result.

- Treat as possibly dead on 404, 410 or a vanished domain, seen on two different days. A 403, 429 or timeout alone is not evidence.
- An archived or explicitly discontinued project may be flagged as stale. Age alone is not enough.

## Every curation update

- Say why each entry was picked.
- Summarise rejections by reason and count. Don't name or criticise projects unnecessarily.
- List judgement calls for Paul separately.
- For a declined or held outside PR, give the submitter a short, courteous explanation on that PR. Agents draft it; they post only if Paul asks.
- Detailed rejection notes live in the maintainer's non-public review notes, not in this repo.

## Replay checks

Past cases for testing a change to these rules: hide the last two columns, ask a fresh reviewer to decide, then compare. "Recorded" comes from GitHub, git or the maintainer. "Inference" is our reading, not Paul's stated reason.

| Case | Recorded | Inference |
| --- | --- | --- |
| A CLI and skill that starts subagents in ACP-speaking harnesses (#31) | Merged 22 Dec 2026 under Editor and Client Implementations | A tool that drives ACP agents can count as a client without being an editor |
| A terminal dashboard for that CLI's local sessions (#32) | Held on 22 Dec 2026. The PR describes it as a live terminal dashboard for local Taube sessions. On 29 Dec 2026 Paul decided to exclude companion tools that don't themselves use or teach ACP, and that this decision applies to #32 | None; the decision is recorded |
| A paid, closed-source client, submitted by its builder with disclosure (#33) | Merged; the entry says it is paid and closed source | Commercial and self-submitted entries can qualify |
| A client submitted by one of its maintainers, with links to its ACP code (#34) | Merged | Checkable ACP evidence helps a self-submission |
| Two different projects with the same name (#28) | One was listed, the other omitted | No reason for the choice is recorded |
| Two entries repeating URLs already listed (commit `633bfbb`) | Removed as duplicates in a maintainer commit | Not a precedent for curators removing entries |

No removal of a dead or stale entry was found in the README's git history.

## Goals

Entry count alone is not success.

| Measure | Baseline | Target |
| --- | --- | --- |
| Links returning 404 or 410 | 0 of 104 unique URLs | TBD |
| Links not confirmed (403, 429, timeout, other error) | 0 of 104 | TBD |
| URLs listed in more than one section | 2 | No new ones |
| Share of curator calls (add, reject, flag) Paul accepts unchanged | TBD | TBD |
| Listed entries later found inaccurate | TBD | TBD |
| Time to first response on an outside PR | TBD | TBD |

Baselines: 29 Dec 2026, 13:29 AEDT, `main` at `52d2f70` (106 README resource entries). Method: one unauthenticated HTTP GET per unique URL with a generic User-Agent, 15 s timeout, redirects followed, one retry on network errors or statuses other than success, 403 or 429. All 104 returned 200. This shows the links were reachable, not that the descriptions are accurate.
