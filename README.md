# peripheral-kempston-sinclair-zx-spectrum-joystick

The Kempston Interface joystick for the ZX Spectrum, as a Rust crate you can
use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-peripheral-kempston-sinclair-zx-spectrum-joystick`](https://github.com/emu198x/peripheral-kempston-sinclair-zx-spectrum-joystick/tree/main/crates/emu198x-peripheral-kempston-sinclair-zx-spectrum-joystick) | [crates.io](https://crates.io/crates/emu198x-peripheral-kempston-sinclair-zx-spectrum-joystick) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Spectrum machines that accept one use it.

## What it models

Kempston Micro Electronics' Kempston Interface (1983) was the most common
joystick add-on for the rubber-key 48K and the 128K. It plugs into the edge
connector and exposes one read register. The crate models that register:

- **Buttons:** bits 0 to 4 are right, left, down, up and fire. Bits 5 to 7
  read as 0.
- **Port decoding:** the interface answers when A5 is low and A0 is high.
  Software reads `$1F`, but `$DF` and the other mirrors answer too.
- **Attachment:** an unattached interface claims no port, so a read falls
  through to the machine's floating bus.
- **Writes:** ignored.

It implements the `Peripheral` trait from
[`emu198x-bus-sinclair-zx-spectrum`](https://crates.io/crates/emu198x-bus-sinclair-zx-spectrum).
A machine that owns one calls its hooks from its own bus handler. The crate
depends on no machine.

It models a single interface. The source does not distinguish hardware
revisions or clones, and I have not checked whether any behaves differently.

## Using it

```rust
use emu198x_bus_sinclair_zx_spectrum::Peripheral;
use emu198x_peripheral_kempston_sinclair_zx_spectrum_joystick::{
    KempstonButton, KempstonJoystick,
};

let mut joystick = KempstonJoystick::attached();
joystick.set_button(KempstonButton::Fire, true);
assert!(joystick.claims_port(0x1F));
assert_eq!(joystick.read(0x1F), 0b0001_0000);
```

The [API documentation](https://docs.rs/emu198x-peripheral-kempston-sinclair-zx-spectrum-joystick)
is on docs.rs.

## How it is checked

The tests are unit tests in
[`src/lib.rs`](https://github.com/emu198x/peripheral-kempston-sinclair-zx-spectrum-joystick/blob/main/crates/emu198x-peripheral-kempston-sinclair-zx-spectrum-joystick/src/lib.rs).
They name no outside source.

| Area | Checked against |
|---|---|
| Button masks and index mapping | The crate's own bit layout; no outside source named |
| Port decoding and attachment | The crate's own decoding rule; no outside source named |
| Reads and ignored writes | The crate's own behaviour; no outside source named |

No test here compares the crate with a real Kempston Interface or with another
emulator.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Akempston-sinclair-zx-spectrum-joystick),
where this crate's issues carry the
`chip:kempston-sinclair-zx-spectrum-joystick` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this crate.

## Uncertainties

Nothing is recorded as uncertain.

## Not modelled

Nothing is recorded as deliberately left out.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the Spectrum model and interface make, include
the program or port reads involved, and say what real hardware does and how
you know: a manual page, a recording, or a test from a suite.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/peripheral-kempston-sinclair-zx-spectrum-joystick/blob/main/crates/emu198x-peripheral-kempston-sinclair-zx-spectrum-joystick/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed under MIT or Apache-2.0, whichever you prefer. The repository's
`docs/provenance.md` says how we checked the code.
