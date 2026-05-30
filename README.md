# 🏚️ Mad House

A faithful, mobile-friendly browser remake of **“Mad House”** — a type-in BASIC game from
**[*Creepy Computer Games*](https://usborne.com/us/books/computer-and-coding-books)** (Usborne Publishing, 1983).

> You're trapped in a weird house where everything moves — including the walls. If the
> doorways would line up, even for a moment, you could make a dash for freedom… before the
> footsteps pounding down the corridor catch up with you.

**▶ Play it:** https://SJFrontinus.github.io/mad-house/

## How to play

Three doorways (`> <`) sit in walls of stars. You escape only when **all three line up**.

| Control | Keys | Touch |
|---|---|---|
| **Top door** direction | `X` / `C` | ◄ / ► |
| **Bottom door** direction | `N` / `M` | ◄ / ► |
| **Centre door** | — | uncontrollable |

The centre doorway can't be steered — it randomly jumps every 25 footsteps. The footstep
counter (top-left) starts at 240 and ticks down; reach zero and the footsteps catch you.
Doors slide one column per tick and stick at the walls until you reverse them, so you have
to time the alignment.

## About this remake

A single self-contained `index.html` (vanilla JS, no build step, no dependencies). The game
logic is a 1:1 port of the original BASIC listing — same screen width, footstep count,
random centre-door jump, edge-clamping and win/lose conditions. The presentation adds a
green-phosphor CRT aesthetic (scanlines, glow, flicker), on-screen touch controls, and
optional footstep sound effects (a nod to the book's “experiments to try”).

Just open `index.html` in any modern browser.

## Credits

- Original game **“Mad House”** from **[*Creepy Computer Games*](https://usborne.com/us/books/computer-and-coding-books)**, published by **Usborne Publishing**. All credit for the original game design belongs to its authors and publisher.
- Browse Usborne's computer & coding books (several are free to download): https://usborne.com/us/books/computer-and-coding-books

This repository contains only an original re-implementation. The book itself is **not**
included or redistributed here.
