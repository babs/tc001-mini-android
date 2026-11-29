# 005 — Sideways, the picture sits at the USB port too

**Status**: shipped
**Requested by**: babs
**Date**: 2026-11-29

## Problem

Spec 004 put the picture next to the USB port, where the camera plugs in, only upside down. Sideways (90°, 270°) the screen stays portrait, so the picture sits at the far end of the phone from the camera.

## Solution

Sideways, the screen goes to reversed portrait as upside down: the picture sits at the USB port edge, the readouts next to it, the buttons at the far end. The picture, readouts and status message still turn in place to read upright, as in spec 003, by what the screen has not turned.

## Scope

- Reversed portrait at 90°, 180° and 270°; portrait only upright.
- Sideways, the scale band stays on the screen's bottom edge of the picture (between the picture and the readouts), so it swaps sides compared with spec 003: the user's right at 90°, left at 270°.
- Recording holds the screen until Stop, as in 004-AC5.

## Out of scope

- Turning the button labels (unchanged from spec 003).

## Acceptance criteria

- [x] **AC1** At 90° and 270° the picture is at the USB port edge, the readouts beside it, the buttons at the far edge; the picture labels, readouts and status message read upright; the scale band sits between the picture and the readouts, hot end up.
- [x] **AC2** A photo taken sideways is the 832 x 768 picture as the screen showed it, upright, with `orientation` 90 or 270.
- [x] **AC3** A recording started upright and turned sideways keeps the screen in portrait until Stop, then the screen turns; the file is the 768 x 832 H.264 MP4.

## Phases

### Phase 1 — Reversed portrait sideways
- Work: `screenRotation` reversed portrait for every turned quarter; the sideways band placed by the screen turn instead of the phone turn.
- **Covers**: AC1, AC2, AC3
- **Data model impact**: none
- **DoD**: `./gradlew clean test check assembleDebug assembleRelease` green; JVM tests on the screen rotation and the band edge; on the emulator (debug replay): screenshots at 0/90/180/270, a photo at 270 checked, a recording started at 0 and turned holds the screen until Stop.

## Data model impact (summary)

None.

## Decisions

- Supersedes 003-AC8's band side ("the phone's portrait bottom edge"): the band follows the screen's bottom edge, now the phone's portrait top edge sideways.
