# Auto-merge specs

Spec: docs/specs/2026-12-11-auto-merge-specs.md
Date: 2026-12-11
Status: implemented
Area: skills vjp-brainstorming, vjp-design-feature, vjp-implement-spec, vjp-night-worker; README.md

## What was done
- `vjp-brainstorming` and `vjp-design-feature` end with the single-select question "Auto-merge
  this spec when it is implemented?" (`No (Recommended)` / `Yes`), asked alone after every
  other decision; design feature asks it even on a zero-question run. The answer goes to the
  spec header as `Auto-merge: yes | no` and into the hand-back summary.
- `vjp-implement-spec` has a section *5. Auto-merge*: for `Auto-merge: yes` (missing means
  no), after the push of the first build and after every follow-up push, with green checks
  and notes, it merges `origin/<main>` into the branch, resolves conflicts, reruns checks,
  pushes the branch, then merges it into the main branch with `--no-ff` and pushes. Partial
  implementations land too; deploys are not a reason to ask. Unfixable checks or a rejected
  push leave the branch pushed and reported as not merged. The report names the merge
  commit, resolved files and any deploy.
- `vjp-night-worker` tells its subagent to skip implement spec's auto-merge step; the night
  worker still lands every finished spec itself.
- `README.md` descriptions of the three skills mention auto-merge.
- Checks (CLAUDE.md): the three JSON files parse; every skill `name` equals its `vjp-*`
  directory; README lists exactly the skills present; versions agree at 0.6.0; all changed
  files are ASCII. All pass.

## How to test
**Automated coverage.** None - the repository has no test suite; the deliverable is skill text.
**Setup.** A scratch repository with a `CLAUDE.md`, a `master` branch pushed to a remote you
can write, and this plugin installed from branch `claude/auto-merge-specs-55c3cb`.
**Steps.**
1. Say "brainstorm: add a hello script". Answer the rounds; observe the last question is the
   auto-merge one, asked alone. Answer `Yes`; the spec header shows `Auto-merge: yes`.
2. Say "design feature: add a goodbye script". Observe the auto-merge question is asked last
   even if nothing else is asked. Answer `No`.
3. Push a conflicting change to `master` touching the same file the hello spec will create.
4. Say "implement spec" for the hello spec. Observe: branch pushed, `master` merged into it,
   the conflict resolved, checks rerun, then a `--no-ff` merge commit on `master` pushed;
   the report names the merge commit and resolved file.
5. Ask for a small change to the hello script. Observe the notes gain a *Follow-up changes*
   entry and `master` receives another merge commit.
6. Say "implement spec" for the goodbye spec. Observe it stops at its pushed branch.
**Also worth trying.**
- A spec without an `Auto-merge:` line - treated as no.
- A remote that rejects pushes to `master` - branch stays pushed, report says not merged.
- Night worker over a `yes` spec - landed once by the night worker, not twice.

## What is missing
Nothing - the spec is implemented in full.

## Known problems
- `vjp-implement-spec` is 133 lines, above the ~100 the repository's conventions aim for.
- In repositories that require a version bump on every merge to main (like this one), auto-merge skips the bump.
- In a cloud session limited to pushing its own branch, every auto-merge push to main is refused and reported as not merged.
- The branch name `claude/auto-merge-specs-55c3cb` was cut from `claude/ecstatic-gates-tvxxs5`, which carries the first build; both branches hold this work.

## Recommended follow-ups
- Let implement spec honour a target repository's documented "bump on merge" rule before landing.
- Trim `vjp-implement-spec` back toward ~100 lines.

## Changelog
- Brainstorming and design feature end by asking whether the spec should land automatically.
- Implementing a spec marked for auto-merge lands it on the main branch, including after follow-up changes.
