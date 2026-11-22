# BRIEF-V4-LIMITED-IMPL-01-MEASURE — DRAFT (not dispatched)

First implementation step for the limited-conditions V4 (cf-0230). DRAFT only: do not run until the definition brief (BRIEF-V4-LIMITED-COMPLETION.md) is dispatched by the room. No render is needed — measure the delivered v19 files.

## Task

Measure the delivered v19 piece against physics-gate conditions P3, P6 and P7 of the definition brief, using only files already in the VM delivery tree. Work in the VM (Python, no PC render).

Inputs (verify hashes first):
- `delivery/offline-v19/piece-8s-v19-photo.mp4` (sha256 `fca37ce037122b43…`, 25,066,078 B)
- `delivery/offline-v19/frame-0096.png` (sha256 `41b3c3d58c0340d9…`)
- `delivery/offline-v19/numbers-v19-prod.json` (the v19 record to reproduce against)
- `delivery/offline-v4-1-5/REPORT-V4-1-5.md` §3/§8 (the G-LINE measurement definition: axis-parallel 5–15 px band-pass depth, no pre-highpass; smooth window x0=460,y0=0 and bark window x0=368,y0=270, 256x256, decided from the base photo alone)
- Base photo: the v2 production loop's `moth-on-bark.jpg` (sha256 `a2cd6a1b409520aa`) — if it is not in the VM, read the photo baseline values from the v4-1.5 report (photo max 63.7 per mille) and state that the windows were re-derived from the v19 frame-0096.png instead, or fetch the photo from the PC and hash-verify it first.

## Measurements (all with numbers, no eyeballing)

1. P6 grid lines: extract frames 0 / 48 / 96 / 144 / 191 from the mp4 (ffmpeg, verify frame count 192 first). For each frame, compute the G-LINE depth (both axes, both windows) with the v4-1.5 definition. Report the max depth per frame and per row, the dominant period per row, and whether one period stands across all four rows. PASS if max depth ≤ 63.7 per mille on all five frames and no single periodic signature stands across all rows.
2. P3 warp reproduction: recompute the frame-96 green-channel transport displacement with the v19 yardstick (shx = -nx*depth*(1-1/n), output pixels, S = 4.8 m) from the recorded transport field if available in the VM, otherwise state that the field is PC-side and record P3 as UNVERIFIED (do not fabricate the number). If the field is available, PASS if mean/p50/p99 are within ±10% of 13.251 / 11.868 / 36.207 px.
3. P7 encode: ffprobe the mp4 (codec, size, fps, frames, duration, pix_fmt) and decode frames 0 / 96 / 191 against the v19 frame PNGs; report MAE/max/p99.9. PASS if inside the v19 recorded band and no off-by-one.
4. C statistics (supporting, not gated): C p99 mean over the five frames and crush per frame, for the record.

## Deliverable

`delivery/v4-limited-measure/REPORT-V4-LIMITED-MEASURE-01.md` + `numbers-v4-limited-measure-01.json`: per-frame tables, the PASS/FAIL per condition (P3/P6/P7), the exact commands used, and the decision for the next step:
- If P6 FAILs: the next job is the transport band-limit fix at the v19 scale (v4-1.5 technique, sigma chosen from the |ds/di| ladder, max|ds/di| ≤ 0.25) + re-render on the PC.
- If P6 PASSes and P3/P7 PASS: the next job is the expression gate (Gemini seat judgment on frame-0096.png, criteria E1–E3).
- If P3 is UNVERIFIED (field PC-side): the next job is a PC-side warp re-measurement; do not mark P3 PASS.

## Rules

- No parameter tuning, no re-render, no code changes. Measure only.
- If any input hash mismatches, stop and report the mismatch; do not substitute another file.
- Evidence honesty (PROTOCOL v4.6): unmeasured is reported as unmeasured, never as verified.
