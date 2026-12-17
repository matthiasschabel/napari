# Production fork branch inventory

**Status:** Active
**Last updated:** 2026-12-16
**Scope:** napari integration, upstream topic branches, compositional experiments, and pirana consumers

## Context

Integration includes upstream main through 4e2f67109, merged 2026-12-16; see the sync check below. A merged PR is not a reason to revert its old merge: inspect the remaining source delta. Retire a compatibility path when its fix is present in every supported consumer profile.

## Current Decision

Production assembly: `integration`. Experimental synchronization flows one way through `compositional-core` to `explore/compositional-data-model`. See [the model boundary](compositional_model_boundary.md).

Pirana viewer's stock floor is 0.10.0 (raised from 0.9.2 on 2026-11-03, which retired its key auto-repeat probe for #9361; from 0.9.1 on 2026-10-19; from 0.9.0rc1 on 2026-09-26). #9257 and #9364 were already in 0.9.1, so its fork-only autorepeat probe and private Vectors mode subscription are retired; #9396 is in 0.9.2, so its explicit direct-mode resynchronization is retired too. The appended-vector-color workaround addresses a separate unresolved API gap. The independent pirana-colormap package may still support napari 0.8.

The integration keeps its layer-list held-Delete suppression for now: it prevents repeated Delete
from walking the selection and removing unrelated layers. Pirana-specific right-click vertex
rollback has been removed because Pirana owns Backspace rollback and uses right-click for its ROI
context menu.

### Open upstream PRs: retain

| PR | Branch | Purpose |
|---|---|---|
| [#9442](https://github.com/napari/napari/pull/9442) | `feature/dims-axis-lock` | Model-only per-axis lock (split 2026-09-24 at a maintainer's request). Not the owner-lock API integration ships. |
| [#9568](https://github.com/napari/napari/pull/9568) | `feature/dims-axis-lock-gui` | Padlock UI for #9442; stacked on it. |
| [#9468](https://github.com/napari/napari/pull/9468) | `feature/monospace-status-readouts` | Retain pending upstream review; preserve production adaptations. |
| [#9645](https://github.com/napari/napari/pull/9645) | `fix/tnum-keep-class-fonts` | Integration carries the PR head (`ddee96e16`) since 2026-10-06: app-level `tnum` through `QGuiApplication.setFont` plus Qt's per-class fonts. |
| [#9326](https://github.com/napari/napari/pull/9326) | `feature/playback-cycle-time` | Retain pending upstream review; preserve production adaptations. |
| [#9275](https://github.com/napari/napari/pull/9275) | `feature/shapes-drawing-state` | Retain pending upstream review; preserve production adaptations. |
| [#9335](https://github.com/napari/napari/pull/9335) | `feature/vectors-feature-color-mapping-controls` | Retain pending upstream review; preserve production adaptations. |
| [#9462](https://github.com/napari/napari/pull/9462) | `fix/dock-widget-size-policy` | Integration carries the PR head verbatim again since 2026-10-04 (it was lost when #9484's revert merged in via e33f37a6a). The dock file differs from the PR head only by #9532's minimum-shrink carry. |
| [#9419](https://github.com/napari/napari/pull/9419) | `perf/shapes-staged-creation` | Retain pending upstream review; preserve production adaptations. |
| [#9561](https://github.com/napari/napari/pull/9561) | `fix/nan-color-fast-math` | NaN `nan_color` stopgap; superseded by vispy#2796 once napari's minimum vispy includes it. |
| [#9562](https://github.com/napari/napari/pull/9562) | `fix/shapes-finish-drawing-emit-order` | Clear `_is_creating` before `_finish_drawing` emits. |
| [#9563](https://github.com/napari/napari/pull/9563) | `feature/shapes-added-event-indices` | ADDED indices counted from the end, like Points; stacked on #9562. Differs from integration, see below. |
| [#9700](https://github.com/napari/napari/pull/9700) | `fix/shapes-lasso-repeated-closing-vertex` | A polygon drawn back onto its first vertex stored it twice. Integration carries it by cherry-pick (2026-10-12). |
| [#9636](https://github.com/napari/napari/pull/9636) | `feature/shapes-draw-pause` | Pause an in-progress Shapes draw on a slice or axes change. Not carried in integration; see `shapes_draw_pause_plan.md`. |
| [#9638](https://github.com/napari/napari/pull/9638) | `feature/shapes-draw-anchor` | Let a Shapes draw continue on other slices, anchored to its origin slice; stacked on #9636 (at `ea2b27e0b`). Not carried in integration. |
| [#9862](https://github.com/napari/napari/pull/9862) | `fix/native-close-window-leak` | A window closed with the title-bar button, Cmd-W or Cmd-Q now runs `Window._teardown()` (theme disconnects, `QtViewer.close()`, drops `_qt_window`) from the accepted Close in `_QtMainWindow.event()`, so the `Viewer` is released. Before, only `Window.close()` cleaned up. The teardown sits in `event()` rather than `closeEvent` so tests that call `closeEvent` with a mocked event (`test_title_bar_close_with_task_status_asks_once` from `fix/close-paths-task-status`) do not tear down a window Qt never closes.  Merged into integration 2026-11-05 (`0c63da14d`, `6040bc60e`). Pirana keeps `NapariCaps.release_window_globals` until this ships in a release it pins to. Left for a follow-up: `_disconnect_theme` disconnects a new lambda for `theme.events.canvas`, which only keeps the small `Window` object alive now. |
| [#9863](https://github.com/napari/napari/pull/9863) | `fix/close-paths-task-status` | Menu Close and Exit show the pending task status that the title-bar close already showed (closes #9200). Merged into integration 2026-11-05 and again 2026-11-08 (see that sync check); the fork tip `4b8217a56` adds no patch integration lacks. Overlaps #9862 in `_QtMainWindow.closeEvent`: whichever lands second needs a rebase. `feature/task-status-public-quit` is stacked on it. |
| [#10005](https://github.com/napari/napari/pull/10005) | `fix/quit-without-viewer` | Exit (Cmd+Q) after the last viewer closed raised `TypeError` (no `Window` to inject into `_close_app`; app-model parents the action to the `QApplication`, so it outlives every window). With no window it now calls `quit_app()`. Stacked on #9862. Merged into integration 2026-12-07 (`b45f2c669`, then `a6e32eb3d` for the rebased head). Preferences (Cmd+,) raised the same error and now does nothing with no window (`e66ee0ca1`, cherry-picked 2026-12-16 as `4681ff55e`). |
| [#10038](https://github.com/napari/napari/pull/10038) (draft) | `fix/layer-removal-gl-context` | Layer removal flushes queued graphics commands in the owning canvas’s OpenGL context. [Fork PR #1](https://github.com/matthiasschabel/napari/pull/1) carries `9cd482d14` as `4ee2a5cbd` on `e15321364`, merged into integration on 2026-12-15 (`82aabaffd`). |

### Lasso branch, PR not yet opened: retain

Cut from upstream main and cherry-picked onto integration on 2026-10-12. Together with #9699 (merged) and #9700 above, it replaces `feature/shapes-preserve-lasso-vertices` and the lasso finishing changes in 4a5a842d2.

| Branch | Purpose |
|---|---|
| `feature/shapes-lasso-vertex-retention` | Per-layer `lasso_rdp_epsilon` (0 keeps every vertex) for #9412, replacing the boolean `preserve_lasso_vertices`. Waits on a maintainer reply in #9412. |

### Close-path branch, no PR: retain

| Branch | Purpose |
|---|---|
| `feature/task-status-public-quit` | Stacked on #9863 at `356f77a1f`, merged into integration 2026-11-05. Makes `Window.register_task_status`/`update_task_status` public (`74296422a`) and lists every window's pending tasks in the quit confirmation (`3d06eda2b`). `fee308cea` adds `Window.CLOSE_TASK_STATUS_VERSION`, the fork contract integrations feature-detect; it is fork only, so a PR needs a branch without it. Whether to propose the other two commits upstream once #9863 lands is undecided. |

### Upstream PRs that differ from integration

When these merge, reconcile the integration delta rather than simply dropping it:

- #9563 reports ADDED `data_indices` counted from the end (`(-2, -1)`), matching `Points.add`. Integration reports positive indices (`(2, 3)`). Pirana is indifferent: its ROI controller ignores ADDED indices and normalizes negative indices for other actions (checked 2026-09-26), so take whichever form upstream accepts.
- #9442/#9568 add `Dims.axis_locked`, which is separate from integration's owner-lock API that pirana consumes.

### Sync check (2026-12-16)

Merged upstream/main 4e2f67109 into integration with `--no-ff` (`1ff118e4d`): 25 commits since e15321364, among them #10017 (continuous auto-contrast computed once per slice), #9946 (Shapes mesh corruption when rotate/flip changes the vertex count), #10026 (crosshair line thickness), #9939 (notification text clipping) and #10020 (deprecated-property warnings in `EventedModel`). #9328 landed (`0c4133fa5`) and left the retain table; its branch was deleted at the merged head `03073bb07`.

- Conflict: `qt_dims_slider.py` and `test_qt_dims_slider.py`. Integration already carried all of #9328, beside its own #9326 cycle-time and axis-lock code, so integration's side was kept.
- #9862's review change to its leak test (`2f62e13f1`) was cherry-picked as `b1eea2b90`.
- The pirana pins were not touched. The `pyproject.toml` change may make `tools/napari_pin.py check` report the consumer locks stale until the pin is advanced.
- The `.venv` had `npe2` 0.9.0 although napari requires `>=0.10.0`, which failed the plugin-widget tests; it is now 0.10.2.
- Tests (macOS, integration `.venv`, PyQt6, `KMP_DUPLICATE_LIB_OK=TRUE NUMBA_THREADING_LAYER=workqueue`): `_qt`, `_vispy/_tests`, `components`, `layers/{shapes,image,base,utils}`, `utils/events`, `utils/_tests`, `plugins`, `test_view_layers.py`, `test_viewer.py` and `test_with_screenshot.py`. Seven failures remain, the same seven as before the merge: four `test_value_3d` cases and the three Points `test_emitting_data_doesnt_change_*`. The full suite and pirana-gui's fork suites were not run.

### Sync check (2026-12-07)

Merged upstream/main e15321364 into integration with `--no-ff` (`f63478355`): 10 commits since aebf160b8, among them #9709 (alternating Points colors with `face_color` on an empty layer), #9947 (no extra `current_step` event on a Dims step), #9933 (nested slice deletion in `NestableEventedList`), type hints in `viewer.py`, `transforms.py` and `migrations.py`, and `[tool.uv] required-version = ">=0.13.4"`. No carried PR landed.

- Conflict: `viewer.py`. Upstream (#9677) typed the class attributes (`_window: Window` with no `None` default, an unquoted `WeakSet[Viewer]`) and documented `show_welcome_screen`; integration adds the `closing` event docs and `_closing_emitted`/`_emitting_closing`. Both kept, in upstream's spelling.
- The changed `pyproject.toml` makes `tools/napari_pin.py check` report the three consumer locks stale until the pin is advanced.
- Tests (macOS, integration `.venv`, PyQt6, `KMP_DUPLICATE_LIB_OK=TRUE NUMBA_THREADING_LAYER=workqueue`): the 5 test files the merge changed plus `test_qt_dims.py`, `test_qt_dims_2.py`, `test_qt_scrollbar.py`, `components/_tests`, `_vispy/_tests`, `layers/base/_tests`, `test_qt_window.py`, `test_qt_viewer.py`, `test_file_menu.py`, `test_viewer_leaking_layers.py` and `_tests/test_viewer.py`: 1761 collected, 3 failed (the three Points `test_emitting_data_doesnt_change_*` failures recorded on 2026-11-16), 49 skipped. pirana-gui's pirana-viewer, pirana-data-browser and pirana-explorer suites on this integration: 4440 passed, 7 skipped. The full napari suite was not run.

### Sync check (2026-12-03)

Merged upstream/main aebf160b8 into integration with `--no-ff` (`39b18de4d`): 59 commits since 500295d2b, among them #9985 (exclude Qt 6.11.3 and 6.12.0, which break sliders), #9871 (`Notification` via `_QtMainWindow`), #9935 (closing notifications), #9799 (overlay draws for new viewboxes), #9584 (paths leaving their plane rasterized as nD lines), #9469 (batched Labels paint stamps) and #9922 (`[tool.uv]` forcing numpy wheels). No carried PR landed; every PR in the retain table, and #9863, is still open upstream.

- Conflict: `pyproject.toml`, integration's `[tool.setuptools_scm.tag]` beside upstream's new `[tool.uv]`; both kept.
- Conflict: `_qt/widgets/qt_dims.py`. Upstream (in #9932) moved `self.stop()` from the end of `_update_nsliders` to its start, so the animation thread is joined before the sliders it weakly references are removed. Taken as upstream has it; integration's trailing `_on_navigation_lock()` stays after `_on_last_used_changed()`.
- Tests (macOS, integration `.venv`, PyQt6, `KMP_DUPLICATE_LIB_OK=TRUE NUMBA_THREADING_LAYER=workqueue`): the 12 test files the merge changed plus `test_qt_dims.py`, `test_qt_dims_2.py`, `components/_tests`, `_vispy/_tests`, `layers/base/_tests`, `test_qt_window.py` and `test_qt_viewer.py`: 1702 passed, 69 skipped. `_tests/test_viewer.py`: 139 passed, 2 skipped, 1 xfailed, 3 failed, the same three Points `test_emitting_data_doesnt_change_*` failures recorded on 2026-11-16. The full suite was not run.
- The fork's `main` was fast-forwarded to aebf160b8, and the upstream tags v0.10.0a0 through v0.10.1rc2 were pushed to the fork, so fork builds now derive `0.10.1rc3.devN`.

### Sync check (2026-11-16)

Merged upstream/main 500295d2b into integration with `--no-ff` (`ea3ada7d5`): 24 commits since 906a64564, among them #9870 (skip the canvas cleanup when closing the viewer), #9885 (abort when closing a playing `QtDims`), #9855 (`dims_displayed` overlay), #9686 (layers from Future results on the main thread) and #9701 (deprecated-property detection in `EventedModel`). No carried PR landed; every PR in the retain table is still open upstream.

- Conflict: `_vispy/canvas.py`, two hunks from #9202's type hints. `_update_layer_overlays` takes upstream's `self._overlay_callbacks[layer]` (the dict is filled and cleared at the same places on both sides) and keeps integration's `update_child_transforms`; `enable_dims_play` takes upstream's `*args: Any` below integration's `_update_viewbox_layer`/`_prepare_viewbox_layers`.
- Tests (macOS, integration `.venv`): the 16 test files the merge changed plus `_tests/test_viewer.py`, `layers/base/_tests`, `components/_tests`, `_vispy/_tests`, `test_qt_window.py` and `test_qt_viewer.py`: 1416 passed, 49 skipped, 4 xfailed, 3 failed. The failures are the three `test_emitting_data_doesnt_change_*` tests for Points in `_tests/test_viewer.py`; they fail the same way on pre-merge integration (`9cd94a522`): `VispyPointsLayer._on_coordinates_change` reads `event.action`, which a bare `layer.events.data(value=...)` event does not carry. Not fixed here. ruff is not installed in the `.venv` and was not run; the full suite and pirana-gui's fork suites were not run.
- The fork's `main` was not moved; it is 24 behind upstream/main.

### Sync check (2026-11-08)

The close-path topics gained commits on 2026-11-05/06 after their merge into integration. Merged with `--no-ff`: `feature/viewer-closing-event` (`a42ebcd37`, closing handlers isolated, real close paths tested), `fix/close-paths-task-status` (`356f77a1f` + pre-commit `c9140d966`, tests use the file's `patch`/`MagicMock` pattern), and `feature/task-status-public-quit` (`7a3316894`).

- Conflict: `test_qt_window.py`, the two Exit task-status tests. Integration still had the `_fake_close_dialog` monkeypatch version; both later commits moved to `patch('napari._qt.qt_main_window.ConfirmCloseDialog')`, so the branch side was taken. The file now equals the branch tip plus integration's two `_shutdown_open_windows` tests.
- No upstream merge; upstream/main is 906a64564, not yet merged. The fork's `main` was fast-forwarded to it.
- Every other topic is either carried in adapted form or excluded on purpose, as the tables above record; none was merged.
- Tests (Linux, PyQt6, offscreen with `DISPLAY` unset; this host has no OpenGL, so rendering tests fail or segfault): `-k "close or closing or task_status or exit or shutdown or quit"` over `test_qt_window.py` and `test_viewer.py`, 17 passed. ruff check and format clean on the touched files. The full files and pirana-gui's fork suites were not run.
- Local only: not pushed, no tag; pins unchanged.

### Sync check (2026-11-04)

Merged upstream/main 1861293dc into integration with `--no-ff` (`eea63e9`): #9591 (boolean values in `EnumSchemaWidget`) and #9844 (constraint bumps). No carried PR landed; all PRs in the retain table are still open upstream, with their branches on the fork. #9636 and #9638, open but missing from the table, were added to it.

- Conflict: `test_preferences_dialog.py`, where upstream's `test_bool_enum_widget` and integration's `test_playback_rate_mode_rows` (#9326) were added at the same place; both kept.
- Tests: the merge was made on a host whose glibc 2.23 cannot install current numpy/Qt wheels, so it was pushed untested and verified afterwards on macOS (integration `.venv`): `test_preferences_dialog.py` 19 passed, 3 skipped; `_qt settings` 1112 passed, 66 skipped, with the one failure the known-flaky `test_tour_escape_closes_regardless_of_focus`, which passes alone.
- Branches of the PRs that landed in the 2026-11-03 sync are already gone from the fork; no deletion candidates remain.
- Retained by the tag `mcslab-gui-eea63e99`. Pins are unchanged at `4c997ccab`.

### Sync check (2026-11-03)

Merged upstream/main 8ad9a217b (v0.10.0 plus three commits) into integration with `--no-ff`. Landed upstream and removed from the retain table: #9361, #9532, #9418, #9564, #9565, #9696, #9699 (all in v0.10.0); #9637 and #9441 had also landed. Their branches are now deletion candidates under the branch-cleanup rule; none was deleted.

- Conflicts: `test_app.py` imports (upstream moved `QAction`/`QShortcut` to `QtGui` with the PyQt5 drop; integration's `QFontMetricsF` kept); `qt_dims_slider.py` (upstream's `reverse_check.toggled` plus integration's #9326 unit/reset connections); `qt_viewer_dock_widget.py` (integration's #9462 `_wants_vertical_space` kept over upstream's inline exemption set, so dock behavior pirana sees is unchanged; whether to keep carrying #9462 is open).
- Tests (`_qt components layers settings _vispy utils`, PyQt6): the failure set equals pre-merge 8642a31af's except the known-flaky `test_tour_escape_closes_regardless_of_focus`, which passes alone. Pre-existing on both: `test_value_3d` (four cases), `test_plugin_single_widget_menu`, and order-dependent plugin-widget failures.
- Local environment, not the merge: torch and PartSegCore both load libomp and abort labels rendering (`OMP: Error #15`), and numba's default threading layer then deadlocks in `test_direct_label_colormap_simple[numba]`. Run with `KMP_DUPLICATE_LIB_OK=TRUE NUMBA_THREADING_LAYER=workqueue QT_API=pyqt6`.
- Pins are unchanged at `4c997ccab`; the merge commit is local until a retention tag is published.

### Sync check (2026-10-11)

Worktree and PR-branch maintenance against upstream/main d6a4ccb8; no new upstream merge.

Fourth pass the same day: the compositional data model returned to integration (`4679d2ef6`,
merging compositional-core `ed3c22d66`; conditions and verification in
[the model boundary](compositional_model_boundary.md)). `compositional-core` and
`explore/compositional-data-model` are archived at `refs/archive/2026-10-11/` and the one-way
sync is retired. Pending for the user: `git branch -D compositional-core
explore/compositional-data-model` and `git worktree remove ../napari-compositional-core
../napari-compositional-model`. The `.gitignore` now tracks `docs/dev` (the model's notes) and
ignores `docs/dev/handoffs/`.
Verification on the integration `.venv` after the merge: layer slicer, QtViewer and canvas
suites 95 passed, 23 skipped; model and overlay suites in the model boundary note.

- The 2026-10-09 entry below overstated the local cleanup. The 15 fork branches were deleted, but `refs/archive/2026-10-09/*` had not been created, and three local branches survived: `fix/shapes-remove-selected-mid-draw` and `agent/tabular-numerals-window-scope` (each with a worktree) and `fix/shapes-slice-key-rounding` (two commits behind its merged head). The archive refs now exist, fetched from `refs/pull/<N>/head` and matching the table's tips. Stale `origin/*` tracking refs for the 15 were pruned. Deleting the three local branches and two worktrees is still pending.
- Four open PRs were `CONFLICTING` on GitHub. Three were rebased locally onto upstream/main and are unpushed, so the fork and the PR still show the old heads: #9532 (`55a611e1d` → `6a1af8aab`, test-file conflict only, 13 passed), #9468 (`6e0b48f20` → `58f157c0e`, four commits collapse to one because the three were #9407's; byte-identical to integration in `qt_viewer_status_bar.py` and `test_app.py`; 35 passed, 4 skipped; the "Depends on #9407" line in the PR body is stale), #9335 (`afba63854` → `479f21827`, its #9396 commit dropped as merged; 150 passed, 2 skipped; its "Depends on #9396" line is stale; the dynamic-controls gap in [the controls decision](vectors_color_mapping_controls.md) was closed the same day by a second commit, `9b9ae089e`, so the hold on force-pushing is lifted; push awaits the user).
- #9639 (`fix/shapes-rectangle-slice-key`) is superseded on upstream main: #9580 (`084f2f651`) routes `Rectangle` through `_slice_key_of`, and #9639's regression test passes against upstream's `rectangle.py` unchanged and fails when `_slice_key_of` truncates. Close the PR. The 2026-10-09 bullet on #9394 credits the `Rectangle` change to the wrong PR; it was #9580, building on #9394.
- #9643 (`feature/tabular-numerals-host-app`) was closed unmerged by agreement that host-application font customization needs an architectural change first; the branch is not in integration. Archive candidate.
- `feature/playback-rate-mode-preferences-row` has no PR; it is one commit stacked on #9326 and waits for it.
- Three worktrees under `napari-feat/` hold branches with no PR whose tips are already in integration: `colormap-inf-colors`, `gpu-exceptional-colors`, `gl-exceptional-probe`. They are redundant unless more work is planned on them.
- `napari-restore-defaults` moved to `napari-feat/settings-reset-announces` (#9328). The compositional branches took integration the same day; see [the model boundary](compositional_model_boundary.md).

Second pass the same day, plan-reviewed by Codex (gpt-6-astra, medium) under collaborative refinement; all four findings accepted (lease-protected fork deletion, an explicit retained category, per-note status judgment, bootstrap-level ruff).

- The six `perf/*` branches (`keep-extent-cache-across-slices`, `layer-scaling-benchmarks`, `mesh-shader-reuse`, `points-vectors-hide-empty-subvisuals`, `points-viewport-culling`, `scalar-field-transform-reuse`) are all landed in integration: every production hunk is present line for line, and the only differences are integration's later evolution (the `qt_viewer.py` `extent=False` call now carries a comment; `vectors.py` imports changed; the Mesh-based Vectors test in `mesh-shader-reuse` was replaced when integration moved to `VectorsVisual`). Reverse-apply failed for all six only because of that context drift. Archived at `refs/archive/2026-10-11/<branch>`; local deletion pending (see below).
- `feature/custom-mode-cursors`, `feature/shapes-preserve-lasso-vertices` (since superseded by the lasso branches above), `fix/dims-lock-active-axis` are ancestors of integration with no PR. Archived at `refs/archive/2026-10-11/<branch>`; local deletion pending.
- Fork-only branches of closed PRs `feature/dims-point-transition` (#9439), `feature/shapes-highlight-slice-gate` (#9248), `fix/item-view-delete-autorepeat` (#9366): live fork tips confirmed equal to `refs/pull/<N>/head` by `git ls-remote`; archived at `refs/archive/2026-10-11/<branch>`; fork deletion pending, to be done with `git push --force-with-lease=refs/heads/<branch>:<archived sha> origin :refs/heads/<branch>` so a tip that moved after archiving refuses.
- Retained pending a decision or dependency, not candidates for deletion: `feature/playback-rate-mode-preferences-row` (one commit stacked on #9326, no PR yet), `feature/tabular-numerals-host-app` (#9643 closed; archive candidate), and the three no-PR worktrees whose tips are in integration (`colormap-inf-colors`, `gpu-exceptional-colors`, `gl-exceptional-probe`).
- Docs: `zulip_shapes_slicing_draft.md` and `shapes_projection_mode_issue_draft.md` set to Deferred pending "post or drop"; `napari-performance-analysis.md` set to Deferred with its P0/P1 landing recorded; `upstreaming_handoff_notes.md` moved out of tracked docs into the gitignored `docs/dev/handoffs/` (its open PR threads are tracked in this inventory; its orientation-labels thread closed with #9571/#9572). The draw-pause family notes stay Active while #9636, #9637 and #9638 are open.
- Environment: `tools/integration/bootstrap.sh` now installs `ruff` into `.venv`; the README records that `-p no:napari` cannot be used in-tree and that only the data-model suite needs Python 3.13.
- Later the same day the user ran the pending deletions, and the following were done on request: `feature/tabular-numerals-host-app` archived at `refs/archive/2026-10-11/` and deleted locally and on the fork (lease on `a31e5892a`); the three no-PR worktrees `colormap-inf-colors`, `gpu-exceptional-colors`, `gl-exceptional-probe` removed and their branches archived and deleted; #9639 closed by the user as superseded by #9580; `zulip_shapes_slicing_draft.md` dropped; `shapes_slice_change_proposal.md` marked Superseded by #9636/#9638; the projection-mode draft filed as [#9688](https://github.com/napari/napari/issues/9688) (feature request: a Shapes projection mode so thick slicing reaches shapes, the direction brisvag pointed to when closing #8708). The `feature` label could not be applied without push access.
- Pending local deletions as originally recorded (now done):

```
cd ~/GitHub/napari
git branch -D perf/keep-extent-cache-across-slices perf/layer-scaling-benchmarks perf/mesh-shader-reuse perf/points-vectors-hide-empty-subvisuals perf/points-viewport-culling perf/scalar-field-transform-reuse feature/custom-mode-cursors feature/shapes-preserve-lasso-vertices fix/dims-lock-active-axis
for b in feature/dims-point-transition feature/shapes-highlight-slice-gate fix/item-view-delete-autorepeat; do git push --force-with-lease=refs/heads/$b:$(git rev-parse refs/archive/2026-10-11/$b) origin :refs/heads/$b; done
```

### Sync check (2026-10-09)

Merged upstream/main (d6a4ccb8) into integration. Three carried PRs had landed upstream, and the conflicts were reconciled as follows:

- #9407 landed as one `use_tabular_numerals(self)` call on `ViewerStatusBar`. Integration takes it in place of its pre-merge per-label loop, keeps #9645's per-class-font handling in `use_tabular_numerals`, and still applies #9468's fixed-pitch font to the status and coordinate readouts.
- #9441: upstream shifts `_moving_value` inside `remove()`. Integration's `remove()` finishes the draw before deleting (fc7b0d0a), so the shifted index is normally already cleared, and the local out-of-range guard in `_finish_drawing` was dropped as redundant. Upstream's new test was adapted twice: it sets up the in-progress shape with `edit_staged` (#9419's staging), and it asserts that an ADDED event was emitted rather than that it came last, because integration emits ADDED before REMOVING.
- #9394: upstream's `Shape._slice_key_of` replaces the local `np.round` in `Rectangle`; the behavior is the same.

Upstream #9493 removed `VispyBaseLayer._on_camera_move`, so integration's camera `angles` connection in `VispyCanvas` was dropped. The venv needed `pip install -e .` again for `napari-resources`.

Fork branches for 15 merged PRs were deleted on 2026-10-09 after their tips were confirmed to match the merged PR heads. No local branches or worktrees remained. Tips are kept at `refs/archive/2026-10-09/<branch>` (local only) and at `refs/pull/<N>/head` upstream:

| PR | Branch | Tip |
|---|---|---|
| #9441 | `fix/shapes-remove-selected-mid-draw` | `d53b8620b` |
| #9440 | `fix/playback-debounce-noop-frame` | `be84fe839` |
| #9407 | `agent/tabular-numerals-window-scope` | `7f8803fb8` |
| #9396 | `fix/vectors-emit-mode-on-color-setter` | `d4d85ab2c` |
| #9394 | `fix/shapes-slice-key-rounding` | `f0e10214a` |
| #9373 | `fix/nan-colormap-nan-color` | `562b040bb` |
| #9367 | `agent/stop-status-thread-at-exit` | `078dbe9e0` |
| #9364 | `fix/vectors-controls-signal-wiring` | `58226759f` |
| #9353 | `fix/vectors-color-mode-render-refresh` | `45b85193b` |
| #9334 | `fix/cycle-mode-default-color-cycle` | `e9e85f981` |
| #9333 | `fix/vectors-edge-color-mode-direct` | `e8fb86946` |
| #9327 | `fix/playback-popup-return-close` | `b816fcc36` |
| #9257 | `fix/nav-key-autorepeat` | `872a15586` |
| #9255 | `feature/active-slider-current-color` | `028970940` |
| #9254 | `feature/dim-slider-minimum-width` | `569bd0fe5` |

The 2026-08-15 upstream merge (1071b2a9) had dropped #9290's `_viewer_tour` initialization from `qt_main_window.py`, which broke Help > tour; restored in b0969b72. An audit of every upstream merge into integration found no other lost upstream lines.

### Sync check (2026-09-26)

Integration contains `upstream/main` (4b1f6dd77). Each open-PR and perf branch outside integration's history had its own changed tests run against integration. #9361 was the only feature missing. Its earlier generation (`b0850becc`, opt-in model kept) was merged first, then reverted the same day in favour of the PR head (`73d1181fb`, repeat by default); see the table above. QA review of the PR-head merge on 2026-09-26: ruff clean; utils, action-manager and events tests 294 passed; labels, layer-utils and viewer key-binding tests 95 passed. pirana-gui against this tip first failed one GUI test (`test_a_held_page_key_fires_once`, which pinned the opt-in model); pirana-gui bcbdba1 fix: the test is split by policy and the page keys follow napari's repeat policy, after which the fork lane passes 4126 GUI tests. The fork environment needed a re-sync for the new `napari-resources` dependency. The remaining failures are the known generation differences:

- ADDED indices: upstream's `test_polygons` expects `(-1,)` from `add_polygons`; integration reports `(0,)`. This fails the branches for #9275, #9563 and #9564 that carry upstream's test file.
- #9561's `decode_nan_sentinel` is superseded by integration's `decode_sentinels` (`gpu-exceptional-colors`).
- #9442/#9568, as listed above. (#9565 was one until integration adopted the PR on 2026-09-27.)
- `perf/keep-extent-cache-across-slices` and `perf/mesh-shader-reuse` test a `Mesh`-based Vectors node; integration draws Vectors with `VectorsVisual`.
- `feature/dims-lock-flash`, `feature/dims-navigation-lock` and `feature/dims-nav-lock-draw-exempt` are earlier generations of integration's owner-lock API and were not retested.

`feature/direction-labels` was deleted locally and on the fork on 2026-09-26; its tip `bd501244b` is kept at `refs/archive/2026-09-26/feature/direction-labels` (local only). `feature/direction-edge-labels` (PR #9572, declined) followed on 2026-09-27: branch, fork branch and worktree deleted, tip `0990782b4` kept at `refs/archive/2026-09-27/feature/direction-edge-labels` (local only) and at `refs/pull/9572/head` upstream. Branches cut from integration before 2026-09-25 (`feature/gpu-exceptional-colors`, `dev/gl-exceptional-probe`, `fix/dims-lock-active-axis`, `feature/dims-lock-flash`) still carry the removed overlay until they next take integration. The compositional branches took integration on 2026-10-11 and no longer carry it.

### Related vispy work

- vispy#2796: a NaN test that fast-math compilers cannot fold (`gl_DepthRange.far`). Fixes napari #8056 at the source.
- vispy#2795: fixes `ImageVisual.bad_color`, which has raised since vispy#2663; `test_image_nan` needs it.
- vispy#2798 (issue): CPU-scaled NaN renders a driver-dependent color.

### Other production changes: retain

- Navigation owner locks, draw exemptions, and active-axis recovery remain consumed by pirana. The fork's `DirectionLabelsOverlay` and `viewer.direction_labels` were removed on 2026-09-25 (pirana never used them). The `direction_edge_labels` helper was removed on 2026-09-27 after upstream declined it (#9571, #9572) as plugin territory; pirana now maps the labels itself in `pirana.viewer._orientation`. Open #9442 does not replace the owner-lock API; do not delete it based on that proposal.
- Shapes drawing-event order, scalar shape-type assignment, per-layer lasso RDP epsilon, and custom cursors remain production features/fixes.
- Exceptional GPU colors, infinity colormap fields, NaN handling, and the selector hook remain used by pirana's colormap workflow.
- Rendering optimizations (extent/transform/shader reuse, empty subvisual suppression, viewport culling) remain separate production patches with measured evidence. No new rendering redesign is part of this maintenance pass.
- #9335 is retained and complete for both control trees; the `edge_` rename it may trigger is a separate PR gated on maintainer feedback. See [the controls decision](vectors_color_mapping_controls.md). Do not invent a public Vectors API rename during cleanup.

### Archived work

[The archive manifest](branch_rationalization_archive.json) records exact branch tips, reasons, and restore refs before branch removal. Archive refs live in the primary clone, not the temporary worktrees. They are local-only; no experimental history is newly published to the public fork. Restore with `git branch <name> refs/archive/2026-09-19/<name>`.

On 2026-10-13 the archive was pruned and backed up. 45 refs whose commits are held elsewhere were deleted: 27 at upstream `refs/pull/<N>/head`, 13 on an `origin` or `private` branch, 5 patch-equivalent in integration. Their names and SHAs are in `.git/archive-refs-deleted-2026-10-13.txt`. The 15 that remain hold commits found nowhere else, and each was pushed to the private repo (remote `private`) at the same `refs/archive/...` name. They are still not on the public fork. Each tip carries a `git notes` entry saying so, which `git log` shows. Before deleting one locally, confirm the copy with `git ls-remote private <ref>`. On another clone, fetch them with `git fetch private 'refs/archive/*:refs/archive/*' 'refs/notes/commits:refs/notes/commits'`. `refs/archive/2026-09-19/wip/roi-hole-overlays` had gone missing earlier with no record and was restored that day from the unreachable commit.

Open PR branches and public dependency-retention tags are preserved. Merged branches are checked by landed code and regression tests; rejected prototypes are archived as unique history, never described as merged.

## Alternatives Considered

- Rebuild integration from a hand-selected manifest: rejected because it risks losing production fixes.
- Publish archive tags publicly: rejected for mixed historical/experimental content. Durable local refs retain the work without publishing it.
- Delete all branches whose PR closed: rejected; a closure can mean a still-needed downstream policy or a superseded design.

## Deferred Work

The owner-lock API remains until pirana migrates safely. The Vectors dynamic-controls gap remains an explicit upstream design task.

The held-Delete suppression remains in the integration pending a separate ROI deletion-protection
design. A future change may map Pirana's logical ROI lock to napari's `LayerLock.DELETION`, but it
must preserve `layer.editable`, define how the napari lock action synchronizes with the ROI panel,
and test layer-list notifications, selection restoration, direct controller deletion, and
undo/redo. Do not remove the global suppression as part of that work.

## Next Steps

After each upstream merge, inspect its integration delta, update the consumer compatibility boundary, run the relevant stock/fork tests, and retire the landed topic. Keep this inventory current rather than opening another competing assembly branch.

Pins (2026-11-08): pirana-gui, pirana-lab and ohsu-projects name the fork as `@integration` and their `uv.lock`s pin the commit (`b08cafcab` on 2026-11-08). `integration` is pushed to the fork, which blocks its force-push and deletion, so every pinned commit stays reachable; the `mcslab-gui-*` tags remain for older pins. Advance with pirana-gui's `tools/napari_pin.py bump --execute` after pushing `integration`; its workflow is `docs/gui/dev/napari/fork_integration_workflow.md`.
