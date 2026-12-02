# Wheels of this fork

This fork holds the brisc source that our pipelines pin (branch `eca`) and publishes the wheels built from it as
GitHub releases, so that an install depends neither on a local file nor on a moving upstream branch.

- `eca`: the source. Upstream [briscverse/brisc](https://github.com/briscverse/brisc) at a fixed commit, plus our
  own commits when there are any.
- `wheels`: the same source plus this file. Release tags point at this branch and never at `eca`: brisc takes
  its version from `git describe`, so a tag on a source commit would change the version of the next build. The tags
  do not start with `v` either, because upstream's publish workflow runs on `v*` tags.

| Release | Source commit on `eca` | Changes to upstream | Wheel | sha256 |
|---|---|---|---|---|
| `wheel-0.2.7.dev6-gf7b9812` | f7b9812d3d8a251fe45303d918180b6d39d4316d | none: the first upstream commit with `pca(scale=False)` | CPython 3.12, manylinux_2_39_x86_64 | `d4bf4e1538ab2d1f187a336c1ad0eaad9e8fb4f93ea6514e5f73d4f0756bd42e` |

## Install

Pin the exact version, which carries the commit and therefore cannot come from PyPI, and tell pip where the wheel is:

```bash
pip install "brisc==0.2.7.dev6+gf7b9812" \
    --find-links https://github.com/chansigit/brisc/releases/expanded_assets/wheel-0.2.7.dev6-gf7b9812
```

or install the file itself, with its hash checked:

```bash
pip install "https://github.com/chansigit/brisc/releases/download/wheel-0.2.7.dev6-gf7b9812/brisc-0.2.7.dev6%2Bgf7b9812-cp312-cp312-manylinux_2_39_x86_64.whl#sha256=d4bf4e1538ab2d1f187a336c1ad0eaad9e8fb4f93ea6514e5f73d4f0756bd42e"
```

## Build

In a `python:3.12-trixie` container (GCC 14), from `git archive` of the source commit: `python -m build --wheel`,
then `auditwheel repair`, which vendors libgomp as the PyPI wheels do. Two more builds of f7b9812 gave the same 102
files byte for byte; only the hash of the zip archive differs, so the published file is the one to pin.
