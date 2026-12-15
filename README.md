# Pumice

Random numbers, sampling and unique identifiers for Cave: the xoshiro256**
and PCG32 generators, integers in a range without modulo bias, normal,
exponential and weighted draws, shuffling and sampling without replacement,
UUID versions 4 and 7, and random tokens. Seeded generators give the same
sequence on every machine; identifiers and tokens come from the operating
system's entropy source.

## Using it

Depend on the package by its source root in your application's
`quarry.manifest`:

```
entry:src/main.cave
dep:pumice=../pumice/src
```

and build with Quarry:

```sh
quarry build --compiler /path/to/cave --manifest my-app/quarry.manifest
```

Call the functions by their qualified names (`pumice::next_f64`). Import a
type to write its name or build one of its variants: `use pumice::Rng`,
`use pumice::RandError`. `match` arms need no import.

Pumice uses only the built-in modules `std` and `crypto`. It was developed
and tested with `cave 0.1.0-beta.1 (commit d50b35b9f8dd)`.

## Which functions are safe for secrets

Only the ones that read the operating system's entropy source
(`crypto::random_bytes`) on every call:

| Safe for secrets | Not for secrets |
|---|---|
| `uuid_v4`, `uuid_v7`, `token_hex`, `token_base62`, `random_id` | everything that takes an `Rng` or a `Pcg32`, including `uuid_v4_from_rng`, `uuid_v7_from_rng`, `random_id_from_rng`, `fill_bytes` |

An `Rng` from `rng_from_entropy` starts somewhere unpredictable, but
xoshiro256** is not a cryptographic generator: its state can be worked out
from a few outputs. Use it for simulations, games, tests, shuffles and
load balancing, not for keys, passwords or session tokens.

## Guide

### A generator and some values

```cave
use pumice::Rng

fn main() -> i32 {
    var rng = pumice::rng_from_seed(42)         // the same sequence every run

    match pumice::range(&mut rng, 1, 6) {       // a die: both ends included
        Ok(roll) => { print(roll) }             // 1
        Err(e) => { return 1 }                  // EmptyRange when lo > hi
    }
    match pumice::next_i64_below(&mut rng, 100) {
        Ok(n) => { print(n) }                   // 37, somewhere in 0..99
        Err(e) => { return 1 }                  // EmptyRange when n <= 0
    }
    print(pumice::next_f64(&mut rng))           // 0.6800434110281394, in [0, 1)
    print(pumice::next_bool(&mut rng))          // true
    print(pumice::chance(&mut rng, 0.25))       // false: true one time in four

    var buf: bytes = seq_new()
    pumice::fill_bytes(&mut rng, 16, &mut buf)  // 16 bytes appended
    print(len(buf))                             // 16
    return 0
}
```

`rng_from_seed(n)` expands `n` with SplitMix64, as the xoshiro authors
recommend, so every seed is usable and nearby seeds are unrelated.
`rng_from_entropy()` returns a generator seeded by the operating system, for
when each run should differ:

```cave
fn main() -> i32 {
    match pumice::rng_from_entropy() {
        Ok(seeded) => {
            var rng = seeded
            print(pumice::next_f64(&mut rng) < 1.0)     // true
            return 0
        }
        Err(e) => { return 1 }                  // Entropy(code): the OS source failed
    }
}
```

An `Rng` is a copyable struct of four `i64`. `let saved = rng` is a
snapshot; a function that should advance your generator takes `&mut Rng`.

Cave has no unsigned types. `next_u64` returns the `i64` with the same 64
bits (half the results are negative), and `next_u32` returns an `i64` in
0..4294967295.

### Independent streams

`jump` moves a generator 2^128 steps ahead. `fork` hands out the current
stream and jumps the original, so each call gives a generator that will not
overlap the others:

```cave
fn main() -> i32 {
    var root = pumice::rng_from_seed(7)
    var worker_a = pumice::fork(&mut root)
    var worker_b = pumice::fork(&mut root)
    let a = pumice::next_u64(&mut worker_a)
    let b = pumice::next_u64(&mut worker_b)
    print(a != b)                               // true
    return 0
}
```

### Normal, exponential and weighted draws

```cave
fn main() -> i32 {
    var rng = pumice::rng_from_seed(1)

    match pumice::normal(&mut rng, 100.0, 15.0) {       // mean, standard deviation
        Ok(x) => { print(x > 0.0) }                     // true
        Err(e) => { return 1 }                          // InvalidParameter
    }
    match pumice::exponential(&mut rng, 0.5) {          // rate: mean is 2.0
        Ok(wait) => { print(wait >= 0.0) }              // true
        Err(e) => { return 1 }
    }

    // One draw: index i with probability weights[i] / total.
    var weights: [f64] = seq_new()
    push(weights, 70.0)
    push(weights, 25.0)
    push(weights, 5.0)
    match pumice::weighted_index(&mut rng, &weights) {
        Ok(i) => { print(i) }                           // 0
        Err(e) => { return 1 }                          // InvalidWeights
    }

    // Many draws from the same weights: build the table once.
    match pumice::alias_new(&weights) {
        Ok(table) => {
            var first = 0
            for n in 0..1000 {
                match pumice::alias_sample(&mut rng, &table) {
                    Some(i) => {
                        if i == 0 {
                            first = first + 1
                        }
                    }
                    None => { }
                }
            }
            print(first > 600 && first < 800)           // true: about 700
        }
        Err(e) => { return 1 }
    }
    return 0
}
```

`weighted_index_i64` takes integer weights and is exact. `standard_normal`
and `standard_exponential` return a plain `f64`.

Cave's `std` has `sqrt` but no logarithm, so Pumice has its own `ln`
(public, since it is useful on its own). It is within 3 units in the last
place; see "Behaviour and limits".

### Shuffling and sampling

```cave
fn main() -> i32 {
    var rng = pumice::rng_from_seed(42)

    var names: [str] = seq_new()
    push(names, "ada")
    push(names, "grace")
    push(names, "edsger")
    push(names, "barbara")
    pumice::shuffle(&mut rng, &mut names)       // any element type, in place
    print(&names[0])                            // barbara

    match pumice::choose_index(&mut rng, len(names)) {
        Some(i) => { print(&names[i]) }         // one of them, uniformly
        None => { }                             // only for an empty sequence
    }

    // 3 distinct indices out of 0..9, in random order.
    let picked = pumice::sample_indices(&mut rng, 10, 3)
    print(len(picked))                          // 3
    return 0
}
```

To sample from a stream whose length you do not know, keep a reservoir.
After any number of items it holds a uniform sample of what it has seen:

```cave
use pumice::Reservoir

fn main() -> i32 {
    var rng = pumice::rng_from_seed(3)
    var sample: Reservoir<i64> = pumice::reservoir_new(5)
    for i in 0..10000 {
        pumice::reservoir_add(&mut rng, &mut sample, i as i64)
    }
    print(len(sample.items))                    // 5
    print(sample.seen)                          // 10000
    return 0
}
```

`reservoir_slot` is the same step without the container, for when the items
live somewhere else.

### UUIDs

```cave
use pumice::Uuid

fn main() -> i32 {
    match pumice::uuid_v4() {                   // random, from OS entropy
        Ok(id) => {
            let text = pumice::uuid_to_str(id)
            print(len(text))                    // 36
            print(pumice::uuid_version(id))     // 4
        }
        Err(e) => { return 1 }
    }

    let input = std::bytes_from_str("017F22E2-79B0-7CC3-98C4-DC0C0C07398F")
    match pumice::uuid_parse(&input) {          // either case, hyphens optional
        Ok(id) => {
            var out: bytes = seq_new()
            pumice::uuid_format(id, &mut out)   // canonical lower case
            print(&out)                         // 017f22e2-79b0-7cc3-98c4-dc0c0c07398f
            match pumice::uuid_timestamp_ms(id) {
                Some(ms) => { print(ms) }       // 1645557742000
                None => { }                     // not a version 7 UUID
            }
        }
        Err(e) => { return 1 }                  // InvalidLength(n) or InvalidByte(at)
    }
    return 0
}
```

A version 7 UUID starts with a millisecond timestamp, so the identifiers
sort by creation time. Cave has no wall clock, so you pass the time in (from
a request header, a database, a file's timestamp, an argument). Keep one
`Uuid7Gen` for the life of the program: it makes the UUIDs strictly
increasing even when many share a millisecond or the clock steps back.

```cave
fn main() -> i32 {
    var gen = pumice::uuid7_gen_new()
    let now_ms: i64 = 1645557742000             // Unix time in milliseconds
    var last = pumice::uuid_nil()
    for i in 0..3 {
        match pumice::uuid_v7(&mut gen, now_ms) {
            Ok(id) => {
                print(pumice::uuid_cmp(last, id))       // -1: each sorts after the last
                last = id
            }
            Err(e) => { return 1 }              // InvalidTimestamp or Entropy(code)
        }
    }
    return 0
}
```

A `Uuid` is a copyable struct of two `i64` (`hi` is bytes 0..7, `lo` bytes
8..15). Compare with `uuid_eq` and `uuid_cmp`, which orders as the text
and the bytes do.

### Tokens

```cave
fn main() -> i32 {
    match pumice::token_hex(16) {               // 16 random bytes as 32 hex digits
        Ok(t) => { print(len(t)) }              // 32
        Err(e) => { return 1 }
    }
    match pumice::token_base62(22) {            // 22 characters of 0-9 A-Z a-z
        Ok(t) => { print(len(t)) }              // 22
        Err(e) => { return 1 }
    }
    let alphabet = std::bytes_from_str("23456789abcdefghjkmnpqrstuvwxyz")
    match pumice::random_id(10, &alphabet) {    // your own alphabet, no bias
        Ok(id) => { print(len(id)) }            // 10
        Err(e) => { return 1 }                  // InvalidAlphabet, InvalidLength
    }
    return 0
}
```

`token_hex(n)` counts random bytes (the result is `2 * n` characters), as
`crypto::token_hex` and Python's `secrets.token_hex` do. `token_base62` and
`random_id` count output characters.

## API

Types: `Rng`, `Pcg32`, `AliasTable`, `Reservoir<T>`, `Uuid`, `Uuid7Gen`
(structs), `RandError`, `UuidError`, `UuidVariant` (enums).

### Generators

| Function | Does |
|---|---|
| `rng_from_seed(seed: i64) -> Rng` | A generator seeded from one integer through SplitMix64. |
| `rng_from_bytes(seed: &[u8]) -> Result<Rng, RandError>` | A generator whose state is 32 bytes, as four little-endian words. |
| `rng_from_entropy() -> Result<Rng, RandError>` | A generator seeded by the operating system. Still not for secrets. |
| `next_u64(rng: &mut Rng) -> i64` | 64 random bits, as an `i64` bit pattern. |
| `next_u32(rng: &mut Rng) -> i64` | 32 random bits, 0..4294967295. |
| `jump(rng: &mut Rng)` | Advance 2^128 steps. |
| `long_jump(rng: &mut Rng)` | Advance 2^192 steps. |
| `fork(rng: &mut Rng) -> Rng` | Return the current stream and jump `rng` past it. |
| `pcg32_new(initstate: i64, initseq: i64) -> Pcg32` | A PCG32 generator: a starting point and a stream number. |
| `pcg32_next_u32(g: &mut Pcg32) -> i64` | 32 random bits, 0..4294967295. |
| `pcg32_below(g: &mut Pcg32, bound: i64) -> Result<i64, RandError>` | A uniform integer in `0..bound-1`, `bound` in 1..2^32. |

### Values

| Function | Does |
|---|---|
| `next_i64_below(rng: &mut Rng, n: i64) -> Result<i64, RandError>` | A uniform integer in `0..n-1`, no modulo bias. |
| `range(rng: &mut Rng, lo: i64, hi: i64) -> Result<i64, RandError>` | A uniform integer in `lo..hi`, both ends included. |
| `next_f64(rng: &mut Rng) -> f64` | A uniform number in [0, 1) with 53 random bits. |
| `next_bool(rng: &mut Rng) -> bool` | A fair coin. |
| `chance(rng: &mut Rng, p: f64) -> bool` | `true` with probability `p`. |
| `fill_bytes(rng: &mut Rng, n: i32, out: &mut bytes)` | Append `n` random bytes. |

### Distributions

| Function | Does |
|---|---|
| `standard_normal(rng: &mut Rng) -> f64` | A normal sample with mean 0 and standard deviation 1. |
| `normal(rng: &mut Rng, mean: f64, sd: f64) -> Result<f64, RandError>` | A normal sample with the given mean and standard deviation. |
| `standard_exponential(rng: &mut Rng) -> f64` | An exponential sample with rate 1. |
| `exponential(rng: &mut Rng, rate: f64) -> Result<f64, RandError>` | An exponential sample with the given rate (mean `1 / rate`). |
| `weighted_index(rng: &mut Rng, weights: &[f64]) -> Result<i32, RandError>` | An index chosen in proportion to its weight; linear time. |
| `weighted_index_i64(rng: &mut Rng, weights: &[i64]) -> Result<i32, RandError>` | The same with integer weights, exact. |
| `alias_new(weights: &[f64]) -> Result<AliasTable, RandError>` | Build a table for repeated weighted draws; linear time. |
| `alias_sample(rng: &mut Rng, table: &AliasTable) -> Option<i32>` | Draw an index from a table in constant time. |
| `ln(x: f64) -> f64` | The natural logarithm. |

### Sequences

| Function | Does |
|---|---|
| `shuffle<T>(rng: &mut Rng, items: &mut [T])` | Shuffle in place (Fisher-Yates). |
| `choose_index(rng: &mut Rng, count: i32) -> Option<i32>` | A uniform index below `count`, `None` when `count <= 0`. |
| `sample_indices(rng: &mut Rng, n: i32, k: i32) -> [i32]` | `k` distinct indices below `n`, in random order. |
| `reservoir_new<T>(capacity: i32) -> Reservoir<T>` | An empty reservoir. |
| `reservoir_add<T>(rng: &mut Rng, r: &mut Reservoir<T>, item: T) -> bool` | Offer an item; `true` if it was kept. |
| `reservoir_slot(rng: &mut Rng, capacity: i32, seen: i64) -> i32` | The slot for stream item number `seen`, or -1 to pass it over. |

### UUIDs

| Function | Does |
|---|---|
| `uuid_v4() -> Result<Uuid, RandError>` | A random UUID from OS entropy. |
| `uuid_v4_from_rng(rng: &mut Rng) -> Uuid` | A reproducible version 4 UUID. Not for security. |
| `uuid7_gen_new() -> Uuid7Gen` | State for making ordered version 7 UUIDs. |
| `uuid_v7(gen: &mut Uuid7Gen, unix_ms: i64) -> Result<Uuid, RandError>` | A version 7 UUID for that time, random bits from OS entropy. |
| `uuid_v7_from_rng(gen: &mut Uuid7Gen, rng: &mut Rng, unix_ms: i64) -> Result<Uuid, RandError>` | The same with random bits from an `Rng`. Not for security. |
| `uuid_v7_from_parts(unix_ms: i64, rand_a: i32, rand_b: i64) -> Result<Uuid, RandError>` | A version 7 UUID from its three fields. |
| `uuid_nil() -> Uuid` | The all-zero UUID. |
| `uuid_max() -> Uuid` | The all-ones UUID. |
| `uuid_is_nil(u: Uuid) -> bool` | Whether `u` is the nil UUID. |
| `uuid_is_max(u: Uuid) -> bool` | Whether `u` is the max UUID. |
| `uuid_version(u: Uuid) -> i32` | The version field, 0..15. |
| `uuid_variant(u: Uuid) -> UuidVariant` | The variant field: `Ncs`, `Rfc`, `Microsoft` or `Future`. |
| `uuid_timestamp_ms(u: Uuid) -> Option<i64>` | The Unix milliseconds of a version 7 UUID. |
| `uuid_eq(a: Uuid, b: Uuid) -> bool` | Whether the two are equal. |
| `uuid_cmp(a: Uuid, b: Uuid) -> i32` | -1, 0 or 1, in byte (and text) order. |
| `uuid_format(u: Uuid, out: &mut bytes)` | Append the 36-byte lower-case text. |
| `uuid_to_str(u: Uuid) -> str` | The 36-character lower-case text. |
| `uuid_parse(text: &[u8]) -> Result<Uuid, UuidError>` | Parse 36 bytes with hyphens or 32 without, any case. |
| `uuid_append_bytes(u: Uuid, out: &mut bytes)` | Append the 16 bytes. |
| `uuid_from_bytes(b: &[u8]) -> Option<Uuid>` | The UUID of exactly 16 bytes. |

### Tokens

| Function | Does |
|---|---|
| `token_hex(n: i32) -> Result<str, RandError>` | `n` bytes of OS entropy as `2 * n` hex digits. |
| `token_base62(count: i32) -> Result<str, RandError>` | `count` characters of `0-9 A-Z a-z` from OS entropy. |
| `random_id(count: i32, alphabet: &[u8]) -> Result<bytes, RandError>` | `count` bytes drawn uniformly from `alphabet`, from OS entropy. |
| `random_id_from_rng(rng: &mut Rng, count: i32, alphabet: &[u8]) -> Result<bytes, RandError>` | The same from an `Rng`. Not for secrets. |

## Errors

No function traps on any argument. What a bad argument gives:

| `RandError` | When |
|---|---|
| `EmptyRange` | `next_i64_below` with `n <= 0`; `range` with `lo > hi`; `pcg32_below` with a bound outside 1..2^32 |
| `InvalidLength` | a negative count for a token or id; `token_hex` above 1073741823 bytes; a seed for `rng_from_bytes` that is not 32 bytes |
| `InvalidWeights` | no weights; a negative, NaN or infinite weight; a total of zero; a total that overflows |
| `InvalidParameter` | `normal` with a negative or non-finite `sd` or a non-finite `mean`; `exponential` with a rate that is not positive and finite |
| `InvalidAlphabet` | an alphabet that is empty, longer than 256 bytes, or repeats a byte |
| `InvalidTimestamp` | a UUIDv7 time outside 0..281474976710655 (2^48 - 1), or `rand_a` outside 0..4095 |
| `Entropy(code)` | the operating system's entropy source failed with that error number |

`uuid_parse` returns `UuidError::InvalidLength(n)` for text that is neither
32 nor 36 bytes, and `UuidError::InvalidByte(at)` with the offset of the
first byte that is not a hex digit, or not a hyphen where one belongs.

Functions with no error to report document their result instead:

- `fill_bytes` with `n <= 0` appends nothing.
- `chance` is `false` for `p <= 0.0` and for NaN, `true` for `p >= 1.0`.
- `shuffle` leaves an empty or one-element sequence alone.
- `choose_index` is `None` for `count <= 0`.
- `sample_indices` is empty for `n <= 0` or `k <= 0`, and treats `k > n`
  as `k == n`.
- `reservoir_slot` is -1 for `capacity <= 0` or `seen < 0`; `reservoir_new`
  with a negative capacity keeps nothing.
- `ln` follows the C library: `-inf` at 0, NaN below 0.

## Behaviour and limits

- **Reproducibility.** With the same seed, every function that takes an
  `Rng` returns the same results on every machine and in every later
  0.1.x version: the tests pin the sequences. The floating-point results
  use only `+ - * /`, `std::sqrt` and this module's `ln`, all of which are
  deterministic.
- **Generators.** `Rng` is xoshiro256** 1.0 (period 2^256 - 1, 32 bytes of
  state); `next_u64`, `jump` and `long_jump` are the reference functions.
  `Pcg32` is PCG-XSH-RR 64/32 (period 2^64 per stream, 16 bytes);
  `pcg32_next_u32` and `pcg32_below` are the reference `pcg32_random_r` and
  `pcg32_boundedrand_r`. Only `Rng` has the full set of helpers; a `Pcg32`
  gives raw and bounded integers.
- **Hand-made state.** The structs have public fields, as every Cave
  struct does. An all-zero `Rng` (the one state xoshiro cannot use) is
  replaced by `rng_from_seed(0)` on first use, and the lowest bit of
  `Pcg32.inc` is read as 1, so no value of either struct makes a function
  loop for ever.
- **Bounded integers** use Lemire's method on the full 128-bit product
  (built from 32-bit halves, since Cave has only signed 64-bit integers):
  one output per draw nearly always, a second with probability at most
  `n / 2^64`. `range` covers every span up to the whole of `i64`.
- **`next_f64`** has 53 random bits; it can return 0.0 and never 1.0.
- **`normal`** uses Marsaglia's polar method and keeps no spare value, so
  an `Rng` is all the state there is.
- **`ln`** agrees with the C library's `log` to within 2 units in the last
  place on the 250000 values it was compared on (the same result for 86% of
  them), which puts its error under 3 units in the last place. It takes
  about 40 ns.
- **`sample_indices`** uses memory proportional to `n` when `k > n / 4` and
  to `k` otherwise.
- **UUIDv7.** The 12 bits `rand_a` are a counter (RFC 9562 section 6.2,
  method 1) that starts below 2048 in each new millisecond; `rand_b` is 62
  random bits. More than about 2000 to 4000 UUIDs in one millisecond move
  the generator's timestamp ahead of the clock by a millisecond. The
  guarantee is per `Uuid7Gen`: two generators, or two programs, are ordered
  only to the millisecond.
- **Not here:** other UUID versions (1, 3, 5, 6, 8 parse and format, but
  are not generated), other distributions (gamma, Poisson, binomial),
  floating-point ranges, and a cryptographic generator with a seed (use
  `crypto::random_bytes`).
- **Speed** (built with `cave build --release`, on the development
  machine): `next_u64` and `next_i64_below` about 60 million per second,
  `standard_normal` about 2.4 million per second. Nearly all of the time of
  a normal sample is one call of `std::sqrt`, which took 400 ns here.

## The example

`examples/rand` is a command-line tool:

```sh
quarry build --compiler /path/to/cave --manifest examples/rand/quarry.manifest
./examples/rand/quarry-out uuid                     # a version 4 UUID
./examples/rand/quarry-out uuid7 1645557742000 3    # three ordered version 7 UUIDs
./examples/rand/quarry-out int 1 6                  # a die
./examples/rand/quarry-out int 1 6 5 --seed 7       # 5 2 6 6 6, every time
./examples/rand/quarry-out --seed 42 shuffle a b c  # the items, shuffled
./examples/rand/quarry-out pick 2 red green blue    # two of them
./examples/rand/quarry-out token 16                 # 32 hex digits
./examples/rand/quarry-out id 22                    # 22 letters and digits
./examples/rand/quarry-out normal 100 15 4          # four normal samples
```

Usage errors exit 2; an empty range or an out-of-range value exits 1 with a
message.

## Tests

```sh
cave test tests/pumice_test.cave --dep pumice=src
```

190 tests. The expected generator outputs were computed with an independent
Python implementation of the reference C code, which also verified the jump
polynomials against the generator's transition matrix raised to 2^128 and
2^192; the PCG32 values are the published output of the reference demo; the
UUID vectors are those of RFC 9562 appendix A. The statistical tests
(chi-squared uniformity for bounds 2, 3, 6, 10, 16, 100 and 1000, moments of
the uniform, normal and exponential samples, uniformity of every
permutation of 3 and 4 elements, of ordered samples and of reservoirs, and
two checks that bounds near 2^63 show no modulo bias) use fixed seeds, so
they cannot fail by chance.

## License

MIT or Apache-2.0, at your option.
