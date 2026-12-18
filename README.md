# ehanks.r-universe.dev

The registry for my [R-universe](https://ehanks.r-universe.dev), which builds
my R packages into a CRAN-like repository with prebuilt Windows and macOS
binaries.

## Installing from it

```r
install.packages("imm", repos = c("https://ehanks.r-universe.dev",
                                  "https://cloud.r-project.org"))
```

The second repository is there so dependencies that live on CRAN are found.

`imm` additionally needs **torch**, which is not installed automatically and
downloads about 2 GB of LibTorch the first time:

```r
install.packages("torch")
torch::install_torch()
```

## Packages

| package | source |
|---|---|
| [imm](https://github.com/ehanks/imm) | integrated movement models for telemetry and citizen-science data |

## Adding another package

Append an entry to `packages.json` and push. `package` must match the name in
the package's own DESCRIPTION, and `url` must be a public git URL:

```json
{
    "package": "somepackage",
    "url": "https://github.com/ehanks/somepackage"
}
```

`subdir` and `branch` are optional; use `subdir` when the package root is not
the repository root. Builds start automatically and usually finish within the
hour, and everything is rebuilt every 30 days.
