# FEX for macOS

FEXCore, FEX's x86 JIT, for macOS arm64 hosts that embed it to run a 32-bit
x86 program's own code. It is not an emulator you run: the host is the
frontend, which maps the guest, handles its system calls and drives FEXCore.
Hosts take a commit of the `macos` branch. Nothing here supports iOS or
iPadOS.

**Not for upstream submission.** FEX's CONTRIBUTING.md says "No AI/ML/LLM/etc
code contributions", and the changes on this branch were written with an
LLM-based coding tool. Nothing here is to be submitted to FEX-Emu.

`main` follows upstream FEX-Emu/FEX. `macos` is upstream FEX at `72b2ff88a` (2026-09-24).

## This fork's changes

Except for the two bug fixes at the end of the list, each change is
Apple-only, or takes effect only when a host turns on its option or setting,
so Linux and Windows builds behave as upstream's do.

- `WritePriorityMutex` waits and wakes with Darwin's `os_sync` (macOS 14.4
  and later), waking every waiter.
- FEXCore builds on macOS arm64 as static libraries, with Darwin calls in
  place of Linux-only ones and the Linux frontends left out, along with their
  allocator setup (`SetupHooks`, `Setup48BitAllocatorIfExists` and the
  `GetHostVABits`, `StealMemoryRegion` and `CollectMemoryGaps` they use). The
  `EnableCodeCachingWIP` code cache is not loaded there.
- FEXCore's code memory (`VirtualAlloc` with `Execute`) is `MAP_JIT` and
  written only inside `ScopedJITWrite`. A host signed with the hardened runtime
  needs the `com.apple.security.cs.allow-jit` entitlement.
- The guards at the end of the code buffer and of the JIT's temporary buffer
  cover a 16K page (`FEX_GUARD_SIZE`). The code buffer's is a `PROT_NONE`
  mapping over its tail, since Darwin refuses `mprotect` on `MAP_JIT` memory.
- `FEX_GUEST_ADDRESS_WINDOW`, a CMake option, puts a 32-bit guest's 4 GB at a
  4 GB-aligned host base set with `Context::SetGuestAddressWindow`: guest
  address g is host address `base | g`. Such a build expects the host to set
  the window and keep the segment tables inside it. Thunks, `HandleCallback`
  and the disk cache do not translate addresses; a host leaves them unused.
- `VirtualDontNeed` zeroes pages with `MADV_ZERO`, since Darwin's
  `MADV_DONTNEED`, unlike Linux's, keeps their contents. The pages stay
  resident, and `MADV_ZERO` widens a range to whole 16K pages, so a host
  puts `CallRetStackBase` on a 16K boundary.
- RDTSCP and RDPID are offered only with a CPU index in TPIDRRO, as on
  Windows. A host leaves `SupportsCPUIndexInTPIDRRO` off: Darwin's TPIDRRO
  holds a TSD pointer, not a CPU index.
- A 64-bit guest stops FEXCore with an error, since the 64-bit register
  lists use x18, which Darwin zeroes whenever a thread enters the kernel.
- `SMCChecks` gains mode 3 (`writable`), on macOS only: like `full`, it checks
  code before every run, but only in blocks that hold writable code. A host
  reports as writable every range whose code can change.
- `FEX_SUSPEND_DOORBELL`, a CMake option, has the JIT check `SuspendDoorbell`
  outside Windows too, so that a host can suspend a thread as the Windows
  frontends do. Such a build expects the host to define it too, to clear the
  doorbell it sets and to handle the `brk #0xCAFE` raised at the next block
  entry or backward branch; a loop that a conditional jump closes within one
  multiblock is not checked.
- On every platform, a block compiled again because a branch did not reach
  no longer keeps the first attempt's debug data, which made
  `RestoreRIPFromHostPC` return a later guest instruction. Upstream still has
  this bug at `72b2ff88a`.
- On every platform, an instruction that cannot be decoded or fetched raises
  its fault in code that is checked before it runs. Its check compared an
  unset register, so FEXCore could compile it again without end. Upstream
  still has this bug at `72b2ff88a`.

The address window and the 16K guards follow the `tolkara/darwin-arm64` branch
of Tolkara's FEX (https://github.com/tolkara/FEX), redone here so that Linux
and Windows keep upstream's behavior.

## Building

FEXCore needs three of FEX's submodules; with the options below, the rest
can stay unfetched:

```bash
git submodule update --init --depth 1 External/fmt External/xxhash External/unordered_dense
```

A host configures the tree with these: fmt and xxhash built from their
submodules so that their static libraries are there to link, LTO off so that
the libraries hold machine code rather than LLVM bitcode, and the guest
address window on, since macOS leaves nothing below 4 GB for a 32-bit guest:

```
-DCMAKE_DISABLE_FIND_PACKAGE_fmt=ON -DCMAKE_DISABLE_FIND_PACKAGE_xxhash=ON
-DBUILD_TESTING=OFF -DENABLE_LTO=OFF
-DFEX_GUEST_ADDRESS_WINDOW=ON
```

A host that preempts guest threads adds `-DFEX_SUSPEND_DOORBELL=ON`.

It also sets `CMAKE_OSX_DEPLOYMENT_TARGET` to its own minimum macOS, 14.4 or
later, builds only the targets `FEXCore FEXCore_Base JemallocDummy fmt`, and
links the static libraries they produce: FEXCore, FEXCore_Base,
JemallocDummy, fmt, xxhash, softfloat_3e and cephes_128bit.

## Updating from upstream

Bring `main` up to date with upstream, then rebase `macos` onto it. Hosts
that move to the new base may need changes of their own: upstream's FEXCore
API is not stable.

FEX is MIT licensed; see LICENSE. The changes here are under the same license.
