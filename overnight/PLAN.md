# Overnight run: Big Head, No Neck prototype

Prepared 2026-12-23 in a cloud session that could not reach the PC. Not started.
Use the `terrahutton-skills:overnight` skill (not `th-overnight`, which is for slide presentations).

- **Project:** `D:\ISAK\Claude\big-head-no-neck`, Unity 6000.3.22f1, URP 17.3
- **Remote:** `https://github.com/Isklett/Big-head-no-neck`
- **Deadline:** _ask the user_
- **Last tick:** _none_
- **In progress:** _none_

## Goal

As much of `TASKS.md` as possible, in the order below, compiling and tested with two local game instances. Success in the morning: two instances on this PC join each other and the user can walk around the greybox house with the head, view mask, lift and heat working. Guests and task cards are extra.

## Decided by the user

- Game design as in `GDD.md`: co-op with tip rivalry, papier-mâché and low-poly, wholesome chaos, muffle-only voice.
- Voice chat is built in-house; no paid assets.
- All UI is UI Toolkit. No uGUI.
- No co-author lines in commits.
- No browser sessions left open afterwards.

## Proposed rules, confirm in the interview

- Unlike the skill's default, work directly in this project: building it is the job.
- Work on a new branch `overnight-prototype`. One commit per finished task, pushed to that branch. Never push to `main`, never force-push.
- Use only the Unity editor that has this project open. Leave everything else on the PC alone.
- Free packages only: Unity's registry, plus Facepunch.Steamworks and its transport from their official GitHub.

## Questions for the interview

1. Deadline, as a date and time.
2. Are the proposed rules above OK?
3. Will the PC stay on, plugged in, unlocked, with Unity and Steam running and signed in?

## Before the user leaves, all must pass

1. The editor can be controlled: compile, read the console, enter and leave play mode, and take a screenshot that is not blank.
2. `git push -u origin overnight-prototype` works.
3. The loop and the heartbeat from the skill are running, and keep-awake is started.

If gate 1 fails, say so and do not promise a night of work.

## Testing without a second Steam account

Steam will not let one account join itself. So:

- Put the transport behind a switch: Unity Transport on localhost for tests, Facepunch transport for Steam.
- Test with two local instances (Multiplayer Play Mode, or the editor plus a Windows build).
- For tonight, "Done when" checks that need two machines are met by two local instances. Log them in `RESULTS.md` as **not verified over Steam**.
- Sound quality, comfort and fun cannot be judged tonight. List them for the user.

## Backlog

Task IDs refer to `TASKS.md`; its "Done when" column applies.

- [ ] N1 Project setup, plus Run In Background on
- [ ] N2-local Host and join over localhost, with UI Toolkit buttons
- [ ] V1 Greybox house and NavMesh
- [ ] P1 First-person controller
- [ ] P2 Body and head seen by others
- [ ] P3 Head down / lifted, synced
- [ ] P4 View mask
- [ ] P6 Heat
- [ ] P7 Head bulk and doorway jams
- [ ] P8 Carry
- [ ] P9 Horn
- [ ] Q1 Debug panel
- [ ] N3 Voice capture and loopback (needs Steam running and a microphone)
- [ ] N4, N5 Voice send and playback, over localhost
- [ ] N6, N7 Proximity and mic handling
- [ ] N8, P5 Muffle, and its hookup to the head
- [ ] A1, A2 Guests and sight
- [ ] G1, G2, G3 Task cards, private details, tips and complaints
- [ ] A3, A4 "FAKE!" and guest types
- [ ] G4-G9 Cards, dog, booking flow
- [ ] N2-steam Steam lobby code, compiled but left for the user to test
- [ ] CLEANUP Leave play mode, stop test instances and helpers, all work pushed

An item that fails three or four times is marked `[blocked]` with what was tried, and the run moves on.

## Needs the user afterwards

- N2 over Steam and N9: second machine and second Steam account.
- Q2, Q5: real players.
- Merging `overnight-prototype` into `main`.
