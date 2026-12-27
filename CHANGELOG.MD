# 0.2.59 2026-12-27
  - Fixed for 4.8.51
  - Added Contra-Time and Contra-Break damage categories

# 0.2.58 2026-11-12
  - Fixed for 4.7.51

# 0.2.55 2026-10-16
  - Fixed for 4.6.53

# 0.2.54 2026-10-14
  - Fixes issue with game no longer responding to input
  - Fix damage meter visual
  - Limit debug log size
  - Zoom factor now persists

# 0.2.53 2026-10-05
  - Improved the Character Damage window with clearer DMG/DPAV value switching.
  - Fixed damage-meter rendering issues affecting overkill colors, borders, highlights, rounded corners, and very small damage ratios.
  - Fixed overkill damage calculation
  - Added more damage allocation (shield, high res, etc.) for accurate damage logging
  - In Battle Metrics, when battle resets AV (i.e. in MoC), shows relative_AV (total_elapsed_AV)

# 0.2.52 - 2026-06-23
  - Fixed for 4.2.54

# 0.2.51 - 2026-06-03
  - Fixed bug in updater not detecting updates

# 0.2.50 - 2026-06-03
  - Fixed bug in overkill calculation
  - Fixed bug with not all attack types displaying and added Assist attack type
  - Added visual for overkill damage
  - Visual fixes for Character Damage window
  - Removed Damage Distribution Pie, Damage Bars, Real-Time Damage

# 0.2.49 - 2026-06-02
  - Fixed for 4.3.51
  - Added badge for Character Legend And Enemy Stats window
  - Added percentage to Character Damage window

# 0.2.48 - 2026-05-01
  - Fixed for 4.2.51
  - Added Character Damage window

# 0.2.47 - 2026-03-29
  - Reworked the Enemy Stats window into a compact table layout with monster portraits, HP icon header, and live HP percentage overlays.
  - Added image caching pipelines for avatar, monster, and property icon textures to reduce repeated runtime asset loads.
  - Improved enemy initialization/state handling by storing enemy base stats as battle stats and keeping MaxHP and CurrentHP aligned from spawn.
  - Fixed exported enemy max HP values to use MaxHP instead of HP in battle data exports.
  - Added IL2CPP bindings for avatar property tables and monster template icon paths used by the new UI asset loaders.

# 0.2.46 - 2026-03-22
  - Fixed Servant damage logging
  - Added Damage Type Breakdown window

# 0.2.45 - 2026-03-18
  - Fixed Resizing

# 0.2.44 - 2026-03-17
  - Fixed for 4.1.51

# 0.2.43 - 2026-02-14
  - Fixed for 4.0.51
  - Added overkill damage in damage chart

# 0.2.42 - 2026-02-10
  - Fixed for 4.0.51

# 0.2.41 - 2026-01-07
  - Fixed for 3.8.51

# 0.2.40 - 2026-XX-XX
  - Added a localized notification that appears when the menu shortcut is used while the UI is hidden, making it clearer how to restore the interface.
  - Improved the reliability of keyboard navigation by fixing an issue that could cause tabbing to become unresponsive in-game.
  - Enhanced mouse input handling for Steam Deck by adding fallback support for additional system mouse events.

# 0.2.39 - 2025-11-14
  - Add version mismatch popup

# 0.2.38 - 2025-11-14
  - Add version mismatch popup

# 0.2.37 - 2025-11-07
  - Fixed for 3.7.51

# 0.2.36 - 2025-11-07
  - Added local config for updater allowing/disallowing updating to pre-release releases on GitHub

# 0.2.35 - 2025-10-11
  - Added battle data export functionality
  - Moved Updater and Export to their own windows
  - Some other minor improvements and refactoring

# 0.2.34 - 2025-09-26
  - Fixed for live

# 0.2.33 - 2025-09-25
  - Fixed for 3.6.51
  - Added a new **Help** window

# 0.2.32 - 2025-08-22
  - Slight delay in loading to accomodate official server users using injectors. Follow the wiki for new [instructions](https://github.com/hessiser/veritas/wiki).
  - Auto(show/hide) UI option for when a battle (starts/ends).  
  - Added a new **Reset** button to reset UI to default state. If this is not enough, delete `appdata/local/veritas/data`.
    - Double clicking the graph also resets the view.
  - Added a new **Show Character Legend** window to replace all legends.
  - New **Fonts** section in settings.  
    - Adjust font sizes for multiple text styles.
  - Touchscreen support.
  - Color and rendering correction.

# 0.2.31 - 2025-08-15
  - Layout and settings are now remembered.
  - UI state and preferences are automatically saved and restored between sessions.
  - New UI options: customize **legend position**, **text style**, and **opacity** for plot elements.
  - Damage pie chart can now be moved around.
  - Word wrapping added for long character names in character damage chart.
