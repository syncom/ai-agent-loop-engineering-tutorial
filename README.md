# AI Agent Loop Engineering Example

A step-by-step guide for migrating a C library to a Rust crate using an AI agent
(Cursor) with minimum human supervision. The example library is
[syncom/hkdf_hmacsha512](https://github.com/syncom/hkdf_hmacsha512), an
HKDF-HMAC-SHA512 (RFC 5869) implementation built on libsodium. The end result is
a pure-Rust crate that is drop-in ABI-compatible with the original C header —
proven by linking the *original, unmodified* C test program against the Rust
static library.

## 1. What is "loop engineering"?

Instead of supervising an agent prompt-by-prompt, you engineer a *loop*: a set
of markdown files that encode everything the agent needs — the requirements, the
task breakdown, the iteration protocol, and the progress log. The agent is
treated as stateless: on every iteration it reads the files, does exactly one
task, verifies it with a concrete gate command, records the result, and repeats.

```
Kickoff prompt ("Run the migration loop")
        |
        v
  read LOOP.md + TASKS.md + JOURNAL.md
        |
        v
  pick FIRST unchecked task ----> implement per SPEC.md + coding rules
        |                                 |
        v                                 v
  run the task's verification gate <------+
        |
   pass | fail (retry up to 2x, then BLOCKED -> stop and report)
        v
  tick checkbox, append JOURNAL.md entry
        |
        v
  tasks left? --yes--> next iteration
        |
        no
        v
  full acceptance gate + review subagent -> FINAL report
```

The key properties this buys you:

- **One-line kickoff.** A single prompt ("Run the migration loop") carries the entire
  migration. No manual prompting in between.
- **Resumability.** All state lives on disk (`TASKS.md` checkboxes + `JOURNAL.md`
  log). If a session dies, the same one-line prompt resumes exactly where it left off.
- **Bounded failure.** Retry limits and explicit stop conditions mean the agent halts
  with a diagnosable `BLOCKED` entry instead of thrashing.
- **Auditability.** The journal records what was done, which gate was run, and what
  surprises occurred — per iteration.

## 2. Repository layout

```
migrate-c-to-rust/
├── .cursor/rules/
│   ├── c-to-rust-migration.mdc    # coding standards (you write this)
│   └── migration-loop.mdc         # loop entry point (you write this)
├── loop/
│   ├── SPEC.md                    # frozen requirements
│   ├── TASKS.md                   # ordered checklist with gates
│   ├── LOOP.md                    # the iteration protocol
│   └── JOURNAL.md                 # append-only progress log
├── hkdf_hmacsha512_c/             # the C library (read-only source of truth)
└── hkdf_hmacsha512_rs/            # the Rust crate (created by the loop)
```

## 3. Manual setup: the bootstrap files

Five files bootstrap the loop. Two are Cursor rules, three are loop documents,
plus a seeded journal. The contents below are the actual files used in this
session.

### 3.1 Coding-standards rule: `.cursor/rules/c-to-rust-migration.mdc`

This existed before the loop was designed. It governs *how* Rust code is written
and applies to every iteration:

```markdown
# C Library to Rust Migration Rules
You are an expert systems engineer migrating a C library to Rust while maintaining backward C compatibility.

- FFI Boundary: Use `#[no_mangle]` and `pub extern "C"` for functions exposed to C.
- Types: Use `std::os::raw` types (like `c_int`, `c_char`) for functions crossing the FFI boundary.
- Memory: If Rust allocates memory returned to C, expose a explicit `_free` function so Rust can safely drop it.
- Safety: Keep the public FFI boundary wrapper minimal, routing immediately to safe, idiomatic inner Rust code
```

### 3.2 Loop entry-point rule: `.cursor/rules/migration-loop.mdc`

A description-triggered rule that turns the one-line kickoff prompt into the
full protocol, in any session, even a brand-new one:

```markdown
---
description: When the user asks to run, resume, continue, or check the migration loop (the C-to-Rust migration of hkdf_hmacsha512), read loop/LOOP.md and follow its protocol exactly.
alwaysApply: false
---

# Migration Loop Entry Point

When asked to run or resume "the migration loop" (or anything similar about
migrating `hkdf_hmacsha512_c` to Rust):

1. Read `loop/LOOP.md` and follow it exactly. It defines the iteration algorithm,
   retry limits, journaling format, and stop conditions.
2. State lives in `loop/TASKS.md` and `loop/JOURNAL.md` - resume from whatever they
   say, regardless of any prior conversation context.
3. `loop/SPEC.md` and the `hkdf_hmacsha512_c/` directory are read-only.
4. All Rust code must follow `.cursor/rules/c-to-rust-migration.mdc`.
5. Run unattended: do not ask the user questions unless the loop reaches a BLOCKED
   state as defined in `loop/LOOP.md`.
```

### 3.3 Frozen requirements: `loop/SPEC.md`

The spec is the single source of truth for *what "correct" means*. It is marked
frozen — the loop may never edit it. It captures the exact C ABI contract
(extracted from the C header and implementation), the chosen backend, the
architecture, and the acceptance gates. Critically, it pins down behavior the
agent could otherwise drift on: validation *order*, exact error codes for each
misuse, and edge-case semantics.

````markdown
# Migration Spec: hkdf_hmacsha512_c -> hkdf_hmacsha512_rs

This file is FROZEN. The loop must never edit it. It is the single source of truth for
what "correct" means. The C header `hkdf_hmacsha512_c/hkdf_hmacsha512.h` is the binding
contract; this spec restates it plus the implementation semantics found in
`hkdf_hmacsha512_c/hkdf_hmacsha512.c`.

## Source and target

- Source (read-only, never modify): `hkdf_hmacsha512_c/`
- Target crate: `hkdf_hmacsha512_rs/` (crate name `hkdf_hmacsha512`)
- Crate types: `staticlib`, `cdylib`, and `rlib`
- Edition 2021, `cargo` toolchain already installed on this machine

## Backend

- HMAC-SHA512 via RustCrypto crates: `hmac` + `sha2` (latest stable versions, added with
  `cargo add`). Do NOT use libsodium.
- `zeroize` crate for wiping sensitive intermediate buffers (parity with the C code's
  `sodium_memzero` of the HMAC state and `tmp_block` on every exit path).

## Architecture (per `.cursor/rules/c-to-rust-migration.mdc`)

- `src/core.rs` (or equivalent module): safe, idiomatic Rust API operating on slices,
  returning `Result<(), HkdfError>`. All algorithm logic lives here.
- `src/ffi.rs`: thin `#[no_mangle] pub extern "C"` wrappers that perform pointer
  validation, convert raw pointers to slices, call the core, and map errors to the C
  error codes. No algorithm logic in the FFI layer.
- `src/lib.rs` re-exports both.

## C ABI contract (must match exactly)

```c
#define HASH_LEN 64

#define E_HKDF_SUCCESS 0
#define E_HKDF_INIT 1
#define E_HKDF_NULLPTR 2
#define E_HKDF_LENGTH 3
#define E_HKDF_OVERFLOW 4
#define E_HKDF_FAILURE -1

int hkdf_hmacsha512_extract(const void *salt, size_t salt_len,
                            const void *ikm, size_t ikm_len,
                            void *prk, size_t prk_len);

int hkdf_hmacsha512_expand(const void *prk, size_t prk_len,
                           const void *info, size_t info_len,
                           void *output, size_t output_len);
```

Return type is C `int` (`core::ffi::c_int`); lengths are `usize` (matches `size_t`).

### `hkdf_hmacsha512_extract` semantics (validation order matters)

1. `salt == NULL && salt_len != 0` -> `E_HKDF_LENGTH`
2. `salt + salt_len` wraps the address space -> `E_HKDF_OVERFLOW`
   (in Rust: `(salt as usize).checked_add(salt_len).is_none()`)
3. `ikm == NULL && ikm_len != 0` -> `E_HKDF_LENGTH`
4. `ikm + ikm_len` wraps -> `E_HKDF_OVERFLOW`
5. `prk == NULL` -> `E_HKDF_NULLPTR`
6. `prk_len != HASH_LEN` (64) -> `E_HKDF_LENGTH`
7. `prk + prk_len` wraps -> `E_HKDF_OVERFLOW`
8. Compute `PRK = HMAC-SHA512(key = salt, msg = ikm)`, write 64 bytes to `prk`,
   return `E_HKDF_SUCCESS`.

Notes:
- `salt == NULL && salt_len == 0` is legal and means empty salt (HMAC with empty key;
  per HMAC key padding this equals the RFC 5869 default salt of HASH_LEN zeros).
- `ikm == NULL && ikm_len == 0` is legal (empty IKM).
- Salt of any length is accepted (HMAC handles keys longer than the 128-byte block).

### `hkdf_hmacsha512_expand` semantics (validation order matters)

1. `prk == NULL` -> `E_HKDF_NULLPTR`
2. `prk_len < HASH_LEN` -> `E_HKDF_LENGTH`
3. `prk + prk_len` wraps -> `E_HKDF_OVERFLOW`
4. `info == NULL && info_len != 0` -> `E_HKDF_LENGTH`
5. `info + info_len` wraps -> `E_HKDF_OVERFLOW`
6. `(output == NULL && output_len != 0) || output_len > 255 * HASH_LEN` -> `E_HKDF_LENGTH`
7. `output + output_len` wraps -> `E_HKDF_OVERFLOW`
8. `output_len == 0` -> return `E_HKDF_SUCCESS` without computing anything.
9. Standard RFC 5869 expand with HMAC-SHA512:
   `T(0) = empty`, `T(i) = HMAC(prk, T(i-1) || info || byte(i))` for `i = 1..N`,
   `N = ceil(output_len / 64)`; output is the first `output_len` bytes of
   `T(1) || ... || T(N)`. The counter byte is `i` as a single `u8` (1-based).
10. Return `E_HKDF_SUCCESS`.

Notes:
- `prk_len > HASH_LEN` is legal; the ENTIRE prk buffer (all `prk_len` bytes) is the
  HMAC key.
- `info == NULL && info_len == 0` is legal (empty info).
- `E_HKDF_INIT` and `E_HKDF_FAILURE` exist for ABI parity; the Rust implementation has
  no fallible init, so they are normally unreachable. Still define the constants.

## Zeroization

All sensitive intermediate material (HMAC states are consumed by the `hmac` crate;
any temporary block buffer like the C `tmp_block`, and any owned copies of key
material) must be zeroized before function return. Use the `zeroize` crate.

## Safe Rust API (exact shape is the implementer's choice, but must include)

- `extract(salt: &[u8], ikm: &[u8], prk: &mut [u8; 64])` or equivalent returning
  `Result<(), HkdfError>` (or returning `[u8; 64]`)
- `expand(prk: &[u8], info: &[u8], output: &mut [u8]) -> Result<(), HkdfError>`
  enforcing `prk.len() >= 64` and `output.len() <= 255 * 64`
- `HkdfError` enum with variants mapping 1:1 onto the non-success C codes

## Test vectors (acceptance data)

The 5 vectors (Tests A-E) embedded in `hkdf_hmacsha512_c/test_hkdf_hmacsha512.c`,
originally from https://www.kullo.net/blog/hkdf-sha-512-test-vectors/. Each vector
checks BOTH the PRK from extract and the OKM from expand. Port them from the hex
strings in the comment block at the top of that file (Tests 0-4 there correspond to
Tests A-E in the array). Vector C and E use empty salt/info; vector E uses
`salt = None` which in the C test is passed as a zero-length array (empty salt).

## Required error-path tests (Rust unit tests)

- extract: NULL-equivalent misuse is FFI-level; via FFI test: null salt with nonzero
  len -> 3; null ikm with nonzero len -> 3; null prk -> 2; prk_len 63 and 65 -> 3.
- expand: null prk -> 2; prk_len 63 -> 3; null info with nonzero len -> 3;
  null output with nonzero len -> 3; output_len 255*64 + 1 -> 3;
  output_len 0 with null output -> 0 (success).
- safe API: equivalent slice-level error tests where applicable.

## Acceptance gates (ALL must pass for the migration to be complete)

1. `cargo build` succeeds in `hkdf_hmacsha512_rs/`
2. `cargo test` passes (all 5 vectors through safe API and through FFI, plus
   error-path tests)
3. `cargo clippy --all-targets -- -D warnings` is clean
4. `cargo fmt --check` is clean
5. C interop: the ORIGINAL, UNMODIFIED `hkdf_hmacsha512_c/test_hkdf_hmacsha512.c`
   compiled against the original header and linked against the Rust `staticlib`
   (no libsodium anywhere) runs and prints `Pass: test 0` ... `Pass: test 4` and
   exits with status 0. Build scaffolding for this lives in
   `hkdf_hmacsha512_rs/c_interop/` (a Makefile; link with
   `-lpthread -ldl` etc. as needed for Rust staticlibs).
````

### 3.4 Ordered checklist: `loop/TASKS.md`

Each task is small, strictly ordered, and has an objective "Done when" gate — a
command the agent must actually run and see pass before ticking the box. The
checkboxes double as the loop's persistent state.

```markdown
# Migration Task List

Rules for this file:
- Tasks MUST be executed strictly in order. Never start a task while an earlier one is
  unchecked.
- A task may only be checked off (`[x]`) after its "Done when" gate has actually been
  run and passed in this workspace.
- The loop may append clarifying sub-bullets under a task, but must never delete or
  reorder tasks.

---

## T1. Scaffold the crate

- [ ] T1 complete

Create the Rust crate in `hkdf_hmacsha512_rs/`:
- `cargo init --lib --name hkdf_hmacsha512`
- `Cargo.toml`: `crate-type = ["staticlib", "cdylib", "rlib"]`, edition 2021
- Add dependencies with `cargo add`: `hmac`, `sha2`, `zeroize`
- Stub `src/lib.rs` with empty `core` and `ffi` modules

Done when: `cargo build` succeeds in `hkdf_hmacsha512_rs/`.

## T2. Implement the safe core

- [ ] T2 complete

Implement `src/core.rs` per SPEC.md "Safe Rust API": `HkdfError` enum, `extract`,
`expand`, RFC 5869 logic with HMAC-SHA512, zeroization of temporaries.

Done when: `cargo build` succeeds and `cargo clippy --all-targets -- -D warnings`
is clean.

## T3. Port the test vectors to Rust

- [ ] T3 complete

Port all 5 vectors (A-E) from `hkdf_hmacsha512_c/test_hkdf_hmacsha512.c` into Rust
tests against the safe core (extract -> check PRK, expand -> check OKM). Use the hex
strings from the comment block; a small test-local hex decoder or `hex-literal` dev
dependency is fine. Add safe-API error-path tests from SPEC.md.

Done when: `cargo test` passes with all vector and error-path tests present.

## T4. Implement the FFI layer

- [ ] T4 complete

Implement `src/ffi.rs` per SPEC.md "C ABI contract": exact function names, error
codes as `pub const` c_int values, full validation semantics in the exact order
specified (null checks, length checks, pointer wraparound checks). Add Rust unit
tests that call the extern "C" functions directly (including with null pointers) to
cover the FFI error-path list in SPEC.md, plus at least one vector through FFI.

Done when: `cargo test` passes and `cargo clippy --all-targets -- -D warnings` is
clean.

## T5. C interop gate

- [ ] T5 complete

Create `hkdf_hmacsha512_rs/c_interop/Makefile` that:
1. Runs `cargo build --release` for the crate
2. Compiles the ORIGINAL `../../hkdf_hmacsha512_c/test_hkdf_hmacsha512.c` (do not
   copy-modify it) with `-I../../hkdf_hmacsha512_c`
3. Links against `../target/release/libhkdf_hmacsha512.a` (plus `-lpthread -ldl -lm`
   as needed); libsodium must NOT be referenced
4. Has a `run` target executing the test binary, and a `clean` target

Done when: `make -C hkdf_hmacsha512_rs/c_interop run` prints `Pass: test 0` through
`Pass: test 4` and exits 0.

## T6. Polish

- [ ] T6 complete

- `cargo fmt`
- Doc comments on public items (crate-level docs referencing RFC 5869)
- `hkdf_hmacsha512_rs/README.md`: what the crate is, how to build/test, how to run
  the C interop gate, license note matching the original
- Re-run all gates

Done when: `cargo build && cargo test && cargo clippy --all-targets -- -D warnings
&& cargo fmt --check` all pass and the T5 interop gate still passes.

## T7. Final review

- [ ] T7 complete

1. Re-run every acceptance gate in SPEC.md and record outputs in the journal.
2. Spawn a Bugbot review subagent over the uncommitted/branch changes with custom
   instructions to check conformance to `.cursor/rules/c-to-rust-migration.mdc` and
   `loop/SPEC.md` (FFI soundness, validation order, zeroization).
3. Fix any genuine findings (re-running gates after each fix).
4. Write a final summary entry in `loop/JOURNAL.md`.

Done when: review findings are addressed (or explicitly dispositioned in the
journal) and all acceptance gates pass.
```

### 3.5 The iteration protocol: `loop/LOOP.md`

This is the "program" the agent executes. It tells the agent to trust files over
memory, defines the per-iteration algorithm, retry limits, journaling format,
conditions, and the subagent policy.

````markdown
# Migration Loop Protocol

You are executing an unattended, markdown-driven migration loop. Follow this protocol
exactly. All durable state lives in `loop/TASKS.md` (what remains) and
`loop/JOURNAL.md` (what happened). You are stateless between iterations: trust the
files, not your memory.

## Inputs (read at the start of every loop run)

1. `loop/SPEC.md` - frozen requirements. NEVER edit it.
2. `loop/TASKS.md` - the ordered checklist.
3. `loop/JOURNAL.md` - read the last few entries to learn recent context, retries,
   and any warnings left by previous iterations.
4. `.cursor/rules/c-to-rust-migration.mdc` - coding standards for all Rust code.

## Hard rules

- NEVER modify anything under `hkdf_hmacsha512_c/` - it is the read-only source of
  truth.
- NEVER edit `loop/SPEC.md` or `loop/LOOP.md`.
- In `loop/TASKS.md`: only tick checkboxes and append sub-bullets; never delete or
  reorder tasks.
- `loop/JOURNAL.md` is append-only.
- One task per iteration. Do not batch tasks, do not skip ahead, do not start a task
  while an earlier one is unchecked.
- Never mark a gate as passed without actually running its command and seeing it pass.

## Iteration algorithm

Repeat until a stop condition is met:

1. Read `loop/TASKS.md`; find the FIRST unchecked task. If none, go to "Completion".
2. Read the task description and its "Done when" gate. Read whatever source files the
   task needs (SPEC.md sections, C source, existing Rust code).
3. Implement the task, following SPEC.md and the migration rule.
4. Run the task's gate command(s) verbatim.
5. If the gate passes:
   - Tick the task checkbox in `loop/TASKS.md`.
   - Append a journal entry (format below).
   - Continue to the next iteration.
6. If the gate fails:
   - Diagnose and fix, then re-run the gate. Allow at most 2 fix-and-retry attempts
     for this task within this iteration (3 gate runs total).
   - If still failing after retries, append a `BLOCKED` journal entry containing the
     exact failing command, the relevant error output, your diagnosis, and what
     decision or input is needed. Then STOP the loop and report to the user.

## Stop conditions

- All tasks checked: run "Completion" below, then stop.
- A task is BLOCKED after retries: stop and report.
- 25 iterations have run without completing: append a journal entry explaining the
  lack of convergence and stop.

## Completion

1. Re-run ALL acceptance gates from SPEC.md end to end, in a clean state
   (`cargo clean` first is allowed but not required).
2. Append a `FINAL` journal entry summarizing: files created, gate results, deviations
   from SPEC.md (should be none), and anything the user should know.
3. Report a concise summary to the user.

## Journal entry format

```
## <ISO date-time> - <task id or FINAL/BLOCKED>
- Did: <1-3 bullets, what changed and why>
- Gate: <command(s) run> -> <pass/fail, key numbers e.g. "14 tests passed">
- Notes: <retries, surprises, hints for the next iteration; omit if none>
```

## Subagent policy

- Tasks T1-T6: implement directly; do not spawn implementation subagents (tasks are
  strictly sequential and small).
- Task T7: spawn a single Bugbot review subagent as described in the task. Treat its
  output critically: fix genuine bugs, disposition false positives in the journal.
````

### 3.6 Seeded journal: `loop/JOURNAL.md`

Starts nearly empty; the loop appends one entry per iteration:

```markdown
# Migration Journal (append-only)

One entry per loop iteration. See `loop/LOOP.md` for the entry format.
Newest entries go at the bottom.

---
```

### 3.7 Kick it off

With the files in place, the entire migration is one prompt:

> Run the migration loop.

The `migration-loop.mdc` rule routes that to `loop/LOOP.md`, and the agent iterates
unattended. If the session dies, the same prompt resumes from the checkboxes and
journal. If the agent gets stuck, it writes a `BLOCKED` entry telling you exactly what
decision it needs — that is the only point where a human is required.

## 4. What actually happened in this session

The loop ran to completion in 7 iterations (one per task) with zero human
intervention and zero BLOCKED states. Excerpts from the real journal show the loop
absorbing failures on its own, within its retry budget:

- **T2** (1 retry): `hmac` 0.13 requires importing `hmac::KeyInit` for
  `new_from_slice`; the compile error was diagnosed and fixed.
- **T4** (2 retries): a module named `core` collided with Rust's built-in `core`
  crate (renamed to `hkdf`); a clippy lint (`manual_is_multiple_of`) failed the
  `-D warnings` gate and was fixed.
- **T5** (1 retry): the agent's shell exported `CARGO_TARGET_DIR` to a cache
  directory, so the Makefile couldn't find `libhkdf_hmacsha512.a`; fixed by pinning
  `--target-dir ../target` in the Makefile.
- **T7** (documented deviation): Bugbot needs a git diff and the repo had no commits,
  so the loop substituted an equivalent read-only review subagent and journaled the
  deviation. The review surfaced real improvements (run all 5 vectors through the FFI
  layer, enable the `zeroize` feature on `hmac`/`sha2` for HMAC-state wiping parity
  with `sodium_memzero`), which were fixed and re-gated.

Final acceptance: 20 Rust tests passing, clippy and fmt clean, and the original
unmodified `test_hkdf_hmacsha512.c` linked against the Rust staticlib printing
`Pass: test 0` through `Pass: test 4` with exit status 0 — no libsodium anywhere.

## 5. Using Cursor's Plan mode to automate the loop design

Everything in section 3 can itself be generated by the agent. That is how this
session actually went: the only substantial human input was one design prompt, and
three multiple-choice answers.

### Step 1: Ask for the design, not the code

Start a chat with a high-level request, for example:

> I'd like to migrate a library, whose interface, implementation and test code are in
> `hkdf_hmacsha512_c`, into a Rust crate in `hkdf_hmacsha512_rs`. I'd like to
> implement a "loop engineering" approach using Cursor, so that I can use rules,
> subagents etc. to complete the task with minimum supervision. I'd like to use
> markdown files for guiding Cursor as much as possible, and avoid manually prompting
> the agent. How should I design my loop?

The agent recognizes this as a design task with trade-offs and switches to **Plan
mode** (read-only: it explores but does not modify anything).

### Step 2: Let the agent research, then answer its decision questions

In Plan mode the agent read the C header, implementation, tests, and Makefile, then
asked exactly the decisions that materially change the plan (as structured
multiple-choice questions, not open-ended back-and-forth):

1. **Crypto backend** — pure-Rust RustCrypto `hmac` + `sha2` (recommended), libsodium
   bindings, or hand-rolled HMAC? *Chosen: RustCrypto.*
2. **Acceptance criteria** — full C ABI with the original C test linked against the
   Rust staticlib (recommended), or Rust-native API only? *Chosen: full C ABI.*
3. **Loop driver** — one kickoff prompt iterating over a markdown task list with
   state on disk (recommended), a timed background `/loop`, or hooks/automations?
   *Chosen: single-session kickoff.*

This is the highest-leverage moment for the human: three clicks fix the design space,
and everything downstream is mechanical.

### Step 3: Review the plan, then approve

The agent produced a plan document describing all five bootstrap files, the loop
flowchart, the subagent policy, and the operating instructions — essentially
section 3 of this tutorial in outline form, with a to-do list attached. Approving the
plan switched the agent back to Agent mode, where it:

1. Wrote `loop/SPEC.md`, `loop/TASKS.md`, `loop/LOOP.md`, `loop/JOURNAL.md`, and
   `.cursor/rules/migration-loop.mdc`.
2. Immediately kicked off the loop and ran it to completion (section 4).

### Why route the design through Plan mode?

- **The agent extracts the spec from the code, not from you.** The exact validation
  order, error codes, and edge cases in `SPEC.md` came from the agent reading the C
  source during planning. Writing that by hand is exactly the tedious, error-prone
  work you want to delegate.
- **Decisions get surfaced before any code exists.** Backend choice and acceptance
  criteria are expensive to change mid-migration; Plan mode forces them to the front.
- **The plan is itself a reviewable artifact.** You audit one markdown document
  instead of supervising dozens of edits.

## 6. Design principles to reuse

- **Separate the invariant from the mutable.** `SPEC.md` and `LOOP.md` are frozen;
  `TASKS.md` (checkboxes only) and `JOURNAL.md` (append-only) are the mutable state.
  The protocol explicitly says which is which.
- **Every task needs an objective gate.** "Done when `cargo test` passes" is
  verifiable; "done when implemented" is not. The strongest gate is end-to-end and
  external to the new code — here, the original C test binary linked against the Rust
  library.
- **Budget failure.** 2 retries per task, then BLOCKED with a diagnosis; a global
  iteration cap. An unattended agent without stop conditions can burn time
  indefinitely.
- **Make the journal the interface to the human.** You should be able to walk away,
  come back, read `JOURNAL.md` top to bottom, and know everything that happened —
  including deviations and their justifications.
- **Use an entry-point rule for resumability.** A description-triggered `.mdc` rule
  maps a one-line prompt to the protocol in any future session, so the loop survives
  crashes, restarts, and context loss.
- **Reserve subagents for review, not implementation.** Sequential, small tasks gain
  nothing from parallel subagents; an independent reviewer at the end (Bugbot or a
  read-only review subagent) catches what the implementer is blind to. In this run it
  found a genuine test-coverage gap and a zeroization parity issue.
- **Mark source material read-only.** The loop must never "fix" the C library or
  relax the spec to make its own gates pass.
