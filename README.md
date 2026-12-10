# sinclair-zx81-ula

The Sinclair ZX81 ULA's keyboard matrix, shared with the ZX80, as a Rust crate
you can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-sinclair-zx81-ula`](https://github.com/emu198x/sinclair-zx81-ula/tree/main/crates/emu198x-sinclair-zx81-ula) | [crates.io](https://crates.io/crates/emu198x-sinclair-zx81-ula) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The ZX81 and the ZX80 use it.

## What it models

The crate models one thing: reading the keyboard matrix. The ZX81 has forty
pressure-pad switches in an 8 by 5 matrix, with the rows connected through
diodes to address lines A8 to A15. The `read_keyboard` function takes the
high byte of the port address, which selects rows by active-low bits, and an
8-byte key state in which 1 means pressed. It returns bits 0 to 4 active low
and bits 5 to 7 set. The ZX80 has the same matrix and the same wiring, so
the one function serves both machines. `Zx81Ula::read_keyboard` is the same
function behind a type, for callers that name the type.

It was once a display model as well, which counted T-states, raised NMI once
a line and drew the screen from the display file. That was replaced. Both
machines now generate their pictures from the bus, in their own machine
crates, and what is left here is the part they share. The crate's
description on crates.io still mentions display and NMI timing, which the
code no longer has.

It models the ZX81 ULA's keyboard read only. The source does not distinguish
chip revisions, and I have not checked whether any revision behaves
differently.

## Using it

```rust
use emu198x_sinclair_zx81_ula::read_keyboard;

let mut rows = [0u8; 8];
rows[0] = 0x01; // Shift pressed
assert_eq!(read_keyboard(0xFE, &rows) & 0x1F, 0x1E); // row 0 selected
assert_eq!(read_keyboard(0xFD, &rows), 0xFF); // row 1 selected: nothing
```

The [API documentation](https://docs.rs/emu198x-sinclair-zx81-ula) is on
docs.rs.

## How it is checked

The crate has two unit tests in its source and no test directory. Neither
names a hardware source or a reference emulator. The function's own comment
cites a section of the family's ZX81 reference notes for the matrix wiring;
those notes are not public.

| Area | Checked against |
|---|---|
| No keys pressed reads `$FF` | No source named |
| One key on one row, visible only when that row is selected | No source named |

No test here compares the crate with a recording from a real ZX81 or ZX80.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Asinclair-zx81-ula),
where this chip's issues carry the `chip:sinclair-zx81-ula` label. This list
was last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

Nothing is recorded as uncertain.

## Not modelled

- **Display generation and NMI timing.** This crate no longer has them. The
  ZX81 and ZX80 machine crates generate the picture from the bus.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the machine, include the program or key
sequence, and say what real hardware does and how you know: a manual page, a
recording, or a measurement.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/sinclair-zx81-ula/blob/main/crates/emu198x-sinclair-zx81-ula/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
