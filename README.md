# xenoform-rs

Write and execute superfast *rust* inside your Python code! Here's how...

Write a type-annotated function or method definition **in python**, add the `rust` decorator and put the **rust
implementation** in a docstr:

```py
from xenoform_rs import rust


@rust(py=False)
def vector_sum(v: list[int]) -> int:  # ty: ignore[empty-body]
    """
    Ok(v.iter().sum())
    """
```

Here's what happens automatically when you import a module with `@rust`-decorated functions:

**First call or after code changes:**

1. Rust source code is generated - your Python type signatures are translated to Rust types
2. The extension module is compiled
3. Your decorated Python functions are replaced with their compiled Rust implementations

**Subsequent calls:**
The Rust functions execute directly with minimal overhead.

**Change detection:**
Each module's hash covers its generated source code, its Cargo.toml, any link settings and any additional rust modules. On first call,
xenoform-rs compares it with the hash recorded when the module was last built, and rebuilds the module if they differ.
Each interpreter ABI (Python version, and whether the build is GIL-enabled or free-threaded) has its own binary and
recorded hash, so switching Python versions or GIL/free-threaded builds triggers a build the first time, and switching
back and forth reuses each cached build rather than recompiling.

**Where files go:**
By default, the `ext` subfolder contains binaries, generated source code, and build logs. To change this location see
[below](#location-of-extension-modules).

## What it's for

xenoform-rs is for on-the-fly rust development: prototyping, and quick-win performance gains in hot Python code,
without setting up a crate or a build. Modules are compiled on the machine that runs them, so a rust toolchain is needed
wherever the code runs.

It is **not** designed for shipping prebuilt binaries, e.g. in a wheel or a docker image without a rust toolchain.
That's what [maturin](https://www.maturin.rs/) is for. If your rust code outgrows xenoform-rs, the generated
`src/lib.rs` and `Cargo.toml` in its module folder are a starting point for a maturin crate.

## Features

- Supports `numpy` arrays (via the `numpy` crate) for customised "vectorised" operations.
- Using annotated types, you can override the default mapping of python types to rust types.
- Supports positional and keyword arguments with defaults, including positional-only and keyword-only markers (`/`,`*`)
- Supports `*args` and `**kwargs`, mapped  (respectively) to `&Bound<'py, PyTuple>` and `Option<&Bound<'py, PyDict>>`.
NB type annotations for these types are still useful for python type checkers. See [test_kwargs.py](src/test/test_kwargs.py)
- Supports custom dependencies and imports.
- Callable types are supported both as arguments and return values. See [below](#callable-types).
- Optional (`T | None`) types are supported, mapping to `Option<T>`
- Can link to separate rust sources, see [test_modules.py](src/test/test_modules.py) for details.
- Can link to prebuilt static or shared libraries, see [Linking to external libraries](#linking-to-external-libraries).
- By [default](#free-threaded-interpreter), supports parallel execution when the python interpreter is free-threaded.

Caveats & points to note:

- callable types (more detail [below](#callable-types)):
    - only generic (untyped) functions/closures are supported.
    - a type override is necessary to pass functions as arguments. The default works for return values.
- complex: 128 bit support only (i.e. not `np.complex64`)
- `datetime` maps to `jiff::Zoned`, which accepts any timezone-aware datetime: `timezone.utc`, fixed offsets and
`zoneinfo.ZoneInfo` (whose DST rules are kept). Naive datetimes raise `TypeError`: for those, use a type override to
jiff's civil type, `Annotated[datetime, "jiff::civil::DateTime"]`, which in turn rejects aware datetimes. Civil
arithmetic is wall-clock, with no DST. Add the crate with `dependencies=[rust_dependency("jiff", version="0.2")]`.
Known pyo3 issue: a `datetime` returned in the repeated hour after clocks go back comes back an hour early (`fold` is
lost). See [test_datetime.py](src/test/test_datetime.py).
- `date`, `time` and `tzinfo` map to jiff's `civil::Date`, `civil::Time` and `tz::TimeZone`. A `datetime` passed as a
`date` silently loses its time (`datetime` subclasses `date`), and a `time`'s `tzinfo` and `fold` are silently dropped.
`tzinfo` accepts `ZoneInfo`, `timezone.utc` and fixed offsets, and is returned as the same kind.
- `pd.NaT` isn't `None`, so `datetime | None` doesn't catch it. It raises `TypeError` for `datetime` and `timedelta`.
For `date` and civil types it **is silently read as 0001-01-01** (`NaT`'s underlying date fields). For a list,
replace it with `None` and use `list[datetime | None]`: e.g. `list(idx.astype(object).where(idx.notna(), None))`. For
speed, pass a `datetime64` array instead (`Annotated[npt.NDArray[np.datetime64], "PyReadonlyArray1<'py,
Datetime<Microseconds>>"]`, with `idx.tz_convert(None).as_unit("us").to_numpy()`, dropping `tz_convert(None)` for a
naive index), where `NaT` is `i64::MIN`.
- if additional modules are specified, the files are copied into the crate. Modifications to additional modules will
trigger a rebuild.
- no support for compound types, other than optional (`T | None`) (This would require building support for rust enums).
Use a type override to a generic python type e.g. `Annotated[int | float, "&Bound<'py, PyAny>"]` or coerce to a single
rust type e.g. `Annotated[int | float, "f64"]`.
- rebuilding an external library that a module links to doesn't trigger a rebuild of the module (see
[Linking to external libraries](#linking-to-external-libraries)).
- xenoform-rs and its C++ sister, [xenoform](https://pypi.org/project/xenoform/), are broadly on a par. The main things
xenoform has that xenoform-rs doesn't are compound types beyond `T | None` (via `std::variant`), auto-vectorisation (a
pybind11 feature) and linking to other extension modules. Conversely, xenoform-rs maps `datetime`, `date`, `time`,
`timedelta` and `tzinfo` to rust (jiff) types by default, which xenoform doesn't.

## Getting started

Install the package

```sh
uv add xenoform-rs  # or pip install xenoform-rs
```

> **Using an AI coding agent?** xenoform-rs ships an installable [agent skill](#agent-skill) —
> run `uv run xenoform-rs-skill --install` and your agent gets a built-in reference for writing
> `@rust`-decorated code correctly, without needing this whole README in context.

Simply decorate your rust-implemented functions with the `rust` decorator factory - it handles all the configuration and compilation. Here's a function that counts the elements in a multidimensional array:

```py
from typing import Annotated

import numpy as np
import numpy.typing as npt

from xenoform_rs import NUMPY_CRATE, rust


@rust(
    py=False,  # we don't require the python context as the first argument (we aren't constructing any python objects or calling any python APIs)
    dependencies=[NUMPY_CRATE],  # declare we need the numpy crate, at the version matching pyo3
    imports=["numpy::PyReadonlyArrayDyn"],  # import the type we need
)
def array_nelems(a: npt.NDArray[np.int64]) -> Annotated[int, "usize"]:
    # npt.NDArray[np.int64] maps by default to numpy::PyReadonlyArrayDyn<i64>
    # the return type is a rust usize which gets converted to a python int
    """
    Ok(a.as_array().shape().iter().product())
    """


if __name__ == "__main__":
    print(array_nelems(np.empty([2, 3, 5, 7], dtype=np.int64)))
```

## Agent skill

xenoform-rs ships a `SKILL.md` for AI coding agents (e.g. Claude Code) covering the `@rust`
decorator, the type-translation tables below, and common gotchas, so an agent doesn't need this
whole README in context to write correct `@rust`-decorated code.

Install it into a project as a symlink to the version installed in the current environment:

```sh
uv run xenoform-rs-skill --install [PATH]  # default PATH: .agents
uv run xenoform-rs-skill --remove [PATH]   # default PATH: .agents
```

(Or, without `uv`, activate the virtualenv `xenoform-rs` is installed in and drop the `uv run`
prefix — `xenoform-rs-skill` is a normal console-script entry point, so it's only on `PATH` while
that environment is active.)

This creates (or removes) `PATH/skills/xenoform-rs`, symlinked to the skill bundled inside the
installed `xenoform-rs` package, so it always matches the version in use.

## The `@rust` decorator factory parameters

name | type | default | description
---- | ---- | ------- | -----------
`py` | `bool` | `True` | Pass the python context as the first argument. Necessary when (e.g.) creating python objects
`dependencies` | `list[str] \| None` | `None` | Rust package dependencies, the `rust_dependency` convenience function can be used to specify dependency parameters, e.g. `dependencies=[rust_dependency("rayon", version="1.12")]`. For numpy, use `NUMPY_CRATE` (see [`pyo3` version](#pyo3-version))
`modules` | `list[Path \| str] \| None` | `None` | Sources for additional modules
`imports` | `list[str] \| None` | `None` | Additional imports, e.g. `imports=["numpy::{PyArray2, PyArrayMethods, PyReadonlyArray2}"]`
`module_name` | `str \| None` | `None` | Override the default one-to-one mapping between python files and rust modules, e.g. when the python source file is a reserved rust keyword
`profile` | `dict[str, str] \| None` | `None` | Overrides to (release mode) [profile](https://doc.rust-lang.org/cargo/reference/profiles.html), e.g. optimisation level, strip symbols, etc.
`edition` | `str` | `"2024"` | The rust edition
`help` | `str \| None` | `None` | Docstring for the function
`constants` | `list[str] \| None` | `None` | Names of python variables to define as module-level rust constants, optionally with a rust type, e.g. `constants=["MAGIC_NUMBER", "BIG: u64"]`. See [Constants](#constants)
`link_search` | `list[Path \| str] \| None` | `None` | Directories to search for external libraries. Relative paths are relative to the working directory. See [Linking to external libraries](#linking-to-external-libraries)
`link_libs` | `list[str] \| None` | `None` | External libraries to link, in rustc's [`-l`](https://doc.rust-lang.org/rustc/command-line-arguments.html#-l-link-the-generated-crate-to-a-native-library) form, e.g. `"static=foo"` or `"dylib=foo"`
`link_args` | `list[str] \| None` | `None` | Raw arguments for the linker, e.g. `"-Wl,-rpath,/opt/foo/lib"`

## Performance

Rust can offer very significant performance enhancements over python, especially where *vectorised* &ast; operations are not available, but even when they are.

> &ast; "vectorisation" in this sense means implementing loops in compiled - rather than interpreted - code. In fact, the compiler also has various optimisations available to it including but by no means limited to "true" vectorisation (meaning hardware SIMD instructions).

The first example deals with an operation on a pandas Series that must be done sequentially, and the second shows that significant performance gains can be had even when a vectorised python implementation is available. Running these examples requires the "examples" optional dependencies (and of course [rust](https://rust-lang.org/tools/install/)):

```sh
uv add xenoform-rs --extra examples  # or pip install xenoform-rs[examples]
```

### Loop

This is a Rust vs python comparison of a non-vectorisable sequential operation on a `pd.Series`. First a python
implementation...

```py
def calc_balances_py(data: pd.Series, rate: float) -> pd.Series:
    """Cannot vectorise, since each value is dependent on the previous value"""
    result = pd.Series(index=data.index)
    # Directly access the underlying numpy array for performance. pandas>=3 returns a read only array, so make it writeable
    result_np = result.to_numpy()
    result_np.flags.writeable = True
    current_value = 0.0
    for i, value in data.items():
        current_value = (current_value + value) * (1 - rate)
        result_np[i] = current_value
    return result
```

...and the equivalent rust implementation. Note that pyo3/rust knows nothing about pandas, but can still work with
such objects via their python API:

```py
@rust(
    dependencies=[NUMPY_CRATE],
    imports=["numpy::{PyArray1, PyArrayMethods}", "pyo3::types::{PyDict, PyAnyMethods}"],
    module_name="loop_rs",  # override as "loop" is a rust keyword
    profile={"strip": "symbols"},
)
def calc_balances_rust(
    data: Annotated[pd.Series, "&Bound<'py, PyAny>"], rate: float
) -> Annotated[pd.Series, "Bound<'py, PyAny>"]:  # ty: ignore[empty-body]
    """
```

```rs
    // extract numpy arrays from the series. Note input is i64, output is f64
    let data_obj = data.call_method0("to_numpy")?;
    let data_np: &Bound<'py, PyArray1<i64>> = data_obj.cast()?;
    let n = data_np.len()?;

    // use the pattern from the numpy documentation
    let result_np = unsafe {
        let r = PyArray1::<f64>::zeros(py, [n], false);
        let mut current_value = 0.0;

        for i in 0..n {
            current_value = (current_value + *data_np.uget([i]) as f64) * (1.0 - rate);
            *r.uget_mut([i]) = current_value;
        }
        r
    };

    // Construct a pd.Series with the same index as the input
    let pd = py.import("pandas")?;
    let kwargs = PyDict::new(py);
    kwargs.set_item("index", data.getattr("index")?)?;
    pd.getattr("Series")?.call((result_np,), Some(&kwargs))
```

```py
    """
```

Performance comparison:

N | py (ms) | rust (ms) | speedup
-:|--------:|----------:|-----------:
1000 | 0.5 | 1.2 | -60%
10000 | 2.0 | 0.1 | 2235%
100000 | 18.7 | 0.5 | 3654%
1000000 | 192.8 | 2.7 | 7131%
10000000 | 1894.8 | 22.8 | 8214%

Full code is in [examples/loop.py](examples/loop.py).

### Distance Matrix

In this example we compute a distance matrix between $N$ points in $D$ dimensions. An efficient `numpy` implementation
could be:

```py
def calc_dist_matrix_py(p: npt.NDArray[np.float64]) -> npt.NDArray[np.float64]:
    "Compute distance matrix from points, using numpy"
    return np.sqrt(((p[:, np.newaxis, :] - p[np.newaxis, :, :]) ** 2).sum(axis=2))
```

bearing in mind there is some redundancy here as the resulting matrix is symmetric; however vectorisation with
redundancy will always win the tradeoff against loops with no redundancy. But a rust implementation is significantly
faster, and here we go a step further and parallelise it with [`rayon`](https://crates.io/crates/rayon). The matrix is
filled one row per parallel task: `par_chunks_mut(n)` hands each task a disjoint mutable row, so the writes are
race-free without any `unsafe` and without threads mirroring each other's cells. This computes the full matrix rather
than exploiting symmetry, but the embarrassingly parallel scaling more than pays for the extra arithmetic:

```py
@rust(
    dependencies=[
        NUMPY_CRATE,
        rust_dependency("rayon", version="1.12"),
    ],
    imports=[
        "numpy::{PyArray1, PyArray2, PyArrayMethods, PyReadonlyArray2}",
        "rayon::prelude::*",
    ],
    profile={"strip": "symbols"},
)
def calc_dist_matrix_rust(
    points: Annotated[npt.NDArray[np.float64], "PyReadonlyArray2<f64>"],
) -> Annotated[npt.NDArray[np.float64], "Bound<'py, PyArray2<f64>>"]:
    """
```

```rs
    let points = points.as_array();
    let shape = points.shape();
    let (n, d) = (shape[0], shape[1]);

    // fill a plain Vec in parallel: each row is a disjoint chunk, so there are no races
    // and no need to mirror the upper triangle across threads.
    let mut data = vec![0.0f64; n * n];
    data.par_chunks_mut(n).enumerate().for_each(|(i, row)| {
        for j in 0..n {
            let mut sum = 0.0;
            for k in 0..d {
                let diff = points[[i, k]] - points[[j, k]];
                sum += diff * diff;
            }
            row[j] = sum.sqrt();
        }
    });

    let result = PyArray1::from_vec(py, data).reshape([n, n])?;
    Ok(result)
```

```py
    """
```

N | py (ms) | rust (ms) | speedup
-:|--------:|----------:|-----------:
100 | 0.7 | 0.4 | 98%
300 | 7.4 | 0.4 | 1580%
1000 | 41.9 | 1.1 | 3600%
3000 | 319.1 | 6.8 | 4608%
10000 | 3954.3 | 69.8 | 5567%

Full code is in [examples/distance_matrix.py](examples/distance_matrix.py).

### Monte Carlo simulation

This example compares optimised parallel Monte Carlo simulations pricing an arithmetic-average Asian call option - a tight RNG loop over `n_paths × n_steps` iterations - comparing multi-core python/numpy against multi-core rust. It also shows how to use third-party crates (`rand`, `rand_distr`, `rayon`) and how `rayon` parallelises pure-rust computation across all cores - independently of the python interpreter, so it works even on GIL-enabled builds.

The python baseline is numpy at its best: vectorised, in-place, and sharded across a thread pool. Even so it has
two handicaps rust doesn't. Vectorisation means materialising the whole `(n_paths, n_steps)` matrix - 2GB at a
million paths - so the threads compete for memory bandwidth, and scaling plateaus well short of the core count.
And because numpy ufuncs are single-threaded, the multi-core version needs manual sharding with independent
deterministic RNG streams per shard via `SeedSequence.spawn`:

```py
def _payoff_sum_np(
    s0: float, k: float, r: float, sigma: float, t: float, n_steps: int, n_paths: int, rng: np.random.Generator
) -> float:
    "Sum of Asian call payoffs over n_paths simulated paths (in-place, to peak at one (n_paths, n_steps) matrix)"
    dt = t / n_steps
    drift = (r - 0.5 * sigma * sigma) * dt
    vol = sigma * math.sqrt(dt)
    z = rng.standard_normal((n_paths, n_steps))
    z *= vol
    z += drift
    np.cumsum(z, axis=1, out=z)
    np.exp(z, out=z)
    return float(np.maximum(s0 * z.mean(axis=1) - k, 0.0).sum())


def price_asian_option_np_threads(
    s0: float, k: float, r: float, sigma: float, t: float, n_steps: int, n_paths: int, seed: int
) -> float:
    "Shard the paths across a thread pool, each with an independent RNG stream"
    counts = [n_paths // N_THREADS + (i < n_paths % N_THREADS) for i in range(N_THREADS)]
    rngs = [np.random.default_rng(s) for s in np.random.SeedSequence(seed).spawn(N_THREADS)]
    with ThreadPoolExecutor(max_workers=N_THREADS) as ex:
        sums = ex.map(lambda n, rng: _payoff_sum_np(s0, k, r, sigma, t, n_steps, n, rng), counts, rngs)
    return math.exp(-r * t) * sum(sums) / n_paths
```

The rust implementation, by contrast, holds each path in a register, allocates nothing, and parallelises with a
one-line `rayon` change (`into_par_iter`):

```py
@rust(
    py=False,
    dependencies=[
        rust_dependency("rand", version="0.9", features=["small_rng"]),
        rust_dependency("rand_distr", version="0.5"),
        rust_dependency("rayon", version="1.12"),
    ],
    imports=[
        "rand::{Rng, SeedableRng}",
        "rand::rngs::SmallRng",
        "rand_distr::StandardNormal",
        "rayon::prelude::*",
    ],
    profile={"strip": "symbols"},
)
def price_asian_option_rayon(
    s0: float,
    k: float,
    r: float,
    sigma: float,
    t: float,
    n_steps: Annotated[int, "usize"],
    n_paths: Annotated[int, "usize"],
    seed: Annotated[int, "u64"],
) -> float:
    """
```

```rs
    let dt = t / n_steps as f64;
    let drift = (r - 0.5 * sigma * sigma) * dt;
    let vol = sigma * dt.sqrt();
    // one independently-seeded RNG per path keeps the result deterministic regardless of scheduling
    let payoff_sum: f64 = (0..n_paths)
        .into_par_iter()
        .map(|i| {
            let mut rng = SmallRng::seed_from_u64(seed.wrapping_add(i as u64));
            let mut s = s0;
            let mut total = 0.0;
            for _ in 0..n_steps {
                let z: f64 = rng.sample(StandardNormal);
                s *= (drift + vol * z).exp();
                total += s;
            }
            (total / n_steps as f64 - k).max(0.0)
        })
        .sum();
    Ok((-r * t).exp() * payoff_sum / n_paths as f64)
```

```py
    """
```

Performance comparison (daily steps over one year, i.e. 252 steps per path, python 3.13 on 22 cores):

N | numpy+threads (ms) | rust+rayon (ms) | speedup
-:|--------:|--------:|--------:
100000 | 60.6 | 23.1 | 162%
300000 | 174.7 | 67.7 | 158%
1000000 | 545.9 | 227.7 | 140%

Peak memory tells a starker story than wall-clock time. Both implementations share the same ~49MB
baseline (interpreter + numpy + xenoform_rs import); measured from there, one grows linearly with
`n_paths` and the other barely moves (linux, python 3.13):

N | numpy+threads (MB) | rust+rayon (MB)
-:|--------:|--------:
100000 | 241.2 | 49.5
300000 | 625.1 | 49.8
1000000 | 1972.3 | 50.1

`rust+rayon`'s peak never rises meaningfully above the baseline - each path lives in a register, and
the only heap growth left is rayon's fixed per-thread stacks. `numpy+threads` grows in lock-step with
`n_paths × n_steps × 8 bytes`, because the vectorised implementation must materialise the whole matrix
(see above) - ~39x more memory than rust at a million paths. Peak RSS was read via
`resource.getrusage(RUSAGE_SELF).ru_maxrss` (KiB on linux, bytes on macOS), each implementation
measured in its own fresh subprocess: `ru_maxrss` is a process-lifetime high-water mark that never
decreases, so profiling both variants in one process would leak whichever ran first (typically
numpy's ~2GB) into the second implementation's reading. This was a one-off local measurement, not a
script wired into the example or CI.

**Why free-threading (`3.14t`) barely changes the performance numbers** - a result that surprises people expecting the
free-threaded build to be the enabler here. Free-threading only helps when the GIL is what stops threads running
in parallel, and for this workload it never was:

- The rust loop touches no python objects, so rayon's worker threads never need the GIL and its parallelism was never
  GIL-limited. (The calling thread does hold the GIL throughout, blocking any other python threads. See
  [The GIL](#the-gil).)
- numpy releases the GIL *inside* each large array operation (`standard_normal`, `cumsum`, `exp`, `mean`), holding
  it only for the negligible glue between them - so its thread pool already gets real parallelism on a plain
  GIL-enabled interpreter. You can watch all cores light up on 3.13.

So the GIL wasn't limiting the parallelism on either side, and removing it entirely (`3.14t`) leaves nothing to gain.
Free-threading *would* matter for a **pure-python** threaded loop, which cannot release the GIL - but the moment
the baseline is numpy rather than pure python, that advantage evaporates.

Both implementations are also reproducible: the result never depends on thread scheduling, because each path's
(or shard's) random draws are pinned by its index, not by which thread happens to compute it.

Full code is in [examples/monte_carlo.py](examples/monte_carlo.py).

### Levenshtein distance

This example computes the edit distance from a query word to every word in a wordlist, using the classic
Wagner-Fischer dynamic-programming recurrence. Unlike the numeric examples above, there's no vectorised numpy
alternative here - the recurrence is over strings, one character comparison at a time - so this compares plain
python against inline rust, and shows the win isn't limited to numeric code:

```py
def levenshtein_py(a: str, b: str) -> int:
    "Wagner-Fischer edit distance: O(len(a) * len(b)) time, O(min(len(a), len(b))) space via a rolling row"
    if len(a) < len(b):
        a, b = b, a
    prev = list(range(len(b) + 1))
    for i, ca in enumerate(a, 1):
        curr = [i] + [0] * len(b)
        for j, cb in enumerate(b, 1):
            cost = 0 if ca == cb else 1
            curr[j] = min(curr[j - 1] + 1, prev[j] + 1, prev[j - 1] + cost)
        prev = curr
    return prev[-1]


def levenshtein_distances_py(query: str, wordlist: list[str]) -> list[int]:
    "Edit distance from query to every word in wordlist"
    return [levenshtein_py(query, w) for w in wordlist]
```

The rust version is the same algorithm, one word at a time. It also demonstrates two ends of the default type
mapping: `list[str]` and the return type `list[int]` translate to `Vec<String>`/`Vec<i32>` with no annotation
needed, while `query` is overridden to `&str` (via `Annotated`) to borrow rather than clone the one string
compared against every word:

```py
@rust(py=False, profile={"strip": "symbols"})
def levenshtein_distances_rust(
    query: Annotated[str, "&str"], wordlist: list[str]
) -> list[int]:
    """
```

```rs
    let qb = query.as_bytes();
    Ok(wordlist
        .iter()
        .map(|w| {
            let wb = w.as_bytes();
            let (long, short) = if qb.len() >= wb.len() { (qb, wb) } else { (wb, qb) };
            let mut prev: Vec<usize> = (0..=short.len()).collect();
            for (i, &lc) in long.iter().enumerate() {
                let mut curr = vec![0usize; short.len() + 1];
                curr[0] = i + 1;
                for (j, &sc) in short.iter().enumerate() {
                    let cost = usize::from(lc != sc);
                    curr[j + 1] = (curr[j] + 1).min(prev[j + 1] + 1).min(prev[j] + cost);
                }
                prev = curr;
            }
            prev[short.len()] as i32
        })
        .collect())
```

```py
    """
```

Performance comparison (synthetic lowercase wordlist, word lengths 3-12, python 3.14):

N | py (ms) | rust (ms) | speedup
-:|--------:|----------:|-----------:
1000 | 7.0 | 0.3 | 2570%
10000 | 68.2 | 2.3 | 2808%
100000 | 672.3 | 22.6 | 2872%
1000000 | 6867.8 | 235.9 | 2811%

Both allocate a fresh DP row per character of the longer string in each comparison - the rust version isn't
hand-optimised beyond the python baseline's own allocation pattern, so the ~29x speedup is purely the win from
running the same algorithm compiled rather than interpreted, not from a smarter algorithm or less allocation.

Full code is in [examples/levenshtein.py](examples/levenshtein.py).

## Type Translations

### Default mapping

Basic Python types are recursively mapped to rust types, like so:

Python | rust
------ | ---
`None` | `()`
`int` | `i32`
`np.int8` / `np.int16` / `np.int32` / `np.int64` | `i8` / `i16` / `i32` / `i64`
`np.uint8` / `np.uint16` / `np.uint32` / `np.uint64` | `u8` / `u16` / `u32` / `u64`
`bool` | `bool`
`float` | `f64`
`np.float32` | `f32`
`np.float64` | `f64`
`complex` | `&Bound<'py, PyComplex>`
`np.complex128` | `&Bound<'py, PyComplex>`
`str` | `String`
`np.ndarray` / `npt.NDArray` | `PyReadonlyArrayDyn`
`bytes` | `&'py [u8]`
`bytearray` | `&Bound<'py, PyByteArray>`
`list` | `Vec`
`set` | `HashSet`
`frozenset` | `HashSet`
`dict` | `HashMap`
`tuple` | `(...)`
`slice` | `&Bound<'py, PySlice>`
`Any` | `&Bound<'py, PyAny>`
`Self` | `&Bound<'py, PyAny>`
`type` | `&Bound<'py, PyType>`
`*args` | `&Bound<'py, PyTuple>`
`**kwargs` | `Option<&Bound<'py, PyDict>>`
`T \| None` | `Option<T>`
`Callable` | `&Bound<'py, PyCFunction>`
`...` | `&Bound<'py, PyEllipsis>`
`datetime` | `jiff::Zoned`
`timedelta` | `jiff::SignedDuration`
`date` | `jiff::civil::Date`
`time` | `jiff::civil::Time`
`tzinfo` | `jiff::tz::TimeZone`

Thus, `dict[str, list[float]]` becomes - by default - `HashMap<String, Vec<f64>>`.

To modify an argument in place:

- `dict`, `list` and `set` are copied by default, so override to the corresponding pyo3 type, e.g.
`Annotated[list[int], "&Bound<'py, PyList>"]`.
- `bytearray` needs no override: the default mapping refers to the original object, whose contents can be modified with
the `unsafe` method `as_bytes_mut`. See [test_inplace.py](src/test/test_inplace.py) for this and the types above.
- `npt.NDArray` maps to a read-only view by default. Override to `&Bound<'py, PyArray1<f64>>` (or similar) and use
`try_readwrite`, which raises a `TypeError` if the array is read-only, e.g. from pandas copy-on-write. Avoid the
`unsafe` method `as_array_mut` on the array itself, which writes to read-only arrays without any error.

```py
@rust(py=False, dependencies=[NUMPY_CRATE], imports=["numpy::{PyArray1, PyArrayMethods}"])
def double(a: Annotated[npt.NDArray[np.float64], "&Bound<'py, PyArray1<f64>>"]) -> None:
    """
    let mut a = a.try_readwrite()?;
    a.as_array_mut().mapv_inplace(|x| x * 2.0);
    Ok(())
    """
```

The defaults can be overridden if necessary using the `Annotated` type, e.g.:

```py
@rust(py=False)
def fibonacci(n: Annotated[int, "u64"]) -> Annotated[int, "u64"]: ...
```

Note:

- return types are wrapped in `PyResult<>` allowing for exceptions to be raised via `Err(...)`. See e.g.
[test_slice.py](src/test/test_slice.py)
- any `&Bound<...>` pyo3 type in the return value (even overridden) will have the reference stripped.

## Callable Types

Passing and returning functions to and from rust is supported, and they can be used interchangeably with python functions
and lambdas.

Annotate types using `Callable[...]` - this gets mapped to `Bound<'py, PyCFunction>`. When returning functions, note that pyo3's `PyCFunction` type does not intrinsically contain information about the function's argument and return types.

For function arguments, the default mapping (to `Bound<'py, PyCFunction>`) does not support python functions/lambdas.
For this reason, use the generic override `&Bound<'py, PyAny>` (`PyAnyMethods` implement the call... traits). This
example will work with both python and rust functions:

```py
@rust(py=False)
def use_modulo(func: Annotated[Callable[[int], int], "&Bound<'py, PyAny>"], i: int) -> int:
    """
    func.call1((i,))?.extract::<i32>()
    """
```

See the examples in [test_callable.py](src/test/test_callable.py) for more detail.

## Constants

Python variables, where the intent is immutability, can be made available to rust code by naming them in the `constants`
parameter. Each one becomes a module-level `const` item, with the same name, in the extension module:

```py
MAGIC_NUMBER = 19937


@rust(py=False, constants=["MAGIC_NUMBER"])
def f(n: int) -> int:
    """
    Ok(n + MAGIC_NUMBER)
    """
```

generates `const MAGIC_NUMBER: i32 = 19937;`. By default the rust type is translated from the type of the value, using
the same [mapping](#default-mapping) as arguments. To override to a different rust type, add it using rust syntax.
Values imported from other modules can be used. If they're not used by any python code, directives to prevent
a linter from removing the import may be needed:

```py
# BIG = 2**40
from .config import BIG  # noqa: F401

SCALE = 0.5
PRIMES = [2, 3, 5]


@rust(py=False, constants=["BIG: u64", "SCALE", "PRIMES: [i32; 3]"])
def g() -> None: ...
```

generates

```rust
const BIG: u64 = 1099511627776;
const PRIMES: [i32; 3] = [2, 3, 5];
const SCALE: f64 = 0.5;
```

Names are looked up where the decorator is applied: local variables first (including a class body, for methods), then
module-level and imported names. A name that isn't found raises `RustConfigError`.

Note:

- an `Annotated` annotation on the python variable is **not** used to type a constant, because it belongs to the
module that declares the variable and is lost when the constant is imported. Put the type in the entry instead.
- `str` translates to `&str` rather than `String`, which can't be constructed in a constant.
- the rust name is always the python name. To use a computed value, assign it to a variable first.
- a variable from an *enclosing* function is only found if the scope the decorator is applied in also uses it (python
only passes on the variables a nested function needs).
- constants are module-level, so a constant declared by one function is visible to all functions in the same
extension module. Declaring the same constant identically in several functions is fine, but declaring it with
different values is a compilation error (E0428).
- the mechanism is *only intended for immutable values*: the value is captured when the function is decorated, any
subsequent mutation will not be reflected in rust code.

## Linking to external libraries

Functions can call into prebuilt libraries through rust's FFI. Give the directories to search with `link_search`, and
the libraries to link with `link_libs`. They're passed to rustc (as `-L` and `-l`) with `cargo rustc`, so they only
affect the module's own crate, not its dependencies. They're recorded in a comment at the top of the module's
`Cargo.toml`, and the full command is the first line of its `build.log`.

```py
@rust(py=False, link_search=["src/test"], link_libs=["static=static"])
def fibonacci(n: Annotated[int, "u64"]) -> Annotated[int, "u64"]:
    """
    unsafe extern "C" {
        fn fibonacci(n: u64) -> u64;
    }
    Ok(unsafe { fibonacci(n) })
    """
```

Settings from every function in a module are combined, in the order the functions are defined: the linker searches
paths, and resolves static libraries, in order.

- **static libraries** are copied into the module, so nothing needs to be found at runtime. On linux and macOS they
must be compiled as position-independent code (`-fPIC`), as the module is itself a shared library.
- **shared libraries** must also be found by the loader when the module is imported. Add an rpath with
`link_args=["-Wl,-rpath,<absolute dir>"]` (as in [test_external_shared.py](src/test/test_external_shared.py)), or use
`LD_LIBRARY_PATH`/`DYLD_LIBRARY_PATH`. On windows, add the DLL's directory with `os.add_dll_directory` before the first call.

The module's hash covers the link settings, but not the libraries themselves: after rebuilding a library, delete the
module's folder in `ext/` to force a rebuild. (A shared library that keeps the same interface doesn't need this.)

## Configuration

### `pyo3` version

The `pyo3` version can be overridden with the environment variable `XENOFORM_RS_PYO3_VERSION`. The default - and only supported version - is currently 0.30. Using a different version is not guaranteed to work, and may require overrides for all argument and return types.

The `numpy` crate must be at the same minor version as pyo3: cargo can't link two pyo3 versions into one module. Use
`NUMPY_CRATE` rather than pinning numpy yourself, as it follows the pyo3 version (including an override). Code written
for xenoform-rs 0.1.x with `rust_dependency("numpy", version="0.29")` fails to build under 0.2, which uses pyo3 0.30;
replace it with `NUMPY_CRATE`.

### Location of Extension Modules

By default, compiled modules are placed in an `ext` subdirectory of your project's root. If this location is unsuitable,
it can be overridden using the environment variable `XENOFORM_RS_EXTMODULE_ROOT`. NB avoid using characters in paths
(e.g. space, hyphen) that would not be valid in a python module name.

### Verbose logging

Setting the environment variable `XENOFORM_RS_VERBOSE` (to any value, including empty, e.g.
`XENOFORM_RS_VERBOSE=`) turns on INFO-level logging of the compile/check/import steps, with timings. This
configures xenoform-rs's own logger only - it never touches `logging.basicConfig`/the root logger, so it
won't interfere with a host application's own logging setup.

### Free-threaded Interpreter

By default, if the interpreter is free-threaded, extension modules will be built without the GIL. This requires the extension code to be threadsafe. To disable free-threading, set the environment variable `XENOFORM_RS_DISABLE_FT` to any non-empty value.

### The GIL

On a GIL-enabled interpreter, a compiled function holds the GIL while it runs, so other python threads are blocked until
it returns. `py=False` doesn't change this, it only omits the `py` argument. To let other threads run during a long
computation that doesn't touch python objects, use the default `py=True` and wrap the computation in `py.detach`:

```py
@rust()
def sum_of_squares(v: list[float]) -> float:
    """
    Ok(py.detach(|| v.iter().map(|x| x * x).sum()))
    """
```

Threads started by rust, e.g. by rayon, don't need the GIL unless they use python objects.

### Build Timeout

The build command times out by default after 300s. This can be adjusted if necessary, due to heavy rust dependencies, by setting `XENOFORM_RS_BUILD_TIMEOUT` (in seconds, and positive). A build that times out raises a `CompilationError`.

## Notebooks

In a Jupyter notebook:

- **`@rust` functions defined in a cell need a `module_name` override**, e.g.
  `@rust(py=False, module_name="nb")`. By default the module is named after the file the function is defined in,
  and Jupyter's temporary cell files don't have valid module names.
- **Running the cell that defines a `@rust` function only registers it.** Nothing is compiled until a cell calls
  one of the module's functions. Then all the functions registered in the module so far are compiled together, and
  any compile error appears in the output of the *calling* cell.
- **Changes to `@rust` functions aren't picked up until the kernel is restarted.** This applies to editing or
  adding functions, whether they're in a cell or in a `.py` file the notebook imports (`%autoreload` doesn't help).
  A Python process can't unload a compiled module. After a restart, only modules whose source has changed are
  recompiled.

## Type checkers

The body of a `@rust` function is only a docstring, so a type checker sees a function that returns `None`, whatever its
return annotation. [ty](https://docs.astral.sh/ty/) reports this as
`invalid-implicit-return-in-function-with-stub-body` (formerly `empty-body`, which still works in ignore comments).
Either add `# ty: ignore[empty-body]` to each function or, if there are many, turn the rule off in `pyproject.toml` for
the files that contain them:

```toml
[[tool.ty.overrides]]
include = ["src/my_package/fast.py"]

[tool.ty.overrides.rules]
invalid-implicit-return-in-function-with-stub-body = "ignore"
```

## Troubleshooting

The generated module source code is written to `src/lib.rs` in a module-specific folder (e.g. `ext/my_module_ext`).
Cargo build output is redirected to `build.log` in that folder. All modules share one cargo target directory,
`ext/target/<abi-tag>/`, so dependencies such as pyo3 are compiled once rather than once per module; the actual
binary will be found in its `release` subfolder. The module folder also holds a `<abi-tag>.checksum` file for each
interpreter the module has been built with, containing the hash of the sources that interpreter's binary was built
from. A module is rebuilt whenever that hash doesn't match its current sources, or the checksum file is missing, so
deleting the module folder forces a rebuild. Checking an up-to-date module reads only its binary and checksum file,
and writes nothing. Modules built by xenoform-rs 0.1.6 or earlier have their own `target` subfolder (e.g.
`ext/my_module_ext/target`), which is no longer used and can safely be deleted, and no checksum file, so they are
rebuilt once.

If the Rust code fails to compile, a `CompilationError` is raised (on first call of the function) containing
rustc's error message. One mistake often causes several errors, so only those for which rustc suggests a fix are
shown - or, if there are none, the first. Messages are shortened to omit notes that refer to code outside the module
(e.g. the standard library) and long lists of hints (e.g. every type that implements a trait). The full output is in
`build.log`, and all the errors are also available programmatically as `RustDiagnostic` objects:

```py
from xenoform_rs import CompilationError

try:
    add_str(1)
except CompilationError as e:
    for d in e.diagnostics:
        print(d.code, d.message, f"{d.file}:{d.line}")  # e.g. E0277 cannot add `&str` to `i32` src/lib.rs:19
```

Line numbers refer to the generated `src/lib.rs`. Errors that occur before rustc runs (e.g. an invalid `profile`
or `edition` in `Cargo.toml`) are included in the exception message, but `diagnostics` will be empty.

If the build succeeds but rustc reports warnings (e.g. an unused variable, or an unnecessary `mut`), each is issued as
a `RustWarning` (a `UserWarning` subclass), shortened in the same way and attributed to the call that triggered the
build. The `RustDiagnostic` is available as its `diagnostic` attribute. Warnings are only issued when the module is
(re)built, not when an up-to-date module is reused. Use Python's warning filters to silence them or, e.g. in CI, to
turn them into errors:

```py
import warnings
from xenoform_rs import RustWarning

warnings.simplefilter("error", RustWarning)
```

or in pytest config, `filterwarnings = ["error::xenoform_rs.RustWarning"]`. On the command line, Python won't import
`xenoform_rs` to resolve `-W`/`PYTHONWARNINGS` categories, so match on the message instead:
`PYTHONWARNINGS="error:rustc warning"`.

Setting `XENOFORM_RS_VERBOSE=1` logs the steps taken, with timings, e.g.:

```txt
$ uv run examples/loop.py
15:29:57.900 INFO     registering loop_rs_ext.loop_rs.calc_balances_rust (in ext)
15:29:57.912 INFO     module is up-to-date (bee0c8a648a48f2370a22b667fc5a036a3beafef4abc13261c894fdc605a1343)
15:29:57.912 INFO     imported compiled module loop_rs_ext.loop_rs
15:29:57.912 INFO     redirected calc_balances_rust to compiled function loop_rs_ext.loop_rs._calc_balances_rust
```
