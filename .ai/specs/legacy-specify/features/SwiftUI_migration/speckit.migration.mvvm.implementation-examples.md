# SwiftCinemas MVVM implementation examples

**Status:** Historical design examples; approved application batch implemented on
2026-10-21 after user approval: "okay. pls do the implementation based on the documents".
The snippets below remain illustrative, not the installed source or independently
compiled examples. See the plan's execution record and completed T0-T9 checklist.

[Plan](speckit.migration.mvvm.implementation-plan.md) |
[Tasks](speckit.migration.mvvm.tasks.md)

These examples illustrate responsibility boundaries, not all 17 implementations.
They intentionally reuse concrete managers and existing domain types. They do not
introduce mockable manager protocols or change private singleton initializers.

The actual batch adds all 17 VMs, migrates all 17 controllers and registers them in
the app target (35 application files). Actual Home includes cache/map intents and
synchronous load admission before its thin Task. Actual Basket implements terminal
submission consumption and idempotent finalization, not the sketch's empty cases.
Live picker state preserves shared booking edits. The session `verify_mvvm.py`
runner exited **0**: 34-file Swift 6 syntax parse, PBX lint/graph assertions,
scoped/new-file whitespace and baseline inventory/identifier checks passed.
MCP reload/architecture/actor views supported source review of all 17 MainActor VMs.
Full commands, artifact paths and verification limits are recorded in the plan.
No build, preflight, module typecheck or automated/runtime tests were run; isolation
and injection were source-reviewed, not compiler-proven. User manual tasks remain
unchecked; tests/managers/services/dependencies and excluded flows remain unchanged.

## 1. Best-fit Home ViewModel extraction

Source baseline: `SwiftCinemas/SwiftLoginScreen/HomeVC.swift:21-31,319-385`
and `DataManagers/MoviesDataManager.swift:85-110`.

Move the existing nested trending presentation struct into `HomeViewModel`, keeping
its fields/mapping intact. A controller-local typealias can preserve the existing
unqualified `TrendingMovie` spelling. Keep `TrendingDisplayMode` and animation
inside `HomeVC`.

This example covers trending only. The full `HomeViewModel` also needs the existing
cache-warming and map-flow intents from the plan.

```swift
import Foundation

@MainActor
final class HomeViewModel {
    struct TrendingMovie {
        let movieId: Int
        let name: String
        let thumbnailPicture: String
        let largePicture: String
        let bookedTickets: Int
        let lastBookingTime: String?
        let descriptionText: String
    }

    struct State {
        enum Phase {
            case idle
            case loading
            case loaded
            case failed
        }

        var trendingMovies: [TrendingMovie] = []
        var phase: Phase = .idle
        var trendingErrorMessage: String?

        var isLoadingTrending: Bool {
            if case .loading = phase { return true }
            return false
        }
    }

    private let movies: MoviesDataManager
    private(set) var state = State()
    var onStateChange: ((State) -> Void)?

    init(movies: MoviesDataManager) {
        self.movies = movies
    }

    func loadTrending(days: Int? = nil) async {
        state.phase = .loading
        state.trendingErrorMessage = nil
        onStateChange?(state)

        let started = Date()
        print("HomeVC.trending request start days=\(days.map(String.init) ?? "default") limit=5")

        do {
            let fetched = try await movies.fetchTrending(limit: 5, days: days)
            state.trendingMovies = fetched.map {
                TrendingMovie(
                    movieId: $0.movieId,
                    name: $0.name,
                    thumbnailPicture: "",
                    largePicture: $0.largePicture,
                    bookedTickets: 0,
                    lastBookingTime: nil,
                    descriptionText: $0.detail.isEmpty ? "Trending now." : $0.detail
                )
            }
            state.phase = .loaded
            state.trendingErrorMessage = nil
            print("HomeVC.trending ok count=\(state.trendingMovies.count) ms=\(Int(Date().timeIntervalSince(started) * 1000))")
            onStateChange?(state)
        } catch {
            state.phase = .failed
            state.trendingMovies.removeAll()
            state.trendingErrorMessage = "Could not load trending movies. Tap to retry."
            print("HomeVC.trending failed ms=\(Int(Date().timeIntervalSince(started) * 1000)) error=\(error)")
            onStateChange?(state)
        }
    }
}
```

Why these details matter:

- Limit 5 and presentation mapping match the existing controller.
- Starting a load retains old rows while the loading UI hides them; failure clears
  rows. Do not clear content at start merely for a cleaner state machine.
- The initial call remains `days: 10000`; retry remains the default `nil`.
- No new cancellation, generation filtering or in-flight suppression is added.
  Retain the existing retry guard at the UI boundary.
- There is no fetch completion callback. Loading/loaded/failed state already
  identifies the result, including a successful empty response.
- Initial/rebound rendering does not reset carousel mode. Reset it only when a
  request publishes loaded state, not when replaying the current state.
- Logging remains explicit. Existing log prefixes are retained to avoid an
  unrelated diagnostics change.

### Proposed controller integration sketch

These members replace existing Home trending state/loading code; they are not a
second `HomeVC` definition or a paste-ready complete controller.

```swift
// Inside HomeVC, replacing the original nested TrendingMovie declaration.
typealias TrendingMovie = HomeViewModel.TrendingMovie

private lazy var viewModel = HomeViewModel(movies: .shared)

private var trendingMovies: [TrendingMovie] {
    viewModel.state.trendingMovies
}

private var isLoadingTrending: Bool {
    viewModel.state.isLoadingTrending
}

private var trendingErrorMessage: String? {
    viewModel.state.trendingErrorMessage
}

private func bindViewModel() {
    viewModel.onStateChange = { [weak self] state in
        guard let self else { return }
        switch state.phase {
        case .loaded:
            carouselCollectionView.reloadData()
            trendingListTableView.reloadData()
            setDisplayMode(.carousel, animated: false)
        case .failed:
            carouselCollectionView.reloadData()
            trendingListTableView.reloadData()
        case .idle, .loading:
            break
        }
        updateTrendingStateUI()
    }
    updateTrendingStateUI()
}

private func fetchTrendingMovies(days: Int? = nil) {
    guard appServices != nil else { return }
    Task { @MainActor [weak self] in
        guard let self else { return }
        await viewModel.loadTrending(days: days)
    }
}
```

Call `bindViewModel()` in the existing `viewDidLoad` after
`injectAppServicesIfNeeded()` and after the trending controls exist, but before
the current `fetchTrendingMovies(days: 10000)` call. Keep existing swipe/retry and
carousel/list layout methods. Remove old stored trending state, not just its
loading function, so there is one presentation authority.

### Explicit operation lifetime

The controller keeps the existing thin lifecycle task boundary: weak capture,
then strong admission before awaiting. The ViewModel owns the async loading,
mapping and state transitions, not a second nested task or completion callback.
Keep the admitted controller alive through the await, including its rendering
observer; preserve the original lifetime when implementing/reviewing this sketch.
The persistent rendering callback is weak, avoiding a stored VM/controller cycle.
Other screens retain their own cancellation policies; Menu's explicit
disappearance cancellation must not be replaced with Home's policy.

## 2. Best-fit date-selection boundary

Source baseline: `PopOverDates.swift:27-33,61-77`,
`DatesDataManager.swift:26-37,61-65`.

The manager remains the source of available dates and selected ID/text. VM
computed reads avoid freezing shared state when the picker is constructed.
UIKit continues selecting/animating picker rows.

```swift
@MainActor
final class ScreeningDateSelectionViewModel {
    private let dates: DatesDataManager

    init(dates: DatesDataManager) {
        self.dates = dates
    }

    var rowCount: Int {
        dates.availableDates.count + 1
    }

    var hasDates: Bool {
        !dates.availableDates.isEmpty
    }

    func selectDate(atPickerRow row: Int) {
        precondition(row > 0 && row <= dates.availableDates.count)
        let date = dates.availableDates[row - 1]
        dates.selectedScreeningDateText = date.date
        dates.selectedScreeningDateId = date.screeningDateId
    }
}
```

Proposed integration inside `PopOverDates`:

```swift
private lazy var viewModel = ScreeningDateSelectionViewModel(dates: .shared)

// In the existing viewDidLoad, after picker construction:
if viewModel.hasDates {
    pickerView.selectRow(1, inComponent: 0, animated: false)
    pickerView(pickerView, didSelectRow: 1, inComponent: 0)
}

// Replacement delegate body:
func pickerView(_: UIPickerView, didSelectRow row: Int, inComponent _: Int) {
    guard viewModel.hasDates else { return }
    if row == 0 {
        pickerView.selectRow(1, inComponent: 0, animated: true)
        return
    }
    guard row > 0, row < viewModel.rowCount else { return }
    viewModel.selectDate(atPickerRow: row)
}
```

Selecting placeholder row 0 currently snaps the picker to row 1 without invoking
another date-selection write. Preserve this distinction; do not silently change
the stored selected date. The VM precondition expresses an internal valid-row
contract; the controller validates the UIKit callback before invoking it.

Title formatting must be extracted separately with the existing behavior. Do not
blindly substitute `DatesDataManager.displayText(for:)`: its empty-string handling
differs from the existing picker formatter. A changed fallback needs explicit
review, not an incidental helper reuse.

## 3. Checkout ordering contract, not replacement checkout code

Existing `BasketVC.postNonceToServer` performs this sequence:

```text
set in-progress
create millisecond order ID
build payload with BasketDataManager.makeSeatsToBeReservedPayload()
await CheckoutDataManager.checkout(...)
write SeatsDataManager.allSeats = result.reservedSeats
if result.isSuccess:
    initiate existing success alert
    reset Basket -> Seats -> Dates
    reload collection
else:
    retain current failed-ticket / other business-failure presentation
on error:
    retain existing error handling
defer:
    clear in-progress
```

The agreed ViewModel signature is:

```swift
func submit(nonce: String) async throws -> CheckoutResultModel
```

Use `state.phase` for outcome handling/finalization, as with trending.
No additional submit completion or `onSuccessAlert` callback is needed.
The VM owns the result, message construction and reset logic; the controller
uses the existing state observer and `Alerts/AlertPresenter.swift`.

Proposed outcome contract:

- `.loading`: submission is in progress; keep the existing duplicate-submit guard.
- `.loaded`: `CheckoutResultModel.isSuccess` is true, including the existing
  success result/message in state.
- `.failed`: either a returned business failure (retain `CheckoutResultModel`
  and its failed-ticket/error details) or a thrown error (retain its existing
  error mapping). A completed HTTP request alone must not publish `.loaded`.
- Return the original result for both success and business failure; throw for
  thrown operation errors. The controller must not present again from the return
  value or catch after state observation has already handled that outcome.

Controller outcome sketch, inside the existing state-change observer:

```swift
switch state.phase {
case .loaded:
    // Present the existing success title/message through presentAlert.
    // Then invoke VM success finalization and reload the basket collection.
    break
case .failed:
    // Present the existing business-failure or thrown-error message.
    // Do not clear the basket.
    break
case .idle, .loading:
    break
}
```

The comments mark integration points, not a complete implementation. Publish
the terminal state synchronously on MainActor after writing `allSeats`. On the
new `.loaded` transition the controller initiates the alert, invokes an
idempotent VM finalization method that resets Basket -> Seats -> Dates, then
reloads the collection. Clear in-progress after outcome handling, as today.
Do not reset before the observer has initiated presentation.

Handle each submission's terminal transition once, not every rendering of
stored state or initial binding. Finalization must not republish the same
unconsumed terminal outcome and recursively trigger another alert. Preserve
the existing controller/task lifetime so outcome delivery is not silently lost.
This uses the existing state observation path, not a second completion mechanism.

The helper's `action: .custom(...)` executes after the user taps OK. It is suitable
only for acknowledgement-time actions; putting today's immediate checkout resets
there would change behavior. UIKit remains the chosen UI framework.

Do not infer success from HTTP status or a generic success field, add a new
reservation call, rename payload fields, or reinterpret `refundPurchase`.

## 4. Existing paging orchestration moves, not a paging redesign

The user described browse/search as backend-paginated functionality. That does
not authorize backend changes or additional client pagination repairs. The
earlier draft's new pagination state-machine requirements are withdrawn.

Move the current controller-owned API orchestration/state into `MoviesViewModel`,
preserving query construction, offset/end handling, append/reset behavior,
scroll triggers and request ordering. Do not introduce in-flight guards,
stale-result filtering or cancellation under this extraction. Report suspected
pre-existing defects separately instead of silently fixing them.

This is not local filtering of a cached full catalogue. Images and movie metadata
caching are separate: current managers also persist movie JSON and paging enables
response caching. Do not remove those caches under the unverified assumption
that they do not exist. The user chose to retain all current caching for this
migration and consider image-only caching separately.

## 5. What these historical examples do not establish

- They have not been parsed, typechecked, built or runtime-tested.
- They do not implement the complete migration or its PBX registration.
- They do not resolve operation lifetimes for every screen.
- They do not themselves authorize modifications; the separate user approval
  authorized the implemented application allow-list, not tests/dependencies/CI.
- They do not establish mockability of concrete singleton managers.

Singleton managers are accepted for this migration. Their existing API calls
remain responsible for obtaining new data when needed. The absence of fake
manager substitution is not a runtime data-refresh problem or a reason to
redesign them.

Use them as design context together with the plan's compatibility boundaries,
execution record and task acceptance criteria; installed source is authoritative.
