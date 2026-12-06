## Comments

#### 2026-12-06 (5.36.0)

* Updated bundled Swagger UI v5 assets from 5.32.1 to 5.36.0, updated redirected documentation URLs, and fixed lint warnings.

### R CMD check results

0 errors | 0 warnings | 0 notes

* Local Fedora 45 (R 4.6.2, `--as-cran`)
* GitHub Actions: ubuntu-24.04 (R 4.2.3, 4.3.3, 4.4.3, 4.5.3, 4.6.2, R-devel), macOS-latest (R 4.6.2), windows-latest (R 4.6.2)

### Reverse dependencies

* Checked 4 of 5 CRAN reverse dependencies against swagger 5.36.0 with 0 new issues (`tfdeploy` via `revdepcheck`; `plumber` 1.3.3, `plumber2` 0.2.0, and `routr` 2.0.0 via direct `R CMD check`).
* `mlflow` could not be installed locally due to transitive dependency `git2r` failing to compile on Fedora 45 / GCC 16.

#### 2024-06-28

skipped md5 sum check on cran, per Prof. Ripley comment.
