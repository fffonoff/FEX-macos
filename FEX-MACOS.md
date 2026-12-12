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

Each change is Apple-only, or takes effect only when a host turns on its
option or setting, so Linux and Windows builds behave as upstream's do.

- `WritePriorityMutex` waits and wakes with Darwin's `os_sync` (macOS 14.4
  and later), waking every waiter.

## Updating from upstream

Bring `main` up to date with upstream, then rebase `macos` onto it. Hosts
that move to the new base may need changes of their own: upstream's FEXCore
API is not stable.

FEX is MIT licensed; see LICENSE. The changes here are under the same license.
