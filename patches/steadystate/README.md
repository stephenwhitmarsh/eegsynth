# Patch for Steady-State

This patch is used for Steady-State, an experimental sound performance first developed for the [Journées d'Informatique Musicale 2023](https://www.eegsynth.org/?p=3433) and since performed in several venues and configurations, including a [version for two performers at Le Cube](https://www.eegsynth.org/?p=3490) and a [residency at La Générale](https://www.eegsynth.org/?p=3564) as part of Transformation III. Repetitive visual and auditory stimulation induces a steady-state response in the visual cortex. The EEGsynth measures this response together with occipital alpha activity (around 10 Hz), and both measures modulate hardware synthesizers to create feedback and interference loops.

The patch has developed over the performances, but its core has stayed largely the same. It extracts two frequency bands from the occipital EEG. The first band captures alpha power, set for each performer on the basis of the averaged power spectrum. The second band is centred on the stimulation frequency and captures the steady-state response. The centre frequency of this second band also sets the rate of the sawtooth wave that drives the visual stimulation. In most versions the two control voltages modulate the sound source (for example noise versus oscillator) and the degree of sound manipulation (for example waveshaping or distortion).

## Safety

Repetitive photic stimulation is potentially epileptogenic and can trigger seizures in people with photosensitive epilepsy.

## EEG hardware

Either the Mentalab Explore or the g.tec Unicorn is used. The Explore streams over LSL and is read with `lsl2ft.ini`. The Unicorn is read directly with `unicorn2ft.ini`. Both write the raw data to the FieldTrip buffer on port 1972. Without EEG hardware, `generate/generatesignal.ini` writes a synthetic signal to the same buffer for testing.

## Signal flow

The `buffer` module opens FieldTrip buffers on ports 1972, 1973 and 1974. `preprocessing` reads the raw data from port 1972, combines channels 3 to 8 into a single `occipital` channel with the montage, applies a 2 to 45 Hz bandpass and a 50 Hz notch filter, and writes the result to port 1973.

`inputcontrol` opens a small control window with a `calibrate` toggle and sliders for `redfreq`, `redwidth`, `bluefreq`, `bluewidth` and `slew`. `plotspectral` shows the current spectrum and a 30-second average from 1 to 40 Hz, with the red and blue bands drawn on top. The slider values (0 to 1) are scaled to 0 to 40 Hz. The blue band is placed on the individual alpha peak and the red band on the stimulation frequency. `plotspectral` writes the edges of both bands to Redis.

`spectral` computes power over a 3-second sliding window in five bands: delta (2 to 5 Hz), theta (5 to 8 Hz), alpha (the blue band), beta (15 to 25 Hz) and ss (the red band). While `calibrate` is switched on, `historycontrol` tracks the range of each band over a 10-second window. `postprocessing` uses this range to normalise each band to roughly 0 to 1, and `slewlimiter` smooths the result with the learning rate set by the `slew` slider. `plotsignal` and `plotcontrol` show the preprocessed EEG and the normalised band powers.

`outputosc` sends the smoothed band powers, rescaled to -1 to 1, to port 8000 on localhost as `/EEGsynth/delta`, `/EEGsynth/theta`, `/EEGsynth/alpha`, `/EEGsynth/beta` and `/EEGsynth/sspower`. It also sends the red slider value as `/EEGsynth/ssfreq`.

## Pure Data patch

`steadystate.pd` receives the OSC messages on UDP port 8000 and writes them to a DC-coupled audio interface (for example the Expert Sleepers ES-8), where they act as control voltages. Alpha power goes to outputs 1 to 3 and steady-state power to outputs 4 to 6, each with a 100 ms ramp. The `ssfreq` value is multiplied by 40 to give the stimulation frequency in Hz, which drives a falling sawtooth at audio rate on outputs 7 and 8. This sawtooth drives the visual stimulation. The patch only uses alpha, sspower and ssfreq. Delta, theta and beta are computed and sent over OSC, but they do not reach the audio interface, and they remain available to other receiving software.

## Running the patch

Start Redis, then start the modules, for example with the Explore:

```bash
eegsynth buffer.ini lsl2ft.ini preprocessing.ini plotsignal.ini inputcontrol.ini plotspectral.ini spectral.ini historycontrol.ini postprocessing.ini slewlimiter.ini plotcontrol.ini outputosc.ini
```

Replace `lsl2ft.ini` with `unicorn2ft.ini` for the Unicorn, or with `generate/generatesignal.ini` for testing. Open `steadystate.pd` in Pure Data and select the audio interface as output. Set the blue band on the alpha peak in the averaged spectrum and the red band on the intended stimulation frequency. Switch `calibrate` on for a period of rest and stimulation so that the normalisation range covers both, then switch it off before the performance.
