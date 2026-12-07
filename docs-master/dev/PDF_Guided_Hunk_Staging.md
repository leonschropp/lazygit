# PDF-guided hunk staging for LaTeX

Fork feature brief. The reviewer keeps lazygit focused on a changed TeX source file and opens a companion PDF. Moving to a change block updates the PDF. In the unstaged pane, the configured primary action (Space by default) stages exactly what the reviewer saw in the selected source block. The PDF has no staging controls.

## Verified in checkout 68d3699bd

| Step | Where to follow it |
| --- | --- |
| Enter the diff | In `pkg/gui/controllers/files_controller.go`, `FilesController.enterFile` calls `focusMainView` for an ordinary file. Space in Files acts on the file selection. `renderWorkingTreeDiff` puts unstaged changes in the main pane and staged changes in the secondary pane. `WorkingTreeCommands.WorktreeFileDiffCmdObj` in `pkg/commands/git_commands/working_tree.go` runs the worktree diff and adds `--cached` for the staged pane. |
| Select the hunk | Defaults in `pkg/config/user_config.go` include Enter for `Universal.GoInto`, hunk mode enabled, `a` for `Main.ToggleSelectHunk`, and Left/h and Right/l for previous and next hunk. In `pkg/gui/controllers/main_view_controller.go`, see `toggleSelectHunk`, `selectHunkAround` and `nextChangeBlock`. `DiffLineHelper.SelectChangeBlock` in `pkg/gui/controllers/helpers/diff_line_selection.go` selects the bounds of adjacent changes. One Git unified-diff hunk can contain multiple such blocks separated by context. |
| Resolve Space | `MainViewController.GetKeybindings` maps `Universal.Select` to `primaryAction`. It reads `SelectedBufferLineRange()` and dispatches to the focused pane's underlying actions. For Files these are in `pkg/gui/controllers/working_tree_diff_actions.go`. `WorkingTreeDiffActions.PrimaryAction` rejects zero diff context. `diffLineSelection` uses `ChangeLinesInBufferRange` and groups change lines by path. `showsStagedSide` determines direction from the pane. |
| Write the index | `applyDiffLineSelection` calls `buildDiffLinesPatch`, which reads a fresh plain file diff, parses it, maps line identities via `patch.ChangeLineIndicesForLines`, and uses `Transform` and `FormatPlain` for a partial selection. `applyDiffLinesPatch` calls `PatchCommands.ApplyPatch` in `pkg/commands/git_commands/patch.go`, which saves the patch and runs `git apply --cached` (with `--reverse` for unstaging). Selecting every change takes the whole-file `StageFile` / `UnStageFile` path to preserve file creation/deletion semantics. |
| Land on the next change | `revealSelectionInPaneItLandsIn` arranges `DiffLineHelper.RevealSelectionAfterAction` in `pkg/gui/controllers/helpers/diff_line_restore.go`. It uses the change-line ordinal, reselects the block in hunk mode and can move to the other pane when this side empties. `RefreshBlockingInput` refreshes FILES and event blocking extends through diff selection restoration. See `pkg/integration/tests/main_view/select_next_change_after_staging.go`. |
| Launch a viewer | `FilesHelper.OpenFile` in `pkg/gui/controllers/helpers/files_helper.go` resolves the absolute path and calls `OSCommand.OpenFile` in `pkg/commands/oscommands/os.go`. This quotes the filename, resolves the configured `os.open` or platform default, and runs the shell command. A viewer launcher must return promptly to keep the TUI usable. |
| Run a custom command | Under `pkg/gui/services/custom_commands/`, `KeybindingCreator.call` binds a key to configured contexts. `SessionStateLoader.call` provides `.SelectedPath` and `.SelectedFile` (including staged/unstaged flags). `HandlerCreator.finalHandler` expands the template, calls `NewShell`, and runs it via `RunSubprocessAndRefresh` for terminal output or a waiting-status worker otherwise. See `docs-master/Custom_Command_Keybindings.md`. |

A Files custom command can pass `{{.SelectedPath | quote}}` to a script that takes an explicitly chosen comparison, exports inputs, builds a document and opens a viewer. The flags can both be true for one file. The template supplies neither the focused diff side nor its selected lines or patch. A binding runs on invocation and has no selection-restored or navigation callback. Keep TeX processing external if convenient. Lazygit must supply the actual selection, follow navigation and refresh, and bind the reviewed content to its existing primary action.

## Proposed preview

Offer an opt-in, configurable open-preview action for a single tracked, modified TeX file in hunk mode in the focused Files diff. Show the pane direction, relative path, selected source range and a review revision in lazygit and in the PDF (for example in a header). Preserve configurable navigation and primary-action bindings. Leaving hunk mode or changing to an unsupported selection ends the guided review visibly.

A whole-document latexdiff of both complete endpoints would show all edits in context. To distinguish two edits on one page it would need a separate selection overlay, tied to the correct marked spans even after flattening includes, deletions, macro expansion and pagination. Prototype that correspondence before promising an overlay or precise SyncTeX jumps.

**Start with a whole paper compiled for one selected change.** Every visible latexdiff addition/deletion in this PDF belongs to the selected block. On the same page, moving the selection changes which words carry markup. A label or page jump alone cannot meet this criterion. The two project trees supplied to the renderer depend on the focused pane.

| Focused comparison | Old input | New input |
| --- | --- | --- |
| Unstaged, index → working tree | Complete captured index tree I | Copy of I with just the selected forward patch from I → captured working tree applied. Previously staged edits are common to both inputs. |
| Staged, HEAD → index | Complete captured HEAD tree H | Copy of H with just the selected forward patch from H → captured index applied. Space in this pane retains its existing **unstage** meaning. |

Use the same selected change-line identities, plain diff and patch transform as staging. Build the forward preview patch against the left endpoint even when the eventual action is reverse. Include context as required to apply it. Take the entries of the active worktree's index and pin HEAD by object ID. Materialize the complete base tree in two private directories (for example from a pinned Git tree via a temporary index). Resolve the configured repo-relative main document against each snapshot using `WorktreePath()` as the checkout reference. Preserve paths for section files, bibliography, figures, styles and TikZ inputs. Apply only the captured selection to the second snapshot. An unstaged edit to the main document or a sibling image must never leak in through the build directory or search path.

Expand includes independently from each main document in its own tree, run latexdiff on those expanded inputs, and compile the result in an isolated project layout with the same engine, assets and passes as the paper. Keep auxiliary files and generated PDFs outside the working tree. Missing inputs, unresolved index stages, dependent changes needed for compilation or unsupported file types should give the path and diagnostic and leave the source selection available. Avoid substituting live files to get a successful build.

**Prototype the visual assumption.** Check that two separately flattened inputs yield visible, attributable markup for an included prose replacement and deletion, even on a shared page. A changed macro can affect multiple locations. Show the entire marked document so the reviewer can inspect every occurrence, with page navigation in the viewer. If expansion, a float or a TikZ change makes annotations unreliable, label the result “visual mapping uncertain” and offer clean before/after PDFs from the same two trees for inspection. For a comment-only change or no detectable marks, say “no visible annotation” and show the exact selected source diff. Never infer that the hunk has no effect from the absence of markup. Keep the highlighted source accessible in lazygit in all cases. On failure or ambiguity allow an explicit switch to review the captured source before using Space.

## Keeping Space tied to the review

1. Capture the side, path, selected line identities and contents, full selected-file bytes, index tree identity, relevant HEAD identity and exact patch or whole-file operation. Verify all selected change lines match the plain diff. Today's `ChangeLineIndicesForLines` can skip missing identities and `buildDiffLinesPatch` only rejects zero matches. Positions and a match count alone cannot identify reviewed bytes.
2. On selection or input change invalidate the current review immediately. Render off the UI thread. Tag requests and outputs by revision, ignore late completions and reveal only a completed PDF for the current selection. Require a viewer that can reload the current revision without taking keyboard focus, or explicitly reopen and acknowledge the new revision. Indicate pending/stale state in lazygit and disable guided Space until the current preview or explicitly chosen source review is ready.
3. At Space revalidate the selection, full source and index identities against the review. On mismatch abort without staging, refresh and require review again. Feed the immutable reviewed change to the existing patch machinery. Close the validation/write race with an index transaction. For example, prepare the result on a private copy with the existing Git patch command, then under Git's index lock verify the live preimage before publishing the prepared index atomically. Preserve current index metadata and unrelated entries. Recheck the file before publication. A racing working-tree edit can never contribute bytes to that prepared result. A plain check followed by `StageFile(path)` would re-read the live file. For the last block use the captured blob/mode and expected index entry, or reject unsupported whole-file operations until their semantics are covered.
4. After success invalidate the PDF and use the normal FILES refresh and post-render selection restoration. Request the next preview from the block and side that actually received focus once restoration completes. If only an earlier unstaged block remains it becomes the new review against the updated index. If focus lands on staged changes label the new review HEAD → index and the action Unstage. Clear the preview when there is no eligible selection.

## Acceptance test

The fixture and Git assertions below were exercised in a temporary repository using interactive Git staging to choose Beta. The standalone renderer results below cover PDF appearance. Selection updates and stale-review handling still require TUI integration.

Run this in a fresh shell with Git and Python 3. Use default diff context (three lines) and hunk-mode bindings. The comment lines separate source hunks without adding vertical space on the page.

```sh
unset GIT_DIR GIT_WORK_TREE GIT_INDEX_FILE
trial=$(mktemp -d)
git init -q "$trial/paper"
cd "$trial/paper" || exit 1
mkdir sections
cat > main.tex <<'TEX'
\documentclass{article}
\begin{document}
\input{sections/results}
\end{document}
TEX
python3 - <<'PY'
from pathlib import Path
gap = "% spacer\n" * 10
Path("sections/results.tex").write_text(
    "Baseline old.\n" + gap + "Alpha old.\n" + gap + "Beta old.\n")
PY
git add main.tex sections/results.tex
git -c user.name=Reviewer -c user.email=reviewer@example.org commit -qm baseline
section=sections/results.tex
sed 's/Baseline old/Baseline staged/' "$section" > "$trial/staged"
cp "$trial/staged" "$section"
git add "$section"
sed 's/Beta old/Beta chosen/' "$trial/staged" > "$trial/expected-index"
sed 's/Alpha old/Alpha pending/' "$trial/expected-index" > "$section"
cp "$section" "$trial/before-space"
git diff --cached -- "$section"
git diff -- "$section"
test "$(git diff -U3 -- "$section" | grep -c '^@@')" -eq 2
```

1. Launch the fork in this paper repo. Configure `main.tex` as the root, select `sections/results.tex`, press Enter and focus Unstaged Changes in hunk mode. Open the PDF. Select the second unstaged block (Beta) before staging anything. On the one page, “Baseline staged” and “Alpha old” are plain text. The Beta replacement alone shows deleted “old” and added “chosen”. The source pane highlights the Beta minus/plus pair. Check that selecting Alpha instead moves the markup to Alpha, then return to Beta.
2. With lazygit focused press Space once. Wait for the refreshed selection and PDF. The remaining Alpha block should be selected, Beta chosen should now be plain text, and Alpha should carry the markup. In the original shell check the exact resulting bytes and both deltas.

   ```sh
   git diff --cached -- "$section"     # Baseline staged and Beta chosen
   git diff -- "$section"              # only Alpha pending
   git show ":$section" > "$trial/actual-index"
   cmp "$trial/expected-index" "$trial/actual-index"
   cmp "$trial/before-space" "$section"
   ```

3. Repeat from a fresh fixture. After the Beta preview, change its text at the same line in another shell, then press Space. Require stale-review feedback and identical index trees before/after the key (`git write-tree`). Repeat with an external index change between rendering and Space, capturing the tree *after* the external change. Include the last-block whole-file case and rapid navigation while two renders finish out of order.
4. Exercise staged review with unrelated working-tree edits, a comment-only hunk, a macro used twice, a TikZ change, and a linked worktree. Check the side label, all visible occurrences or the source fallback, and preserved keyboard focus. For implementation testing use a fake renderer/viewer to control completion order and record input trees, plus a real latexdiff/TeX/viewer smoke test for visual attribution. Run `just unit-test`, `just e2e main_view/select_next_change_after_staging` and the new integration test via both `just e2e` and `just e2e-race`. Run `just generate` for new integration tests or keybindings.

## Standalone renderer prototype

Build the command in this fork, then run it from the paper repository after the fixture setup and before pressing Space. It requires Git, latexpand, latexdiff and pdfLaTeX with the packages used by the paper and the latexdiff preamble.

```sh
# In the lazygit checkout
go build -o /tmp/tex-hunk-preview ./cmd/tex-hunk-preview
go test ./cmd/tex-hunk-preview ./pkg/commands/patch

# In the fixture repository
/tmp/tex-hunk-preview -main main.tex -file sections/results.tex -block 2
```

The first output line names a private temporary directory. Inspect `selected.patch`, the complete `before/` and `after/` trees, and `marked.pdf` there. The standalone command numbers adjacent change blocks from one as a stand-in for the pane selection. It resolves the selected block through `patch.ChangeLineIndicesForLines` and the forward patch transform. It checks out the two trees using a temporary index, flattens each main document independently and runs pdfLaTeX twice. Use `-staged` for the HEAD → index comparison. The command keeps its outputs for inspection.

For an included figure, change the radius inside a literal `tikzpicture` environment and select that block. The renderer compares the picture bodies in the flattened documents. A changed picture triggers “Visual mapping uncertain” and produces clean `before.pdf` and `after.pdf` alongside the exact source patch. Macro-driven drawings can change while the environment body stays identical. Use `-before-after` to request this fallback explicitly. The prototype assumes trusted, self-contained projects with regular tracked inputs and a pdfLaTeX build. Bibliography tools, externalized graphics and interactive viewer synchronization remain future work.


### Verified results

With latexdiff 1.3.2 and pdfLaTeX, both Beta snapshots matched the fixture byte for byte (`before/sections/results.tex` matched `$trial/staged` and the after version matched `$trial/expected-index`). Both the live index file and working-tree section retained their original bytes after rendering.

Poppler reported one page. Its black text read “Baseline staged. Alpha old. Beta”, followed by red “old” and blue “chosen” with latexdiff's underline. Repeating with block 1 moved the markup to Alpha and restored plain “Beta old”. Staged review marked only the previously staged Baseline replacement. To repeat the Beta checks, set `preview` to the directory printed by the block 2 run:

```sh
cmp "$trial/staged" "$preview/before/sections/results.tex"
cmp "$trial/expected-index" "$preview/after/sections/results.tex"
pdfinfo "$preview/marked.pdf"
pdftohtml -xml -i -stdout "$preview/marked.pdf"
```

For a circle in an included `diagram.tex`, changing the radius from 1 cm to 2 cm made latexdiff comment out the entire original picture. The fallback preserved the radius change in `selected.patch` and compiled both original documents. At 72 dpi the circle occupied 57 × 57 pixels before and 114 × 114 after.
