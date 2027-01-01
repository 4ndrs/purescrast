# Working on PureScrast

PureScrast is a standalone desktop recorder for macOS, Wayland and X11.
Select a region, start recording and stop to save a playable file.

Read the [project plan](https://github.com/4ndrs/purescrast/issues/1) and the issue for the current
change. The capture backend, implementation language and shortcuts are
open decisions. Record confirmed choices in the relevant issue.

Focus on desktop recording. Check display scaling, cancellation and
permission failures. Verify that stop finalizes a playable recording and
the selection outline stays out of the result. Recording must work without pwebm and start
even when an encode is queued. Treat size-limited export as a separate,
optional step that uses the completed file. Preserve the original.
Keep existing playback and encoding workflows intact.

Coordinate the [desktop region selector](https://github.com/4ndrs/purescrot/issues/9)
across PureScrot and PureScrast. Compare the outline, selected pixels,
confirmation and cancellation using the same desktop grid.

## Agent skills

- Use [GitHub Issues](docs/agents/issue-tracker.md) for specifications and
  slices with observable outcomes. Check blockers before starting.
- Apply the [triage labels](docs/agents/triage-labels.md).
- Follow the [domain guide](docs/agents/domain.md) and [glossary](GLOSSARY.md).
  Use Matt Pocock domain modeling as terms become clear.

## Verification

Run `python3 docs/check.py` and `git diff --check`. There is no application
build yet. Add reproducible build and test commands to this guide and CI
with the first executable change. Use Matt Pocock TDD for behavior changes.
Reproduce one failure through a public interface, make the smallest fix
and rerun the suite before refactoring.

Use synthetic media, isolated output directories and private settings.
Keep automated desktop tests in a private session. Never operate a live
desktop or overwrite clipboard contents during automated checks. Check
cancellation and denied access. Never silently widen a selection.
Record platform, revision, result and remaining manual tests. Keep personal
paths, media, credentials and private configuration out of public reports.

## Delivery

- Use one implementation issue per feature branch and PR. Sign Conventional
  Commits. Include `Closes #N`, behavior, checks, limitations and pending
  manual tests. Keep incomplete work in draft.
- Run CI on main and on owner PRs from this repository. Require workflow
  approval for all external contributors. Review external PRs manually.
  Keep both author and source repository checks on PR jobs.
- Apply `needs-testing` after CI passes. Only the owner applies `tested` or
  `changes-requested`. Remove `tested` before pushing revisions. Verify the
  latest owner verdict, recorded head SHA, current CI and mergeability
  before an explicitly authorized merge.
- Tags, releases and package publication require separate authorization.
