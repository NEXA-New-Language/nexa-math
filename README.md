# math

Small, dependency-free math helpers for [NEXA](https://github.com/NEXA-New-Language):
absolute value / min / max / clamp, gcd / lcm, integer and Float powers,
factorial, primality, array aggregates, and a Float square root.

Every action is prefixed with `math_` because imported action names share
one global namespace in NEXA — the prefix keeps this package from colliding
with your own actions or other packages.

## Usage

Add the package to your project, then import it by name:

```sh
nexa add math
```

```nexa
import math

print(math_abs(-3))            // 3
print(math_clamp(15, 0, 10))   // 10
print(math_gcd(12, 18))        // 6
print(math_sum([1, 2, 3, 4]))  // 10
print(math_sqrt(2.0))          // 1.4142135623730949
```

`nexa add math` records the dependency in your `nexa.toml`; `import math`
pulls in this package's entry file (`src/main.nexa`). There is no
namespacing syntax — after the import you call the `math_`-prefixed actions
directly, as above.

## API

`Int`/`Float` pairs are overloads: NEXA infers the parameter types from
each overload's body, and your call resolves to the matching one. Passing
mixed types (e.g. `math_min(1, 2.5)`) is a compile error — NEXA has no
implicit Int ↔ Float conversion.

### Scalar helpers

| Action | Returns | Notes |
| --- | --- | --- |
| `math_abs(a)` | same as `a` | `Int` and `Float` overloads |
| `math_min(a, b)` | same as inputs | `Int` and `Float` overloads |
| `math_max(a, b)` | same as inputs | `Int` and `Float` overloads |
| `math_clamp(x, lo, hi)` | same as inputs | Inclusive range; requires `lo <= hi` |
| `math_sign(a)` | `Int` | `-1`, `0`, or `1`; `Int` and `Float` overloads |

### Integer number theory

| Action | Returns | Notes |
| --- | --- | --- |
| `math_gcd(a, b)` | `Int` | Always `>= 0`; `math_gcd(0, 0)` is `0` |
| `math_lcm(a, b)` | `Int` | Always `>= 0`; `0` if either input is `0` |
| `math_pow_int(base, exp)` | `Int` | `exp >= 0`; `math_pow_int(0, 0)` is `1` |
| `math_factorial(n)` | `Int` | `0 <= n <= 20`; `math_factorial(0)` is `1` |
| `math_is_prime(n)` | `Bool` | `false` for everything below `2`; trial division, so very large `n` is slow |

### Array aggregates

| Action | Returns | Notes |
| --- | --- | --- |
| `math_sum(xs)` | `Int` | `[Int]`; empty array sums to `0` |
| `math_sum_float(xs)` | `Float` | `[Float]`; empty array sums to `0.0` |
| `math_min_of(xs)` | `Int` | Non-empty `[Int]` |
| `math_max_of(xs)` | `Int` | Non-empty `[Int]` |
| `math_average_float(xs)` | `Float` | Non-empty `[Float]` |

The Float variants carry a `_float` suffix because `[Int]` vs `[Float]`
overloads under one name do not resolve in NEXA today. There is no `[Int]`
average: NEXA has no Int → Float conversion and `Int / Int` truncates, so
an Int average could not be exact. Write Float literals (`[1.0, 2.0]`) and
use `math_average_float`.

### Float helpers

| Action | Returns | Notes |
| --- | --- | --- |
| `math_sqrt(x)` | `Float` | Newton iteration, ~1e-14 relative accuracy; `x >= 0.0` |
| `math_pow_float(base, exp)` | `Float` | `Int` exponent, negative allowed: `math_pow_float(2.0, -3)` is `0.125`; `math_pow_float(0.0, 0)` is `1.0` |
| `math_approx_equal(a, b, eps)` | `Bool` | `true` if `\|a - b\| <= eps`; use instead of `==` for computed Floats |

### Self-check

`math_self_check()` runs a smoke test over the whole API and returns
`true`. (Its call sites also pin the array actions' element types, which
NEXA infers from call sites — that is what lets this library pass
`nexa check` standalone, before any consumer imports it.)

## Failure behavior and honest limits

- **Invalid inputs abort.** Anything with no sensible result — negative
  factorial, `math_factorial(21)` and up (would overflow `Int`), negative
  exponent in `math_pow_int`, `math_sqrt` of a negative, `0.0` to a
  negative power, `math_min_of` / `math_max_of` / `math_average_float` of
  an empty array, `math_clamp` with `lo > hi`, negative `eps` — fails an
  `assert` and aborts the program. Nothing silently returns a made-up
  value like `0`. If you need recoverable errors, check the input before
  calling.
- **Overflow aborts.** `Int` arithmetic that overflows (e.g. a huge
  `math_lcm` or `math_pow_int` result) is a runtime error in NEXA, not a
  wraparound.
- **No trigonometry, logarithms, or Float exponent.** `math_pow_float`
  takes an `Int` exponent only; there is no `sin`/`cos`/`log`/`exp` yet.
  `math_sqrt` is the one irrational function, via Newton iteration.
- **No `[Int]` average and no array overloads**, for the language reasons
  above.
- **Empty array literals** can't be passed directly (`math_sum([])` does
  not infer an element type in NEXA yet). Build one from a dummy element:
  `var xs = [0]` then `remove_at(xs, 0)`.

## Development

```sh
nexa check   # type/syntax check of the library itself
nexa test    # assert-based tests in tests/test_math.nexa
```

Requires NEXA with language version 1.1 (developed and verified against
NEXA 1.6.0). No dependencies.

## License

MIT — see [LICENSE](LICENSE).
