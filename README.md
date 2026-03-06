# Pipeline Optimization

## Pipeline Performance Comparison

| Metric | Baseline (Slow) | Optimized |
|--------|-----------------|-----------|
| `terraform init` | 7___ sec | _1__ sec (cached) |
| Job Structure | 1 sequential job | 3 parallel jobs |
| Path Filtering | None (runs on all changes) | terraform/** only |
| Version Testing | Single version | Matrix (1.6, 1.7, 1.8) |

## Optimizations Applied

1. **Dependency Caching** — `actions/cache@v4` stores `.terraform/` providers
2. **Job Parallelization** — lint and validate run simultaneously
3. **Path Filters** — skip pipeline for non-Terraform changes
4. **Matrix Testing** — validate across multiple Terraform versions

# Submission PR