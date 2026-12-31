# Developing & integrating

This document covers `autobahn-cli` as a **TypeScript library**, plus its
architecture, testing and release setup. If you just want to use the
command-line tool, start with the **[README](README.md)** and
**[Usage.md](Usage.md)** instead.

The package ships both a CLI (`autobahn`) and a typed API client
(`AutobahnClient`) for the
[Autobahn App API](https://autobahn.api.bund.dev/) (`verkehr.autobahn.de`).

**Design goals**

- **Zero runtime HTTP dependencies** — built on Node's built-in `http`/`https` (no axios, no fetch polyfill).
- **One small dependency** for the CLI: [`commander`](https://github.com/tj/commander.js).
- **Strongly typed** — typed client surface and response shapes.
- **Well tested** — unit tests on Node's built-in test runner (`node --test`), every HTTP response mocked.

## Build from source

```bash
npm install
npm run build        # compiles every workspace (tsc -b) to its dist/
```

Run the locally built CLI without a global install:

```bash
node apps/cli/dist/src/cli/index.js --help    # or: npm start -- --help
# or, after `npm link --workspace apps/cli`:
autobahn --help
```

## Library usage

```ts
import { AutobahnClient, AutobahnApiError, AutobahnNotFoundError } from "@maschinenlesbar.org/autobahn-cli";

const client = new AutobahnClient(); // defaults to https://verkehr.autobahn.de

const roads = await client.roads();              // ["A1", "A2", ...]
const works = await client.roadworks.list("A1"); // AutobahnServiceItem[]
const detail = await client.roadworks.get(works[0]!.identifier!); // same service as the list

try {
  await client.closures.get("DOES-NOT-EXIST");
} catch (err) {
  // The API answers an unknown identifier with an empty 200: AutobahnNotFoundError.
  if (err instanceof AutobahnNotFoundError) console.error("no such closure");
  // A non-2xx answer (502, 404, …) is an AutobahnApiError.
  else if (err instanceof AutobahnApiError) console.error(err.status, err.detail);
  else throw err;
}
```

### Client options

```ts
new AutobahnClient({
  baseUrl: "https://verkehr.autobahn.de",
  timeoutMs: 15_000,
  maxRetries: 3,              // 429/502/503/504 and reset connections are retried (honours Retry-After,
                              // else a linear backoff from retryDelayMs; a 429 from 1 s, doubling)
  maxResponseBytes: 50 << 20, // abort responses larger than 50 MiB (0 = unlimited)
  userAgent: "my-app/1.0",
  transport: customTransport, // inject your own HTTP transport
  onWarning: (message) => console.warn(message), // an answer delivered changed (U+FFFD), see below
  bigIntegerKeys: new Set(["_version_"]),      // members whose numbers may pass 2^53: delivered as strings
});
```

**Exact answers.** A number a double can't carry exactly (out of range, past 2^53 in any form,
too small and turned into 0, or a subnormal that prints changed: `3e-324` became `5e-324`) is an
`AutobahnParseError`, never a changed value. A member named in `bigIntegerKeys` (a set or
list of non-empty member names, copied; default none, and the Autobahn API needs none: its
answers carry coordinates and ids as strings) is the one exception: its number value is
delivered as its exact literal, as written, as a JSON string (`"1858054135406919680"`, `"5"`),
whatever its size, so its type is stable. The engine does both in one linear scan of the text
before `JSON.parse` (`scanNumbers`, which quotes the declared values in place; no reviver).
Text is never changed silently either: bytes that aren't valid in the answer's charset and lone
surrogates written as JSON escapes (`\ud800`) become U+FFFD (the result is well-formed, so `jq`
reads the CLI's output), and `onWarning` gets one message naming the count and the request; the
CLI logs it as a `WARN` record of `autobahn.api`. One bad character never sinks a whole
answer.

Every option may be omitted or given as `undefined`, which means the same (the default),
so `new AutobahnClient({ baseUrl: process.env.AUTOBAHN_BASE_URL })` compiles under
`exactOptionalPropertyTypes` too.

`transport` and `sleep` must be functions when given, and an unknown option name (a
JavaScript typo such as `timeout` for `timeoutMs`) is rejected too — both as an
`AutobahnValidationError`. The numeric options must be integers in range — `timeoutMs` 0..2³¹−1, `maxRetries`
0..10 (`MAX_RETRIES`), `retryDelayMs` 0..30 000, `maxResponseBytes` 0..2⁵³−1 — or the
constructor throws an `AutobahnValidationError` naming the option (a negative or `NaN` timeout
no longer silently disables the timeout).

`baseUrl` must pass `baseUrlProblem` (exported): an absolute `http:`/`https:` URL with no
query (`?`) or fragment (`#`), no backslash, no surrounding whitespace and no control
characters, its scheme followed by exactly `//` and the host. `new URL()` drops or trims what
whitespace and control characters would add, and repairs `http:host`, `http:/host` and
`http:///host` into `http://host`, so the URL requested would not be the one typed (`Expected
an absolute http(s) URL ("https://" and the host).`). A backslash ends an http(s) host for
WHATWG as a `/` does, while text-based code reads on: `https://u:pw@a.example\@b.example` was
checked (host, cleartext warning) as one host, and its credentials could reach the other. The
engine requests the base URL as WHATWG parses it (`new URL(baseUrl).href`), the reading every
check makes, so even a transport that reads the URL as text reaches that host (the host
lower-cased, a default port dropped). Anything else makes the constructor throw an
`AutobahnValidationError` (`Invalid option baseUrl: <reason>`) before any request; the
CLI's `--base-url` parser applies the same function, and its default is
`DEFAULT_BASE_URL`. The default `userAgent` is `DEFAULT_USER_AGENT`
(`autobahn-cli/<version> (+https://github.com/maschinenlesbar-org/autobahn-cli)`, both
exported). Only an omitted (`undefined`) `baseUrl` or `userAgent` selects the
default; an empty string is rejected like `"  "`, as the CLI rejects `--base-url ""`.
The reasons never repeat the value, nor a part of it: a scheme is named (`Unsupported scheme
"ftp:"`) only when the value spells one (`<scheme>://`), since a scheme-less
`user:password@host` parses as a URL whose scheme is the user name; it reads "Expected an
absolute http(s) URL." instead. The CLI also redacts on output: `run.ts`
(`redactionFor`, `withRedactedOutput`) takes the exact userinfo of every URL argument and of `AUTOBAHN_BASE_URL`
(`credentialsIn`, exported; a base URL is read as a URL however its scheme is typed,
`typedUrlCredentials`: missing, `alice:pw@host`, or mistyped, `http//alice:pw@host` with the
colon left out, whose userinfo is everything between the first slashes and the last `@`; its userinfo starts where WHATWG starts it, after any slashes and
backslashes a special scheme such as `http:` skips, so a refused `http:///alice:pw@host` is
echoed as `http:///***@host`) and replaces it with `***` in everything it prints — commander's
usage errors, which echo rejected values, its own messages and the help's defaults — so a
password with spaces, quotes, `#`, `?` or `/` is caught as well as an ordinary one. Only a
value that starts with a scheme counts (a bare `a:b@c` is a User-Agent or a road id as often
as a credential), except as the `--base-url` value or `AUTOBAHN_BASE_URL`, where a
`user:password@host` typed without its scheme is still redacted. The
forms a server echoes a userinfo back in are replaced too (`echoedCredentialForms`): the
`Basic` value (UTF-8, as Node sends it) and the decoded `user:password` on stdout and
stderr, the password alone (4 characters or more) on stderr only, since it may well
occur in the data. A userinfo without a password (`TOKEN@host`, `TOKEN:@host`) is a token:
Node sends it as Basic `TOKEN:`, and the token takes the password's place in these forms. The engine scrubs
the same forms, and each also percent-encoded as in a URL, from error bodies, details and
transport text, and the userinfo as typed and as WHATWG sends it. Server text is scrubbed
decoded too: an error `detail` after `JSON.parse`, since a JSON escape (`\"`, `\u00e4`) hides a
credential from the scrub of the body as sent; a value the client quotes from a 2xx answer (the
identifier a detail answered with, the did-you-mean road id) with `engine.quoteServerValue`
(scrubbed before the cut); and `err.body`, which stays the body as sent unless a credential
hides behind an escape in it: then it is the decoded JSON written again (`JSON.stringify`) and
scrubbed. So `err.message`, `err.detail` and `err.body` are clean for library callers too.
`redactUrl` falls back to the same text-based cut for a value that doesn't parse as a URL. `userAgent` follows
`headerValueProblem` (exported too), which the CLI's `--user-agent` parser shares; a
value it rejects throws `AutobahnValidationError` (`Invalid option userAgent: <reason>`).

### Resource groups

`client.roadworks`, `.webcams`, `.parkingLorries`, `.warnings`, `.closures`,
`.chargingStations` — each with `.list(roadId)` and `.get(identifier)`. Plus
`client.roads()` for the motorway list, trimmed, without blank ids and de-duplicated
in the API's order (the API lists both `"A60"` and `"A60 "`; `list()` trims its road id,
so both name the same road). The API answers an unknown road id with an
empty listing, so `list()` checks an empty result against `roads()` (one extra
request) and throws `AutobahnNotFoundError` for an id that is not in it. A caller listing
several services of one road passes one lookup, `list(roadId, { knownRoads })`, so the road
list is fetched once: `checkRoad` does, and a clear road costs it four requests, not six.

## Authentication internals

The Autobahn App API requires **no authentication and no API key**. Every
endpoint under `/o/autobahn` is fully open and read-only. The client attaches
no credential headers of its own. A base URL with userinfo
(`https://user:password@mirror.example`) is the one exception, by design: Node's
`http(s).request` turns it into `Authorization: Basic …` for that host, as `curl` does
(for a mirror behind a login). It never goes elsewhere, since redirects are not
followed, and `redactUrl`/`redactUrlUserinfo` (errors.ts, linear in the text) keep it out of every message. `--base-url` is trusted input: the CLI fetches whatever
host you point it at; only `http:`/`https:` URLs are accepted, and redirects
are **not** followed — a `3xx` surfaces as an error rather than being chased to
another host. The error names the target (`redirectTarget`): the `Location` with the base
URL's credentials scrubbed as sent, before resolving it against the request URL would
percent-encode what is left of them in a new spelling, then its own userinfo redacted.

A plain-`http:` base URL gets a warning, not a refusal: `cleartextProblem(baseUrl, secrets)`
(engine, exported) returns one sentence naming the host (`url.host`, never the userinfo)
and what travels unencrypted — the base URL's credentials when it carries userinfo — or
`undefined` for `https:`, an unparseable URL and loopback hosts (`localhost`,
`127.0.0.0/8`, `::1`; nothing leaves the machine). The CLI's `action()` wrapper
(`shared.ts`, `warnOnCleartext`) logs it once per run as a `WARN` record of `autobahn.http` on stderr
for the effective base URL (flag > `AUTOBAHN_BASE_URL` > default), after the options are
parsed and before the first request; `--help`, `--version` and usage errors never get
there. (It replaces the CLI-internal `warnOnCleartextCredentials`, which warned only for
userinfo, loopback included.)

## Architecture

The repository is an **npm workspace** with two folders: `apps/` holds the programs it
publishes, `packages/` the libraries they are built from.

```
package.json         # private workspace manifest: no version, never packed
apps/cli/            # @maschinenlesbar.org/autobahn-cli — the published package
  package.json       # its version, bin, files (no workspace package in dependencies)
  src/index.ts       # library entry: re-exports @maschinenlesbar.org/autobahn-client, + VERSION
  src/cli/           # the CLI (below)
  test/              # CLI tests and every conformance-*.test.ts
packages/client/     # @maschinenlesbar.org/autobahn-client — private, shipped inside the CLI's tarball
  src/               # the API client (below)
  test/              # tests that only touch the client, + the transport helpers
tools/pack/          # prepack/postpack: ship the client (dist/node_modules) and commander in the tarball
tools/bump.mjs       # version bump + commit + tag (npm run bump)
tools/sbom/          # the lockfile-pinned CycloneDX tool of release.yml's SBOM job (not a workspace)
tsconfig.docs.json   # TypeDoc only: the package entry, with the client read from its sources
```

- **The client is its own package** so a later MCP app can share it with the CLI. It is
  never published on its own: `apps/cli`'s `prepack` copies it into
  `apps/cli/dist/node_modules/`, where the CLI's imports find it, and the tarball ships it
  as plain files — so npm lists only commander (bundled) as a dependency, never the
  private client. `apps/cli/package.json` therefore doesn't name the client; prepack finds
  it through `apps/cli/tsconfig.json`'s project references. The library
  entry re-exports the client's `"."`, so `import { AutobahnClient } from
  "@maschinenlesbar.org/autobahn-cli"` is unchanged.
- **The client's exports:** `"."` is the public library surface (`src/index.ts`);
  `"./internal/*"` maps to any module (`…/autobahn-client/internal/engine`) for what the
  CLI needs beyond that; `"./test/*"` reaches the client's test helpers from the CLI's
  tests (not bundled). Only `"."` is part of the library.
- **Dependencies point one way:** the app depends on the client, the client on nothing
  in the workspace.
- **The version lives in `apps/cli/package.json`** and belongs to the CLI: `version.ts` is
  in `apps/cli/src/cli/`, the library entry exports its `VERSION`, and the CLI sends
  `autobahn-cli/<version> (+https://github.com/maschinenlesbar-org/autobahn-cli)` as its
  User-Agent (`USER_AGENT`, handed to the client by `defaultDeps.createClient`). The client
  has no release version of its own; its `DEFAULT_USER_AGENT`, sent by a library user who
  sets no `userAgent`, names the project without one. The root has no version; a plain
  `npm version` at the root is refused. Release with `npm run bump -- <patch|minor|major>`,
  which bumps the app, commits (the bare version as the message) and tags `vX.Y.Z`.
- **TypeScript:** `tsconfig.base.json` holds the compiler options; every workspace has a
  `tsconfig.json` (`src/`) and a `tsconfig.test.json` (`test/`), and the root
  `tsconfig.json`/`tsconfig.test.json` reference them, built with `tsc -b`.

The client (`packages/client/src/`) and the CLI (`apps/cli/src/`):

```
packages/client/src/
    types.ts     # response interfaces (typed list items; details as JsonObject)
    query.ts     # dependency-free query-string builder
    http.ts      # the Transport interface + default node:http/https transport
    engine.ts    # URL building, retry/backoff, JSON/raw decoding, error mapping
    errors.ts    # AutobahnError / AutobahnApiError / AutobahnNetworkError / AutobahnParseError / AutobahnValidationError
    validate.ts  # the Problem type + assertValid(): input rules shared by library and CLI
    client.ts    # AutobahnClient — a generic ServiceResource per service group
    index.ts     # the client's public surface (the library entry re-exports it)
apps/cli/src/cli/
    version.ts   # VERSION from apps/cli/package.json (--version, the library entry) + USER_AGENT
    io.ts        # injectable I/O seam (stdout/stderr), the logger and the clock
    log.ts       # the stderr log: records with ts, level, topic; --log-format text|jsonl
    shared.ts    # option parsers (one value each: forbidRepeatedOptions), global-option resolver
    output.ts    # the JSON renderer: control characters escaped, a too-deep answer an OutputError
    commands/    # roads + the six service command groups
    program.ts   # assembles the commander program from injectable deps
    run.ts       # parses argv -> exit code (no process.exit; testable)
    index.ts     # #! bin shim
```

**Design notes**

- The HTTP layer is a single `Transport` function (`(req) => Promise<HttpResponse>`). The default
  uses `node:http`/`node:https`; tests inject a mock. This keeps the client free of any HTTP framework.
- The CLI is built around injectable `CliDeps` (client factory + I/O), so the whole program can be
  driven in-process by tests with a mocked client and captured output — no subprocesses.
- The six services share one generic `ServiceResource`, so adding a service is a one-line change.

### Library / technical terms

**API client.** [`AutobahnClient`](packages/client/src/client.ts) — the typed,
service-grouped wrapper over the API. Usable as a library independently of the
CLI; defaults to `https://verkehr.autobahn.de`.

**Service resource.** A `ServiceResource` exposing `.list(roadId)` and
`.get(identifier)` for one service. The client exposes six:
`client.roadworks`, `.webcams`, `.parkingLorries`, `.warnings`, `.closures`,
`.chargingStations`, plus the standalone `client.roads()`.

**Transport.** A single function `(HttpRequest) => Promise<HttpResponse>`
([`http.ts`](packages/client/src/http.ts)). The default uses Node's built-in
`http`/`https`; tests inject a mock. This is the only HTTP seam.

**Request engine.** [`RequestEngine`](packages/client/src/engine.ts) — builds URLs,
serialises queries, applies retry/backoff, decodes JSON responses (by the
Content-Type charset, UTF-8 by default, a leading BOM dropped) and maps
errors. Sits between the client's resource methods and the transport.

**RawResponse.** The low-level result of a request: `{ data: Buffer,
contentType, status }` — raw bytes plus metadata, before JSON decoding.

**Query-string builder.** [`query.ts`](packages/client/src/query.ts) — a dependency-free
serialiser: omits `undefined`/`null`, repeats keys for arrays (`?id=a&id=b`),
renders booleans as `"true"`/`"false"`, dates as ISO-8601, and encodes spaces as
`%20`.

**CliDeps / CliIO.** The dependency-injection seam for the CLI
([`io.ts`](apps/cli/src/cli/io.ts)): a client factory, an I/O object (`out`/`err`) and the
environment (`env`, read for `AUTOBAHN_BASE_URL`; tests pass `{}`).
Lets the whole CLI run in tests with a mocked client and captured output — no
subprocess.

**Error types.** [`errors.ts`](packages/client/src/errors.ts): `AutobahnApiError`
(non-2xx, carries `status`/`detail`/`url`/`body`; `detail` is sanitised and cut at
500 characters — `sanitizeServerText` reads at most the first 16 384 characters of server
text and cleans it in linear time — `body` is the full text; the message also cuts the URL at 500
characters, `url` keeps it whole; a cut never splits a surrogate pair (`cutText`), so the
message stays well-formed), `AutobahnNetworkError`
(transport failure/timeout, including anything an injected transport throws, raised as
`GET <url> failed: <reason>` — the URL redacted, `(after N retries)` when a reset was
retried — with the original as `cause` — never a configuration error: a bad `baseUrl` or
`userAgent`, a numeric option out of range or a blank, `.`/`..` or `/`-containing road
id or identifier throws an `AutobahnValidationError` before any request),
`AutobahnParseError` (bad JSON, an empty body, an unknown charset or a compressed
body, a 2xx body without the expected shape, a detail about another identifier, or a number
JSON.parse can't carry exactly — out of a double's range, past 2^53 in any written form, too
small and turned into 0, or a subnormal (below 2.2250738585072014e-308) that does not print as
written, `3e-324` becoming `5e-324`; below 2^53 and above the subnormal range a decimal
fraction keeps a double's precision, as JSON means it; past 2^53 and below the normal range
the number as printed, `String(value)`, is compared with the number as written, so
`12345678901234567890`, which prints as `12345678901234567000`, is refused, while `1e23` or
`1.7976931348623157E308`, a double a server printed in its own shortest form, passes). Every
error about an answer names the request like a network error does: `GET <url>: …`, the full
request URL with userinfo redacted and cut at 500 characters (`GET <url>: the answer is not
valid JSON (expected JSON, got Content-Type "text/html").`, `GET <url>: empty response body.`,
`GET <url>: unexpected response shape: expected …`, `GET <url>: asked for identifier "…", got
"…".`, `GET <url>: the number … cannot be represented exactly.`, and for a body too large
to become one string, 512 MB and more, possible only with `maxResponseBytes: 0` or
`--max-response-bytes 0`: `GET <url>: the answer is too large to read as text (N bytes; the
longest string is 536870888 characters).`, ERROR record of `autobahn.api`, exit 1, where an
error status with such a body keeps its `AutobahnApiError`, without the body). All extend
`AutobahnError`. `AutobahnNotFoundError` (a road id the API does not know, or an
identifier the detail endpoint answers with an empty body; CLI exit `4`) extends
`AutobahnError` too — it is not an `AutobahnApiError`.

**Input validation.** [`validate.ts`](packages/client/src/validate.ts): a rule is a pure
`<thing>Problem(value)` function that returns why a value is invalid, or `undefined`.
The library enforces it with `assertValid(name, value, problem)` before any request,
which throws `AutobahnValidationError` (extends `AutobahnError`, exported) with the
message `Invalid <name>: <reason>`; a method that returns a promise rejects with it. The
CLI's option and argument parsers call the same `…Problem` functions (`parseId` wraps
`idProblem` for the `<roadId>`/`<identifier>` arguments), so an input gets the same
outcome on both sides. Every value that goes into a request passes one function for its kind:
`tokenProblem`/`normalizeToken` for ids (trimmed and NFC; no control or format character at
all, no lone surrogate, which `encodeURIComponent` would throw a raw `URIError` for), which
`idProblem` and `roadIdProblem` run first. A value that holds only invisible characters or
combining marks is blank. A refusal quotes the value with every invisible character escaped
(`quoteValue`: `"a\u200bb"`) and cut at 500 characters. The kit's `textProblem`/`normalizeText`
(free text) and `splitList`/`listProblem` (comma lists) are exported too; the Autobahn API
takes neither, so no command uses them. And `run.ts` reports an `AutobahnValidationError` raised in an
action as a usage error (an `ERROR` record of `autobahn.cli`, exit `2`, like commander's own parse errors).

**Retry / backoff.** Transient `429` (rate-limited), `503` (service
unavailable) and the gateway errors `502`/`504` are retried automatically with backoff, up to `maxRetries`
(default `2`). The backoff is linear from `retryDelayMs` (200 ms) — except for a `429`,
which waits from 1 s, doubling per retry (at most 30 s). A `Retry-After` header (both
delta-seconds and HTTP-date forms) can make a wait longer, clamped to a 30s ceiling so a
pathological value cannot hang the CLI, but never shorter: `Retry-After: 0` or a date in
the past still waits the backoff, so retries never burst.
`AutobahnApiError.isRetryable` reflects this. A reset connection
(`isTransientNetworkError`: `ECONNRESET`/`EPIPE`/`ECONNABORTED` as the network error's
`cause`) is retried with the linear backoff too. Only `GET` and `HEAD` are retried: a
caller of the public `RequestEngine.request` with another method gets one attempt.

Each retry is announced: the engine option `onRetry(event: RetryEvent)` (exported type:
`{ retry` (1-based), `maxRetries`, `delayMs`, `status?` (absent for a reset), `url` (userinfo
redacted) `}`) is called once per retry right before the sleep, never when there is none, and
a throw in it is swallowed. The CLI's `action()` sets it to log one `WARN` record of
`autobahn.http`, `HTTP 503 from <host>: retry 1 of 3 in 2 s` (`retryMessage`; host only, whole
seconds, ms under 1 s). Tests: `test/retry-log.test.ts`.

**`maxResponseBytes`.** A hard cap on response body size (default 100 MiB;
`0` disables) that defends against memory exhaustion from a hostile or buggy
endpoint. The default transport aborts as soon as the cap is passed; the engine also
checks the body any transport returns, so the cap holds for custom transports too. The
default transport joins small chunks as they arrive (at most 1024 kept unjoined, or 64 KiB), so
the memory an answer holds follows its bytes, not the number of chunks a server sends it in: two
million one-byte chunks used to exhaust a 256 MB heap.

**Custom transports.** A transport may return the body as a Buffer, any `ArrayBuffer`
view (fetch's `Uint8Array`, from any realm) or an `ArrayBuffer`, and the headers as a plain
record in any case, a `Headers` object or a `Map`. Whatever it throws becomes an
`AutobahnNetworkError`; a reset reported as Node's `ECONNRESET`/`EPIPE`/`ECONNABORTED` or
undici's `UND_ERR_SOCKET` anywhere in the `cause` chain is retried like a 502.

**`timeoutMs`.** Bounds a request two ways (default 30s; `0` disables): a
socket-inactivity timeout *and* an overall wall-clock deadline armed at request
start. The deadline stops a slow-drip endpoint that resets the inactivity timer
forever (one byte at a time) from holding the CLI open under the size cap. The engine
enforces the deadline itself, for every transport: the transport gets an `AbortSignal`
(`HttpRequest.signal`) that fires at the deadline, with the timeout error as its reason, and the
call rejects then whether the transport stops or not, so a `fetch` or `node:http` transport can't
hang a caller. The built-in transport stops with that reason; for a signal some other caller
aborted (the MCP server's tool call: its deadline, a cancellation) it says "Request aborted by its
caller before it finished", never a timeout it didn't have.

**Empty-body not-found.** The detail endpoint answers an unknown identifier with
HTTP 200 and an empty body rather than a true `404`. For `get` (the engine's
`getJson(..., { emptyIsNotFound: true })`) an empty (or whitespace-only) body is
not-found: an `AutobahnNotFoundError` naming the status the server really sent (CLI
exit `4`) — not an `AutobahnApiError` with an invented `404` — instead of a misleading
parse error. Everywhere else an empty body raises
`AutobahnParseError` (`GET <url>: empty response body.`, exit `1`).

## Testing

```bash
npm test          # builds, then runs `node --test` over each workspace's dist/test
npm run coverage  # the same tests in one run, with a coverage report
node --test apps/cli/dist/test/cli.test.js   # one file, after a build
```

The client's tests are in `packages/client/test/` (`query`, `http`, `engine`, `client`,
`types`), everything that drives the CLI is in `apps/cli/test/`.

- **`query.test.ts`** — query-string serialisation.
- **`http.test.ts`** — the default transport against a real loopback `http.createServer`.
- **`engine.test.ts`** — URL building, JSON decoding, error mapping, 429/502/503/504 retry — mocked transport.
- **`client.test.ts`** — every resource's method/URL mapping — mocked transport.
- **`validate.test.ts`** — `assertValid` and the `parity()` helper (`apps/cli/test/helpers.ts`), which sends one input through `run()` and through the library, each on a recording mock transport, so a test can assert both give the same outcome.
- **`shared.test.ts`** — option parsing (`parseIntArg`) and `toEngineOptions` mapping.
- **`cli.test.ts`** — end-to-end command parsing, rendering, error/exit codes and option flow-through — mocked client.
- **`parity.test.ts`** — CLI ↔ library parity: the same input through `run()` and through the library must give the same outcome (both reject without a request with the same reason, or both send the same requests).
- **`io.test.ts`** — the default I/O seam: EPIPE and other stdout/stderr write errors.
- **`output.test.ts`** — the renderer: an answer too deep or too large to print (the cause named, "try --compact" only where `--compact` prints it, probed on the runtime), and which `JSON.stringify` path `--compact` takes (the gap path only for a string or key of 64 Mi characters or more).
- **`log.test.ts`** — the record helpers of `apps/cli/src/cli/log.ts` on their own
  (`escapeForRecord`, `formatLogRecord`); the CLI-level checks are P23's.
- **`types.test.ts`** — compile-time checks of exported library types (e.g. `ServiceResource`), and a consumer file compiled by `tsc` with `exactOptionalPropertyTypes` that passes `undefined` for every option (it starts a process: 30 s).
- **`conformance-p*.test.ts`** — the checks shared across the `*-cli` repos, the same files
  everywhere with only an adapter block at the top: P1 CLI redaction, P2 library
  redaction, P4/P19 configuration validation, P5 the transport contract, P6 the retry
  policy, P7 pipes and exit codes (runs the built bin), P8/P9/P13 charset, response
  shapes and error classes, P20 the stderr warning for a plain-`http:` base URL (its
  other-secret case is skipped: the API takes no key), P21 the README's relative links
  (README.md ships to npmjs.com, so a link to a document the `files` allowlist leaves out
  must be an absolute GitHub URL), P23 the log records on stderr and `--log-format`, P24 the
  input corpus (every id that goes into a path is sent trimmed or refused, on the CLI and in the
  library alike; the API takes no free text, so its text-filter case has no inputs), P25 the
  response corpus (a number a double can't carry, or an empty listing, is an error, never a
  changed value; a subnormal that prints changed too; the error names the request), P26 output
  integrity (stdout redirected to a file and cut short is an `ERROR` record, exit 1; its `-o`
  tests are skipped, `HAS_OUTPUT_OPTION = false`: autobahn has no `-o`), P27 big and odd answers (a large flat answer
  and one of DEL characters print within a small heap, or are "too large" past V8's longest
  string; an answer in two million one-byte chunks is read within a small heap; a lone surrogate or invalid bytes become U+FFFD with a `WARN` record of
  `autobahn.api`), P28 hostile error answers (a number with a long run of
  zeros and a run of control-string introducers cost milliseconds; a 16 MB error message and
  6 million lone surrogates end cleanly within a small heap; a credential echoed with JSON escapes,
  in a value the client quotes (the answered identifier) or in a redirect's Location never
  reaches an error), P29 base-URL credentials (a userinfo without a password is a token, scrubbed
  in every form; a backslash in the base URL refused, and a scheme not followed by exactly `//`
  and the host, never echoing its password; requests go to the parsed host; the stdout redaction
  is linear), P30 output links (`--force` and links in shared directories; all skipped,
  `HAS_OUTPUT_OPTION = false`, with stand-ins for the `-o` types autobahn doesn't have), P31 the
  release pipeline (the SBOM tool locked in `tools/sbom/`, installed without scripts, never
  through `npx`; pack, SBOM and release separate jobs, only the release job with
  `contents: write`, and it runs only `gh` on a tarball checked against the pack job's sha256;
  reads `release.yml` as text, no adapter). Mock transports or local servers only, never the
  live API.
- **`package.test.ts`** — the published package: `npm pack --dry-run` in `apps/cli` must list the library, the bin and `version.js`, and no sources, tests, maps, skills or site; the documents `prepack` copies in (README, LICENSE, the licence documents) must exist at the root and be shipped, and every dependency must be bundled. (The dry run skips `prepack`: running it during the tests would put the bundled copies in front of the workspace links. CI packs and installs the real tarball.)

## Continuous integration

GitHub Actions workflows under `.github/workflows/`:

- **ci.yml** — type-check, build and test on Node 22/24/26 for every push and PR; then pack
  each published app (the CLI and the MCP server), check the pack left nothing behind, install it
  globally with the registry out of reach and run its bins; `interop` runs the MCP server against
  the official client; `docs` builds the API docs (warnings fail it) and the command reference.
- **images.yml** — both container images built, smoke-tested (amd64 and arm64) and scanned on
  every push and weekly (see [Container image](#container-image)).
- **release.yml** — on a `v*` tag (made by `npm run bump`, which bumps both apps), the jobs below plus `image`, `image-sbom` and `attest` (see [Container image](#container-image)); the first three: `pack` (contents: read) verifies the tag matches `apps/cli/package.json`, tests, runs `npm pack --workspace apps/cli` and records the tarball's and the notes' sha256 as job outputs; `sbom` (contents: read) writes the CycloneDX SBOMs (scoped to the `apps/cli` workspace) with the tool locked in `tools/sbom/` (`npm ci --ignore-scripts --prefix tools/sbom`, never `npx`); `release`, the only job with `contents: write`, checks the downloaded files against those digests and runs only `gh` to create the GitHub Release with the tarball, both SBOMs and the notes. To update the SBOM tool, change its version in `tools/sbom/package.json` and run `npm install --package-lock-only --ignore-scripts` there; don't chain its install into an npm script (the `tools/docs/` rule). The release notes come from the Conventional-Commit subjects since the previous tag (`.github/scripts/changelog.mjs`); mark a change a script or library caller must adapt to with `type!:` or a `BREAKING CHANGE: <what to do>` footer, and it is also listed under **Behaviour changes** at the top. A change that wasn't marked when committed can still be listed: put a `BREAKING CHANGE:` footer per change into the release commit (the bare version commit `npm run bump` makes is left out of the type groups, but its footers are read).
- **publish.yml** — manual dispatch from the release tag (`gh workflow run publish.yml --ref vX.Y.Z`; the version is the tag's): both release tarballs to npm via OIDC **Trusted Publishing** (no stored `NPM_TOKEN`) with provenance, and both image archives to ghcr.io (see [Container image](#container-image)).
- **docs.yml** — build the project website (`site/`, English and German) with the TypeDoc API docs
  under `/api/`, and deploy both to GitHub Pages on each `v*` tag.
  TypeDoc runs from the isolated, lockfile-pinned `tools/docs/` toolchain because it
  needs the TypeScript 6 compiler API, which TypeScript 7 no longer ships; locally,
  run `npm ci --prefix tools/docs` once before `npm run docs`.

## MCP server (apps/mcp)

`apps/mcp` is the second published app, `@maschinenlesbar.org/autobahn-mcp` (bin
`autobahn-mcp`), released in lockstep with the CLI: `npm run bump` bumps every
published app under `apps/` together, one version, one tag. Its npm README is the root
`MCP.md` (prepack packs `<APP>.md` for an app that has one).

| Module | Role |
|---|---|
| `packages/client/src/operations.ts` | The skills' use cases as library functions (checkRoad, findChargingStations; latLong, serviceResource), with their traps built in. Public API of both packages. |
| `packages/log` | The log records (text/jsonl), shared by both apps; `createLogger({ program })`. |
| `src/mcp/tools.ts` | This repo's: the five tools (flat input schemas with limits, no root combinators; one object output schema each; descriptions under 2000 characters), the instructions, the licence, the hints the server's messages give. |
| `src/mcp/api.ts` | This repo's: how the kit reaches the client (`AutobahnClient` as `Client`, `AutobahnError` as `ClientError`, …, `apiBase`). This client is built without credentials, so it exports no `CHECK_CLIENT_OPTIONS`: `config.ts` builds one at start to check `--base-url` and `--user-agent`, so a value the client's constructor refuses is a usage error (exit 2), never a crash. |
| `src/mcp/server.ts` | The McpServer factory, the tool types, `callTool`: deadline (`--call-timeout`, after which a tool has a moment to answer with the part it has read) and the caller's cancellation, carried to every request through the limiter (the client's calls take no signal of their own), cleaned (a text over 2000 characters cut with a mark and `truncated`; a tool that passes long text on purpose allows more with `maxFieldLength`) and fitted answers, `source` naming another origin a redirect fetched the answer from (the limiter notes each hop; never here, since this client follows no redirects), failures as `isError` results (an upstream answer over the 16 MiB read limit says that narrower options don't help, not the result cap's `SIZE_HINT`). |
| `src/mcp/result.ts` | `cleanStrings` (control, bidi, zero-width, tag and other invisible characters dropped in values and keys, an emoji's joiners kept), `fitResult` (answers fitted under `--max-result-chars`: the page's entries dropped first, then long texts cut further, then other lists' entries, which `reason` names; `nextOffset` only for a page that lost entries; a list keeps its first entry, `notes` stay whole, and so do the lists or objects a tool names in `keepWhole` (a snapshot or a dictionary, of which a part would be wrong data; not the page); a tool error when that is not enough, naming the kept ones). |
| `src/mcp/limiter.ts` | One per process around the upstream transport: 2 in flight, 120 a minute, a pause of at most 30 s on 429 for the origin that sent it, a bounded queue; a request they would hold past its deadline refused at once. |
| `src/mcp/http.ts` | node:http adapter for the SDK's `createMcpHandler`: POST /mcp, /healthz, Host and Origin checks (the SDK does neither) and CORS for an allowed origin, 1 MiB body, 8 requests at once, timeouts. |
| `src/mcp/stdio.ts` | stdio that answers the requests it has read when stdin ends, and a line that isn't JSON-RPC with an error (-32700, -32600) and a WARN record. |
| `src/mcp/config.ts`, `run.ts`, `index.ts` | Options (`node:util` parseArgs), argv -> exit code, the bin (console into log records, SIGINT/SIGTERM, stdin's end). |
| `src/mcp/credentials.ts`, `auth.ts` | The credentials hook (api.ts's `findCredentials`; this API needs none) and the secrets redacted from results and records (`Secrets`: a value under 16 characters only as a whole occurrence, not inside a run of letters and digits of any script; a longer one, a token, wherever it stands); the HTTP bearer token of `--auth-token-file` (read once at start: no link, owned by the server's user, mode 600, one token of at least 32 characters, a regular file opened non-blocking, so a FIFO is refused at once instead of blocking the start). |

The protocol is the SDK's: `@modelcontextprotocol/server` 2.5.0, bundled with its core, zod and `@opentelemetry/api` (telemetry stays off)
(prepack). It serves the 2026-07-28 revision and the 2025 handshake (2025-11-25, 2025-06-18)
statelessly, on stdio (`serveStdio`) and HTTP. The SDK bundles AJV 8.18 into its own code to
validate tool arguments against the input schemas; an SBOM doesn't list that copy.

Accepted SDK behaviour on stdio: a client that sends `notifications/initialized` and a request
before the answer to its `initialize` (the MCP lifecycle says it must wait) gets its answers
late, at the next event on the connection, because `serveStdio` decides the protocol era from
the opening exchange. Real clients wait (the official one: three concurrent calls in ~10 ms), so
nothing is worked around here.

**The kit.** Everything in `apps/mcp` but `tools.ts`, `api.ts`, `test/helpers.ts`,
`test/tools.test.ts` and the conformance tests' adapter blocks, plus `packages/log`,
`apps/cli/src/cli/limits.ts`, `tools/image/` (but `smoke.json`), `tools/interop/` (but
`interop.json`), `tools/bump.mjs`, `tools/pack/` and the workflows `ci.yml` (but its `docs` job, this repository's own), `images.yml`,
`release.yml` and `publish.yml`, is the kit of `create-cli-template` (in the api-cli workspace),
the same in every repository with an MCP server: a fix lands there first and comes here with
`npm run sync-kit -- ../autobahn-cli` (run in create-cli-template; `--check` lists the
drift).

Tests (`apps/mcp/test`) run in-process over the SDK's InMemoryTransport with raw JSON-RPC (the
kit's `harness.ts`). The rules every server follows are the shared conformance tests
`conformance-m1-…` to `conformance-m12-…` (protocol and tool rules, HTTP, Host and Origin,
stdio with the built bin, config, limiter, result shaping, drain, call errors, MCP.md,
credentials, the HTTP bearer token of `--auth-token-file`: `auth.ts`, required where `api.ts`
exports `HTTP_NEEDS_AUTH_TOKEN = true`, for an API called with a personal account), each with
an adapter block naming this repo's calls and mock answers (this API needs no credentials, so
the credentials tests are skipped); `tools.test.ts` holds this server's
own (the five tools, the traps). The stdio tests start the built bin (30 s each). `tools/interop/` checks the built server against the official
client 2.5.0 (stdio and HTTP; legacy, auto and pinned 2026-07-28) in ci.yml's `interop` job;
it has its own lockfile and is never installed by the workspace, release or publish runs; the
calls it makes and the mock's answers are in `tools/interop/interop.json`.

## Container image

`tools/image/` builds both apps' images (Dockerfile targets `cli` and `mcp`) from their release
tarballs (`npm pack` output), never from source: `ADD` unpacks it onto distroless Node 24 (Debian 13, `nonroot`, uid 65532), so the image
holds exactly the files npm users get. The base, BuildKit, the test registry, skopeo (local runs
only), syft and grype are pinned in `pins.json`; bump them in the deps round. A Node or Debian
security fix reaches the image only through a new base digest, so it means a patch release.

| Script | What it does |
|---|---|
| `build.mjs` | Multi-arch OCI archive (amd64, arm64), reproducible: no provenance or SBOM attestation, timestamps from `SOURCE_DATE_EPOCH` (default: the HEAD commit's time). Two builds give the same index digest; compare index digests, not files. |
| `push.mjs` | Copies the archive to a registry with skopeo (`--all --preserve-digests`) and checks the digest the registry serves. Used for the local test registry and for ghcr.io. |
| `smoke.mjs` | First checks the image as it ships: its configured user, and the process's uid and gid without `--user`, must be 65532 (the Dockerfile's own `USER 65532:65532`, which holds even on a base without that user). Then runs it read-only, without capabilities, as an arbitrary uid: `--version`, `--help`, a network error, one request to a mock upstream (`smoke.json`), and `docker stop`, which must end a waiting call with 143 in under 5 s. |
| `sbom.mjs` | One CycloneDX SBOM per platform with syft, and with `--gate true` grype over them: a fixable high or critical finding fails. Accepted findings go into `.grype.yaml` with a reason. CI only. |

Locally (colima; the scripts never read your docker config, so no credential helper is asked):

```bash
export DOCKER_HOST=unix://$HOME/.colima/default/docker.sock
npm pack --workspace apps/cli --pack-destination dist-artifacts
node tools/image/build.mjs --app cli --tarball dist-artifacts/<tarball>.tgz --out dist-artifacts/cli.oci.tar
docker run -d -p 127.0.0.1:5000:5000 <registry pin from pins.json>
node tools/image/push.mjs --archive dist-artifacts/cli.oci.tar --to 127.0.0.1:5000/autobahn-cli:dev
node tools/image/smoke.mjs --app cli --image 127.0.0.1:5000/autobahn-cli@<index digest>
```

In CI: `images.yml` does all of it on every push and weekly, with the arm64 image smoke-tested on
an arm64 runner and the vulnerability gate. In `release.yml` the job `image` builds from the
checked tarball and records the archive's digest, `image-sbom` makes the SBOMs (no gate: the
scanner's database changes daily), `attest` signs build provenance for the tarball, the archive
and the image index, and the release attaches the archive, the image SBOMs and `SHA256SUMS`.
`publish.yml` publishes the release's own files: both tarballs to npm and both archives to
`ghcr.io/maschinenlesbar-org/autobahn-cli` and `…/autobahn-mcp` (with the run's `GITHUB_TOKEN`), each checked
first against the immutable release (`gh release verify-asset`) and the provenance `release.yml`
signed for that tag (`gh attestation verify`).
`apps/cli/test/conformance-p32-image-pipeline.test.ts` (shared) pins these rules.

As PID 1 the bin shim listens for SIGINT, SIGTERM and SIGHUP (`exitOnSignalsAsPid1`): without
a listener the kernel drops them, and `docker stop` would wait 10 s and kill.

## Website

The project website — <https://maschinenlesbar.org/autobahn-cli/> in English and
<https://maschinenlesbar.org/autobahn-cli/de/> in German — is built from `site/` with
[Jekyll](https://jekyllrb.com/), [banira](https://sebs.github.io/banira/) web components and
[Fylgja](https://fylgja.dev/) CSS, and deployed by `docs.yml` together with the TypeDoc API
reference under `/api/`. Its content comes from this repository: the README intro and quick
start, the command tree of the built CLI (`site/scripts/cli-reference.mjs`), `Usage.md`,
`GLOSSARY.md` and its German version `GLOSSARY.de.md`, the skills, and the skill examples in
`EXAMPLE.md` and `EXAMPLE.de.md`. The only repo-specific files are `site/_config.yml` (which
also says where the published manifest and the built program are: `manifest:
apps/cli/package.json`, `program: apps/cli/dist/src/cli/program.js`) and
`site/_data/project.yml` (the German intro and the access requirements); the rest of `site/` is
identical in every maschinenlesbar.org CLI. Its originals are in `kit/` of the organisation
website's repository (`maschinenlesbar-org.github.io`): change them there and copy them into
every CLI with `node kit/sync.mjs`. `site/kit.json` holds the kit's version and the
checksums; the site build stops if a shared file was edited here. When the README intro
changes, update the German intro in `site/_data/project.yml`.

The build also writes `sitemap.xml`: every page in both languages, and `/api/`. Crawlers
find it through `robots.txt` at the root of maschinenlesbar.org, which only the
organisation website can serve; its `site/_data/sites.yml` lists every site's sitemap, so a
new CLI gets a line there.

Every page carries a description and Open Graph tags for link previews, and the home
pages schema.org JSON-LD (`SoftwareApplication`); the preview image and the icons are the
organisation website's. `site/404.html` is this site's not-found page, in both languages.

```bash
npm run build                        # the CLI, for the command reference
cd site && npm ci && bundle install  # once (Node >= 22.12, Ruby 3.4, Bundler)
npm run serve                        # http://127.0.0.1:4000/autobahn-cli/
```

## License

Licensed under **[AGPL-3.0-or-later](LICENSE)** — see
**[LICENSING.md](LICENSING.md)**. This project does **not** accept external code
contributions; see **[CONTRIBUTING.md](CONTRIBUTING.md)**.

## The log on stderr

Every diagnostic line on stderr is a log record (`apps/cli/src/cli/log.ts`): a timestamp, a level
(`ERROR`, `WARN`, `INFO`) and a topic, `autobahn.<area>`. `--log-format text` (the default)
writes it log4j style, `<ISO 8601 UTC> <LEVEL padded to 5> [<topic>] <message>`;
`--log-format jsonl` writes one JSON object per line with exactly `ts`, `level`, `topic`
and `msg`. A record is always one line: `formatLogRecord` runs `escapeForRecord` over
the message (text) or the whole JSON object (jsonl), which writes CR and LF as `\r`/`\n`,
every other C0 control but TAB, DEL and C1 as `\u00XX`, and U+2028, U+2029 and the bidi
controls as `\uXXXX`, so no text that reaches a record, by whatever path, can split it,
forge another one or steer the terminal. Before that a lone surrogate (half a
character, which jq rejects, stopping the whole stream) becomes U+FFFD (`toWellFormed`),
and a message longer than `MAX_RECORD_MESSAGE` (4000 characters, exported) is cut at a
code point and ends in `… (N more characters)`. Own messages cut a value they quote at
the source too, at `MAX_MESSAGE_VALUE_LENGTH` (500, `cutForMessage`, `quoteValue`), so a
library caller's `err.message` is bounded as well. The areas are `cli` (usage errors — commander's and the CLI's own pre-parse
checks — the `(run "… --help" for usage)` pointer after them as `INFO`, other errors and
unexpected ones), `api` (the API's answers: an HTTP error, an unknown road id or
identifier, and a malformed answer — an `AutobahnParseError`: bad JSON, the wrong shape or
content type, an empty body, a detail about another identifier — as well as a listing
that answered 404 and a failed road-list check, which take the area of their cause:
`areaOf` in `run.ts`), `http` (network errors, the cleartext warning) and `output` (a failed write
to stdout, an answer it can't print: `OutputError`, exit 1, naming the cause — "nested too
deeply" for a stack overflow, "too large" for a text past V8's longest string (2^29 − 24
characters); "try --compact" is added only when the compact form of that very answer prints,
probed, since whether compact output survives deep nesting depends on the Node version and the
machine's stack. `holdsHugeString`, which picks the compact path, walks the answer iteratively
without an allocation per value. `escapeControlChars` writes DEL, C1 and the bidi controls as
`\uXXXX`; it measures the escaped length first (past V8's longest string the answer is "too
large to print (N characters once its control characters are escaped)") and builds the text in
64 Ki chunks, so an answer of DEL characters prints within memory). Code logs through
`logOf(deps)` and never writes diagnostics with `io.err` directly. `run()` builds the
logger from argv before commander parses it (`logFormatFromArgv`, which skips the value of
one of the program's own value options, as commander does (`valueOptionsOf`: a subcommand's
value option does not count, since commander takes the program's options out of argv first); used only for the records of a parse
error: the program's first `preAction` hook then sets the format commander parsed, so
`--user-agent --log-format=jsonl` logs text), with the run's redaction
(`redactionFor`, `withRedactedOutput`), which replaces a secret in the message only,
before it is escaped, and writes the record to the raw stderr: the frame is never
touched, and a secret is kept out of the log in either format, also one that holds DEL,
C1 or bidi characters. commander's own output is buffered and
flushed once the outcome is known (`flush` in `run.ts`): help shown for a bare invocation
goes to stdout as it is, and on stderr it is one record per line (`commanderRecords`):
commander's `error: …` an `ERROR` record of `autobahn.cli`, with a `(Did you mean …?)`
line joined to it, and anything else (the `(run "… --help" for usage)` pointer) an
`INFO` record per non-blank line. A bare `autobahn` with no arguments shows its help on stdout and exits 0; a command group or
global options without a command log an `ERROR` "missing command: `autobahn roadworks
<subcommand>`" first, then the help as `INFO` records, and exit 2, so there is no failed run
without an `ERROR` record. `CliDeps.now` makes the timestamps
testable. stdout carries data only. A failed write to stdout other than a closed pipe
(EPIPE/ENOTCONN, which exits 0 quietly) is an `ERROR` record of `autobahn.output`
(`Could not write to stdout: …`) and exits 1 — also a write cut short when stdout is a
regular file (`> out.json` under a file-size limit or on a full disk: EFBIG, ENOSPC), which
`stdoutWriter` (`io.ts`) writes with `writeAll` and reports as stdout's `error`, where Node's
stream ignored the short count and exited 0 —: the bin shim's `handleOutputErrors` logs it
outside `run()`, through `processLogger(argv)`, in the format argv asks for and with the
run's redaction. Node's own process warnings (`NODE_TLS_REJECT_UNAUTHORIZED=0`) are
`WARN` records of `autobahn.cli` too: the bin shim installs `installWarningLog`, which
removes Node's default `warning` listener and logs `(node) <name>: <message>` through the
same `processLogger(argv)`. In `defaultIO` a record waits for stdout
(`stderrAfterStdout`): it is held while stdout has a backlog and written, in order, once
it is gone, so with `2>&1 |` and a slow reader it never lands inside the data.
Conformance test P23 checks all of this, and its body is shared across the *-cli repos.
