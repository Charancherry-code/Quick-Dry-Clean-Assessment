# Answers

## 1.

Right now `OrdersService` keeps everything in a module-level `const ORDERS: Order[]` array and `findAll`/`findOne` just read from it. That's fine for a demo, but it has three problems at scale: the data dies on restart, every request shares one mutable array (no isolation, race conditions once we add writes), and `findOne` does an O(n) linear scan that gets slower as orders grow.

For production I'd put a real datastore behind a repository so the service stops talking to raw data structures. Concretely:

- **Persistence:** PostgreSQL with two tables (`orders` and `garments`, garments referencing `order_id`), since the data is relational and we'll want transactional integrity when a garment status changes or billing is involved. An ORM like TypeORM or Prisma fits the NestJS ecosystem cleanly.
- **Repository layer:** Introduce an `OrdersRepository` (interface + concrete implementation) injected into `OrdersService`. The service then holds business logic and the repository handles data access. This is also what makes the code testable — you can swap in a fake repo in unit tests instead of mutating a global array.
- **Indexing & queries:** Index `orders.id`, `garments.status`, and `garments.order_id`. The garment-status summary from task 1, which currently iterates every order/garment in memory, becomes a `GROUP BY status` query so the database does the aggregation instead of the Node event loop.
- **Concurrency:** With real writes, use DB transactions and optimistic locking (a `version`/`updatedAt` column) so two staff members updating the same order don't silently clobber each other. Pagination (`LIMIT/OFFSET` or keyset) on `GET /api/orders` so we never load thousands of rows at once.

The key shift is that the service should depend on an abstraction, not on a concrete in-memory array, which is what lets the storage evolve without rewriting business logic.

## 2.

The current `getOrder` returns `Order | { error: string }` with a 200 status either way. The tradeoff: it's simple and avoids throwing, but it pushes the burden onto every caller to discriminate the union, and — more importantly — it lies over HTTP. A "not found" comes back as `200 OK`, so clients, proxies, and monitoring can't tell success from failure by status code. The frontend's `fetch` check `if (!res.ok)` would never trigger for a missing order, and the typed shape `Order | { error: string }` forces awkward narrowing on the client.

For a real POS/ordering API I'd:

- **Use HTTP semantics:** throw NestJS's built-in `NotFoundException` (→ `404`) when the order doesn't exist. Nest's exception filter turns that into a consistent error body (`{ statusCode, message, error }`). Validation failures → `400`, auth → `401/403`, and so on.
- **Keep the success type clean:** the handler's return type becomes just `Order`. Error paths go through exceptions/filters, not the return value, so the contract isn't a confusing union.
- **Standardize error shape:** a single error envelope across the API (ideally an `errorCode` field, not just a human string, so clients can branch on a stable code rather than parsing a message).
- **Validate the input:** `:id` should be validated (a `ParseUUIDPipe` or a format check) so malformed ids fail fast with `400` instead of falling through to a generic not-found.

Net result: callers rely on status codes, the happy-path type is honest, and observability tools can actually see failures.

## 3.

The fetch is currently inlined in `App.tsx`'s `useEffect` with the URL hardcoded (`http://localhost:3001/api/orders`) and `orders`/`loading`/`error` managed by hand. For one call it's readable, but it doesn't scale: every new endpoint copy-pastes the same try/catch/loading dance, the base URL is duplicated, and `App` ends up owning both data-fetching and rendering.

How I'd restructure as it grows into a dashboard:

- **API/service layer:** a small `api/orders.ts` module with functions like `getOrders()`, `getOrder(id)`, `getGarmentStatusSummary()`, plus a shared client that holds the base URL (from an env var / config, not hardcoded). UI components never call `fetch` directly.
- **Custom hooks:** a `useOrders()` hook that encapsulates the loading/error/data state so `App` just consumes `{ orders, loading, error }`. Repeating that pattern per resource keeps components thin.
- **A data-fetching library:** for a real dashboard I'd reach for React Query (TanStack Query) or SWR. They give caching, request deduplication, background refetch, and pagination/`keepPreviousData` out of the box — which is exactly what you want when filters and pagination start firing many overlapping requests. It also removes most of the manual `useState`/`useEffect` boilerplate.
- **State for filters/pagination:** keep filter and page state in the URL query string (or a reducer) so views are shareable/bookmarkable and a refresh doesn't reset the dashboard. The `selectedStatus` filter I added in task 2 is a good example — at small scale it lives fine in component state, but as filters multiply it belongs in URL/query state and ideally the filtering moves server-side via query params.
- **Folder structure:** split into `api/`, `hooks/`, `components/`, and `types/` so concerns don't pile up in `App.tsx`.

## 4.

Looking at the current `Order` and `Garment` types, they're deliberately thin:

```ts
interface Garment { id; description; status; }
interface Order  { id; customerName; createdAt; garments[]; }
```

Edge cases / missing fields I notice:

- **Status is a flat enum with no history.** `GarmentStatus` only stores the *current* state. There's no transition history, no timestamp per transition, and nothing prevents an invalid jump (e.g. `delivered` → `received`). Real operations need an audit trail ("when did it become ready?") and a state machine guarding legal transitions. There's also no terminal/exception states like `lost`, `damaged`, `on_hold`, or `ready_for_redo`.
- **No money/billing.** Nothing captures price per garment, service type (wash vs. dry-clean vs. press), tax, discounts, payment status (unpaid/paid/refunded), or invoice linkage. A laundry order is fundamentally a billable transaction.
- **No customer model.** `customerName` is a bare string — no customer id, phone, address, or link to a customer record. That breaks as soon as you need repeat customers, contact for "ready" notifications, or prepaid packages.
- **No delivery info.** No pickup/delivery flag, address, slot, driver, or delivery status — yet delivery is one of the named workflows.
- **No prepaid packages.** Nothing models a customer buying a package/credits that orders draw down from.
- **Missing operational fields:** `updatedAt`, `dueDate`/promised date, store/branch id (multi-location), staff/operator id, garment attributes (color, fabric, defects noted at intake, tags/barcodes for physical tracking), and order-level status derived from its garments.

How I'd evolve it: introduce a proper `Customer` entity referenced by `customerId`; give `Garment` a `serviceType`, `price`, `defects`/`notes`, and a `statusHistory: { status, at, by }[]` instead of a single field; add an `Order`-level `dueDate`, `storeId`, `payment`, and a `delivery` sub-object; model billing (`Invoice`/`LineItem`) and `PrepaidPackage` as separate entities the order references. And enforce status transitions through a small state machine rather than trusting whatever value gets written.

## 5.

Treating these methods as AI-generated-then-lightly-edited, the risks I'd watch for here specifically:

- **Plausible-but-shadowed routing.** This codebase is a perfect example: if `GET /api/orders/summary` is declared *after* `@Get(':id')`, Nest matches `:id` first and "summary" silently becomes an order id lookup that 404s. AI happily generates routes in any order and it still "looks right." (I deliberately put `summary` before `:id` in the controller and confirmed the route map and a live request.)
- **Weak/incorrect contracts.** The existing `Order | { error: string }` with a 200 status is the classic AI shortcut that looks fine but is wrong over HTTP (covered in Q2). AI tends to optimize for "compiles and returns something."
- **Shared mutable state & concurrency.** A module-level `ORDERS` array reads fine but is unsafe the moment writes and concurrent users arrive — AI rarely flags that.
- **Edge cases skipped.** Empty arrays, missing fields, `null`/`undefined`, statuses not in the label map. The task-1 summary, for instance, must return `{}` (not crash) when there are no garments.
- **Hallucinated APIs / outdated patterns / subtle type holes** (`any`, like the `catch (e: any)` in `App.tsx` that swallows error typing).

Review/debug practices before shipping: read every line and make sure I can explain *why* it works, not just that it runs; check the actual behavior (I built the server and curled both endpoints rather than trusting the diff); write unit tests around edge cases (no orders, unknown status, ordering of routes); turn on strict typing and linting and remove `any`; verify HTTP status codes and error shapes; and do a security/concurrency pass on anything touching shared state or input. Basically: AI output is a draft to be verified, not trusted.

## 6.

Currently everything is request/response REST — the frontend does a one-shot `fetch` in `useEffect` and never hears about changes after that. To show garments moving through statuses in near real time, there are three realistic options, in increasing order of effort:

- **Polling:** have the client re-fetch `GET /api/orders` (or the new `/api/orders/summary`) on an interval, e.g. every few seconds, or use React Query's `refetchInterval`. Pros: zero backend change, trivial, works through any proxy. Cons: latency = poll interval, wasted requests when nothing changes, doesn't scale well with many dashboards open. Good enough for a board that tolerates a few seconds of lag.
- **Server-Sent Events (SSE):** the server keeps an open HTTP stream and pushes status-change events to the client (`EventSource`). Nest supports SSE endpoints directly. Pros: real-time, one-directional which is exactly what a status board needs, rides normal HTTP, auto-reconnect built in. Cons: one-way only, connection limits per browser. This is the sweet spot for a read-only "garments moving through statuses" board.
- **WebSockets:** full duplex via `@nestjs/websockets`/Socket.IO. Pros: lowest latency, bidirectional (useful if staff also act on the board). Cons: more infrastructure — sticky sessions / a pub-sub backplane (Redis) once you run multiple server instances, heavier than needed for a read-only view.

Whichever transport, the real architectural change is that a status update has to *emit an event*. Today a status lives in the in-memory array with no notification. I'd centralize status changes in the service so each transition publishes to a message bus / Redis pub-sub, and the SSE/WebSocket layer fans that out to connected clients. Tradeoffs to weigh: simplicity vs. latency (polling is simplest, SSE/WS are tighter), connection scaling and the need for a pub-sub backplane across instances, auth on long-lived connections, and reconnect/missed-event handling (clients should be able to re-sync on reconnect). For this dashboard I'd start with polling or SSE and only reach for WebSockets if bidirectional interaction becomes a requirement.
