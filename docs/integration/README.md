# ROM integration

> [Doc map](../README.md) · [M64P spec](../spec/memory-l3-application-v0.md) · [Agent source](../../n64/agent/README.md)

How to make a game running on a real N64 readable and writable by a PC program, the way
an emulator's scripting API makes it readable and writable today — so that tools written
against an emulator (randomizer clients, trackers, practice tools) can run against the
console instead.

These guides are **not normative**. The wire format is
[memory-l3-application-v0.md](../spec/memory-l3-application-v0.md); what follows is how to put
it to use, and what went wrong the first times it was done.

---

## The shape of an integration

```
 tool written against an emulator
        │   (its own memory calls, unmodified)
 emulator-API stand-in  ─────────────  host-connector.md
        │   M64P requests over WebSocket
 multi64d  ──USB──  SummerCart64
        │   L3 over the PI bus
 M64P agent, inside the game ROM  ───  cart-agent.md, placing-the-agent.md
        │
      RDRAM
```

Three parts. multi64 supplies the first two for any tool, and the third for Archipelago's
clients:

| Part | Provided | Your work |
|---|---|---|
| **Agent** — serves M64P from inside the ROM | [`n64/agent/`](../../n64/agent/README.md) | Choose its RAM, a per-frame call site, and a ROM location; build and splice it in |
| **Bridge** — cart link over USB | [`multi64d`](../spec/daemon-api-v1.md) | Nothing |
| **Stand-in** — answers the tool's memory calls with M64P | For Archipelago's clients, [AP64](../../crates/ap64/README.md)'s [`ap64-connector`](../../crates/ap64-connector) | For any other tool, write it, following [host-connector.md](host-connector.md) |

The agent itself contains nothing about any game. Everything game-specific is **where** it
goes and **what calls it**, and that is almost all of the work.

---

## Before you start: three questions

1. **Can you build the game from source?** A decompilation that builds a matching ROM lets
   the agent be compiled in as its own segment, with the hook written in C. Without one,
   everything is placed by address in the binary. Both are proven; the second takes more
   care. See [placing-the-agent.md](placing-the-agent.md).
2. **Is the ROM you will run already modified?** Randomizers and mods ship their own code
   and data, and they tend to take exactly the spaces an agent would want: free ROM past
   the retail image, the Expansion Pak's first megabytes, dead functions. Measure against
   the **patched** ROM, never the retail one.
3. **How does the tool read memory?** If it goes through an emulator's scripting API
   (memory domains, frame advance, sockets), a stand-in can serve it unmodified. If it
   reads the emulator's process memory directly, look for a second way in before ruling it
   out: a tool may also speak a network protocol an emulator offers, and a stand-in can
   answer that. Archipelago clients that read memory through EmuLoader fall back to
   RetroArch's Network Commands when no emulator is running, which is how AP64 serves
   Donkey Kong 64's and Banjo-Tooie's clients
   ([host-connector.md §10](host-connector.md#10-serving-a-network-protocol-instead-of-a-script)).
   And a script that does no game logic, only moving packets between the tool and buffers
   in the game's RAM, can be replaced outright by a relay, which is how AP64 serves Star Fox
   64's client ([host-connector.md §11](host-connector.md#11-relaying-a-rom-that-speaks-for-itself)).
   A script in another emulator that only reads and writes memory can be stood in for the same
   way, which is how AP64 once served Pokémon Snap's client, before its world's 0.10.0, through
   a script written for Project64
   ([host-connector.md §12](host-connector.md#12-standing-in-for-an-emulators-memory-bridge-script)).
   A tool with none of these cannot be served this way. Check this first; it decides whether
   the rest is worth doing.

---

## Checklist

| # | Step | Guide |
|---|---|---|
| 1 | Confirm the tool reaches memory through an API a stand-in can serve | [host-connector.md](host-connector.md) |
| 2 | Produce the exact ROM you will run (seed, patch, options) | [placing-the-agent.md §1](placing-the-agent.md#1-start-from-the-rom-you-will-actually-run) |
| 3 | Measure free RAM during varied play, then rule candidates out statically | [placing-the-agent.md §2](placing-the-agent.md#2-find-ram-for-the-agent) |
| 4 | Pick one per-frame call site, and a place for the code it will call | [placing-the-agent.md §3](placing-the-agent.md#3-find-a-per-frame-call-site) |
| 5 | Build the agent for that address, splice it in, fix the CRC | [cart-agent.md](cart-agent.md), [placing-the-agent.md §5](placing-the-agent.md#5-build-and-splice) |
| 6 | Verify in an emulator with and without the Expansion Pak | [testing.md](testing.md) |
| 7 | Verify on hardware: `HELLO_ACK`, a peek of known state, then a real session | [testing.md](testing.md) |
| 8 | Soak | [testing.md](testing.md#6-soak) |

---

## What has been proven

On a SummerCart64, the same agent source has served thirteen commercial games through randomizer
clients, with location checks reaching a server and items arriving in game. They went in four
ways:

| Host | How the agent went in | What it added to the evidence |
|---|---|---|
| A game with an existing assembly payload | Relocatable object appended to the payload; the payload's frame hook retargeted | The protocol and the PI rules, under a game that loads from ROM constantly |
| A decompiled game, then a randomizer seed built on it | A segment of the decomp's own build; the agent moved when the randomizer's mod took its RAM | Liftability; that a mod changes where things can go |
| A game with no buildable source | Flat image, a hook stub in dead code, one retargeted `jal` | That none of the above needs a decomp |
| A compressed game whose patch loads its own block at boot | Flat image inside the range the patch's boot code already copies, so the stub copies nothing | That a frame hook is not always a safe place to copy from ROM ([placing-the-agent.md §5.5](placing-the-agent.md#55-when-something-already-loads-it)) |

Two things none of them has exercised: a **4 MB** console with the agent in the base RAM (every
one put it in the Expansion Pak), and a working cart other than the SummerCart64. EverDrive-64 X7
and PRO builds of the agent exist ([cart-agent.md §6](cart-agent.md#6-everdrive-builds-experimental)),
but no game has been played through either. Ocarina of Time's X7 build has been tried twice on an
X7: the first time its ROM never answered, and the second, on 2026-10-12, the agent answered every
request with the game left at its title screen, and the tester later reported an Archipelago client
connecting through it. The X7 driver has also worked on an X7 outside a
game, in [`n64/bringup`](../../n64/bringup/README.md)'s ROM. All of that was the driver before it
kept its place in the stream between calls and timed its waits; no cart has run it since.

## Guides

| Guide | For |
|---|---|
| [cart-agent.md](cart-agent.md) | What the agent needs, what it does to the machine, how to build it |
| [placing-the-agent.md](placing-the-agent.md) | RAM, the hook, the ROM, the loader and the CRC — with and without a decomp |
| [host-connector.md](host-connector.md) | Writing the emulator-API stand-in on the PC |
| [testing.md](testing.md) | The order to verify things in, and the traps met doing it |
