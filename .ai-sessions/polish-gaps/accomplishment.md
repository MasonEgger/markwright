# Accomplishment: Polish Gaps (Every Recorded Gap Closed)

**Archived**: 2026-11-29
**Convergence**: converged

## Spec Slice

This plan closed every `Known gap` sentence left in `spec.md` after PR #39 dropped the ones for input no author writes, plus one finding the spec did not hold yet (a prefix flag dropped beside a highlighter attribute, as in `command hl_lines="1"`).
Each requirement was a `Planned (polish-gaps):` sentence in a feature entry, and each step cleared the sentences it shipped.
The slice covers five areas: diagnostics as records (in-process, in `mw render`, and with the true source line), a strict docs build that fails on a diagnostic, the HTML regions every stage skips or reads, embeds and marked fences as their own blocks, and line prefixes under every highlighter layout.
It sits under the `deps: frozen` and `paths:` fences, adds no runtime dependency, and builds nothing from Non-goals or the Deferred list.
One invariant was added for the cycle: a diagnostic never changes the rendered HTML or an exit code; it only reports.

## What Got Done

- Steps 1 to 3: post stages return `Diagnostic` records, the in-process extensions collect them on `md.markwright_diagnostics` and warn with `RenderWarning`, and `mw render --warn` prints them (db40088).
- Step 4: grid and tab problem markers carry the true source line, rebased through a `difflib` line map and counting front matter (532d21a).
- Step 5: an `[environment NAME]` outside `allowed_environments` is reported as a `disallowed-environment` `Diagnostic` (86be244).
- Step 6: `docs/hooks/strict_warnings.py` turns each `RenderWarning` into a WARNING log record, so `mkdocs build --strict` fails on a diagnostic (de1d4c1).
- Steps 7 and 8: every stage skips a multi-line HTML comment and a `<pre>`, `<script>`, `<style>`, or `<textarea>` block (1626c21).
- Step 9: highlight leaves a marker inside an HTML tag literal, and a directive line inside a raw HTML block expands in-process (8301e1c).
- Step 10: highlight pairs and icons render inside a raw HTML block in-process (09ed881).
- Steps 11 to 13: an embed and a marked fence are each their own block, and a highlighter attribute beside a prefix flag passes through (8e335b5).
- Step 14: a span that wraps a whole line stays inside its prefixed list item, for Pygments and for Chroma with and without classes (f376e71).
- Step 15: in a line-number table the code cell's `<pre>` is styled, never the gutter's (09840e1).
- Step 16: the records were closed, so every Open Work cell in `spec.md` reads `none` and the docs, CHANGELOG, and CLAUDE.md agree with the code (a7f996d).
- Final sweep: one whole-branch review found two warnings and two info items, all fixed (cd8b3ed).

## Notable Decisions

- A fence whose only directive is a disallowed environment is a marked fence, so the report has a marker to ride on.
- The line-number gutter is found by position (the first `td` of a table that opens after the marker and has a second `td`), not by class, because a Hugo build with the default `noClasses = true` gives the cells no classes.
- A marked fence indented one to three columns right under a text line gets its marker at four columns with no blank line around it, and a shallow embed directive gets no blank lines in-process, because Python-Markdown ends a list item at a blank line before content indented that little.
- A marked fence indented four or more columns also gets a blank line after its closing fence when text follows, so the next list item stays an item in-process.
- With no language left and a highlighter attribute after the flags, `mw pre` writes `text` before the attribute, so Hugo does not read the attribute as the language.
- The in-process and `mw pre` readings of a raw HTML block differ on purpose (through the closing tag in-process, to the first blank line for a CommonMark renderer), and the difference is recorded as a `Decision (2026-11-27)` in the Embeds entry.
- The raw-HTML preprocessors for highlight and icons register at 20.5, below every directive preprocessor at 21, so load order never matters.
- One reset preprocessor at 46 empties the diagnostics list and stores the source lines; no second preprocessor was needed.
- Steps 11 to 13 hit the validator cap at pass 4, and Mason approved a code fix by hand; that batch is one commit made outside the executor.
- The plan's `grep -n 'Known gap' spec.md` check prints the two sentences that define the label and no recorded gap; the definitions were kept.
- The final sweep reviewed `git diff 597dceb` (the cycle alone), because local `main` was stale and the branch was stacked on PR #39.
- The two `TestReport` tests in `tests/test_diagnostics.py` were deleted in the sweep, since tests in `tests/test_tabs.py` and `tests/test_grid.py` assert the same behavior through real renders.

## Files Touched

- src/markwright/{__init__,_containers,_diagnostics,_fences,_markers,annotate,button,cli,codepen,fence,grid,highlight,icons,image_compare,instagram,lightbox,registry,slideshow,tabs,twitter,youtube}.py
- tests/test_{annotate,button,cli,codepen,config,container_priority,containers,diagnostics,docs_tokens,fence,fences_map_lines,fences_map_prose,fences_raw_html,grid,highlight,icons,image_compare,instagram,lightbox,markers,registry,roundtrip,slideshow,tabs,twitter,youtube}.py
- tests/integration/test_hugo_pipeline.py
- docs/hooks/strict_warnings.py, mkdocs.yml
- docs/{cli,config,index,pipeline,renderer-requirements}.md, docs/integrations/{hugo,mkdocs}.md
- docs/extensions/{annotate,codepen,fence,grid,highlight,icons,image-compare,instagram,slideshow,tabs,twitter,youtube}.md
- spec.md, CHANGELOG.md, CLAUDE.md

## Lessons Cross-Reference

- "A step that adds or removes a blank line around a block renders a table of list shapes in both paths before the first validator pass" (2026-11-27, .ai-sessions/lessons.md).
- "A predicate over a highlighter's markup is written from captured output of every option combination before the first validator pass" (2026-11-27).
- "A Verify grep is a proxy for an end state, not the end state" (2026-11-27).
- "Scope a fix-round ban by behavior, not by directory" (2026-11-27).
- "A test module written for a private module slips past per-batch review when its imports look like the exempt ones" (2026-11-27).
- "A branch stacked on a pull request that is squash-merged conflicts with main" (2026-11-29).
