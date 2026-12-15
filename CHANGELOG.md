# Changelog

All notable changes to `laranail/confetti` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.2] - 2026-12-15

### Changed -- `laravel/framework` floor raised to 13.46

- `laravel/framework` now requires `^13.46`. Releases from 13.0.0 to 13.45.x are named by security
  advisories published on 2026-11-17, 2026-11-24, 2026-12-02 and 2026-12-09, and Composer's security
  blocking refuses them, so no installation could resolve to them anyway; the constraint now says so.

### Changed

- `LICENSE` is the plain MIT text with every copyright line, so GitHub and Packagist detect it as MIT; the attribution prose moved to `attribution.md`.

### Fixed

- The README sent vulnerability reports to `opensource@simtabi.com`, the community inbox. It now names
  `security@simtabi.com`, the dedicated disclosure address.

## [0.1.1] - 2026-11-02

### Changed

- The weekly release-currency check now runs through `laranail/.github`'s shared hygiene
  workflow, which uses `laranail/package-tools`' canonical script. Release tags are immutable, so a
  tag behind `main` is a warning that a release is due rather than a red run.

- A guard now keeps literal credentials out of the tests, and every credential the tests generate is named with a single-word purpose, so secret scanning has nothing to report. `laranail/package-tools` in `require` is now `^0.1.10`, the first release with the purpose check.
- `scripts/verify-tag-currency.sh` is now package-tools' current script: a tag behind `main` only by `.github/`-only commits (a Dependabot bump) passes, and a released package is told to cut a patch rather than move a published tag.
- `laravel/framework ^13.0` is now declared in `require`. `src/` uses `Vite` from `Illuminate\Foundation`, which no `illuminate/*` component ships, so the dependency only arrived through the host application.
- The package renders through `laranail/confetti::` (`ConfettiTags::VIEW`).
  `laranail-confetti::` still resolves the same files.
- Requires `laranail/package-tools ^0.1.3`, the first release that registers
  both namespace forms.
- `laranail::confetti.install` now extends laranail/package-tools'
  `InstallCommand` and takes laranail/console's display API and run lifecycle
  from its `InteractsWithConsoleServices` and `InteractsWithConsoleWriter`
  traits instead of its `Command` base. Name, option, description, listing
  visibility, output and exit codes are unchanged and pinned by a new contract
  test. The command is bound in the container because the new base takes the
  `Package` in its constructor, and `handle()`'s `ConfettiConfig` parameter is
  now optional so the override stays compatible with the base's `handle(): int`.

### Deprecated

- `scripts/verify-tag-currency.sh`. It prints a notice and delegates to the canonical script when
  an installed `laranail/package-tools` already follows the immutable-tag model, and otherwise keeps
  working, now advising the next patch instead of a moved tag. Earliest removal: the next minor
  release.

### Added

- The views also answer to the canonical `laranail/confetti` namespace
  (`view('laranail/confetti::components.scripts')`), registered by
  package-tools over the same paths as `laranail-confetti`, published overrides
  included. A naming test asserts both forms against the live view finder.

### Fixed

- **`tests.yml` no longer skips a markdown-only pull request.** The `pest`
  contexts it produces are required by branch protection, and
  `paths-ignore: ['**.md']` meant a docs-only change never produced them.

  A required check that never reports does not fail a pull request -- it blocks
  it indefinitely while every check that *did* run shows green, which is why
  this presented as "mergeable but blocked" rather than as a failure. The filter
  is gone and the reason it must not come back is now a comment in the workflow.

## [0.1.0] - 2026-08-13

First release. A vanilla Laravel 13 confetti package built on the laranail
platform, where Filament, Livewire and Inertia are optional adapters rather than
the foundation. None of the three is a production dependency, and the test
matrix runs the whole suite with all of them uninstalled.

### The builder

- Fluent API over `canvas-confetti`, with a typed setter for each of its fifteen
  options and validation at the point of use, so a bad value is reported at the
  line that supplied it.
- Options resolve through three ordered layers, package defaults then preset
  then caller, merged at serialisation. Preset and caller calls are therefore
  order-independent.
- Nine presets. Six are faithful ports of the canvas-confetti demo recipes, down
  to particle counts and timings, and a test asserts each number.
- Nine named positions, each pairing a viewport origin with the angle that fires
  away from the nearest edge.

### Effects, hooks and events

- Named effects: declare confetti configurations in `laranail.confetti.effects`
  and fire them by name with `Confetti::effect('checkout')`, so what an effect
  looks like is a config decision. Registrable at runtime with
  `Confetti::registerEffect()`.
- `Confetti::before()` hooks, applied to every builder. They run first, so an
  individual call site still overrides them.
- Events: `ConfettiPreparing`, `ConfettiFired`, `ConfettiDiscarded` and
  `ConfettiRendered`. The first carries the mutable builder for
  application-wide policy; the last says the runtime reached a page, which is
  what separates a payload that was never sent from a runtime that never
  arrived. Every delivery path announces itself, including
  `<x-laranail-confetti::scripts />`, which assembled the view from the data
  accessor rather than the renderer and so stayed silent. That made the most
  common integration the one case where the absence of `ConfettiRendered` did
  not mean what the documentation said it meant.
- A browser event vocabulary, each a `CustomEvent` on `window`:
  `confetti:booted`, `confetti:burst`, `confetti:animation-start`,
  `confetti:animation-end`, `confetti:skipped`, `confetti:stopped` and
  `confetti:error`. `confetti:skipped` names which of the three silent outcomes
  occurred, since reduced motion, a duplicate payload and the concurrency cap
  are all correct behaviour and all look like a broken install.
- `LaranailConfetti.on()` and `.off()`, where `on()` returns its own
  unsubscribe function, plus `beforeFire()` for transforming bursts from the
  browser.

### Delivery

- Continuous effects ship as declarative descriptors, roughly 250 bytes, and run
  as a `requestAnimationFrame` loop in the browser. Expanded server-side, snow
  at its default duration is about 150KB with the randomness already decided, so
  every visitor watches the same snowfall. `->expand()` still does that when
  concrete bursts are wanted, deterministically under `->seed()`.
- Transports for session, Livewire, Inertia and null, behind an auto-detecting
  `Manager` seam that never throws. Firing confetti from a queued job is inert
  rather than fatal.
- Five asset-delivery modes: `route` (the default, content-hashed and immutably
  cached), `published`, `cdn`, `vite` and `off`.
- `<x-laranail-confetti::scripts />`, an optional auto-inject middleware, and a
  Filament panel plugin, all rendering the same markup so a panel and a plain
  page cannot drift apart.
- The boot payload is an inert JSON block rather than an inline script, so the
  package works under a strict Content-Security-Policy with no `unsafe-inline`
  and needs no JavaScript framework.

### Naming

- Every public name the package registers carries the vendor and the package
  slug: the Blade component and view namespace and the route middleware alias
  are all `laranail-confetti`, Artisan commands are `laranail::confetti.*`, and
  the optional Alpine component is `laranailConfetti`. Laravel keeps each of
  those registries as a flat map, so two packages claiming `confetti` would not
  collide loudly, the second would silently replace the first. The short command
  aliases (`confetti:doctor` and friends) are gone for the same reason.

### Safety

- Effect definitions reach only the builder methods that configure an effect.
  They are checked against an allowlist rather than `method_exists()`, so a
  definition cannot call `shoot()`, `via()`, `expand()`, `seed()`, `then()` or
  `reset()`. An effect describes what confetti looks like; deciding when it
  fires and which transport carries it stays at the call site, where it is
  visible. The distinction costs nothing while every definition is written by a
  developer in a config file, and `registerEffect()` exists so that they need
  not be.
- The boot payload is encoded with the four `JSON_HEX_*` flags, so a `</script>`
  in text handed to `shapeFromText` renders inert rather than closing the block.

### Tooling

- `Confetti::fake()` with `assertFired`, `assertFiredTimes`,
  `assertNothingFired`, `assertAnimation` and `assertBurstCount`.
- Artisan commands `laranail::confetti.install`, `.demo` and `.doctor`, plus an
  `about` section.
- Typed enums built on `laranail/enumerator`, and a `ConfettiException` family
  that keeps each concrete exception on the SPL type describing it.
- PHPStan runs at level 8 with no baseline, CodeQL scans the browser runtime,
  and a CI check verifies that every SHA-pinned action matches the version in
  its comment.

[Unreleased]: https://github.com/laranail/confetti/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/laranail/confetti/releases/tag/v0.1.0
