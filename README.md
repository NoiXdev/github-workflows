# github-workflows

Repository containing our shared github workflows

## Releasing a Go product

`create_go_changelog_version_release.yaml` is the Go counterpart to the
compose one, and deliberately shorter: a Go binary takes its version from
the tag at build time (`-ldflags "-X main.version=..."`), so there is no
file holding a number that has to be kept in step. The workflow therefore
skips the version file entirely — bumping one nothing reads would add a
commit per release and nothing else. A private, unpublished
`web/package.json` is the usual trap here: its `version` field is
decoration, and this workflow leaves it alone.

`blueprints/release-go.yaml` triggers on CI *completing* on the default
branch rather than on a push or a tag. That is what makes "only the
default branch" and "only a green commit" true by construction instead of
by a check someone has to write and keep correct.

## Pinned actions

Every third-party action is pinned to a full commit SHA, with the version
it was at in a trailing comment. A moving tag — `@v4`, or worse `@stable`
— means whatever its owner points it at next runs here, and these
workflows cut releases and push to registries on behalf of every NoiX
product: a compromise of any one action would reach all of them at once.

Re-verified 2026-10-09 against `gh api repos/<owner>/<repo>/git/ref/tags/<tag>`
(annotated tags dereferenced to their commit), with the concrete version
read back from each repository's tag list.

**The pinned SHA is what the *referenced* tag pointed at, not the newest
release.** Several of these majors are well behind — `actions/checkout@v4`
against a v7 latest, `action-gh-release@v2` against v3 — so pinning to
"latest" would be a silent multi-major upgrade wearing the clothes of a
lockdown. Upgrading is its own decision, made deliberately.

The three `NoiXdev/github-workflows/actions/...@main` self-references are
deliberately still floating: a repository pinning itself turns every
change into a two-step dance, and the sensible answer is a release tag
for this repository — a decision for its owner, not one to invent here.
The same holds for the callers: product repositories reference these
workflows by `@main` (or a release tag of this repository once there is
one), never by commit, so that a change here does not have to be rolled out
to every product by hand.

## Release protection

Every release workflow takes an `environment` input. Set it, and every job
that holds a secret or pushes (the release job, the platform builds, the
announcement) runs in that GitHub environment. Left empty, the jobs run
without one, which is what every existing caller gets.

The input is only half of the protection; the environment itself, in the
product repository's settings, carries the other half:

- **Deployment branches and tags:** allow only the branch a release is
  started from (`main` for a dispatched release; the default branch the CI
  run completed on for the Go blueprint). A workflow pushed to any other
  branch then cannot enter the environment at all.
- **Environment secrets:** store the registry, signing and webhook
  credentials on the environment rather than on the repository or the
  organization. A secret on the organization or the repository reaches every
  workflow on every branch of that repository; a secret on the environment
  reaches only jobs that entered it, which the branch rule above limits to
  the release. An organization secret shared with other products stays
  where it is, but drop the product repository from its selected
  repositories once its environment has its own copy.
- **Required reviewers** (optional): every release then waits for a click.
  Turn on "Prevent self-review" only when more than one person can approve.

```yaml
jobs:
  release:
    uses: NoiXdev/github-workflows/.github/workflows/create_docker_changelog_version_release.yaml@main
    with:
      bump: ${{ inputs.bump }}
      environment: release
    secrets: inherit
```

## Workflow Documentation

#### [Create Compose Changelog + Version + Release](./.github/workflows/create_compose_changelog_version_release.yaml)

A Simple Workflow that generates a changelog, version and creates a release designed for php composer projects
See Bluprint for how to use it [here](./blueprints/release.yaml)

#### [Create Docker Changelog + Version + Release](./.github/workflows/create_docker_changelog_version_release.yaml)

A dispatch-driven release for a product that ships a container image. It
computes the next version, writes it into the tree, builds and pushes the
image to Docker Hub, commits, tags, creates the release and announces it.
Supports `prerelease_id`, `dry_run` and multi-architecture builds through
`platforms`.

A product that ships more than one image sets `extra_image` (plus
`extra_image_dockerfile`, and `extra_image_context` when the image is
self-contained): it is built from the same tree after the version is written,
carries the same tags under the same conditions, and is pushed under the same
`dry_run` gate, so two images of one product can never disagree about which
version they are.

Two more inputs are opt-in and change nothing while empty:

- `dockerfile` names the main image's dockerfile when it is not `Dockerfile`
  at the root.
- `version_build_arg` names a build argument that receives the release tag
  (`VERSION=v1.2.0`), passed to both images: for a product whose binaries take
  their version at build time, such as a Go binary built with
  `-ldflags "-X main.version=..."`.

##### Files from an earlier job in the build context

Some files cannot be made inside the image build: a macOS binary signed and
notarized on a macOS runner, for example, whose signature carries a secure
timestamp, so the image and the release asset can only hold the same bytes if
one signed file goes to both. The caller uploads such files as an artifact in
the same run and names it:

```yaml
jobs:
  sign:
    runs-on: macos-latest
    steps:
      # ... produce the files, then:
      - uses: actions/upload-artifact@<sha> # pinned
        with:
          name: darwin-agents-signed
          path: ${{ runner.temp }}/prebuilt/
  release:
    needs: [sign]
    uses: NoiXdev/github-workflows/.github/workflows/create_docker_changelog_version_release.yaml@main
    with:
      bump: ${{ inputs.bump }}
      context_artifact: darwin-agents-signed
      context_artifact_path: internal/agentdist/prebuilt
    secrets: inherit
```

Right after the checkout the workflow downloads the artifact (with
`actions/download-artifact`, whose digest check fails the step on a mismatch)
into `context_artifact_path`, so both images can `COPY` from it. The path:

- must be relative, with every segment matching `[A-Za-z0-9_][A-Za-z0-9._-]*`
  (no `..`, no leading dot, no absolute path, no symlinked parent);
- must not exist in the checkout, so the artifact can never overwrite a
  tracked file;
- is added to `.git/info/exclude` before anything is downloaded, and checked
  with `git check-ignore` and `git status`, so the release commit's
  `git add -A` never takes the files, whichever later step fails.

The files reach an image only if its context contains the path and the
product's `.dockerignore` does not exclude it. What the image does with them,
and how it proves they are what it expects, is the product's business. Both
inputs are empty by default; then none of these steps run.

The registry is addressed through `vars.REGISTRY` (the host, defaulting to
`docker.io`), `vars.REGISTRY_NAMESPACE` and `vars.REGISTRY_IMAGE`, with
credentials in `secrets.REGISTRY_USERNAME` / `secrets.REGISTRY_TOKEN`. The
older `vars.DOCKERHUB_NAMESPACE` / `vars.DOCKERHUB_IMAGE` and
`secrets.DOCKERHUB_USERNAME` / `secrets.DOCKERHUB_TOKEN` are accepted as a
fallback, so a caller that sets none of the generic names keeps logging in to
Docker Hub with what it already has and building the same image reference. The
workflow reads those secrets and the Discord webhook without declaring them, so
a caller has to pass `secrets: inherit`.

Where the image goes is read from variables and never taken as an input: this
repository is public, and a self-hosted registry's address does not belong in
the YAML of a public repository.

A product whose version lives somewhere other than a JSON manifest — a
`pyproject.toml`, a compose default, a shell script — points `version_script`
at an executable in its own repository, invoked as `./<script> <version>`.
How a version reaches those files is the product's business, not this
repository's; the same escape hatch the Tauri workflow has for its macOS
build.
See the blueprint for how to use it [here](./blueprints/release-docker.yaml).

#### [Push Docker Image](./.github/workflows/push_docker_image.yaml)

Builds a container image at a version it is handed, and pushes it. It writes no
file, makes no commit, creates no tag, cuts no release and announces nothing.

That is the point of it rather than an omission. A product whose *product* is
the image calls the docker release workflow above, which does all of that. This
one is for an image that accompanies something else - a demo of a published
library, a preview of a site - where the release was already cut by whoever
released that something else. Two workflows each cutting a release in one
repository collide on the tag; one workflow that cuts nothing cannot.

So `version` is a required input rather than a computation: the caller passes
the tag its own release produced, and both carry the same number by
construction instead of by two computations agreeing. A version with a
pre-release part does not move `latest`. `ref` is what gets built - pass the
release tag when chaining this after a release, because the release writes the
version and commits, which makes the dispatched commit the one before it.

- `context`, `dockerfile`, `platforms` and `version_build_arg` are the same
  build inputs the docker release workflow takes.
- `dry_run` builds and pushes nothing, and needs no credential, so a repository
  can prove the build before it has one.
- The outputs are `tags` (one per line) and `digest`.

The registry is addressed exactly as in the docker release workflow above, and
the same `DOCKERHUB_*` fallback applies.
See the blueprint for how to use it [here](./blueprints/push-docker-image.yaml).

#### [Create NPM Changelog + Version + Release + Publish](./.github/workflows/create_npm_changelog_version_release_publish.yaml)

A Simple Workflow that generates a changelog, version and creates a release designed for npm projects
See Bluprint for how to use it [here](./blueprints/release-npm.yaml)

#### [Create pnpm Monorepo Changelog + Version + Release + Publish](./.github/workflows/create_pnpm_monorepo_changelog_version_release_publish.yaml)

The npm workflow's counterpart for a pnpm workspace that publishes several
packages under one version: one tag and one changelog for the repository, and
every package named in `packages` ships at that version. Pnpm comes from the
repository's `packageManager` field.

- `packages` is the list of workspace package names, separated by spaces, in
  publish order. The packages are published one at a time in exactly that
  order, so name them dependency-first: a consumer resolves a sibling from the
  registry, and it has to be there already.
- The version is written into the root manifest and into each named package
  and nothing else, so a private app in the same workspace keeps its own.
  `workspace:*` dependencies are rewritten to the exact version by
  `pnpm publish`.
- `dry_run` runs everything up to the publish and prints what each package
  would ship. It makes no commit, tag, release, registry call or announcement,
  and it does not need `NPM_TOKEN`.
- `access` is `restricted` or `public`, passed to `pnpm publish` for every
  named package. It defaults to `restricted` because the products that called
  this workflow first were private packages in a paid npm organisation, and a
  default of `public` would turn one of them public on its next release
  without anybody asking. A public package has to say so: a scoped package
  published without `--access public` lands private, and npm does not treat
  that as an error. The npm workflow publishes with the registry default
  instead.
- `tag` and `version` are workflow outputs, for a caller that has something to
  do with the release it just cut - see
  [Push Docker Image](#push-docker-image). The step producing them is not
  gated on `dry_run`, so a rehearsal reports the tag it *would* have created:
  gate on `dry_run` as well, or pass it on.

`NPM_TOKEN` and the Discord webhook are read without being declared, so a
caller has to pass `secrets: inherit`.
See the blueprint for how to use it [here](./blueprints/release-pnpm-monorepo.yaml).

#### [Create Tauri Changelog + Version + Release](./.github/workflows/create_tauri_changelog_version_release.yaml)

A dispatch-driven release for Tauri desktop apps. Trigger it from the Actions tab and
pick `patch`, `minor` or `major`; it computes the next version, sets it across every
file (`package.json`, `tauri.conf.json`, `Cargo.toml` and the lockfiles via the
[`set-tauri-version`](./actions/set-tauri-version) composite action), generates the
changelog, commits + tags on `main`, and builds signed artifacts for macOS (universal),
Windows and Linux. Supports `prerelease` and `dry_run`. For a project with a special
macOS build (e.g. an embedded WidgetKit extension), pass `macos_build_script` pointing at
a repo script that builds/signs/notarizes and prints `DMG=<path>`.
See the blueprint for how to use it [here](./blueprints/release-tauri.yaml).

#### [Create Firefox Add-on Changelog + Version + Release](./.github/workflows/create_firefox_addon_changelog_version_release.yaml)

A dispatch-driven release for a Firefox extension published on
addons.mozilla.org (AMO). It computes the next version, writes it into the
extension's `manifest.json`, lints and builds the extension with a pinned
`web-ext`, submits it to AMO, then commits, tags, creates the release and
announces it. Supports `dry_run`; there is no prerelease input, because
Firefox only accepts versions made of dot-separated numbers.

- `source_dir` names the directory holding `manifest.json`; only it is
  packaged. The manifest must carry `browser_specific_settings.gecko.id`.
- `channel` is `listed` (public on AMO, installed everywhere through Firefox
  Sync) or `unlisted` (signed for self-distribution). A listed submission does
  not wait for Mozilla's review; an unlisted one waits for the automatic
  signature and attaches the signed `.xpi` to the GitHub release.
- `amo_metadata` points at a JSON file with the listing texts, which AMO
  requires for the first listed submission of a new add-on.

AMO is addressed through `secrets.MOZILLA_WEB_EXT_API_KEY` /
`secrets.MOZILLA_WEB_EXT_API_SECRET`, read without being declared, so a caller
has to pass `secrets: inherit`.
See the blueprint for how to use it [here](./blueprints/release-firefox-addon.yaml).

### Composite actions

- [`compute-version`](./actions/compute-version) — compute the next semver from a bump type + `package.json`, failing if the tag exists.
- [`set-tauri-version`](./actions/set-tauri-version) — set the version across `package.json`, `tauri.conf.json`, `Cargo.toml` and the lockfiles (no Rust toolchain needed).

## Important notes

- All workflows have to be in the `.github/workflows` directory
- Workflows should be build in a way that they are actually reusable! Too specific workflows should be kept in their
  according repositories directly!