# Honkcraft

Custom car honk, police horn, and ambulance siren studio powered by the Web Audio API. Zero dependencies, runs completely in your browser.

**Live app:** https://bluedragon10.github.io/honkcraft/

## Features
- **Tactile steering-wheel horn pad** with acoustic ripple rings, live oscilloscope waveform, dB readout, and `Space` key hold-to-honk.
- **20 built-in presets**:
  - Everyday & heavy: Classic Sedan, Euro Coupe, Semi Air Horn, Freight Train, Vintage Aooga, Friendly Toot, City Scooter, Cyber EV Chime (`1`–`8`)
  - Police: Police Air Horn, Wail Siren, Yelp Siren, Hi-Lo Siren (`9`, `0`, `−`, `=`)
  - Ambulance / EMS: EMS Air Horn, Phaser Siren, Q-Siren (Mech), Martin-Horn (`A`, `S`, `D`, `F`)
  - NYPD Rumbler / Infrasound: NYPD Rumbler, Rumbler Wail, Rumbler Yelp, NYPD Infra (`Z`, `X`, `C`, `V`)
- **Custom 3-voice horn designer**: Mix `Brass`, `Saw`, `Pulse`, `Square`, and `Tri` oscillators (`28–1100 Hz`) with pitch Hz/musical note display, detune, levels, and one-click harmony intervals.
- **Bell & character shaping**: Drive/grit waveshaper, flare brightness/resonance, attack & release (up to `1400 ms` for Q-Siren wind-downs), flutter wobble, **Infrasound Rumbler (sub-bass)** layer (synced sub-octave chest thump with harmonic warmth for small speakers), 9 sweep/siren modes (`Standard`, `Aooga`, `Wail`, `Yelp`, `Hi-Lo`, `Whoop`, `Phaser`, `Q-Siren`, `Martin-Horn`), reverb spaces (`Open Road`, `City Street`, `Parking Garage`, `Highway Tunnel`), and optional custom audio sample upload.
- **Rhythm patterns & custom recorder**: `Hold`, `Double Tap`, `Long Blast`, `Haircut`, `Cucaracha`, `SOS`, `Cop Whoop`, `Siren Cycle`, and `Custom Rec` (`R` replays active pattern).
- **Save & export**: Browser-local preset library (`localStorage`), JSON import/export, and 44.1 kHz 16-bit `.wav` export rendered offline via `OfflineAudioContext`.
- **Dark & light themes**: Respects system preference with a header theme toggle.

## Running locally
Open `index.html` directly in any modern browser, or serve the folder over HTTP.
