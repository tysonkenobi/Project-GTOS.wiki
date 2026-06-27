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
*   **Scope**: Validates Layer 4 (Console Matrix/Token Bridge) and Layer 5 (Modulator/Motherboard) using a Two-File Strategy to prevent symbol collisions.
*   **Host (`[target]_dev_test.rs`)**: Uses `std` on the host to simulate and stress-test new commands, pipeline logic, and structural constraints.
*   **Native (`gtos_[target]_harness.rs`)**: A `no_std`, `[[bin]]` target for `x86_64-unknown-none`, acting as a permanent system monitor (`gtos-sysmon-l4`/`l5`) that verifies live hardware register and clock synchronization, outputting directly to the GUI or VGA memory.

####NOTES:

Tier 2 harnesses act as **integrated ecosystem monitors** validating the master orchestration loops (The Conductor), upper-level applications (Layer 5 Modulator and Shell), and hardware associated instrument frameworks. Because testing a linking system or an application binary introduces severe host-vs-target symbol collision paradoxes (such as duplicate panic handlers), Tier 2 validation strictly bypasses unified constraints by utilizing an explicitly decoupled **Two-File Strategy Exception Barrier**.

Host Development Harness (`[target]_dev_test.rs`)
* **Environment**: Built for the local development host (Mac/Linux) using the standard library (`std`) and executed standalone via raw `rustc`.
* **Targeting Logic**: Employs token/string parsing, mock linking structures, or isolated mathematical simulation blocks to scan and stress-test new commands, instrument pipelines, and modular components before bare-metal compilation occurs.
* **Metrics Tracked**: Validates that all newly added structural symbols resolve perfectly, checks for overlapping section assignments, catches layout constraint violations, and mathematically calculates functional data transformations.
* **Output Path**: Streams data straight to the host terminal monitor, rendering the standard anti-drift double-blind verification choices (Options A, B, and C) for instantaneous compiler alignment confirmation.

#### 3. Native Silicon Diagnostic Utility (`gtos_[target]_harness.rs`)
* **Environment**: Pure, unallocated, bare-metal machine code (`no_std`, `no_main`) compiled as a parallel application binary target (`[[bin]]`) for native silicon.
* **Targeting Logic**: Statically registered directly inside the `Cargo.toml` target graph as a permanent system monitor utility for the core shell environment and inter-unit robotics validation.
* **Metrics Tracked**: Interrogates physical hardware registers, live master clock cycle increments, and multi-layer pipeline scheduling synchronization to ensure system chords execute without latency or memory leaks.
* **Output Path**: Completely bypasses host terminal macros. It pipes its evaluation states directly to the GT-OS Shell GUI reporting engine or unallocated writing boundaries (such as VGA text-mode memory spaces).
* **Anti-Drift Lock**: Generates a hardware-level mathematical state fingerprint from live silicon. If code changes induce logical or positional drift, the resulting mismatch between the live silicon fingerprint and the baseline baseline signals an immediate drift error.

---

### Tier 3 Harness Testing (Layer 6: Virtual Processing Deck Apps)
*   **Scope**: Validates User-Space Software (Biometrics, Comms, Finance, Vision, AI Bridge) to ensure high-level abstractions conform to rigid constraints.
*   **Execution**: Conducted via `dev_tools/software_deck_test.rs` on the host, auditing 517-byte buffer alignment, cryptographic signatures, and FFI translation gate integrity.
