# ruby-worker (team-ruby)

Demo repository for the dependency scan: `.github/workflows/dependency-scan.yml` runs Trivy and Renovate,
`.github/scripts/flatten.mjs` merges them into one list (package names as Trivy writes them) for DefectDojo.

| File | Packages |
|---|---|
| `jobs/requirements.txt` | markdown 3.5 (lowercase on purpose: same component as `Markdown` in npm-api) |
| `connector/pom.xml` | org.postgresql:postgresql 42.5.0 |
