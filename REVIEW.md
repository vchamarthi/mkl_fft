# Review instructions for mkl_fft

mkl_fft is a oneMKL-backed drop-in for `numpy.fft` and `scipy.fft`: Intel NumPy patches `numpy.fft` with it, and
`mkl_fft.interfaces.scipy_fft` serves as a `scipy.fft` backend. "Breaking" here means any value, dtype, shape, memory
order, signature or exception that differs from upstream NumPy/SciPy, even when the new behaviour is arguably better.

## Severity in this repository
- **Critical**: wrong values or wrong `norm` scaling; writes outside `out` or outside an input buffer (strided,
  negative-stride or F-ordered `out`); `out` returned unmodified or uncomputed while reporting success; a DFTI status
  that is not checked; leaks or double frees on error paths in `mkl_fft/src/`; Python API calls or shared state touched
  inside a GIL-released section (the extension is built `freethreading_compatible`); an import cycle with Intel NumPy.
- **High**: a public or interface signature (parameter order, names, defaults) that differs from NumPy/SciPy; a change
  in result dtype, shape or C/F order with no CHANGELOG bullet; `scipy` or `mkl-service` made a hard dependency;
  packaging changes that break RPATH, linking, `pip check` or the shipped file list; a bug fix without a regression test
  that fails on master; patching that cannot be fully undone.
- **Medium**: missing or wrong CHANGELOG entry; tests that skip where they should fail (or fail where they should
  skip); performance claims without reproducible context; duplicated helper logic that already exists in the module.
- **Low (nit)**: wording of comments, naming, docstring polish. At most 3 low findings per review.

## Always check
1. Flag an `out=` fast-path decision that inspects `x` when MKL actually reads a cast or zero-padded copy (`x_arr`).
   The layout test must compare `out` with the array passed to MKL; the wrong one gave wrong values and out-of-bounds
   writes for rank >= 3 input.
2. Flag new or changed `out=`, padding or cast logic whose tests do not cover non-contiguous, negative-stride,
   F-ordered and both-C-and-F-contiguous input (e.g. shape `(m, 1)` padded along axis 1) with C, F and strided `out`.
3. Flag `norm="forward"`/`"ortho"` scales computed from the full array shape instead of the transformed axes and `s`,
   or a complex-to-real scale that uses the input length instead of the output length (`2 * (n - 1)` by default).
4. Flag code paths that skip the cast for dtypes MKL does not take (integer, `bool`, `float16`) or that turn
   `float32`/`complex64` results into double precision where NumPy 2 keeps single precision.
5. Flag any function in `mkl_fft/interfaces/` whose `inspect.signature` differs from its `scipy.fft`/`numpy.fft`
   counterpart. `scipy.fft.set_backend` forwards positional arguments unchanged, so order matters, not just names.
6. Flag an unguarded `import scipy` or `import mkl` on an import path of `mkl_fft` or `mkl_fft.interfaces`, and any
   copy of SciPy code where a thin wrapper that calls SciPy would do (copies reintroduced a circular import).
7. Flag a DFTI call whose status is not checked and raised through `_raise_dfti_error`, an allocation not freed on
   every failure branch, or an out-of-memory status surfaced as anything other than `MemoryError`.
8. Flag a C `assert` used as a runtime check: builds pass `-DNDEBUG`, so asserts vanish. Also flag asserts that contradict
   now-supported layouts (non-contiguous or reversed `out`).
9. Flag asymmetric GIL release: work that one backend (1-D or N-D) does inside `Py_BEGIN_ALLOW_THREADS` and the other
   does with the GIL held, or any Python object access inside such a section.
10. Flag a bug fix whose test would pass on master, or a test that never reaches the changed branch (e.g. a test for a
    non-direct path that always takes `_direct_fftnd`).
11. Flag reference results taken from `numpy.fft` in comparison tests: under Intel NumPy it may be mkl_fft itself.
    Use `numpy.fft._pocketfft` or another independent reference.
12. Flag tests that use `mfi.scipy_fft` without calling `require_scipy_fft()` first; `importorskip("scipy.fft")` alone
    raises `AttributeError` where mkl-service is absent.
13. Flag a user-visible change with no bullet under `## [dev]` in `CHANGELOG.md`, a bullet without its
    `[gh-NNN](https://github.com/IntelPython/mkl_fft/pull/NNN)` link, or a bullet that names private helpers instead
    of the public functions and the effect users will see.
14. Flag a new Python module under `mkl_fft/` that is not added to the explicit `py.install_sources` lists in
    `meson.build`; it will be missing from installed packages.
15. Flag tests whose expectations hold only for recent NumPy/SciPy when the floors in `pyproject.toml` (`numpy`,
    `scipy` extras) still allow older releases: they fail the suite on supported combinations. Ask for
    version-aware expectations, not a raised floor, unless the PR means to raise it.

## By type of change

### C backend (`mkl_fft/src/`)
- Edits go to `mklfft.c.src`; generated C lives under `build/`, never in the diff.
- Stride and itemsize arithmetic must hold for negative strides and for length-1 axes, which NumPy gives any stride.
- Changes made only to silence Coverity must be runtime no-ops and must say so; they do not get a "Fixed" entry.
- Check every new early `return` frees what was allocated above it and propagates a non-zero status.

### Cython bindings (`mkl_fft/_pydfti.pyx`)
- `except Exception:` rather than bare `except:` (cython-lint here ignores E722, so nothing else catches it).
- Error messages decode C byte strings (`.decode()`); no `b'...'` repr in user-facing text.
- Result order follows `_allocate_result`: F only for F-contiguous input, C otherwise. Do not accept claims of NumPy
  layout parity for permuted-stride input, which NumPy preserves and mkl_fft does not.
- Removing `NPY_ARRAY_ENSURECOPY` or a copy is fine only if the PR shows the input buffer is never written.

### Python dispatch (`mkl_fft/_fft_utils.py`, `mkl_fft/_mkl_fft.py`)
- Array-like input is converted with `np.asarray` at entry, as NumPy does.
- Calls with `axes=()` (with or without `s`) return or raise exactly what NumPy does for that transform; check
  against NumPy rather than assuming identity; repeated axes and more than 7 axes never take the direct path.
- Reuse `_cook_nd_args` / `_check_shapes_for_direct` instead of adding near-copies with subtly different checks.

### Interfaces (`mkl_fft/interfaces/`)
- Signature parity with SciPy/NumPy, including keyword-only markers and defaults.
- `scipy_fft` is exposed only when both SciPy and mkl-service import; helper names are deleted after the probe.
- Helpers copied from NumPy (`_numpy_helper.py`) say so in their docstring; SciPy helpers are wrapped, not copied.

### Patching and CLI (`_patch_numpy.py`, `patch.py`, `with_patch.py`, `_patch_startup.py`, `__main__.py`)
- Patching is reversible, reentrant (nested context managers) and thread-safe; `is_patched()` tells the truth.
- Over-restoring emits a `RuntimeWarning`, and the PR tests it with `pytest.warns`.
- Library code raises exceptions and warnings; no `print` outside verbose mode and no `sys.exit` outside `__main__`.

### Tests (`mkl_fft/tests/`)
- Deterministic RNG, no timing or throughput assertions.
- Prefer `pytest.mark.parametrize` over loops that `continue` or skip inside one test.
- Do not duplicate cases already in `test_fftnd.py`/`test_fft1d.py`; extend them instead.
- Files under `tests/third_party/` follow the upstream test they came from; check skips there hide no breakage.

### Packaging (`meson.build`, `pyproject.toml`, `conda-recipe/`)
- `cc = meson.get_compiler('c')` is not dead code (removing it caused runtime segfaults); `MKL_LINK=sdl` is deliberate
  and changes only in its own PR.
- One `-Wl,-rpath,` argument per path: macOS is built, and colon-joined paths are not split there.
- `[project].dependencies` stays `numpy` only (no `mkl`, which breaks `pip check`); SciPy and mkl-service live in extras.
- The numpy floor in `conda-recipe/meta.yaml` `run:` matches `pyproject.toml`.
- A new Python version is added in `conda-recipe/conda_build_config.yaml` and as a `pyproject.toml` classifier; in
  `build_pip.yml` variants such as `t` builds are `include` rows, or they overwrite each other in the matrix.
- A raised Cython or build-tool minimum is applied in every workflow that installs it, `coverity.yml` included.

### CI and Intel CI scripts (`.github/workflows/`, `ci/`)
- Actions pinned to a full commit SHA with a version comment, `persist-credentials: false`, least `permissions`.
- Docs that describe CI (`ci/README.md`, `.github/AGENTS.md`) change with the workflow they describe.
- Script docstrings name the tools each script needs; `ci/config.yml` sections not read by the workflow stay documented.

### Benchmarks (`benchmarks/`)
- Thread count from `psutil` (cross-platform), not Linux-only APIs; no internal or innersource references.
- `benchmarks/requirements.txt` matches the `benchmark` extra in `pyproject.toml`, apart from two known differences:
  `asv` is only in the extra, and `mkl-service` is only in the requirements file (no Python 3.15 build). Flag new drift.
- A PR that changes setup/warmup or the thread default says that past results are no longer comparable.

### Performance claims (any PR that says faster, fewer copies or less memory)
- Judge the mechanism from the code first: does it remove real cost on the changed path, how large is that cost next
  to the transform, for which sizes and dtypes. Flag a description that names a technique the code does not use.
- Numbers confirm, never replace, that judgement: before and after on one machine, with noise measured (repeats or
  base-vs-base A/A). A gain inside the noise is no speedup; every slower row is called out or fixed.
- Results must stay identical: review a performance PR as a behavior change too.
- `workers` follows SciPy (negative counts back from the max, `scipy.fft.set_workers` honored), capped by oneMKL's
  thread count, not `os.cpu_count()`.

### Automated pull requests (opened by automation, or marked AI-generated)
- Assume nothing was built, tested or measured until CI ran; check who wrote each commit and each claim.
- One fix or one optimization per PR; flag automation edits outside `mkl_fft/` and `mkl_fft/tests/`,
  except the `CHANGELOG.md` entry a user-visible change requires (dependency-bump bots are covered below).
- No weakened tests: a removed test, new `skip`/`xfail`, looser tolerance or changed expected value needs upstream
  NumPy/SciPy behavior you verified.

### Release, version and backports (`mkl_fft/_version.py`, `CHANGELOG.md`, `maintenance/*`)
- A release PR renames `## [dev]` and checks each entry against the merged code; the next PR starts the cycle with
  `X.Y.0dev0` and an empty `## [dev] - YYYY-MM-DD` stub.
- Backports to `maintenance/X.Y.x` are titled `Backport gh-NNN` and contain only that change; the released changelog
  section is then backported to master.
- CI-only, tooling-only and Coverity-silencing PRs are left out of the changelog.

### Dependency bumps (dependabot, pre-commit autoupdate)
- Nothing to review beyond: SHA and version comment agree, and the PR touches only pins. Post no findings otherwise.

### Agent guidance files (`AGENTS.md` at any depth, `.github/copilot-instructions.md`)
- The required `Agent guidance` check fails on new broken paths, links or identifiers; flag paths not in the tree.
- No hardcoded versions, matrices or channel URLs; point to the source-of-truth file instead.

## Do not report
- Anything pre-commit enforces: black, isort, flake8 (+docstrings, bugbear), cython-lint, double-quote-cython-strings,
  clang-format, codespell, pylint `--errors-only`, shellcheck, actionlint, gitleaks, pretty-format-toml, whitespace.
- Missing docstrings: `.flake8` ignores D100-D107 on purpose.
- Style inside `_vendored/conv_template.py` and `_vendored/process_src_template.py` (vendored; never restyled).
- Generated `mklfft.c` and anything under `build/` or `.asv/`.
- CI failures caused by infrastructure (Jenkins agents, internal channel outages, conda-forge status incidents).
- A missing changelog entry for docs, CI or tooling-only PRs.
- `intel-ci.yml` test jobs waiting for every build job: intended.
- Matrix jobs cancelled by fail-fast after one failing job: say that once, do not list each cancelled job.

## Evidence bar
- Cite file:line for every behavioural claim; for numerical, layout or out-of-bounds claims, give the input
  (shape, dtype, strides, `axes`, `s`/`n`, `norm`, `out` layout) that fails.
- Do not claim a NumPy/SciPy incompatibility without naming the upstream function and its behaviour.
- When a CI failure is attributed to master, name the master run or commit that fails the same way.
- Do not claim a performance regression without a measured case; do not demand benchmarks for non-performance PRs.
