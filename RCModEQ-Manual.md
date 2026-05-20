# RCModEQ

## Introduction

<img width="400" height="300" alt="RCModEQ Screenshot" src="https://github.com/user-attachments/assets/0fd5644f-6a46-4aff-913a-8e61ddc19839" />

RCModEQ is a modulation-oriented equalizer for REAPER, implemented in JSFX.

It combines multiple filters, LFOs, and sidechain modulators into a single system. Each filter exposes multiple modulation targets, allowing complex spectral motion to be built directly inside the effect without relying heavily on DAW automation.

## Disclaimer

This script is delivered as is, with no guarantees for future updates or support.
Since it has only been briefly tested, use it at your own risk, and be sure to test it in your workflow before relying on it for critical projects.
Avoid updating projects without rendering existing instances into audio first, as future versions may change internal parameter layouts or behaviors.
Feedback is welcomed, but there are no promises for feature requests or changes.

## Installation

RCModEQ is distributed as a JSFX effect for REAPER.

### Recommended Method (ReaPack)

Installation through ReaPack is recommended, as it allows the effect to be updated automatically.

1. Install ReaPack from:
   https://reapack.com

2. Import the repository by opening:
   `Extensions > ReaPack > Import repositories...`

3. Add the following repository URL:

   `https://github.com/RCJacH/ReaScripts/raw/master/index.xml`

4. Synchronize packages and install `RCModEQ`.

### Manual Installation

Alternatively, the script can be installed manually.

Place the `RCModEQ` files and their dependencies into REAPER's Effects directory:

- Windows:
  `%APPDATA%\REAPER\Effects`

- macOS:
  `~/Library/Application Support/REAPER/Effects`

- Linux:
  `~/.config/REAPER/Effects`

Or their corresponding relative directories if REAPER is configured as portable.

Please preserve folder structure, and do not rename files.

After installation, restart REAPER or rescan FX to ensure the effect appears in the browser.

## Warning

This effect can use a significant amount of CPU when multiple filters and modulators are active simultaneously.

CPU usage depends heavily on the number of enabled filters, active LFOs, sidechain modulators, and the complexity of modulation routing. Large projects containing many instances may therefore become computationally expensive.

To reduce CPU usage:
- Disable unused filters and modulators.
- Render or freeze tracks once settings are finalized.
- Avoid excessive modulation routing unless necessary.

## Controls

- **Sliders**:
  - **Left double-click**: Resets the slider to its default value.
  - **Left drag**: Adjusts the parameter from its current value.
  - **Ctrl + Left drag**: Assigns the value directly based on the mouse cursor position.
  - **Shift + Left drag**: Fine-tunes the adjustment.

- **Knobs**:
  - **Left double-click**: Resets the knob to its default value.
  - **Left drag**: Adjusts the parameter from its current value.
  - **Ctrl + Left drag**: Assigns the value directly based on the mouse cursor position.
  - **Shift + Left drag**: Fine-tunes the adjustment.

- **Buttons**:
  - **Left click**: Switches between different button values.
  - **Right click**: Some buttons (`LFOx`, `SCx`) use right click to toggle states.

## General Usage

Filters are processed in serial.

Each filter can be independently enabled, configured, and modulated. Typical workflow consists of:

1. Enable a filter.
2. Select its filter shape(s).
3. Adjust its frequency, gain, Q, stereo placement, and morph parameters.
4. Assign one or more modulators to the filter parameters.
5. Configure modulation behavior using LFOs or sidechain modulators.

RCModEQ provides two categories of modulation sources:

- **LFOs**: Shape-based modulation generators.
- **Sidechain Modulators**: Modulators driven by incoming signal level.

Modulation is capped by the range of the target parameter.
Multiple modulators may affect the same parameter simultaneously, allowing more complex movement patterns.

## Creating Modulation

To create a modulation routing, first select a modulation source (make sure it is enabled).

For LFOs, open the corresponding LFO control panel and click **CREATE MODULATION ROUTING**.
For Sidechain modulators, open the corresponding control panel and click **ROUTE**.

Once routing selection is activated, adjustable parameter labels will change to the color of the selected modulator.

Drag the colored target labels to adjust modulation amount. A matching indicator will appear above the affected control, showing the modulation amount and polarity.

## Sections

### Main

<img width="800" height="391" alt="RCModEQ Main Section" src="https://github.com/user-attachments/assets/c24b7812-4ed5-4c22-958f-6294372dc03c" />

The main section contains output controls and the EQ graph.

- **Gain Value**: Adjusts the output volume before the limiter.
- **Limiter** (text): Enables or disables the limiter.
- **Limiter Value**: Adjusts the limiter threshold.

The EQ graph displays the following information:

1. Adjustable circular nodes representing each filter. The white outer ring represents the channel mode of the filter.
  - Horizontal position controls frequency.
  - Vertical position controls:
    - bandwidth for lowpass/highpass filters
    - gain for other filter types.
  - Mouse wheel adjusts bandwidth/Q.
2. The main EQ curve shown as the thick white line. This displays the left channel only.
3. The affected range of each filter shown as shaded regions using their respective colors.

### Filters

<img width="800" height="95" alt="RCModEQ Filter Section" src="https://github.com/user-attachments/assets/bd0ed7b5-ad88-4785-a3d3-600636f5d409" />

Filter curve previews are displayed above the filter control panel.
**Left click** on a preview to select the filter in the filter control panel.
**Right click** on a preview to open a drop-down menu for quick access to common settings.

**Left click** on the **+** button to create additional filters, up to a maximum of 8.

Each filter contains the following controls:

1. **Activation**: Enables or disables the filter.

2. **Channel Mode**: Hover to expand selection. Click to select one of the following channel modes:
   - *Stereo*: Filter is applied to both left and right channels. Spread offsets the frequency between left and right.
   - *Left*: Filter affects the left channel only.
   - *Right*: Filter affects the right channel only.
   - *M-S*: Filter is applied in mid-side mode. Spread offsets the frequency between mid and side channels.
   - *Mid*: Filter affects the mid channel only.
   - *Side*: Filter affects the side channel only.

3. **Filter Shape 1**: Hover to expand selection. Click to select one of the following filter shapes:
   - *Highpass*: Removes frequencies below the cutoff frequency.
   - *Bandpass*: Passes frequencies around the center frequency while attenuating both low and high frequencies.
   - *Lowpass*: Removes frequencies above the cutoff frequency.
   - *Notch*: Attenuates frequencies around the center frequency.
   - *Unity-Gain Bandpass*: Bandpass filter with compensated peak gain to maintain more consistent output level.
   - *High-Shelf*: Boosts or attenuates frequencies above the cutoff frequency.
   - *Low-Shelf*: Boosts or attenuates frequencies below the cutoff frequency.
   - *Peak*: Boosts or attenuates frequencies around the center frequency.
   - *All-Pass*: Alters phase response without affecting magnitude response.

4. **Morph**: Cross-fades between **Filter Shape 1** and **Filter Shape 2**.

5. **Filter Shape 2**: Same as **Filter Shape 1**. Disabled when **Morph** is set to 0%.

6. **Spread**: Offsets the frequency between channel pairs based on the selected **Channel Mode**.

7. **Frequency**: Adjusts the center or cutoff frequency of the filter.

8. **Bandwidth**: Adjusts filter width or resonance.

9. **Gain**: Adjusts boost or attenuation amount for supported filter shapes.

10. **Invert**: Inverts the gain polarity of the filter.

11. **Delete**: Removes the filter and all associated settings.

### LFOs

<img width="661" height="110" alt="RCModEQ LFO List" src="https://github.com/user-attachments/assets/5d94677f-3e74-435d-a8d7-fb0b3fd1f785" />

A list of LFOs is displayed in the LFO panel.

**Left click** on an LFO button to open its control panel.
**Left click** on the **+** button to create additional LFOs, up to a maximum of 8.

<img width="473" height="110" alt="RCModEQ LFO Control Panel" src="https://github.com/user-attachments/assets/e081c38d-5a16-4a53-a6cf-82028395d58c" />

Each LFO contains the following controls:

1. **L F O X**:
   **Left click** returns to the LFO selection panel.
   **Right click** enables or disables the LFO.

2. **RATE**:
   Three rate modes are available, each storing its value independently.
   **Right click** switches between modes.
   **Left drag** adjusts the current value.

   - *hertz*: Frequency measured in cycles per second.
   - *beat*: LFO duration measured in beats.
   - *bar*: LFO duration measured in measures.

3. **PHASE**: Adjusts the starting phase of the LFO upon reset.

4. **DEFORM**: Alters the shape deformation amount.

5. **AMP**: Adjusts modulation amplitude. LFOs with 0% amplitude still consume CPU resources while enabled.

6. **Sync Mode**: Selects how the LFO synchronizes with playback.

   - *Free*: LFO runs continuously without resetting.
   - *Synced*: LFO phase follows the project playback position.
   - *Bar Reset*: LFO phase resets at the start of each measure.
   - *MIDI Reset*: LFO phase resets when MIDI notes are received.

7. **LFO Shape**: Selects one of 7 available waveform shapes.

8. **CREATE MODULATION ROUTING...**: Selects the current LFO as the active modulation source.

9. **SPREAD**: Offsets LFO phase between channels.

10. **UNLINK**: Removes all modulation routings associated with the current LFO.

11. **Delete**: Removes the LFO and all associated settings.

### Sidechains

<img width="137" height="110" alt="RCModEQ Sidechain Section" src="https://github.com/user-attachments/assets/d96799bf-7637-4b3f-bf76-0a9bfaf8cb14" />

A list of sidechains is displayed in the Sidechain panel.

**Left click** on a sidechain button to open its control panel.
**Right click** on a sidechain button to enable or disable it.

Each sidechain contains the following controls:

1. **RMS/TH**: A combined control for threshold and RMS response.
   - **Left drag** adjusts the threshold of the sidechain modulator.
   - **Right drag** adjusts the RMS window size of the modulator.

2. **ROUTE**: Selects the current sidechain as the active modulation source.

3. **UNLINK**: Removes all modulation routings associated with the current sidechain.
