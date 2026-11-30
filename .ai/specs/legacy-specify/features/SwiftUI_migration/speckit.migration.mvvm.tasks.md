# SwiftCinemas MVVM migration tasks

**Status:** T0-T9 implementation/static review complete; T10 user runtime acceptance confirmed on 2026-10-21.
**Application approval:** user: "okay. pls do the implementation based on the documents".
Exactly 35 application files implemented; only these three working docs additionally
updated. Checks/results, baseline paths and explicit limits are in the plan's execution record.
No agent-run build, preflight, module typecheck or automated/runtime tests were run.
The user subsequently confirmed successful runtime testing.

[Plan and evidence](speckit.migration.mvvm.implementation-plan.md) |
[Implementation examples](speckit.migration.mvvm.implementation-examples.md)

## Execution rules

One coordinated batch covers the 17 controllers in the plan and their 17 new
ViewModels, plus minimal app-source registration in the project file.
Task order describes dependencies, not separate approval rounds or permission
to commit intermediate states.

Preserve existing dirty/index state. No tests, dependency files, CI or build
settings are edited. No builds, automated tests or dependency installs are run.
Runtime acceptance is user-owned and remains unchecked until the user reports it.

Review update: stay on UIKit; preserve existing backend-driven browse/search
orchestration without backend edits or additional pagination repairs; preserve the last
booking edits in the basket; reuse the existing alert presenter for VM-originated
success requests; retain Admin's existing models and Movies/Venues picker flows.
The user chose to retain current metadata/response/image caches and handle
image-only caching separately.

## T0 - Approval, source revalidation and baseline

**Depends on:** explicit application-implementation approval.

- [x] Record explicit approval and confirm the 35-file production allow-list.
- [x] Re-read affected action/lifecycle bodies and external consumers against
      current source, not just these documents or cached analysis.
- [x] Resolve exact method signatures and confirm error/empty/success paths,
      task lifetimes, notifications, storyboard inputs and manager side effects.
- [x] Save 17 controller files and `project.pbxproj` as path-preserving `.txt`
      copies under session artifacts; record checksums and 17 new-path absences.
- [x] Record root/nested repository status, staged/unstaged inventories and
      scene/segue/notification/accessibility baselines without staging.
- [x] Record installed SDK/architecture and actual app Swift/deployment settings
      for the final scoped syntax command.
- [x] Record existing client browse/search request, offset and end behavior
      read-only; retain caches and keep suspected defects outside this batch.

**Acceptance:** no source edit before this baseline; no unverified signature
placeholders in the implementation handoff. If scope/behavior must change, stop.

## T1 - State contracts and composition

**Depends on:** T0.

- [x] Create the 17 proposed MainActor ViewModel files listed in the plan.
- [x] Define screen-specific state/actions and explicit concrete dependencies.
- [x] Keep singleton defaults at controller composition; preserve manager bootstrap.
- [x] Distinguish persistent state from one-shot operation results/effects.
- [x] Bind weak controller callbacks after service injection and render initial state.
- [x] Preserve public controller inputs and existing async capture/lifetime behavior.
- [x] Define shared-state refresh boundaries instead of initialization-only copies.

**Acceptance:** no networking/decoding copies, universal VM base class, new manager
protocols, unsafe concurrency escapes or independent shared-state authorities.

## T2 - Login, Signup, Home and Menu

**Depends on:** T1.

- [x] Extract Login/Signup submission and result handling without changing
      password hashing, device/version inputs, validation or success navigation.
- [x] Extract Home trending mapping/loading/error and cache-warming orchestration.
- [x] Use trending loading/loaded/failed state without a fetch completion callback;
      retain a thin controller Task awaiting the VM if needed for existing lifetime.
- [x] Preserve initial `days: 10000`, retry default days, limit 5, fallback
      description, failure clearing and success-only carousel reset.
- [x] Do not reset carousel mode when initially rendering/rebinding stored content;
      treat an empty successful response as loaded.
- [x] Extract Menu profile/avatar and subscription state/task orchestration.
- [x] Preserve confirmed switch value, loading/save statuses, request guard,
      disappearance/deinit cancellation and appearance refresh.
- [x] Preserve Menu error aggregation/activation behavior and logout cleanup order.

**Acceptance:** UIKit rendering and cookie/presentation effects stay controller-owned;
no repeated alerts from state rendering.

## T3 - Movies and MovieDetail

**Depends on:** T1.

- [x] Extract browse/search/admin rows, category/paging and metadata orchestration.
- [x] Extract existing browse/search orchestration with unchanged API queries,
      search threshold/delay, offset/end state, response ordering and scroll triggers.
- [x] Preserve existing append/reset and request-overlap behavior; do not add a
      paging repair, new in-flight guard or result filter.
- [x] Keep global compatibility writes at existing lifecycle points.
- [x] Preserve admin notifications/selection, legacy/migration flag branches
      and synchronous selected-movie handoff.

**Acceptance:** retain existing backend-driven data loading; no backend edits,
client-side cached-list substitute or separate pagination repair. Shared
manager/cache writes remain intact; report suspected pre-existing defects separately.

## T4 - Venues, VenueForMovies, VenuesDetails and Map

**Depends on:** T1.

- [x] Extract venue/location lists, filtering, expanded/selected row state and sorting.
- [x] Preserve standard/admin/map branches, array sorting side effects and
      manager-owned `applySelection` notifications without duplicate posts.
- [x] Extract details context resolution, dates/seats loading and existing guards.
- [x] Preserve fallback values, explicit input precedence and synchronous commits.
- [x] Preserve Map flow flags, filtered locations, focused selection and lifecycle resets.
- [x] Keep map annotations, UIKit delegates, alerts, segues and popover presentation.

**Acceptance:** both legacy and existing SwiftUI entry points reach unchanged
detail inputs; no edit to the existing SwiftUI migration files.

## T5 - Date and seat pickers

**Depends on:** T1.

- [x] Extract `PopOverDates` choices/selection into `ScreeningDateSelectionViewModel`.
- [x] Preserve automatic first-date selection, placeholder row snap-back semantics
      and exact selected ID/text writes.
- [x] Extract `PopOver` row/seat lookup, toggling, deselection, clear and basket
      item/payload updates into `SeatSelectionViewModel`.
- [x] Keep current reserved-seat branches and selected ID/number synchronization.
- [x] Preserve sorted seat-number payload concatenation and screening dictionary keys.
- [x] Preserve clear/disappearance behavior and live manager reads after Basket updates.
- [x] Reopening pickers/Basket retains the user's last booking edits; VM snapshots
      never overwrite newer manager state. Do not imply durable/account storage.
- [x] Leave table/collection views, offsets, cell decoration, `tableView_` and
      Basket presentation in UIKit.

**Acceptance:** no new `reserveSeats` call, endpoint, payload normalization or
cross-screen state removal.

## T6 - Basket, Purchases and Tickets

**Depends on:** T1.

- [x] Extract basket rows/removal, client token, checkout and operation state.
- [x] Preserve existing card-sheet Cancel/Pay and duplicate-submit guards.
- [x] Keep millisecond order ID, existing manager payload builder, nonce and checkout call.
- [x] Preserve `allSeats` write before success inspection and the existing
      success-alert initiation/reset ordering.
- [x] Use `submit(nonce: String) async throws -> CheckoutResultModel`; retain the
      result/error and message in VM state. Return business-failure results;
      throw operation errors.
- [x] Handle result/finalization via `switch state.phase`: `.loaded` for business
      success, `.failed` for business failure or thrown error. No additional
      completion/success-alert callback.
- [x] Handle each terminal transition once through existing state observation:
      initiate `presentAlert`, request idempotent VM success resets, reload, then
      clear in-progress. Failure retains the basket.
- [x] Avoid duplicate alerts from the returned value/catch, state rebinding or
      recursive finalization publication. Do not move immediate checkout resets
      into the alert's OK action.
- [x] Preserve all business failure/network error branches; do not reset on failure.
- [x] Extract purchase rows/sorting/refund action and selected purchase handoff.
- [x] Extract ticket rows/cancel action with the same ticket IDs and purchase ID.
- [x] Preserve notification/dismissal, accessibility IDs and UIKit PDF/QR/share behavior.

**Acceptance:** no claim that the existing `refundPurchase` method guarantees a
financial refund; no success inferred solely from HTTP status.

## T7 - Admin and AdminUpdate

**Depends on:** T1.

- [x] Extract form values, selection refresh/prefill, request-body mapping and mutations.
- [x] Preserve exact request keys, field values, empty values and validation.
- [x] Keep original/new venue marker rendering and existing submitted-value mapping.
- [x] Preserve duplicate-ID messages, category behavior, clear/delete and leave resets.
- [x] Preserve admin mode flags, notification observer timing and picker integration.
- [x] Compose Movies/Venues pickers with their own VMs; retain the current data
      model/selection contract rather than sharing controller-owned state or
      introducing VM-to-VM ownership.

**Acceptance:** request body semantics unchanged; no unsolicited form cleanup.

## T8 - PBX registration and cross-screen integration review

**Depends on:** T2, T3, T4, T5, T6, T7.

- [x] Add one ViewModels group and 17 app-only file/build/Sources references.
- [x] Verify exact on-disk paths, unique UUIDs, group and intended-target membership.
- [x] Preserve all pre-existing PBX objects except necessary group/Sources arrays.
- [x] Review complete flow handoffs: movie -> venues -> details -> dates -> seats
      -> Basket -> checkout, purchases -> tickets, and admin movie/venue pickers.
- [x] Confirm excluded Calendar and SwiftUI consumers still see manager-owned state.

**Acceptance:** exactly the approved 35 production files affected; no target,
dependency, storyboard or build-setting changes beyond new app source registration.

## T9 - One final scoped static review/check pass

**Depends on:** T8.

- [x] Review every existing file against T0 `.txt` snapshots, not HEAD alone.
- [x] Inspect all new files, including whitespace (untracked files are absent from
      ordinary `git diff --check`).
- [x] Run the scoped whitespace and PBX commands in the plan.
- [x] Syntax-parse the exact 34 Swift files with verified SDK, target and Swift 6.
- [x] Perform focused source review of MainActor annotations/call sites and
      injection-before-use/composition order. Label wiring as source-reviewed,
      not compiler-verified by syntax parsing.
- [x] Parse/assert the PBX reference graph; filename counts alone are insufficient.
- [x] Compare APIs, payloads, messages, notifications, segues, accessibility IDs,
      state/reset ordering and retained user edits with baseline.
- [x] Refresh SwiftCinemas MCP analysis without invoking target-wide build/preflight.
- [x] Use swiftcinemas MCP architectural/actor-wiring views to support validation
      of controller/ViewModel/manager relationships and injection/isolation.
      Confirm findings against current source; this is static review, not a build.
- [x] Complete scoped reads, baseline copies and comparisons with repository file
      tools; Desktop Commander was available but not needed.
- [x] Record implementation, exact actual checks, limitations and diff scope separately.

**Acceptance:** checks are accurately labelled; syntax parsing is not a typecheck,
build or runtime test. Diagnose failures before editing unrelated source.

## T10 - User-owned runtime review

**Depends on:** T9.

- [x] User runtime acceptance: on 2026-10-21 the user reported "i tested, and
      everything is in place and working".

The detailed scenarios below are coverage references, not individually attested
results; the user's overall acceptance does not establish exact scenario coverage.

- [ ] User: Login/Signup/Menu and subscription cancellation/reload scenarios.
- [ ] User: Home initial/retry/empty/error and display-mode behavior.
- [ ] User: Compare browse/search paging, end, query/category changes, failures
      and repeated scroll triggers against baseline; report pre-existing
      discrepancies separately; detail and both venues feature-flag paths.
- [ ] User: Venues/admin/map selection and details navigation.
- [ ] User: Date first choice/placeholder/change and seats toggle/deselect/clear.
- [ ] User: Last booking edits survive screen reopening; Basket removal, explicit
      card Cancel/Pay and checkout outcomes/resets.
- [ ] User: Purchases/Tickets notification/sort/cancel/PDF/QR/share flows.
- [ ] User: Admin add/update/delete, picker prefill and clear/leave cleanup.

**Acceptance:** record actual user observations; never infer a runtime pass from
static review. No automated test implementation or execution is included.

## Recovery checklist

- [ ] Identify only migration-owned changes using snapshots plus recorded patch.
- [ ] Stop if later edits overlap; reconcile instead of overwriting.
- [ ] Reverse only migration-owned hunks and unchanged migration-created files.
- [ ] Preserve index, unrelated files and pre-existing work.

No `reset`, `stash`, whole-checkout restore, automatic commits or pushes.
