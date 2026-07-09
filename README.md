# yscale-time-alignment

Dependency-free fractional-sample delay lines for loudspeaker time alignment.

This crate contains the standalone `Delay` implementation used by `yscale-dsp`.
It has no audio I/O dependencies and can be used anywhere that needs
sample-by-sample speaker time alignment.

```rust
use yscale_time_alignment::Delay;

let fs = 48_000.0;
let mut delay = Delay::new(0.02 * fs);
delay.set_delay_ms(1.0, fs);

let y = delay.process_sample(1.0);
```

