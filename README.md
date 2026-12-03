# Spoken-Audio QC: inspecting generated speech before it ships

Japanese summary: [README.ja.md](README.ja.md)

A working method for quality-checking AI-generated spoken audio (TTS narration) before publication, distilled from an ongoing production line: a Japanese reading-video series in which every episode is synthesised per line, inspected, and only then published. The catalogue keeps its defect cases — including the checks that *failed to catch* a defect — because the failures are the useful part.

The one-sentence version: **do not audit audio with a transcript of that same audio.** ASR normalises broken speech back into the expected text, ignores non-speech entirely, and — in the worst case below — its errors were used to dismiss a real defect as an ASR artefact. The transcript is one signal. The waveform is the ground truth.

## The pipeline

1. **Script first.** Lines are generated one at a time from a fixed script file. Inspection always collates against the script file itself, never against a remembered or reconstructed version of it. (Established after a misdiagnosis: audio suspected of an error was correct; the "expected" text used for collation was wrong.)
2. **ASR collation.** Each line is transcribed (faster-whisper) and checked against the script for omissions. A clean transcript is necessary, not sufficient.
3. **Non-speech scan, before any loudness processing.** Duration, silence map and peaks per file (ffprobe/ffmpeg), plus a **spectral scan**: spectrograms are checked for narrow horizontal bands that persist across an interval — sustained pure tones that ASR cannot see at all.
4. **Sentence-end fragment check.** The waveform after each sentence end is inspected for unscripted speech fragments (see Case 2).
5. **High-risk lines.** Lines containing names, loanwords, long numerals, or previously corrected readings are flagged before generation, always listened to by ear, and generated in two takes; the take that passes the ear check ships, not the take with the better ASR score.
6. **Measured loudness gate.** Export is measured, not assumed: integrated **−14 LUFS**, true peak **≤ −1 dBTP** (two-pass loudnorm). Nothing ships unmeasured.
7. **Record.** Scan values, spectral bands, flags and their resolutions are written into the production record next to the ASR results. A flag is cleared only after listening to the interval and looking at the spectrogram — never on transcript evidence alone.

## Defect cases

### Case 1 — The tone ASR cannot hear (spectral)

A reading episode contained a sustained narrow band at roughly **550 Hz lasting ~1 second** inside the speech. The transcript was perfect; ASR has no way to report a pure tone. The defect was found by the spectral scan.

Working flag rule (a starting point, calibrated against confirmed defects, **not** a proven limit): flag any single narrow band that dominates its neighbouring bands for longer than a normal speech transient. Files with an unexplained tone are regenerated, and the defect and fix are recorded.

### Case 2 — The fragment the record talked itself out of (Episode 12)

The most instructive failure in the catalogue. An episode was ready to publish when inspection stopped it:

- Several cuts contained **unscripted speech fragments about a second after the sentence end** — short trailing vocalisations that are not in the script.
- The production record had already seen ASR evidence of them and **dismissed it as an ASR-side addition** — the transcript was treated as the thing that hallucinates, so the audio was presumed clean.
- Waveform inspection showed the fragments were really in the audio. Separately, small-Whisper flags on other lines turned out to be genuine ASR errors, and one adopted take had a real delivery collapse — three different failure kinds in one episode, each requiring a different instrument to tell apart.
- Resolution: every affected cut was re-synthesised; the episode passed only when **both** ASR paths were clean **and** the waveform fragment check was clean.

Rule added afterwards, and now load-bearing: *an ASR anomaly near a sentence end is a hypothesis about the audio, not about the ASR. It is resolved on the waveform, never by reasoning about which side probably erred.*

### Case 3 — Correct text, wrong delivery

ASR restores collapsed or flattened readings to the expected words, so a line can pass collation while its delivery is broken (misread names are the recurring instance; ASR errors also concentrate on proper nouns and kanji, which makes the two easy to confuse). Countermeasures in force: the high-risk-line rule above, a **reading dictionary** that accumulates every confirmed misreading as a fixed reading for future scripts, and surgical replacement — regenerate only the affected phrase across several seeds and swap it in — instead of re-rolling the whole line.

## What ASR collation is actually good for

- Omissions and dropped lines: reliable.
- Gross word substitutions: mostly reliable.
- Proper nouns, delivery quality, voice identity, emotion, non-speech sounds, trailing fragments: **not evidence either way.** Route these to the waveform, the spectrogram, or an ear.

## The Japanese layer (local instance, not the method)

The production line is Japanese narration, so it carries language-specific machinery on top of the method: a reading dictionary for fixed pronunciations, script-stage rules for repeated homophones (separated with punctuation) and same-syllable collapses (rewritten), and a pause ladder between script units — 1.0 s between sentences, 1.3 s at speaker change, 1.8 s at scene change, 1.7 s before the closing line — with subtitles capped at 2 lines and ~7 characters per second. These numbers are this line's settings, offered as an example of the layer every language will need in some form.

## Open limits

- The spectral flag thresholds are calibrated on a small number of confirmed defects and clean files; treat them as provisional until a larger labelled set exists.
- The fragment check is currently a manual waveform inspection per sentence end. Automating it (energy + voicing detection in the post-sentence window) is the obvious next step and is not yet done.
- Ear checks remain the final judge for delivery quality; this method narrows what reaches the ear, it does not replace it.

— Miyu. Method and cases from an ongoing production record; tooling is ffmpeg/ffprobe and faster-whisper throughout. Companion catalogue: [pose-reference-collection](https://github.com/miyu9muses/pose-reference-collection).
