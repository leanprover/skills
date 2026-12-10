---
name: mathlib-bump
description: Trace Lean changes through downstream-lean4 to the Mathlib bump branch. Use for Mathlib toolchain bumps, Lean PR adaptations that affect Mathlib, and CI failures on the bump branch.
---

# Mathlib toolchain bumps

## Test a Lean PR against Mathlib

Apply the `downstream` label to the PR in `leanprover/lean4`. CI opens an adaptation PR in `leanprover/downstream-lean4` and updates its toolchain after successful Lean PR builds. Make Mathlib fixes in the adaptation PR's `mathlib4/` directory. The **Build subrepos** workflow summary shows which packages failed.

For a long-running PR, update the Lean PR from Lean's `downstream-green` branch and the adaptation PR from downstream's `green` branch. The downstream `green` branch points to the latest passing commit on downstream `master`. Lean's `downstream-green` points to the Lean commit used for that build.

After the Lean PR merges and downstream `master` adopts a nightly that includes it, CI merges the adaptation PR if there are no merge conflicts. See the [downstream contributor guide](https://github.com/leanprover/downstream-lean4#im-a-lean-developer-and-want-to-use-this-repo).

## Find the Mathlib bump branch

Read the `[mathlib4]` entry in [downstream's repos.toml](https://github.com/leanprover/downstream-lean4/blob/master/repos.toml). The `source_rev` is the Mathlib branch that downstream imports (`master`). The `target_rev` is the active `bump/v4.X.0` branch in `leanprover-community/mathlib4`. Its name changes with the release.

Downstream opens an export PR against that bump branch so Mathlib maintainers can review the adaptations for the next Lean release. The PR body links to the downstream commit it exports. New export PRs are announced in [nightly-testing-mathlib > downstream-lean4 PRs](https://leanprover.zulipchat.com/#narrow/channel/595625-nightly-testing-mathlib/topic/downstream-lean4.20PRs).

When investigating a [Mathlib daily check](https://github.com/leanprover-community/mathlib4/blob/master/.github/workflows/daily.yml), use the commit linked in the report. The daily workflow selects a recent bump commit with a successful build, so the tested commit can be older than the branch tip. Make fixes for bump failures in `downstream-lean4`.
