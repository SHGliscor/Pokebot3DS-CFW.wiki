POKEBOT3DS-CFW
==============

PURPOSE
-------
POKEBOT3DS-CFW combines the Qt dashboard with the proven RAM-authoritative
starter backend.

CURRENT GAME SUPPORT
--------------------
ALPHA SAPPHIRE ONLY.

The current release is validated only for Pokémon Alpha Sapphire
(Title ID 000400000011C500). Do not use its current RAM map, code.ips, or
starter automation with Omega Ruby or any other Pokémon title.

English is the ONLY currently hardware-verified in-game language.
No other Alpha Sapphire language is currently verified. Japanese and the other
available in-game languages must remain marked UNVERIFIED until each completes
finite hardware validation. The RAM/state-based design may make them compatible,
but compatibility is not being claimed yet.

CFW / FIRMWARE BASE
-------------------
POKEBOT3DS-CFW uses Nexus3DS CFW as its firmware base, not stock Luma3DS.
Nexus3DS is Luma-derived, so Rosalina, game patching and InputRedirection
behaviour remain familiar.

The supplied boot.firm contains custom Pokebot modifications that add the
read-only RAM bridge used by the PC bot on UDP 4952. No Pokémon-specific shiny
logic is placed in the CFW; the PC bot reads and validates game RAM through the
bridge. Controller input remains the Nexus3DS/Luma-derived InputRedirection
path on UDP 4950.

There is NO emulator screen and NO capture/gameplay surface in the UI.

The capture card remains optional and external.

LOCKED STARTER MODULES
----------------------
The three starter modules were copied from the validated modular unlimited
backend and were NOT edited by the Qt integration.

Torchic:
  pokebot/starters/torchic.py
  SHA256: f3a50bc7c644dcb5dd7f4d5f12e9f64b038a0f05514cf4ce896f748f530bfb6d
  hardware validation: 10/10

Treecko:
  pokebot/starters/treecko.py
  SHA256: f0a412924442c667fd6f3280a5b759290cdfff2b9ede176698f2c4e3304c95a5
  hardware validation: 10/10

Mudkip:
  pokebot/starters/mudkip.py
  SHA256: d2f8d78e9900743cc319be48eda7f4d2572814a33f12b7d82cbd7cebd7bd01ef
  hardware validation: 10/10

MODULARITY RULE
---------------
A starter-specific issue must be fixed ONLY inside that starter's module.
The Qt UI never imports one starter from another starter.

LIVE DASHBOARD
--------------
The Dashboard now controls the real backend:

- Select Treecko / Torchic / Mudkip
- Start unlimited hunt
- Request a safe Stop
- Run RAM bridge connection test
- Show current bot status
- Show live PK6 encounter data
- Show PID / EC / TID / SID / shiny XOR
- Show IVs, nature, ability and Hidden Power
- Show encounter/session rate and timing
- Show phase/lifetime counters
- Show RAM read count
- Show recent shiny metadata
- Show live backend log
- Generate support ZIPs on shiny, safety hold or manual stop


INCLUDED 3DS FILES
------------------
The release contains:
  3ds_sd\boot.firm
  3ds_sd\luma\titles\000400000011C500\code.ips

These are copied to the SD card manually. RUN_REQUIREMENTS.bat is PC-only.

boot.firm SHA256:
  acb83ee208b44a852ebaa3ae94ff22d4b96ec060b21443722f5451b477027a3e

code.ips SHA256:
  f0464aae8e3da36c02d1c6ff999f9b1aec4338086542687ddf296ceac425dc78


START
-----
1. Put this folder on the Windows PC running the bot.
2. Ensure the custom Nexus3DS-based POKEBOT3DS-CFW RAM-bridge boot.firm is installed and running.
3. Enable InputRedirection from the Nexus3DS Rosalina menu.
4. Run:
       POKEBOT3DS-CFW.bat

If PySide6 is not installed:
       py -3 -m pip install -r requirements.txt

STOP BEHAVIOR
-------------
STOP is immediate.

When Stop is pressed:
- the hunt cancellation flag is set immediately,
- UDP 4950 is forced to neutral,
- reset-route sleeps and RAM-gate waits are cancelled,
- the bot does NOT intentionally finish the cycle or return to the Birch bag.

If one bounded RAM UDP request is already awaiting its reply, worker shutdown
may wait for that request's configured socket timeout, but no new gameplay input
is authorized after Stop.

RESET BUTTON
------------
The screenshot's RESET button is present for visual fidelity, but it is
intentionally disabled in this build.

The production RAM-authoritative hunt loop owns resets. A free manual reset
button would bypass the safety architecture.

CONNECTION STATUS
-----------------
RAM Bridge readiness is actually tested with GAME_INFO.

InputRedirection UDP has no acknowledgement/handshake, so the UI says
"Configured (Nexus3DS/Luma UDP 4950)" rather than falsely claiming a confirmed input
connection.

RUNTIME FILES
-------------
runtime/logs/
runtime/stats/
runtime/raw/
runtime/recent_shinies.json

Raw PK6 evidence is rolling and keeps only the latest 10 per starter.

SAFETY
------
- No GDB.
- No RAM writes.
- No OCR/image shiny authority.
- No emulator/capture window.
- Capture card optional diagnostics only.
- Shiny => absolute hold.
- Wrong species/checksum/TID-SID/state/read failure => safety hold.
- Next reset only after a valid non-shiny PK6.


DASHBOARD v0p5 CHANGES
----------------------
The visible LOG panel has been removed from the Dashboard.

It is now:
  LAST SEEN POKÉMON

Newest encounter is at the top and rows show:
  # / Species / Nature / Gender / HP / Atk / Def / SpA / SpD / Spe / SV

Backend logs are NOT removed. They continue to be written under runtime/logs/
and are included in support ZIPs.

The former:
  LIVE STARTER DATA

panel is now:
  PARTY POKÉMON

It has six party rows showing:
  Slot / Species / Nature / Gender / IVs / PID / Shiny

Party telemetry is a finite one-shot read after the authoritative encounter
decision. It is not continuously polled and does not participate in shiny or
reset authority.

The three locked starter modules are unchanged.


DASHBOARD v0p6 - AUTOMATIC SESSION STATS
----------------------------------------
SESSION STATS is now fully automatic.

The manual "Reset Session Stats" button has been removed.

The panel now includes:
  Resets
  Encounters
  Phase Seen
  Shinies
  Encounters/Hour
  Longest Hunt
  Session Time
  Highest SV
  Lowest SV

Behavior:
- Resets increments automatically when each new reset cycle begins.
- Session stats refresh automatically at the reset boundary.
- They refresh again after the reset route reaches the starter handoff.
- Encounter/phase/SV/rate/timing values refresh after each authoritative PK6.
- No manual stats-reset button is required.

This does not alter the three locked starter controllers.


WINDOW FRAME BASELINE
---------------------
The Qt application MUST use the standard native Windows window frame.

Required behaviour:
- native minimise
- native maximise/restore
- native close
- normal title-bar dragging
- normal edge/corner resizing

Do not reintroduce Qt.FramelessWindowHint or custom replacement window controls.


QT v0p8 - SESSION CLOCK / RATE / TARGET PHASES
-----------------------------------------------
SESSION TIME
- Starts at the exact moment START HUNT is pressed.
- Updates continuously while hunting.
- Freezes immediately when STOP is pressed.
- The backend may still finish its safe RAM boundary, but the displayed
  session timer does not continue after the user's Stop click.
- Pressing START again resumes the same session timer.
- Stop does NOT clear encounters, resets, shinies or session time.

ENCOUNTERS / HOUR
- The Qt dashboard now owns the displayed session rate.
- Formula: completed authoritative encounters / active session time.
- It updates every 500ms.
- Between encounters the denominator grows, so the rate naturally decays.
- When the next authoritative encounter completes, the numerator increments
  and the displayed rate jumps upward again.
- Worker-local rate values are not allowed to overwrite this display.

PHASE
- "Longest Hunt" has been removed/renamed to "Phase".
- The selected starter shows:
    Phase <index> • <seen> seen
- The Session Stats panel also has a TARGET PHASES section showing all three:
    Treecko
    Torchic
    Mudkip
- Each starter owns its own phase counters.
- Hunting Torchic cannot advance Treecko or Mudkip phase counters.
- A shiny ends only that target's current phase and advances its phase index.

NO SESSION CLEAR ON STOP
- The old session-stat reset behavior is not used.
- Stop freezes the clock and preserves all visible session data.
- Starting again continues from the preserved totals.

The three locked starter modules remain byte-for-byte unchanged.


QT v0p9 - STARTUP REGRESSION FIX
--------------------------------
Fixed:
  AttributeError: 'DashboardPage' object has no attribute 'live_values'

Cause:
LIVE STARTER DATA had already been replaced by PARTY POKÉMON, but the starter
selection method still contained two old writes to:
  self.live_values["Species:"]
  self.live_values["Ability:"]

Those stale writes are removed.

The PARTY POKÉMON panel remains RAM-driven only and is not filled with fake
starter placeholder data when a target is selected.

SESSION TELEMETRY BEHAVIOR IS UNCHANGED FROM v0p8
-------------------------------------------------
- Session Time begins exactly when START HUNT is pressed.
- It freezes immediately when STOP is pressed.
- Starting again resumes from the existing elapsed time.
- Existing session encounters, resets and shinies are not cleared by Stop.
- Encounters/Hour is owned by the UI session stopwatch:
    * it decays continuously while the hunt is running,
    * it freezes while stopped,
    * it jumps upward after each newly completed authoritative encounter.
- "Longest Hunt" remains removed and replaced by "Phase".
- Each starter retains its own persistent target phase.

No locked starter module was changed.


QT WINDOW CONTROLS — CURRENT BASELINE
-------------------------------------
Older experimental builds used a frameless Qt window with custom controls.
That design is retired and must not be restored.

The current application uses the standard native Windows frame with:
  minimise / maximise / restore / close
  normal title-bar dragging
  normal edge/corner resizing

The existing safety-aware closeEvent remains in use: if a hunt is running,
Close requests the same immediate cancellation, releases controller input,
and keeps the window open only while the worker exits.

No starter controller changed.


QT v0p11 - PARTY CARDS + STARTUP PARTY REFRESH
----------------------------------------------
Fixed the party panel not updating when a Pokémon was already in the party
before Start Hunt was pressed.

Cause:
The party snapshot was only emitted after a completed hunt encounter.

Fix:
The normal startup / connection GAME_INFO probe now also performs exactly one
bounded six-slot party snapshot when Alpha Sapphire + sango-2 are ready.

Therefore a Torchic already present in party slot 1 should appear immediately
after the dashboard's connection test completes, even while the bot is IDLE.

PARTY POKÉMON UI
----------------
The table has been replaced by six visual cards in the requested 3 x 2 layout.

Each populated card displays:
- ORAS Pokémon front image when available
- Slot number
- Species
- Gender
- Shiny marker

Hover over a card to see:
- Nature
- Hidden Power
- IVs
- EVs
- Pokérus status
- Gender
- SV

Sprite images are presentation-only. They are asynchronously cached under:
  runtime/sprites/

If the public ORAS sprite image cannot be downloaded, all RAM-derived textual
party data still displays and no authority logic is affected.

Party RAM reads are bounded:
- once on successful startup / connection test
- once after each authoritative encounter result

There is no continuous party polling.

PK6 parser telemetry now also exposes Gen 6 EVs and Pokérus state using the
standard decrypted PK6 fields.

No locked starter module changed.


QT v0p12 - COMPACT LAST SEEN LEDGER
-----------------------------------
LAST SEEN POKÉMON now matches the compact reference layout:

  [sprite]  HP  ATK  DEF  SPA  SPD  SPE  SUM  SV

Newest encounter is always the first row.

The panel keeps up to 7 recent encounters.

IV colour cues:
- 31 = gold
- 25-30 = green
- 0 = purple
- 1-5 = red
- other IVs = white

SV:
- normal encounter = red
- shiny encounter = gold

Hover any cell in a row to see:
- Species
- Gender
- Nature
- PID
- complete IV spread
- IV Sum
- SV

The species image uses the same cached ORAS front-sprite loader as Party Pokémon.

No locked starter module changed.


QT v0p13 - LAST SEEN LIVE FEED FIX
----------------------------------
LAST SEEN POKÉMON now has its own backend signal instead of being dependent
on the general encounter UI callback.

For every authoritative PK6:
1. Backend builds one compact Last Seen payload.
2. Payload is written to:
       runtime/last_seen_oras.json
3. Backend emits:
       last_seen_entry
4. Dashboard inserts the row immediately at the top.

The most recent 7 entries are persisted.

When the dashboard opens, it reloads runtime/last_seen_oras.json so Last Seen
does not become empty just because the UI was stopped/reopened.

This is separate from starter authority and does not modify the locked
starter modules.


QT v0p14 - REAL SETTINGS + SHINY SOUND
--------------------------------------
SETTINGS is now a real persistent page.

Settings are stored in:
  runtime/settings.json

Editable 3DS connection:
- 3DS IP Address
- RAM Bridge port (default 4952)
- InputRedirection port (default 4950)
- RAM bridge timeout
- optional automatic connection test on startup

Interface/startup:
- remember selected starter
- always-on-top
- enable/disable new ORAS sprite downloads/cache use

Shiny/support:
- shiny sound notification toggle
- shiny WAV path
- Test Shiny Sound button
- automatic support ZIP toggle
- configurable recent raw PK6 retention

A built-in synthesized Gen-6-style sparkle notification is included at:
  assets/gen6_shiny_notification.wav

It is an original notification chime, not extracted game audio.
The sound path is configurable, so a different local WAV can be selected.

When the backend ends with SHINY HOLD:
- normal RAM-authority shiny behavior is unchanged
- no further reset is sent
- the configured shiny sound is played asynchronously

Safety settings remain fixed and cannot be disabled.

Connection-setting changes apply to the next connection test or next hunt.

The three locked starter modules are unchanged.


QT v0p15 - LAST SEEN COLOR/ICON CRASH FIX
------------------------------------------
Fixed the live Last Seen traceback:

  NameError: name 'QColor' is not defined

dashboard_page.py used QColor and QIcon but did not import them.

Added:
  from PySide6.QtGui import QColor, QIcon, QBrush

Foreground colours now use explicit QBrush(QColor(...)) objects.

This bug prevented both:
- live Last Seen rows from finishing insertion
- persisted Last Seen rows from loading at dashboard startup

After this fix, any entries already stored in:
  runtime/last_seen_oras.json

should load automatically when the dashboard opens, and new authoritative
encounters should append at the top normally.

No starter controller/backend choreography changed.


QT v0p16 - APPDATA PERSISTENCE + RESET ALL STATS
------------------------------------------------
Persistent lifetime hunt data is now build-independent.

Windows profile:
  %APPDATA%\Pokebot-3DS\

Contains:
  settings.json
  stats\treecko.json
  stats\torchic.json
  stats\mudkip.json
  history\last_seen_oras.json
  history\recent_shinies.json
  migration_v1.json

Future bot builds use this same profile automatically.

FIRST LAUNCH MIGRATION
----------------------
If AppData is empty, v0p16 searches the current build and sibling
Pokebot-CFW-* folders for old runtime stats/settings/history.

For each starter, it imports the stats JSON with the highest lifetime
encounter count. It also carries across recent shiny/Last Seen history and
the newest saved settings/IP.

BUILD-LOCAL DATA
----------------
Diagnostic evidence remains local:
  runtime\logs\
  runtime\raw\
  support ZIPs

HUNTS TAB
---------
HUNTS is now a real page with:
- persistent AppData path
- Open Stats Folder
- RESET ALL STATS

Reset All Stats is blocked while a hunt is running and requires confirmation.

It clears:
- lifetime encounters
- shiny counts
- target phases
- recent shinies
- Last Seen history
- current UI session counters

It preserves:
- IP/settings
- logs
- raw PK6
- support ZIPs

No locked starter module changed.


QT v0p17 - RESET BAG TRANSPORT RETRY
------------------------------------
Hardware support diagnosis:

torchic_qt_support_20260819_021119.zip
- 57 valid Torchic encounters
- attempt 58 reached RESET_ROUTE_STATE kind=field
- final validate_bag() then hit TimeoutError

torchic_qt_support_20260819_123006.zip
- 8 valid Torchic encounters
- attempt 9 reached RESET_ROUTE_STATE kind=field
- final validate_bag() then hit TimeoutError

Fix:
- final bag validation gets at most 2 transport attempts
- 0.30 second delay between attempts
- ONLY TimeoutError is retried
- an invalid bag authority result is still an immediate HOLD
- a second timeout still becomes SAFETY HOLD
- no continuous polling added
- no starter choreography changed

The retry is logged as:
  RESET_ROUTE_BAG_TRANSPORT_RETRY


QT v0p18 - COMMUNICATION ERROR SECOND DISMISS
---------------------------------------------
Diagnosis from:
  torchic_qt_support_20260819_130103.zip

Attempt 16:
- reset reacquired PID 674
- title route passed normally
- Continue passed normally
- step 6 = communication_error
    pss=true, field=true
- bot sent the normal single A dismissal
- step 7 was STILL communication_error
    pss=true, field=false
- old MAX_COMM_DISMISSALS=1 caused immediate:
    RESET_COMM_REMAINED

This was not the v0p17 final-bag TimeoutError failure. The final bag gate
was never reached on this attempt.

Fix:
- MAX_COMM_DISMISSALS is now exactly 2
- the second A is sent ONLY if RAM still classifies the state as
  communication_error
- second dismissal is logged:
    RESET_COMM_SECOND_DISMISS
- if communication_error remains after the second dismissal, the bot still
  SAFETY HOLDs with RESET_COMM_REMAINED
- no blind extra A is sent
- no continuous polling added
- the v0p17 final bag TimeoutError retry remains intact

No starter module changed.


QT v0p19 - BOUNDED RAM READ TRANSPORT RETRY
-------------------------------------------
Diagnosis from:
  torchic_qt_support_20260819_131831.zip

Attempts 1-3:
- all reset-route gates passed
- all Torchic chooser/selection/confirm gates passed
- battle gate reached 0x00040001
- valid Torchic PK6 reads completed

Attempt 4:
- reset route passed
- Torchic chooser gate passed
- Torchic slot1 gate passed
- Torchic confirm gate passed
- battle gate reached 0x00040001
- final authoritative read:
    PARTY0 0x08CFB26C, length 232
  timed out in Bridge.request()
- result was STARTER_MODULE_EXCEPTION / SAFETY HOLD

This confirms the rare UDP timeout is not specific to the reset bag gate or
communication-error screen. It can occur on an otherwise valid RAM read.

Fix:
- CountingBridge.read now performs at most 2 transport attempts
- the second attempt retransmits ONLY the same requested address/length
- retry delay = 0.25 seconds
- ONLY TimeoutError is retried
- any non-timeout exception still fails immediately
- a second timeout still raises and becomes SAFETY HOLD
- successful reads are still counted as one logical RAM read
- every retry is logged:
    RAM_READ_TRANSPORT_RETRY
  with address, length, attempt and error

This is transport recovery, not continuous state polling.

Existing v0p17/v0p18 protections remain:
- bounded final bag recovery
- second RAM-gated communication-error dismissal

No locked starter module changed.


QT v0p20 - PHASE PROGRESS + IV/SV LEDGER + GAME_INFO RETRY
===========================================================

Added:
- Shiny Phase Progress bar using hunt-aware odds resolution.
- Current locked ORAS starters correctly remain 1/4096; Shiny Charm presence
  alone can never alter starter odds. The resolver is ready for future wild
  backends to supply a validated Charm state and Charm-applicability flag.
- Session Highest IV Sum / Lowest IV Sum (out of 186).
- Session Highest SV / Lowest SV retained across Stop -> Start in the same UI.
- Per-encounter IV/SV history is written to AppData as BOTH JSONL and CSV:
    %APPDATA%\Pokebot-3DS\history\encounters\<starter>.jsonl
    %APPDATA%\Pokebot-3DS\history\encounters\<starter>.csv
- Latest per-starter session extrema snapshot:
    %APPDATA%\Pokebot-3DS\history\session_stats\<starter>_latest.json
- Lifetime IV/SV extrema and the full record that produced each extreme are
  persisted in stats\<starter>.json.
- Per-stat session min/max IVs are persisted in the latest-session snapshot.

Support evidence fix:
- 349 valid Torchic encounters completed before attempt 350 held at the first
  pre-reset GAME_INFO query. The support traceback proved this was a single
  UDP TimeoutError in bridge.game_info(), before reset input was sent.
- GAME_INFO now gets the same strict one-retransmission-on-TimeoutError policy
  as bounded RAM reads. It is still one logical query, not state polling.
- Also fixed a latent variable-name bug in the already-added second
  communication-error dismissal diagnostic. Starter modules are unchanged.

Safety remains unchanged:
- Valid non-shiny -> next reset may be authorized.
- Shiny -> absolute HOLD.
- Invalid/wrong/checksum/TID-SID/read/state failure -> HOLD.
- No continuous RAM polling.


QT v0p21 - SELECTABLE code.ips RESET POLICY
============================================

The SETTINGS tab now contains GAME PATCH / RESET ROUTE:

  Use code.ips
    Yes — direct post-Continue route
    No  — RAM-gated communication-error handling

The controller is Nexus3DS/Luma-derived InputRedirection UDP 4950 in BOTH modes.
This setting does not install/remove code.ips from the SD card. It tells the
bot which game environment is active.

code.ips = YES
--------------
- Nexus3DS/Luma-derived InputRedirection UDP 4950 remains the input transport.
- Communication-error dismissal logic is disabled.
- Expected reset route is Title -> Continue -> Field/Birch bag.
- If RAM nevertheless classifies a communication-error state, the bot sends
  NO dismissal input and SAFETY HOLDs with:
      RESET_UNEXPECTED_COMM_ERROR_CODE_IPS
  This catches a Settings/environment mismatch rather than blindly pressing A.

code.ips = NO
-------------
- Nexus3DS/Luma-derived InputRedirection UDP 4950 remains the input transport.
- The proven legacy communication-error recovery is enabled/restored.
- Every dismissal is RAM-gated.
- A second A is permitted ONLY if RAM still says communication_error.
- At most two dismissals are allowed; if the state remains, SAFETY HOLD.

Persistence
-----------
The choice is stored in the existing AppData settings.json as:
    "use_code_ips": true/false

Migration/default behavior is use_code_ips=false so an old settings file never
assumes a patch is installed.

Support ZIP/session logs now record:
- controller transport
- use_code_ips
- reset_policy
- whether communication-error handling was enabled

All v0p20 bounded GAME_INFO/RAM retries, IV/SV persistence, phase progress and
safety rules are retained. The three locked starter modules are byte-for-byte
unchanged.


QT v0p22 - code.ips FIELD/PSS AUTHORITY FIX
-------------------------------------------
Hardware support evidence from v0p21 showed this legitimate post-Continue state
with code.ips enabled:

  DllField = present
  DllPssMessageWindow = present

v0p21 gave PSS unconditional precedence before the first communication-error
dismissal and therefore false-held at the Birch bag.

v0p22 preserves the safety policy and changes only the ambiguous code.ips ON
case:

- If PSS is present without Field: HOLD exactly as before.
- If PSS and Field are both present: perform one bounded Birch-bag RAM authority
  validation.
- Valid Birch-bag authority: accept Field and continue.
- Invalid/unreadable Birch-bag authority: HOLD.
- No communication-error dismissal input is ever sent when code.ips is ON.
- code.ips OFF legacy RAM-gated communication-error recovery is unchanged.
- Torchic, Treecko and Mudkip starter modules are byte-for-byte unchanged.

New diagnostic events:
  RESET_CODE_IPS_FIELD_PSS_BAG_PROBE
  RESET_CODE_IPS_FIELD_PSS_BAG_PROBE_ERROR


v0p23 native Windows frame fix
-------------------------------
- Preserves the v0p22 code.ips Field+PSS Birch-bag authority correction.
- Removes Qt.FramelessWindowHint from the main dashboard.
- Removes the custom in-tab minimise/maximise/close buttons.
- Restores the standard Windows title bar with native minimise, maximise/restore and close buttons.
- Restores normal OS window dragging and edge/corner resizing.
- Locked Torchic/Treecko/Mudkip choreography is unchanged.


PC REQUIREMENTS
---------------
Run RUN_REQUIREMENTS.bat once on a PC to install/update the Python packages listed in requirements.txt (currently PySide6>=6.7,<7). It does not modify boot.firm, code.ips, Luma, or the 3DS SD card.

COMPLETE USER GUIDE
-------------------
For first-time SD-card setup, Luma configuration, InputRedirection, Windows
requirements, dashboard configuration, hunt operation, HOLD behavior and the
normal daily start sequence, read:

  HOW_TO_USE.txt
