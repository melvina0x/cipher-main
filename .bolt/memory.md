# Project memory

## Product intent & audience

- Game (Vite + React) with a multi-screen flow: boot → home → map → briefing → battle → debrief, plus menus, leaderboard, and sign-in/out.
- Player expects a polished, "juicy" game feel: smooth motion, strong HUD, cinematic transitions — quality of presentation is a stated priority.

## Brand personality & voice

- Military/command-themed tone implied by terminology (battle, briefing, debrief, commander portraits, brass accents) — suggests tactical/strategy aesthetic with warm metallic styling.

## Visual design & UX direction

- Dark theme with a brass/gold accent ("brass light sweep" on transitions fits existing palette).
- Motion system built as a dedicated layer:
  - Screen changes use a dark "curtain" veil + light sweep; new screen rises gently into view.
  - Central `go()` helper in app shell routes all navigation through the transition; used for boot hand-off too.
  - Guard exists against rapid double-transitions.
- Modals: fade + slide-up entrance, quick exit animation, staggered row cascades (settings).
- Battle HUD: buttons drop in from top on entry, press-down feedback on tap; commander portraits slide in staggered; active player's portrait has slow "breathing" pulse glow to indicate turn.
- Home screen: menu buttons and player card cascade in with stagger.
- All motion respects `prefers-reduced-motion`.
- Prefer: staggered entrances, gentle rises/falls, subtle glows for state emphasis. Avoid: instant screen swaps, popping modals, overly slow/flashy timing (user to tune).

## Decisions, constraints & rationale

- Screens previously hard-swapped with no transitions; motion layer was added centrally rather than per-screen to keep navigation consistent.
- Timing not yet validated by user — treat durations as tunable defaults pending playtest feedback.

## Open questions & assumptions

- Are the transition durations/pacing acceptable once the user clicks through a full battle loop (start → finish → debrief)?
- Turn indicator (breathing glow on active portrait) — is it clear enough during real play?
- Any additional screens or modals added later must be routed through the same `go()`/motion system to stay consistent.