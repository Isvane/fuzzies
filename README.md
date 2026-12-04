# fuzzies

[![Crates.io](https://img.shields.io/crates/v/fuzzies.svg)](https://crates.io/crates/fuzzies)
[![NPM Version](https://img.shields.io/npm/v/fuzzies-node.svg)](https://www.npmjs.com/package/fuzzies-node)
[![Docs.rs](https://docs.rs/fuzzies/badge.svg)](https://docs.rs/fuzzies)
[![Crates.io](https://img.shields.io/crates/l/fuzzies)](https://github.com/Isvane/fuzzies/blob/main/LICENSE)

A fast, memory-mapped fuzzy search and spell-checking dictionary, backed by immutable Finite State Transducers (FSTs). Built for low-latency lookups with support for edit distance, transpositions, prefix matching, lexicographical range bounds, and multithreaded batch queries.

More information about this crate can be found in the [crate documentation](https://docs.rs/fuzzies).

---

## Installation

```bash
cargo add fuzzies
```

_See the [Node.js README](https://github.com/Isvane/fuzzies/blob/main/bindings/node/README.md) for Node-specific APIs and its usage details._

---

## Examples

### In-Memory Dictionary

For dynamic word lists or tests, construct a `Dictionary` directly from any iterator of byte-slice-convertible keys (`&str`, `String`, `&[u8]`). Keys are sorted and deduplicated automatically:

```rust, ignore
use fuzzies::{Dictionary, DictionaryError};

fn main() -> Result<(), DictionaryError> {
    let words = vec!["apple", "banana", "cherry", "bandana"];
    let dict = Dictionary::from_iterator(words)?;

    assert_eq!(dict.len(), 4);
    assert!(dict.contains("banana"));

    // Single best suggestion (default: distance <= 1, transposition = false)
    let top = dict.suggest("banaan")?.unwrap();
    assert_eq!(top.key, "banana");
    assert_eq!(top.distance, 1);
    assert!(!top.is_exact());
    assert!(top.similarity("banaan") > 0.8);

    // Configured fuzzy search
    let results = dict
        .search("banaan")
        .distance(2)
        .transposition(true)
        .limit(3)
        .execute()?;

    assert_eq!(results[0].key, "banana");
    Ok(())
}
```

### Memory-Mapped FST

For large static dictionaries, compile a sorted newline-delimited UTF-8 word list into a binary `.fst` file once, then memory-map it at runtime with near-zero startup overhead:

```rust, no_run
use fuzzies::{Dictionary, DictionaryError};

fn main() -> Result<(), DictionaryError> {
    // Trim whitespace, drop empty lines, sort by UTF-8 byte order, and deduplicate in-place
    Dictionary::sort("words.txt")?;

    // Compile the sorted, deduplicated text file into an immutable binary FST
    Dictionary::build("words.txt", "words.fst")?;

    // Memory-map the FST from disk
    let dict = Dictionary::open("words.fst")?;

    // Exact lookup
    if dict.contains("banana") {
        println!("Exact match found!");
    }

    // Fuzzy search with custom options and range bounds
    let results = dict
        .search("banaan")
        .distance(2)         // Max edit distance (hard-capped at 2)
        .transposition(true) // Treat adjacent swaps (e.g., "teh" -> "the") as 1 edit
        .prefix(false)       // Set true to match keys whose prefix is within edit distance
        .ge("a")             // Inclusive lower bound (key >= "a")
        .lt("e")             // Exclusive upper bound (key < "e")
        .limit(5)            // Max results to return (default: 5)
        .execute()?;

    for result in results {
        println!("{} (similarity: {:.2})", result, result.similarity("banaan"));
    }

    // Multithreaded batch search (powered by Rayon; supports all builder options)
    let queries = ["aple", "baxana", "cherri"];
    let batch_results = dict
        .batch_search(&queries)
        .distance(2)
        .transposition(true)
        .execute();

    for (query, result) in queries.iter().zip(batch_results) {
        match result {
            Ok(matches) => println!("'{}' -> {} matches", query, matches.len()),
            Err(e) => eprintln!("Error searching '{}': {}", query, e),
        }
    }

    Ok(())
}
```

### Embedded Binary Slice

Bundle a pre-built `.fst` directly into your executable with `include_bytes!`:

```rust, ignore
use fuzzies::{Dictionary, DictionaryError};

static DICT_DATA: &[u8] = include_bytes!("../assets/words.fst");

fn main() -> Result<(), DictionaryError> {
    let dict = Dictionary::from_embedded(DICT_DATA)?;
    println!("Loaded {} entries", dict.len());
    Ok(())
}
```

_See [Examples](https://github.com/Isvane/fuzzies/tree/main/examples) for more._

---

## 🎈 Performance

### Setup

- **Dataset**: Real English words from `assets/words.fst` (50,000 words used for construction and query sampling).
- **Hardware**: Intel i5-10300H laptop CPU.
- **Environment**: Single-thread benchmarks pinned to `CPU 3` (ASLR disabled, real-time priority). Batch benchmarks run across all available CPU cores.

| Operation | Time | Throughput |
| --- | --- | --- |
| `Dictionary::open (.fst)` | 10.55 µs | - |
| `Dictionary::from_iterator (50,000 words)` | 18.94 ms | 2.64M words/s |
| `Dictionary::contains (exact hit)` | 160.4 ns | 6.24M ops/s |
| `Dictionary::search (1 typo)` | 104.5 µs | - |
| `Dictionary::batch_search (1,000 queries, 1 typo)` | 22.65 ms | 44.15K queries/s |

See [Benchmarks](https://github.com/Isvane/fuzzies/blob/main/BENCHMARK.md) for more.

---

## Safety

This crate uses `unsafe` in a single location:

* **Memory-Mapped I/O (`Dictionary::open`)**: Calls `memmap2::Mmap::map(&file)` to map FST data directly from disk into memory. 

---

## License

This project is licensed under the [MIT license.](https://github.com/Isvane/fuzzies/blob/main/LICENSE)
