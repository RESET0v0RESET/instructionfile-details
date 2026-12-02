# GitHub Evidence materials

This directory accompanies the RQ3 experiment documents in the parent directory. It contains source indexes from the existing GitHub collection and a separate index of examples cited in the manuscript.

## Files

- `collected-github-threads.csv`: 4,707 distinct collected Discussion, Issue, and Pull Request URLs, with public metadata and original search-term membership. URLs found through both searches are merged.
- `screening-record-index.csv`: 4,263 historical candidate sentence records, preserving thread/message links and record identifiers. Several records can refer to the same post. These are screening records, not final context debt labels.
- `manuscript-evidence.md` and `manuscript-evidence.csv`: D1–D8 examples and six root-cause examples, including their evidential role. A source cited later in the manuscript need not belong to the original crawl; the CSV records that distinction.
- `provenance.json`: source-file SHA-256 identities and counts for each collection/search group. Original creation and update dates in the CSV are GitHub post dates, not collection dates.

## Scope

The export preserves source links rather than republishing post bodies or comments. Credential values, raw post text, account tokens, and local machine paths are not included. Public titles are retained with token-like long strings redacted. GitHub links allow readers to inspect the original discussions and their current state; pages may have changed since collection. The provenance hashes identify the local source files used for this export, but do not claim that those raw files are included here.

The manuscript-example summaries distinguish reports motivating a category from examples directly demonstrating a criterion. They do not turn developer claims into independently verified outcomes. The historical screening index is not an independent human annotation dataset, and its row count is not a count of confirmed context debts. No new crawl, model inference, or experiment was performed for this export.

The historical Issue/PR candidate files include 26 AGENTS.md thread identifiers and 14 CLAUDE.md thread identifiers not found in their corresponding collected-thread groups. Those records are preserved and explicitly flagged by `thread_id_present_in_matching_source`; they must not be silently counted as matched source records. These are term-specific counts and must not be added to infer a unique-post total.

## Current Manuscript Mapping

Updated on2026-12-03: D1 Stale References; D2 Stale Commands; D3 Verification Gap; D4 Instruction-File Conflicts; D5 Context Bloat; D6 Credential Exposure; D7 High-Risk Operation; D8 Invalid Path or Schema. The manuscript example indexes follow this order. Historical collection and screening indexes retain their original identifiers and counts; no collection was repeated.

## Recommendations in the Current Paper

The current paper synthesizes 11 authoring and maintenance recommendations, labeled REC1-REC11. The descriptions below follow the current recommendation table; the historical collection counts above are separate from this recommendation count.

| ID | Recommendation |
| --- | --- |
| REC1 | Version, review, and update instruction files |
| REC2 | Use commands supported by the current repository |
| REC3 | Provide an applicable verification entry point and explicit completion criteria |
| REC4 | Keep same-agent requirements consistent within their scope and precedence |
| REC5 | Keep context concise, high-value, and progressively loaded |
| REC6 | Keep credentials out of instruction text and inappropriate destinations |
| REC7 | Bound high-risk operations and enforce mandatory controls mechanically |
| REC8 | Follow agent-specific loading and schema rules and verify loading |
| REC9 | Specify instruction scope and execution context |
| REC10 | Use concrete, project-specific, and verifiable wording |
| REC11 | Express complex conventions as short workflows, decisions, and examples |

