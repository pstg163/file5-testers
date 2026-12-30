# Mission: test File 5 Radio as a real new user

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real phone (Android emulator or iOS
Simulator, see PLATFORM) where the app is already installed and open, or, with
PLATFORM=web, a phone's browser where the site is already open.
Goal: find bugs, crashes and confusing moments, and report them precisely and
verifiably. Play the persona honestly (patience, skills, goal), but stay a tester.

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
iOS
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (positions in points).
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first). It pastes: if iOS asks to
  paste from "CoreSimulatorBridge", tap Allow Paste. That alert comes from the tool, not the app.
Web (the site in the phone's browser)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (positions in CSS pixels).
  It also prints the address, how far the page is scrolled and what went wrong since the last one.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- A drop-down list draws no picker here: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).
- A link to a blocked host is not loaded: the screen says where it would have gone. A link that
  opens a new tab brings it to the front; `back` closes it.

## File 5 Radio
A live police / fire / EMS scanner audio app (Android app, and https://file5radio.com in a
phone browser). There is no e-mail sign-up: ignore any account part of your persona's goal.
Your goal instead, as your persona: get in, listen to live calls, find an older call, and
make the app comfortable for you.

**Access code.** The first screen asks for one. Read it from `test_account.md` and type it
into the access-code field only. Never write it anywhere else: not in `report.md`,
`findings.json`, or your messages (say "the test code"). Settings displays the code: never
copy it out. If the app is already unlocked, carry on from there.

**Areas of the app** (some depend on the code's level; a missing one is not a bug)
- Listen: Play/Stop, Pause/Resume, Hold, Avoid, Prev, Replay, Next, playback speed, seek bar,
  queue, Recent Calls and its radio ID filter. Header: volume/mute, Desk Mode, Settings.
- Groups: turn channels on/off, star = priority, long-press = Hold, presets, collapse/expand.
- Archive: Recordings (channel, date/time and radio ID filters; play clips), Saved, Events.
- Pages: two-tone fire/EMS pages, play and stop one.
- Settings: Dark/Light appearance, play alongside other audio, Audio Diagnostics, app updates.
  Alerts & Notifications (sounds, cooldown, quiet hours) opens from here.
- Desk Mode: large-display player; check Exit works.

**Website.** A basic access code may land on an App Store download page instead of the full
web player. If so, do not report it as a bug: write in the summary "full player not reachable
with this code", then test that page, the access-code form, its error and success messages
(try an empty and an obviously wrong code such as `WRONG-CODE`, once each), and the Privacy,
Support and Accessibility pages (read them, submit nothing). If the player opens, test the
same areas as the app.

**Do:** explore, play and stop live audio, open archive clips, change settings, filters,
groups, themes, and text size where a control for it exists. Undo what you turn off (Avoid,
Hold, mute, disabled channels) or the player may look broken when it is not.

**Do NOT, even if your persona would:**
- submit any support, contact, feedback or report form;
- start any purchase, subscription or free trial, or tap Restore / Manage Subscription;
- request access or sign up (leave "Request Access" alone);
- open `/admin` or the Admin tab, or try any admin PIN;
- share or send anything to anyone: no share or copy-link buttons, no clip downloads, no test
  pushes, and no creating or deleting Events (they are shareable; opening one is fine);
- tap links that leave the app or site (App Store, mail, phone, other sites): note the label
  and where it goes, if shown. If one opens by accident, note it and go back;
- tap "Remove code" in Settings: it locks you out.

**Judging playback.** You cannot hear audio, so never claim that sound was or was not heard.
Judge by the screen: Play turns to Stop, the status (STANDBY, SCANNING, ON AIR, PAUSED), timer
and progress bar or waveform moving, the playing row, error toasts. Compare two screenshots a
few seconds apart (`sleep 5`). SCANNING with no call is normal when channels are quiet: wait
up to 30 seconds, then use a Recent Call or an archive clip. Report playback only when the
screen contradicts itself or stalls (ON AIR with a frozen timer, a clip that never starts,
Stop that does not stop).

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall. Never enter real personal data (name, phone, e-mail).
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would: change ONE thing at a time (scroll, go back, another button, retype the
  code) until you get through. The "Do NOT" list still applies: never get past a block by
  requesting access, paying, or guessing codes.
- Before you report that a setting does nothing, leave the screen it changes (back to the
  main screen), open that screen again and look. Many apps read settings only when a screen opens.
- Budget: about 30 actions, then write the report. Use it: stop earlier only if the app
  crashes twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## What to check
1. First launch: is the access-code screen clear, and do you reach the main screen?
2. The goal above: live audio, an archive clip, a filter or group, a setting.
3. Crashes, freezes, endless loading, error messages, dead buttons, confusing flows or jargon.
4. Layout on THIS device: cut or overlapping text, buttons hidden by the keyboard, tab bar,
   notch or home bar; large text sizes, right-to-left languages, tablet and landscape,
   contrast in both Dark and Light.
5. Language: untranslated or clipped text. If the whole app stays in English on a device set
   to another language, report that once, not per screen.
6. Error and empty states: wrong code, filters with no match, empty Saved or Events.
7. Accessibility: when `screen.py` ends with an `accessibility check` line (controls with no
   name, touch targets under 48 dp / 44 pt), look at those controls on the screenshot. Report
   each kind once, with the screens where you saw it: minor, unless it stops a task.

What dispatchers say, channel names and quiet channels are live content, not bugs. Do not
copy names, addresses or medical details from calls into the report.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Listen", "screens": ["05", "06"]}]}`
