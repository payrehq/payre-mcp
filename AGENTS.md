# Repository Guidelines & CI/CD Standards

## Public Repository CI/CD Management

1. **Trigger & Path Filtering**: Only non-runtime documentation (`README.md`, `LICENSE`, `.gitignore`) is excluded. Never blanket-exclude `.github/**`.
2. **Supported Node.js Runtime**: Run validation using supported Node.js 22 LTS with dependency caching.
3. **Concurrency Control**: Concurrency groups with `cancel-in-progress: true` prevent multiple redundant builds on rapid pushes.
4. **Timeouts**: Jobs declare explicit timeouts (`timeout-minutes: 10`).
