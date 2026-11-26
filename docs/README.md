# extropian-core docs

Foundation library for Extropian: math, ECS, core utilities, shared types.

## Scope

- **Owns:** math primitives, ECS/registry/system primitives, config/logging/serialization, shared low-level types.
- **Does not own:** rendering, physics, geometry kernels, CAE model semantics, app UI policy.

## Rules

- Keep it dependency-light and stable; downstream repos build on it.
- Generic primitives only - no machine-specific/domain-specific hacks.
- API changes should be deliberate; this repo is a foundation.

## Build

```bash
./build.sh
./test.sh
```

See [README.md](../README.md) for module details.