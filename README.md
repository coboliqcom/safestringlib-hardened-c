# Hardened Safe String Library (`safestringlib-hardened-c`)

<!-- AWS_TOP_BADGE_START -->
> **LIVE on AWS Marketplace (`$1,000/mo` flat per container, 100% Air-Gapped, Zero Sales Calls):** [Decode.IQ (C/C++ -> Safe Rust/Go, IBM i RPG -> Linux, Parity)](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls) | [Cobol.IQ (52 Mainframe MCP Tools)](https://aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4) | [All Listings](https://aws.amazon.com/marketplace/seller-profile?id=seller-iwwiy7ilmdwok)
> **100% Commercial Output Ownership (`$0` runtime tax):** Ship, modify, or sell generated/hardened code to clients with zero royalties or vendor lock-in.
<!-- AWS_TOP_BADGE_END -->


> **Maintained, Hardened Drop-in Fork of Intel's Archived Safe String Library**  
> *Audited and Remediated via DecodeIQ CodeTruth Engine*

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Standards: MISRA-C / CERT-C](https://img.shields.io/badge/Standard-CERT--C%20EXP33--C-brightgreen.svg)]()
[![Status: Maintained](https://img.shields.io/badge/Status-Maintained%20Fork-orange.svg)]()

---

## 🛡️ Why This Fork Exists

On **July 20, 2024**, Intel officially archived `intel/safestringlib` with the notice:
> *"Intel will not provide or guarantee development of or support for this project, including but not limited to, maintenance, bug fixes, new releases or updates. Patches to this project are no longer accepted by Intel. If you have an ongoing need to use this project... please create your own fork of the project."*

`safestringlib` was designed by Intel's Security Center of Excellence (SeCoE) as the reference C11 Annex K implementation providing bounds-checked alternatives to banned legacy C functions (`strcpy`, `strcat`, `memcpy`, `memmove`, `sprintf`) under Secure Development Lifecycle (SDL) guidelines.

However, a deterministic AST audit using **DecodeIQ CodeTruth** revealed that Intel's original codebase contained **86 CERT-C EXP33-C uninitialized stack variable violations** across 37 translation units in `safeclib/` (including `memcpy_s.c`, `strcpy_s.c`, `strcat_s.c`, and `memmove_s.c`).

Leaving stack variables uninitialized allows modern optimizing compilers (GCC 12+, Clang 15+, MSVC 19.35+ with `-O2/-O3`) to assume undefined behavior, discard defensive checks, or leak residual stack data across function calls.

---

## 🔧 What Was Fixed

* **86 CERT-C EXP33 Violations Remediated:** Every scalar and pointer declaration across 37 files in `safeclib/` has been explicitly initialized (`= NULL;`, `= 0;`).
* **100% ABI and API Compatibility:** Exact drop-in replacement for `intel/safestringlib`. No headers or linkage interfaces were altered.
* **Deterministic Remediation:** 0 heuristic guesswork, 0 LLM hallucinations — generated via syntax-tree analysis.
* **Full Audit Report:** Read the complete forensic breakdown in [`SAFESTRINGLIB_HARDENING_FORENSIC_REPORT.md`](SAFESTRINGLIB_HARDENING_FORENSIC_REPORT.md).

---

## 🚀 Building & Integration

### With CMake:
```bash
mkdir build && cd build
cmake ..
cmake --build .
```

### Direct Compilation:
Include the header files in your build:
```bash
gcc -Iinclude -c safeclib/*.c
```

---

## 📜 License
This library is licensed under the original MIT Open Source License. See [LICENSE](LICENSE) for details.

<!-- DECODEIQ_MCP_CTA_START -->
---

## Deploy Decode.IQ & Cobol.IQ on AWS Marketplace (100% Air-Gapped Containers)

Eliminate C/C++ memory undefined behavior, lift legacy C99/C++ to `#![forbid(unsafe_code)]` Safe Rust or Pure Safe Go, migrate IBM i (AS/400) RPG/DDS directories to Linux (`decodeiq move`), and verify COBOL migration parity with zero LLM hallucinations:

- **AWS Marketplace — Decode.IQ (LIVE):** [Decode.IQ - C/C++ to Safe Rust & IBM i RPG to Linux MCP Engine](https://aws.amazon.com/marketplace/pp/prodview-2qyxou4u7wqls) — **`$1,000/month` flat per container** (SCMP Standard Contract, 17 MCP tools, real-time C/C++ LSP, `decodeiq`, `rpg2rust`, `rapidcobol`, 39.0 MB non-root Linux container).
- **AWS Marketplace — Cobol.IQ (LIVE):** [Cobol.IQ - COBOL & Mainframe MCP Engine for AI Agents and Humans](https://aws.amazon.com/marketplace/pp/prodview-bbumbkrkamxq4) — **`$1,000/month` flat per container** (52 deterministic mainframe COBOL/JCL/CICS/DB2/VSAM MCP tools, 42.2 MB non-root Linux container).
- **100% Commercial Output Ownership (`$0` Runtime Tax, Zero Lock-In):** Every line of code generated, lifted, or hardened by our engines (Safe Rust, Safe C, Safe Go, Java Spring Boot, Python FastAPI/Django, OpenAPI) belongs **100% to you**. Use it internally, ship it in commercial products, or sell it to your clients with **$0 runtime royalties, zero per-vCPU fees, and zero vendor lock-in**.
- **Compatible AI Agents & IDEs:** Streamable HTTP MCP (`0.0.0.0:8000/mcp`), stdio MCP, and real-time C/C++ LSP for Amazon Bedrock, Amazon Q Developer, Claude Code, Cursor, and VS Code.
- **Storefront, Live Demos & Enterprise Inquiries:** [AWS Seller Profile](https://aws.amazon.com/marketplace/seller-profile?id=seller-iwwiy7ilmdwok) | [coboliq.com/decodeiq](https://coboliq.com/decodeiq/) | `sales@coboliq.com` (async written inquiries, zero sales calls)
<!-- DECODEIQ_MCP_CTA_END -->
