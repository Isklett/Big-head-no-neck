# Prototype task list

Two-week prototype from `GDD.md` section 11. Goal: answer one question — **is the head funny or annoying?**

Scope rules for every task:

- Greybox only: primitives, flat colours, no art, no menus beyond what is listed.
- One venue, 2-4 players, no meta-progression, no shop.
- Host-authoritative unless a task says otherwise.
- **All UI uses UI Toolkit (UITK):** UXML for layout, USS for styling, `UIDocument` in the scene. No uGUI: no `Canvas`, no `UnityEngine.UI`, no TextMeshPro UGUI components, no `OnGUI`. This includes the debug panel and the icons above guests (world-space UITK).
- A task is done only when its **Done when** check passes in a two-client session.

Agents: **NET** networking, **PLAY** player and head, **AI** guests, **GAME** tasks and scoring, **QA** test and build. **ISAK** marks things only the human can do.

## Before day 1 (ISAK)

| ID | Task |
|---|---|
| H1 | Connect the PC; create the Unity 6.3 LTS project in `D:\ISAK\Claude\big-head-no-neck` (URP 3D template). |
| H3 | Have Steam running on two machines with two accounts for testing. The prototype uses Steam's public test app ID 480; no Steamworks account is needed yet. |
| H4 | Line up 3 groups of 4 testers for days 13-14. |

## Week 1: the head works over the network

| ID | Agent | Task | Depends on | Done when |
|---|---|---|---|---|
| N1 | NET | Project setup: Netcode for GameObjects 2.x, Facepunch.Steamworks, Facepunch transport, Input System, folder layout, `.gitignore`, Git LFS. | H1 | Project opens with no console errors; first commit pushed. |
| N2 | NET | **Spike:** host and join through a Steam lobby (invite or lobby code). Minimal on-screen host/join buttons. | N1, H3 | Two machines on different networks see each other's capsule move. |
| N3 | NET | **Spike:** voice capture and compression with Steam's built-in voice API through Facepunch.Steamworks (record, read compressed data, decompress to PCM). Local loopback only. | N2 | You hear your own voice played back from the decompressed data, with a mic level meter on screen. |
| N4 | NET | Voice transport: send compressed voice frames from each client to the host on an unreliable channel, host relays to the other clients. Sequence number and sender ID per packet; frames kept under the transport's packet size. | N3 | Two machines exchange voice packets; a debug counter shows packets sent, received and lost. |
| N5 | NET | Voice playback: one streaming AudioSource per remote player, fed from a ring buffer with a small jitter buffer (start about 100 ms). Late packets are dropped, gaps are filled with silence. | N4 | Speech is intelligible between two machines, end-to-end delay under 300 ms, no growing delay over 10 minutes. |
| N6 | NET | Proximity: the playback AudioSource sits on the remote player's head, full 3D spatial blend, tunable falloff distance. | N5, P1 | Volume and direction follow the other player's position. |
| N7 | NET | Mic handling: push-to-talk and open-mic modes, a simple noise gate, input device taken from Steam's voice settings, mute key. Expose each player's current loudness as a synced value. | N5 | Silence sends no packets; loudness value is visible in the debug panel. |
| N8 | NET | **Spike:** muffle. AudioLowPassFilter on a remote player's playback source, toggled by a synced bool. Test in a build, not only the editor. | N5 | Pressing a key muffles and unmuffles your voice for the other player within 0.2 s. |
| N9 | NET | 4-player voice test over the internet for 15 minutes, including one client on Wi-Fi. | N6, N7 | No dropouts longer than 1 s; host upload stays under 100 kbit/s. |
| P1 | PLAY | First-person controller: walk, sprint, jump, look. Owner-authoritative, synced transform. | N2 | Movement is smooth on the remote client at 100 ms simulated latency. |
| P2 | PLAY | Third-person body others see: capsule body, stick legs, large sphere head. | P1 | Each player sees the others' heads turn with their look direction. |
| P3 | PLAY | Head state (down / lifted), hold-to-lift input, synced. Remote players see the head raise. | P2 | Lift state matches on all clients. |
| P4 | PLAY | Restricted view: URP full-screen mask with a mouth-hole shape and sway when moving. Hole size and sway exposed as tunable values. Off while lifted. | P3 | View is masked only while the head is down; values can be changed at runtime from a debug panel. |
| P5 | PLAY | Muffle hookup: head down applies the N8 filter to that player's voice for everyone else. | P3, N8 | A listener can tell head-down from head-up by sound alone. |
| P6 | PLAY | Heat: rises while head is down (faster when sprinting or carrying), falls while lifted. Simple bar on the HUD. At maximum: stumble, then a 5 s faint. | P3 | A player who never lifts faints after about 60 s; values tunable. |
| P7 | PLAY | Head bulk: head collider wider than a standard door. Doors come in two widths; the narrow one needs a crouch or a sideways turn. Head knocks over loose props. | P2, V1 | A player walking straight at a narrow door gets stuck; props topple when bumped. |
| P8 | PLAY | Carry: pick up, hold and drop one object. Single carrier, host-owned physics while loose. | P1 | Two players can hand an object over by drop and pick-up without desync. |
| P9 | PLAY | Horn: a key plays a positional honk for everyone. | P1 | Others can locate the honker with eyes closed. |
| V1 | GAME | Greybox house: garden, hall, kitchen, living room, toilet, 5-6 doors (two narrow), baked NavMesh, a van spawn point outside. | N1 | All rooms reachable by players and NavMesh agents. |
| Q1 | QA | Debug panel: tune view hole, sway, heat rates, muffle cutoff at runtime; host values apply to all. | P4, P6 | Changing a value on the host changes it on clients. |
| Q2 | QA | **Week 1 gate:** 4-player internal session of 15 minutes with head, heat, muffle and doors only. Write down what was funny and what was annoying. | all above | Notes committed as `playtests/week1.md`. |

Voice is built in-house instead of bought (decided 2026-12-23), which adds about 3-4 days to week 1. If N3-N5 do not give intelligible two-way voice by day 5, stop and report: voice is the core of the game. Fallbacks, in order: Unity's Vivox voice service (free tier), or the open-source UniVoice library.

Known limits of the in-house voice for the prototype: no echo cancellation (testers need headsets), only a basic noise gate, and it works only with Steam running.

## Week 2: a booking you can play

| ID | Agent | Task | Depends on | Done when |
|---|---|---|---|---|
| A1 | AI | Guest agent: host-only NavMesh state machine (wander, idle, watch, follow), low-rate sync to clients. 10 guests, capsules with a face. | V1 | 10 guests wander the house with no visible jitter on clients. |
| A2 | AI | Guest sight: vision cone, 2-3 raycasts per second against player heads. Suspicion rises while a lifted head is in view. Visible icon above the guest fills up (world-space UITK; if it costs too much with 10 guests, use a sprite or quad, not uGUI). | A1, P3 | Standing behind a wall or another player blocks the cone. |
| A3 | AI | "FAKE!": at full suspicion the guest points, plays a loud sting, costs tips and adds to the complaint meter, then cools down. | A2, G3 | Everyone hears the sting and sees who was caught. |
| A4 | AI | Two guest types: **child** (sees further, follows mascots) and **adult** (shorter sight, stands still more). | A2 | The difference is noticeable without being told. |
| G1 | GAME | Task card system: draws 4 cards per booking from the four below; each card has a public line and a private detail given to one random player. | N2 | Each client gets the same public cards and different private details. |
| G2 | GAME | Private card UI: the detail is readable only while the head is lifted. | G1, P3 | With the head down the card text is hidden. |
| G3 | GAME | Tips and complaints: shared tip total, per-player tip score, complaint meter. HUD shows all three. | N2 | Values match on all clients. |
| G4 | GAME | Card: **Deliver the cake** — carry it from the van to the right table (private: which table). Drops damage it and reduce the tip. | G1, P8 | Completes and pays; wrong table pays less. |
| G5 | GAME | Card: **Photo time** — hold a pose next to the birthday child for 5 s (private: which child). | G1, A4 | Completes only with the correct child. |
| G6 | GAME | Card: **Hand out gifts** — three gifts to three guests (private: who gets which). | G1, P8 | Each correct gift pays; wrong ones add a complaint. |
| G7 | GAME | Card: **Dance** — stand in the marked area and press prompts for 10 s while at least 3 guests watch. | G1, A1 | Completes and pays the player who danced. |
| G8 | GAME | Complication: **the dog** — a fast NavMesh agent that chases whoever carries something and trips them. | A1, P8 | The dog makes a cake delivery noticeably harder. |
| G9 | GAME | Booking flow: start from the van, 7-minute timer, ends on timer or full complaint meter, results screen with team tips and per-player ranking, restart. | G1, G3 | Three bookings can be played back to back without restarting the app. |
| Q3 | QA | Windows build, joined through Steam on two machines; 30-minute soak with 4 players. | G9 | No disconnects, no blocking errors. |
| Q4 | QA | Playtest kit: one-page instructions, observer sheet (laughs per 10 minutes, peeking locations, complaints about controls, asked to replay yes/no), OBS recording setup. | G9 | Kit committed in `playtests/`. |
| Q5 | QA + ISAK | Run 3 external groups of 4, one night each. Fill in the observer sheets. | Q3, Q4, H4 | Results committed as `playtests/week2.md`. |

## Pass or fail

- **Pass:** at least 2 of 3 groups ask for another round, each group produces 3 or more unprompted laughs per 10 minutes, and players argue about when to lift.
- **Fail:** players treat the head as an annoyance, or hide in the toilet to peek.

On a fail, widen the view and speed up heat once and retest with one group before dropping the concept.

## Not in the prototype

Shop, van upgrades, multiple heads, gear, more than one venue, venue skins, art, music, settings menu, 5-8 players, saves.
