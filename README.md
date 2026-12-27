# 💾 BASIC — Programs, Projects & a Commodore 64 Reference

![Language](https://img.shields.io/badge/language-BASIC-3273dc)
![Commodore 64](https://img.shields.io/badge/retro-Commodore%2064-a855f7)
![License](https://img.shields.io/badge/license-GPL--3.0-blue)

A collection of BASIC programs from college coursework and experiments with **Commodore 64 BASIC V2**. Browse small examples, practical class projects, and a Jupyter notebook reference to revisit classic BASIC commands.

> **A note on dialects:** BASIC varies between platforms. The Commodore 64 listings and the college-course programs are not necessarily interchangeable; use an interpreter or emulator that supports the dialect a program was written for.

## ✨ What's inside

- 🕹️ **Commodore 64 programs** — graphics, time utilities, conversions, scoring, and experiments
- 🎓 **Course projects** — introductory programs covering input, calculations, files, and simple records
- 📓 **Command reference notebook** — categorized C64 BASIC V2 commands with examples
- 📄 **Companion data files** — sample text files used by some coursework programs

## 🗂️ Repository map

| Path | Contents |
| --- | --- |
| [`Commodore 64/`](./Commodore%2064/) | C64 BASIC listings, including bowling scoring, screen drawings, time utilities, and color experiments. |
| [`BASIC college course/`](./BASIC%20college%20course/) | Coursework organized by project, with BASIC source and some sample data files. |
| [`C64_Basic_Commands.ipynb`](./C64_Basic_Commands.ipynb) | A categorized reference for program control, input/output, math, flow, graphics, sound, and memory commands. |
| [`LICENSE`](./LICENSE) | GNU General Public License, version 3. |

### A few projects

- **Bowling Series Scoring** — totals three games, calculates an average, and demonstrates file output.
- **Basketball Stats** — reads sample scores and calculates player and game totals.
- **ATM** — practices user input, conditional logic, and balance calculations.
- **Commodore 64 experiments** — includes screen drawings, color bars, conversions, and other small programs.

## 🚀 Getting started

There is no common build or installation step. Choose a compatible BASIC environment for the program you want to explore:

1. **For the C64 listings:** use a Commodore 64 or a C64 emulator with BASIC V2 support.
2. **For the coursework:** use a QuickBASIC-compatible interpreter for programs written in that dialect.
3. Open a `.bas` file in the matching environment and follow its prompts. Some programs expect their companion data files to be available in the program's working directory.
4. To browse the command reference, open `C64_Basic_Commands.ipynb` in Jupyter with a compatible C64 BASIC kernel. The notebook metadata names the kernel `c64-basic`.

The exact loading or transfer steps depend on the emulator or interpreter you choose.

## 🧪 Example

A tiny Commodore BASIC program, also represented in the command notebook:

```basic
10 PRINT "HELLO WORLD"
20 GOTO 10
```

This prints repeatedly until you stop the program in your BASIC environment.

## ⚠️ Compatibility notes

- These files come from different BASIC dialects and eras; syntax and available commands can differ.
- C64 programs that use `POKE`, `PEEK`, or `SYS` interact with platform-specific memory or routines. Run them in a compatible C64 environment.
- Programs that read or write files may rely on a particular filename or device setup; check the source and keep required data files accessible.

## 📜 License

This repository is distributed under the [GNU General Public License v3.0](./LICENSE).
