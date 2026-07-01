# pnpm `allowBuilds` + esbuild repro

This repo reproduces the v0 package-manager bug fixed by treating pnpm
`allowBuilds` as explicit build-script policy.

The fixture pins `pnpm@10.26.0`, depends on `esbuild`, and configures
`allowBuilds` in `pnpm-workspace.yaml`:

```yaml
allowBuilds:
  esbuild: true
```

## Expected behavior

The normal install succeeds:

```bash
npx -y pnpm@10.26.0 install --frozen-lockfile
```

Depending on the current Next dependency graph, pnpm may warn about an ignored
optional build script such as `sharp`. That warning is not the repro. The repro
is the hard config conflict below when v0 adds the all-builds flag.

The pre-fix v0 install path incorrectly added
`--dangerously-allow-all-builds`, which conflicts with `allowBuilds`:

```bash
npx -y pnpm@10.26.0 install --frozen-lockfile --dangerously-allow-all-builds
```

Expected failure:

```text
ERR_PNPM_CONFIG_CONFLICT_BUILT_DEPENDENCIES
```

Post-fix v0 detects `allowBuilds` as explicit build policy and omits the
conflicting flag.
