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

# Rule: Set the Container UID in the Orchestrator, Not the Image

Do not create user accounts inside container images. Let the orchestrator (Quadlet `User=`/`Group=`, compose `user:`, Kubernetes `runAsUser`/`runAsGroup`) set the numeric non-root UID and GID the container runs as, and create the host account with that same explicit UID and GID. Send runtime writes to orchestrator-provided volumes or tmpfs.

A bare `docker run` or `podman run` has no orchestrator, so the image's `USER` decides who the container runs as, and an image without one runs as root. Keep a `USER` naming the numeric UID of an unprivileged account the base image already ships. Omit it only when every launcher of the image names a non-zero UID itself, as `--user`, `User=`, and `runAsUser` do; a `UserNS=` setting alone does not count.

Only a sandbox guest base, as the `container-images` skill defines it, and every image built `FROM` one keep `USER root`. In such a base, a root process holds credentials the sandboxed agent must not read, and the agent runs as an unprivileged account the base image already ships, so the image still creates no account.

When writing an image's `USER` or writable paths, a launcher's user, group, or volumes, or a container's host account, or when debugging a container permission error, load the `container-images` skill.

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
