CS2 DEATH UPDATE — UPDATE

Based on the previously working cs2_death_update_team_winloss_no_c4 package.
The existing project, map, weapons, sounds (except C4 content already removed), controls,
login, Firebase configuration, and other modes have been retained.

Changes in this update:
- Online team round/match results are shown in a compact card below the scoreboard,
  not as a full-screen result overlay. The card does not capture pointer/touch input.
- Round card shows the round winner, current CT:T score, and the top kill contributor
  for that round (kills measured against the round-start baseline).
- Final match card shows VICTORY/DEFEAT, final CT:T score, and match MVP.
- Final match still waits 7.5 seconds before returning players to the menu.
- Firebase roundWins is normalized to numeric CT and T values, so a missing team key
  displays as 0 instead of undefined. The host also updates the local score from the
  committed transaction result before showing the final result.
- Remote dead bots freeze at their death position. On respawn, ragdoll state and body
  rotations are reset so they stand upright and resume normal animation.
- Bot movement speed is closer to the player's 6 units/second speed.
- Navigation grid is finer and covers the current custom 80x80 map; it checks the
  current map colliders while routing to avoid walking through walls and crates.
- Team spawn coordinates are kept at the original project values:
  CT: [-22,34], [-29,34], [-17,34], [0,34]
  T:  [22,-34], [29,-34], [17,-34], [0,-34]

Firebase:
- database.rules.json is included and is the same working rule set from the previous
  no-C4 package. Publish it in Realtime Database > Rules if needed.

Validation performed:
- JavaScript module syntax check (node --check)
- Firebase rules JSON parse
- ZIP integrity test

Not claimed as tested:
- A live multiplayer match against the user's Firebase project. This requires a real
  authenticated online session and cannot be simulated in this local package check.
