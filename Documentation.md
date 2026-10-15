<html>
<body>
<!--StartFragment--><html><head></head><body><h2><span>From Song to Phrase</span></h2><p><span>Audio is processed at its original speed. Beat alignment and local tempo evidence guide the grid, while percussion transients, harmonic activity, stereo balance, pauses, and phrase boundaries help determine note density. Repeated musical motifs can return with variation.</span></p><p><span>Instrument roles are estimated using spectral evidence. Kick, snare, hi-hat, melodic, and vocal activity are inferred from a mixed recording. ArcForge does not claim perfect stem separation, lyric transcription, or instrument recognition.</span></p><h2><span>Optional ArcAudio Attention</span></h2><p><span>Off and Legacy retain the existing generation behavior. ArcAudio and Hybrid are explicit opt-ins.</span></p><p><span>The ArcAudio page shares the song player and displays estimated source activity, selected and rejected attacks, attention shares, state, and phrase boundaries.</span></p><p><span>Vocal and piano lanes are mixed-audio DSP hypotheses, not separated stems. Confidence represents source evidence, not identification accuracy.</span></p><h2><span>Learn from Whole Charts and Lighting</span></h2><p><span>Training can rebuild full-map phrase and lighting conditioning separately.</span></p><p><span>The generator can use audio-conditioned density, movement, and section transitions learned from supported human-made maps. Timing still follows the song.</span></p><p><span>Learned lighting dynamics use available human event statistics alongside detected accents. These predictions do not guarantee varied, enjoyable, or perfectly synchronized output.</span></p><p><strong><span>Always inspect the actual training report and playtest the result.</span></strong></p><h2><span>Guide a Section, Preserve the Whole Song</span></h2><p><span>AI creation offers an optional </span><strong><span>Mapping Regions</span></strong><span> step after Song.</span></p><ul><li><p><strong><span>Automatic / Skip:</span></strong><span> Retains the global approach.</span></p></li><li><p><strong><span>Define regions:</span></strong><span> Drag across the timeline or enter exact times.</span></p></li><li><p><strong><span>Target NPS:</span></strong><span> Set a target note-per-second density or an activity-driven NPS range.</span></p></li><li><p><strong><span>Mapping style:</span></strong><span> Choose a primary style and up to two influences.</span></p></li><li><p><strong><span>Source selection:</span></strong><span> Choose Auto, Full Mix, or weighted Custom Sources.</span></p></li><li><p><strong><span>Custom Sources:</span></strong><span> Follow selected sources, such as Spoken from </span><code><span>4:14</span></code><span> to </span><code><span>4:20</span></code><span>.</span></p></li><li><p><strong><span>Edge fades:</span></strong><span> Blend density and movement near region boundaries without expanding source boundaries.</span></p></li></ul><p><span>Legacy retains its original pipeline. Source controls require an ArcAudio attention engine. Uncovered passages inherit the global settings.</span></p><p><span>Loading new audio clears the previous song's region overrides.</span></p><h2><span>Continue a Manual Draft</span></h2><p><span>Select one or more time ranges in Studio by dragging across the timeline or entering exact times.</span></p><ul><li><p><strong><span>Fill:</span></strong><span> Preserves existing notes by default.</span></p></li><li><p><strong><span>Continue:</span></strong><span> Matches surrounding rhythm, flow, motifs, and density.</span></p></li><li><p><strong><span>Preview:</span></strong><span> Saves a dirty manual draft before generating a preview. The AI candidate remains separate until accepted.</span></p></li><li><p><strong><span>Compare:</span></strong><span> Switch between Original and Candidate.</span></p></li><li><p><strong><span>Regenerate:</span></strong><span> Generate another candidate.</span></p></li><li><p><strong><span>Discard:</span></strong><span> Reject the current candidate.</span></p></li><li><p><strong><span>Undo acceptance:</span></strong><span> Restore a previous revision after accepting a candidate.</span></p></li></ul><p><span>Manual advisory checks inspect unsaved notes without editing or saving them.</span></p><h2><span>Difficulty Spread</span></h2><p><span>Each enabled difficulty is generated separately, with distinct rhythmic coverage, reading margins, movement, and recovery goals.</span></p><p><span>Target NPS acts as a density ceiling for active phrases. Sparse passages can fall well below the target.</span></p><h2><span>Playtest &amp; Diagnostics</span></h2><p><span>Inspect the following during playtesting:</span></p><ul><li><p><span>Approach visibility</span></p></li><li><p><span>Recovery time</span></p></li><li><p><span>Direction transitions</span></p></li><li><p><span>Travel distance</span></p></li><li><p><span>Parity</span></p></li><li><p><span>Possible collisions</span></p></li></ul><p><span>Diagnostic findings link to specific moments in Studio. Report units and thresholds are visible in the full report.</span></p><p><span>A static player model cannot certify comfort, ranking eligibility, or musical quality.</span></p><h2><span>Mapping Guidance</span></h2><ul><li><p><a href="https://bsmg.wiki/mapping/basic-mapping.html"><span>BSMG: Timing, Patterns, and Parity</span></a></p></li><li><p><a href="https://bsmg.wiki/mapping/intermediate-mapping.html"><span>BSMG: Visibility and Jump Settings</span></a></p></li><li><p><a href="https://bsmg.wiki/mapping/downmapping.html"><span>BSMG: Difficulty Spreads</span></a></p></li></ul><h2><span>Editor Shortcuts</span></h2><h3><span>Placing Notes</span></h3>
Shortcut | Action
-- | --
Q W E | Up-left / Up / Up-right
A S D | Left / Dot / Right
Z X C | Down-left / Down / Down-right
F | Inverse cut direction
Tab | Switch red / blue
Delete | Remove selected object

<p><span>Hover over the grid to see the note you will place. Change its cut direction using a key or the palette, then click to place it.</span></p><p><span>The red hand is on the left in player view.</span></p><h2><span>Viewer &amp; Hardware</span></h2><p><span>Studio 3D uses WebGL, with CPU-based chart preparation and GPU drawing. Actual hardware acceleration depends on browser settings.</span></p><p><span>ArcViewer plays saved, exported maps using its own controls. Unsaved edits must be saved and reloaded before they appear in ArcViewer. The placement overlay remains an editor control.</span></p><p><span>GPU training uses the local supported CUDA backend when available. CPU training remains available.</span></p><p><strong><span>ArcAudio 3.0 Deep</span></strong><span> uses four times as many overlapping classifier windows, available CPU threads, and larger CUDA batches while maintaining VRAM headroom.</span></p><p><span>The application displays the measured device, window count, thread count, batch size, and cache origin. Additional compute does not guarantee better instrument accuracy or source separation.</span></p><h2><span>Mods &amp; Compatibility</span></h2><p><span>Vanilla and ranked-compatible targets restrict advanced gameplay modifications. Ranking compatibility remains advisory.</span></p><ul><li><p><strong><span>Vivify:</span></strong><span> Requires a compiled Unity bundle.</span></p></li><li><p><strong><span>Noodle Extensions:</span></strong><span> Advanced effects require game preview.</span></p></li><li><p><strong><span>Chroma:</span></strong><span> Some advanced environment effects require game preview.</span></p></li></ul><h2><span>Versions &amp; Playlists</span></h2><p><span>Studio saves retain revisions. Restoring a revision creates another revision rather than silently overwriting history.</span></p><p><span>Section tools replace the selected time interval. Inspect transitions at section boundaries after making changes.</span></p><p><span>BeatSaver playlist import uses map identifiers and verified downloads. Downloaded ZIP files are stored in your reference folder and used to train the local adaptation model.</span></p></body></html><!--EndFragment-->
</body>
</html>## From Song to Phrase

Audio is processed at its original speed. Beat alignment and local tempo evidence guide the grid, while percussion transients, harmonic activity, stereo balance, pauses, and phrase boundaries help determine note density. Repeated musical motifs can return with variation.

Instrument roles are estimated using spectral evidence. Kick, snare, hi-hat, melodic, and vocal activity are inferred from a mixed recording. ArcForge does not claim perfect stem separation, lyric transcription, or instrument recognition.

## Optional ArcAudio Attention

Off and Legacy retain the existing generation behavior. ArcAudio and Hybrid are explicit opt-ins.

The ArcAudio page shares the song player and displays estimated source activity, selected and rejected attacks, attention shares, state, and phrase boundaries.

Vocal and piano lanes are mixed-audio DSP hypotheses, not separated stems. Confidence represents source evidence, not identification accuracy.

## Learn from Whole Charts and Lighting

Training can rebuild full-map phrase and lighting conditioning separately.

The generator can use audio-conditioned density, movement, and section transitions learned from supported human-made maps. Timing still follows the song.

Learned lighting dynamics use available human event statistics alongside detected accents. These predictions do not guarantee varied, enjoyable, or perfectly synchronized output.

**Always inspect the actual training report and playtest the result.**

## Guide a Section, Preserve the Whole Song

AI creation offers an optional **Mapping Regions** step after Song.

- **Automatic / Skip:** Retains the global approach.
- **Define regions:** Drag across the timeline or enter exact times.
- **Target NPS:** Set a target note-per-second density or an activity-driven NPS range.
- **Mapping style:** Choose a primary style and up to two influences.
- **Source selection:** Choose Auto, Full Mix, or weighted Custom Sources.
- **Custom Sources:** Follow selected sources, such as Spoken from `4:14` to `4:20`.
- **Edge fades:** Blend density and movement near region boundaries without expanding source boundaries.

Legacy retains its original pipeline. Source controls require an ArcAudio attention engine. Uncovered passages inherit the global settings.

Loading new audio clears the previous song's region overrides.

## Continue a Manual Draft

Select one or more time ranges in Studio by dragging across the timeline or entering exact times.

- **Fill:** Preserves existing notes by default.
- **Continue:** Matches surrounding rhythm, flow, motifs, and density.
- **Preview:** Saves a dirty manual draft before generating a preview. The AI candidate remains separate until accepted.
- **Compare:** Switch between Original and Candidate.
- **Regenerate:** Generate another candidate.
- **Discard:** Reject the current candidate.
- **Undo acceptance:** Restore a previous revision after accepting a candidate.

Manual advisory checks inspect unsaved notes without editing or saving them.

## Difficulty Spread

Each enabled difficulty is generated separately, with distinct rhythmic coverage, reading margins, movement, and recovery goals.

Target NPS acts as a density ceiling for active phrases. Sparse passages can fall well below the target.

## Playtest & Diagnostics

Inspect the following during playtesting:

- Approach visibility
- Recovery time
- Direction transitions
- Travel distance
- Parity
- Possible collisions

Diagnostic findings link to specific moments in Studio. Report units and thresholds are visible in the full report.

A static player model cannot certify comfort, ranking eligibility, or musical quality.

## Mapping Guidance

- [[BSMG: Timing, Patterns, and Parity](https://bsmg.wiki/mapping/basic-mapping.html)](https://bsmg.wiki/mapping/basic-mapping.html)
- [[BSMG: Visibility and Jump Settings](https://bsmg.wiki/mapping/intermediate-mapping.html)](https://bsmg.wiki/mapping/intermediate-mapping.html)
- [[BSMG: Difficulty Spreads](https://bsmg.wiki/mapping/downmapping.html)](https://bsmg.wiki/mapping/downmapping.html)

## Editor Shortcuts

### Placing Notes

| Shortcut | Action |
| --- | --- |
| `Q` `W` `E` | Up-left / Up / Up-right |
| `A` `S` `D` | Left / Dot / Right |
| `Z` `X` `C` | Down-left / Down / Down-right |
| `F` | Inverse cut direction |
| `Tab` | Switch red / blue |
| `Delete` | Remove selected object |

### Navigation

| Shortcut | Action |
| --- | --- |
| `Ctrl` + Mouse Wheel | Zoom beat grid |
| Mouse Wheel | Move through the song |
| `Space` | Play / pause |

### File Operations

| Shortcut | Action |
| --- | --- |
| `Ctrl` + `Z` | Undo |
| `Ctrl` + `Y` | Redo |
| `Ctrl` + `S` | Save |

Hover over the grid to see the note you will place. Change its cut direction using a key or the palette, then click to place it.

The red hand is on the left in player view.

## Viewer & Hardware

Studio 3D uses WebGL, with CPU-based chart preparation and GPU drawing. Actual hardware acceleration depends on browser settings.

ArcViewer plays saved, exported maps using its own controls. Unsaved edits must be saved and reloaded before they appear in ArcViewer. The placement overlay remains an editor control.

GPU training uses the local supported CUDA backend when available. CPU training remains available.

**ArcAudio 3.0 Deep** uses four times as many overlapping classifier windows, available CPU threads, and larger CUDA batches while maintaining VRAM headroom.

The application displays the measured device, window count, thread count, batch size, and cache origin. Additional compute does not guarantee better instrument accuracy or source separation.

## Mods & Compatibility

Vanilla and ranked-compatible targets restrict advanced gameplay modifications. Ranking compatibility remains advisory.

- **Vivify:** Requires a compiled Unity bundle.
- **Noodle Extensions:** Advanced effects require game preview.
- **Chroma:** Some advanced environment effects require game preview.

## Versions & Playlists

Studio saves retain revisions. Restoring a revision creates another revision rather than silently overwriting history.

Section tools replace the selected time interval. Inspect transitions at section boundaries after making changes.

BeatSaver playlist import uses map identifiers and verified downloads. Downloaded ZIP files are stored in your reference folder and used to train the local adaptation model.