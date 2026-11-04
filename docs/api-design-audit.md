# Bot-author API design audit

Reviewed 2026-11-04 on `experimental/cli`, commit `8d21c73`, including existing uncommitted CLI changes. This reviews the author-facing TypeScript API, exports, CLI templates, documentation, and native boundary. Proposed syntax below is a design proposal, not an implemented API. No existing implementation was changed.

## Diagnosis

The API has three competing models: a convenient command API, a component/pipeline API, and a generic listener/event API. The convenient layer does not consistently hide the other layers. Authors must understand routing internals to perform ordinary tasks, and documentation sometimes describes a different API from the implementation.

Prioritize working, predictable task paths over adding more convenience methods.

## Surface inventory

| Task | Current surface | Assessment |
| --- | --- | --- |
| Configure and connect | `new MatrixBot(options)` | Straightforward entry point; auth, permissions, utilities and framework configuration are mixed together. Requires nonempty admins and recovery key even for a minimal bot. |
| Start and stop | `start(callback?)`, `stop()` | `start()` waits until shutdown, not readiness; `stop()` is synchronous with no completion contract. |
| Register a command | `bot.command(match, ...pipeline)` | Good basic shape; cannot supply description, permissions or room restrictions through this shorthand. |
| Command metadata and access | `new Command(...)`, `new CommandGroup(...)` | Requires switching to a separate construction/registration model for ordinary needs. |
| Group commands | `bot.group(match)`, `group.command`, `group.default` | Useful one-level grouping; no recursive group API. |
| Attach middleware | command pipelines; group `.use`; listener pipelines | Different callback signatures; group `.use` is fallback behavior, not inherited middleware. No global middleware registration. |
| Compose modules | `bot.use(fn)`, `useCommandGroup`, `useListener` | `.use` means different things depending on receiver. Async plugin callbacks can be accepted by TypeScript's void-return assignability but their promises are discarded. |
| Listen to Matrix messages | `bot.on.message/image/file/video/audio/notice/server_notice/poll/pollVote/pollEnd` | Discoverable namespace, but callback receives `(event, actions)`, unlike commands and most docs. `.message` matches all supported message types. |
| Advanced listeners | `new Listener({triggers,...}).use(...)` | Adds a second registration vocabulary, different filtering capabilities and public normalized internals. |
| Send and reply | `ctx.send.*`, `ctx.reply.*` | Custom promise-like chains obscure execution and return values. Reply supports only text/Markdown. |
| Send without incoming message | No public text/media send API on `MatrixBot` | Blocks ordinary scheduled notifications and webhook responses to a known room. |
| Media | `send.media/image/file/video`, `downloadMedia` | Helpful file-path/bytes inputs; audio is accepted by `MediaKind` but generic media sending routes it to file. |
| Poll lifecycle | `send.poll`, `on.pollVote`, `on.pollEnd`, `closePoll` | Capable, but identifiers, tagging and different result shapes must be assembled manually. |
| React and redact | `ctx.message.react/redact` | Clear for the current event; no corresponding high-level arbitrary-event API. |
| Session state | `ctx.session` | Untyped memory object, per user/room, with fixed inactivity cleanup; not durable storage. |
| Conversations | `ctx.prompt` | Convenient first step; implicit event consumption, cancellation and concurrent prompt rules. |
| External events | `on.webhook`, `webhook`, `emitExternal` | Actually an in-process event adapter; no HTTP server or request verification is supplied. |
| Schedules | `on.schedule`, `schedule`, schedule triggers | Duplicate entry points, weak validation, shared-source routing defect, no job handle. |
| Errors and logging | constructor `logger`, `onError` | Useful hooks, but errors have only runtime/dispatch phases, no route/job identity or typed codes. |
| Help and documentation | utility `!help`, self-documentation methods/config | Metadata isn't available in shorthand; config documentation conflates generated files with chat help. |
| Operational commands | `config.utility` | Help/ping bundled with password prompts, process exit, and process spawning. |
| Project creation | `mb init`, `mb generate module` | Good direction; generated project requires maintenance configuration before a basic bot can run. |
| Advanced/raw access | wildcard exports of native/helpers/pipeline/constants | Internal implementation appears to be supported public API; no deliberate raw-client escape hatch. |

## Highest-priority findings

### 1. Documented message listeners receive the wrong object

`docs/core-concepts/listeners.md` and poll examples use `async (ctx) => ctx.reply...`. `runListenerPipeline` calls handlers with `(ListenerEvent, ListenerActions)`. The context is at `event.request` or `actions.matrix` instead.

Confirmed through dispatch: the first argument has `request`, but no `message`. Existing listener tests often check only that a callback ran, allowing this mismatch through. The `on` methods also use `any[]`, weakening handler checking and inference.

Decision: Matrix callbacks should receive one typed context, just like commands. Schedule and external-event contexts should have their own required fields. Do not pretend every event has a Matrix message.

### 2. Background jobs cannot perform a basic send

The documentation calls `bot.sendText(...)`, but `MatrixBot` has no such public method. Sending is available only through an incoming context or the private native instance. Poll closing and media downloading already have bot-level equivalents, which makes the omission more confusing.

Decision: provide a room-scoped action API shared by incoming contexts and background jobs.

### 3. Group middleware is actually a fallback handler

`CommandGroup.use` stores a pipeline. `dispatch` first runs child commands and returns if any handled the input; only then can the pipeline run. A developer placing an authorization check in `.use(...)` can therefore leave children unprotected. Group constructor permission flags do apply to children, but are unavailable through `bot.group(...)` options.

Confirmed: group `.use` callback was not called while its child handler ran.

Decision: separate middleware, child registration and fallback registration. Middleware must wrap children; `.default` should be the explicit fallback.

### 4. Independent schedules are not isolated

The shorthand gives every schedule the source `schedule`. Each timer broadcasts through `dispatchListeners`, and schedule matching uses source alone. One schedule tick therefore runs other schedule listeners with that source too.

Confirmed: dispatching one schedule event invoked both a one-second and a one-minute job. Timer wiring establishes why this also occurs at runtime. `NaN` intervals are accepted; interval plus `at` is allowed and creates two timers. There is no cancellation handle, and schedules added after startup are not automatically started.

Decision: jobs need stable identity, direct per-job dispatch, validated mutually exclusive timing options, and explicit cancellation/overlap rules. `everyDay: 1` means a 24-hour interval, not a timezone-aware calendar schedule.

### 5. Message content changes meaning during routing

For `!weather current delhi`, `message.body` becomes `delhi` inside the command. A message listener sees the original body. Authors must remember `rawBody`, and handlers cannot simply treat messages consistently.

Decision: keep incoming message text immutable; expose consumed command information separately, e.g. `ctx.command.input`. Start with an unparsed input string; add a real argument parser only with specified quoting/validation semantics.

### 6. Sending has an unnecessarily unusual contract

`SendContext` and `ReplyContext` extend `Promise`, but are hand-built thenables. Calls enqueue work immediately via `.then`; independently calling the same root does not establish a shared sequential queue. A chain exposes only its final result. Text/media sends return no event ID, polls return a string, and a chain's static result is `string | undefined` regardless of its last operation.

Decision: ordinary async methods returning a consistent `SentMessage` reference. Use explicit sequential awaits for multiple sends. Preserve event IDs across the Rust boundary; this requires native changes too.

### 7. Types allow states that the operation cannot actually use

Message types and payloads are independent optional fields; an image listener doesn't guarantee `media`, and poll callbacks require assertions. `EventFilterOptions` exposes `actionId` on unrelated events, where it has no meaningful effect. Schedules permit conflicting options. `ctx.session` is `any`; native types omit `getEvent` although the wrapper calls it.

Decision: event-specific callback types, discriminated input unions, operation-specific filters, generic session types and checked native declarations. Invalid combinations should fail while writing the code.

### 8. Lifecycle and conversation behavior are hidden

`await bot.start()` prevents subsequent code running until shutdown. Startup uses a readiness-only promise with no rejection path tied to the runtime log callback. Stop has no awaitable native completion signal.

`prompt` sends before installing its waiter, leaving a response race. It consumes the next event from that user/room before normal command/listener dispatch, regardless of content type; a second prompt replaces the first. Stop rejects pending prompts. Timeout, replacement and stop use generic errors. Sessions survive messages but not process restarts, despite the public type comment calling the store persistent.

Decision: separate ready, run-until-stop and graceful-stop contracts. Specify prompt matching, cancellation, exclusivity and typed outcomes; install waiters before sending. Document session lifetime and allow configurable storage only when durability is actually implemented.

### 9. Names and docs promise more than they implement

`webhook` registers an external-event listener; applications must arrange HTTP delivery themselves. The redaction example claims to delete a replied-to event but calls `ctx.message.redact`, which deletes the triggering message. `selfDocumentation` has a type comment describing help but actually controls writing Markdown. Utility docs say ping is admin-only, while its registration is public. Internal/error vocabulary still includes sub-bot, micro-bot and bot family.

Decision: use command, group, listener and module consistently. Call the in-process feature external events, or supply a separately named HTTP adapter. Compile and execute documentation task examples against the real public API.

## Proposed coherent direction

Illustrative syntax only:

```ts
bot.command("!echo", { description: "Repeat your input" }, async (ctx) => {
  await ctx.reply.text(ctx.command.input);
});

const admin = bot.group("!admin", { access: "admin" });
admin.use(auditMiddleware); // wraps every child
admin.command("status", async (ctx) => {
  await ctx.reply.text("Running");
});
admin.default(showAdminHelp);

bot.on.image(async (ctx) => {
  const bytes = await ctx.message.media.download();
  await ctx.reply.text(`Received ${bytes.length} bytes`);
});

bot.schedule("hourly-report", { every: { hours: 1 } }, async (job) => {
  await bot.room(reportRoomId).send.text("Hourly report");
});

const sent = await ctx.send.text("Report ready");
await sent.react("✅");

await bot.start(); // resolves when ready
// Application can now perform startup sends.
await bot.waitUntilStopped(); // explicit process lifetime
```

Design contracts to settle before implementation:

- One context argument for each handler; typed payload per event, and one middleware convention `(ctx, next)`.
- One normal command-registration path that accepts metadata, access rules and middleware without switching to classes.
- One action vocabulary across message handlers, room objects and sent-message references. Define how media replies and arbitrary event references work.
- Explicit registration semantics: `.use` for middleware, a distinct module installation method, `.default` for fallback. Decide whether legacy classes remain in an advanced entry point.
- Typed operation results and errors; specify which failures reject, which route errors reach the global hook, and what shutdown waits for.
- Generic session schema, documented scope/lifetime, explicit conversation ownership.
- Separate basic help from process-control utilities; expose only intentional exports from the primary entry point.
- If raw Matrix functionality is needed (joining/leaving rooms, membership/moderation, event retrieval), offer a deliberate advanced interface rather than requiring private-field access. Do not advertise these as existing high-level capabilities.

## Implementation order

1. Correct task-breaking behavior: listener examples/signatures, schedule isolation, group middleware semantics, audio sends, missing background sends and misleading docs.
2. Settle the contracts above with short working recipes: echo, admin group, image reply, scheduled notification, external event, poll lifecycle and cancellable conversation.
3. Implement coherent contexts, ordinary async sends, registration options and lifecycle. These are breaking changes; use a clearly versioned alpha migration, not silent changes underneath existing bots.
4. Narrow exports, simplify CLI templates, and test generated projects and documentation recipes through actual operations.

## Evidence and limits

Inspected `js/src/{index,types,bot,command,listener,context,native,pipeline,helpers,constants}.ts`, CLI/templates, core-concept/API/utility docs, tests and the node binding method surface. Direct local probes confirmed listener shape, group fallback behavior, missing background send, shared schedule matching and invalid interval acceptance. A probe also confirmed an empty admin list throws; the CLI template can produce that list when the environment variable is absent.

The earlier local baseline passed 39 tests and root typechecking. Those results do not validate the documentation recipes or the design contracts above. No homeserver, encrypted conversation, HTTP deployment or publishing validation was performed for this audit.
