# LNS, the LEZ Program Registry, and the LEZ Bridge: a Logos module catalog

A module catalog for Logos Basecamp, forked from
[`logos-co/logos-modules-release-base`](https://github.com/logos-co/logos-modules-release-base)
and released with
[`logos-co/logos-modules-release-action`](https://github.com/logos-co/logos-modules-release-action).

**For the LEZ 0.4 testnet.** These builds talk to LEZ 0.4. Until the public 0.4 testnet
launches, install Names for today's testnet from
`https://logos-names.wrapit.workers.dev/basecamp/logos-repo.json` instead
([how](https://github.com/jefdiesel/logos-names#readme)).

## Add it to Basecamp

**Settings** → **Package Repositories** → **Add a repository**, then paste:

```
https://raw.githubusercontent.com/jefdiesel/logos-modules/main/logos-repo.json
```

Then install from **Applications**.

## What's in it

| Package | Type | What it is | Source |
|---|---|---|---|
| `names` | core | LNS names: resolve, register and change names; posts, messages and payments as a name; the Names Wallet's accounts, tokens, fees and its Wallet Provider SDK for other apps | [logos-names `basecamp-module/`](https://github.com/jefdiesel/logos-names/tree/lez-0.4/basecamp-module) |
| `names_ui` | ui_qml | The Names app: your names, posts, messages, Pay, Tokens, Accounts, and the approval sheet other apps' requests open in | [logos-names `basecamp/`](https://github.com/jefdiesel/logos-names/tree/lez-0.4/basecamp) |
| `testimonial_ui` | ui_qml | A mini-app on the Wallet Provider SDK: post a testimonial on chain, approved in Names | [logos-names `apps/testimonial/`](https://github.com/jefdiesel/logos-names/tree/lez-0.4/apps/testimonial) |
| `faucet_ui` | ui_qml | A mini-app on the Wallet Provider SDK: pick an account and ask a faucet for testnet tokens | [logos-names `apps/faucet/`](https://github.com/jefdiesel/logos-names/tree/lez-0.4/apps/faucet) |
| `program_registry` | core | The LEZ Program Registry: names, IDLs and source-verification status of deployed programs, for any app | [lez-program-registry `module/`](https://github.com/jefdiesel/lez-program-registry/tree/main/module) |
| `lez_bridge` | core | The private Ethereum ↔ LEZ bridge (RFP-022): registry reads, deposit planning, claim checks, relayed claims, send-backs, recovery and admin, for Basecamp and the Names Wallet | [names-evm-bridge `modules/lez_bridge/`](https://github.com/jefdiesel/names-evm-bridge/tree/main/modules/lez_bridge) |
| `lez_bridge_ui` | ui_qml | The LEZ Bridge mini-app: registry view, deposit planning, claims, redemptions, recovery, privacy indicator and admin screens | [names-evm-bridge `modules/lez_bridge_ui/`](https://github.com/jefdiesel/names-evm-bridge/tree/main/modules/lez_bridge_ui) |
| `lez_light_client` | core | The Ethereum light client on LEZ (RFP-021): an instance's checkpoint and chain, its verified Ethereum head, whether an execution block is recorded, attestations, and the follower job that keeps the instance following Ethereum; it reads the instance on the public Logos testnet by default | [names-evm-bridge `modules/lez_light_client/`](https://github.com/jefdiesel/names-evm-bridge/tree/main/modules/lez_light_client) |

### LEZ Bridge

`lez_bridge` (core module) and `lez_bridge_ui` (QML mini-app) are built from the
[`jefdiesel/names-evm-bridge`](https://github.com/jefdiesel/names-evm-bridge) submodule
(`submodules/names-evm-bridge`) for the project's public LEZ 0.4 (`v0.4.0-rc3`) bridge test
network and Sepolia (test funds only). `lez_bridge_ui` depends on `lez_bridge >= 0.1.0`;
the Names Wallet can also host `lez_bridge` directly without installing `lez_bridge_ui`.
Release individually with **Release lez_bridge** / **Release lez_bridge_ui**, or together
with **Release all modules**.

### LEZ Light Client

`lez_light_client` (core module) is built from the same submodule (`submodules/names-evm-bridge`). It reads the
RFP-021 light client deployed on the public Logos testnet (LEZ v0.4.1, `https://testnet.lez.logos.co`) by default;
`set_sequencer` and `set_instance` read another. It needs `beacon_api_module`, and optionally `lez_core` (for the follower's sends), both from
the Logos catalog. Release it with **Release lez_light_client**, or with **Release all modules**.

## How it differs from the template

Two of the submodules hold several modules each, so:

- [`modules.json`](modules.json) lists every module by path, and **Release all modules**
  reads it instead of taking one module per submodule from `.gitmodules`;
- each module has its own **Release \<module\>** workflow, with `module_path` pointing
  inside its submodule (`submodules/logos-names/basecamp`, for example), which the release
  action supports.

Everything else is the template's: unsigned releases for now, the index rebuilt after each
release. Three variants: `darwin-arm64`, `linux-amd64` and `linux-arm64` (no module here
builds for Windows).

**macOS builds run on a self-hosted runner.** GitHub's hosted Apple-silicon runners were
too busy to take a job, so the repository variable `RELEASE_BUILD_RUNNERS` sends only the
`darwin-arm64` legs to a Mac mini labelled `lns-mac` (Xcode 16.4, Nix with the Logos binary
cache). Linux builds stay on GitHub-hosted runners. Workflows from outside contributors need
approval before they run, so a pull request can't reach that machine. Without the runner
online, a macOS leg waits in the queue; delete the variable to go back to `macos-latest`.

`rebuild-index.yml` runs on a schedule, which GitHub turns off in a fork: it was enabled by
hand (`gh workflow enable rebuild-index.yml`). To publish a new version, bump a submodule pointer (moving its
`metadata.json` version) and run its release workflow.

---

The template's guide follows.

# logos-modules-release-base

A **fork-me** starting point for running your own Logos module catalog.

Fork this repo, add your modules as submodules, push — and you have a
working module repository that the Logos clients (`lgpd`, the
`package_downloader` module, the package-manager UI) can install from.

All the release machinery lives in the versioned, reusable
[`logos-co/logos-modules-release-action`](https://github.com/logos-co/logos-modules-release-action).
This repo only holds *your* submodules, *your* catalog metadata, and a
thin layer of workflows that call the action. The canonical production
catalog,
[`logos-co/logos-modules-v2`](https://github.com/logos-co/logos-modules-v2),
is built exactly this way.

## Quick start

1. **Fork** this repo (GitHub → *Use this template* / *Fork*).

2. **Edit `logos-repo.json`** — this is how clients identify your
   catalog. Replace every `CHANGE-ME` and set `indexUrl` to point at
   *your* fork:

   ```json
   {
     "schemaVersion": 1,
     "name": "my-modules",
     "displayName": "My Modules",
     "description": "My personal Logos modules.",
     "homepage": "https://example.com",
     "indexUrl": "https://github.com/<your-owner>/<your-repo>/releases/download/index/index.json",
     "trustedSigners": []
   }
   ```

   To also list packages published by *other* catalogs, add an `includesUrl`
   here and the document it points at — see
   [Drawing packages from other catalogs](#drawing-packages-from-other-catalogs).

3. **Add your modules**:

   ```bash
   git clone https://github.com/<your-owner>/<your-repo>
   cd <your-repo>
   ./scripts/add-module.sh https://github.com/<you>/<your-module-repo>
   git add -A && git commit -m "Add <your-module-repo>" && git push
   ```

   `add-module.sh` registers the submodule **and** generates its
   per-module release workflow. Repeat for each module.

4. **Publish.** From the repo's **Actions** tab, run **Release all
   modules** (or an individual **Release \<module\>**) — or, from a
   terminal, `./scripts/catalog.sh release-all`. The action builds each
   `.lgx`, verifies it, optionally signs it, cuts a `<module>-v<version>`
   GitHub release, and rolls everything up into the `index` release that
   clients read.

5. **Point a client at it.** Add your fork's `logos-repo.json` raw URL
   as a repository in the package-manager UI / `lgpd`:

   ```
   https://raw.githubusercontent.com/<your-owner>/<your-repo>/<default-branch>/logos-repo.json
   ```

That's it. Bumping a submodule pointer (which moves its
`metadata.json#version`) and re-running its workflow publishes a new
version; clients pick it up on their next catalog refresh.

## Layout

```
.
├── logos-repo.json                       # YOUR catalog metadata — edit this
├── includes.json                         # optional: other catalogs you draw from
├── .gitmodules                           # submodule declarations (starts empty)
├── submodules/                           # one git submodule per module (you add these)
├── scripts/
│   ├── add-module.sh                     # add a submodule + generate its workflow
│   └── catalog.sh                        # run the catalog workflows via `gh` (no Actions tab)
└── .github/workflows/
    ├── _release-module.yml               # signing config — the ONE place to edit it
    ├── release-module.yml.template       # per-module workflow template (don't run; it's a template)
    ├── release-all.yml                   # umbrella; discovers modules from .gitmodules
    ├── rebuild-index.yml                 # rebuilds index.json after each release
    ├── validate-repo.yml                 # checks logos-repo.json + includes.json
    └── unpublish.yml                     # manually remove a module / version from the catalog
```

### Workflow architecture

Two-tier reusable workflows so the signing pipeline lives in exactly
one place:

- **`_release-module.yml`** — local *private* reusable workflow
  (`workflow_call` only, so it never shows up as runnable in the
  Actions UI). Calls
  `logos-co/logos-modules-release-action/.github/workflows/release.yml@v1`
  with this catalog's signing configuration and variant list.
- **`release-<module>.yml`** — one per module, generated by
  `add-module.sh`. Each just passes `module_path: submodules/<repo>` to
  `_release-module.yml`. Lets you cut a single module from the Actions
  UI.
- **`release-all.yml`** — umbrella. **Discovers** the module list from
  `.gitmodules` at run time (no hand-maintained matrix) and fans out to
  `_release-module.yml` per module in parallel.
- **`rebuild-index.yml`** — thin passthrough to the action's
  index-rebuilder. Auto-triggered after each release; also runs on a
  6-hourly catch-up schedule.
- **`validate-repo.yml`** — structural check of `logos-repo.json`, and of
  `includes.json` when you have one, on every push that touches either.
  These are the hand-edited files; clients treat a malformed include as a
  warning, so a typo costs you packages without failing anything.
- **`unpublish.yml`** — manual (Actions tab). Removes a whole module
  or one specific version: deletes the release(s) + optionally their
  tags, then rebuilds the index. **Run with `dry_run: true` first** —
  deletion is irreversible. Re-running a release for an unchanged
  submodule is a fast no-op (the action skips builds whose
  `<module>-v<version>` is already published).

Both **Release \<module\>** and **Release all modules** take a **Force
build** toggle on the *Run workflow* form (off by default). Leave it off
for the normal skip-if-already-published behaviour; turn it on to rebuild
and **replace** the current release when the version is unchanged — handy
after a half-published release or a build-pipeline fix. From the terminal
it's `./scripts/catalog.sh release <module> --force` (or `release-all
--force`).

Every workflow declares `permissions: contents: write` because a
forked repo's default `GITHUB_TOKEN` is read-only, and the release job
must create releases / upload assets.

To change signing or the variant list for the whole catalog, edit
**`_release-module.yml` only** — the per-module callers and the umbrella
never need touching.

## Signing

Ships **unsigned** (`signing_mode: none`) so a fresh fork works
immediately. When you're ready to sign, follow the inline instructions
at the top of
[`.github/workflows/_release-module.yml`](.github/workflows/_release-module.yml):

| Mode | What runs | Where the key lives |
|---|---|---|
| `none` (default) | nothing | n/a — unsigned releases |
| `inline` | `lgx sign` in CI | `LOGOS_SIGNING_KEY` Actions secret (Ed25519 JWK) |
| `external` | your `signing_command` | anywhere (Jenkins / HSM / hardware token) |

For `inline`, also put the matching public DID under `trustedSigners`
in `logos-repo.json` so clients trust your signature.

## Variants

This catalog publishes four variants:

| Variant | Default runner | Built from |
|---|---|---|
| `darwin-arm64` | `macos-latest` | native |
| `linux-amd64` | `ubuntu-latest` | native |
| `linux-arm64` | `ubuntu-24.04-arm` | native |
| `windows-x86_64` | `ubuntu-latest` | mingw cross |

Windows is the odd one: it is **cross-compiled**, so a Linux runner
produces the PE, and only a module whose flake exposes
`packages.x86_64-windows` has anything to build there. A module that
never opted into the Windows target fails that one leg and still ships
the other three as a partial release — the sidecar records which in
`builtVariants` / `missingVariants`.

Drop `windows-x86_64` from the `variants:` line in
`_release-module.yml` if you'd rather not see a red leg on modules that
don't support it.

## Runners and the Nix cache

Out of the box, every job runs on a GitHub-hosted runner. Nix reads the
public Logos binary cache (`cache.nix.logos.co`), which needs no setup and
no credentials.

To run jobs somewhere else, set repository (or organization) variables.
No workflow edits are needed:

| Variable | Moves | Value |
|---|---|---|
| `RELEASE_BUILD_RUNNERS` | the build legs, per variant | JSON object: variant → label, or array of labels |
| `RELEASE_RUNNER` | every other job | a label, or a JSON array of labels |

```bash
gh variable set RELEASE_BUILD_RUNNERS --body '{"linux-amd64": ["self-hosted", "Linux", "X64"], "darwin-arm64": ["self-hosted", "macOS", "ARM64"]}'
```

A variant you leave out stays on its default runner. The exception is
`windows-x86_64`, which follows `linux-amd64`.

Pushing to the Logos cache is only for Logos-owned catalogs. Logos infra
provisions such a repo with three things:

- an `ATTIC_ENDPOINT` variable;
- an `ATTIC_TOKEN_CI` secret;
- a `public-cache` environment holding `ATTIC_TOKEN_PUBLIC`.

`_release-module.yml` picks all of them up on its own. Releases from
`main` then push their builds to the public cache, and other branches push
to the `ci` cache. Other forks have none of these, so their cache stays
read-only.

## Pinning the action version

The workflows reference `…/release.yml@v1` — a moving tag tracking the
latest 1.x of the action. For reproducible releases, pin an exact tag
(e.g. `@v1.2.3`) instead. A bump to `@v2` signals a breaking change to
the workflow inputs or the index schema; stay on `@v1` until you've
read its migration notes.

## Drawing packages from other catalogs

Your catalog does not have to publish everything it lists. It can draw packages
from other catalogs — a whole catalog, named packages from it, or pinned
versions of them. The client resolves that when it fetches, so one entry in a
user's repository list can stand for a curated bundle, an umbrella over several
team catalogs, or a stable set mixed with something under test.

Two files. `logos-repo.json` gains an `includesUrl`:

```json
{
  "schemaVersion": 1,
  "name": "my-modules",
  "displayName": "My Modules",
  "indexUrl":    "https://github.com/<your-owner>/<your-repo>/releases/download/index/index.json",
  "includesUrl": "https://raw.githubusercontent.com/<your-owner>/<your-repo>/refs/heads/main/includes.json",
  "trustedSigners": []
}
```

and `includes.json` beside it holds the list:

```json
{
  "schemaVersion": 1,
  "includes": [
    { "repo": "https://raw.githubusercontent.com/logos-co/logos-modules-release/refs/heads/main/logos-repo.json" },

    { "repo": "https://raw.githubusercontent.com/<other-owner>/<other-repo>/refs/heads/main/logos-repo.json",
      "packages": ["chat_module", "waku_module"] },

    { "repo": "https://raw.githubusercontent.com/<third-owner>/<third-repo>/refs/heads/main/logos-repo.json",
      "packages": [{ "name": "storage_module", "version": "2.1.0" },
                   { "name": "storage_module", "version": "3.0.0-rc.1" },
                   { "name": "blockchain_module", "version": "^0.2.0" },
                   { "name": "delivery_module", "rootHash": "ab12…" },
                   { "name": "accounts_module", "version": "1.4.0", "rootHash": "cd34…" }] }
  ]
}
```

Omit `packages` to take the whole catalog; a bare name takes every version of
that package; an object pins a version range (npm dialect — a bare `"2.1.0"` is
exact), a `rootHash`, or both.

**One package may be named more than once, and the entries union** — that is how
the example takes settled `storage_module` 2.1.0 *and* the 3.0.0 release
candidate, without a range contrived to span both. A range can carry its own
alternatives too (`"1.0.0 || 2.1.0"`), but `rootHash` has none, so several
specific builds can only be asked for as several entries.

Inside *one* entry the fields are an AND. `delivery_module` above pins by hash
alone, and `accounts_module` names version 1.4.0 **and** that hash — the pair the
format treats as naming one exact build. Both hashes are abbreviated here to fit:
a `rootHash` is the full 64-character hex value from the origin’s index entry,
and it is matched exactly, so a prefix selects nothing.

Where you and an included catalog both publish a package, the versions union and
**yours** wins a same-version collision.

Serving `includes.json` from your repo's raw view, as above, is the simple
choice and what this template assumes. It is a plain URL, though, so it can live
anywhere `lgpd` can `GET` from — the split from the identity card exists
precisely so the two can move on different cadences.

Three things to know before you use it:

- **Nothing is released here, and nothing is mirrored.** An included package is
  downloaded from, and verified against, the catalog that built it. If that
  catalog unpublishes a version, it disappears from yours too. You are
  publishing a *reference*, and vouching for the catalog behind it.
- **Neither file is `index.json`.** `rebuild-index.yml` regenerates the index
  wholesale from your release assets on every publish and every six hours, so a
  hand-added entry there is destroyed on the next run. Nothing in the release
  machinery changes for includes — these are hand-edited files.
- **Older clients don't see it.** A client that predates `includesUrl` ignores
  the field, so a catalog whose whole content is drawn from elsewhere reads as
  **empty** to it, with nothing on screen to explain why.

Both files are hand-edited, so check them before you push:

```bash
# from a clone of logos-modules-release-tool
./index.py validate-repo /path/to/your/logos-repo.json \
  --self-url https://raw.githubusercontent.com/<your-owner>/<your-repo>/refs/heads/main/logos-repo.json

./index.py validate-includes /path/to/your/includes.json \
  --self-url  https://raw.githubusercontent.com/<your-owner>/<your-repo>/refs/heads/main/logos-repo.json \
  --index-url https://github.com/<your-owner>/<your-repo>/releases/download/index/index.json
```

The `validate-repo.yml` workflow in this repo runs exactly that on every push
that touches either file — `includes.json` only when you have added one. Full
format reference:
[catalog-format §11](https://github.com/logos-co/logos-modules-release-tool/blob/main/docs/catalog-format.md#11-drawing-from-other-catalogs-the-includes-document).

## Managing `index.json` without GitHub Actions

If you'd rather host `.lgx` files yourself (S3, your own server, a
file share — anywhere `lgpd` can `GET` from) and not rely on this
repo's GitHub-Actions index builder,
[`logos-co/logos-modules-release-tool`](https://github.com/logos-co/logos-modules-release-tool)
ships a single-file CLI (`index.py`) that builds, edits and validates
an `index.json` from a plain list of `.lgx` URLs (or local files for
packages you've just uploaded yourself). The output is byte-compatible
with what `rebuild-index.yml` here produces, so clients consume it
identically.

The GitHub Actions path in this repo stays the default — the tool is
for catalog maintainers who want a fully non-GitHub setup, or who want
local control over partial / incremental index edits.

## Notes for cloning a fork

`.gitmodules` is committed but submodule working trees are not — after
cloning your fork, run:

```bash
git submodule update --init --recursive
```
