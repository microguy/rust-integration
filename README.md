# Goldcoin Rust Integration Experiments

## Archive of Rust Integration Work

This repository contains experimental Rust integration work for Goldcoin Core that was developed but ultimately not integrated into the main codebase.

## Background

During the development of Goldcoin Core 0.17, we experimented with integrating Rust components for potential performance improvements and memory safety benefits. This work included:

- **Mount Shasta Trinity**: A parallel validation system claiming 3x performance improvements
- **Rust FFI bindings**: For interfacing between C++ and Rust code
- **Modular Rust components**: Including consensus, networking, RPC, script, storage, and UTXO modules

## Why Archived

The Goldcoin project made a strategic decision to focus on:
- **Pure C++23**: Achieving zero Boost dependencies with modern C++ 
- **GCC 15 compatibility**: Being the first cryptocurrency to compile with GCC 15.2.1
- **Reduced complexity**: Maintaining a single-language codebase for easier maintenance

## Contents

- `rust/` - Complete Rust codebase with multiple modules
- `rust_integration.cpp` - C++ integration layer for Rust components
- Various Goldcoin-specific Rust implementations

## Status

This code is **experimental** and was not merged into production. It's preserved here for:
- Historical reference
- Potential future exploration
- Research purposes

## Technical Achievements

Before archiving, this work demonstrated:
- Successful C++/Rust FFI integration
- Parallel consensus validation concepts
- Modular cryptocurrency architecture in Rust

## License

Same as Goldcoin Core - MIT License

---

*Archived: August 2025*  
*Part of the Goldcoin Core development history*