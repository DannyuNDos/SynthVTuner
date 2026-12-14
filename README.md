# Tuner
A script for tuning individual notes microtonally in SynthV.

## How to use

### Installation
Copy the attached JavaScript file to the `scripts` folder, as accessible by executing `Scripts > Open Scripts Folder` in the menu of SynthV.

### Execution
Navigate into the scripts panel. You'll see the "Tuner" sub-panel. If this doesn't appear in the scripts panel, execute `Scripts > Rescan` in the menu, and try again.

Select the notes you want to tune microtonally, then enter just intervals (`3/2`, `5/4`, etc.) or edosteps (`11\19`, `13\22`, etc.) into the "Intervals list" text area, and then press the button. Then the selected notes will be snapped by the inputted intervals, where the bottom-most interval (typically an octave) will be the period.

You can adjust the base note (that is, the note targeted by the unison interval) in the "Base note" textbox. This is set to `C4` by default.

It's worthwhile to note that SynthV natively supports note detuning, by pressing Ctrl+Shift and dragging a note. As a consequence, even when the target scale is too crowded in tones, there is a convenient way of targeting the tones.

### Configuration
In the attached JavaScript file, you'll notice that there is the constant `tuning` declared in midst of the code.

There are some presets, including 12edo, 19edo, 22edo, 31edo, 72edo, a 19-limit just intonation, and a 7-limit just intonation.

You can add a new preset by the exactly same format, namely the stringified intervals. When adding a preset consisting of edosteps, be sure to escape the backslash (`\\`). Note that there is a convenient JavaScript function for this purpose, namely `edoGen` that generates a full edo.

## Caveats
You need SynthV Studio 2 Pro, with version of at least 2.1.2, to use this script.

This script is guaranteed to work only under the standalone version of SynthV. Under the plugin version of SynthV, this script may suffer compatibility issues.
