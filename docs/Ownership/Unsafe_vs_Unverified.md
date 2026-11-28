# 🛡️ `unsafe` vs `unverified`

> **Status.** `unverified` is an **accepted design, not a shipped keyword**. It ships in **0.7**
> (`I3` in `PLAN.md`), together with the breaking change that strips `B1`/`B2` from `unsafe`
> (`I3b`). Provenance notes and `--warn-unverified-escape` land **after 0.7.0** (`I8`), not in it.
> Everything this page says about `unsafe` describes the compiler **today**, verified against
> the self-host sources at the cited lines; §5 says which of those capabilities go away in 0.7.

---

## 0. The rule this page is built on

**The compiler must never claim more than it knows.**

That rule is the reason this page exists at all. A diagnostic that guesses where a value came
from is worse than no diagnostic: it moves the programmer's attention to the wrong line. So
every note described in §4 is attached only when the compiler can prove the path, and is
dropped silently when it cannot.

---

## 1. Two keywords, two different jobs

`unsafe` and `unverified` are **not two severity levels of the same escape hatch**. They answer
different questions, and neither implies the other.

| The question you are actually asking | Keyword |
| :--- | :--- |
| "I need a raw pointer / `nullptr` / deref / `reinterpret_cast` here." | `unsafe` |
| "My ownership model is valid, but Ivy cannot express or check it here." | `unverified` |
| "Both." | Nest them explicitly, one per job. |

### Decision tree

```
Do you need to touch memory the type system does not describe?
  (raw pointer arithmetic, nullptr, deref, reinterpret_cast)
  ├─ yes → unsafe { ... }
  │        (and if you ALSO need borrow-check relief, wrap that part
  │         in unverified { ... } inside it, explicitly)
  └─ no  → Do you have a valid ownership contract Ivy cannot check?
            (arena, FFI handle, refcounted storage, C callback)
            ├─ yes → unverified { ... }
            └─ no  → stay in safe code; do not use either keyword
```

The important consequence: **`unverified` never grants a raw pointer, and `unsafe` is not a
general-purpose "stop checking ownership" switch.** Today it happens to behave like one in
the borrow checker — that is the overloading this design removes (see §6).

---

## 2. `unverified` is a promise, not immunity

```ivy
unverified {
    // code
}
```

is the programmer saying: *"I understand the ownership assumptions here. They are mine to
prove, and I take responsibility for them."* It is a **trust boundary**: verification for a
specific set of checks moves from the compiler to the author, for a specific region.

It is **not** a claim that the values inside are safe, and it does not turn a value into an
unconditionally safe value once it leaves the block.

What stays true inside an `unverified` block:

- A reference may still escape the block. Escape is allowed; the invariants that keep it
  valid are the author's.
- If the invariants are wrong, the compiler may not report it at the wrong line. It reports
  nothing, or reports somewhere else — see §4.
- Everything in §3 keeps running.

---

## 3. What the compiler still protects inside `unverified`

A common and dangerous misconception: *"inside `unverified`, the compiler stops protecting me."*
It does not. The keyword suppresses **one** group of diagnostics.

| Capability | `safe` | `unsafe` (from 0.7) | `unverified` (0.7) |
| :--- | :--- | :--- | :--- |
| Raw pointer / `nullptr` / deref / `reinterpret_cast` | ✗ | ✓ | ✗ |
| Borrow & lifetime diagnostics (`B1`) | ✓ | **✓ (runs)** | **suppressed, message only** |
| Borrow-state accounting (`B2`: `bsc_`, `ar_`) | ✓ | **✓** | **still runs** |
| MIR move-state guards (`C1`) | parity | parity | unchanged |
| Fixed-size array runtime bounds check (`C2`) | ✓ | **disabled** | still emitted |

Before 0.7, `unsafe` also switched `B1` and `B2` off by early return; that is the breaking
change in `PLAN.md` `I3b`. Code that relied on it must say `unverified { }`.

So inside `unverified`: drop and destructors are still emitted, code generation is unchanged,
bounds checks are still emitted, and the HIR use-after-move check still fires. `unverified`
changes no code generation at all.

### About `C1` and use-after-move

Ivy still rejects `use of moved-out variable` everywhere observably, because the **HIR** check
(`selfhost/hir/hir_builder.ivy:5338`) rejects the program before the MIR ever runs — on every
entry point: `app/main.ivy:614`, `app/pipeline.ivy:1118` (used by `codegen/cgdrive.ivy:72`), and
`mir/mirdrive.ivy:133`. The MIR-level move guard exists only for parity with the reference
implementation and is not reachable by a program that reaches the MIR stage.

Practical meaning for you: **do not rely on `unverified` to make MIR-only move checks lenient.**
It does not, and it is not supposed to.

---

## 4. The cost of suppression, and the provenance note

> **After 0.7.0 (`I8`), not 0.7.0.** `unverified { }` ships in 0.7.0 with suppression only; the
> note below is part of the 7.x line (`PLAN.md` §8) because it needs callee summaries to be
> trustworthy. Nothing in this section is a promise for 0.7.0.

### What you lose

If you get an ownership contract wrong inside `unverified`, there may be **no diagnostic at the
wrong line**. The consequence shows up at runtime, or as a diagnostic somewhere else in
otherwise-safe code.

### What the compiler gives back

When a diagnostic in safe code involves a value that passed through an `unverified` block, the
compiler attaches a **note** to it — never a warning of its own, never an error of its own:

```text
error: cannot borrow `buf` as mutable — it is already immutably borrowed
note: this value passed through an `unverified` block at src/arena.ivy:42
note: the ownership assumptions made there are the programmer's responsibility
```

Rules that make the note trustworthy:

1. **Only when provable.** Phase 1 attaches the note only for path shapes in a whitelist:
   direct identifier-to-identifier assignment within the same function, initialization from an
   expression containing the `unverified` block, and direct escape from the block. Field
   access, element access, calls without a callee summary, casts and pointers: **no note** —
   the compiler stays silent rather than guesses.
2. **All hops, in dataflow order.** If a value crossed several `unverified` blocks, every
   position is listed; the compiler does not pick the nearest one.
3. **A note is context, never a diagnostic.** It cannot fail a build on its own.
4. **Deterministic.** Provenance metadata is collected on every build; only the *display* is
   gated by a flag. Flipping the flag must never change semantics or the borrow-checking
   result, and must not make two builds of the same input disagree.
5. **No note does not mean no provenance.** Silence means "not provable", not "came through
   safe code".

---

## 5. What `unsafe` really does today

`unsafe` currently overloads five independent capabilities (raw-pointer privilege; borrow and
lifetime diagnostics; borrow-state accounting; MIR move-state guards; and runtime bounds-check
relaxation). Only the first is the reason the keyword exists. The rest is history being
grandfathered.

**0.7 changes this** (`PLAN.md` `I3b`): `unsafe` keeps only the raw-pointer privilege and
keeps the bounds-check relaxation (still named debt, still not part of its definition).
Borrow and lifetime diagnostics — `B1` — and borrow-state accounting — `B2` — stop being
suppressed by `unsafe`; code that relied on that must say `unverified { }`.

Two of them are worth knowing as a user (both still true **before** 0.7):

- **Borrow checking is off inside `unsafe`** — not merely quieter: the accounting that later
  diagnostics depend on is skipped too, which is why escaping a borrow out of an `unsafe` block
  can silently disarm a later check.
- **`unsafe` disables the runtime bounds check on fixed-size array indexing.** This is a named
  technical debt, not part of the definition of `unsafe`
  (`codegen/emitter.ivy:953`, reached from `:2489`; only fixed-size arrays are affected).
  Treat it as a current compiler behaviour you must not depend on.

---

## 6. Migrating code that already uses `unsafe`

Do not `sed` `unsafe` into `unverified`. The two keywords grant different things, and a block
that was written under the old rules may have been relying on the extra relaxation.

1. Run the audit (`--audit-unsafe`, Phase 0) and read each site's classification:
   `A` raw operation, `B1` borrow diagnostic, `B2` borrow state, `C1` move state,
   `C2` bounds-check relaxation.
2. If the site needs `A` → keep `unsafe`.
3. If the site only needs `B1` → convert to `unverified { }` **and re-run the tests**: with
   accounting back on, some previously silent escapes may now report a conflict downstream.
4. Never convert a site whose only purpose was silencing a message you did not understand.

---

## 7. When not to use `unverified`

- You need a raw pointer, `nullptr`, pointer arithmetic, or `reinterpret_cast` → `unsafe`.
- You want the compiler to stop warning you about something you have not reasoned about.
  That is the case this keyword is designed to make visible, not to hide.
- You need a per-function marker on a public API. `unverified fn` is **Phase 2 and not
  committed**; use the block for now.
- The ownership model actually expresses your case (lifetime annotations, `expected<T, E>`,
  `optional<T>`) — use the model, not the escape hatch.

---

## 8. A wrapper that legitimately needs `unverified`

```ivy
struct Arena {
    char* base;
    long used;
    long cap;

    // The arena owns every object it hands out; the returned reference is valid
    // for the arena's lifetime. Ivy cannot express "borrow from the arena", so
    // the contract is stated here and checked by review.
    const char& alloc(long n) {
        unverified {
            // SAFETY: `base` is a live allocation of `cap` bytes owned by the arena;
            // `used + n <= cap` is maintained by `reserve`, called by every allocator
            // entry point. The returned reference must not outlive `this`.
            const char& r = this.base[this.used];
            this.used = this.used + n;
            return r;
        }
    }
};
```

Two things to notice: the raw memory access is `unsafe` territory in principle, so a real
implementation nests `unsafe { ... }` for the pointer work and `unverified { ... }` for the
borrow contract — one keyword per job. And the `// SAFETY:` comment is the contract the
compiler no longer verifies; it is the only thing a reviewer can check against.

---

## 9. What to expect per phase

| Release | What you get |
| :--- | :--- |
| **0.7** (Phase 0) | `--audit-unsafe` classification and `--audit-mir-after-hir-error`; no language change |
| **0.7** (Phase 1) | `unverified { }` blocks, suppression limited to `B1`; **breaking**: `unsafe` loses `B1`/`B2`; this page goes *shipped* |
| **0.7.x** (Phase 2) | provenance notes for provable paths, `--warn-unverified-escape`, `unverified fn` **if** real public-API/FFI demand appears; provenance through callee summaries |

0.8 is libraries only: no new syntax, no language design changes.

`unverified fn` is not a committed feature. It is considered only when a concrete use case makes
the block-only form insufficient, and it is **not** part of 0.7.

---

## 10. Where the rules live

- Normative semantics, capability table and phase plan: `spec/ownership.md` §7.
- Implementation anchors: `hir/hir_builder.ivy:1159` (`require_unsafe`),
  `mir/mir_builder.ivy:1232/1313/1561/1669` (the four live `B1` diagnostics),
  `mir/mir_builder.ivy:1364/1397` (`B2` accounting), `codegen/emitter.ivy:953` (`C2`).
- `docs/Ownership/Unsafe_and_Casts.md` — what counts as a raw operation (`A`).
