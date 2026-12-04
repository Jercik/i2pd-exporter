# Rule: Read the Startup Files First

Read @README.md before taking any action.

# Rule: Execute Commands from Arrays, Not Strings

## Store commands in arrays, not strings

When Bash expands a string variable, quotes inside become literal characters and whitespace triggers word splitting:

```bash
# BAD
CMD="echo \"hello world\""
$CMD  # outputs: "hello world" (with literal quotes)

# GOOD: array preserves argument boundaries
CMD=(echo "hello world")
"${CMD[@]}"  # outputs: hello world
```

## Never interpolate variables into shell strings

Variables interpolated into shell strings — `sh -c`, `bash -c`, `eval`, `ssh host` — are reparsed by the shell. Characters like `$(...)`, backticks, or `;` in the value execute as code — an injection vector:

```bash
# BAD: if VAR contains $(malicious), it executes
sh -c "$VAR --write"

# GOOD: direct execution, no shell interpretation
"${CMD[@]}" --write

# GOOD: with xargs, execute the array directly
find . -name '*.js' -print0 | xargs -0 "${CMD[@]}" --write --
```

When you need shell features (pipes, redirects), use the `exec "$@"` pattern to pass arguments as positional parameters instead of interpolating them:

```bash
# GOOD: arguments passed as $@, not interpolated into the string; the redirect is why sh -c is needed
find . -name '*.js' -print0 | xargs -0 sh -c 'exec "$@" >> format.log 2>&1' _ "${CMD[@]}" --write --
```

The `_` occupies `$0` (the script name), leaving `$@` for the command and arguments.

# Rule: Prefer Debian Slim Over Alpine Base Images

Use `-slim` Debian variants (e.g. `node:26-bookworm-slim`, `python:3.12-slim-bookworm`) as container base images — Alpine's musl libc breaks glibc prebuilt binaries and forces native-module rebuilds, and the base-image size savings become marginal once app dependencies land.

# Rule: Pass `--platform linux/amd64` for amd64-only `code.j4k.dev/j4k/*` Images on an arm64 Host

A `code.j4k.dev/j4k/*` image carries only the platforms its release built. On an arm64 machine, run `docker manifest inspect -v` on the full reference you use (`code.j4k.dev/j4k/<image>:<tag>`, with any `@<digest>` it pins) before pulling or running it, read the platforms from each `Descriptor.platform`, and resolve an inspect error before choosing a platform. When `linux/arm64` is absent, pass `--platform linux/amd64` (`docker run --platform linux/amd64 …`, or `platform: linux/amd64` on the compose service) so the image runs under emulation instead of failing with a missing-manifest error. When `linux/arm64` is present, omit the flag.

To also publish `linux/arm64`, set the package's `j4k.alignOciPlatforms` to `["linux/amd64", "linux/arm64"]` and run `j4k-align --fix`. Keep `linux/amd64` in the list: deployment hosts are x86_64. Without `linux/arm64` there, a regenerated publish workflow builds `linux/amd64` alone.

Build Containerfiles natively on local machines; an arm64 build is allowed. When a stage builds `FROM` any image whose manifest lacks `linux/arm64`, build with `--platform linux/amd64` instead. Retain the Containerfile's `arm64` branches: native arm64 builds exercise them even when the package does not publish arm64.

# Rule: Set the Container UID in the Orchestrator, Not the Image

Do not create user accounts inside container images. Let the orchestrator (Quadlet `User=`/`Group=`, compose `user:`, Kubernetes `runAsUser`/`runAsGroup`) set the numeric non-root UID and GID the container runs as, and create the host account with that same explicit UID and GID. Send runtime writes to orchestrator-provided volumes or tmpfs.

A bare `docker run` or `podman run` has no orchestrator, so the image's `USER` decides who the container runs as, and an image without one runs as root. Keep a `USER` naming the numeric UID of an unprivileged account the base image already ships. Omit it only when every launcher of the image names a non-zero UID itself, as `--user`, `User=`, and `runAsUser` do; a `UserNS=` setting alone does not count.

Only a sandbox guest base, as the `container-images` skill defines it, and every image built `FROM` one keep `USER root`. In such a base, a root process holds credentials the sandboxed agent must not read, and the agent runs as an unprivileged account the base image already ships, so the image still creates no account.

When writing an image's `USER` or writable paths, a launcher's user, group, or volumes, or a container's host account, or when debugging a container permission error, load the `container-images` skill.

# Rule: Avoid Leaky Abstractions

Design interfaces around what callers need, not how the system works internally. An abstraction is leaky when using it correctly requires knowledge of underlying storage, infrastructure, or error behavior — a connection string in a method signature, a transaction handle in a return type, an error that only makes sense one layer down, or two similar-looking methods where one reads memory and the other crosses the network. Keep signatures consistent, return domain types instead of backend artifacts, and inject infrastructure dependencies through constructors rather than method parameters.

```ts
// Leaky: exposes database concerns, inconsistent signatures
interface ReservationRepository {
  create(restaurantId: number, reservation: Reservation): number; // returns DB ID
  findById(id: string): Reservation | null; // why no restaurantId?
  update(reservation: Reservation): void;
  connect(connectionString: string): void;
}
```

```ts
// Better: consistent interface, infrastructure hidden, injected via constructor
interface ReservationRepository {
  create(restaurantId: number, draft: NewReservation): Promise<Reservation>;
  findById(restaurantId: number, id: string): Promise<Reservation | null>;
  update(restaurantId: number, reservation: Reservation): Promise<void>;
}
```

# Rule: Build for Requirements That Exist Today

Implement what the current requirement needs, nothing more. Speculative surface must be maintained, tested, and reasoned about until someone deletes it — and because the code that carries it references it, no unused-code tool will ever flag it; only authoring discipline stops it.

- No defensive handling for states the types already exclude: the null-check on a non-nullable value, the `catch` around code that cannot throw. Exhaustiveness guards (`assertNever`, `satisfies never`) are the opposite shape — they make an impossible state fail loudly instead of flowing on — and they stay.
- No parameter or option no caller passes — including one a default keeps compiling, like a `{ retries = 3 }` read in the body that every call site leaves at 3. A published CLI or library's callers are external: its documented public interface is a current requirement, never speculative surface.
- No abstraction justified only by a hypothetical second use: an interface with one implementation that hides nothing, a registry with one entry, indirection added "for flexibility". Extracting a single-use pure function into the functional core is not this — the extraction pays now, in testability, and the functional-core and file-naming rules ask for it.
- No generality justified only by a future requirement — when the requirement arrives, designing for the real case beats having guessed. The one inversion is a format that locks at its first real reader (a wire format, a stored blob, a published API shape): a locked, versionless format is the one guess that cannot be cheaply corrected, so design its evolution path — a `version` field — up front.

# Rule: Comments and Documentation Record Why and What Must Stay True

Default to writing no comments. Add one only for what the code cannot show: why a decision was made, which alternatives were rejected, what external factor forced a workaround, or a commitment the code does not make obvious. Such a comment is the context that stops the next person from "cleaning up" something load-bearing. A comment may also state a fact about a value that its declaration does not show: a unit, a value range, or the encoding or layout of untyped data. A reason says what would break or come out wrong if the code were written the obvious way; a benefit alone is not one. Never describe what the code does today; the code shows that. For code nothing outside the repository imports, never describe what a function returns, throws, rejects, or mutates, even when the sentence reads like a contract; put what a caller must not miss in a name or a type. Never restate in a comment a commitment an accepted ADR records; the ADR is its home.

A commitment is behavior future changes must keep true unless someone deliberately changes the requirement. Its owner is the user or a maintainer the repository names for the code that implements it, such as in CODEOWNERS; reach a maintainer only through the user. It needs evidence that its owner decided it must stay true:

- a requirement they stated elsewhere, such as in an issue or to you;
- the decision an ADR records;
- a promise made by the documentation of an interface published to consumers outside the repository, such as a package's README or docstrings, a service's API reference, or a command's usage text;
- an external constraint.

An ADR and a published interface's documentation are evidence for what they themselves state; any other passage, including documentation of an interface used only inside the repository, needs evidence from outside itself. A test, docstring, or comment that only pins or repeats current behavior is not evidence, and neither is a snapshot reworded as "must" with a plausible reason. Never promote a description to a commitment yourself. Without that evidence, delete the description, but ask its owner before deleting existing text that words it as a requirement, such as with "must" or "never".

Documentation follows the same test. When your change makes a documentation passage false, delete the snapshots in it rather than correcting them. Before writing, keeping, or correcting project documentation, load the `project-docs` skill and apply its existence test, which also decides which pointers stay; for agent instruction files, apply `writing-for-agents`. If a skill you need is unavailable, say so and leave pointers unchanged.

Apply this to what you write and to text your change touches; report other failing text instead of deleting it. Never reference the current task, fix, or callers ("used by X", "added for the Y flow", "handles the case from issue #123"): those references belong in the PR description and rot as the codebase evolves. When a caller's need is a commitment's reason, state the need instead.

Keep the comments you write — docstrings included — as short as the reason they record allows, usually one line; an example snippet already living in a docstring is documentation to keep type-checking, not a comment to trim.

```ts
// BAD: a snapshot the next refactor may change
// Loads the config, then validates it with the schema in config-schema.ts
const config = loadConfig();

// BAD: references caller context that will rot
// Used by the checkout flow after the Stripe webhook fires
function markOrderPaid(orderId: string): void {
  /* ... */
}

// GOOD: a commitment and the external constraint behind it
// Must stay synchronous: pending writes must land at process exit, and Node abandons all async work once "exit" fires.
function flushPendingWrites(): void {
  /* ... */
}
```

# Rule: Prefer Deep Modules

A module earns its place by what it hides behind an interface smaller than the implementation it covers: a decision, a side effect, a detail callers no longer carry. Judge every extraction and every layer by that ratio of interface to implementation. The deletion test settles close calls: if removing the module would scatter the same knowledge across its callers, it is earning its keep; if the complexity would simply vanish, it is a pass-through.

- Don't split a function or file just because it is long; split only for what the split hides or separates — a decision the caller need not know, a side effect kept out of the functional core.
- If understanding a caller requires repeatedly reading a callee's body, that boundary hides nothing: inline it or redesign the interface.
- A wrapper that only forwards calls adds surface without hiding anything; use the wrapped thing directly. An interface that hides infrastructure behind domain-shaped methods is the opposite case — that is depth.
- In production code, one general operation serving all current callers beats several near-duplicate special-case ones.

When a change adds or reshapes an interface — a new type, module, service, option, or error path — or splits, merges, wraps, or layers code, load the `module-design-tradeoffs` skill before settling the design.

# Rule: Design Contracts Twice

The shape that ships first is usually just the first one that worked, and some shapes are expensive to revisit once anything depends on them: a CLI surface, a stored or wire format, JSON output that automation parses, a package's public API. Before committing to such a contract, sketch a second, meaningfully different shape and compare the two on what each asks of callers: what they must know to use it correctly, and what they can get wrong silently. Prefer the shape that keeps required knowledge small while misuse stays loud — still failing a compile, a parse, or a run. Record the winner and the loser in a sentence or two where rejected alternatives already belong — the pull request description, or a one-line comment when the code alone would not explain the choice.

Skip the sketch when the shape is dictated rather than chosen — a schema mirroring a format some other producer defines, or a surface an existing convention already fixes.

# Rule: File Naming Matches Contents

Name files for what the module does: verb-noun or domain-role names, matching the primary export — `calculateUsageRate` goes in `calculate-usage-rate.ts`. Use kebab-case in TypeScript and JavaScript; in other languages, match the repository's existing files of the same kind. Wherever a toolchain reads meaning into a name, its convention wins: Go's `_test.go` and `_linux.go` suffixes, pytest's default `test_*.py` pattern, and Rust and Python modules imported by name, which must be identifiers.

## Checklist

- One responsibility per file; if the name needs two verbs, split it.
- Align with functional core/imperative shell conventions:
  - Functional core: `calculate-…`, `validate-…`, `parse-…`, `format-…`, `aggregate-…`
  - Imperative shell: `…-route.ts`, `…-handler.ts`, `…-job.ts`, `…-cli.ts`, `…-script.ts`
- Prefer specific domain nouns; avoid generic bucket file names like `utils`, `helpers`, `core`, `data`, `math`.
- Use role suffixes (`-service`, `-repository`) only when they clarify architecture.

Example: A file named `usage.core.ts` containing both fetching and aggregation logic should be split into `fetch-service-usage.ts` and `aggregate-usage.ts`.

# Rule: Separate the Functional Core from the Imperative Shell

Separate business logic from side effects by organizing code into a functional core and an imperative shell. The functional core contains pure functions that operate only on provided data, free of I/O, database calls, or state mutations. The imperative shell handles all side effects and orchestrates the core.

The payoff: the shell can change — a different database, queue, or framework — without touching business rules, and core functions work in any context. When unsure where a function belongs, ask what its test would need: a mock, a database, or a clock means shell; plain values mean core.

**Functional core:** filtering, mapping, calculations, validation, parsing, formatting, business rule evaluation.

**Imperative shell:** HTTP handlers, database queries, file I/O, API calls, message queue operations, CLI entry points.

```ts
// BAD: Logic and side effects mixed
function sendUserExpiryEmail(): void {
  for (const user of db.getUsers()) {
    if (user.subscriptionEndDate > new Date()) continue;
    if (user.isFreeTrial) continue;
    email.send(user.email, `Your account has expired, ${user.name}.`);
  }
}

// GOOD: Functional core (pure, testable)
function getExpiredUsers(users: User[], cutoff: Date): User[] {
  return users.filter((user) => user.subscriptionEndDate <= cutoff && !user.isFreeTrial);
}

function generateExpiryEmails(users: User[]): Array<[string, string]> {
  return users.map((user) => [user.email, `Your account has expired, ${user.name}.`]);
}

// Imperative shell (orchestrates side effects)
email.bulkSend(generateExpiryEmails(getExpiredUsers(db.getUsers(), new Date())));
```

The split pays off in tests: core tests are fast, deterministic, and need no mocks, and the shell becomes thin orchestration where bugs are easy to spot through review. Which tests to write, for the core and the shell alike, is governed by the Test What Matters rule.

# Rule: No Logic in Tests

Write test assertions as concrete input/output examples, not computed values — unlike production code that handles varied inputs, tests verify specific cases. Avoid operators, string concatenation, loops, and conditionals in test bodies — these obscure bugs. Two shapes are not this logic: a table of literal cases the framework reports one by one — `it.each`, pytest's `parametrize`, a loop over Go's `t.Run` or Python's `self.subTest` — and a comparison that is itself the assertion, such as pytest's `assert slug == "a-b"` or a Go `if` whose body only fails the test (`if got != want { t.Errorf(…) }`, `if err != nil { t.Fatal(err) }`).

```ts
const baseUrl = "http://example.com/";

// BAD: computed expectation hides bugs when test and production share the same error
expect(getPhotosUrl()).toBe(baseUrl + "/photos"); // passes despite double-slash bug

// GOOD: literal expected value catches the bug immediately
expect(getPhotosUrl()).toBe("http://example.com/photos"); // fails, reveals the issue
```

Use test utilities for setup and data preparation — fixtures, builders, factories, mock configuration — but never for computing expected values.

# Rule: Parse, Don't Validate

When checking input data, return a refined type that preserves the knowledge gained — don't just validate and discard. Validation functions that return `void` or a bare `boolean` force callers to re-check conditions or handle "impossible" cases the compiler could rule out — and a check whose result nothing consumes is easy to forget entirely.

Parse external input — JSON, environment variables, API responses — into domain types at the system boundary. In TypeScript, use Zod: every schema is a parser from `unknown` input to a typed output.

```ts
import * as z from "zod";

// Schema defines both validation rules AND the resulting type
const User = z.object({
  id: z.string(),
  email: z.email(),
  roles: z.array(z.string()).min(1),
});

type User = z.infer<typeof User>;

// Parse at the boundary — downstream code receives typed data
function handleRequest(body: unknown): User {
  return User.parse(body);
}
```

- **Strengthen argument types.** Instead of accepting `T | undefined`, require callers to provide already-parsed data.
- **Let schemas encode constraints.** If a function needs a non-empty array, positive number, or valid email, define a schema that guarantees it.

# Rule: Test What Matters

Write tests where failure is expensive and the test can stay stable: business rules, data transformations, the functional core's public contracts, and a regression test for every bug you fix, shell code included, unless the compiler would reject the bug if it came back. Beyond those regression tests, leave the imperative shell defined in “Separate the Functional Core from the Imperative Shell” untested unless tests are requested; when they are, prefer a thin set of end-to-end flows over unit tests with mocks. Write fewer for pass-through forwarding, private helpers already covered through a public caller, call-count and call-order choreography, wholesale snapshots, and any test whose assertions mirror the implementation instead of the promised behavior.

```ts
// BAD: asserts internal choreography, not the promised behavior
it("saves the order via the repository", async () => {
  const repo = { save: vi.fn() };
  await createOrder({ repo }, { sku: "A1", qty: 2 });
  expect(repo.save).toHaveBeenCalledTimes(1);
});

// GOOD: asserts the business rule — what the caller was promised
it("applies the bulk discount at qty 10", () => {
  expect(totalFor([{ sku: "A1", qty: 10 }])).toBe(85);
});
```

A good test survives a behavior-preserving refactor; one that must change with it is pinned to the wrong thing.

# Rule: Keep Routine Runs Off External Hosts

Assume any external host can be down for an hour: Docker Hub, ghcr, npmjs.org, PyPI, crates.io, Go and Rust toolchain servers, Debian and Alpine mirrors, GitHub release assets, `curl | sh` installers. A routine run must not need one when its caches are warm: a pull request check, anything a push to a branch starts (including a release that publishes on every merge), a commit hook, a scheduled job, or anything else that runs many times a day. A build someone starts by hand, such as a pushed release tag or a dispatched run, may fetch from them where waiting out an hour-long outage is acceptable, unless it runs many times a day. A run whose job is to update third-party dependencies, refreshing the images and packages we depend on in our mirrors and caches, may also fetch from them, even when a schedule or a push starts it.

In a routine run, get each external input from infrastructure we run; where none serves it, restore it from a cache keyed only on that input's pin, so it is fetched only when the pin changes or the cache is cold.

- In a Containerfile, put each external fetch in a stage whose cache key changes only when its pin does: the base, the lockfile or URL-plus-sha256, and the fetch itself. Keep source copies, and any `ARG` whose value differs between builds such as `VERSION` (`latest` in the PR gate, `x.y.z` in a release), below it; buildah keys every later `RUN` in the stage on them.
- Pin each downloaded binary by version and sha256. Never pipe a moving installer into `sh`.
- Resolve packages from a committed lockfile and restore the package store from a cache keyed on that lockfile; save it often enough that it does not expire between runs.

In repositories on code.j4k.dev, the infrastructure we run is the forge's action mirror, its OCI mirror, its generic package registry, the `@j4k` and `@j4k-oss` npm registries, and the pre-baked job images:

- Write a third-party action as `uses: owner/repo@ref`; a full URL bypasses the action mirror. Add a missing one to `forgejo_action_mirrors` in the j4k/cluster repository. Write an action hosted on code.j4k.dev with its full `https://code.j4k.dev/...` URL: the bare form resolves only through the mirror, which serves third-party actions alone.
- Serve pinned binaries from the generic registry (j4k/cluster `scripts/mirror-files-to-forge.ts`) or a job image.
- Pin each `FROM` by digest. `j4k-align --fix` writes Node bases; add any other base's digest to `forgejo_oci_mirror_docker_hub_images` in the j4k/cluster repository before pinning it. Change a pinned digest only in a dependency-update run someone starts by hand.

Prove a routine run needs nothing external by running it once on a warm cache with the host or network blocked, for example `buildah build --layers --network none` or `UV_OFFLINE=1`. A log that names no host is not proof.

# Rule: No Changelogs in Your Own Code

Create no changelog or release-notes files (`CHANGELOG.md`, `RELEASE_NOTES.md`, `.changeset/`, `changelog.d/`) and write no changelog entries: the commit message and pull request description carry the history of a change.

When you find an existing one in the repository's own code, move any standing facts it still carries into the package's current documentation in present tense, then delete it. Standing facts are things like upgrade order or rollback limits for versions still in use.

Forks of upstream projects and vendored third-party code keep upstream's convention.

# Rule: Use `repoq` for Repository Queries

Use `repoq` for reading repository state instead of piping `git` or the forge CLI through `awk`/`jq`/`grep`. Each command handles edge cases (detached HEAD, unborn branches, missing auth) and, under `--json`, returns validated JSON. It also carries one write verb: `pr create` opens a pull request on the detected forge, taking the body from a file or stdin rather than an argument the shell would expand. Use raw `git` for commit/push/merge, and the repo's forge CLI for the other forge-side mutations (issues, releases, PR edits) — `gh` for GitHub or `fgj` for Forgejo, per the detected provider.

Run it as `npx --yes --@j4k-oss:registry=https://code.j4k.dev/api/packages/j4k-oss/npm/ --package=@j4k-oss/repoq@latest -- repoq <command>`, and add `--help` if unsure of the available subcommands. It publishes only to the Forge registry as `@j4k-oss/repoq`; the unscoped `repoq` on npmjs is deprecated and frozen at an old release. Keep the `--@j4k-oss:registry` flag: without it, `npx` looks on npmjs, finds nothing, and fails with a 404. The `@latest` tag prevents `npx` from reusing a stale cached release.

# Rule: Upgrade Dependencies with `cargo update`

Run `cargo update` from inside the Cargo project you intend to upgrade. It updates the whole workspace’s `Cargo.lock` within the existing SemVer ranges, even from a member directory. Use `cargo update -p <package>` for a specific dependency. Edit `Cargo.toml` only to change the range itself, such as bumping `serde = "1.0"` to `serde = "2.0"`.

For `0.x` versions, Cargo treats minor bumps as breaking — `"0.12"` reaches `0.12.x`, never `0.13.0`.
