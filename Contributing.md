# Contributing

Contributions are welcome, especially when they improve API coverage, documentation accuracy, or test quality.

## Good Contribution Targets

- missing Proxmox endpoints that fit the existing API shape
- tests for existing facades and option builders
- wiki updates when code changes make examples stale
- fixes for naming, validation, or request behavior issues

## Project Conventions

PVE4J follows a few strong patterns:

- the main entry point is `Proxmox`
- API wrappers use `Pve*` names
- endpoint facades are usually records or small classes around `ProxmoxHttpClient`
- API calls return `ProxmoxRequest<T>`
- request params are usually built with `ParamsHelpers`
- create and update payloads use fluent option objects

## Before Opening a PR

1. Confirm the feature is actually supported by the Proxmox endpoint you are targeting.
2. Keep the API surface consistent with nearby packages.
3. Add or update tests when you change behavior.
4. Update the wiki if the public usage story changes.

## Build and Test

```bash
./gradlew build
./gradlew test
```

Run a specific test class when needed:

```bash
./gradlew test --tests "fr.freshperf.pve4j.ProxmoxTest"
```

## Documentation Rule

If you add or rename public methods, update the wiki examples so they continue to match the real code. The documentation should always follow the codebase, not the other way around.

## Where to Contribute

- [Repository](https://github.com/FreshPerf/PVE4J)
- [Issues](https://github.com/FreshPerf/PVE4J/issues)
- [Pull Requests](https://github.com/FreshPerf/PVE4J/pulls)
