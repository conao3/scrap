# scrap

Exploring Rust ownership patterns for cons cells, interior mutability, iterators, and arena allocators is easiest with small, isolated programs you can compile and inspect one at a time. `scrap` collects nine dated Rust memory and ownership experiment crates by `conao3` under `rust/`. Every experiment directory is a standalone crate with its own `Cargo.toml`, `Cargo.lock`, and `src/main.rs`.

## Quick start

Clone the repository and run any experiment crate with Cargo:

```bash
git clone https://github.com/conao3/scrap.git
cd scrap/rust/20221018_rc_refcell_car
cargo run
```

Replace `20221018_rc_refcell_car` with any crate directory listed below.

## Experiments

| Crate | Date | Topic |
| --- | --- | --- |
| `rust/20221018_rc_refcell_car` | `2022-10-18` | `Rc<RefCell<T>>` cons-cell `car` access |
| `rust/20221019_weak_refcell_car` | `2022-10-19` | `Weak<RefCell<T>>` cons-cell references |
| `rust/20221020_rc_refcell_iter` | `2022-10-20` | Iterating over `Rc<RefCell<T>>` lists |
| `rust/20221022_arena_weak_refcell` | `2022-10-22` | Arena-backed `Weak<RefCell<T>>` nodes |
| `rust/20221101_arena_weak_refcell_setcar` | `2022-11-01` | Mutating `car` (`setcar`) in arena-backed nodes |
| `rust/20221107_arena_alloc_macro` | `2022-11-07` | Macro helper for arena allocation |
| `rust/20221109_destructure_vec` | `2022-11-09` | Destructuring `Vec` elements |
| `rust/20221110_iter_into_iter` | `2022-11-10` | Comparing `iter` and `into_iter` ownership |
| `rust/20221111_arena_into_iter` | `2022-11-11` | Consuming arena-backed lists with `IntoIterator` |

## Structure

Each directory under `rust/` contains:

- `Cargo.toml`: standalone crate manifest
- `Cargo.lock`: pinned dependency lockfile
- `src/main.rs`: runnable experiment source
