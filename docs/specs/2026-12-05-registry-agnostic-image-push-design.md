# Registry-agnostic image push, and a public npm publish — design

## Intent

Brix is about to publish three packages for anyone to install, and to serve its
playground at a URL of its own. Neither is possible with the shared workflows as they
stand, and the reason is the same in both cases: a decision that was right for the
first caller is written into the workflow rather than offered to it.

Three measured facts, read from the YAML rather than from the documentation:

| What blocks it | Where |
| --- | --- |
| `--access restricted` is fixed, so a scoped package cannot be published publicly | `create_pnpm_monorepo_changelog_version_release_publish.yaml:211,239` |
| `docker.io` is fixed as the registry, in the login and in both image names | `create_docker_changelog_version_release.yaml:379,387,447` |
| Both workflows cut a release and create a git tag, so two producers in one repository collide | `create_docker_…yaml:554`, `create_pnpm_…yaml:176` |

The third is already recorded as unresolved in the product repository: the comment at
the top of `noix-brix/.github/workflows/demo.yml` says the demo release stays a manual
dispatch until it is settled.

## Goals

- The shared pnpm workflow can publish packages publicly, opt-in.
- An image can be pushed to any registry, including a self-hosted one.
- The playground image follows the library release automatically and carries the
  library's version, so the served playground is never older than the packages it
  demonstrates.
- Every existing caller of both shared workflows behaves exactly as it does today,
  without changing its call.

## Non-goals

- Changing how a version is computed or how a changelog is written.
- Deploying anything. Pushing an image is not rolling it out; that stays with the
  deployment tooling and is not this repository's business.
- Publishing npm packages anywhere other than the public registry.
- Resolving whether the product repository's CI should run more of its gates. That is
  named in "Known gaps" and left alone.

## Anti-goals

Each of these would make the work a failure even if every workflow ran green:

- **A release-cutting workflow that can be told not to cut a release.** A `cut_release:
  false` switch is the state in which something silently tags twice later.
- **Two git tags for one commit.**
- **The registry host, its project, or any credential in a committed file.** Both this
  repository and the product repository are public.
- **An existing product's release changing behaviour** because its caller did not set a
  new input. A new input whose default is not today's behaviour is a defect here.

## Constraints

- `NoiXdev/github-workflows` and `NoiXdev/noix-brix` are both public repositories.
- Third-party actions are pinned to a full commit SHA with the version in a trailing
  comment (README, "Pinned actions"). New steps follow that without exception.
- Secrets are read without being declared, so callers pass `secrets: inherit`.
- Jobs that hold a secret or push run in the caller's `environment`, and the credentials
  live on that environment rather than on the repository or the organisation (README,
  "Release protection").
- A shared workflow stays reusable; logic specific to one product belongs in that
  product's repository (README, "Important notes").

## Approaches

**A — give the existing docker workflow an explicit version, a tag prefix, and a switch
that suppresses the commit, tag, release and announcement.** Rejected. It is surgery on
627 lines that every NoiX product runs, and it ends in a workflow half of whose
description is "except when". It also requires exactly the switch named as an anti-goal
above.

**B — teach the pnpm workflow to build an image, the way the docker workflow already
builds an `extra_image`.** Rejected, though it is the smallest diff and has no collision
by construction. It puts container concerns in the npm release workflow, against this
repository's own rule that a workflow stays reusable and product-specific logic goes to
the product.

**C — a small shared workflow that only builds and pushes. Chosen.** It receives a
registry, an image and a finished version; it writes no file, makes no commit, creates no
tag, cuts no release and announces nothing. The collision does not need a tag prefix,
because there is no second tag to prefix: it dissolves rather than being worked around.
The existing docker workflow stays as it is for products whose product *is* the image.

## The design

Four pieces. The first two are what brix needs; the third is the reason to do this here
rather than in the product repository; the fourth is the caller.

### 1. `create_pnpm_monorepo_…yaml` — an `access` input and outputs

- A new `access` input, one of `restricted` or `public`, **defaulting to `restricted`**,
  passed to both `pnpm publish` invocations (the dry run at :211 and the real one at
  :239). Existing callers set nothing and publish exactly as before.
- Workflow-level `outputs`, mapped from the job's `steps.changelog.outputs`. Measured,
  that step exposes exactly three values — `tag`, `version` and `clean_changelog` — so
  `tag` and `version` are what this workflow can offer, and the names follow the docker
  workflow's rather than inventing a second vocabulary.

  **There is no prerelease flag to pass on.** The docker workflow gets its
  `is-prerelease` from the `compute-version` composite action; this one computes nothing
  and reads a changelog action instead. So the image workflow below derives it from the
  version string it is handed — a semver with a pre-release part has one — rather than
  from an output that does not exist. Inventing the flag here would mean duplicating
  version computation in a workflow whose whole point is not to compute versions.

Outputs are what make C possible at all: without them a caller cannot learn the version
that was just released, and the image could only guess.

### 2. A new `push_docker_image.yaml` — build and push, nothing else

It takes the registry, the image path, the version to tag, and the build inputs; it
pushes, and it reports the tags it pushed. It mirrors the existing docker workflow's
build block step for step, including the three pinned actions, `flavor: latest=false`
with explicitly gated tags, `provenance: mode=max`, `sbom: true` and the scoped cache —
that block carries reasoning this design has no cause to re-derive, and copying it
keeps the two consistent.

Whether `latest` moves is gated on the handed-in version not being a pre-release,
determined from the version string, with an explicit input able to force it off. That
mirrors the existing workflow's two-sided gate, which exists because the metadata action
sets `latest` itself for a final version past the `enable=` gates it never consults.

What it does **not** have: `bump`, `version_file`, `version_script`, changelog,
`git tag`, release creation, announcement. A caller that wants those calls a
release-cutting workflow instead.

`dry_run` builds and does not push, and does not need credentials.

### 3. `create_docker_changelog_version_release.yaml` — a configurable registry

The host and the credential names become inputs and variables with the current
Docker Hub values as their defaults, so an existing caller that sets nothing logs in to
`docker.io` with the `DOCKERHUB_*` secrets exactly as today. This is what makes the
extension belong in the shared repository: every NoiX product that ships an image gets
the same reach, not just brix.

### 4. `noix-brix` — the caller

- `release.yml` gains a job that needs the library release, and calls the new workflow
  with the version that release produced. One dispatch, one tag, one release, and an
  image that carries the library's number.
- `demo.yml` becomes a thin manual dispatch onto the same new workflow, for rebuilding
  an image without a release, and loses the comment about the unresolved collision.

### What never appears in a committed file

The registry host, the project and the image name are read from repository or
environment variables, and the robot account's name and token from environment secrets.
Both repositories are public, so this is not only good workflow hygiene: naming the host
in the YAML would publish the internal registry's address. The variable names are
documented; the values are the owner's to set.

## Verifying it

- **The existing callers do not move.** For each shared workflow, the diff must leave
  every default equal to today's fixed value. This is checked by reading, and it is the
  one claim that cannot be checked by running: a caller's release is not a thing to
  trigger for a test.
- **`dry_run` on both brix workflows** exercises the new paths without publishing or
  pushing: the pnpm one prints what each package would ship, the new one builds the
  image and skips the push.
- **The first real release is the test of the push.** It is also the one that cannot be
  taken back, which is why `release.yml` runs the repository's own gates, `pnpm proof`
  included, before it calls the shared workflow at all.
- **`--access public` cannot be verified by a dry run**: `pnpm publish --dry-run`
  accepts the flag without contacting the registry. The first publish is what proves it,
  and a package that lands private can be made public afterwards, so the failure is
  recoverable.

## Known gaps, named and left alone

- **CI runs nine of the product repository's thirteen gates.** `theme:check`,
  `facts:check`, `proof` and `build` are not in `ci.yml`. The package rename of
  2026-12-05 was caught in three places by `proof` alone, so the gap is real — but
  closing it is a change to the product's CI, not to a shared workflow, and it is not
  part of this design.
- **The `release` environment has no protection rule yet.** `release.yml` already names
  the environment; until a rule is set on it in repository settings, the environment
  labels the run rather than guarding it. That is a settings action, not a workflow one.

## Decided after a builder's read

A fresh reader was handed this design and asked what it still left to guess. These are
the answers, each measured rather than assumed.

**The image builds from the release tag, not from the dispatched commit.** The pnpm
workflow writes the version into the tree, then commits and tags, so the dispatched
commit is the one *before* the release. The new workflow therefore takes a `ref`, and the
chained caller passes the tag the release produced; a dry run, where no tag exists, falls
back to the triggering commit.

Worth recording, because it bounds how much this matters: the served artefact is the same
either way. The playground's Dockerfile builds from the workspace
(`pnpm install --frozen-lockfile`, then `pnpm --filter playground build`), the playground
injects no version at build time — `vite.config.ts` has no `define`, and nothing in it
reads a manifest — so the two trees differ only in version fields the bundle never sees.
The tag is chosen for traceability: it is the tree a reader can check out, and the commit
the image's `revision` label should name.

**No `version_build_arg`.** For the same reason: the playground has no runtime settings
and nothing to stamp. The input exists on the other workflow for products whose binary
takes its version at build time; this product is not one.

**No registry propagation to wait for.** The image is built from the workspace, not from
the packages that were just published, so an image job starting seconds after the publish
cannot race the registry. A product whose image installs its own published packages would
have that problem; this one cannot.

**The image job is skipped when there is nothing to release.** The changelog step runs
`TriPSs/conventional-changelog-action` with `skip-on-empty: true`, so its `tag` output is
empty on a commit range that releases nothing, and every later step in that workflow is
already gated on it. The caller gates the image job the same way.

**The new workflow is handed the `v`-prefixed tag.** That action exposes `tag` with the
prefix and `version` without it; the existing docker workflow feeds the prefixed form to
the metadata action, which strips it for `type=semver`. Following that keeps one
vocabulary instead of normalising two.

**Order is packages first, image second, and the recovery for a failed push is the manual
dispatch.** The publish is the step that cannot be taken back; the image can be rebuilt
any number of times. So the irreversible step goes first, and a failed image push is
repaired by dispatching the rebuild rather than by re-running a release whose tag is
already taken. That is what makes the manual path load-bearing rather than a convenience:
it takes a **required** version input and builds that version's tag, so a rebuild
reproduces a release instead of putting newer code under an older number.

**The image job enters the same `release` environment as the publish.** One environment,
both jobs, every credential in one place. The cost is accepted knowingly: once that
environment carries a required-reviewer rule, GitHub asks per job, so one release takes
two approvals — and the second one falls *after* the publish, where a refusal no longer
takes anything back. A separate, unguarded environment for the registry was the
alternative and was not chosen.

## Settled while building

The three questions this design left open, answered as built.

**The fallback lives in the workflow, not in the caller, and it covers the coordinates as
well as the credentials.** `vars.REGISTRY_NAMESPACE || vars.DOCKERHUB_NAMESPACE`,
`vars.REGISTRY_IMAGE || vars.DOCKERHUB_IMAGE`,
`secrets.REGISTRY_USERNAME || secrets.DOCKERHUB_USERNAME`,
`secrets.REGISTRY_TOKEN || secrets.DOCKERHUB_TOKEN`, and `vars.REGISTRY` defaulting to
`docker.io`. Expressing it in the caller would mean every existing caller changing its
call, which is the anti-goal. Covering only the credentials was the smaller change and
was rejected: a Docker Hub product would then get a login that falls back and an image
name that does not, and the asymmetry is a trap rather than a saving.

**Both workflows resolve the coordinates once, in their first step, and every later step
reads those outputs.** The rule is then written in one place per workflow instead of at
each of the three sites that need it, and a missing variable is named by the step whose
job is to name it.

**`registry` + `namespace` + `image` separately**, matching the existing workflow, so the
host can default on its own while the other two stay required.

**The blueprint is the manual rebuild, with the chained job in its header comment.** The
two halves live in different files in a product repository — the chain belongs in that
product's release workflow, the rebuild in one of its own — and a blueprint is one file.
Showing the chain as a comment in the rebuild's blueprint keeps both reachable from one
place.
