# 1.0.0
- Ported the mod to Geometry Dash 2.2091 (Geode v6.x).
- Updated multi-platform CI workflow to build `win`, `android64`, `android32`, `ios`, `macm1`, and `macintel` via Docker.
- Added and revised challenge rules:
  - Skips no longer count towards scores.
  - Unfortunately, truly impossible levels will still consume a skip.
- **Planned / In Progress:**
  - Limit practice runs to 3 with no life penalty (disabling practice mode afterward).
  - Award a one-time free skip or practice run option when collecting all 3 coins in a level.
  - Switch level retrieval and downloading to manual web requests instead of in-game delegates.

# 1.0.0-beta.1
- Fixed game crash on exiting and re-entering without saving.
- Fixed unnecessary skip deduction when skipping completed levels.
- Fixed skips being granted while rate-limited.
- Changed nested `LevelInfoLayer` behavior:
  - Playing the current level from the creator's levels while in `ChallengeLevelInfoLayer` (nested) still counts deaths, but not completions.
  - Hidden the skip button inside the nested `LevelInfoLayer`.
  - Completing the current level with coins in a nested layer and then completing it again in the main `ChallengeLevelInfoLayer` without coins still awards the extra lives.

# 1.0.0-beta
- Beta release.
