# API and developer-experience issues

Reviewed 2026-11-04 against `experimental/cli`, baseline `92a9437`. This includes the previously uncommitted CLI work, preserved before this review. Scope: every exported TypeScript module, command and listener registration, context actions, lifecycle, configuration, conversations, schedules, external events, CLI generation, documentation, and relevant Rust routing/outbound/native code.

This is a local source review, not a statement about the published npm package or current GitHub state. No product fixes are included. Proposed contracts and migration decisions are in [ideas.md](ideas.md). The [earlier audit](docs/api-design-audit.md) remains as historical context; this file is the deeper issue inventory.

## Reading this review

- **P0:** Can defeat an access-control expectation or break a central advertised task. Fix before recommending the affected pattern.
- **P1:** Common operations are broken, inconsistent, or materially misleading.
- **P2:** Important usability, completeness, and maintainability problems.
- **Reproduced:** Executed a local TypeScript/dispatch probe, with mocks where stated.
- **Source-traced:** Implementation establishes the mechanism, but no live homeserver reproduction was performed.
- **Design:** A contract is missing or unnecessarily difficult; not necessarily a runtime defect.

Severity describes impact, not how quickly a fix can be made. Source paths and symbols identify evidence without depending on line numbers that will move during implementation.

## Configuration, setup and lifecycle

### API-01 — P1 · A minimal bot needs unrelated credentials and a nonempty admin list

**Expectation:** Configure a connection, register a command, run it. Add administrative commands when needed.

**Actual:** `MatrixBotOptions` and the constructor require password, recovery key and `admin`; an empty admin array throws even though Rust accepts it. There is no modeled access-token/session authentication alternative. Crypto recovery is unconditional in `MatrixRuntime::connect`, even with a restored login. The CLI produces `admin: []` when its environment variable is absent, which then fails construction.

**Evidence:** `js/src/{types,bot,helpers}.ts`; `crates/matrix-bot-{core/src/config,runtime/src/client}.rs`; `getBotTs`. Empty-admin rejection reproduced. Authentication modes are an API limitation, not a proposal to disable encryption by default.

### API-02 — P1 · Configuration doesn't have a coherent structure or ownership

Connection, roles, logging and bot version live at the top level, while help/file output/utility behavior live under `config`. `admin` and `moderator` are lists with singular names. `readonly options` still exposes passwords/recovery keys and mutable nested arrays. Updating those arrays can change JavaScript role checks while the native configuration remains a clone from construction.

**Evidence:** `MatrixBotOptions`, constructor, `contextFromNative`, `toNativeOptions`; native `MatrixBot::new`. Source-traced/design. Rust's redacted `SecretString` debug output does not protect the public JavaScript options object.

### API-03 — P1 · Starting doesn't mean ready, and startup failure can wait forever

`start()` resolves only after stopping. After `await bot.start()`, an author cannot perform startup sends while the bot is running. The native worker reports connect/runtime-construction failure through logs and returns; JavaScript's readiness promise has no corresponding rejection callback. Initial-sync failures retry without a configurable startup deadline. Runtime error logs don't automatically invoke `onError`.

**Evidence:** `MatrixBot.start`, native `MatrixBot::start`. Source-traced. Long-running `start()` is documented in its code comment; the issue is the contract and missing failure completion, not that it violates that comment.

### API-04 — P1 · Stop has no completion or lifecycle-state contract

`stop(): void` clears JavaScript timers/prompts and signals native shutdown, but doesn't wait for in-flight handlers, native thread termination or resource closure. There are no guards against concurrent starts, no explicit stopped/starting/ready/stopping states, and no defined restart policy. Native `notify_waiters()` does not retain a shutdown notification for a future waiter during connection setup. Calling stop from the ready callback also happens before `stopResolve` is installed.

**Evidence:** `MatrixBot.start/stop`; native start/stop. Source-traced. These paths need controlled lifecycle tests before promising graceful shutdown.

### API-05 — P1 · Post-start registration appears supported but isn't reliable

Registration methods remain callable while running. Native startup snapshots command groups/listeners into vectors; subsequent registration doesn't update those snapshots. New routes can be filtered out before JavaScript receives them. Schedules added after startup don't get timers. Public arrays and objects can also be mutated without either registration path.

**Evidence:** native `MatrixBot::start`, `should_skip_js_dispatch`; `startListenerSchedules`, `useCommandGroup`, `useListener`. Source-traced. Decide between explicit registration freeze and supported dynamic updates.

## Commands, composition and middleware

### API-06 — P1 · The simple API cannot express ordinary command requirements

`bot.command(match, ...pipeline)` and `bot.group(match)` cannot accept descriptions, permissions, room restrictions or category. Adding those requires switching to `new CommandGroup`/`new Command`, `.use`, then mounting. A top-level command is internally represented as a group; top-level `Command` is not accepted by `bot.use`.

**Evidence:** `MatrixBot.command/group/use`, `CommandOptions`, `CommandGroupOptions`. Design. Documentation/help metadata therefore fights the shortest supported syntax.

### API-07 — P0 · Group `.use()` does not protect child commands

An author can reasonably write group middleware to check permissions, log or open a transaction. `CommandGroup.dispatch` executes children first and returns if one handles the message. Its `.use(...)` pipeline runs only as fallback. Constructor access flags do protect children, but that doesn't make `.use(auth, handler)` inherited middleware.

**Evidence:** `CommandGroup.use/dispatch/default`. Reproduced: child ran; group `.use` callback did not. This is an API-induced authorization trap, not evidence that built-in role flags are bypassed.

### API-08 — P1 · `.use()` means several incompatible operations

On a bot it installs groups, listeners or module functions; on a group it mounts a command or replaces the fallback pipeline; on a command/listener it replaces the pipeline. Multiple `.use` calls do not consistently append. There is no global middleware method, despite docs referring to global rules. The final callback is inferred by position, so accidentally supplying only middleware makes it a handler with no `next`.

**Evidence:** `bot.ts`, `command.ts`, `listener.ts`, `createPipeline/createListenerPipeline`. Source-traced/design.

### API-09 — P1 · Native and JavaScript command matching disagree

JavaScript trims input and compares case-insensitively. Rust `RouteMatcher::Command` compares the untrimmed body case-sensitively. A direct `bot.dispatch()` test can accept `!PING` for `!ping`, while the native prefilter can drop it when no broad listener independently admits it. Both implementations recognize a literal space separator, not arbitrary whitespace.

**Evidence:** `commandRemainder`, `RouteMatcher::matches`, `should_skip_js_dispatch`. JavaScript behavior reproduced; cross-layer consequence source-traced. This is why mock-only routing tests are insufficient.

### API-10 — P1 · Duplicate and overlapping commands have no clear policy

Duplicate checks compare case-sensitively, although JavaScript matching doesn't: registering `!ping` and `!PING` executes both on direct dispatch. Prefix-overlapping routes can also both run; aliases choose the first match rather than the longest. Registering aliases `['!x', '!x y']` leaves `y z` for input `!x y z`. There is no explicit first-match/fan-out policy.

**Evidence:** `firstSharedValue`, `normalizeCommands`, `commandRemainder`, bot/group dispatch loops. Case duplicate and alias-order behavior reproduced. Runtime admission varies with API-09.

### API-11 — P1 · Routing changes the meaning of message content

`message.body` is original content in listeners, stripped input in command handlers, and stripped again for child commands. Reusable handlers/middleware must know their route depth; `rawBody` is a workaround. There is no route object, parsed argument model, matched alias or stable command identity in the handler context.

**Evidence:** `scopeByCommand`, `Context`. Source-traced/design. Keep transport message content distinct from routing input.

### API-12 — P2 · Grouping and matching capabilities stop unexpectedly

Groups support child commands but not child groups. Public TypeScript authors don't have equivalents for Rust's exact/prefix/reply-to-bot matchers, or a regular-expression/argument-validation path. Names, trigger strings, aliases and descriptions are separate concepts in constructors but collapsed in shorthand. Custom `config` generics on components don't flow into handler context.

**Evidence:** `CommandGroup`, `CommandOptions`, Rust `RouteMatcher`. Design/capability gap; these need deliberate scope decisions, not automatic feature expansion.

### API-13 — P1 · Modules have no asynchronous setup or cleanup contract

`MatrixBotModule` returns void, and `bot.use` discards its return. TypeScript permits async functions where void-return callbacks are expected, so async setup can race startup and rejected promises can escape. Installation has no name, duplicate-install check, dependency context or cleanup hook.

**Evidence:** `MatrixBotModule`, `MatrixBot.use`. Source-traced/design. A function plugin is a good starting point; lifecycle needs a contract.

## Listeners, events and typing

### API-14 — P0 · Listener documentation teaches a callback shape that fails

`bot.on.image(async ctx => ctx.reply.text(...))` is shown in docs, but handlers receive `(ListenerEvent, ListenerActions)`. Context is `event.request` or `actions.matrix`. Poll examples similarly access `ctx.message` on the wrong object.

**Evidence:** `runListenerPipeline`, `MatrixBot.on`, listener/media docs. Reproduced: first argument has `request` but no `message`. The existing callback-called test doesn't test those documented actions.

### API-15 — P1 · One event has two optional context locations

`ListenerEvent.request?` and `ListenerActions.matrix?` duplicate the same concept. Public `dispatchListeners` accepts them separately, permitting disagreement or absence; filters read actions, while trigger matching reads event.request. Commands use `(ctx,next)` middleware; listeners use `(event,actions,next)`. Reusing a permission/logging middleware requires rewriting it.

**Evidence:** `types.ts`, `registerEvent`, `listenerTriggerMatches`, pipelines. Source-traced/design.

### API-16 — P1 · Types stop helping exactly where authors need guidance

The `on` namespace accepts dynamic `any[]` pipelines. Message type isn't tied to payload presence; an image/poll handler doesn't receive a narrowed payload. `actionId` is offered for all event registrations even where it has no effect. Schedule options allow conflicting keys. Root TypeScript config explicitly disables `noImplicitAny` despite strict mode, hiding some inference gaps that generated strict projects may expose.

**Evidence:** `MatrixBot.on`, `EventFilterOptions`, `Context`, `ScheduleOptions`, root/generated tsconfig. Source-traced/design.

### API-17 — P1 · Filters change semantics across registration paths

`matchesOptionalList([], value)` means unrestricted, including advanced listener room/sender lists. `bot.on.message({rooms: []}, ...)` installs middleware that matches no rooms. The shorthand has no sender filter, unlike `ListenerMatrixMessageTrigger`. One path therefore treats an empty allowlist as everyone, another as nobody.

**Evidence:** `matchesOptionalList`, `registerEvent`, `listenerTriggerMatches`. Empty-list helper behavior reproduced; path difference source-traced.

### API-18 — P2 · Event names and return values don't establish a predictable pattern

`on.message` means all supported Matrix message types, not just text; `server_notice` uses snake case while `pollVote` uses camel case. Most shorthand registrations return undefined while `command`, `schedule`, `webhook` and component methods return `this`. No registration returns a disposal handle. There are no documented high-level membership/reaction/edit event callbacks; “any Matrix event” overstates this namespace.

**Evidence:** `MatrixBot.on/inner_on`; `MatrixMessageType`; listener docs. Undefined registration return reproduced. Other points source-traced/design.

### API-19 — P1 · Dispatch completion and error handling are ambiguous

Native message delivery starts command dispatch and listener dispatch independently. Their order isn't guaranteed and mutations of shared session data can race. Maintenance blocks command dispatch but does not block listener side effects. Middleware that stops its chain still counts as handled; route errors are swallowed into `onError`, and subsequent routes continue. A caller of `dispatch` cannot interpret the count as successful business operations.

**Evidence:** native callback in `start`, `dispatch`, `dispatchListeners`, `Command.dispatch`, `Listener.dispatch`. Blocked child suppressing fallback reproduced; concurrency/error behavior source-traced. These may be valid policies, but must be explicit.

## Sending, media, polls and message references

### API-20 — P0 · No high-level way to send a scheduled notification

Only an incoming `Context` exposes text/media sends. `bot.sendText` in the schedule documentation doesn't exist; the native instance is private. Bot-level poll closing/downloading exist, making the absence particularly inconsistent.

**Evidence:** `MatrixBot`, listener docs. Reproduced: `typeof bot.sendText === 'undefined'`.

### API-21 — P1 · A send namespace is also a custom promise

`SendContext`/`ReplyContext` extend Promise but are hand-built thenables. Calling a method schedules work immediately; independent calls on one root are not a shared ordered queue. `await ctx.send` can also succeed without sending anything. Chaining changes which operation's result survives, rather than returning a collection of sent messages.

**Evidence:** `createSendContext`, `createReplyContext`. Source-traced; poll-then-text result reproduced as undefined. Prefer ordinary async methods unless batching has a demonstrated need.

### API-22 — P1 · Outbound results prevent follow-up operations

Text, Markdown, media and replies discard Matrix event IDs through Rust and the binding, while polls return strings. The static send-chain result is `string | undefined`, even when the last call is a poll. Authors cannot reliably react to, edit, delete or correlate a message they just sent through a common result type.

**Evidence:** `SendContext`, native signatures, `outbound.rs`. Source-traced/design. Fix requires preserving results across all layers.

### API-23 — P1 · Sending text secretly chooses notice semantics; replies can silently stop being replies

All text/Markdown sends and replies use Matrix notice content, though public method names don't expose message-vs-notice choice. `send_reply` falls back to a standalone notice whenever reply construction fails, and resolves successfully. Authors don't know the relation was lost.

**Evidence:** `send_plain_notice`, `send_markdown_notice`, `send_plain_reply`, `send_markdown_reply`, `send_reply`. Source-traced. Notice can be an appropriate bot default, but should be an explicit documented policy; fallback needs an observable contract.

### API-24 — P1 · The API accepts audio sends but sends them as files

`MediaKind` includes audio, but `ctx.send` has no `.audio` helper and `.media('audio', attachment)` falls through to `native.sendFile`. Rust outbound kinds only include image/file/video. Incoming audio support does not imply outbound audio support.

**Evidence:** `types.ts`, `createSendContext`, `MediaAttachmentKind`. Reproduced with mocked native methods: audio called sendFile.

### API-25 — P2 · Media inputs and reply capabilities are asymmetric

Path strings, path objects and byte objects are accepted, but there's no URL/stream model or size/progress/cancellation contract; entire local files are read into memory. Unknown extensions default to image/png or video/mp4 even when the file isn't that format. Input uses `contentType`, incoming metadata uses `mimetype`. Sending media works, replying with media doesn't. Caption/dimension/duration controls aren't represented in outgoing attachment types.

**Evidence:** `MediaAttachment`, `mediaAttachmentFromPath`, `inferContentType`, `ReplyContext`, native attachments. Source-traced/design. Streaming and upload controls should be scoped deliberately.

### API-26 — P1 · Message operations don't have a common target model

Current message reaction/redaction is convenient. A replied-to message is a different plain object (`eventId`, `messageType`, sender string) with no operations, unlike the current message (`id`, `type`, sender elsewhere). Unsupported reply metadata drops its target ID at the native boundary. There's no public arbitrary-message reaction/redaction API. The docs claim to redact a replied-to message but actually redact the command message.

**Evidence:** `Context`, `RepliedMessage`, native `From<IncomingMessage>`, reaction/redaction docs. Source-traced/design.

### API-27 — P2 · Poll workflows leak identity and transport details

Authors manually coordinate poll event IDs, answer IDs, actionId tags, closing and vote handlers. `actionId` identifies a class of polls, not one instance; close filters don't offer that tag. Vote conversion fetches the original event for every vote and quietly omits the tag on fetch failure, so tag-filtered handling can disappear. The hand-written native type omits `getEvent` even though the wrapper calls it. Public API docs omit some fields used elsewhere.

**Evidence:** `OutboundPoll`, `EventFilterOptions`, `contextFromNative`, native declarations, poll docs. Source-traced/design. No live claim about clients or tag persistence is made here.

## Conversations and state

### API-28 — P0 · Native filtering can make an ordinary prompt answer unreachable

Pending prompts exist only in JavaScript. Native delivery only forwards events matching registered commands/listeners. A bot with only `!register` can ask “What is your email?” but a plain email answer matches neither route nor listener and can be dropped before the prompt waiter sees it. Registering a catch-all listener can mask this defect.

**Evidence:** `createPrompt`, native `dispatch_message/should_skip_js_dispatch`, Rust dispatch plans. Source-traced across both layers; needs a live or native integration regression test, not just `bot.dispatch` mocks.

### API-29 — P1 · Prompt ownership, cancellation and matching are implicit

The waiter is installed after sending the question, creating a reply race. The next forwarded event from that user/room resolves it, even if it is media, a poll vote or another command; normal command/listener handling is skipped. A second prompt rejects the previous one. Timeout, replacement and stop are generic Errors. There is no AbortSignal, input filter, cancel command or thread scope.

**Evidence:** `contextFromNative.prompt`, `createPrompt`, native-message callback in `start`. Source-traced. Validate cancellation semantics before expanding conversation features.

### API-30 — P1 · Session lifetime and types don't match expectations

The public comment calls session state persistent, but it is an in-memory per-user-per-room `Record<string, any>`. There is no custom storage, schema, explicit scope, clear/reset API or TTL configuration. Hourly cleanup means “24 hours” is approximate. In-flight prompts and handlers retain references even if cleanup evicts the map entry. Concurrent messages can mutate the same object.

**Evidence:** `Context.session`, `sessions`, cleanup interval, `contextFromNative`; session docs correctly say memory-only but the type comment disagrees. Source-traced/design.

## Background jobs and external integrations

### API-31 — P0 · Timers broadcast into other jobs

Every shorthand schedule uses source `schedule`. Every timer dispatches to all listeners; schedule matching checks only source. With jobs A every second and B every minute, A's ticks also run B and vice versa.

**Evidence:** `MatrixBot.schedule/startListenerSchedules`, `scheduleListenerEvent`, `listenerTriggerMatches`. Reproduced by dispatching one tick: both registered jobs ran. Native Matrix access isn't needed to establish the routing error.

### API-32 — P1 · Timing accepts invalid values and has no execution policy

`NaN`/Infinity and invalid dates aren't rejected. Interval and `at` can both be supplied, creating both timers. Long intervals exceed native JavaScript timer limits without guarding. `everyDay: 1` is elapsed 24-hour timing, not a daily wall-clock schedule. Jobs can overlap because interval callbacks don't await completion. There is no job cancellation, timezone, missed-run, retry or durable scheduling contract.

**Evidence:** schedule normalization and timer construction. NaN acceptance reproduced; other behavior source-traced/design. Calendar scheduling and durability are missing capabilities, not necessarily requirements for v1.

### API-33 — P1 · Webhook naming promises HTTP behavior that isn't provided

`on.webhook`/`webhook` register an in-process external-event trigger; a caller must arrange HTTP reception, payload validation and call `emitExternal`. No listen URL, server or verification adapter exists. `emitExternal` requires a name even though the listener's event filter is optional. Event payload is unknown and the error hook doesn't retain its identity/payload context.

**Evidence:** webhook options/registration, `emitExternal`, listener types. Source-traced/design. Keep transport security in a deliberate adapter rather than implying it exists.

## Errors, help, exports and tooling

### API-34 — P1 · Errors lack operation identity and stable recovery information

`onError` sees phase runtime/dispatch and optional request, but no command, listener or job ID, typed error code, retry hint or external-event context. Runtime worker errors are strings in logs. Outbound failures reach this hook only when awaited within a caught dispatch path. A custom logger can throw back into dispatch; error-handler fallback logging can also throw. No single documented error-ownership policy covers startup, callbacks, jobs and direct calls.

**Evidence:** `MatrixErrorContext`, `handleError/log`, native start logging. Source-traced/design. Do not blanket-wrap every error; define caller versus framework ownership.

### API-35 — P1 · Utility commands bundle help with application process control

Enabling built-ins requires a maintenance password even to get basic help/ping. Built-ins reserve command names during construction. Shutdown calls `process.exit`, reload spawns a process; the library owns behavior normally controlled by the host/supervisor. The password is requested through a Matrix conversation and then redacted. Maintenance affects commands, not listeners. `!version` reads `../../package.json`, whose meaning differs between source and bundled output, and falls back to unknown.

**Evidence:** `setupUtilityCommands`, `resolveMatrixBotConfig`. Source-traced/design; bundled version lookup was not separately executed. Separate ordinary help from opt-in operational integrations.

### API-36 — P2 · Help and generated documentation don't share a trustworthy contract

Shorthand can't supply useful descriptions. Help lists restricted routes with badges rather than tailoring availability. `config.selfDocumentation` is described as enabling help in types, but writes a file; help belongs to utility registration. Ping is public in code but admin-only in docs. `announceCommandGroupUsage` is described as an unmatched-group notice in types, but checked before matched handling. “Sub-bot”, “micro-bot”, “family”, command and group coexist in errors and output.

**Evidence:** help builder, self-documentation helpers/config, usage notice, docs. Source-traced/design. Help generation and public documentation should use the same command metadata model.

### API-37 — P1 · Wildcard exports turn implementation details into API

The main entry point reexports helpers, native declarations, normalized listener triggers, dispatch/context constructors, content-type tables and pipelines. Some classes expose native objects; `MatrixBot` does not. `utility-commands.ts` is empty. Meanwhile useful advanced operations such as room membership, arbitrary event retrieval and edits have no deliberate supported author-facing escape hatch.

**Evidence:** `index.ts` and exported modules. Design. Internal exposure isn't a substitute for a maintained advanced client API.

### API-38 — P1 · Generated projects teach a heavier and less reliable first run

Generated bots require maintenance password, admins and recovery key before a basic example works; they add an empty daily schedule to every module. Generated entrypoint calls `bot.start()` without awaiting/catching it. No SDK shutdown signal wiring is installed. Compose persists `/app/data`, but bot options don't set dataDir, so the actual default store `/app/.matrix-bot-kit` isn't covered by that mount. Generated gitignore ignores `data/` but not the default runtime directory. Init writes `.env.example`, while next steps tell authors to fill `.env` without the copy step.

**Evidence:** CLI templates, core default data directory. Source-traced. Recreating the container can therefore lose its default store; this was not tested with Docker.

### API-39 — P1 · CLI validation and file modification contracts are unsafe for normal edits

Module names allow leading digits, producing invalid identifiers such as `123Module`. Auto-registration finds the last literal `import ` and inserts after its next newline; multiline imports/comments can be corrupted. `init` overwrites package scripts/options and replaces invalid JSON with generated defaults; valid JSON-with-comments tsconfig is treated as invalid JSON too. Other files are skipped, so partial reruns can create an inconsistent project. There is no dry-run, overwrite policy, rollback or noninteractive setup path.

**Evidence:** `handleInit`, `handleGenerateModule`, template identifiers. Source-traced/design. These are foreseeable author workflows, not obscure protocol edge cases.

### API-40 — P1 · The tests validate internals more often than usable recipes

Listener tests assert callback invocation without using documented fields; mock contexts use broad casts and don't implement actual send chains. JS direct dispatch bypasses native filtering. CLI snapshots prove generated strings are stable, not that generated modules compile or Docker persists state. Root typecheck permits implicit any and includes tests/examples rather than consumers importing a packed artifact. The local package version and optional native package versions also differ; release-time synchronization exists, so a broken published artifact cannot be inferred from that mismatch alone.

**Evidence:** `js/tests/{api,mock_context,cli}.ts`, snapshots, root tsconfig, package manifests/release workflow. Source-traced/design. The earlier 39 passing tests are a baseline, not proof the author API works end to end.

## Verification record

No source implementation was modified during review. Local probes imported the actual source and used the existing mock context or mocked native send methods. Confirmed observations:

| Probe | Observation |
| --- | --- |
| Construct with `admin: []` | Throws `admin is required` |
| Read first image-listener argument | `request` exists; `message` does not |
| Dispatch child under group `.use` | Child runs; group pipeline does not |
| Check `bot.sendText` | Undefined |
| Dispatch one shared-source schedule tick | Both jobs run |
| Construct schedule with NaN | Accepted |
| Register `!ping` and `!PING`, direct dispatch | Both run |
| Match empty filter helper list | Unrestricted |
| Match overlapping aliases | First alias wins |
| Stop child middleware without next | Still handled; fallback doesn't run |
| Send generic audio with mocked native | Calls sendFile |
| Chain poll then text | Result undefined |
| Register via `bot.on.message` | Returns undefined |

No live homeserver, native failure injection, npm install from registry, HTTP deployment or Docker run was performed. Cross-layer issues are explicitly labeled source-traced. Suggested implementation order and acceptance checks are in [ideas.md](ideas.md).
