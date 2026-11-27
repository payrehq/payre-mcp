# Repository Guidelines & CI/CD Standards

## CI/CD and GitHub Actions Resource Management

1. **Trigger & Path Filtering**: Changes to markdown, documentation (`docs/**`), and assets are ignored from triggering CI.
2. **Lean Validation**: Standard routine validation runs against LTS Node.js with dependency caching enabled, avoiding redundant matrix runners.
3. **Concurrency Control**: Concurrency groups with `cancel-in-progress: true` prevent multiple redundant builds on rapid pushes.
4. **Timeouts**: Jobs declare explicit timeouts (`timeout-minutes: 10`).
