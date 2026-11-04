# A coherent bot-author API

Proposal, 2026-11-04. **None of the syntax in this file is implemented yet.** This is a concrete design direction for the problems in [ISSUES.md](ISSUES.md), not a promise to build every feature listed there.

## What the API should feel like

An author should learn how to configure a bot, register a handler, inspect its typed context, and await an action. Adding metadata, permissions, a group or a background job should extend that model rather than replace it with a different framework.

Keep the useful foundations: `MatrixBot`, command/group registration, event namespaces, room/message concepts, async handlers and small function modules. Remove the competing registration models from the default author experience.

## Decision map

| Surface | Proposed decision | Issues |
| --- | --- | --- |
| Configuration | Group authentication/encryption/access; separate runtime storage from conversation state; don't retain public secrets | 01–02, 30 |
| Lifecycle | start resolves ready; run waits for stop; stop is awaitable; freeze registration | 03–05 |
| Commands | One registration API with optional metadata/options | 06, 10–12 |
| Middleware | `.use` only wraps handlers/children; `.default` only handles unmatched group input | 07–08 |
| Modules | Named installation with awaited setup and disposal | 13 |
| Matrix listeners | One typed context argument; same middleware convention | 14–19 |
| Actions | Same action objects on current room and explicit room handles | 20–26 |
| Polls | Return a poll reference; distinguish instance IDs from tags | 27 |
| Prompts/state | Typed conversation ownership, cancellation, documented state lifetime | 28–30 |
| Jobs | Named interval/one-shot jobs, isolated dispatch and cancellation | 31–32 |
| Integrations | Explicit external events; HTTP adapters separate | 33 |
| Failures | Typed codes, identity, documented ownership | 34 |
| Utilities/docs | Basic help separate from process control; task examples checked | 35–36, 40 |
| Public package | Explicit exports and separate advanced/testing entry points | 37 |
| CLI | Minimal working bot, safe generation, store path aligned with deployment | 38–39 |

## 1. One command registration path

Support two overloads: `(match, handler)` and `(match, options, ...middlewareAndHandler)`. Use the same options on child commands. Do not require constructors for descriptions, aliases or access rules.

```ts
bot.command("!echo", { description: "Repeat your input" }, async (ctx) => {
  await ctx.reply.text(ctx.command.input);
});

const admin = bot.group("!admin", {
  description: "Manage the bot",
  access: "admin",
});

admin.use(audit); // wraps every matched child and fallback
admin.command("status", async (ctx) => {
  await ctx.reply.text("Running");
});
admin.default(async (ctx) => {
  await ctx.reply.text("Try !admin status");
});
```

Options: `description`, `aliases`, `access`, `roomType`, `category`. Root match remains literal (`!echo`); do not simultaneously introduce a global prefix system. Use an access union such as public/moderator/admin, rather than contradictory boolean flags. These are application roles; they do not grant Matrix room power levels.

Group middleware runs outside child middleware. Access applies before handlers; child access cannot weaken inherited group restrictions. Default handlers run for no matching child, not because a matched child denied access or stopped middleware. Unmatched and denied are distinct outcomes. A command's `message` remains immutable; `ctx.command` contains matched route/alias and unparsed `input`. Argument schemas can come later; don't invent half a shell parser now.

Freeze registration before connection begins. Commands are case-insensitive with surrounding input trimmed; recognize Unicode whitespace between command and input. Normalize aliases once, reject case-equivalent and ambiguous overlapping registrations, and use the same rules before and after the native boundary. Prefer removing route-based native delivery filtering to maintaining two author-visible routing engines.

Nested groups should eventually use this same API, but one-level grouping may remain an explicit initial limit. Do not advertise arbitrary nesting until implemented.

## 2. Typed contexts with one handler convention

```ts
bot.on.image(async (ctx) => {
  const data = await ctx.message.media.download();
  await ctx.reply.text(`Received ${data.length} bytes`);
});

bot.on.pollVote({ tag: "deploy-approval" }, async (ctx) => {
  console.log(ctx.vote.pollId, ctx.vote.answerIds);
});
```

Every handler receives one context; middleware receives `(ctx, next)`. Share logger, cancellation signal and relevant action interfaces. Do not make schedule/external contexts pretend to contain a sender or incoming message. Matrix event contexts share room/sender/message access when the event has those fields. Image context guarantees media; poll-vote context guarantees vote data. Generic `on.message` sees supported incoming message content; provide `on.text` for text only and document that distinction.

Remove `event.request` versus `actions.matrix` duplication. Filters belong to event-specific overloads: poll tags only on polls, rooms/senders on Matrix events. Omitted list means unrestricted; explicit empty list matches nothing everywhere. Camel-case names consistently. Registration returns a documented disposable handle rather than sometimes this and sometimes undefined.

For Matrix messages, run command handling first, then message listeners unless a conversation owns the event. A consumed command still reaches observers unless an explicit policy says otherwise. Specify this once and test it; do not let accidental Promise concurrency choose ordering. Listeners are not a second place to implement command access control.

## 3. Normal async actions and stable references

```ts
const sent = await ctx.send.text("Report ready");
await sent.react("✅");

await bot.room(roomId).send.text("Scheduled report");
await bot.room(roomId).send.image({ path: "./chart.png" });
await ctx.reply.image({ path: "./chart.png" });

await ctx.message.replyTo?.redact("Removed by moderator");
await bot.room(roomId).message(eventId).redact("Removed by moderator");
```

`ctx.send` is the current room's sender. `ctx.reply` uses the same supported content actions with an explicit reply target. Each action returns `Promise<SentMessage>` containing `id` and `roomId`, with reaction/redaction helpers backed by a stable target. Text editing should be a capability of editable text references, not a promise that arbitrary event kinds can be edited.

Keep `.text`, remove redundant `.message` alias from the primary API. No custom thenables or implicit batches: multiple sends use separate awaits. Preserve event IDs in Rust and native results. Keep send failures as promise rejections; never report success when requested reply semantics were lost. If fallback is desired, request it explicitly and expose whether it happened.

Maintain notice as an explicit, documented bot default for text; offer `{ kind: 'message' }` where authors want ordinary text message semantics. Rich content uses its actual Matrix content kind. This avoids silently changing all existing bots' behavior during migration.

Start with supported path/bytes attachments; standardize `contentType`. Unknown formats fall back to application/octet-stream or require an explicit content type; don't label arbitrary bytes PNG. Implement genuine audio end-to-end before accepting `.audio`. Add metadata/captions where supported. Streams, URLs, upload progress and limits are separate additions, not prerequisites for coherent basic sends.

## 4. Polls should behave like resources

```ts
const poll = await ctx.send.poll({
  tag: "deploy-approval",
  question: "Deploy?",
  answers: [{ id: "yes", text: "Yes" }, { id: "no", text: "No" }],
  visibility: "afterClose",
  maxSelections: 1,
});

await poll.close("Voting ended");
```

Return `SentPoll` with message identity plus close(). Keep caller-supplied answer IDs for meaningful vote handling. `tag` routes a workflow across poll instances; `pollId` identifies one instance. Validate answer uniqueness/count, nonempty question, and maxSelections against actual supported protocol limits. Public visibility can map to protocol kinds internally; document the mapping instead of exposing transport spelling everywhere.

Don't silently drop tagged votes if original-event retrieval fails. Surface a typed resolution error or explicit unresolved context. Cache identity/tag lookup with a bounded policy; define what survives restart and encrypted event retrieval. Do not promise restart-safe tags until integration checks establish it.

## 5. Conversations need explicit ownership

```ts
bot.command("!register", async (ctx) => {
  const result = await ctx.prompt.text("Email address?", {
    timeoutMs: 60_000,
    signal: ctx.signal,
  });

  if (result.status !== "answered") return;
  ctx.session.email = result.text;
  await ctx.reply.text("Saved");
});
```

Use a discriminated outcome for expected timeout/cancellation; transport failures reject. A second prompt for the same conversation fails with `ConversationBusy`, instead of invisibly cancelling the first. Define ownership as room + sender initially; thread scope needs explicit future support. The SDK installs a text waiter before sending, and native delivery must admit candidate answers regardless of registered commands. Unrelated non-text events continue to normal listeners. Define an escape such as `!cancel`, and whether other commands cancel the prompt or remain normal commands; recommended default: commands aren't consumed as answers.

Use `MatrixBot<SessionSchema>` for typed in-memory session state. Document per-user/per-room scope, approximate configurable TTL and restart loss. Provide clear/reset operations. A future session storage adapter must define loading, writes, serialization and concurrency; don't imply synchronous object mutation is durably transactional. Keep crypto login storage separate from this state.

## 6. Isolated jobs, with bounded scope

```ts
const report = bot.schedule("hourly-report", {
  every: { hours: 1 },
  overlap: "skip",
}, async (ctx) => {
  await bot.room(reportRoomId).send.text("Hourly report");
});

bot.schedule("close-registration", {
  at: new Date("2027-01-01T00:00:00Z"),
}, closeRegistration);

report.dispose();
```

Represent interval and at as mutually exclusive types. Accept one finite positive duration unit; validate integer conversion, supported timer range and dates. Jobs dispatch directly by job identity. Default overlap to skip, expose stable name and errors, and cancel timers during shutdown. Disposal stops future runs; shutdown cancellation policy determines what happens to the active run.

Start with in-process interval and one-shot jobs. No durability, catch-up or retries by default. `days` means elapsed days; wall-clock calendars need a distinct API with timezone rules. Remove duplicate `bot.on.schedule`/`bot.schedule` spellings. Freeze job registration with the rest of the bot configuration.

## 7. Name external events honestly

```ts
bot.external.on("github", "push", async (ctx) => {
  const push = parsePush(ctx.payload); // application validation
  await bot.room(activityRoomId).send.text(push.summary);
});

await bot.external.emit("github", "push", verifiedPayload);
```

This is an application event bus, not an HTTP endpoint. A separate HTTP adapter can verify signatures, apply limits, validate payloads, and then emit. Keep raw payload unknown until a validator/schema establishes its shape. Specify async completion and error propagation to the adapter so HTTP acknowledgements don't accidentally claim success. An external context includes source, name, id, timestamp and payload; it doesn't include a fictitious Matrix request.

## 8. Lifecycle, configuration and modules

Proposed configuration vocabulary:

```ts
const bot = new MatrixBot({
  homeserverUrl,
  auth: { type: "password", username, password },
  encryption: { recoveryKey },
  storage: { directory: "./data" },
  access: { admins: [ownerId], moderators: [] },
});

bot.install({
  name: "weather",
  setup(bot) {
    bot.command("!weather", weatherHandler);
    return async () => { /* dispose module-owned resources */ };
  },
});

await bot.start(); // await module setup, connect, initial sync; reject on failure
await bot.room(roomId).send.text("Ready");
await bot.waitUntilStopped();
```

Also provide `await bot.run()` for the common connect-and-wait entrypoint. `await bot.stop()` is idempotent and waits for native completion plus bounded handler/module cleanup. Concurrent start calls must have a defined result; prefer rejecting invalid state transitions. Stop during startup aborts connection and settles startup. Reject configuration changes after start begins. Add startup timeout/cancellation and signal-handler integration as opt-in helpers, rather than owning process.exit inside the core library.

Async module setup is awaited before freezing registrations/starting native routing. Duplicate module names fail. Dispose modules in reverse setup order on stop or partial startup failure. A plain function can be a convenience overload only if it follows the same awaited setup/cleanup contract.

No public raw secrets in bot.options. Expose sanitized configuration/status. Permit empty role lists. Preserve supported password+recovery behavior first; access-token/restored-session modes require explicit native support and their own tested encryption behavior. Don't accept configurations the runtime cannot honor. Copy/freeze role configuration consistently across layers.

## 9. Errors and operational tools

Each error includes a stable code and operation identity, preserving the original cause. Error codes should cover invalid configuration/state, startup failure, permission denial where surfaced, media failure and conversation busy; avoid a huge speculative taxonomy.

- Direct actions reject to their caller.
- Framework-invoked handler/job errors go to onError once, with command/listener/job/external identity.
- Startup failures reject start/run; logging is supplementary.
- Recoverable sync trouble has a defined retry/status signal; fatal failure settles lifecycle.
- Logger or error-hook failure must not recursively break lifecycle settlement.

Expose structured dispatch outcomes for testing/advanced use: unmatched, denied, consumed, succeeded or failed. Counts are optional diagnostics, not the primary success contract.

Help should install independently, without a maintenance password. Generate help from the same command metadata and optionally filter by sender access. Process shutdown/restart integrations belong in an explicit operational module; restart should delegate to the application/supervisor. Document whether maintenance pauses commands, jobs, listeners or selected operations rather than implying a global pause.

## 10. Public package and CLI

Explicitly export author-facing classes, contexts, options, handler/middleware types and documented errors. Put native escape-hatch facilities in `/advanced` only if they have a supported contract; testing dispatch helpers belong in `/testing`. Keep normalization, MIME maps and internal pipeline constructors private.

`mb init` should create a small working bot, `.env.example`, a precise copy/configure checklist and correct startup-error handling. Docker and CI stay opt-in. Set storage.directory to the path mounted by Compose and ignored by Git. Do not add an empty scheduled task to every module. Prefer one simple module file initially; offer split handlers only when requested or justified by complexity.

Generation must validate identifiers, inspect conflicts before writing, support noninteractive flags and `--dry-run`, and avoid rewriting unknown configurations. Use AST-aware import registration or print a registration instruction when safe insertion can't be proven. No silently replacing malformed or JSONC configuration. Generated projects must typecheck against the packaged public API.

## Delivery plan and acceptance gates

### Phase A — Restore trustworthy existing behavior

Address API-07, 09, 14, 20, 24, 28 and 31 first: group access expectations, native/JS routing agreement, listeners, background sending, audio, prompts and job isolation. Correct misleading documentation concurrently. Where semantics change, release as an explicitly breaking alpha rather than slipping a new meaning into an existing method unnoticed.

Acceptance: run the documented echo, admin-child, image listener, scheduled send and prompt-answer flows through the actual native delivery path. Include denied access and plain non-command prompt responses. Confirm two jobs don't trigger one another.

### Phase B — Implement the coherent author contract

Registration options, typed contexts, shared room actions/results, lifecycle, prompt ownership and module setup. Remove duplicate APIs from the main documentation; provide a migration table rather than maintaining two equally prominent recommendations.

Acceptance: strict consumer TypeScript tests for listener inference and invalid configuration combinations; integration tests for startup failure, stop during startup, send/reply IDs, cancellation and module cleanup. The library's own permissive tsconfig cannot substitute for consumer checks.

### Phase C — Make first-run and deployment examples real

Narrow exports, update CLI templates and write a task-oriented guide. Compile generated modules with representative valid/invalid names. Exercise generation against multiline imports and existing config files; conflicts must leave files intact. Test a packed package in a clean consumer project on supported native platforms. Verify a generated Docker bot retains its session after container recreation.

Keep calendar scheduling, distributed state, richer moderation/membership APIs, streaming uploads and general argument schemas outside this initial redesign unless a real bot recipe requires them. The goal is fewer rules and reliable operations, not a larger framework.

## Migration sketch

| Current | Proposed |
| --- | --- |
| `new CommandGroup` to add metadata | `bot.command/group(match, options, ...)` |
| Group `.use` as fallback | `.default`; `.use` becomes inherited middleware |
| `bot.use(module)` | awaited setup through `bot.install(module)` |
| Listener `(event, actions)` | one event-specific context |
| `ctx.message.body` as arguments | immutable message text + `ctx.command.input` |
| Chained send thenables | separate awaited actions returning message references |
| Context-only sends | same sender at `ctx.send` and `bot.room(id).send` |
| `actionId` | documented poll tag distinct from event ID |
| `on.schedule` and `schedule` | named `bot.schedule` |
| `on.webhook`/`emitExternal` | explicit external event namespace + optional HTTP adapter |
| `await start()` waits for shutdown | start waits for ready; run/waitUntilStopped owns lifetime |
| `stop(): void` | `stop(): Promise<void>` |
| Monolithic utilities | independent help and opt-in operational integration |
| Wildcard public internals | explicit main exports; deliberate advanced/testing entry points |

The dangerous migrations are group `.use`, handler arguments, start/stop and outbound results. Treat those as a coordinated versioned release with runnable before/after recipes. Final names can be adjusted, but the behavioral contracts must be decided before implementation.
