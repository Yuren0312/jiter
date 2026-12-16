---
title: jiter
description: "A fast JSON parser and serializer written in Rust, for Python and Rust. Parses incomplete JSON, reads a document one value at a time, and works with serde."
---

# jiter

<p>
  <a href="https://github.com/pydantic/jiter/actions/workflows/ci.yml?query=branch%3Amain"><img src="https://github.com/pydantic/jiter/actions/workflows/ci.yml/badge.svg?event=push" alt="CI"></a>
  <a href="https://pypi.org/project/jiter/"><img src="https://img.shields.io/pypi/v/jiter.svg" alt="PyPI"></a>
  <a href="https://crates.io/crates/jiter"><img src="https://img.shields.io/crates/v/jiter?color=green" alt="crates.io"></a>
  <a href="https://codspeed.io/pydantic/jiter"><img src="https://img.shields.io/endpoint?url=https://codspeed.io/badge.json" alt="CodSpeed"></a>
  <a href="https://github.com/pydantic/jiter/blob/main/LICENSE"><img src="https://img.shields.io/github/license/pydantic/jiter.svg" alt="license"></a>
</p>

jiter is a JSON parser and serializer written in Rust, with a Python package and a Rust crate.

It is the JSON parser inside [Pydantic Validation](https://pydantic.dev/docs/validation/latest/get-started/), where it
parses the input to `model_validate_json`.
The Python package is that parser on its own, for programs which need JSON parsed but not validated.

## Python

```bash
pip install jiter
```

`from_json` takes `bytes` and returns Python objects:

```python
import jiter

data = jiter.from_json(b'{"name": "John", "age": 30, "tags": ["a", "b"]}')
print(data)
#> {'name': 'John', 'age': 30, 'tags': ['a', 'b']}
```

It can also parse JSON which stops part way through, such as the output of an LLM while it is still being streamed:

```python
import jiter

data = jiter.from_json(b'{"name": "John", "bio": "Lives in Lon', partial_mode='trailing-strings')
print(data)
#> {'name': 'John', 'bio': 'Lives in Lon'}
```

See [getting started with Python](quickstart/python.md).

## Rust

```bash
cargo add jiter
```

The crate has four interfaces, all built on one parser:

- **[`JsonValue`](rust/json-value.md)** parses a document into a tree of enums, for JSON whose shape you don't know.
- **[`Jiter`](rust/iterator.md)** reads a document one value at a time, for JSON whose shape you do know.
  It builds nothing you don't ask for.
- **[`jiter::serde`](rust/serde.md)** deserializes into any type which implements serde's `Deserialize`, and serializes
  any type which implements `Serialize`.
- **[`JsonWriter`](rust/writing.md)** writes JSON one value at a time.

```rust
use jiter::JsonValue;

let value = JsonValue::parse(br#"{"name": "John", "age": 30}"#, false).unwrap();
let JsonValue::Object(object) = value else {
    panic!("expected an object")
};
assert_eq!(object[0].0, "name");
assert_eq!(object[1].1, JsonValue::Int(30));
```

See [getting started with Rust](quickstart/rust.md).

## What it does differently

- **Incomplete JSON.** A [partial mode](python/partial.md) returns what has arrived so far of a document that is cut
  off, instead of an error.
- **No intermediate tree.** In Python, `dict`, `list` and `str` objects are built directly from the input.
  In Rust, [`Jiter`](rust/iterator.md) reads a value straight into an `i64` or a `&str` which borrows from the input.
- **String caching.** In Python, short strings are [kept in a cache](python/string-cache.md), so the keys of a
  thousand objects with the same fields are built once.
- **Integers of any size.** A number too big for an `i64` becomes a Python `int`, or a `BigInt` in Rust, and is not
  rounded to a float.
- **Lossless floats.** A float can be [returned as a `Decimal`](python/floats.md), or kept as the bytes it was written
  with.
- **`serde_json`'s errors.** A syntax error has the same message, and the same line and column, as `serde_json` gives
  for the same input.

## Performance

The Rust benchmarks compare jiter with `serde_json`, and run on every commit with
[CodSpeed](https://codspeed.io/pydantic/jiter).
What each one measures is described in
[`crates/jiter/benches`](https://github.com/pydantic/jiter/tree/main/crates/jiter/benches).
`make python-bench` in the repository compares the Python package with `json` and `orjson`.

Strings are scanned and integers decoded sixteen bytes at a time, with NEON on aarch64 and SSE2 on x86-64.

## Correctness

Every change is tested against [json-cases](https://github.com/samuelcolvin/json-cases), about 3,400 documents which
jiter has to accept or reject exactly as `serde_json` does.
Three fuzzers compare the parser, the skipping code and the serializer with `serde_json` in CI, and
[mutation testing](https://mutants.rs) checks that the tests notice each line of the parser being changed.
