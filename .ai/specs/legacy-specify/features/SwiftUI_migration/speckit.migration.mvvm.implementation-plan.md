# SwiftCinemas MVVM extraction plan

**Status:** Approved batch implemented; scoped static checks complete. User runtime acceptance confirmed on 2026-10-21.
**Date:** 2026-10-20 review; 2026-10-21 execution.
**Application approval:** user: "okay. pls do the implementation based on the documents".
**Scope decision:** 17 app-data screens, including seat/date pickers. Contacts,
Calendar and web login remain unchanged.

### Review decisions - 2026-10-20

- UIKit is the selected UI architecture, not a temporary step toward SwiftUI.
  Existing SwiftUI integrations remain compatible but are not expanded.
- Browsing and searching obtain paginated data through the existing backend APIs.
  This is the user's functional description, not authorization for backend edits
  or an additional iOS pagination repair. Extract existing orchestration only.
- The basket represents the user's last booking edits. VM creation, navigation
  and rendering must not replace those edits with stale snapshots or clear them.
- Checkout result semantics and the existing data models remain unchanged.
- Success handling may move into VMs; UIKit presents through the existing
  `presentAlert(withTitle:message:action:)` helper in `Alerts/AlertPresenter.swift`.
- Admin continues using Movies/Venues picker flows backed by their new VMs;
  preserve existing models and request semantics, not direct VM-to-VM ownership.
- Existing singleton managers are accepted for this application. New data is
  requested through existing API flows when needed; no manager redesign or
  test-double abstraction is required by this migration.
- Trending uses observable loading/content/error state, not an additional fetch
  completion callback. Preserve success-only carousel reset without resetting
  display mode on initial/rebound rendering.
- Checkout uses `submit(nonce: String) async throws -> CheckoutResultModel` and
  the same state-phase observation approach for result/finalization. No separate
  submit completion or success-alert callback is required.

**Caching decision:** after source review, the user chose to keep current caches
for this migration and handle image-only caching separately. Current movie loading
writes movie JSON to Realm and paging enables response caching. Do not claim the
source is image-only or remove caching in this batch.
The basket dictionaries currently live in a singleton in memory; this does not
establish durable, per-account storage across app restarts.

Working documents:
- [Task checklist](speckit.migration.mvvm.tasks.md)
- [Implementation examples](speckit.migration.mvvm.implementation-examples.md)
- [Planning skill](../../../../skills/swift-mvvm-migration-planner/SKILL.md)

These documents retain the reviewed design and now record its approved implementation.
Approval covered one coordinated 17-screen batch, not a whole-app MVVM rewrite.
It did not authorize builds, typechecks, dependency work or automated tests.

### Execution record - 2026-10-21

- Implemented exactly the matrix below: 17 new MainActor VMs, 17 existing UIKit
  controllers and minimal app-only PBX registration (35 application files).
  These three working documents are the only additional task-owned repository edits.
- Preserved existing models/managers/services, API/header/URL/cache/auth contracts,
  existing paging quirks, shared basket authority, navigation/admin/notification
  handoffs and accessibility IDs. No backend, excluded flow or test edits.
  VenueForMovies' existing search/filter TODO remains unchanged, not newly implemented.
- Trending has async loading and phase observation. Checkout keeps the required
  async throwing result signature, publishes business success/failure correctly,
  and handles each terminal submission once: alert initiation, idempotent success
  resets Basket -> Seats -> Dates, reload, then clear in-progress.
  Picker VMs read shared state live; one-shot actions also use typed results.
- Baseline: `/Users/gyorgy.gaspar/.copilot/session-state/a64859a0-1119-4769-b792-f468fb6ebfbb/files/mvvm-baseline`.
  Contains 18 path-preserving application `.txt` snapshots/checksums, new-path
  absence records, storyboard and root/nested status/index inventories.
- Executed `python3 /Users/gyorgy.gaspar/.copilot/session-state/a64859a0-1119-4769-b792-f468fb6ebfbb/files/verify_mvvm.py`:
  final exit **0**. Full actual command arguments/results and final checksums/deltas
  are in sibling `mvvm-review/check-results.json` and review artifacts.
  The runner executed the exact 34-file `swiftc -frontend -parse -swift-version 6`
  allow-list using iPhoneSimulator27.0.sdk and `arm64-apple-ios17.6-simulator`:
  **0**; `plutil -lint`: **0**; scoped `git --no-pager -C SwiftCinemas diff --check`:
  **0**. New-file whitespace/source scans and parsed PBX graph assertions passed:
  17 exact paths, 35 unique new objects, app-only Sources, only the two intended
  old group/Sources arrays changed. Storyboard/segue/accessibility comparisons
  and staged/out-of-scope status inventory comparisons passed.
  An initial checker-only PBX assertion exited **1** because its regex also counted
  nested target-attribute keys; the checker was corrected and the final run passed.
- Completed full dirty-baseline delta/new-file self-review and focused MainActor,
  callsite/lifetime and injection-before-use review. Refreshed SwiftCinemas MCP;
  actor wiring recognized 17 MainActor VMs without new unsafe isolation escapes;
  architecture assessment confirmed presentation-to-existing-manager relationships.
  Movies' main-queue 100 ms delay remains intentional; no paging repair was added.
  Architecture assessment worked with default arguments after focused queries
  returned a tool lookup error. Repository file tools sufficed; Desktop Commander
  was available but not needed.
- These are syntax/static/source-review results, not compiler-proven types,
  actor isolation, runtime injection or behavior. No build/preflight/module
  typecheck/automated tests/dependency installs or Git index/ref mutations were run.
  Subsequently, on 2026-10-21, the user reported: "i tested, and everything is in
  place and working". This records user runtime acceptance, not agent-executed
  testing or individual scenario coverage.

## 1. Repository facts and evidence

Application paths below are relative to `SwiftCinemas/` at the repository root.
Line references describe the inspected source on 2026-10-20 and may drift.

| Evidence | Current fact |
|---|---|
| `SwiftLoginScreen/Networking/BackendServices.swift:9-35` | `AppServices`, `HasAppServices` and `injectAppServicesIfNeeded()` compose existing services. |
| `SwiftLoginScreen/AppDelegate.swift:286-297` | `bootstrapDataManagers()` injects shared data managers. |
| `SwiftLoginScreen/DataManagers/` | Managers are MainActor-isolated and retain shared selection/data state. Their initializers are private; concrete injection does not itself enable arbitrary test doubles. |
| `SwiftLoginScreen/VenuesMigration/VenuesMigration.swift:108-160` | `VenuesMigrationViewModel` already uses `ObservableObject` for the separate SwiftUI flow. Leave it unchanged. |
| `SwiftLoginScreen/HomeVC.swift:21-31,153-156,319-385` | Trending presentation model, loading/error state, mapping and rendering currently live together. |
| `SwiftLoginScreen/MoviesVC.swift:141-272,447-484` | Browse/search, paging, selections and admin branches are controller-owned. |
| `SwiftLoginScreen/VenuesDetailsVC.swift:372-430,842-850` | Controller reconstructs shared movie/venue context and guards date loading. |
| `SwiftLoginScreen/PopOver.swift:124-179,230-300` | Seat selection constructs basket entries and updates payload dictionaries; it is not merely a UIKit helper. |
| `SwiftLoginScreen/PopOverDates.swift:27-33,61-77` | Picker automatically selects the first date and writes shared date ID/text. |
| `SwiftLoginScreen/MenuVC.swift:25-43,192-237` | Subscription loading has confirmed-value handling, duplicate-request protection and explicit cancellation on disappearance. |
| `SwiftLoginScreen/BasketVC.swift:256-288` | Checkout updates `allSeats` before checking success; success then resets Basket, Seats and Dates. |
| `SwiftLoginScreen/Storyboard.storyboard` | Existing scene classes, storyboard IDs and segue identifiers define navigation contracts. |
| `SwiftCinemas.xcodeproj/project.pbxproj` | App sources use classic PBX groups/Sources membership. App settings specify Swift 6 and iOS 17.6; test settings differ. |

The app workspace is `SwiftLoginScreen.xcworkspace`; the application target is
`SwiftCinemas`, with existing tests under `SwiftCinemasTests/`. Do not modify those
tests or their target membership in this batch.

The root and nested iOS repositories already contain staged, unstaged and untracked
work, including staged-added/working-tree-deleted duplicate manager paths. Those
are not migration work. Capture a fresh baseline before any approved edit rather
than treating a diff against HEAD as ownership evidence.

Inspection used the SwiftCinemas MCP for discovery and repository source for
behavior details. Repository-wide reference searches informed the scope, but this
document does not claim every line of every controller has been fully audited.
T0 requires completing/revalidating the affected-flow map before editing.

## 2. Current and target flow

Current:

```text
UIKit event/lifecycle
  -> controller reads fields, modes and shared selection
  -> controller starts Task and calls manager/service
  -> manager performs existing API/cache/shared-state operations
  -> controller changes local state, controls and navigation
```

Target:

```text
UIKit event/lifecycle
  -> ViewModel intent using explicit inputs
  -> same manager/service calls and shared-state writes
  -> MainActor screen state or typed operation result
  -> controller renders and performs existing UIKit effects
```

`AppDelegate`, `AppServices`, `HasAppServices`, manager bootstrap and lazy controller
injection remain unchanged. Compose ViewModels after controller injection; pass
concrete managers/services explicitly. Keep `.shared` access at that composition
boundary rather than fetching services from `UIApplication.shared` inside a VM.

## 3. Responsibility map

| Owner | Responsibilities |
|---|---|
| ViewController | Controls, styling, layout, cells/delegates, lifecycle entry points, animations, map annotations, alerts, presentation/dismissal, segues, notification observation/posting where currently controller-owned, PDF/QR and card sheet UI. |
| ViewModel | Screen rows/form values/selection presentation, loading and operation state, existing loading orchestration, filtering/sorting, explicit shared-selection intents and request-body mapping currently owned by controllers. |
| Managers/services | Transport, paths/headers, decoding, cache/persistence, authentication, shared navigation/basket/date/seat state and existing public APIs. |

Do not duplicate screen state in writable controller properties and VM properties.
Controllers may expose read-only compatibility aliases or computed values while
rendering VM state. UIKit-only state such as scroll offsets, view references,
layout flags and Home carousel/list mode remains controller-owned.

Do not create a universal state superclass, repository layer, generic coordinator
or manager protocol solely for this extraction.

## 4. Migration matrix and affected files

Each row modifies the named controller under `SwiftLoginScreen/` and creates the
named file under `SwiftLoginScreen/ViewModels/`. These are the implemented names.

| Controller | Implemented file/type | Moved state/actions | Injected dependencies |
|---|---|---|---|
| `LoginVC.swift` | `LoginViewModel.swift` | Submission/result; same sign-in inputs | `AuthDataManager` |
| `SignupVC.swift` | `SignupViewModel.swift` | Registration submission/result | `AuthDataManager` |
| `HomeVC.swift` | `HomeViewModel.swift` | Trending rows/mapping/loading/error; warm-cache intent | `MoviesDataManager`, `LocationsDataManager` |
| `MenuVC.swift` | `MenuViewModel.swift` | Profile/avatar; confirmed subscription and task; logout request | `AuthDataManager`, `LoginGatewayService`, `ImageResourceService` |
| `MoviesVC.swift` | `MoviesViewModel.swift` | Browse/search/admin rows, paging/category/search orchestration | `MoviesDataManager`, `AdminDataManager` |
| `MovieDetailVC.swift` | `MovieDetailViewModel.swift` | Metadata loading; selected-movie intent | `MoviesDataManager` |
| `VenuesVC.swift` | `VenuesViewModel.swift` | Venue/location rows, selected/expanded rows, sorting | `VenuesDataManager`, `LocationsDataManager` |
| `VenueForMoviesVC.swift` | `VenueForMoviesViewModel.swift` | Venue/movie choices, existing search visibility/display mapping and selection intent | `VenuesDataManager`, `MoviesDataManager`, `LocationsDataManager` |
| `VenuesDetailsVC.swift` | `VenuesDetailsViewModel.swift` | Resolved context, dates/seats loading, guards, selection intents | `DatesDataManager`, `SeatsDataManager`, `MoviesDataManager`, `VenuesDataManager`, `LocationsDataManager` |
| `MapViewController.swift` | `MapViewModel.swift` | Location filtering/loading; flow/selection intents | `LocationsDataManager` |
| `PopOver.swift` | `SeatSelectionViewModel.swift` | Seat rows, toggling/deselecting, basket item/payload mapping, clear | `SeatsDataManager`, `BasketDataManager`, `DatesDataManager`, `MoviesDataManager`, `VenuesDataManager` |
| `PopOverDates.swift` | `ScreeningDateSelectionViewModel.swift` | Date choices, first-date selection and selected date intent | `DatesDataManager` |
| `BasketVC.swift` | `BasketViewModel.swift` | Basket rows/removal, client token, checkout and reset orchestration | `BasketDataManager`, `CheckoutDataManager`, `SeatsDataManager`, `DatesDataManager` |
| `PurchasesVC.swift` | `PurchasesViewModel.swift` | Purchases, sorting, current refund action and purchase selection | `CheckoutDataManager` |
| `TicketsVC.swift` | `TicketsViewModel.swift` | Ticket rows/loading/cancellation | `CheckoutDataManager` |
| `AdminVC.swift` | `AdminViewModel.swift` | Form fields, selection refresh, existing body mapping/submission | `AdminDataManager`, `MoviesDataManager`, `LocationsDataManager` |
| `AdminUpdateVC.swift` | `AdminUpdateViewModel.swift` | Prefill/form values, update/delete/clear and context reset | `AdminDataManager`, `LocationsDataManager` |

Also modify only necessary group/file/build references in
`SwiftCinemas.xcodeproj/project.pbxproj`.

Baseline application footprint: **17 new Swift files + 17 existing controller files
+ 1 project file = 35 files**. This approved footprint has been implemented.
If inspection reveals an additional required production file, stop and explain
the scope change instead of quietly expanding this list. In particular, an
image-only caching change would require separate review of manager/service files
outside this list.

### Shared-state compatibility map

| State | Consumers/boundary to preserve |
|---|---|
| Movies `selectedMovie`, `browseList`, `searchList` | Movies/detail/venues/details, seat item construction, admin selection and Calendar reads. Search/paging calls mutate manager lists and Realm cache. |
| Venues `selectedVenue` and caches | Venue/detail/map handoff, seat item construction and Calendar reads. |
| Locations selection/flow flags and arrays | Home, map controllers, venue lists/details, admin pickers and existing SwiftUI migration. Preserve sorting side effects and `applySelection` notifications. |
| Dates `availableDates`, selected ID/text | Details, date picker, seat picker, checkout resets and excluded Calendar. |
| Seats `allSeats`, selected IDs/numbers | Details fetch, seat picker, Basket removal and checkout result/reset. |
| Basket item/payload dictionaries | Seat picker, Basket and Home empty-basket guard; keep exact sorted seat-number string construction. |
| Checkout `selectedPurchaseId` | Purchases-to-Tickets navigation. |
| Admin screening rows/selected screen | Movies admin picker, AdminUpdate prefill and lifecycle cleanup. |
| Globals/mode flags | Keep `adminPage`, `adminUpdatePage`, movie search flags, `originalVenueName`, `tableView_` and excluded attendee state. Do not remove globals in this batch. |

Keep `prepare(for:)` synchronous: selection commits happen before destination
consumers read them. Retain public controller input properties used by storyboard
and programmatic callers; internally resolve them into VM inputs without rewriting
the existing SwiftUI host or its detail handoff.

## 5. Proposed ViewModel contract and concurrency policy

- `@MainActor final class`, explicit initializer dependencies, screen-specific
  `State`, read-only external state and an `onStateChange` closure.
- Retain existing domain models and aliases, including `MovieDataModel`,
  `MovieMetadata`, `AdminScreeningModel`, `DateModel`, `SeatModel`, `BasketItem`,
  `ClientTokenModel`, `CheckoutResultModel`, `PurchaseSummaryModel` and
  `TicketDetailModel`.
- No blanket `Equatable` requirement: existing model types need not change.
- Use persistent state for renderable content and explicit operation results or
  completion events for one-shot alerts/navigation; do not replay alerts on every
  render or on observer rebinding.
- Bind after injection, use weak controller captures in callbacks, render the
  initial state explicitly and preserve existing strong lifetime across awaits
  where present. `[weak self]` followed by `guard let self` before an await retains
  that object during the operation; do not incorrectly describe it as dropping
  all results after dismissal.
- VMs own migrated loading orchestration. A controller may retain a thin Task
  boundary at its existing lifecycle/action point to await a VM async method and
  preserve task admission/lifetime. Do not duplicate the task inside the VM or
  add a completion callback where state already expresses the outcome.
- Preserve Menu's current subscription cancellation, last-confirmed value,
  duplicate-request guard, error status and re-read on appearance.
- Move existing browse/search paging orchestration into the VM without redesigning
  offsets, request admission, response ordering, append/reset rules or end handling.
  Preserve current API calls, query construction, threshold/delay and cache effects.
  Do not add cancellation, stale-result filtering or duplicate-page suppression.
  Suspected pre-existing defects are separate findings, not authorized repairs.
- Move UI-facing delayed scheduling onto the main actor without introducing
  detached tasks or unsafe isolation escapes. Review timing and capture semantics
  explicitly. If Swift 6 safety requires an observable behavior change, stop for
  a decision rather than disguising it as extraction.
- VM snapshots must refresh when shared managers change at the current lifecycle
  and action boundaries. Do not freeze seat/date/basket state at initialization.

See the [examples](speckit.migration.mvvm.implementation-examples.md) for a
source-matched Home extraction and date-picker boundary.

## 6. Migration tools and verification boundary

Use the **swiftcinemas MCP architectural view** to support validation of screen,
ViewModel, manager/service and actor/injection relationships. Refresh its analysis
with `reload` after application edits, then use architecture assessment and
actor-wiring views to guide the focused source review. Confirm findings against
current source; static architectural analysis is not compiler or runtime proof.

**Desktop Commander** is also available for file operations such as reading,
searching, creating baseline copies and comparing scoped files. Preserve the
approved file scope and existing user edits; tool availability does not authorize
additional changes or broader validation.

Before any approved application edit:

1. Revalidate all affected action/lifecycle bodies and references, including
   callers outside the 17 controllers. Resolve concrete signatures from source.
2. Save all 18 existing application files as path-preserving `.txt` snapshots
   under the session artifact directory, not the repository.
3. Record checksums, new-path absence, root/nested status and staged/unstaged
   inventories without modifying the index.
4. Capture storyboard/segue/notification/accessibility baselines read-only.

Implement related changes together, then perform one final scoped review/check
pass. Syntax parsing is not type checking or an app build. Planned source checks:

```bash
# Repository root; only after implementation approval and edits.
plutil -lint SwiftCinemas/SwiftCinemas.xcodeproj/project.pbxproj
git -C SwiftCinemas diff --check -- SwiftLoginScreen/ViewModels \
  SwiftLoginScreen/LoginVC.swift SwiftLoginScreen/SignupVC.swift \
  SwiftLoginScreen/HomeVC.swift SwiftLoginScreen/MenuVC.swift \
  SwiftLoginScreen/MoviesVC.swift SwiftLoginScreen/MovieDetailVC.swift \
  SwiftLoginScreen/VenuesVC.swift SwiftLoginScreen/VenueForMoviesVC.swift \
  SwiftLoginScreen/VenuesDetailsVC.swift SwiftLoginScreen/MapViewController.swift \
  SwiftLoginScreen/PopOver.swift SwiftLoginScreen/PopOverDates.swift \
  SwiftLoginScreen/BasketVC.swift SwiftLoginScreen/PurchasesVC.swift \
  SwiftLoginScreen/TicketsVC.swift SwiftLoginScreen/AdminVC.swift \
  SwiftLoginScreen/AdminUpdateVC.swift SwiftCinemas.xcodeproj/project.pbxproj
```

`git diff --check` alone does not cover untracked new files. Inspect their exact
contents/trailing whitespace separately. Parse the exact 34-file Swift allow-list
with `xcrun --sdk iphonesimulator swiftc -frontend -parse -swift-version 6`,
the installed simulator SDK and a matching simulator target (for the previously
used arm64 simulator: `arm64-apple-ios17.6-simulator`). Reconfirm architecture
and source settings before choosing that target; do not install a toolchain.

Parse the PBX graph and assert every new source path resolves on disk, appears
once in the intended app group/Sources phase, and is absent from test membership.
Verify UUID uniqueness and no unrelated settings/dependency/object changes.
Filename occurrence counts are not target-membership proof.

Compare each existing file with its `.txt` snapshot and inspect every new file.
Compare unchanged scene/segue IDs, notifications, messages, payload construction,
reset order and accessibility identifiers with the baseline. Refresh the
SwiftCinemas MCP after application edits; do not invoke target-wide preflight as
a proxy for scoped compilation.

No build, module typecheck, dependency restoration or automated test execution is
authorized. Report exact checks and limitations rather than claiming the app
compiles from a successful parse.

**Agreed verification boundary:** syntax parsing plus focused source review of
MainActor annotations/call sites and injection order. Check that dependencies
reach each VM after controller/service injection and that UI-facing state stays
on MainActor. Report this as reviewed actor/injection wiring, not compiler-proven
isolation or runtime injection correctness. No more complex verification is added.

## 7. User-owned manual test plan

Only the user runs runtime tests. On 2026-10-21 the user confirmed testing and
reported everything working. The scenario list below remains a coverage reference;
individual scenario execution was not separately reported.

| Flow | Manual scenarios |
|---|---|
| Login/Signup/Menu | Success/failure, activation-related error presentation, logout/cookies; subscription load/save/failure, leave during save, return and re-read. |
| Home | Initial `days: 10000`, retry with default days, loading/empty/error, successful carousel reset, swipe/list/restore, empty basket and Map entry. |
| Movies/detail | Compare browse/search paging, query/category changes, failures and fast typing/clearing against the pre-edit baseline; metadata, admin branches and both venues flags. Report pre-existing discrepancies separately. |
| Venues/Map | Standard/admin/map selection, long-press expansion, original/selected markers, sorted rows, focused pin and both detail entry paths. |
| Dates/seats | Empty/nonempty dates, default first choice, placeholder row behavior, switching date, available/reserved seats, toggle/deselect/clear and navigation back. |
| Basket/payment | Basket removal reflected in seat picker; token, explicit Cancel/Pay, duplicate-submit guard, success/business failure/network failure and existing reset order. |
| Purchases/Tickets | Sort/refresh/current refund action, selected purchase, cancel ticket and existing purchase notification, PDF/QR/share. |
| Admin | Add/update/delete, movie/venue picker prefill and notification timing, invalid category, duplicate IDs, clear/leave cleanup. |

Static checks are not substitutes for these scenarios. A user-reported baseline
app run does not establish that this MVVM batch passes them.

## 8. Risks, review decisions and recovery

Confirmed decisions: one batch; 17 screens; closure observation; stay on UIKit;
preserve existing backend-driven browse/search behavior; no backend or additional
pagination fixes; retain singleton managers; leave excluded
flows and existing SwiftUI VM unchanged. Moving success decisions into VMs is
accepted in design and included in the user's 2026-10-21 execution approval.

Current caches are explicitly retained; image-only caching is separate work.
Basket durability/account isolation is not expanded by the
last-edited-basket requirement. Any further implementer must stop if source has
drifted or a conflict requires another behavior/scope decision.

Implementation safeguards (not diagnosed existing defects or migration blockers):

- State observation must not replay UI side effects: Home's loaded state resets
  carousel mode on a new successful load, not when binding/rendering old content.
  A successful empty response is still loaded, not a failure.
- Task ownership/capture and observer binding must preserve lifetime and delivery:
  keep current admission semantics, avoid stored strong callback cycles, and
  retain Menu's explicit cancellation separately.
- Browse/search paging remains driven by existing backend calls. The earlier
  draft incorrectly labelled pagination repairs as user-directed; that scope is
  withdrawn. Extract existing behavior and flag suspected defects separately,
  without backend edits, client paging redesign or a local-catalogue substitute.
- `MoviesDataManager.fetchPaging/search` write movie JSON to Realm through
  `persistMoviesToRealmCache`; `MbooksService.moviesPaging` also requests
  `realmCache: true`. These are real metadata caches, distinct from images and
  in-memory screen rows. The user explicitly chose to retain them for this migration.
- Seat selection and basket updates must preserve the last booking edits across
  screen recreation/navigation. Shared basket dictionaries remain authoritative;
  preserve explicit clear/remove/checkout-success behavior and payload ordering.
  Current in-memory storage is not a promise of restart persistence or per-account
  isolation. Adding either requires a separately specified storage boundary.
- Checkout's existing result handling is not HTTP-status-only. Preserve
  `CheckoutResultModel.isSuccess` and all current business-error branches.
- Success decision/message construction moves into a VM. For checkout, observe
  `.loaded` (business success) or `.failed` (business failure or thrown error),
  retaining the result/error in state. Handle each terminal submission transition
  once: the VC invokes the existing alert helper, then requests idempotent VM
  success finalization/reset and reloads. Do not also present from the returned
  result/catch, replay terminal effects on binding, or recursively publish an
  unconsumed outcome during finalization. Keep UIKit types/presenting controllers
  out of VMs. Preserve alert-initiation/reset order;
  `AlertAction.custom` runs on OK, not when presentation starts, so it must not
  delay today's immediate checkout resets until acknowledgement.
- Admin form values displayed with selection markers must keep the same body
  mapping; do not silently clean up or normalize submitted values.
- Singleton managers are an accepted design choice, not an operational problem
  or migration blocker. Keep existing API refresh flows when data is needed.
  Concrete injection does not enable substituting arbitrary fake managers, but
  that is only a testing limitation; it does not imply stale data or prevent
  fresh API calls. No protocols, constructor changes or singleton replacement
  are planned.
- UIKit remains the chosen UI framework. Legacy global flags/shared UIKit
  references are separate coupling concerns, not consequences of choosing UIKit.
  Removing those globals is outside this batch, not a prerequisite for MVVM.

The completed source review covered concrete compatibility work: refresh
shared state on re-entry, preserve task lifetime and callback delivery, initiate
alerts before the existing immediate resets, and register files in the app target
only. No new product decision was required by these points. Affected-flow
inspection completed before editing; without a build/manual run this batch's
runtime/type correctness cannot be claimed from syntax checks alone.

Recovery must reverse only this batch's patch. Compare current files with both
baseline and recorded migration changes; if later user edits overlap, stop and
reconcile. Remove only new files proven to belong to this batch and unchanged
since creation. Never overwrite later edits, reset/stash/restore repositories,
or change index contents as an automatic rollback.

## 9. Out of scope and approval record

No Contacts/EventKit extraction, web-login/cookie redesign, existing SwiftUI VM
rewrite, new repositories/protocols, removal of global flags/notifications,
networking/auth/payment/cache contract changes, tests, CI, dependencies, project
settings, backend edits, additional pagination repairs, commits or pushes.

**Application execution:** explicitly approved on 2026-10-21 and implemented within
the 35-file allow-list. No scope expansion was needed.
**Runtime acceptance:** confirmed by the user on 2026-10-21. Broader agent-run
verification requires separate authorization.
