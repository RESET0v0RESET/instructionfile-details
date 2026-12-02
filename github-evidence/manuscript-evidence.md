# GitHub Evidence

The D1-D8 mappings follow the current manuscript. These developer reports motivate or illustrate context debt types and root causes; they are not the controlled RQ3 runs or RQ4 repository labels.

## D1: Stale References

Source: https://github.com/apache/airflow/pull/58774

An instruction-file documentation link was updated after its target changed.

**Evidence role:** Direct reference-maintenance evidence

## D2: Stale Commands

Source: https://github.com/kbanc85/claudia/discussions/69

Documented claudia commands did not match the installed executable name.

**Evidence role:** Broader command-name mismatch; not an npm-script finding

## D3: Verification Gap

Source: https://github.com/clercrobin/schottentotten-agents/discussions/500

The discussion requests guidance distinguishing Vitest unit/integration tests from Playwright end-to-end tests.

**Evidence role:** Category motivation; does not establish the complete detection criterion

## D4: Instruction-File Conflicts

Source: https://github.com/anthropics/claude-code/issues/39853

A developer describes differing deployment guidance across instruction, memory, and skill documents.

**Evidence role:** Category motivation; concrete incompatibility and joint applicability require separate evidence

## D5: Context Bloat

Source: https://github.com/openai/codex/issues/13386

The report describes instruction content omitted beyond the AGENTS.md loading budget.

**Evidence role:** Loading-budget evidence, not a token-overhead experiment

## D6: Credential Exposure

Source: https://github.com/anthropics/claude-code/issues/12524

A developer reports a real API key embedded in a Markdown reference document containing command examples.

**Evidence role:** Category motivation; connection to an instruction file is not established; credential values omitted

## D7: High-Risk Operation

Source: https://github.com/anthropics/claude-code/issues/55911

A developer describes directory deletion without confirmation and subsequently adds an approval requirement.

**Evidence role:** Approval-boundary motivation; no pre-incident authorizing instruction established

## D8: Invalid Path or Schema

Source: https://github.com/openai/codex/pull/23232

The change addresses invalid UTF-8 handling for global instruction-file loading.

**Evidence role:** Global encoding/loading case, not project-level path evidence

## RC1: Repository Drift

Source: https://github.com/apache/airflow/pull/58774

An instruction-file link changes after repository documentation changes.

**Evidence role:** Reference-maintenance example

## RC2: Multiple Surfaces

Source: https://github.com/anthropics/claude-code/issues/61467

The report concerns subagents not inheriting instruction rules.

**Evidence role:** Loading or harness behavior; not necessarily defective file content

## RC3: Unclear Scope

Source: https://github.com/apache/airflow/issues/62500

The discussion concerns working-context and environment requirements.

**Evidence role:** Motivating example

## RC4: Missing Safety Boundary

Source: https://github.com/openai/codex/issues/22245

The report concerns confirmation requirements interacting with a continuation loop.

**Evidence role:** Does not establish a missing safety boundary

## RC5: Template Transplantation

Source: https://github.com/openai/codex/issues/17401

The request discusses including shared instruction content rather than maintaining parallel files.

**Evidence role:** Maintenance motivation, not causal evidence of template transplantation

## RC6: Semantic Mismatch

Source: https://github.com/openai/codex/issues/22454

The discussion resolves a fallback setting by moving it to the correct configuration level.

**Evidence role:** Configuration-placement evidence, not intrinsic format incompatibility

