This file is generated. To change it, edit the shared rules or this repository's `.agents/rules/`, then regenerate it.

# Rule: Read the Startup Files First

Read @README.md before taking any action.

# Rule: Execute Commands from Arrays, Not Strings

Keep each argument in a separate array element. Quotes stored inside a string don't group words when Bash expands it.

```bash
cmd=(formatter --write --)
"${cmd[@]}" "$file"
```

Pass values as arguments, never as part of the program given to `sh -c`, `bash -c`, `eval` or `ssh host`. Even a trusted filename can contain shell syntax.

```bash
# Log both formatter output and xargs diagnostics.
find . -type f -name '*.js' -print0 | xargs -0 -r "${cmd[@]}" >> format.log 2>&1

# To log only the formatter, redirect inside a fixed shell program.
find . -type f -name '*.js' -print0 | xargs -0 -r sh -c 'exec "$@" >> format.log 2>&1' _ "${cmd[@]}"
```

`-r` prevents GNU `xargs` from running the formatter when no files match. The `_` fills `$0` so `"$@"` starts with the executable.

SSH joins remote command arguments with spaces and the remote shell parses that text again. A local array alone cannot preserve argument boundaries there. Keep the remote command fixed. If it needs a variable argument, have a remote script read the value from stdin and pass it as a quoted argument. For a command that accepts stdin directly: `printf '%s' "$value" | ssh host consume-value`.

# Rule: Choose a Supported Container Platform

On an arm64 host, inspect each image from `code.j4k.dev` before pulling or running it. Run `docker manifest inspect -v` on the exact reference, including any pinned digest. Read each `Descriptor.platform` and resolve inspection errors before choosing a platform. Run the image natively if it supports `linux/arm64`. If the image supports `linux/amd64` but not `linux/arm64`, pass `--platform linux/amd64` to `docker run` or set `platform: linux/amd64` on the Compose service.

For a local build, check the base image manifests and the architecture of downloaded tools, binaries and libraries in every stage the build uses.

- For stages that inherit the output platform, prefer the host platform if all those stages support it. Otherwise use `--platform linux/amd64` only if all of them support amd64. If neither platform works, stop and identify the conflicting inputs.
- For stages pinned to another platform, including `FROM --platform=$BUILDPLATFORM`, check tools against the stage platform. Check binaries and libraries copied into the output image against the output platform.

If a Containerfile has arm64 branches, keep them even when the release publishes only amd64.

# Rule: Prefer Debian Slim Over Alpine Base Images

Use `-slim` Debian variants (e.g. `node:26-bookworm-slim`, `python:3.12-slim-bookworm`) as container base images — Alpine's musl libc breaks glibc prebuilt binaries and forces native-module rebuilds, and the base-image size savings become marginal once app dependencies land.

# Rule: Set the Container UID in the Orchestrator and Configure Runtime Writes

When configuring an image's user or writable paths, a container's host account or a launcher's user, group or volumes, or debugging container permission errors:

Call the Skill tool with `container-images`.
If that tool isn't available, read `container-images/SKILL.md` at the path in your harness's skill catalog or under its skills directory. Report a missing skill instead of guessing.

Never create accounts in images. Send runtime writes to orchestrator-provided volumes or tmpfs. For unavoidable writes to an image path, follow the skill’s requirements for a writable root filesystem and path ownership.

Only sandbox guest bases and their descendants keep `USER root`. The root process holds credentials the agent must not read. Run the agent under an existing unprivileged account.

Otherwise set a numeric non-root UID and GID in the orchestrator. With direct ID mapping, create the host account with matching IDs. With remapping, use the mapped host IDs for bind-mounted data. Keep a numeric non-root `USER` fallback unless every launcher sets a nonzero UID. User namespaces alone don't count. Follow the skill for accountless images.

# Rule: File Naming Matches Contents

Name the file for its primary export, operation or domain role. Split unrelated responsibilities. Avoid generic names like `utils`. Add a role suffix only when it distinguishes modules, such as a CLI and the operation it calls.

Follow toolchain requirements first, then language rules, then the repository's conventions for similar files. Use kebab-case for TypeScript and JavaScript unless the toolchain requires another name.

# Rule: Separate the Functional Core from the Imperative Shell

Keep business decisions in pure functions. If testing a decision requires a database or clock, extract a function that takes the relevant values as arguments. Keep I/O and changes to external state in the calling code (the imperative shell).

For example, the imperative shell fetches users, reads the clock and sends emails. Pure functions use the cutoff time to select expired accounts, exclude free trials and compose the messages.

# Rule: Parse, Don't Validate

Parse external input at the boundary. Return a domain type that preserves what the parser established rather than a boolean that leaves callers to check again.

For example, make `placeOrder` accept a `PositiveQuantity` instead of an unchecked number.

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

When deciding what to test, writing or reviewing tests, or fixing a bug even without test changes:
Call the Skill tool with `test-guidelines`.
If that tool isn't available, load the skill directly.

# Rule: Use `repoq` for Queries and PR Creation, Git and Forge CLIs for Other Changes

Use `repoq` for repository queries instead of parsing Git or forge CLI output. Prefer `--json` where supported. Check `repoq <command> --help` for the command's inputs and limitations.

Open pull requests with `repoq pr create`. Supply the body with `--body-file <path>` or use `--body-file -` for stdin. Whenever a heredoc supplies the body, even through a file, quote the delimiter (`<<'EOF'`) to prevent shell expansion.

Use Git for commits, pushes and local merges. For other forge changes, including merging pull requests and editing issues or releases, use `gh` for GitHub or `fgj` for Forgejo. With `fgj pr merge`, pass `--merge-method squash` unless the repository requires another method. Omitting the flag requests a merge commit.

If `repoq` is missing, report that instead of installing it or using `npx`.

# Rule: Upgrade Dependencies with `cargo update`

Run `cargo update` from inside the Cargo project you intend to upgrade. It updates the whole workspace's `Cargo.lock` within the existing SemVer ranges, even from a member directory. Use `cargo update -p <package>` for a specific dependency. Edit `Cargo.toml` only to change the range itself, such as bumping `serde = "1.0"` to `serde = "2.0"`.

With Cargo's default caret requirements, `"0.12"` allows `0.12.x` but not `0.13.0`, and `"0.0.3"` excludes even `0.0.4`.

# Rule: Make Rust Failures Visible

Everywhere, including tests:

- First try to fix the lint in code. Give every remaining `#[allow]` and `#[expect]` a `reason`.
- Match repository enums without a catch-all so new variants break the build. Include a catch-all where Rust requires one for another crate’s `#[non_exhaustive]` enum, even within this repository.
- Return an error enum when callers distinguish failures. For report-only errors use `anyhow` with `.context("...")` naming the file, URL or command. Put that context in a standard library error instead if the repository forbids third-party crates or the crate belongs to the root Cargo workspace and the root contains `scripts/build-native-executables.ts`.

Outside tests:

- Never use `.unwrap()`, even on locks or literals. Handle the failure, propagate it with `?` or use `.expect("...")` explaining why failure is impossible.
- Never panic in `Drop` or signal-handling tasks or threads. Recover a poisoned lock with `PoisonError::into_inner` only if the protected data remains valid or you rebuild it before use. Otherwise stop that operation without using the data and report the failure. In `Drop`, use the stderr helper below and continue independent cleanup. In a signal task or thread, report the failure to the code responsible for shutting down the program.
- Never use `[]` for string slices or map lookups. For arrays, slices and vectors, use it only when Clippy proves the bounds. A preceding bounds check doesn’t qualify. Otherwise iterate, use `.get()`, `split_once` or a slice pattern and handle missing values. Code computing many array or slice positions itself, such as a pixel loop, may opt out with `#[allow(clippy::indexing_slicing, reason = "...")]` on the smallest function or module that needs it. State what keeps the indexes in bounds.
- Return, handle or log every `Err`. Don’t hide failures with `drop`, unused bindings or empty arms. Skip errors with `if let Ok(...)` or convert them to absence or defaults only if every possible error means missing or invalid input, even when Clippy suggests it. For I/O, locks, databases, processes, tasks and signals, treat only the expected error kind, such as `NotFound`, as absence.
- Prefer infallible operations like `watch::Sender::send_replace` to discarding errors. Use guards that hide cleanup errors only if leftovers are harmless and nothing depends on cleanup finishing. As a last resort annotate one `let _ =` statement with `#[expect(clippy::let_underscore_must_use, reason = "...")]` explaining why no response is needed.
- Use one non-panicking stderr helper per program for diagnostics that must not interrupt the caller, including in services, spawned threads or tasks, `Drop`, failed confirmations and code holding locks. Ignore failed writes there with the single-statement exception above. Use `eprintln!` only on a command’s main thread where a panic on write failure is safe.

Outside tests, before adding, changing or reviewing stdout results or confirmations (except in build scripts), service supervision, connection errors or signal handling:

Call the Skill tool with `rust-tools`.

Without a Skill tool, read `rust-tools/SKILL.md` from the harness’s skill catalog or directory. Report a missing skill rather than guessing. Read the applicable Rust failure handling references. A failed confirmation must not invite repeating an irreversible change. A service must detect an unexpected task exit before shutdown.

# Rule: Isolate Unsafe Rust

Before writing `unsafe`, look for a safe standard library or crate API. If none fits, isolate the unsafe code in a small module and allow it there with `#![allow(unsafe_code, reason = "...")]`. The managed Clippy checks, where a repository has them, reject unsafe code that no `allow` covers. If `Cargo.toml` sets `unsafe_code = "forbid"`, no `allow` can override it. Ask the user before lowering that level. Follow a repository decision that limits unsafe code further.
