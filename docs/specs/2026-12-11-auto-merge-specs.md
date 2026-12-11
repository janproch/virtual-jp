# Auto-merge specs

Status: agreed
Date: 2026-12-11
Area: skills vjp-brainstorming, vjp-design-feature, vjp-implement-spec, vjp-night-worker; README.md
Auto-merge: no

## Context of the change
`vjp-brainstorming` and `vjp-design-feature` write `docs/specs/YYYY-MM-DD-feature-name.md`
with a header of `Status`, `Date` and `Area`. `vjp-implement-spec` builds a spec on its own
`claude/<slug>-<hash>` branch, pushes it and stops: landing on the main branch is a
separate step, done by `vjp-merge-claude-branches` (main merged into the branch first,
conflicts resolved, confirmation before a push that deploys) or `vjp-night-worker` (lands
each spec itself, aborts on conflict). A spec whose author already knows it should land
needs a second manual step after every implementation. A first version of this change is
already committed on branch `claude/ecstatic-gates-tvxxs5`; this spec records the decisions
behind it.

## User request
Improve the brainstorm, implement spec and design feature skills. The last question of
brainstorm and design feature is whether the spec is auto-merge. If so, after one agent
iteration finishes, the branch is merged to master automatically. Auto-merge also applies
to follow-ups of that spec.

## Decisions

### When an auto-merge spec's branch conflicts with the main branch, what should implement spec do?
| Option | What it means |
|---|---|
| Abort and report | The branch stays pushed, the report says why it was not merged; conflicts need a manual follow-up. |
| Merge main in, resolve, re-check | As `vjp-merge-claude-branches`: merge main into the branch, resolve conflicts, rerun checks, then land. Lands more often; conflict resolutions reach main unreviewed. |
| Rebase onto main | Linear history, but rewrites an already-pushed branch. |
**Answer: Merge main in, resolve, re-check** - this differs from the first build on the branch, which aborts.

### Design feature asks as few questions as possible. Should it still always ask the auto-merge question?
| Option | What it means |
|---|---|
| Always ask | Even a zero-question design run ends with this question; merging to main is never the agent's decision. |
| Decide 'no' unasked | Recorded as decided without asking; the user edits the header to opt in. |
| Ask only if user hinted | Ask only when the request mentions merging or landing. |
**Answer: Always ask**

### If the implementation is only partial (notes say 'partially implemented') but all checks pass, should an auto-merge spec still land?
| Option | What it means |
|---|---|
| Land only if complete | Merge only with notes status 'implemented' and green checks; a partial build stays on its branch. |
| Land when checks are green | Green checks and existing notes are enough; what is missing is listed in the notes. |
**Answer: Land when checks are green**

### When a push to the main branch triggers a production deploy, should a 'yes' in the spec be enough to push without asking?
| Option | What it means |
|---|---|
| Yes, spec answer covers it | 'yes' is the consent; the push and its deploy happen unattended and the report names the deploy. |
| Ask before a deploying push | Confirm before pushing main when CI deploys, as `vjp-merge-claude-branches` does. |
| Mention deploy in the question | The planning skills check CI and name the deploy in the auto-merge question; implement spec pushes without asking. |
**Answer: Yes, spec answer covers it**

### How should the night worker treat the Auto-merge field of the specs it builds?
| Option | What it means |
|---|---|
| Ignore it, land all | The night worker lands every finished spec as before; its subagent skips implement spec's auto-merge step. |
| Land only 'yes' specs | 'no' specs are built and pushed but left on their branch. |
**Answer: Ignore it, land all**

### What does a spec without an Auto-merge line (every spec written before this change) mean?
| Option | What it means |
|---|---|
| Treat as no | No migration; old behaviour unchanged. |
| Ask at implement time | Implement spec asks once when the field is missing. |
**Answer: Treat as no**

### Does auto-merge also apply to follow-up changes of an auto-merge spec?
| Option | What it means |
|---|---|
| Yes | Every follow-up request handled by implement spec lands the same way once its checks are green. |
| No | Only the first implementation lands; follow-ups stay on the branch. |
**Answer: Yes** - stated by the user after the first draft ("Automerge should be applied also on follow ups of that spec").

### Should this spec itself be auto-merge?
| Option | What it means |
|---|---|
| No | Implementation stops at its pushed branch; it lands through the repository's merge skill with its version bump. |
| Yes | The implementing agent merges its branch into master and pushes once checks are green. |
**Answer: No**

## High-level plan

1. **Spec format.** The spec header of both planning skills gains `Auto-merge: yes | no`.
   A missing line means `no`; existing specs are not touched.
2. **The question.** `vjp-brainstorming` and `vjp-design-feature` both end with the same
   single-select question, asked alone after every other decision, with `No` recommended.
   Design feature asks it even on a run that otherwise asks nothing. The hand-back states
   the answer.
3. **Landing in implement spec.** After the first push of a run, a `yes` spec with green
   checks and existing notes is landed: the freshly fetched main branch is merged into the
   feature branch, conflicts are resolved keeping both intentions, checks are rerun, and
   the branch is merged into main with a merge commit and pushed. A partial implementation
   lands too, as long as checks are green. A push that deploys is not a reason to ask. If
   checks cannot be made green after the merge, or the push is rejected, nothing reaches
   main and the branch stays pushed with the reason reported. Every follow-up request on
   a `yes` spec lands the same way once its commits, updated notes and green checks are
   pushed, also when the branch was already merged by an earlier iteration.
4. **Night worker.** Unchanged contract: it lands every finished spec; its implementing
   subagent skips implement spec's landing step.
5. **Docs.** `README.md` descriptions of the three skills mention auto-merge.

The first build on branch `claude/ecstatic-gates-tvxxs5` covers 1, 2, 4 and 5; step 3
there still aborts on conflict instead of merging main in and resolving, and does not
land follow-ups.

## Database and persistent storage
No database. One file-format change: the spec header field `Auto-merge: yes | no` in
`docs/specs/*.md` of every repository using these skills. Written by the planning skills
(or by hand), read by `vjp-implement-spec`, lives as long as the spec. Existing specs are
not migrated; a missing field reads as `no`.

## Architecture decisions
- **Consent lives in the spec, not the implementing session.** The planning session, where
  the user is present, records the consent; the implementing agent never asks. This is what
  makes a single unattended agent iteration enough.
- **Main is merged into the branch before landing**, as in `vjp-merge-claude-branches`,
  rather than aborting on conflict: an auto-merge that gives up on every concurrent change
  would rarely be automatic.
- **Merge commit, no rebase:** the branch is already pushed and is never rewritten.
- **Night worker keeps sole ownership of landing in its runs**, so a spec is never merged
  twice and the night worker's contract stays as documented.

## Weaknesses and risks
- **Unreviewed conflict resolution on main** (medium likelihood in busy repos, cost of a
  bad merge on main). Mitigation: checks rerun after the merge; the report lists every
  resolved file.
- **Unattended production deploys** when CI deploys on push to main (likely in some
  repos). Mitigation: the report names the deploy; the question recommends `No`.
- **Partial work on main**: a green but partial build lands with gaps listed only in the
  notes. Accepted by decision.
- **Weak checks**: in a repository with few tests, "green" says little, and the merge is
  only as safe as its checks.
- **Version bump not covered**: in repositories like this one, where every merge to main
  must bump a version, auto-merge skips that step. Open question whether implement spec
  should honour such a rule from the target's `CLAUDE.md`.
- **Follow-ups land unreviewed too**: each small follow-up reaches main (and any deploy)
  with no human look, including fixes to a just-landed change. Mitigation as above:
  checks rerun, the report names what landed.
- **Push permission**: a cloud session may only push its own branch; then the push to main
  is refused and the work stays on its branch, reported as not merged.

## Out of scope
- Opening or auto-merging pull requests instead of pushing main.
- Changing how `vjp-merge-claude-branches` or the night worker select and land branches.
- Migrating existing specs or adding the field to them.
