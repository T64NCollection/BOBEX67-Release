# Original FX69 reference capture protocol

This is a development measurement protocol, not a request to buy hardware.
The existing 69B reference set and user DI renders are already sufficient
to preserve the calibrated B baseline. The exact original FX69 revision
and W-pot tapers remain unverified. A direct original-pedal recording
would allow the two circuit models to be compared independently.

## Identify the reference

- Confirm original LOUD/BUTT/FACE/GRUNGE enclosure (not FX69B or later
  DigiTech). If already known, note production date and PCB revision.
  A photo of the exterior is enough to start; no disassembly required.
- Record power source, input/output routing, interface, reamp box (if any),
  sample rate, and unchanged input/output gain settings.
- Take a photo or note clock position of each knob for every capture.
  Treat clock labels as approximate; do not infer pot resistance from angle.

## Signal path

Use the exact same unprocessed DI for all takes. Play it through a
suitable reamp/interface path into the pedal; record pedal output directly
without amp, cab, IR, EQ, compressor, gate, limiter or normalization.
Keep recording and reamp levels fixed. Begin monitoring at low volume;
adjust the interface before captures to avoid overloaded recording input.
If possible, record a bypassed round-trip take for alignment and gain
comparison. Do not intentionally alter the pedal output level between
captures except for the proposed LOUD sweep. Keep full tails and silence.

48 kHz WAV, preferably 24-bit, identical sample ranges. Record either
mono or stereo with the channels identified. Do not compensate for the
different loudness of processed takes using export normalization.

## Minimal useful matrix (clock positions)

| Take | LOUD | BUTT | FACE | GRUNGE | Purpose |
|---|---|---|---|---|---|
| DI bypass | 14:00 | 14:00 | 12:00 | 09:00 | Round-trip reference |
| A | 14:00 | 14:00 | 12:00 | 09:00 | Original REF04 counterpart |
| B | 14:00 | 14:00 | 12:00 | 12:00 | Original REF06 counterpart |
| C | 14:00 | 14:00 | 12:00 | 17:00 | Original REF09 counterpart |

If only one processed recording is possible, prefer B plus bypass.
If time allows, make these independent sweeps at fixed drive noon,
LOUD 14:00 and the other tone control noon:

- BUTT 07:00, 09:00, 12:00, 15:00, 17:00.
- FACE 07:00, 09:00, 12:00, 15:00, 17:00.

No need to duplicate the common all-noon tone setting. An optional LOUD
sweep at fixed other controls can distinguish electrical level taper
from capture gain. A second guitar DI is helpful but not required.

## Analysis criteria

Compare absolute nine-band spectra, overall and quiet input-bin RMS,
peak, harmonic content and time alignment; assess active and decay
regions separately. Use the same DI and stable reference levels.
Do not claim exact hardware matching from a pedal-plus-amp demo, a
different variant, or an unverified capture. Do not redistribute the
captured audio or neural weights without the contributor's permission.

M019's current original mode is a bounded schematic-informed model:
use new isolated original evidence to refine it, without changing the
validated 69B path. Please include your measurement conditions and any open assumptions in the report.
