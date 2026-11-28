## Header

**Saturn, Ring, Lumen, Omni App, Omni OS (Jack Prosper)**  
Version 1 Revision 0  
2026 Nov 28 Sat - 2:23 PM (GMT-8)

> Saturn: high-level clarity for bare-metal engineering. Omni: the universal computer, powered by Saturn. Every app installs from readable source, runs natively without crashing, and never stops working. Open spec, closed core. Write once in Saturn, run anywhere Omni is installed or boots, restoring what it means to be "My Computer".

## Kickstarter - [Fund Saturn's Development](https://www.kickstarter.com/projects/aprosperingmage/saturn-and-omni-platform)

## How to Read This Specification

This specification combines two kinds of text. Normative text states rules in impersonal language, and the words "shall", "may", and "is" carry their usual force.

Informative text is written in the first person by Jack Prosper, the sole Engineer and architect of the Omni Platform, and explains the ideals and design intent behind the rules. Informative text adds no rule.

Where the two seem to disagree, the normative text decides. Where this specification discusses distribution, ownership, or permissions, the accompanying License Agreement governs. Writing the specification in strict, impersonal normative language ensures the rules are unambiguous and can outlast any single maintainer.

## When It Was Your Computer

I grew up in the days of GeoCities. When a page did something magical, a spinning star, a guestbook, a tiny game, you could right-click, choose View Source, and inspect every trick in plain text. You could read it, copy it, break it, and learn from it. That transparency shaped me.

Back then, the desktop icon holding your files was called My Computer. Years later, it became This PC. It was only a two-word change, yet it captured a shift in ownership.

Over time, our machines became less ours. Code disappeared into obfuscated black boxes. Prompts demanded permissions without explaining why. Modern operating systems arrive acting as though they are already compromised, watching what you do, forcing unapproved updates, and surrounding you with monthly subscriptions. At any moment, the vendor can quarantine a file it dislikes, forbid you from running it, and lock you out of your own work.

Phones fell even faster. During the early smartphone era, you could download a free utility that worked exactly as advertised, without ads, tracking, or lag. Now, storefront gatekeeping punishes developers over policy or ideology while exploitative, ad-heavy software thrives. Today, writing one simple program that runs identically on a desktop and a phone requires a dozen tools, slow compiles, platform fees, and storefront approval.

Consider a woman who builds a workshop behind her house, stocks it with her own tools, and hangs a sign over the door reading "My Workshop".

Years later, she wakes up to find the sign changed to "This Workshop".

A man with a clipboard visits it regularly now. He rearranges her tools, locks away her chisels because they look sharp, and offers to rent her a hammer by the month. She never sold the workshop; she simply stopped being the person who decided what happened inside it.

This platform exists because I refuse to accept that.

## Why I Built Saturn

My first workaround was writing applications as single, self-contained HTML files. They needed no installer, no store, and no approval, ran on both desktop and mobile, and remained readable in plain text. While it worked, browser-based software is slow, single-threaded, and constrained by sandboxes.

I knew real performance lived in C, a language that is stable, fast, and deeply understood. However, C carries decades of baggage: header files, raw pointers, `NULL`, manual heap allocation, and undefined behavior lurking behind ordinary arithmetic. It punishes every moment of carelessness.

So I am building Saturn alone; I decide what enters the platform.

Saturn is a systems language for a universal computer whose memory and execution are bounded, predictable, and safe. Designed for low complexity, high safety, and native speed, the entire language fits in an afternoon of reading. Good software is bottlenecked by human comprehension, and reversing modern complexity begins with a language people can actually read.

Inspired by NASA/JPL's Power of Ten rules for mission-critical spaceflight software, every loop is bounded and all program state lives in static pools and fixed-capacity sequences. Saturn relaxes strict prohibitions only where static proof replaces them, for instance, permitting direct recursion when the System can prove a depth bound.

## With Great Power...

We live in the age of AI decompilation, where compiled binaries stay secret only temporarily. Rather than fight that reality, Omni embraces it: every app installs from its `.saturn` source code, bringing "View Source" back for native software so you can inspect every line running on your machine. Authors retain full ownership of their own Saturn code and choose their own license terms for redistribution.

A company could build a File Explorer as a `.saturn` app that sits on top of the Omni host and hides that freedom from restricted user accounts. While I am personally against using Omni that way (beyond parental controls), it is technically possible, because I do not police how you decide to use "Your Computer".

It is possible to write malware and run it inside Omni, too. I will not claim otherwise, because that would be misleading about the power Omni entrusts to you, its Admin.

The advantage of installing from `.saturn` source is that you can download an official, trusted binary of the Omni App (starting in Phase 2) and inspect any program before running it, either yourself or with automated tools. If you find malicious or unwanted behavior, you can refuse to run it, or modify your local copy before compiling it.

## The Omni Platform

The Omni Platform spans four layers across three deliverables, transitioning from a Windows-hosted C backend to direct bare-metal assembly:

* **Saturn (`.saturn`):** A systems language engineered for low complexity, memory safety, and native speed.
* **Ring (`.ring`):** A deterministic, line-oriented intermediate representation emitted by the Saturn front end for human and machine auditing.
* **Backend, Lumen (`.c`) and Native Assembly (`.asm`):** In Phases 1 and 2, Lumen lowers Ring into standalone C11 compiled by TinyCC (`tcc`). In Phase 3, the native backend lowers Ring directly into auditable assembly and flat machine code for Omni OS.
* **Omni:** The host environment that executes compiled Saturn programs, whether via the Omni App on Windows or Omni OS on bare metal.

**Phases 1 & 2:**

```text
[Saturn Source]
---> [Ring IR]
---> [Lumen C11]
---> [TinyCC]
---> [Windows EXE / DLL]
```

**Phase 3:**

```text
[Saturn Source]
---> [Ring IR]
---> [Native Assembly]
---> [Omni OS Bare-Metal]
```

The Omni Core comprises the Omni App, Omni OS, the Phase 3 boot shims, and the System (Saturn > Ring > Lumen / Native Backend). Every specification of the Omni Platform is public under the MIT License, while the Omni Core remains proprietary and closed source, shipping as free compiled releases for personal and commercial projects under the Omni Platform License Agreement. Together, these layers form one coherent stack under one accountable developer.

## Open Spec, Closed Source

While every specification is public and every installed app carries its readable `.saturn` source, the Omni Core remains closed source.

Consider early railways: independent companies laid tracks at incompatible gauges, forcing passengers to switch trains and crews to reload freight by hand at every border. The same fragmentation happened with Linux, where unrestricted forking split developer momentum across hundreds of incompatible distributions.

Keeping the core binaries closed and unmodified preserves a single track gauge and prevents ecosystem splintering, while the public specification allows anyone to verify that the implementation obeys its own rules. Because the Omni App installs strictly from source, a closed-source app cannot exist on it without producing emulators.

## My Promises

These seven commitments are published here word for word, and I am accountable for every one of them:

* Every specification of the Omni Platform and its sub-systems is public under the MIT License, especially when a specific feature gets its own document.
* The Omni Core is proprietary and closed source, and its compiled releases are free to use for personal and commercial projects under the Omni Platform License Agreement.
* Every app's source travels with it so anyone can inspect what runs on their machine, while authors retain full rights to their own code and set their own license terms.
* Core releases contain no monetization that I personally benefit from: no advertisements, sponsorships, subscriptions, or paywalls.
* Hardware vendors and companies may contribute open-source Driver apps, written in Saturn, to support their devices on Omni App and Omni OS. Donated Drivers are MIT-licensed, open source, and free to modify.
* Omni is a platform for universal compute, and it is for everyone, including those I disagree with. Any person, business, organization, or agency may build on it to suit their needs without ideological gatekeeping; builders may implement accounts, memberships, launchers, stores, and currencies of their own.
* Nothing that runs today will ever stop running. Each major version of Saturn only adds.

## The Three Phases

Saturn and Omni roll out across three standalone milestones, and each phase is a working product on its own:

**Phase 1, The System:**  
The public specification and standalone Windows compiler pipeline (`saturn_to_c.exe`), which lowers Saturn source through canonical Ring IR into strict C11 and compiles it via TinyCC (`tcc.exe`) into a native Windows executable in milliseconds. Phase 1 includes a virtualized hardware harness so driver authors can write, step, and verify driver logic immediately.

**Phase 2, The Omni App:**  
A compact, closed-source C host (compiled into `omni_app.exe` via TinyCC) for Windows that behaves like a computer inside the computer. It installs `.saturn` apps from source, lowers them through Ring and Lumen, and compiles them via bundled TinyCC into native DLLs, or directly into host memory via `libtcc`, under strict resource, lifecycle, and scheduling laws such as `"Main Runs Once"` and `"Main Targets 60 Steps Per Second"`. Phase 2 provides a Driver Bridge that maps virtualized and host-bridged devices onto Saturn's hardware primitives.

**Phase 3, Omni OS:**  
Once Saturn driver apps cover storage, display, input, timers, and the processor itself, Omni removes both Windows and C from the stack. The System lowers Ring IR directly into native assembly and bare-metal machine code, booting directly onto hardware via a minimal proprietary per-architecture boot shim, putting "My Computer" back over the workshop door.

Phase 3 is an architectural direction rather than a fixed delivery guarantee, as broad device support depends on community and vendor drivers. However, the platform is engineered for bare metal from day one so that programs and drivers written for Phase 1 and the Omni App will run unchanged on Omni OS.

## Why Windows and TinyCC First

I chose TinyCC (`tcc`) and Windows deliberately as the fastest, lightest, lowest-friction path to a working toolchain.

Unlike GCC or LLVM, which require hundreds of megabytes of external toolchains, slow multi-pass builds, and complex environment setups, TinyCC is a compact executable with an integrated assembler and linker that generates Windows PE executables and DLLs in milliseconds.

Official releases of `saturn_to_c.exe` and `omni_app.exe` bundle TinyCC as a third-party open-source component under its own license, with zero external SDKs, installers, fees, or storefronts. Windows and TinyCC serve as a fast, pragmatic launchpad until Phase 3 eliminates external compilers altogether.

## Saturn Language Overview

The Author writes Saturn and the System enforces the rules. The first mention of a name defines it, and later mentions read or set it. Every definition and every parameter requires an initial value, and its type is fixed by its first concrete value. A name that is read before it is defined is an Error. A local variable that is defined and never read is an Error, catching typos and dead code early (top-level volatile and hardware-mapped declarations are exempt). Comments begin with `//` and run to the end of the line. Statements are separated by newlines or `|`.

A Saturn source file begins with its execution laws (`Omni(...)`) and compiler directives (`SaturnVersion`, `SaturnProject`, `SaturnAssumeWhole`, `SaturnAssumeDecimal`, `SaturnAssumeText`), declares its prefixes, enums, objects, sequences, functions (including `vip` functions), interrupt vectors, and top-level initialization statements, and ends at `Main`.

Saturn has no headers, no raw pointers, no `NULL`, no dynamic heap (`malloc`/`free`), no unbounded structures, no implicit threads, and no importable foreign libraries. Every loop is bounded, so every run of `Main` finishes. A Workload may run several programs at once, and each program occupies its own fixed memory.

## Terms

**The Engineer** is Alexander Jack Prosper, sole architect of the Omni Platform, who decides what enters the platform.

**The System** is the translator that enforces every rule in this document (Saturn, Ring, Lumen, Assembly).

**Saturn** is the systems programming language focused on ease of use and terse readability.

**Ring** is the line-oriented canonical intermediate representation emitted by the Saturn parser for human auditing. It is highly verbose and deliberate in its phrasing.

**Lumen** is the C11 code generator used in Phases 1 and 2 that emits guarded C11 source from Ring IR for TinyCC compilation.

**A program** is one running application, built from one source unit.

**A Workload** is the set of programs a host is running at the same moment.

**An object** is a record that lives in a fixed pool slot of a declared size, referenced through a 64-bit generation-validated handle.

**A sequence** is a fixed-capacity array declared with the `' ['` token, living in static program state or bound to an MMIO address.

**A walk** visits every live object of a type or every element of a sequence in order.

**A lane** is one stream of execution on one processor core. Omni may split a single Saturn app across multiple lanes when doing so is proven safe.

**A step** is one run of `Main`.

**A VIP function** is a function prefixed with `vip`, marking a critical section that Omni shall allow to finish before stopping the program.

**A law** is a directive (`Omni("...")`) that informs the host how the program shall be scheduled or handled. Multiple laws may be invoked in the program header.

**The host** is whatever runs the emitted code: the standalone executable in Phase 1, the Omni App in Phase 2, and Omni OS in Phase 3.

**A Warning** is a logged report of an activated runtime guard; the program continues, because Saturn apps are designed to never crash.

**An Error** stops compilation, and nothing is emitted.

Syntax errors are rejected during Saturn-to-Ring translation; semantic errors and unguardable operations are rejected during Ring-to-backend lowering. If a lowered C11 file still fails TinyCC compilation in Phases 1 or 2, that indicates a System bug or corrupted toolchain file.

## Directives and Metadata

A Saturn file declares its law and target assumptions at the top of the file:

```text
Omni("Main Runs Once")
SaturnVersion(1) | SaturnProject("Starlight") | SaturnAssumeWhole(int32_t)
SaturnAssumeDecimal(double)
SaturnAssumeText(32)
```

In Ring IR, these directives lower to explicit header lines:

```text
omni executes "Main Runs Once"
saturn version is 1
saturn project is "Starlight"
saturn assumes whole numbers are int32_t
saturn assumes decimal numbers are double
saturn assumes text buffers hold 32
```

## Application Lifecycle

Every Saturn program executes through a strict, deterministic four-stage lifecycle enforced by the host.

For single-fire apps declaring `Omni("Main Runs Once")`:  
`Setup > Run Main Once > Stop > Cleanup`

For periodic apps declaring `Omni("Main Targets N Steps Per Second")`:  
`Setup > Runs Per Sec Until Stopped > Stop > Cleanup`

**Setup** allocates the program's fixed static state block, initializes all pools, sequences, and top-level declarations, binds hardware or virtualized driver endpoints, and registers interrupt vectors.

**Run Main Once** executes `Main` a single time to completion, then immediately transitions to `Stop`.

**Runs Per Sec Until Stopped** dispatches `Main` at the declared cadence `N` times per second until the host, the user, or the program itself signals a stop.

**Stop** signals the program to halt. Any top-level `Main` code or non-`vip` function may be interrupted safely at the next step or loop boundary. In Phases 2 and 3, the host shall not advance to `Cleanup` until every in-flight `vip` function has resolved and returned.

**Cleanup** flushes runtime logs, unregisters interrupt vectors, releases host-bridged device handles, and reclaims the program's static memory block.

## Lexical Rules

Source files are UTF-8. Names are ASCII letters, digits, and underscores. They never start with a digit and are case-sensitive. Names beginning `sat_`, `SAT_`, or `Saturn` belong to the System, guaranteeing future additions will never collide with user code. Statements on the same line are separated by `|`.

Whole literals are decimal digits such as `2575`, hexadecimal digits after `0x` such as `0xFEE000B0`, or binary digits after `0b` such as `0b0001`. Decimal literals have digits on both sides of the point, such as `0.5`. Text literals are written in double quotes and support `{name}` interpolation.

Assignment uses `=` and compound operators `+=`, `-=`, `*=`, `/=`, and `%=`. Equality is written `is` and inequality is written `isnt`. Logical operators are `and`, `or`, and `not`.

Whitespace before delimiters is lexically significant for enum and sequence declarations: Ring identifies an enum declaration by the `' ('` token and a sequence declaration by the `' ['` token.

## Types and Prefixes

The first concrete value fixes a type. There are no implicit conversions.

**Whole (`int32_t` by default via `SaturnAssumeWhole`):** 32-bit signed integer. None value is `0`.

**Decimal (`double` by default via `SaturnAssumeDecimal`):** IEEE 754 floating-point number. None value is `0.0`.

**Text (`char[N]`):** Fixed-capacity UTF-8 buffer. Capacity is written after the name (`sigil 14 = "L"`) or taken from `SaturnAssumeText(32)`. None value is `""`.

**Truth (`T`, `F`, `W`):** Three-valued logic holding True (`T`), False (`F`), or Waiting/Unknown (`W`). None value is `W` (lowered to a destination's expected none value).

**Enum (`Name ( Member, Member2 = 5, ... )`):** 32-bit signed integer by default, or backed by a specified prefix (`u8 Coil ( Idle, Voice = 1, Irq = 3 )`). Ring looks for the `' ('` token (a space before the opening parenthesis) to recognize an enum declaration. Writing `Name( Member, ... )` without the leading space is an Error, because Ring parses it as a function call. None value is its first member (`0` by default).

**Custom Numeric Prefix (`SaturnPrefix`):** Bounded domain scalar declared with signedness and magnitude limit, such as `SaturnPrefix("heat", signed, 100)` or `SaturnPrefix("purity", unsigned, 1.0)`. `[heat]` maps to `-100..100` while `[purity]` maps to `0.0..1.0`, each backed by the smallest integer or floating-point type that fully represents the range.

**C-Width Prefix (`SaturnPrefixC`):** Direct mapping to exact scalar types for hardware and systems programming:

```text
SaturnPrefixC("u8", uint8_t)
SaturnPrefixC("u16", uint16_t)
SaturnPrefixC("u32", uint32_t)
SaturnPrefixC("f32", float)
SaturnPrefixC("addr", uintptr_t)
```

Explicit casts convert between numeric and prefix types using the `)>` cast operator:

```text
dose = whole)> potency
u8 drops = 0
drops = u8)> dose
```

## None and Three-Valued Logic

Every type defines a neutral none fallback, which is the value a failed guard produces or an uninitialized/invalid handle resolves to. The none of whole is `0`. The none of decimal is `0.0`. The none of text is `""`. The none of truth is `W`. The none of an enum is its first member. The none of a prefix is `0` (or `0.0` for decimal prefixes). The none of an object handle is the sentinel handle `{ gen: 0, slot: -1 }`.

The value `W` represents a waiting or unknown state, allowing `and`, `or`, and `not` to evaluate cleanly without forcing false certainty. A variable initialized to `W` (such as `reply = W` or `frequency = W`) lowers in Ring to `new variable, waiting, [name] is wait`; its concrete type is fixed by its first non-`W` assignment (or Truth if never assigned a non-Truth value), and it may be compared with `is W` or `isnt W`.

## Statements and Control Flow

A first mention such as `vials = 5` defines the variable, and a later `vials = 6` updates it. Compound assignments (`-=`, `+=`, `*=`, `/=`, `%=`) update existing variables in place, with `/=` and `%=` routed through zero-divisor guards (`SaturnGuardDiv` and `SaturnGuardMod`).

Conditionals use `if`, `else [condition]`, and `else`:

```text
if essence > 50.0 and reply isnt F { spill = F }
else essence > 0.0 or reserve > 0.0 { reply = F }
else { spill = T }
```

Bounded loops use `repeat` with a constant count or a whole variable, exposing the 0-based loop counter `i`, `skip` (continue), and `exit` (break):

```text
trials = 4
repeat with trials { exit }
repeat 6 { if i is 4 skip | if i is 5 exit | essence += 1.0 }
```

## Objects, Static Pools, and 64-Bit Generation Handles

An object type is declared with `ob` and a fixed pool capacity:

```text
ob Escrow = 2 { marks = 2 | credits = 100.0 }
ob Crew = 8 {
name = "Unsworn"
rank 14 = "Courier"
bond = Bond Asset
sworn = F
awake = T
vault = 2 [ Escrow ]
seals = 4 [ 1, 3, 3 ]
clauses 23 = 5 [ "Shelter at Starlight", "Speak Weekly" ]
}
```

Raw integer slot indices are vulnerable to stale-handle aliasing: if an object is dropped and its slot is reused by a new object, an old handle holding that slot index would silently read or mutate the wrong record. Saturn eliminates this entire class of bug with a 64-bit generation ID system.

In Lumen C11 and Phase 3 Assembly, each object type allocates:

* A static record array (`Crew_pool[cap]`) and constant initializer template (`Crew_init`).
* A parallel 64-bit generation table (`uint64_t Crew_gen[cap]`), initialized to `0`.
* A live-slot bitmap or flag array (`uint8_t Crew_alive[cap]`), initialized to `0`.
* A static O(1) free-slot stack (`int32_t Crew_free[cap]`, `int32_t Crew_free_top`), pre-populated with indices `cap - 1` down to `0`.
* A monotonic 64-bit generation counter (`uint64_t Crew_next_gen`), initialized to `1`.

Every object handle is a value type carrying both the 64-bit generation ID and the slot index:

```c
typedef struct {
    uint64_t gen;
    int32_t slot;
} SaturnHandle;
```

The structure above pairs an unsigned 64-bit generation counter with a 32-bit slot index. Because `Crew_next_gen` starts at `1` and increments on every claim, a single pool can perform over 18 quintillion claims (`2^64 - 1`) before a generation ID could ever repeat, making handle collisions practically impossible for the lifetime of any application.

**Claiming (`free Crew`):** Pops the top slot index from `Crew_free` via `SaturnClaim`, increments `Crew_next_gen`, records that 64-bit value in `Crew_gen[slot]`, sets `Crew_alive[slot] = 1`, copies `Crew_init` into `Crew_pool[slot]`, and returns `{ gen: Crew_gen[slot], slot: slot }`. If the pool is full, `SaturnClaim` logs a Warning and returns the none handle `{ gen: 0, slot: -1 }`.

**Accessing:** Fields may be accessed via handle (`layka sworn = T`) or direct 0-based slot index (`Crew 2 sworn = T`). Handle dereferences pass through `SaturnGuardHandle`, which verifies that `slot` is within `[0, cap - 1]`, `Crew_alive[slot]` is `1`, and `Crew_gen[slot]` equals `handle.gen`. If any check fails (stale, dropped, or uninitialized handle), the guard logs a Warning with file and line number, skips writes or returns the field's none value on reads, and continues safely. Direct slot accesses are clamped via `SaturnGuardIndex`.

**Walking (`all c are Crew { ... }`):** Iterates slot indices from `0` to `cap - 1` in deterministic ascending order, visiting every slot where `Crew_alive[slot]` is `1`. Because slots never relocate during drops, live handles remain valid across all drops and walks.

**Resetting (`clear Crew N`, `clear handle`):** Validates the handle or slot and restores `Crew_pool[slot]` to `Crew_init` (`SaturnClearHandle` / `SaturnClearSlot`) without changing its generation ID or removing it from the pool.

**Dropping (`drop Crew N`, `drop handle`):** Validates the handle or slot via `SaturnFreeHandle` / `SaturnFreeSlot`, restores the slot to `Crew_init`, sets `Crew_alive[slot] = 0`, pushes the slot back onto `Crew_free` in O(1) time, and resets a dropped handle variable to `{ gen: 0, slot: -1 }`. Any other copies of the dropped handle still floating in variables or arrays immediately fail the 64-bit generation check on their next access.

## Sequences

A sequence is a fixed-size array declared at top level, inside an object, or mapped to a hardware address. Ring identifies a sequence declaration by the `' ['` token:

```text
u16 screen = 2000 [ 0 ] at 0xB8000
u16 transcript = 2000 [ 0 ]
Clone(transcript, screen, 2000)
```

When fewer initializers are provided than the declared length, remaining elements zero-initialize (or initialize to the none handle `{ gen: 0, slot: -1 }` for object handle arrays such as `vault = 2 [ Escrow ]`).

## Functions and VIP Functions

A function is declared with a name, parameters with mandatory default values, and a block returning a value via `get`:

```text
Distill(amount = 0.0, grade = 1.0) { get amount * grade }
tincture = 0.0
tincture = Distill(4.0, 1.5)
Distill(1.0, 1.0)
```

Functions may also take enum or `W`-initialized parameters (`Oath(role = Bond W, weight = 1.0) { get weight }`) and serve as zero-argument interrupt service routines (`Timer() { ... }`).

**VIP Functions (`vip`):** Prefixing a function declaration with `vip` marks it as a Very Important Procedure:

```text
vip SealLedger(entry = 0) {
    get entry
}
```

In the declaration above, `SealLedger` is marked as a VIP function. In Phase 2 (Omni App) and Phase 3 (Omni OS), the host guarantees it will not stop a running app until all active `vip` functions have resolved and returned. Any function not marked `vip`, as well as top-level `Main` code, is therefore safe for Omni to interrupt at any safe point when stopping an app or preempting a lane.

When a program enters a `vip` function, the System emits an atomic increment on the program's `vip_in_flight` counter; on every exit path, it emits an atomic decrement. Because Saturn enforces bounded loops and proven recursion depths, every `vip` function is guaranteed to terminate in finite time, ensuring a program can never hold the host hostage during `Stop`.

## Parallel Without Thinking About It

Picture a scriptorium with sixty-four scribes. Before work begins, the abbot verifies that every scribe has an independent page with no shared margins or ink; if he cannot guarantee isolation, he refuses to start and explains why. Once underway, nobody waits on anyone else, and afterward the pages are bound in exact sequential order. The finished book is identical whether one scribe worked or sixty-four.

Saturn executes parallel walks the same way. You write ordinary sequential logic, and Omni distributes the walk across available CPU cores, but only if the compiler proves each branch touches exclusively its own data. You never write locks or debug timing bugs that appear only on higher core counts.

At the system level, a Workload groups multiple programs running concurrently.

## The Omni Parallel Scheduler and the Hyperspace Protocol

Aboard the relay station Meridian-9, the jump-gate controllers operate under one iron law: never collapse a hyperspace tunnel while a manned spacecraft is in transit.

At 04:00 station time, a power-grid reconfiguration ordered Gate Four to shut down. Uncrewed cargo drones waiting at the entry beacon were halted instantly, their engines cut, their manifests shelved for the next window. They could be paused or restarted without consequence. Inside the tunnel, however, the medical shuttle Aegis was mid-transit between sectors. The gate controller did not sever the conduit. It locked the entry beacon so no new ships could enter, held the tunnel walls steady, and waited the four hundred milliseconds it took for Aegis to clear the exit aperture. The moment the transit sensor dropped to zero, Gate Four collapsed cleanly and entered maintenance.

The Omni App scheduler obeys the exact same law. Top-level `Main` code and ordinary functions are the cargo drones, safe to halt at any step boundary. Functions marked `vip` are the manned spacecraft in transit. Omni will never collapse an app's execution tunnel while a `vip` function is in flight.

Under the hood, the Omni App parallel scheduler is designed to be both lock-free on the hot path and strictly deterministic:

* **Fixed Core-Pinned Lanes:** At startup, Omni creates one worker lane per physical CPU core (or a configured lane count). No threads are ever spawned or destroyed while a Workload is running.
* **Static State Isolation:** Every running app owns a contiguous, cache-line-aligned static state block allocated once during `Setup`. Because Saturn programs share no implicit memory, two apps running on adjacent lanes cannot cause false sharing or data races.
* **Lock-Free Work-Stealing and Paced Dispatch:** Each lane maintains a fixed-capacity ring buffer of ready steps and parallel walk slices. A high-resolution pacing timer feeds periodic apps (`Omni("Main Targets N Steps Per Second")`) into lane queues on their exact target cadence, while single-fire apps (`Omni("Main Runs Once")`) run immediately on the least-loaded lane. Idle lanes steal parallel walk slices from busy lanes using atomic head/tail indices with zero mutexes.
* **Safe Preemption and VIP Draining:** Each app's control block holds two atomic 32-bit fields: `stop_requested` and `vip_in_flight`. When Omni transitions an app to `Stop`, it atomically sets `stop_requested = 1`. Ordinary functions and `Main` check this flag at step boundaries and yield immediately. If `vip_in_flight > 0`, the scheduler refuses to run `Cleanup` and keeps the app's lane slot open until the active `vip` functions decrement `vip_in_flight` to `0`. Once drained, Omni collapses the tunnel and executes `Cleanup`.
* **Deterministic Reduction:** When a single app's parallel walk splits across multiple lanes, each lane writes only to its proven-disjoint object slots or sequence indices. A lightweight atomic barrier joins the lanes before the next sequential statement executes, guaranteeing identical observable results on one core or sixty-four.

## Hardware, MMIO, Atomics, Bitwise, and Interrupt Primitives

Saturn Version 1 is a systems language built to write operating systems and device drivers from day one. In Phases 1 and 2, Lumen lowers these primitives to volatile C11 and TinyCC-compatible inline assembly helpers; in Phase 3, they lower directly to native machine instructions and static ISR tables.

Driver development is supported across all three phases so authors can begin writing and testing real drivers immediately:

* **Phase 1 (Virtual Hardware Harness):** Standalone executables compiled by `saturn_to_c.exe` can link against a deterministic virtual bus shim (`-DSAT_VIRTUAL_BUS`). Port reads/writes (`Learn`, `Share`), MMIO addresses (`at`), and `SaturnInterrupt` handlers route to an in-memory mock device register file and scriptable interrupt injector, allowing full unit testing of driver logic, bitfields, and ISR state machines on Windows without kernel privileges.
* **Phase 2 (Omni App Driver Bridge):** Inside `omni_app.exe`, drivers run as first-class Saturn apps connected to the host's Driver Bridge. Omni App maps virtualized devices (framebuffer, keyboard/mouse ring buffers, high-resolution timers, virtual block storage) and opt-in host-bridged hardware (serial, HID, and user-mode USB endpoints) onto the exact same Saturn MMIO, port, and interrupt primitives.
* **Phase 3 (Omni OS Bare Metal):** The exact same `.saturn` driver source compiles through the native assembly backend and binds directly to physical MMIO, CPU I/O ports, and the hardware IDT with zero source modifications.

**Volatile & MMIO Placement (`!` and `at`):** Prefixing a declaration with `!` marks it volatile. Appending `at <address>` binds a scalar or sequence directly to a physical memory-mapped I/O address:

```text
! u32 pulses = 0
! u32 eoi = 0 at 0xFEE000B0
! squelch = 0 at W
u16 screen = 2000 [ 0 ] at 0xB8000
```

In Lumen C11, placed scalars emit as dereferenced volatile pointer macros (or virtual bus accessors under `-DSAT_VIRTUAL_BUS`) and placed sequences emit as typed volatile pointers. In Phase 3 Assembly, they resolve directly to uncached memory operands at fixed physical addresses.

**Port I/O and Processor Control:** `Learn(port)` reads an 8-bit value from hardware I/O port (`inb` on x86); `Share(port, value)` writes an 8-bit value to hardware I/O port (`outb` on x86); `Settle()` executes an I/O wait / synchronization barrier; `Hush()` disables hardware interrupts (`cli` on x86); `Listen()` enables hardware interrupts (`sti` on x86); `Rest()` halts the processor until the next interrupt (`hlt` on x86). Non-x86 targets lower these to their architectural equivalents.

**Lock-Free Atomics:** `Glance(target)` atomically loads a 32-bit unsigned value; `Plant(target, val)` atomically stores a 32-bit unsigned value; `Tally(target, amt)` atomically adds `amt` to `target` (`lock xaddl` on x86); `TradeIf(target, expected, replacement)` performs an atomic compare-and-swap returning Truth (`_Bool` in C11; `lock cmpxchgl` on x86). In Phases 1 and 2, Lumen emits inline assembly wrappers so TinyCC compiles lock-free operations cleanly without external runtime dependencies.

**Raw Memory and Type Sizing:** `Recall32(addr)` reads a `uint32_t` from `volatile uint32_t *` address `addr`; `Record32(addr, val)` writes a `uint32_t` to `volatile uint32_t *` address `addr`; `Clone(dst, src, count)` copies `count` elements from `src` to `dst` via `SaturnClone`; `Measure(Type)` evaluates to `(uint32_t)sizeof(Type)`.

**Bitwise and Bitfield Operations:** `Mask(v, b)` (`v & b`); `Merge(v, b)` (`v | b`); `Toggle(v, b)` (`v ^ b`); `Invert(v)` (`~v`); `ShiftLeft(v, c)` and `ShiftRight(v, c)` (guarded shifts returning `0` when `c < 0` or `c >= 32`); `Raise(v, bit)` and `Lower(v, bit)` (sets or clears `bit`); `Probe(v, bit)` (tests `bit`, returning Truth / `_Bool` in C11); `Pluck(v, low, width)` (extracts `width` bits starting at bit offset `low`); `Graft(v, low, width, field)` (inserts `width` bits of `field` at bit offset `low`).

**Interrupt Vector Routing (`SaturnInterrupt`):** `SaturnInterrupt(vector, Handler)` registers a zero-argument Saturn function directly into the static ISR dispatch table:

```text
SaturnInterrupt(32, Timer)
SaturnInterrupt(33, Keyboard)
```

Lumen emits:

```c
typedef void (*SaturnIsrFn)(void);
typedef struct { uint32_t vector; SaturnIsrFn handler; } SaturnIsrRoute;
static const SaturnIsrRoute saturn_isr_table[2] = {
    { 32u, Timer },
    { 33u, Keyboard }
};
```

In Phase 3 Assembly, `SaturnInterrupt` wires `Timer` and `Keyboard` directly into the hardware Interrupt Descriptor Table (IDT) or architecture exception vector table with automatic register save/restore epilogues.

## Nothing Can Crash Is a Design, Not a Slogan

The System holds itself to a higher standard than user code. Every ordinary operation in Saturn is either proven safe at compile time or protected at runtime by inline guards. In Phases 1 and 2, Lumen emits standalone C11 including only `<stdint.h>`, `<stddef.h>`, and `<stdarg.h>`, compiling cleanly under TinyCC:

```bash
tcc -std=c11 -Wall -Werror demo.c -o demo.exe
```

Because Ring IR sits between Saturn and the backend as human-auditable text, anyone can trace every translation step, whether through Lumen C11 in Phases 1-2 or emitted assembly in Phase 3.

Every emitted binary enforces runtime safety through inline guard routines:

```text
SaturnGuardWholeBounds(val, lo, hi)
SaturnGuardDecimalBounds(val, lo, hi)
SaturnGuardDiv(num, den)
SaturnGuardMod(num, den)
SaturnGuardIndex(idx, len)
SaturnGuardHandle(handle, gens, alive, cap)
SaturnCopyText(dst, src, cap)
SaturnClone(dst, src, bytes)
SaturnClaim(pool, gens, alive, free_stack, free_top, next_gen, cap, init, elem_sz)
SaturnClearSlot(pool, alive, slot, cap, init, elem_sz)
SaturnClearHandle(pool, gens, alive, handle, cap, init, elem_sz)
SaturnFreeSlot(pool, gens, alive, free_stack, free_top, slot, cap, init, elem_sz)
SaturnFreeHandle(pool, gens, alive, free_stack, free_top, handle, cap, init, elem_sz)
```

**Safe arithmetic:** Division or modulo by zero never traps; `SaturnGuardDiv` and `SaturnGuardMod` return `0` (or `0.0` for decimals).

**Clamped indexing:** Out-of-bounds sequence or pool slot accesses never fault; `SaturnGuardIndex` clamps indices to `[0, len - 1]` (or `0` when `len <= 0`).

**Generation-safe handles:** Stale, dropped, or uninitialized object handles never alias live records; `SaturnGuardHandle` validates the 64-bit generation ID and resolves invalid accesses to none.

**Bounded text:** Text copies never overrun buffers; `SaturnCopyText` truncates at `cap - 1` bytes and always writes a trailing `'\0'`.

**Deterministic decimals:** Decimal instructions emit standard IEEE 754 scalar operations without fused multiply-add contraction so results remain identical across decades and hardware.

When a runtime guard triggers, the program logs a plain-English warning with the exact file name and line number, resolves to none, and continues running. A language with no crashes, no data races, and no hidden allocations forgives beginner mistakes without concealing them.

The Omni App runs apps inside its host process for maximum performance. That architecture depends entirely on the System's guarantees holding true, which is why the compiler pipeline receives the heaviest testing. If the runtime ever fails a language invariant, the bug belongs to the System, never the app author.

## Built for Omni From Day One

Picture a busy harbor where every ship declares its cargo, crew, and draft before entering. The harbor master assigns each vessel a berth once, knowing exact space requirements up front so hundreds of ships operate without collision.

Omni is that harbor. Saturn makes seven strict guarantees to its host, and every one of them follows from rules stated in this document:

* Every run of `Main` and every `vip` function terminates via bounded loops and proven recursion depths.
* All memory is statically fixed at compile time with zero dynamic heap allocation.
* Native stack usage is bounded and known prior to execution.
* External interaction occurs exclusively through declared ports, MMIO addresses, or the host interface.
* Runtime guards prevent hardware faults, crashes, and stale-handle aliasing across arithmetic, indexing, and pools.
* Every parallel walk is proven race-free, and shared state uses explicit sequential-consistency atomics.
* Programs inside a Workload share no implicit memory, so none can disturb another.

## Example: Starlight (Reference Pipeline Program)

This Saturn program exercises directives, variables, guards, functions, `vip` functions, enums, 64-bit generation-tracked object pools, custom prefixes, casts, bit manipulation, volatile MMIO placement, port I/O, atomics, bitfield pluck/graft, and interrupt routing across Saturn, Ring, and the target backend. Chapters 5 and 6 demonstrate driver primitives testable via the Phase 1 Virtual Hardware Harness, the Phase 2 Driver Bridge, and Phase 3 bare-metal hardware.

```text
Omni("Main Runs Once")
SaturnVersion(1) | SaturnProject("Starlight")
SaturnAssumeWhole(int32_t) | SaturnAssumeDecimal(double)
SaturnAssumeText(32)

// ---------------------------------------------------------------
// Chapter 1: The Starlight Inn, Starfall village.
// Layka, alchemist and researcher, is its only lodger.
// ---------------------------------------------------------------

Log("The Starlight Inn stirs. Layka lights the athanor.")
alchemist = "Layka"
sponsor = "Fosin Larx"
title = "Grand Broker of Binding Deals"
vials = 5
essence = 82.5
lodged = T
sigil 14 = "L"
vials = 6
Log("Alchemist {alchemist} shelves {vials} vials under sigil {sigil}.")
Log("{sponsor}, called Broker, {title}, stands as her Sponsor.")

// The Remote Speech Device has been silent for days. No reply yet.
reply = W
if lodged is T and reply is W {
    Log("No word from Broker. The Inn is very quiet.")
}

// Distilling starfall essence: a drop for the tincture, then doubled
// over the flame, then split four ways for the week's experiments.
essence -= 2.5
vials += 1
essence *= 2.0
essence /= 4.0

// Her research calendar turns through eight moon phases.
moon = 9
moon %= 8
moon = (moon + 1) % 8
Log("Moon phase {moon} of 8.")

// If the essence runs thin, she stops waiting on Broker and works alone.
spill = F
reserve = 30.0
if essence > 50.0 and reply isnt F { spill = F }
else essence > 0.0 or reserve > 0.0 { reply = F }
else { spill = T }
if spill is T { Log("The crucible ran dry.") }

// ---------------------------------------------------------------
// Chapter 2: The Tincture.
// ---------------------------------------------------------------

Distill(amount = 0.0, grade = 1.0) { get amount * grade }
tincture = 0.0
tincture = Distill(4.0, 1.5)
Distill(1.0, 1.0)
Log("Layka bottles {tincture} drams of tincture.")

// The Remote Speech Device on Broker's desk shows one of three moods.
Omen ( Calm, Flicker = 5, Static )
signal = Omen Flicker
if signal is Omen Static { signal = Calm }

// Every deal Broker binds names an Asset and a Sponsor.
Bond ( Asset, Sponsor )

// ---------------------------------------------------------------
// Chapter 3: The Ledger of Binding Deals.
// Crew is Broker's book of everyone bound under his word.
// ---------------------------------------------------------------

ob Escrow = 2 { marks = 2 | credits = 100.0 }
ob Crew = 8 {
name = "Unsworn"
rank 14 = "Courier"
bond = Bond Asset
sworn = F
awake = T
vault = 2 [ Escrow ]
seals = 4 [ 1, 3, 3 ]
clauses 23 = 5 [ "Shelter at Starlight", "Speak Weekly" ]
}

// Layka rehearses the binding words four times, but stops after the first.
trials = 4
repeat with trials { exit }
repeat 6 { if i is 4 skip | if i is 5 exit | essence += 1.0 }

all c are Crew { c awake = T }

layka = free Crew
larx = free Crew
forger = free Crew

// Someone forged a seal and claimed to be sworn under Broker.
Crew 2 sworn = T

layka name = alchemist
layka sworn = T
larx {
    name = sponsor | rank = "Grand Broker"
    bond = Sponsor | sworn = T
}

// Broker voids the forgery, wiping the page of its contents.
// (Using "drop" on entries "clears" them, but I'm paranoid!)
clear forger
drop forger

// A night courier is hired to carry the next sealed message,
// then dismissed when Broker decides to fix the device himself.
courier = free Crew
courier rank = "Night Runner"
drop Crew 2

// The device's frequency is unknown until Broker tunes it.
frequency = W
frequency = 90
if frequency is W { frequency = 0 }

// An oath weighs differently for an Asset and a Sponsor.
vip Oath(role = Bond W, weight = 1.0) { get weight }
Oath(W, 1.0)
pledge = 0.0
pledge = Oath(Sponsor, 2.0)
Log("Broker renews his pledge at weight {pledge}, on frequency {frequency}.")

// ---------------------------------------------------------------
// Chapter 4: The Assay.
// ---------------------------------------------------------------

SaturnPrefix("heat", signed, 100)
SaturnPrefix("purity", unsigned, 1.0)
SaturnPrefixC("u8", uint8_t)
SaturnPrefixC("u16", uint16_t)
SaturnPrefixC("u32", uint32_t)
SaturnPrefixC("f32", float)
purity potency = 0.5
heat crucible = -20
ob Assay = 4 { purity reading = 0.0 | f32 history = 8 [ 0.0 ] }
Log("The crucible sits cold at {crucible}.")

// A half-pure potion rounds down to zero whole doses. Layka sighs.
dose = 0
dose = whole)> potency
u8 drops = 0
drops = u8)> dose
Log("Doses ready: {drops}.")

// Protective wards etched on the Inn door, one bit per rune.
wards = 0b0001
wards = Merge(wards, 0x04)
wards = Raise(wards, 7)
glowing = F
glowing = Probe(wards, 7)
if glowing is T { Log("The seventh ward glows. Someone is calling.") }

// ---------------------------------------------------------------
// Chapter 5: Broker's Workbench.
// The Remote Speech Device crackles and drops Layka's voice.
// Broker opens the casing and writes a driver to find out why.
// ---------------------------------------------------------------

! u32 pulses = 0
! u32 eoi = 0 at 0xFEE000B0
! squelch = 0 at W
u16 screen = 2000 [ 0 ] at 0xB8000

// Read the carrier status, wake the speech coil, let the line settle.
u8 carrier = 0
carrier = Learn(0x64)
Share(0x60, 0xF4)
Settle()

// Count heartbeats; if the counter still reads zero, force it to nine.
Tally(pulses, 1)
heard = 0 | heard = Glance(pulses)
tuned = F | tuned = TradeIf(pulses, 0, 9)
if tuned is T { Log("The pulse counter was stuck at zero. Broker kicked it.") }

// Save whatever garbled words are on the glass before they scroll away.
u16 transcript = 2000 [ 0 ]
Clone(transcript, screen, 2000)

// Inspect the interrupt controller registers directly.
SaturnPrefixC("addr", uintptr_t)
addr apic = 0xFEE00000
u32 pulse_reg = 0
pulse_reg = Recall32(apic + 0x20)
Record32(apic + 0xB0, 0)
Log("Controller register reads {pulse_reg}.")

// How much memory does one page of the ledger take?
u32 ledger_bytes = 0
ledger_bytes = Measure(Crew)
Log("One ledger page weighs {ledger_bytes} bytes.")

// The coil's status byte packs its mode into two bits.
u8 Coil ( Idle, Voice = 1, Irq = 3 )
voice = 0
voice = Pluck(carrier, Coil Voice, 2)
carrier = Graft(carrier, Irq, 5, 9)
Log("Coil voice bits {voice} after {heard} pulses.")

// Route the device's heartbeat and keypad into Broker's handlers.
SaturnInterrupt(32, Timer)
SaturnInterrupt(33, Keyboard)
u8 key = 0
ringing = F
Timer() { Tally(pulses, 1) | eoi = 0 }
Keyboard() { key = Learn(0x60) | ringing = Probe(key, 7) | eoi = 0 }

// ---------------------------------------------------------------
// Chapter 6: The Line Opens.
// Broker quiets the device, opens the line, and waits for
// the Starlight Inn to call. A thousand heartbeats, no more.
// ---------------------------------------------------------------

Main { Hush() | Listen() | repeat 1000 { Rest() } }
```

## Phase 2: The Omni App

The Omni App (`omni_app.exe`) owns a fixed set of lanes, one per processor core, and executes a Workload of Saturn programs on them.

It installs strictly from `.saturn` source and never executes external binaries it did not compile locally. Installing a program copies its source into `apps/<name>`, lowers it through the bundled Saturn > Ring > Lumen compiler, and compiles the emitted C11 into a Windows DLL via TinyCC (`-DSAT_OMNI`):

```bash
tcc -std=c11 -Wall -Werror -shared -DSAT_OMNI -o demo.dll demo.c
```

Each app lives in a self-contained directory holding its source, audited Ring IR, lowered C code, compiled DLL, and runtime log.

```text
# ==============================
Phase 1

saturn_to_c.exe
demo.saturn
system\omni\license.txt
system\tcc\

Drag demo.saturn onto saturn_to_c.exe:
demo.ring
demo.c
demo.exe

Run demo.exe:
demo.txt (log)

# ==============================
Phase 2

omni_app.exe
system\omni\license.txt
system\tcc\

apps\demo\o.saturn
apps\demo\o.ring
apps\demo\o.c
apps\demo\o.dll
apps\demo\log.txt
```

At launch, the Omni App verifies that the program's fixed memory and native stack fit within available resources, runs `Setup` to allocate its static state block once, schedules `Main` according to its `Omni(...)` laws, drains any active `vip` functions during `Stop`, and releases resources during `Cleanup`.

## Phase 3: Omni OS and the Saturn-to-Assembly Path

Omni OS removes Windows and C from beneath the Omni App. A minimal proprietary boot shim, written in assembly for each processor family, initializes the CPU cores, sets up paging, starts the lanes, and transfers control to Omni. Above the boot shim, every application, device driver, and user-facing component is a Saturn program lowered directly from Ring IR into native assembly and flat machine code.

Drivers are ordinary Saturn programs built using the Version 1 hardware primitives. Because a driver's memory is fixed, its loops are bounded, and its guards never crash, a driver cannot corrupt or take down the programs running beside it.

## Why Assembly Fulfills the Omni Mission

Replacing the external C toolchain with a direct Ring-to-Assembly backend in Phase 3 turns Omni from a hosted runtime into a sovereign computing architecture:

**Zero External Toolchain Dependencies:** Shipping a third-party C compiler means bundling code the Omni architect did not write or audit. Lowering Ring IR directly to native assembly brings 100% of the translation pipeline, from `.saturn` source to raw CPU opcodes, inside the closed, verified Omni Core.

**View Source Down to the Bare Metal:** On Omni OS, every installed application or driver sits on disk alongside its `.saturn` source, its canonical `.ring` IR, and its emitted `.asm` listing. Users can inspect the exact machine instructions generated for every line of Saturn code without decompilers or black-box optimizer obfuscation.

**One-to-One Hardware Primitives Without C Undefined Behavior:** Traditional C compilers carry decades of aliasing rules, undefined behavior traps, and calling-convention overhead designed for dynamic heap programs. Because Saturn enforces bounded loops, fixed static pools, and explicit machine-width prefixes, Ring IR maps directly onto CPU registers and instructions without volatile pointer hacks or compiler intrinsics.

**Radical Toolchain Speed and Simplicity:** Because Saturn forbids dynamic linking, external libraries, and arbitrary stack growth, Omni OS needs no complex ELF/PE linker or multi-pass optimizing compiler. A compact, deterministic per-architecture assembler resolves static pool offsets at fixed memory addresses and emits flat, ready-to-run machine code in microseconds.

**True Hardware Sovereignty:** With Saturn compiling directly to bare-metal assembly, no external vendor, operating system, or third-party compiler ecosystem stands between the user and their processor. The platform becomes self-hosting, self-auditing, and permanently immune to external toolchain deprecation.

## Software That Never Stops Running

For Omni to endure, code written today must never break. Future major versions may introduce new keywords, intrinsics, and laws, but shall never remove syntax or alter the observable behavior of existing valid programs.

Normatively, an Omni host at major version `N` shall accept every program declaring `SaturnVersion(1)` through `SaturnVersion(N)`, and shall compile each file under the semantics of its declared version. Future reserved names shall remain within the System prefix space (`sat_`, `SAT_`, `Saturn`) or be gated by declared version, enforcing total backward compatibility from day one.

## Closing

Our computers slipped out of our hands one renamed icon, nagging prompt, and quarantined file at a time. The way back is not another black box with a friendlier logo; it is code you can read, rules you can audit, and a platform that cannot revoke your own work. A Workload is many programs running side by side, none able to disturb another. Omni will run all of them, first on Windows via TinyCC, and then directly on bare metal via native assembly, so the sign over the workshop door can read "My Computer" again.
