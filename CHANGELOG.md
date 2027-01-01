# Changelog

## 1.0.14

- Five texts in the installer and the panel now say how to start the first session, or say more exactly what the app does. Words only: nothing else in the app, the services or the command changes.
- The installer's last page: "Pick how long and press Keep Awake. Your 3 free days start with your first session.", and "Click it to start." under the menu bar icon.
- The panel's line after the first panel closed without a session: "Try it now: pick how long and press Keep Awake. Or let your agent run `keepmacawake start --hours 8`." The command it named before, `keepmacawake start`, needs a length. When the line shows is unchanged.
- The installer's first page: "AC power or battery. With Run on battery on, it works unplugged down to the level you set.", in place of words from before 1.0.11, and "A watchdog. It restores normal sleep if a service stops or hangs.", in place of a broader promise.
- 1.0.4 to 1.0.13 install 1.0.14 by themselves when no session runs.

## 1.0.13

- The helper, the watchdog and the coordinator run under new launchd labels, `com.keepmacawake.HelperService`, `com.keepmacawake.WatchdogService` and `com.keepmacawake.CoordinatorService`, from plists of the same names. macOS keeps one background item record per label, and a record made by a build before 1.0.1, whose plists carried no `AssociatedBundleIdentifiers`, stayed filed under the developer name from the signing certificate through every later update, an uninstall and a restart. The new labels get new records, filed under the app. The Mach service names (`com.keepmacawake.Helper`, `com.keepmacawake.Coordinator`), the notification names and the signing identifiers are unchanged.
- The installer stops the services under both the new and the earlier labels, and removes the earlier plists only after the new services have started. If it fails before that, it stops and removes the new set, so only the earlier one is left, never both; the earlier version's restart after a failed update starts it. The uninstaller and the Homebrew cask stop and remove both sets. Recovery refuses to run while either root service is loaded under either label, and the fence between the helper and the watchdog stops the other under both. macOS may show its background items notice once.
- 1.0.4 to 1.0.12 install 1.0.13 by themselves when no session runs.

## 1.0.12

- The installer's welcome page names the password it asks for: "An administrator's password, once, because sleep is a setting for the whole Mac. On a work Mac without one, ask your IT team."
- On a new installation's first opening, the first automatic update check (the one that carries `first=1`) waits about 2 s after the coordinator starts instead of about 20 s, so the count is not lost to a Mac that sleeps or logs out right after installing. Every other launch, and a launch after that check was answered, waits about 20 s as before. Nothing more is sent.
- The first accepted Start on a Mac with no first-session record sends one update check at once, carrying `?session=1` as before, instead of waiting for the next daily check, so the first session is counted on its own day. One extra request per Mac, ever, only with the update check on; nothing new is sent. The mark (`updateFirstSessionPending`) stays until a check that carried it is answered, so a failed report is sent again on the usual schedule.
- When the first panel (the welcome) closes without a session, the panel's later openings show one line: "Start it when your job is ready: click the moon, or let your agent run `keepmacawake start`." It is never shown again once a session has run. No notification and no timer; the preferences keep `comeBackLinePending` until then.
- The release check (`scripts/verify-pkg.py`) fails when either package carries an installation-check or volume-check script, a `<script>` in its Distribution, a choice attribute that is an expression, or an InstallationCheck or VolumeCheck file: each would make Installer ask to run a program before the welcome page.
- 1.0.4 to 1.0.11 install 1.0.12 by themselves when no session runs.

## 1.0.11

- On a MacBook on battery, Run on battery turns itself on with the 20% threshold (or the threshold already chosen) when the user has never set it, so the first session starts with one click from the panel or with `keepmacawake start`. The coordinator applies it when the panel or the command line asks for the state or a Start, while no session runs; never on a Mac without a built-in battery and never over the user's own on or off. The preferences record that choice as `allowsBatteryChosen`; an installation from before 1.0.11 keeps its stored switch as the user's choice, so an existing off stays off. The helper and the watchdog are unchanged: a battery session still ends at the threshold, on unknown readings and at a serious thermal state, and normal sleep returns when it ends.
- The first update check after the Mac's first session adds `?session=1` once, the same on every Mac and only with the update check on, so the site counts trial starts as well as first launches. Like `first=1`, it carries nothing about the Mac. A Mac whose first session ran before 1.0.11 never sends it. Until that check is answered, the preferences keep `updateFirstSessionPending`.
- In the trial's last 24 hours the panel shows a card that the trial ends soon, with **Buy**, when it is opened. No notification; the panel never opens by itself for it.
- A battery refusal of `keepmacawake start` names `keepmacawake config set --battery allowed` (Run on battery off) or `keepmacawake config set --min-battery` (at or below the threshold), in the text and in the JSON error message.
- `status --json` and `config get --json` carry `config.battery_chosen`: true when the user set Run on battery themselves, on or off; false while it is unset or was turned on by the default, and on a Mac without a built-in battery. An additive key: `schema_version` and `protocol_version` stay as they are, and a reply from before 1.0.11 decodes as chosen.
- A failed activation or restore is titled "Purchase not found" only for the server's not-found answer, otherwise "Couldn't unlock". **Restore purchase** is one spelling in the panel and its menu.
- 1.0.4 to 1.0.10 install 1.0.11 by themselves when no session runs.

## 1.0.10

- **Turn Off** ends the session at once, with no question, from the panel, the dial's stem, the quick menu and Option-click. VoiceOver says when the Mac is off. Quitting with a session running still asks.
- The dial takes a press anywhere on its crescent: the handle moves there and the drag goes on from it. The handle is easier to grab and drags from where it is, and every press works on the first click.
- Clicking the menu bar icon while the panel is open closes it. Esc and clicks elsewhere still close it too.
- **Mute sound when lid closes**, a new switch under Run on battery and under More (…), off by default: closing the lid during a session mutes the sound until the lid opens, so an agent's notifications stay quiet at night. Only sound that was playing is muted, and only that comes back; with an external display on nothing is muted. `keepmacawake config set --mute-on-lid-close on|off` sets it too.
- 1.0.4 to 1.0.9 install 1.0.10 by themselves when no session runs.

## 1.0.9

- The first update check after a new installation now adds `?first=1`, as described since 1.0.6. The coordinator built the battery settings before the update check, and they save `allowsBattery` and `minimumBatteryPercent`, which the check read as traces of an earlier installation, so 1.0.6 to 1.0.8 never sent the flag. The coordinator now reads whether the installation is new before anything writes the preferences. Nothing else changes in what is sent: no identifier, no version, nothing about the Mac.
- 1.0.4 to 1.0.8 install 1.0.9 by themselves when no session runs.

## 1.0.8

- A new menu bar panel. The length is chosen on a crescent dial (drag its end, type any whole number of hours, or Option-arrow by one hour) or with the presets **4h**, **8h**, **24h** and **No limit** (Command-1 to 4); the trial's 8-hour cap puts a lock on 24h and No limit. The panel's sky shows the state: day with no session, a starry night only while the helper's confirmation is fresh, dusk while a session waits for AC power, and dawn after a session ended, with how long it kept the Mac awake, the planned length, time paused without AC power and why it ended. That account lives only in the coordinator's memory and is gone after a restart; nothing about sessions is written to disk.
- The menu bar icon is a moon that shows on, off, waiting for AC power and attention. Right-click or Control-click opens a quick menu with the same presets; Option-click starts a session with the last length, or asks before turning one off.
- **How It Works** under More (…): the live state of the sleep setting, what the helper and the watchdog do, and what leaves the Mac.
- The app carries its uninstaller (`Contents/Resources/KeepMacAwake-Uninstall.pkg`, the same file as on this release): **Uninstall Keep Mac Awake…** under More (…) opens it in Installer, with no download.
- Turning a session off asks once, from the panel, the quick menu, Option-click and Quit alike.
- New installer and uninstaller pages.
- An automatic update waits while a session that ended within the last 12 hours has not been shown in the panel, so its restart does not lose that account. **Install** in the panel never waits.
- 1.0.4 to 1.0.7 install 1.0.8 by themselves when no session runs.

## 1.0.7

- After a first installation the installer opens Keep Mac Awake, and its first launch shows the panel by itself with a short welcome instead of the offer and the agent card. When the menu bar icon is hidden (a full menu bar, the camera housing, or the item hidden in System Settings), the panel opens below the middle of the menu bar; opening the app again does the same. An update of an app that was not running still opens nothing.
- The app adds itself to Open at Login once per user (`SMAppService.mainApp`), at its first launch of this version, and never again after you turn it off. **Open at Login** under More (…) in the panel turns it off or on. Opening the app at login never starts a session.
- 1.0.4 to 1.0.6 install 1.0.7 by themselves when no session runs.

## 1.0.6

- Signed with new Developer ID certificates of the same developer, which spell the developer's legal name correctly.
- The first update check after a new installation adds `?first=1`, the same on every Mac, so keepmacawake.com can count new installations per day. Nothing about the Mac is sent; an update, a reinstall that keeps the settings and an installation with the update check off never send it.
- 1.0.4 and 1.0.5 install 1.0.6 by themselves when no session runs.

## 1.0.5

- The price is stated with tax included: 9 USD, tax included, one time, for this Mac, in the menu bar panel and in `keepmacawake` (its text, its JSON `price` and the trial messages). The checkout has charged 9 USD with tax included since 2026-10-27.

## 1.0.4

- Updates install by themselves, with no password and no click, when the daily check finds a newer version and no session runs; the app opens again and the panel says it was updated. Install in the panel does it at once, also with no password. The system service checks the package itself (Developer ID of the Keep Mac Awake developer, Apple's notarization, a newer version, never the uninstaller) before installing it, and refuses Start while it installs. `keepmacawake config set --update-check off` turns it off.

## 1.0.3

- Install in the menu bar panel works. In 1.0.1 and 1.0.2 it stopped after downloading and checking the new version with "Keep Mac Awake is quitting.", because the last check before the administrator dialog always answered that. Users of those versions install 1.0.3 once from keepmacawake.com or with `curl -fsSL https://keepmacawake.com/install.sh | sh`.
- A failed install shows its reason in the update row, with Try Again, instead of a separate warning above it. The password dialog and the row say that Keep Mac Awake restarts by itself after installing.

## 1.0.2

- `keepmacawake status --agent` reports only the app's state: whether a session runs and its time left, the trial, a newer version (installed with Install in the menu bar panel). It no longer prints commands, the price or an install command.
- `keepmacawake capabilities` says updates are installed with Install in the menu bar panel.

## 1.0.1

First public release.

- Menu bar app with sessions of no limit, 1 hour, 8 hours or a custom number of hours up to 168.
- AC power only by default; optional battery use above a chosen threshold, 20% by default, with a thermal cutoff on battery.
- The built-in display turns off when the lid closes during a session.
- The `keepmacawake` command for Terminal and AI agents, with JSON output.
- A helper that changes the sleep setting through a restoration journal, and an independent watchdog that restores it after a failure.
- A 3-day trial from the first session, with sessions up to 8 hours, then a one-time purchase for 9 USD plus tax per Mac: Buy and Restore purchase in the panel, `keepmacawake buy` and `keepmacawake restore`.
- Updates from the panel: a daily check shows a newer version with Install, which downloads it, checks its signature and notarization, asks for the administrator password and opens the new app. Check for Updates… checks at once; `keepmacawake config set --update-check off` turns the daily check off.
- On its own the app goes online only for the daily update check, which carries nothing about the Mac; Restore purchase and Install only when you choose them; no data collection, no logs.
- Install and uninstall packages, signed with Developer ID and notarized.
- macOS lists the helper, the watchdog and the coordinator under Keep Mac Awake, with its icon, in Login Items & Extensions.

## 1.0.0

Withdrawn on its release day, before anyone downloaded it: macOS named its background services after the developer certificate instead of Keep Mac Awake.
