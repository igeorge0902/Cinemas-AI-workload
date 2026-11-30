# HTTP News Events — implementation example

**Status:** design example, not implemented. News Events use HTTP, not WebSockets. The route names and records below are proposed; the existing `/news/{user}` response shape remains unchanged. The examples are integration sketches, not complete replacement files.

The signed-in menu fetches unread screening-event summaries for the banner. Tapping the banner opens the event summary and starts one details request for all those IDs. The menu's separate full list requests details for its own read and unread summaries.

mbook reads one ordered list and looks up current movie details for `created` and `updated` events in **one blocking HTTP request** to mbooks, skipping the call if there are no such events. It returns each stored snapshot with its original `eventType` and, when found, `movieDetails`. Only AdminServlet converts that completed result to NDJSON.

News Events are an append-only history of screening changes, not a list of currently active screens. Each received `created`, `updated` or `deleted` event is a separate message with its own `eventId`. **Deleting a screening adds a message; deleting a message removes it only from that user's news event history.** Use the stored `screeningDatesId` for movie lookup; do not add a `movieId` column to events. Keep the original summary's movie, venue and date as fallback, including for old created/updated messages whose screening or movie is now missing. For screening-deletion messages, display the snapshot without a lookup. The venues menu provides map access, so the news events history does not include a venue address. No old-event migration is required for the proposed test setup; the DDL below is not an upgrade path for a populated database. Existing event/state rows, including legacy `not_read` values, need a separately approved migration decision before applying it.

## 1. Database and event models

The Kafka message is the existing `AddMovie`. [`VenueController.publishAddedMovie`](../../../../../mbooks-quarkus/src/main/java/com/jeet/rest/VenueController.java) sets six fields: `movie` (the title at the time of the event), `date` (the scheduled screening time), `venue`, `screeningId`, `screeningDatesId` and `eventType`. The assignment is `event.screeningDatesId = screeningDateId`: the singular name is a method parameter, not a second payload field. All three actions use this same object and the news events history keeps those field names. `movieDetails` is optional HTTP enrichment, not a Kafka field.

The existing `login_.events` table in `k8infra/mysql_8/Dump20260524.sql` already contains both identifiers:

```sql
-- These existing identifier columns remain unchanged.
`screeningId` varchar(255) DEFAULT NULL,
`screeningDatesId` varchar(255) DEFAULT NULL
```

`screeningId` is a user-managed logical string ID and can be reused. `screeningDatesId` identifies the specific `ScreeningDates` row, remains unchanged on update and is captured before deletion. Carry both on every event. Neither is a message ID or an ordering key. The existing nullable columns are unchanged; incoming events are assumed to contain all fields.

Add an event creation timestamp and the existing event type, which is currently JPA-transient in mbook. This illustrative DDL assumes the proposed test fixture's `events` table has no rows; it is not an instruction to run it or a migration for existing data:

```sql
-- Example only: use a separately approved migration and verified target.
ALTER TABLE login_.events
    ADD COLUMN createdAt DATETIME(6) NOT NULL,
    ADD COLUMN eventType VARCHAR(16) NOT NULL;
```

The existing mbooks `ScreeningDates` entity declares `GenerationType.IDENTITY`, and the `book` schema declares `AUTO_INCREMENT`. Remove the DAO's manual `MAX(screeningDatesId) + 1` calculation and `setScreeningDatesId` call: let the database generate the ID and use the persisted entity's ID in the response and events. Do not change the user-managed `Screen.screenId` primary key.

Lookup requires unique IDs, not increasing IDs: do not reuse a `screeningDatesId` across destructive database resets/restores while retained messages can still refer to the old row. No sequencing requirement, per-screen ordering lock, marker or startup backfill is needed. `createdAt` is the UTC time the producer creates the event, not the screening date. Both Java-serialized `AddMovie` models need the same `LocalDateTime createdAt` field; retain serialization compatibility and persist it unchanged in mbook. Treat the stored value as UTC and expose `eventCreatedAt` with a `Z` suffix.

```java
// Add to both serialized AddMovie models using the same field name and type.
public LocalDateTime createdAt;

// Set in mbooks when creating the event, before publishing.
event.createdAt = LocalDateTime.now(ZoneOffset.UTC);

// In mbook, map createdAt to the new column and keep it out of legacy JSON:
@JsonIgnore
@Column(name = "createdAt", nullable = false, updatable = false)
public LocalDateTime createdAt;

// In mbook, replace the existing @Transient mapping on eventType:
@JsonIgnore
@Column(name = "eventType", nullable = false)
public String eventType;
```

In the mbook model, the mapped timestamp field replaces the plain-field declaration above; do not declare it twice. Replace the existing `eventType` declaration rather than adding a second field. Keep the existing Java `serialVersionUID`. Incoming events are assumed to include their timestamp and type.

Persist the existing String `eventType` unchanged (`created`, `updated` or `deleted`), retaining `@JsonIgnore` for the legacy response. This field alone determines whether the event is eligible for movie lookup. A lookup never changes the event or overwrites its stored `movie`, `venue` or `date`.

The existing mbooks `VenueController.deleteScreen` captures a snapshot before deletion and, after success, publishes `snapshot.movie`, `snapshot.date`, `snapshot.venue`, `snapshot.screeningId` and `snapshot.screeningDatesId`. Preserve `snapshot.date` in the existing event `date` field through serialization and persistence. It is the removed screening's date and time, separate from the event creation timestamp.

For example, `T403` is deleted (`screeningDatesId=273`) and re-added (`275`). If an update for `273` arrives after both messages, store all three under distinct event IDs. The update still refers to `273`; if that row no longer exists, display its stored snapshot with movie details unavailable. Never substitute `275` or suppress a message based on its timestamp, screening ID or arrival order. A redelivered event is also appended; no deduplication or resend mechanism is proposed.

`events_states` is the actual table name. When an event is saved, create an `unread` state for each user whose `news_settings.newsScreening` is exactly `yes`, in the **same transaction** as the event. A user need not be logged in. States are `unread` or `read`. Mark the current summary's unread IDs read when the user chooses **mark all as read**, or mark just one event ID when the user opens that event's detail. Showing or dismissing the banner, viewing the event summary or a type's list, and fetching details do not mark events read.

Current mbook queries use `not_read`; change those predicates to `unread` for the proposed state values. No old-event conversion is planned for this test setup. The legacy `/news/{user}` response still uses its `state` field, not `readStatus`; none of the new HTTP DTOs or stream frames replace the legacy HTTP or WebSocket payloads.

## 2. HTTP contracts

The same four operations are available on both hops. POST bodies are JSON; GET and DELETE have no body. Except for the details stream, the gateway returns the same success response as mbook.

| Method | iOS → AdminServlet | AdminServlet → mbook | Input → success response |
|---|---|---|---|
| GET | `/login/admin/news-events/summary` | `/mbook-1/rest/news-events/summary` | Optional `includeRead` query → `200` JSON with `eventSummaries` |
| POST | `/login/admin/news-events/details` | `/mbook-1/rest/news-events/details` | `{"eventIds":[41,42,43,44]}` → mbook: `200` JSON with `eventDetails`; gateway: `200 application/x-ndjson` (§5) |
| POST | `/login/admin/news-events/mark-read` | `/mbook-1/rest/news-events/mark-read` | `{"eventIds":[43]}` → `200` JSON with `markedReadCount` |
| DELETE | `/login/admin/news-events?eventId=42` | `/mbook-1/rest/news-events?eventId=42` | One `eventId` in the query → `204`, no body |

Only mbook calls the internal `POST /mbooks-1/rest/book/news-events-lookup`: `{"screeningDateIds":["273","276"]}` → `200` JSON with `screeningMatches` (§3).

Follow the existing `getUser` flow: AdminServlet obtains the user and device from its session, checks activation and obtains the device tokens, then forwards through `ServiceClient` and `RequestFilter` using session-derived attributes. For all News Events operations including DELETE, forward the session user in the existing `user` attribute/header, never from the request body, and scope event-state queries to that user. Extend both mbook `CiphertextFilter` and `CookieFilter` to the news events paths with or without the `rest/` prefix. This reuses the existing trust model; XSRF/authentication hardening is explicitly deferred, not a new prerequisite. Preserve legacy activation/status handling, including 300.

### Input and empty-result rules

Validation is deliberately minimal. mbook's controllers are the only place that checks input: they bind typed bodies and parameters and reject a missing required body field. AdminServlet forwards without re-validating, the internal mbooks lookup trusts mbook, and services and DAOs do no argument checks; database constraints are the backstop.

| Input | Proposed contract |
|---|---|
| Summary `includeRead` | Optional query parameter. Only `true` includes this user's already-read events alongside unread ones; if omitted or any other value, return only unread events. mbook binds it as a `boolean`; AdminServlet forwards `Boolean.parseBoolean` of the raw value. There is no error case. |
| Details and mark-read bodies | Reuse one local `EventIdsRequest` record with `eventIds`, an array of JSON integers, bound as a typed body. mbook's controller has one check: a missing body or a missing/null `eventIds` is `400` with `{"error":"invalid_body"}`. Malformed JSON is rejected by the framework with its own `400`. Elements are not validated: null, zero, negative, repeated or unknown IDs simply match nothing. |
| Lookup body | `NewsEventLookupRequest` carries `screeningDateIds`, an array of decimal ID strings, bound as a typed body. The endpoint is internal and mbook sends IDs taken from its own stored events, so mbooks does not validate them; the service converts them with `Integer::valueOf`. A bad body fails with `500`, which mbook reports as `502` `lookup_failed`. |
| Duplicate request IDs | Not normalized in code: the SQL `IN` predicate and the one-row-per-event update treat a repeated requested ID as one, so it yields at most one result/update. This never deduplicates received Kafka events. |
| Valid empty arrays | mbook details returns `{"eventDetails":[]}` and AdminServlet emits only `{"recordType":"complete"}`; mark-read returns `{"markedReadCount":0}`; lookup returns `{"screeningMatches":[]}`. The DAOs have no empty-list special case (Hibernate renders an empty `IN` list as `1=0`); mbook skips only the downstream lookup when it has no screening IDs to resolve. The same responses apply when no IDs match. |
| Absent/unowned event IDs | Ignore valid IDs with no eligible state for the forwarded user; they are not input errors. Details accepts both read and unread states. |
| Summary with no rows | Return `{"eventSummaries":[]}`, not the legacy `{"Info":"No new event"}` response. |
| DELETE `eventId` | One `int` query parameter; AdminServlet forwards the raw string. A missing, unknown, unowned or already deleted ID matches nothing; a non-numeric value is rejected by the JAX-RS parameter conversion before the service runs. Remove only this user's matching state. A retry or an ID with no owned row is a no-op; every handled request returns bodyless `204` after the transaction succeeds. Failures surface. |

Summary, details and lookup are read-only. Retrying them reads current data; it does not mark events read or guarantee identical results. There is no pagination, result cap or batch limit. Summaries and details use **eventId ascending** order; this is stable message ordering, not a commit-order or timestamp-order guarantee.

### Summary and mutations

Example summary (all four rows are unread):

```json
{"eventSummaries":[
  {"eventId":41,"readStatus":"unread","eventType":"created","eventCreatedAt":"2026-05-25T10:00:00Z","movie":"Example","venue":"Cinema A",
   "screeningId":"T403","screeningDatesId":"273","date":"2026-06-02 14:00:00"},
  {"eventId":42,"readStatus":"unread","eventType":"deleted","eventCreatedAt":"2026-05-25T11:00:00Z","movie":"Example","venue":"Cinema B",
   "screeningId":"T404","screeningDatesId":"274","date":"2026-06-03 18:30:00"},
  {"eventId":43,"readStatus":"unread","eventType":"updated","eventCreatedAt":"2026-05-25T12:00:00Z","movie":"Example","venue":"Cinema A",
   "screeningId":"T403","screeningDatesId":"273","date":"2026-06-02 16:00:00"},
  {"eventId":44,"readStatus":"unread","eventType":"created","eventCreatedAt":"2026-05-25T13:00:00Z","movie":"Other movie","venue":"Cinema C",
   "screeningId":"T405","screeningDatesId":"276","date":"2026-06-04 20:00:00"}
]}
```

`eventId` is the mbook event row's `id`, not a screening identifier; several messages may refer to the same screening. `date` is the stored `AddMovie.date`, including the pre-deletion screening time for a `deleted` event. It uses the existing `yyyy-MM-dd HH:mm:ss` snapshot format with no implied timezone. `eventCreatedAt` is the separate UTC event timestamp proposed in §1.

If the user already read event 40 (an earlier `created` event for `T404`), the default unread response omits it. `GET /login/admin/news-events/summary?includeRead=true` includes both 40 (`readStatus: "read"`) and 42 (`readStatus: "unread"`). Saving the screening deletion does not modify event 40 or anyone's state.

Deleted event 42 can be shown immediately from its snapshot. On banner tap, the details POST names all four original unread summary IDs, regardless of which type the user later opens:

```json
{"eventIds":[41,42,43,44]}
```

mbook collects an ordered list of requested screening events for which the forwarded user still has a `read` or `unread` state. iOS retains each opened flow's original summaries and IDs for details and retries across mark-read, removing IDs on successful message deletion. Fetching details does not mark events read. If all collected messages report screening deletions, the stream carries their records without an mbooks call.

Both read actions use the same proposed endpoint and body shape:

```json
{"eventIds":[41,42,43,44]}
```

For **mark all as read**, send the IDs of all unread news events in the current summary; events arriving later are not included. On navigation to one event's detail, send only that event's ID, for example `{"eventIds":[43]}`. IDs are event IDs, not screening IDs: selecting event 43 must not mark event 41 read even though both refer to `T403`.

The server updates only matching `unread` screening-event states owned by the gateway-forwarded user, in one transaction. An unread screening-deletion message can be marked read just like any other. `markedReadCount` counts transitions from `unread` to `read`, not IDs submitted. With all four rows still unread, success is `{"markedReadCount":4}`; retrying the same request returns `{"markedReadCount":0}`. Already-read, absent and unowned IDs contribute zero. After success, update the requested rows locally and reconcile an open full list with a fresh `includeRead=true` summary; refresh the unread banner separately. Keep the selected summary/detail across mark-read. On failure, surface the error and retain the local state until reconciliation.

**Delete a message:** DELETE accepts one numeric `eventId` in the query, no body or owner selector. Remove only that user's `events_states` row for the screening message, whether read or unread. Keep the shared `events` row even when no recipients remain. Collections performed after the deletion commits exclude the message from summaries (regardless of `includeRead`), details and mark-read updates. A details request collected earlier is a snapshot and may still return it; there is no retroactive revocation. After `204`, the local presentation removes its `eventId` from request membership, caches and selection and ignores later callbacks for it. Other devices reconcile on their next fresh fetch. No persistent tombstone or delivery store is introduced. Screening deletion alone has none of these effects.

### Event fields and UI behavior

Both summary and detail carry `eventId` and the six nonnull `AddMovie` fields named in §1. Only the summary adds `readStatus` (the user's `EventState.state`: `read` or `unread`) and `eventCreatedAt` (the event's `createdAt` in UTC). Only the detail adds optional `movieDetails`. `movie` is always the stored title string, never a movie object. `eventType` is the only event discriminator:

| `eventType` | What mbook returns | What iOS shows |
|---|---|---|
| `created` or `updated` | Snapshot plus `movieDetails` if `Screen.movie` resolves by `screeningDatesId`. A missing screening or movie leaves `movieDetails` null or absent. | Keep the **Added** or **Updated** label, venue and date. Show current movie details when present; if a successful detail record has none, keep the snapshot title and indicate that movie details are unavailable. |
| `deleted` | Snapshot only; never look up or attach movie details for this event. | Show the deleted screening's stored `movie`, `venue` and `date` immediately, without waiting for details. |

When present, `movieDetails` has strings `movieId` and `title`, which mbooks supplies and mbook does not re-check. Its `description`, `thumbnailImage`, `largeImage`, `imdbUrl` and `category` are nullable strings and may be omitted. These keys are the same in lookup JSON, event details and NDJSON. A failed HTTP call, a decoding error, or a lookup response that cannot be keyed by `screeningDateId` (missing list, null element, duplicate ID) fails the request: it is not a successful lookup with no matching movie. `eventType` is always `created`, `updated` or `deleted` (`NOT NULL` column, only those values are published); mbook does not re-check it and iOS rejects any other value when decoding.

## 3. mbooks: one ordinary lookup

Add a JSON endpoint using the existing `MovieController` / `MovieService` / `DAO` and mapper/record pattern. mbook collects distinct `screeningDatesId` values from eligible events and sends them as `screeningDateIds` in one request. These are row IDs encoded as strings, not event IDs or logical `screeningId` values:

```json
{"screeningDateIds":["273","276"]}
```

Use one parameterized lookup starting from `Screen` and following `Screen.movie`. The DAO has no empty-list special case: an empty list matches nothing (Hibernate renders an empty `IN` as `1=0`), and mbook skips the call before it reaches this endpoint. Each entry in `screeningMatches` identifies a matching row by `screeningDateId`; omit missing screens. Here `273` resolves and `276` exists but has no current movie:

```json
{
  "screeningMatches":[
    {"screeningDateId":"273","movieDetails":{"movieId":"7","title":"Current movie",
      "description":"Movie description","thumbnailImage":"thumbnail.jpg","largeImage":"large.jpg",
      "imdbUrl":"https://example.com/movie","category":"Drama"}},
    {"screeningDateId":"276","movieDetails":null}
  ]
}
```

The deleted event's `274` is not included. Map the existing movie values into the **new** `movieDetails` object; do not rename entity fields or change `MovieSummaryItem` or its responses:

| Existing movie value | New JSON key | Mapping |
|---|---|---|
| `movieId` | `movieId` | Required string; not an event column or lookup key |
| `name` | `title` | Current movie title, not the stored event's `movie` |
| `detail` | `description` | Description text |
| `thumbnail_picture`, `large_picture` | `thumbnailImage`, `largeImage` | Copy the respective image references unchanged |
| `iMDB_url` | `imdbUrl` | Copy the IMDb URL |
| `Movie.category` | `category` | From the entity; not present in the legacy summary DTO |

Use the same wire contract in each backend's local DTOs; do not add a shared module/library. mbooks retains its manual session/transaction DAO style and maps results before closing the session; do not serialize detached lazy entities.

```java
record NewsEventLookupRequest(List<String> screeningDateIds) {}
record NewsEventLookupResponse(List<NewsEventScreeningDetails> screeningMatches) {}
record NewsEventScreeningDetails(String screeningDateId, NewsEventMovieDetails movieDetails) {}
record NewsEventMovieDetails(String movieId, String title, String description, String thumbnailImage,
                            String largeImage, String imdbUrl, String category) {}
```

For example, the new resource method delegates to the existing `MovieService`:

```java
// Proposed additions inside MovieController and MovieService.
@POST
@Path("/book/news-events-lookup")
@Consumes(MediaType.APPLICATION_JSON)
@Produces(MediaType.APPLICATION_JSON)
public Response findMoviesForScreeningDates(NewsEventLookupRequest request) {
    return responses.ok(movieService.findMoviesForScreeningDates(request));
}

// MovieService: internal endpoint; mbook sends IDs from its own stored events (§2).
public NewsEventLookupResponse findMoviesForScreeningDates(NewsEventLookupRequest request) {
    List<Integer> ids = request.screeningDateIds().stream().map(Integer::valueOf).toList();
    return new NewsEventLookupResponse(dao.findMoviesForScreeningDates(ids));
}
```

The four wire DTOs and the service/DAO methods are proposed additions. `responses`, `movieService` and `dao` refer to existing injected fields.

The proposed screening DAO query uses the current entity relationships:

```sql
-- HQL, not SQL; map to NewsEventScreeningDetails in the DAO.
select s.screeningDates.screeningDatesId, m
from Screen s
left join s.movie m
where s.screeningDates.screeningDatesId in :ids
```

Convert `screeningDateIds` to integers before binding because `ScreeningDates.screeningDatesId` is an integer; serialize that row ID back to a string as `screeningDateId` in the match. Map nonnull `m` to `NewsEventMovieDetails` while the session is open, using the mapping above and `m.getCategory()`; retain null for a missing movie. Use `Screen.movie` rather than assuming `ScreeningDates.movieId` was updated with it.

## 4. mbook: summarize, look up and join

Add methods alongside `NewsController` and `NewsService`; preserve the legacy response shape, including its no-news behaviour. New summaries always use the `eventSummaries` array from §2. For both summary and detail queries, materialize the same ordered `NewsEventSummary` projection from `EventState` and its `AddMovie`: `readStatus` comes from the user's state, and the snapshot fields belong to the event. Both queries order by `eventId` ascending.

`KafkaMoviesListener` passes the deserialized `AddMovie` to `NewsService.saveNewEvent`. When mapping a stored row to `NewsEventSummary`, copy `eventType` unchanged. The column is `NOT NULL` and mbooks publishes only `created`, `updated` or `deleted`, so the mapper does not re-check it. Do not infer the action from a screening ID or a lookup result.

The three screening event types use one append path. Keep the existing method-level `@Transactional` on `NewsService.saveNewEvent`; its call to `DAO.saveNewEvent` participates in that same managed transaction:

```java
@Transactional
public void saveNewEvent(AddMovie event) {
    dao.saveNewEvent(event); // event + subscriber states; no network call here
}
```

Extend `DAO.saveNewEvent` to persist the event (timestamp/type included) and states. The existing `DAO.saveNewEventState(AddMovie)` only persists an event despite its name; do not reuse it to create subscriber states.

```java
// getUser() is a new accessor.
List<NewsSettings> settings = session.createQuery(
        "select n from NewsSettings n join fetch n.user", NewsSettings.class
).getResultList();

session.persist(event);
Set<Integer> owners = new HashSet<>();
for (NewsSettings setting : settings) {
    Logins owner = setting.getUser(); // managed existing login
    if (!owners.add(owner.getId())) {
        throw new IllegalStateException("Duplicate news-settings owner");
    }
    if ("yes".equals(setting.getNewsScreening())) {
        EventState state = new EventState();
        state.setEvent(event);
        state.setLogins(owner);
        state.setState("unread");
        session.persist(state);
    }
}
```

Keep the existing void save. In `KafkaMoviesListener`, live delivery is conditional on the transactional service call returning after commit; its existing subscriber checks still apply:

```java
newsService.saveNewEvent(event);  // throws on failure; no delivery after rollback
deliverScreenNews(event);
```

Store the event even if there are no subscribed users. No device, active-session or WebSocket filter is used for subscriber state creation. Missing settings, `null` and values other than exact `yes` are not subscriptions. Subscription evaluation is read-only; it does not enable settings or create missing preferences. Preserve the duplicate-owner check across all settings: filtering the query to `yes` first could hide a duplicate owner. Do not assume a deployed uniqueness constraint or add a new one/table. `NewsSettings.getUser()` is proposed; current `setUser` and `getNewsScreening` already exist.

For the details request, the proposed DAO query selects both read and unread states:

```sql
-- HQL: loginId is resolved from the forwarded user, not the body.
select es from EventState es
join fetch es.event e
join es.logins lo
where lo.id = :loginId and es.state in ('unread', 'read')
  and e.id in :eventIds
order by e.id
```

Bind both parameters. Summary queries omit the event-ID predicate but always keep `lo.id = :loginId`. With `includeRead=true` retain the two-state predicate above; otherwise select only `es.state = 'unread'`. In the existing injected DAO, add a separate method-level `@Transactional` collection method that returns materialized DTOs, not entities or split collections:

```java
// DAO: `hql` is the query above; use the same mapper as GET summary.
@Transactional
public List<NewsEventSummary> findNewsEventsForUser(int loginId, List<Integer> eventIds) {
    return session.createQuery(hql, EventState.class)
            .setParameter("loginId", loginId)
            .setParameter("eventIds", eventIds)
            .getResultList().stream()
            .map(this::mapToNewsEventSummary)
            .toList();
}
```

`NewsService` details orchestration is **not `@Transactional`**, and its controller/caller must not supply an outer transaction. The separate injected DAO call finishes its transaction before the mbooks network wait. Summary collection likewise materializes DTOs inside its own transaction. There is no database lock or transaction spanning the stream.

For `POST /mark-read` under the news-events path, add a transactional mbook service method that accepts event IDs and updates only the current user's unread states. For example:

```sql
-- HQL: loginId is resolved from the forwarded user.
update EventState es
set es.state = 'read'
where es.logins.id = :loginId and es.event.id in :eventIds
  and es.state = 'unread'
```

Bind the requested event IDs and the forwarded user's login ID; return the affected row count as `markedReadCount`. An empty or non-matching list updates nothing and returns `{"markedReadCount":0}`. AdminServlet forwards the request through the existing session and service flow.

For message deletion, `deleteMessageForUser(loginId, eventId)` binds both parameters in one transaction. No state predicate is needed and neither `AddMovie` nor `ScreeningDates` is deleted:

```sql
delete from EventState es
where es.logins.id = :loginId and es.event.id = :eventId
```

Use Quarkus REST Client for the mbook → mbooks call. mbook currently uses RESTEasy Classic, so add the compatible Classic client and Jackson extensions to its Maven dependencies rather than changing the server stack:

```xml
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-resteasy-client</artifactId>
</dependency>
<dependency>
    <groupId>io.quarkus</groupId>
    <artifactId>quarkus-resteasy-client-jackson</artifactId>
</dependency>
```

Define a blocking client for the proposed mbooks endpoint:

```java
import jakarta.ws.rs.Consumes;
import jakarta.ws.rs.POST;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.Produces;
import jakarta.ws.rs.core.MediaType;
import org.eclipse.microprofile.rest.client.inject.RegisterRestClient;

@Path("/rest/book")
@RegisterRestClient(configKey = "mbooks-news-events")
@Consumes(MediaType.APPLICATION_JSON)
@Produces(MediaType.APPLICATION_JSON)
public interface MbooksNewsEventsClient {
    @POST
    @Path("/news-events-lookup")
    NewsEventLookupResponse findMoviesForScreeningDates(NewsEventLookupRequest request);
}
```

Inject it into the mbook service with `@Inject @RestClient MbooksNewsEventsClient mbooksClient`. Configure the base URL and connection/read timeouts through deployment settings, for example:

```properties
quarkus.rest-client.mbooks-news-events.url=${MBOOKS_BASE_URL}
quarkus.rest-client.mbooks-news-events.connect-timeout=${MBOOKS_CONNECT_TIMEOUT_MS}
quarkus.rest-client.mbooks-news-events.read-timeout=${MBOOKS_READ_TIMEOUT_MS}
```

Set `MBOOKS_BASE_URL` to the mbooks service base including its `/mbooks-1` root, so the client path resolves to `/mbooks-1/rest/book/news-events-lookup`. The timeout values are in milliseconds. HTTP, connection and decoding failures must surface as failures, not empty lookup results. This client choice does not change AdminServlet's existing downstream client.

### Enrich the snapshot by `eventType`

`NewsEventDetails` is an HTTP response, not a second Kafka event. Copy the six `AddMovie` fields and attach the optional current movie object under its own name:

```java
record NewsEventDetails(int eventId, String movie, String date, String venue, String screeningId,
                  String screeningDatesId, String eventType, NewsEventMovieDetails movieDetails) {}
record NewsEventDetailsResponse(List<NewsEventDetails> eventDetails) {}
```

The service filters only the **lookup IDs**, never the event list. Since mbooks publishes only the three allowed values, excluding `deleted` selects exactly `created` and `updated`:

```java
List<NewsEventSummary> events = dao.findNewsEventsForUser(loginId, request.eventIds());
List<String> screeningDateIds = events.stream()
        .filter(event -> !"deleted".equals(event.eventType()))
        .map(NewsEventSummary::screeningDatesId)
        .distinct()
        .toList();

NewsEventLookupResponse lookup = screeningDateIds.isEmpty()
        ? new NewsEventLookupResponse(List.of())
        : mbooksClient.findMoviesForScreeningDates(new NewsEventLookupRequest(screeningDateIds));

// A duplicate screeningDateId makes toMap throw; mbook reports it as 502 lookup_failed.
Map<String, NewsEventScreeningDetails> matchesById = lookup.screeningMatches().stream()
        .collect(Collectors.toMap(NewsEventScreeningDetails::screeningDateId, Function.identity()));
List<NewsEventDetails> eventDetails = events.stream()
        .map(event -> {
            var item = "deleted".equals(event.eventType()) ? null : matchesById.get(event.screeningDatesId());
            return new NewsEventDetails(event.eventId(), event.movie(), event.date(), event.venue(),
                    event.screeningId(), event.screeningDatesId(), event.eventType(),
                    item == null ? null : item.movieDetails());
        })
        .toList();
return new NewsEventDetailsResponse(eventDetails);
```

Join the match's `screeningDateId` to the stored event's `screeningDatesId`, never the reusable `screeningId`. A `deleted` event stays in its original position and receives no `movieDetails`, even if another event caused the same row ID to be looked up. No grouping or final sort is needed.

The complete mbook response sent to AdminServlet has one detail per event:

```json
{"eventDetails":[
  {"eventId":41,"eventType":"created","movie":"Example","date":"2026-06-02 14:00:00","venue":"Cinema A","screeningId":"T403","screeningDatesId":"273",
   "movieDetails":{"movieId":"7","title":"Current movie","description":"Movie description","thumbnailImage":"thumbnail.jpg","largeImage":"large.jpg","imdbUrl":"https://example.com/movie","category":"Drama"}},
  {"eventId":42,"eventType":"deleted","movie":"Example","date":"2026-06-03 18:30:00","venue":"Cinema B","screeningId":"T404","screeningDatesId":"274"},
  {"eventId":43,"eventType":"updated","movie":"Example","date":"2026-06-02 16:00:00","venue":"Cinema A","screeningId":"T403","screeningDatesId":"273",
   "movieDetails":{"movieId":"7","title":"Current movie","description":"Movie description","thumbnailImage":"thumbnail.jpg","largeImage":"large.jpg","imdbUrl":"https://example.com/movie","category":"Drama"}},
  {"eventId":44,"eventType":"created","movie":"Other movie","date":"2026-06-04 20:00:00","venue":"Cinema C","screeningId":"T405","screeningDatesId":"276","movieDetails":null}
]}
```

Events 41 and 43 share one lookup but keep their separate messages and screening times. Neither 42 nor 44 has movie details. The difference is already in `eventType`: 42 reports a deletion; 44 still reports a creation and keeps the title "Other movie". A missing lookup row for `276` would give the same detail as the null movie in §3.

## 5. dalogin: stream from AdminServlet

Extend the exact servlet mappings and the **existing sealed `AdminRoute`** with `GetNewsEventsSummary`, `GetNewsEventsDetails`, `MarkNewsEventsRead` and `DeleteNewsEventMessage` records, then extend `mainAdminServiceDispatcher` exhaustively. Keep its existing method-not-allowed handling; do not create a second router. Dispatch the two POSTs to `details` and `mark-read` respectively, forwarding the `eventIds` JSON body. For GET summary, convert the raw `includeRead` query value with `Boolean.parseBoolean` and forward that filter via `ServiceClient`, never an owner selector. For DELETE, forward the single `eventId` as the raw string (mbook owns the parsing) and preserve the bodyless `204`. Keep current `/admin`, news-settings and 300 behaviour.

For details, read the **entire** mbook response and check its status before starting the stream. Use the existing `ServiceClient` String/`Response` boundary with `org.json`; AdminServlet does not re-validate event fields, mbook owns them. `getJSONArray("eventDetails")` fails on a malformed envelope, so that failure is a gateway `502` before any frame is written. Close the upstream `Response` and client; forward upstream errors using existing conventions. The mbook envelope's `eventDetails` is an array; in a gateway frame `eventDetails` is **one unchanged object** from that array. Outer `recordType` describes the frame; inner `eventType` is the screening action from Kafka.

```java
JSONArray eventDetails = NewsEventsResponses.eventDetails(body);
response.setStatus(HttpServletResponse.SC_OK);
response.setContentType("application/x-ndjson");
response.setCharacterEncoding("UTF-8");
response.setHeader("Cache-Control", "no-store");

ServletOutputStream output = response.getOutputStream();
for (int i = 0; i < eventDetails.length(); i++) {
    JSONObject line = new JSONObject()
            .put("recordType", "detail")
            .put("eventDetails", eventDetails.getJSONObject(i));
    output.write(line.toString().getBytes(StandardCharsets.UTF_8));
    output.write('\n');
    response.flushBuffer();
}

JSONObject complete = new JSONObject().put("recordType", "complete");
output.write(complete.toString().getBytes(StandardCharsets.UTF_8));
output.write('\n');
response.flushBuffer();
```

The servlet container owns its output stream. In the outer error handler, use normal HTTP error handling (502 for a gateway failure) only when the response is **not committed**; after commitment, stop on a broken connection. Send a terminal `error` record only if a partial failure occurs and the stream is still writable. Never send `complete` on failure.

An illustrative successful stream, one object per line:

```ndjson
{"recordType":"detail","eventDetails":{"eventId":41,"eventType":"created","movie":"Example","date":"2026-06-02 14:00:00","venue":"Cinema A","screeningId":"T403","screeningDatesId":"273","movieDetails":{"movieId":"7","title":"Current movie","description":"Movie description","thumbnailImage":"thumbnail.jpg","largeImage":"large.jpg","imdbUrl":"https://example.com/movie","category":"Drama"}}}
{"recordType":"detail","eventDetails":{"eventId":42,"eventType":"deleted","movie":"Example","date":"2026-06-03 18:30:00","venue":"Cinema B","screeningId":"T404","screeningDatesId":"274"}}
{"recordType":"detail","eventDetails":{"eventId":43,"eventType":"updated","movie":"Example","date":"2026-06-02 16:00:00","venue":"Cinema A","screeningId":"T403","screeningDatesId":"273","movieDetails":{"movieId":"7","title":"Current movie","description":"Movie description","thumbnailImage":"thumbnail.jpg","largeImage":"large.jpg","imdbUrl":"https://example.com/movie","category":"Drama"}}}
{"recordType":"detail","eventDetails":{"eventId":44,"eventType":"created","movie":"Other movie","date":"2026-06-04 20:00:00","venue":"Cinema C","screeningId":"T405","screeningDatesId":"276","movieDetails":null}}
{"recordType":"complete"}
```

The only terminal shapes are `{"recordType":"complete"}` and the failure terminal below. Neither has an `eventDetails` key; a `detail` frame requires a nonnull `eventDetails` object.

```ndjson
{"recordType":"error"}
```

Successful empty details emit just `{"recordType":"complete"}`. An `error` terminal means failure; EOF without a terminal means interruption, even if some detail lines arrived. Never append further records after a terminal.

## 6. iOS: summary first, details as they arrive

`MenuVC` fetches unread summaries for the banner. Showing or dismissing it sends no details request. A tap opens the event summary and starts one details request for all original unread IDs. The summary shows only present types, in order: Added (`created`), Updated (`updated`), Deleted (`deleted`). Selecting a type filters the same in-memory list; selecting an event opens it by `eventId`. Neither action starts another details request or waits for the stream to finish. Rows and an open event update when their details arrive.

The **whole summary panel**, including header, rows, padding and background, must be no taller than 25% of the window showing the menu (`view.window.bounds.height`). It shrinks to its content when smaller; when constrained, keep the header visible and scroll only the type rows. Recalculate after window-size changes. This limit does not apply to the banner, list or event. Keep modal-safe navigation with a close action and leave live-event toasts unchanged.
Place the panel where the banner appeared (top by default; bottom placement is also supported by its presenter, not a user setting). Present the type list in its own navigation controller rather than assuming `MenuVC` has one.
Reuse the existing `EventBanners/ScreenEventsSummaryBannerView` for the unread banner, fed a counts-only `ScreenEventsSummary` (see the wiring below). Do not reuse `ScreenEventPresentationCoordinator.openSummaryDetails` or `ScreenEventsViewController`: the first pushes on the host's optional navigation controller, and their `ScreenEvent` rows carry no `eventId`, read state or details. `showSummary` ignores an empty summary, so dismiss the banner explicitly when a refresh returns no unread events.

For the fixture in §2, the panel contains Added (2), Updated (1) and Deleted (1); Added lists events 41 and 44. In an 852-point window the panel cap is 213 points; in a 393-point window it is 98.25 points. This is a layout requirement, not a new presentation setting.

Use the existing `LoginGatewayService`, `Endpoint`, session headers, injected `URLSession` and main-actor ownership. Screens use a `NewsEventsViewModel`; the ViewModel uses `NewsEventsDataManager.shared`, which calls the gateway. The DataManager owns request/framing logic but no screen state; the ViewModel owns one ordered list. The full list calls the same summary endpoint with `includeRead=true`, even when there is no unread banner. If that summary is nonempty, its flow starts one details request for all returned IDs.
Register the shared manager through the existing `AppDelegate.bootstrapDataManagers()` injection.

### Models and transport

The wire models stay local to the feature. `NewsEventSummary` decodes `eventId`, the six snapshot fields, `readStatus` and `eventCreatedAt`. `NewsEventDetails` decodes `eventId`, the six snapshot fields and optional `movieDetails`; it does not require either summary-only field. Decode `eventType` as `NewsEventType` and map it to the existing `ScreenEventType` (`created` → `.added`) for titles, icons, tints and row order, as `WebSocketManager.decodeScreenEvent` does. For each NDJSON line, switch on `recordType`: decode `eventDetails` as one `NewsEventDetails` for `detail`; require the key to be absent for `complete` and `error`. Reject malformed frames rather than treating them as empty results.

Add the streaming method inside `APIClient.swift`, because its `session`, `headers` and `baseURL` are private. Base it on `session.bytes(for:)` and newline-delimited UTF-8 lines; leave existing buffered callers unchanged. Keep existing HTTP status and error mapping. Build News Events endpoints with `cacheKey: nil`, like `getNewsScreen`: `APIClient` caches keyed GET responses, which would show a stale banner. Use buffered `requestData`/status-only handling for the bodyless DELETE `204`, not a JSON response decoder.

### ViewModel/DataManager example

The sketch shows the ownership and stale-update guards without prescribing UIKit layout classes or a second state/cache layer:

```swift
enum NewsEventReadStatus: String, Decodable { case read, unread }
struct NewsEventsSummaryResponse: Decodable { let eventSummaries: [NewsEventSummary] }
struct MarkReadResponse: Decodable { let markedReadCount: Int }
struct NewsEventMovieDetails: Decodable {
    let movieId, title: String
    let description, thumbnailImage, largeImage, imdbUrl, category: String?
}

/// Wire `eventType`; display reuses the existing EventBanners `ScreenEventType`.
enum NewsEventType: String, Decodable, CaseIterable {
    case created, updated, deleted

    var display: ScreenEventType {
        switch self {
        case .created: .added
        case .updated: .updated
        case .deleted: .deleted
        }
    }
}

@MainActor
final class NewsEventsDataManager: SharedDataManager, HasAppServices {
    static let shared = NewsEventsDataManager()
    static var domain: String { "NewsEvents" }
    var appServices: AppServices!

    private init() {}

    private var gateway: LoginGatewayService { appServices.loginGateway }

    func summaries(includeRead: Bool = false) async throws -> [NewsEventSummary] {
        do {
            // Gateway omits the query item for false; sends includeRead=true for true.
            let response: NewsEventsSummaryResponse = try await gateway.getNewsEventsSummary(includeRead: includeRead)
            return response.eventSummaries
        } catch { throw handleError(error) }
    }

    func streamDetails(_ ids: [Int], onDetail: (NewsEventDetails) -> Void) async throws -> Bool {
        do {
            let lines = try await gateway.newsEventsDetailLines(eventIds: ids)
            // `consumeDetails` decodes the frame rules above and returns true only for `complete`.
            return try await consumeDetails(lines, onDetail: onDetail)
        } catch {
            if Task.isCancelled { throw error }
            throw handleError(error)
        }
    }

    func markRead(_ ids: [Int]) async throws {
        do { let _: MarkReadResponse = try await gateway.markNewsEventsRead(eventIds: ids) }
        catch { throw handleError(error) }
    }

    func deleteMessage(_ id: Int) async throws {
        do { try await gateway.deleteNewsEventMessage(id) }
        catch { throw handleError(error) }
    }
}

@MainActor
final class NewsEventsViewModel {
    struct Item {
        let summary: NewsEventSummary
        var detail: NewsEventDetails? = nil
        var readStatus: NewsEventReadStatus
        var id: Int { summary.eventId }
    }

    struct State {
        var items: [Item] = []
    }

    private let data: NewsEventsDataManager
    private(set) var state = State()          // summary order; details merge in place
    private var requestedIDs = Set<Int>()
    private var generation = 0
    private var streamTask: Task<Void, Never>?
    var onStateChange: ((State) -> Void)?
    var onError: ((Error) -> Void)?
    var onIncompleteStream: (() -> Void)?

    init(data: NewsEventsDataManager) { self.data = data }

    deinit { streamTask?.cancel() }

    func openUnread(_ summaries: [NewsEventSummary]) {
        state.items = summaries.map { Item(summary: $0, readStatus: $0.readStatus) }
        requestedIDs = Set(state.items.map(\.id))
        onStateChange?(state)
        startDetails()
    }

    func startDetails() {
        streamTask?.cancel()                  // retry replaces the prior stream
        generation += 1
        let current = generation
        let ids = requestedIDs.sorted()
        guard !ids.isEmpty else { return }
        let data = data                       // capture the manager, not the ViewModel, across suspension
        streamTask = Task { @MainActor [weak self] in
            do {
                let complete = try await data.streamDetails(ids) { detail in
                    self?.merge(detail, generation: current)
                }
                guard let self, current == generation else { return }
                if !complete { onIncompleteStream?() }
            } catch {
                guard let self, current == generation else { return }
                onError?(error)
            }
        }
    }

    private func merge(_ detail: NewsEventDetails, generation current: Int) {
        guard current == generation, requestedIDs.contains(detail.eventId),
              let index = state.items.firstIndex(where: { $0.id == detail.eventId }) else { return }
        state.items[index].detail = detail
        onStateChange?(state)
    }

    func markRead(_ ids: [Int]) async throws {
        try await data.markRead(ids)
        for index in state.items.indices where ids.contains(state.items[index].id) {
            state.items[index].readStatus = .read
        }
        onStateChange?(state)
        // Reconcile an open full list with summaries(includeRead: true); refresh the unread banner separately.
    }

    func deleteMessage(_ id: Int) async throws {
        try await data.deleteMessage(id)      // remove only after successful 204
        requestedIDs.remove(id)
        state.items.removeAll { $0.id == id }
        onStateChange?(state)
    }

    func close() {
        generation += 1                         // invalidate callbacks before cancellation
        streamTask?.cancel()
        streamTask = nil
        requestedIDs.removeAll()
        state = State()
        onStateChange?(state)
    }
}
```

The screen wiring is intentionally small; the screen builders below are ordinary UIKit presentation code:

```swift
// Unread banner: reuse the existing view with counts only; display IDs are not message IDs.
banner.configure(with: ScreenEventsSummary(events: unreadSummaries.map {
    ScreenEvent(id: "news-event-\($0.eventId)", type: $0.eventType.display, title: $0.movie)
}))

// Banner tap: show the summary and start its one details request.
let viewModel = NewsEventsViewModel(data: .shared)
viewModel.onStateChange = { render($0) }
viewModel.onError = { presentError($0) }
showSummary()
viewModel.openUnread(unreadSummaries)

// Summary rows: present types only, labelled with ScreenEventType's title, icon and tint.
let presentTypes = NewsEventType.allCases.filter { type in
    viewModel.state.items.contains { $0.summary.eventType == type }
}

// Summary type row: filter the same list; do not request details again.
let eventsOfType = viewModel.state.items.filter { $0.summary.eventType == selectedType }
showTypeList(eventsOfType)

// Event row: show the snapshot immediately and mark only that message read.
showEvent(selectedEvent)
Task { try await viewModel.markRead([selectedEvent.id]) }

// Mark all uses the current summary's unread event IDs, not the visible type.
let unreadIDs = viewModel.state.items.filter { $0.readStatus == .unread }.map(\.id)
Task { try await viewModel.markRead(unreadIDs) }
```

The snippet omits the routine UIKit view builders and gateway/parser helper bodies; §2 and the frame rules above define their contracts.

After a successful mark-read, preserve the open selection and reconcile an open full list with `summaries(includeRead: true)`; refresh the unread banner with `summaries()`. `markedReadCount` is not a list of IDs. A failed mark-read or delete remains visible as an error and does not appear successful.

Render by `eventType`: show a `deleted` snapshot immediately and never wait for movie lookup. For `created`/`updated`, retain the snapshot title, venue and date, adding current movie details when present. A successful response with no screen/movie shows “Movie details unavailable”; request/decoding failures remain errors.

Offer message deletion for read and unread rows. After its `204` succeeds, remove only that ID from the local list and request membership; later callbacks for it are ignored. Do not retain a persistent tombstone or claim that a response already collected by the server is revoked.

Closing the whole flow, retrying, replacing it, or logging out cancels/invalidates its stream. Moving between summary, type list and event does not. Closing the flow refreshes the unread banner; logout does not. The independent full-list flow is not cancelled when the banner flow closes.

## 7. Event maintenance

No event-retention, truncation or lifecycle management is part of this feature. User deletion removes only that user's message state; the shared event history remains append-only.

## 8. Implementation boundary

This is a documentation example, not application code. The News Events sections in the plan and tasks link to this example for detailed behavior rather than restating its contracts. This authoring stage checks document examples, contract consistency and diff scope only; it does not execute SQL, build, test, start services or deploy. A future implementation's compile-only gate remains conditional on separate authorization; stream terminals and interruption handling are contracts, not runtime verification performed here.
