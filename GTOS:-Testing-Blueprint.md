# GTOS: Testing Blueprint

### Shared Requirements

To maintain a unified architecture across the entire system, all Tier 1 - 3 test suites must fulfill these shared foundational mandates:

* **Dual-Target Lifecycle**: Every harness must serve a dual purpose, acting as a development-side validation check today and compiling into a permanent, bare-metal utility tool tomorrow.
* **Uncompiled Host Accessibility**: Developers must be able to invoke development harnesses on a local development machine (Mac/Linux) prior to target deployment to inspect code health and verify pipeline states.
* **Native Silicon Compilation**: Production test code must be 100% physically capable of compiling down to pure, unallocated machine code targeting native silicon.
* **GT-OS Shell Integration**: Upon deployment, all active hardware utilities merge directly into the core platform to form the native system monitor utility suite accessible via the shell.
* **Anti-Drift Double-Blind Sheets**: Every testing suite must evaluate live state parameters to output a deterministic cryptographic fingerprint alongside scrambled decoy options. The display of the answer key and multiple choice answers serves as current AI drift detection, as well as in future robotics, allowing AI robotics to troubleshoot and cross-verify.
* **Zero Core-Code Impact**: Testing mechanisms must read, stress-test, and execute block logic without altering or adding boilerplate to the core operating system files.

---

### Tier 1 Harness Testing (Layers 1–3 Unique)

#### 1. Architectural Scope
Tier 1 harnesses act as **isolated, targeted simulations** of single physical layers (Layers 1–3). They operate outside the unified system library crate, reaching directly into specific, raw source directories via relative compilation directives. Because these lower layers are mathematically independent, Tier 1 harnesses use a **Single-File Strategy** that runs cleanly on both the host desktop and native silicon.

#### 2. Execution & Command Environment
* **Dual-Engine Support**: Natively compatible with both raw `rustc` and `cargo` host orchestration routes.
* **Host Execution**: Compiles effortlessly directly on a local desktop machine environment (Mac/Linux).
* **System Library Coupling**: Fully independent. They require zero upstream workspace dependency building or pre-compiled object file binding.

#### 3. Display & Validation Vectors
* **Output Path**: Relies on standard host system macros to stream data straight to the terminal workspace monitor.
* **Metrics Tracked**: Validates static register memory layouts, packed fixed-point matrix dimensions, and localized safety containment checks (e.g., 11-byte hardware constraints or emergency brake traps).
* **Anti-Drift Verification**: Generates a clean, local mathematical state fingerprint alongside a shuffled, clock-scrambled option block (Options A, B, and C). This text sheet provides the double-blind answer key needed to confirm matching compiler profiles.

---

### Tier 2 Harness Testing (Layer 4-5: Ingestion Matrix & HW Instruments)
*   **Scope**: Validates Layer 4 (Console Matrix/Token Bridge/Robot Driver/Conductor) and Layer 5 (Modulator/Motherboard/Robot Interface/Shell) using a Two-File Strategy to prevent symbol collisions.
*   **Host (`master_tier2_dev_test.rs`)**:
    - **Environment**: Built for the local development host (Mac/Linux) using the standard library (`std`) and executed standalone via raw `rustc` or `cargo test` orchestration routes.
     - **Targeting Logic**: Acts as a comprehensive, singular validation pipeline that completely replaces fragmented individual component tests to audit all subsystem operations spanning from Layer 5 down to Layer 1. 
     - **Metrics Tracked**: Evaluates pass/fail execution states across all underlying HAL drivers, maps core register constraints, validates mathematical transformation accuracy, and verifies system compliance prior to bare-metal compilation.
     - **Output Path**: Streams real-time diagnostic arrays directly to the host terminal monitor workspace.
     - **Anti-Drift Lock**: Powers an advanced blind hash matrix game testing requirement. It renders time-varying, clock-scrambled multiple-choice options (Options A, B, and C) to enforce a strict double-blind cryptographic attestation matrix against baseline compiler profiles.

*   **Native Silicon Diagnostic Utility (`gtos_layer4_harness.rs`, `gtos_layer5_harness.rs`)**:
    - **Environment**: Pure, unallocated, bare-metal machine code (`no_std`, `no_main`) compiled as a parallel application binary target (`[[bin]]`) for native silicon.
    - **Targeting Logic**: Statically registered directly inside the `Cargo.toml` target graph as a permanent system monitor utility for the core shell environment and inter-unit robotics validation.
    - **Metrics Tracked**: Interrogates physical hardware registers, live master clock cycle increments, and multi-layer pipeline scheduling synchronization to ensure system chords execute without latency or memory leaks.
    - **Output Path**: Completely bypasses host terminal macros. It pipes its evaluation states directly to the GT-OS Shell GUI reporting engine or unallocated writing boundaries (such as VGA text-mode memory spaces).
    - **Anti-Drift Lock**: Generates a hardware-level mathematical state fingerprint from live silicon. If code changes induce logical or positional drift, the resulting mismatch between the live silicon fingerprint and the baseline baseline signals an immediate drift error.

---

### Tier 3 Harness Testing (Layer 6: Virtual Processing Deck Apps)
*   **Scope**: Validates User-Space Software (Biometrics, Comms, Finance, Vision, AI Bridge) to ensure high-level abstractions conform to rigid constraints. Also will cover future software instrument testing and diagnostic.
*   **Host**: Conducted via `dev_tools/master_tier3_dev_test.rs` on the host, auditing 517-byte buffer alignment, cryptographic signatures, and FFI translation gate integrity, including necessary function pass/fail and blind matrix requirements.
*   **Native Silicon Utility Harness**: Conducted via `test/gtos_layer6_harness.rs` ,the compilable native silicon utility for GTOS shell use that monitors layer 6 instrumentation, including necessary internal function pass/fail and blind matrix requirements.

#### Host Master Tier 3 Developer Test Suite (`dev_tools/master_tier3_dev_test.rs`)

- **Environment**: Built for the local development host (Mac/Linux) using the standard library (`std`) to safely isolate and audit user-space software layers prior to unallocated target execution.
- **Targeting Logic**: Assumes complete developer testing script duties for Layer 6 virtual processing deck applications, evaluating the consolidated high-level abstraction layers (Biometrics, Comms, Finance, Vision, and AI Bridge).
- **Metrics Tracked**: Enforces the rigid 517-byte buffer alignment constraints, verifies cryptographic signature matrices, audits FFI translation gate integrity, and checks geometric Lucas multiple space-allocation widths.
- **Output Path**: Relies on standard host system macros to pipe evaluation logs and high-level coordinate transformations directly to the developer terminal.
- **Anti-Drift Lock**: Implements a dedicated high-level multi-choice blind token hash matching scheme, validating that high-dimensional application parameter arrays perfectly align with the underlying kernel coordinate tensor baselines.

#### Native Silicon Diagnostic Utility (`gtos_layer6_harness.rs`) - UNDER CONSTRUCTION, SEE PREVIOUS NATIVE SILICON HARNESS REQUIREMENT DEFINITIONS.