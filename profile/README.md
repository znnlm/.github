# ZNNLM

<p align="center">
  <img src="../assets/znnlm-org-hero.jpg" alt="ZNNLM Dual-Language Monolith" width="100%" />
</p>

ZNNLM (Zig and Nim Language Merge) is an open-source systems programming toolchain built in Indonesia under the Apache License 2.0. It brings Zig's explicit memory control and Nim's expressive syntax under a single hardened C11 compiler driver (`znnlm`), uniting native compilation, static Z3 contract verification, and OS-level execution sandboxing in one workflow.

Most systems failures happen at the seams: unchecked FFI boundaries, silent integer or floating-point assumptions, and binaries shipped with permissive runtime defaults. ZNNLM treats formal verification, safe cross-language bridging, and binary hardening as standard stages of the compiler rather than optional post-build audits.

## Four-Stage Compiler and Ecosystem Pipeline

<p align="center">
  <img src="../assets/znnlm-ecosystem-grid.jpg" alt="ZNNLM Modular Compiler and Cross-Platform Ecosystem" width="100%" />
</p>

Every `.zn` source file moves through four deterministic stages before a binary is produced or executed:

1. **Unified Parser and Static Policy Gate**: Parses `.zn` source and inspects both Zig and Nim surfaces, rejecting unsafe pointer casts, raw memory escapes, and unapproved FFI imports by default.
2. **Z3 SMT Formal Verifier**: Translates `requires(...)` and `ensures(...)` contracts into SMT-LIB2 queries using SSA variable versioning, IEEE-754 double-precision floating-point theory, and exact signed division semantics.
3. **Dual Backend and Safe Auto-Bridge**: Compiles Zig and Nim modules across an ABI-fingerprinted boundary, with a built-in Zero-Zig C11 fallback backend when Zig is not present on the host.
4. **Hardened Native Linking**: Produces position-independent ELF binaries with full RELRO, `BIND_NOW`, and non-executable stacks across Linux, Android ARM64, and BSD targets.

## Static Soundness Verification

<p align="center">
  <img src="../assets/znnlm-z3-soundness.jpg" alt="ZNNLM Z3 Formal Verification Lattice" width="100%" />
</p>

Under `znnlm verify`, contracts are checked against concrete machine semantics instead of idealized real-number algebra. Any contract that cannot be proven statically fails closed rather than passing silently.

```zig
fn main() void {
    var x: i64 = 5;
    x = -1;
    ensures(x > 0);
}
```

Mutations generate distinct SSA versions (`x__v0`, `x__v1`), ensuring stale initial assignments never mask later state changes. Floating-point expressions are modeled in IEEE-754 `(_ FloatingPoint 11 53)` with round-nearest-ties-to-even (`RNE`), catching classic representation errors before code ever runs:

```zig
fn main() void {
    const a: f64 = 0.1;
    const b: f64 = 0.2;
    ensures(a + b == 0.3);
}
```

Both programs above are rejected by `znnlm verify` with concrete Z3 counterexamples and are enforced continuously in GitHub Actions CI.

## Execution Sandboxing and Binary Hardening

<p align="center">
  <img src="../assets/znnlm-sandbox-vault.jpg" alt="ZNNLM Concentric Sandbox and Hardened Runtime Vault" width="100%" />
</p>

Security guarantees do not stop at compile time. Compiled artifacts are verified in CI for `GNU_RELRO`, `BIND_NOW`, and non-executable `GNU_STACK`, while `znnlm run` executes programs inside a Linux Landlock LSM sandbox with least-privilege filesystem access.

## Repositories

| Repository | Scope | Status |
| :--- | :--- | :--- |
| [ZNNLM](https://github.com/VersaNexusIX/ZNNLM) | Core C11 driver, unified `.zn` toolchain, Z3 verifier, standard libraries, benchmarks, and documentation | Active (v1.1.0) |
| [.github](https://github.com/znnlm/.github) | Public organization profile, brand visual assets, and community defaults | Active |

## Current Scope and Engineering Roadmap

ZNNLM 1.1.0 is primarily tested on Linux (`x86_64`) and Android ARM64 (Termux), with early-stage support for macOS, BSD, and Windows. The Z3 driver currently performs structured SSA analysis with exact IEEE-754 floating-point and `@divTrunc`/`@divFloor` semantics. Ongoing engineering work targets a full AST and control-flow graph (CFG) layer to support path-sensitive `if`/`else` conditions and loop invariant induction while keeping `znnlm verify` strictly fail-closed.

## Contributing

Bug reports, formal soundness audits, compiler tests, and documentation improvements are welcome. Open an issue in the main repository with a minimal `.zn` reproduction, or submit a pull request against `main` once the CI security and Z3 regression checks pass.
