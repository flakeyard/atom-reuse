---
id: ADR-0001
title: Check licensing with reuse
status: accepted
date: 2026-12-03
supersedes: []
superseded_by: []
related: []
affects: ["flake.nix", "flake.lock", "nix/**", "dev/**", "README.md"]
review_by:
---

## Context

atom-reuse is an atom of step 5 of [FY-0038][fy-0038] (step 8 of
[FY-0022][fy-0022]). It owns licensing compliance across a project, checked with
`reuse lint` ([FY-0017][fy-0017]). Until atom-reuse is released, flakeyard's
repositories run `reuse lint` locally before every pull request under the
bootstrap note of FY-0022.

Decisions of flakeyard require of it:

- [FY-0017][fy-0017]: inputs are exactly the upstream flakes whose modules the
  atom imports, each checked against the consumer's input of the same name
  before the import. Upstream options are set with `lib.mkOverride 900`, and
  tool packages come from the consumer's `pkgs`. The domain has one check,
  `checks.reuse`, built with `lib.<system>.run` of git-hooks.nix from only the
  domain's hooks and the project's global excludes. Tools that check the whole
  repository, such as `reuse`, set `always_run` and get the whole source.
  Developer tools are exposed in `devShells.flakeyard-reuse`. Tests live in
  `dev/` with their own lock and import the atom as consumers do.
- [FY-0037][fy-0037]: `reuse` is a tool of the kind "no configuration" &mdash;
  nothing to ship in `config/` and nothing to replace. `REUSE.toml`,
  `.reuse/dep5`, `.license` sidecar files and `LICENSES/` are project licensing
  data, not tool configuration files.
- [FY-0044][fy-0044]: atoms whose tools have no configuration files may omit
  `passthru.flakeyard.toolConfigs` or set it to `[ ]`. `REUSE.toml` and
  `LICENSES/` MUST NOT be treated as forbidden tool configurations when a
  project enables `workspace.forbidToolConfigs = true;`.
- [FY-0024][fy-0024] and [FY-0038][fy-0038]: releases start at `v0.1.0` with the
  moving tag `v0`, and the warning of the next major version lives in
  `nix/next-major.nix`.
- [FY-0039][fy-0039]: `nix/default.nix` defines the root of the repository and
  no other file reaches outside its own directory.
- [FY-0040][fy-0040]: the check of `follows` (`upstream`) and the warning of the
  next major version (`warning`) come from lib-atom, which the atom declares as
  an input and pins in its own `flake.lock`, and the helpers of the tests come
  from its `internal/testing`.

Inspecting git-hooks.nix at `26f3f17f` and `pkgs.reuse` in nixpkgs `nixos-26.11`
(`reuse` 6.2.0, Python 3.14) showed:

- git-hooks.nix defines the built-in hook `reuse` in `modules/hooks.nix` with
  `package = tools.reuse`, `entry` set to
  `"${hooks.reuse.package}/bin/reuse lint ${hooks.reuse.settings.flags}"`,
  `types = [ "file" ]`, `pass_filenames = false`, and `settings.flags`
  (default `""`), all given with `mkDefault`. It does **not** set
  `always_run = true`.
- Without `always_run = true`, pre-commit and prek skip the `reuse` hook when a
  commit contains only deleted files (which can leave an unused license in
  `LICENSES/`), only symlinks, or only files matched by
  `pre-commit.settings.excludes` (such as `LICENSES/*` or `CHANGELOG.md`
  excluded by `workspace.generated` of atom-workspace).
- `reuse` 6.2.0 checks against version 3.3 of the REUSE Specification: bad or
  deprecated SPDX license identifiers, license files in `LICENSES/` without a
  file extension, referenced licenses missing from `LICENSES/`, unused licenses
  in `LICENSES/`, read errors, and missing copyright or licensing metadata on
  every file in the project.
- `reuse lint` always scans the whole repository root (respecting VCS ignore
  rules when run inside a git repository, which `lib.<system>.run` of
  git-hooks.nix initializes in the sandbox) and takes no file list. Global
  `pre-commit.settings.excludes` therefore do not hide generated files from
  `reuse lint`, which matches REUSE Specification 3.3: generated files such as
  `CHANGELOG.md`, `flake.lock` and `.release-please-manifest.json` must still be
  covered by licensing metadata (typically via `REUSE.toml`).

## Decision

### Inputs

The public flake declares two inputs:

- `git-hooks` (`cachix/git-hooks.nix`), verified against the consumer's input of
  the same name before importing `git-hooks.flakeModule` through `upstream` of
  lib-atom ([FY-0017][fy-0017], [FY-0040][fy-0040]);
- `lib-atom`, pinned in the atom's own `flake.lock`, which consumers neither
  declare nor follow ([FY-0040][fy-0040]).

The atom has no formatter and does not declare or import `treefmt-nix`.

### Hook

`nix/hooks.nix` enables the built-in upstream hook `reuse` of git-hooks.nix with
`lib.mkOverride 900`:

- `enable = lib.mkOverride 900 true;`
- `package = lib.mkOverride 900 pkgs.reuse;` (the consumer's `pkgs`)
- `always_run = lib.mkOverride 900 true;`

The atom leaves upstream's `entry`
(`"${hooks.reuse.package}/bin/reuse lint ${hooks.reuse.settings.flags}"`),
`pass_filenames = false`, and `settings.flags` untouched so that a consumer can
pass flags (such as `--lines` or `--quiet`) through
`pre-commit.settings.hooks.reuse.settings.flags` or replace `entry` with a plain
definition without `lib.mkForce`.

Because `reuse` has no tool configuration file ([FY-0037][fy-0037]), the atom
ships no `config/` directory and performs no evaluation-time configuration file
discovery.

### Check and shell

`nix/checks.nix` defines `checks.reuse`, built with
`git-hooks.lib.${system}.run` from only the `reuse` hook (forwarding every
option the project's configuration sets on it, excluding the computed `raw`
attribute), the project's global `pre-commit.settings.excludes`, and the
project's `package` and `gitPackage`, over `src = self.outPath`. Because
`reuse lint` inspects the entire tracked tree (including `REUSE.toml`,
`LICENSES/` and every file), the check takes the whole project source and
rebuilds on any tracked change.

`nix/shell.nix` defines `devShells.flakeyard-reuse` with `pkgs.mkShellNoCC`
providing `config.pre-commit.settings.hooks.reuse.package` (so developers can
run `reuse lint`, `reuse annotate`, `reuse download` and `reuse spdx`), and sets
`passthru.flakeyard.toolConfigs = [ ]` ([FY-0044][fy-0044]).

### Next major version

While `nix/next-major.nix` exists, `checks.reuse` and
`devShells.flakeyard-reuse` warn at evaluation with `lib.warn` of the consumer's
nixpkgs through `warning` of lib-atom ([FY-0016][fy-0016], [FY-0038][fy-0038]).

### Tests

`dev/flake.nix` imports atom-reuse from the root `flake.nix` called with the dev
flake's `git-hooks` and the revision of `lib-atom` pinned in the root
`flake.lock`, alongside atom-workspace and the released atoms, with
`workspace.forbidToolConfigs = true;`. Its checks evaluate on `x86_64-linux` and
`aarch64-linux` and cover:

- a compliant fixture project using `REUSE.toml`, `LICENSES/`, inline SPDX
  headers and a `.license` sidecar;
- non-compliant fixture projects failing `checks.reuse` for a file missing
  copyright or license metadata, a license referenced but missing from
  `LICENSES/`, an unused license file in `LICENSES/`, and a bad SPDX identifier;
- `always_run = true` and `pass_filenames = false`, including a fixture whose
  files fall under `workspace.generated` (so pre-commit excludes do not skip
  `reuse` or hide unlicensed files);
- overriding `pre-commit.settings.hooks.reuse.settings.flags` in a consumer;
- `devShells.flakeyard-reuse.passthru.flakeyard.toolConfigs == [ ]` and
  `workspace.forbidToolConfigs = true` passing with `REUSE.toml` committed;
- `test-workspace`, `test-follows` and `test-next-major` from `internal/testing`
  of lib-atom.

## Constraints

- The public flake MUST declare only the inputs `git-hooks` and `lib-atom`
  ([FY-0040][fy-0040]) and MUST fail evaluation with the exact `follows` line
  when the consumer's `git-hooks` has another store path.
- The atom MUST enable the built-in `reuse` hook with `lib.mkOverride 900`, MUST
  set `package` to `pkgs.reuse` of the consumer, and MUST set `always_run` to
  `true` with `lib.mkOverride 900`.
- The atom MUST NOT override the upstream `entry` or `settings.flags` of the
  `reuse` hook, so consumers can configure flags through `settings.flags` with a
  plain definition.
- The atom MUST NOT ship a `config/` directory and MUST NOT include
  `REUSE.toml`, `.reuse/dep5` or `LICENSES/` in `passthru.flakeyard.toolConfigs`
  ([FY-0037][fy-0037], [FY-0044][fy-0044]).
- `checks.reuse` MUST be built with `lib.<system>.run` of git-hooks.nix over
  `self.outPath` from only the `reuse` hook and the project's global excludes.
- `devShells.flakeyard-reuse` MUST be built with `mkShellNoCC`, MUST provide the
  configured `reuse` package, and MUST set
  `passthru.flakeyard.toolConfigs = [ ]`.
- Everything listed in the "Public API" of the README is the public API
  ([FY-0017][fy-0017], [FY-0024][fy-0024]).

## Consequences

- (+) Licensing compliance runs identically in the git hook, `nix flake check`
  and CI across every flakeyard repository, retiring the manual `reuse lint`
  bootstrap step of [FY-0022][fy-0022].
- (+) Setting `always_run = true` catches unused or broken license files even
  when a commit only deletes files or edits paths excluded by
  `workspace.generated`.
- (+) Keeping upstream's `entry` lets consumers tune output (such as
  `settings.flags = "--lines"`) without replacing the whole command.
- (−) `checks.reuse` depends on `self.outPath`, so any tracked change rebuilds
  it.
- (−) `reuse lint` runs on every commit regardless of which files changed; for
  large repositories its runtime scales with the number of tracked files.
- (±) Projects remain responsible for authoring their own `REUSE.toml` and
  `LICENSES/` files.

## Alternatives considered

- **Define a custom `flakeyard-reuse` hook instead of using upstream `reuse`.**
  Unnecessary duplication: `git-hooks.nix` already ships a `reuse` hook whose
  `entry` runs `reuse lint` with `pass_filenames = false` and exposes
  `settings.flags`.
- **Keep upstream's `always_run = false` default.** Skips `reuse` when a commit
  only deletes files or edits files under `LICENSES/` (excluded by
  `workspace.generated`), violating [FY-0017][fy-0017] and letting broken
  license states slip through the git hook.
- **Run `reuse lint-file` on staged files only.** Misses unused licenses in
  `LICENSES/`, missing license files referenced by `REUSE.toml`, and
  project-wide metadata errors that only `reuse lint` checks.
- **Ship a default `REUSE.toml` in `config/`.** Violates [FY-0037][fy-0037]:
  copyright holders and license choices belong to each project, not to the atom.

[fy-0016]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0016-pin-form.md
[fy-0017]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0017-atom-contract.md
[fy-0022]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0022-bootstrap.md
[fy-0024]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0024-versioning-and-support.md
[fy-0037]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0037-atoms-ship-default-configs-that-projects-replace.md
[fy-0038]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0038-roll-out-the-atoms.md
[fy-0039]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0039-reach-repository-files-in-nix-from-one-root.md
[fy-0040]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0040-share-code-through-lib-repositories.md
[fy-0044]:
  https://github.com/flakeyard/decisions/blob/main/docs/adr/records/0044-forbid-tool-configs-in-atom-workspace.md
