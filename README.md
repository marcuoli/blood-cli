# blood-cli

Command-line defaults for Blood 0.0.25. The import namespace is `appcli`. Licensed under UPL 1.0.

## Usage

```blood
appcli.parse<Options>("tool","1.0.0",args,["port"])?
```

Define an @derive(cli.Command) type for switches and an @derive(config.Config) type for the resolved configuration. Use load with an optional path, a list of (setting, environment name) pairs and explicit flags. Later layers win. Pass only options actually supplied. No file is read implicitly. plain combines an explicit switch with NO_COLOR presence.

## Boundaries

Use a fixed allowlist. Treat usage errors as untrusted text and redact sensitive values before logging. The caller handles exit status, help, version, banner and service lifecycle.

## Reproduce the contract

Use the official [Blood toolchain](https://github.com/anomalyco/blood/releases/tag/v0.0.25).
From an isolated checkout run the following commands.

```sh
blood pkg fetch
blood check
blood lint
blood test --engine vm
blood test
```

In a disposable copy, copy `probe.blood.txt` to `probe.blood`, then run
`blood build appcli.main -o probe` and
`./probe`.
The expected output is `--port=8123`. The probe checks one shared behavior, not complete cross-language equivalence.

For consumers pin the reviewed Git commit of [blood-cli](https://github.com/marcuoli/blood-cli).
Inspect the capability and FFI declarations in package.blood and the transitive lock before granting access.
Review the compiler release notes, bundled documentation, upstream security advisories and lockfile changes together before upgrading.
