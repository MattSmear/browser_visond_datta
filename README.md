# Dopamine and behavioral syllables, heard

One mouse in an open field for 30 minutes, from the Datta lab: the dopamine sensor dLight1.1 in the dorsomedial
striatum (fiber photometry, as dF/F), its speed and its turning, and the behavioral syllable it is in at each moment, beside the
depth camera's video with only the mouse left in it. The dF/F is played as notes, and every one of the 2,285 syllable
changes as a drum sound.

**Open it:** https://mattsmear.github.io/browser_visond_datta/ in Chrome, and press **Play**. The first Play downloads the instrument file (148 MB); please wait for it
once.

## What you see and hear

- **Data:** mouse dms-dlight-8, a session of the Datta lab (Harvard Medical School) in an open field, from Markowitz, Gillis et al. 2023 (DANDI:000559, CC BY 4.0): the dopamine sensor dLight1.1 in the dorsomedial striatum, recorded by fiber photometry. The video is the depth camera (Kinect 2) with the floor taken off, so that only the mouse is seen: its height above the floor in color (black at the floor, then dark red, pink and blue, white at 80 mm and above), a dashed circle at the arena's edge, and a small square at the top left in the color of the syllable of that frame. The fiber's cord and the tail are not drawn. The video has two panes side by side. The right one is the same mouse egocentric, as the lab's pipeline holds it (the file's processed_depth_video: 80 x 80 pixels of height in mm, centered on the mouse and drawn facing up), in the same colors and the same height scale, with the same square.
- **Lanes, from the top:** Syllable, Speed, Height, dF/F, dF/F notes, Syllable changes. All are on the video's clock, drawn as the lab's files give them. Every line, and every mark of the notes, is drawn in the color of the syllable holding at that time (a stretch of a line, the color at its middle). The page opens on black; the Black background box in the menu bar turns the page, and the videos saved from it, white or black.
- **Syllable:** the lab's behavioral syllable (MoSeq, offline labels) at each moment, one solid color for each of the 57 syllables, light gray where there is none (five samples at the start). The colors are a set chosen here to be far apart from one another (the paper's figure 1d uses colorcet's glasbey). Point at the strip to read the syllable's number in the file (its place when the syllables are sorted by use), the lab's own id for it (id), and when it starts and ends. Zoomed out, a column shows the syllable that holds longest in it.
- **Syllable changes:** one mark, and one drum sound, at each of the 2,285 moments the syllable changes (the same drum for every change; it opens on the closed hi-hat of the TR-808 samples of Michael Fischer; choose another under Drums in Sound settings, or switch it off: the 116 sounds of that TR-808, then the standard kit). The mark is in the color of the syllable that begins.
- **Speed:** the mouse's speed in the plane, mm per second: the file's speed_2d (mm per frame) times 30, as the paper's figure does.
- **Height:** how high the mouse is above the floor, millimeters: the third column of the file's position (x, y, height), 30 times a second. It rises when the mouse rears. (The file has the mouse's height, not the head's alone.)
- **dF/F:** the lab's dF/F of the 470 nm dLight signal (fluorescence over its baseline), 30 times a second.
- **dF/F notes:** the dF/F as notes. Every 50 ms there is a note whose row is the dF/F in 36 equal steps from the 5th percentile (lowest row) to the 99th (highest), and a dF/F below the 5th percentile is silent. The dF/F is smoothed first by a Gaussian of 100 ms, because from one sample to the next the raw trace moves about four steps. Rising and falling dF/F play as runs of notes. Each row is a semitone, then the Scale and Key below move it to a note of the scale. Point at a mark to read its range of dF/F (from 0.0009 to 0.0467) and the note it plays. Under Lanes in Sound settings, dF/F notes a second gives the same dF/F at another rate (5, 10, 20, 30, 60, 120; it opens on 20): a note every 1 / rate second, the smoothing and the percentiles the same; a note is 40 ms long, or 0.8 of its tick if that is shorter.
- **Play**, or the space bar: the picture scrolls under a line, with the video, and every note and drum sounds as it crosses.
  **Speed** opens on 1/2 of real time. **Sound settings** has the Scale and Key of the dF/F notes, the instrument, the drum,
  volume and more. **Help** tells the rest.
- Mouse wheel: zoom in time. Drag: move. Point at a lane to read it. Shift + drag across the lanes chooses a loop, and
  **Save menu** saves it as video, sound or MIDI. The address holds your settings: copy it to send someone the same view.

## The data, and what was done to them

- The recording is session dms-dlight-8 of the dandiset "Spontaneous behaviour is structured by reinforcement without explicit
  reward" (DANDI:000559, https://dandiarchive.org/dandiset/000559), by Jeffrey E. Markowitz, Winthrop Gillis, Maya Jay, Jeffrey Wood, Ryley W. Harris, Robert Cieszkowski, Rebecca Scott, David Brann, Dorothy Koveal, Tomasz Kula, Caleb Weinreb, Mohammed Abdal Monium Osman, Sandra Romero Pinto, Naoshige Uchida, Scott W. Linderman, Bernardo Sabatini, Sandeep Robert Datta; the paper is Markowitz, Gillis et al.,
  Nature, https://doi.org/10.1038/s41586-022-05611-2. The dandiset is licensed CC BY 4.0
  (https://creativecommons.org/licenses/by/4.0/). The lab's files are used as they are given: dF/F, speed, heading and syllable labels from the session's NWB file, and the depth video.
- Changes made here: the dF/F, speed and heading are drawn on the video's clock (the labels and the dF/F are on one 30 Hz
  clock; the video's frames are put on it by a straight line through the NWB file's frame times). The angular velocity is
  worked out here from the heading. The dF/F notes are made here from the dF/F (see above). The video is the depth video with
  the lab's own floor taken off, then colored by the mouse's height, cropped to the arena and made smaller; the fiber's cord
  and the tail are not drawn. The syllables' colors are a set chosen here.


## The Show menu

**Show**, in the bar, picks the whole recording or **By syllable**: the whole recording, or each instance of each syllable cut out of it, one after another: the lab's syllables in the order of their numbers in the strip (its place when the syllables are sorted by use; "no syllable", the five samples at the start, last), the instances of one syllable in the order of time. A window is one instance, from its first sample to its last, with no time before or after; there is empty time (white) between instances, and more between syllables, and Play is silent there. The lines, the dF/F notes (dF/F notes a second in Sound settings works here too) and the drum marks are those of the time inside each window; a drum mark is the start of an instance, so each instance but the first of the recording begins with one. The video is the recording's: the page finds each window's time in it. The x axis names each syllable under its instances (where there is room); Go to in the bar jumps to the first instance of a syllable; the corner shows the instance and the recording's time under the pointer. The view opens on all of it; Whole session shows it again.

Each of those views is the recording cut into windows and kept as a session of its own, a folder of the files the page loads:
`data/bouts/` (`?bouts=1`). Choosing a view loads the page again with it. A window's spikes and traces are the recording's own, cut out; the
instrument file, the drum samples and the video are the page's own.

## What is here

- `index.html` and the `.js` files: the viewer from SteinmetzLab/rasterViewer
  (https://github.com/SteinmetzLab/rasterViewer, forked at https://github.com/MattSmear/rasterViewer
  with its author's blessing), changed to draw and play ViSoND data (`visond_mode.js`, `visond_player.js`, `video_panel.js`,
  `save_files.js`, edits to `viewer.js` and `traces.js`). That repository has no license file.
- `data/`: the session: `player.json` (every note and every syllable change, the syllables' colors and names, this page's
  help text), `labels_syllable.bin` (the syllable at each moment), `trace_*.f32` (speed, angular velocity and dF/F).
- `video/`: the mouse's video (1128 x 564, 29.9762 frames a second, 63 MB; its time is the recording's time).
- `soundfont/`: **FluidR3_GM** by Frank Wen, MIT license (`soundfont/FluidR3_GM-copyright.txt`).
  The file is stored in 4 parts because GitHub refuses files over 100 MB. The page joins
  them and checks the length and the SHA-256 (`74594e8f4250680adf590507a306655a299935343583256f3b722c48a1bc1cb0`) before using it.
- `vendor/`: the player, copied unchanged from npm: spessasynth_lib and spessasynth_core
  (Apache-2.0), stb-vorbis (Apache-2.0), fflate (MIT). The Save menu writes video with mediabunny (MPL-2.0), unchanged too.
  Versions and checksums: `vendor/SOURCES.txt`.

Made with ViSoND, https://github.com/Smear-Lab/ViSoND.

No license has been chosen yet for the changes made in this repository.

## Drum sounds

The drum sounds are samples of a real Roland TR-808 Rhythm Composer: *Roland TR-808 Rhythm Composer Sound Sample Set 1.0.0* (1994) by
Michael Fischer (Technopolis), 116 sounds recorded from the machine, 16 bits, 44.1 kHz. They are in the TidalCycles repository
https://github.com/tidalcycles/sounds-tr808-fischer, whose LICENSE file is CC0 1.0. `data/drum_samples.sf2` holds them; the page's **Sound settings** offers them under Drums.
