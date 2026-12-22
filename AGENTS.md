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

# Rule: Run amd64-Only Images Under Emulation on arm64 Hosts

On an arm64 machine, inspect each image from `code.j4k.dev` before pulling or running it. Run `docker manifest inspect -v` on the exact reference, including any pinned digest. Read each `Descriptor.platform` and resolve inspection errors before choosing a platform.

If the image supports `linux/arm64`, run it natively. If it supports `linux/amd64` but not `linux/arm64`, pass `--platform linux/amd64` to `docker run` or set `platform: linux/amd64` on the Compose service.

Build Containerfiles natively on local machines; an arm64 build is allowed. When a stage builds `FROM` any image whose manifest lacks `linux/arm64`, build with `--platform linux/amd64` instead. Retain the Containerfile's `arm64` branches: native arm64 builds exercise them even when the package does not publish arm64.

## Publishing both platforms

For OCI publishing managed by `j4k-align`, the default is `linux/amd64` only. Keep `linux/amd64` in the list so existing x86-64 consumers can still run the image natively. To add arm64 support, set the relevant platform list to `["linux/amd64", "linux/arm64"]`:

- Standalone Rust service without a root `package.json`: on Forgejo, first configure the root `Containerfile` to cross-compile the arm64 binary for `aarch64-unknown-linux-gnu` in a `FROM --platform=$BUILDPLATFORM` stage. Set `oci-platforms` under `[package.metadata.j4k]` in the root `Cargo.toml`.
- Single-package Node repository: set `j4k.alignOciPlatforms` in the root `package.json`.
- pnpm workspace: set `j4k.alignOciPlatforms` in the member’s `package.json`.

For a standalone Rust service or a single-package Node repository, run `j4k-align --fix` and check the platforms in the regenerated publish workflow. Resolve any remaining audit failures before release; the command does not write the Rust cross-compilation stage. Workspace releases read the member’s settings at release time, so no regeneration is needed. After the next image release, inspect the published manifest as above and confirm both platforms.

# Rule: Set the Container UID in the Orchestrator, Not the Image

Do not create user accounts inside container images. Let the orchestrator (Quadlet `User=`/`Group=`, compose `user:`, Kubernetes `runAsUser`/`runAsGroup`) set the numeric non-root UID and GID the container runs as, and create the host account with that same explicit UID and GID. Send runtime writes to orchestrator-provided volumes or tmpfs.

A bare `docker run` or `podman run` has no orchestrator, so the image's `USER` decides who the container runs as, and an image without one runs as root. Keep a `USER` naming the numeric UID of an unprivileged account the base image already ships. Omit it only when every launcher of the image names a non-zero UID itself, as `--user`, `User=`, and `runAsUser` do; a `UserNS=` setting alone does not count.

Only a sandbox guest base, as the `container-images` skill defines it, and every image built `FROM` one keep `USER root`. In such a base, a root process holds credentials the sandboxed agent must not read, and the agent runs as an unprivileged account the base image already ships, so the image still creates no account.

When writing an image's `USER` or writable paths, a launcher's user, group, or volumes, or a container's host account, or when debugging a container permission error, load the `container-images` skill.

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

# Rule: Keep Routine Runs Off External Hosts

With warm caches, routine runs must survive an hour without third-party hosts.

When changing, debugging or reviewing how builds, CI, hooks, releases or scheduled jobs get their inputs:

- Call the Skill tool with `routine-run-dependencies`.
- If the repository is on `code.j4k.dev`, also call the Skill tool with `forgejo` for mirror and registry rules.

Without a Skill tool, read those skills directly.

# Rule: No Changelogs in Your Own Code

Create no changelog or release-notes files (`CHANGELOG.md`, `RELEASE_NOTES.md`, `.changeset/`, `changelog.d/`) and write no changelog entries: the commit message and pull request description carry the history of a change.

When you find an existing one in the repository's own code, move any standing facts it still carries into the package's current documentation in present tense, then delete it. Standing facts are things like upgrade order or rollback limits for versions still in use.

Forks of upstream projects and vendored third-party code keep upstream's convention.

# Rule: Apply the Test Guidelines

When deciding what to test, writing or reviewing tests, or fixing a bug (even without test changes):

Call the Skill tool with `test-guidelines`.

In agents without that tool, load the skill directly.

# Rule: Use `repoq` for Repository Queries

Use `repoq` for reading repository state instead of piping `git` or the forge CLI through `awk`/`jq`/`grep`. Each command handles edge cases (detached HEAD, unborn branches, missing auth) and, under `--json`, returns validated JSON. Open pull requests with `repoq pr create`, which uses the detected forge and takes the body from a file or stdin rather than an argument the shell would expand. When the body comes from a heredoc, quote the delimiter (`<<'EOF'`), because the shell expands an unquoted heredoc before `repoq` reads it. Use raw `git` for commit/push/merge, and the repo's forge CLI for the other forge-side mutations (issues, releases, PR edits) — `gh` for GitHub or `fgj` for Forgejo, per the detected provider.

Run the installed `repoq` command directly, and use `repoq --help` or `repoq <command> --help` when unsure of the subcommands. If `repoq` is not found, report that it is missing; do not fall back to `npx` or install it.

# Rule: Upgrade Dependencies with `cargo update`

Run `cargo update` from inside the Cargo project you intend to upgrade. It updates the whole workspace's `Cargo.lock` within the existing SemVer ranges, even from a member directory. Use `cargo update -p <package>` for a specific dependency. Edit `Cargo.toml` only to change the range itself, such as bumping `serde = "1.0"` to `serde = "2.0"`.

For `0.x` versions, Cargo treats minor bumps as breaking — `"0.12"` reaches `0.12.x`, never `0.13.0`.
