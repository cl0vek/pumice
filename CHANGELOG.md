# Changelog

## 0.1.0

First version.

- Generators: `Rng` (xoshiro256**) with `rng_from_seed` (SplitMix64),
  `rng_from_bytes`, `rng_from_entropy`, `next_u64`, `next_u32`, `jump`,
  `long_jump` and `fork`; `Pcg32` with `pcg32_new`, `pcg32_next_u32` and
  `pcg32_below`.
- Values: `next_i64_below` and `range` (inclusive, the whole `i64` span)
  without modulo bias, `next_f64`, `next_bool`, `chance`, `fill_bytes`.
- Distributions: `standard_normal`, `normal`, `standard_exponential`,
  `exponential`, `weighted_index`, `weighted_index_i64`, `AliasTable` with
  `alias_new` and `alias_sample`, and `ln`.
- Sequences: `shuffle`, `choose_index`, `sample_indices`, `Reservoir` with
  `reservoir_new` and `reservoir_add`, and `reservoir_slot`.
- UUIDs (RFC 9562): `uuid_v4`, `uuid_v4_from_rng`, `Uuid7Gen` with `uuid_v7`
  and `uuid_v7_from_rng`, `uuid_v7_from_parts`, `uuid_parse`, `uuid_format`,
  `uuid_to_str`, `uuid_append_bytes`, `uuid_from_bytes`, `uuid_version`,
  `uuid_variant`, `uuid_timestamp_ms`, `uuid_eq`, `uuid_cmp`, `uuid_nil`,
  `uuid_max`, `uuid_is_nil`, `uuid_is_max`.
- Tokens from the operating system's entropy source: `token_hex`,
  `token_base62`, `random_id`; and `random_id_from_rng`.
- Typed errors: `RandError`, `UuidError`.
- Example: `rand`, a command-line tool for random integers, shuffles, UUIDs
  and tokens.
