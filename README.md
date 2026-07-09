# yscale-time-alignment

Dependency-free fractional-sample delay lines for loudspeaker time alignment.

This crate contains the standalone `Delay` implementation used by `yscale-dsp`.
It has no audio I/O dependencies and can be used anywhere that needs
sample-by-sample speaker time alignment without pulling in a wider DSP stack.

## Usage

Add the crate from Git:

```toml
[dependencies]
yscale-time-alignment = { git = "https://github.com/Yscale-sh/yscale-time-alignment.git" }
```

For reproducible builds, pin a tag or commit:

```toml
[dependencies]
yscale-time-alignment = { git = "https://github.com/Yscale-sh/yscale-time-alignment.git", rev = "<commit>" }
```

Then use the `Delay` type in a sample-by-sample processing loop:

```rust
use yscale_time_alignment::Delay;

let fs = 48_000.0;
let mut delay = Delay::new(0.02 * fs);
delay.set_delay_ms(1.0, fs);

let y = delay.process_sample(1.0);
```

## Relationship to yscale-dsp

`yscale-time-alignment` is the extracted time-alignment core for `yscale-dsp`.
`yscale-dsp` may depend on this crate, but this crate remains dependency-free
and does not depend on `yscale-dsp`.
