# Big Head, No Neck — design document v0.1

Working title. Draft from the concept research, 2026-12-22. 

## 1. One-liner

Co-op party game for 2-8 friends: you are carnival mascots in giant papier-mâché heads, working disastrous private bookings half-blind and half-deaf to each other.

## 2. Pillars

1. **The head is the game.** It limits what you see, muffles what you say and physically gets in the way. Every system exists to make that funny, not annoying.
2. **Peeking is a decision.** Lifting the head fixes everything for a moment and risks everything. Where, when and who covers you is the core choice.
3. **Nobody has the whole picture.** Each player holds private information the others need.
4. **Failure is the content.** A ruined booking should be funnier than a perfect one, and should still pay something.

## 3. Session structure

- A **night** is 3 bookings of about 7 minutes, with a van/shop break between them (about 25-30 minutes in total).
- Tips from each booking go toward a rising **van quota**. Missing the quota at the end of a night ends the run.
- A full **complaint meter** ends a booking early with whatever tips were earned.
- **Tip rivalry:** the quota is shared, but each player also has a personal tip score shown at the end of the night.
- A **run** is a string of nights with rising difficulty; meta-unlocks persist between runs.

## 4. Player verbs

| Verb | What it does |
|---|---|
| Perform | Pose, dance, wave, take photos with guests. Earns tips and lowers suspicion. |
| Haul | Carry one object at a time (cake, gifts, chairs, balloons). Single carrier only. |
| Peek | Lift the head: full vision, clear voice, heat drops, private task card readable. Guests who see it react. |
| Cover | Stand in sightlines, steer a blind friend by the arm, honk a horn as a signal. |

## 5. Core systems

### The head
- **Vision:** a mouth-hole view with sway. Starts generous and is tightened through playtests.
- **Voice:** your proximity voice is low-pass muffled to others while the head is down.
- **Heat:** rises while the head is down, faster when performing or hauling. At maximum you stumble and eventually faint. Peeking is the only way to cool down, so peeking is compulsory.
- **Bulk:** the head is a large collider. It jams in doorways, knocks over props and bumps other heads.

### Guests and unmasking
- 15-25 guests per venue, each with a vision cone and a visible suspicion icon so that catches feel fair.
- A guest who sees a lifted head shouts "FAKE!", which costs tips and fills the complaint meter. Children are sharper than adults.
- About 8 guest types at launch, for example: biter, skeptic, photographer, lost uncle, hugger, crier.

### Task cards
- Each booking draws 4-6 cards from a pool built from about 12 verbs with swappable props (deliver X to Y, perform for Z, keep A away from B, set up C before the timer).
- Each player gets **private** details on their card (the allergy, who the gift is for, which child is the birthday child). The card is readable only while peeking.

### Complication cards
- One or two per booking, more on later nights: dog, power cut, rival mascot, rain, the wrong cake, a surprise early arrival.

### Venues
- Snap-together room modules (garden, kitchen, hall, living room, toilet, garage) assembled per booking.
- "Birthday", "wedding", "store opening" and similar are prop, guest-mix and music skins over the same modules and task pool.

## 6. Progression

- **Heads** with trade-offs, for example: frog (wide view, booming voice), moon (high tips, jams in every door), fish (narrow view, cools fast).
- **Gear:** hand fan, pocket mirror, horn, spare jaw.
- **Van upgrades:** more gear slots, a look at the next booking's cards.
- Cosmetic body suits and head paint jobs.

## 7. Player count

| Players | Adjustment |
|---|---|
| 2 | Small venue, 4 task cards, fewer guests. In practice one performs while one helps. |
| 3-5 | Standard venue. The target experience. |
| 6-8 | Large venue, parallel task cards, more guests, heads constantly in each other's way. |

## 8. Look, sound and tone

- Tone: wholesome chaos. Bright, silly family-party disasters; no horror.
- Lumpy papier-mâché heads on small stick-legged bodies, flat low-poly venues, saturated party colours.
- Silhouette rule: every head is recognisable as a black shape.
- Audio: muffled voices, a horn per head, cheap party music per skin, a loud guest "FAKE!" sting.
- Voice: muffled with the head down, clear when lifted. No per-head voice effects.

## 9. Tech

- Unity 6.3 LTS, URP, low-poly.
- Netcode for GameObjects 2.x, host-authoritative. Player movement is owner-authoritative.
- Steam P2P and lobbies (Facepunch.Steamworks with its transport).
- In-house proximity voice: Steam's built-in voice API for capture and compression, relayed through the host, played on a 3D AudioSource per player. Muffle is a low-pass filter on that source, toggled by synced head state.
- Restricted view: URP full-screen mask with sway, plus comfort settings for motion sickness.
- UI: UI Toolkit (UXML, USS, `UIDocument`) for everything, including world-space icons above guests. No uGUI. The head's view mask is a render effect, not UI.
- Guests: host-only NavMesh state machines with low-rate sync and a few raycasts per second.
- Doorway jams: a simple head collider, no physics joints.

Unverified and to be proven in the first days: the Steam voice API calls in Facepunch.Steamworks, voice quality and delay over the host relay, and toggling the muffle filter at runtime in a build.

## 10. Risks

1. **The handicap feels like a chore.** Blindness and muffling are annoying on a task list. Mitigation: prototype this first, start with a generous view, tighten only while it stays funny.
2. **Players hide in the toilet to peek.** Mitigation: heat makes peeking frequent, private cards make it necessary mid-task, guests wander.
3. **Guest AI tuning** takes longer than expected.
4. **External voice chat** (Discord) bypasses the muffle. Cannot be prevented; proximity information and private cards reduce the benefit.
5. **Competition:** Super Mascot Star (unreleased) is the closest title found. The Steam store could not be opened during research, so competitors need a direct check.

## 11. Two-week prototype

- **Week 1:** Steam lobby, voice, one greybox house, head mask, muffle, lift, heat, doorway jams.
- **Week 2:** 10 guests with suspicion, 4 task cards, tips, one complication.
- **Test:** 3 fresh groups of 4.
- **Pass:** at least 2 groups ask for another round, each produces 3 or more unprompted laughs per 10 minutes, and players argue about when to lift.
- **Fail:** players treat the head as an annoyance and hide to peek.

## 12. Rough milestones after the prototype

1. Vertical slice: one full night, 3 heads, 6 guest types, shop.
2. Content: all modules, task verbs, complications, heads and gear.
3. Steam page and demo.
4. Early Access launch at the $5-10 price point.

## 13. Decisions

- Decided 2026-12-22: co-op with tip rivalry, papier-mâché + low-poly, wholesome chaos, muffle only.
- Open: final name.
