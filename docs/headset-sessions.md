# Guided headset sessions

A way to test with a person in the headset while a test tool (or an AI agent) runs the session: the tool
greets them, gives short numbered steps in the game's HUD, asks questions in the game's message box, takes a
hands-up gesture as "done", and thanks them at the end. The person never has to take the headset off to read
instructions or type an answer, and many topics fit into one longer session.

It grew out of FNVVR's development, where headset time is the scarcest resource: one guided session checked a
panel's look, a readability question, a click flow and the session tools themselves in about two minutes.

## What you need

- The game channel: this plugin with `Enabled=1` (see the [README](../README.md)).
- FNVVR with its VR test channel (`d3d9.vrTestChannel = True`): the done signal and the Pip-Boy helpers use it.
  Notifications and questions alone need only the game channel.
- The Python tools in [`tools/`](../tools/) (`fnvtest`, no extra packages).
- SteamVR set for the real headset, not its null driver: other projects' headset-free tests may leave
  `forcedDriver = null` in `Steam/config/steamvr.vrsettings`, and the headset then stays dark.
  `python -I tools/fnvtest/steamvr.py` (or `fnvtest.steamvr.check()`, which `headset.start()` calls) warns;
  it never changes the settings.
- The bridge takes one client at a time: let one script own the session and send everything through it (or
  use [`tools/watch.py`](../tools/watch.py) and its command queue next to your own tool).

## The flow

1. **Agree on the start.** The person says when they start the headset and the game. Start your script then;
   it waits for a loaded save by itself (`state` reports `world=1`), so they need not report it.
2. **Greet and arm the signal.** `headset.start(session)` turns the done signal on and shows "Both hands up:
   done. Left hand up: repeat". The done signal (both hands held above the head for about a second, counted by
   FNVVR's VR channel) and the repeat signal (the left hand alone, the right one well below the head; the
   weapon hand stays free) are off until a tool turns them on, so they never fire while someone plays alone
   with the channels left on. `headset.look()` shows the current step again on a repeat; it needs an FNVVR
   whose `state` reports `repeat=`. A step that has to be set up again to be repeated (a friend going down once
   more) passes `on_repeat=` to `look()` / `ask_after_look()`; it is called on a repeat and on "Let me re-check".
3. **Give one short step at a time**, numbered ("1/3: look at your left wrist"). `notify` shows it as the game's
   HUD message with a sound for 8 seconds; repeat it every 30 seconds while the person has not reacted
   (`remind`, or a loop like `step()` in the example). Watch the game for the step's result where you can (a menu
   opened, a value changed) instead of asking.
4. **Ask in between** with buttons: `headset.ask(session, "Casing ok?", ["Yes", "No", "Not sure"])` shows the
   game's message box; the person clicks with the laser, the call returns the button's text. One question at a
   time.
5. **Use the signal for "done"** where the tool cannot see the result ("click STATS, then DATA. Hands up when
   done"). If a signal comes when no "done" was agreed, ask what it was for (a message box with your guesses as
   buttons) instead of guessing.
6. **Bundle topics.** Several checks, questions and feedback on the session itself in one run; number the steps
   so the person knows how far it is.
7. **Thank and switch off.** A last notification ("done, thank you!"), `signal off`, and the person quits the game.
8. **Keep the log.** Write each notification, question, answer and signal with a time stamp: it is the session's
   record, and the person can add what they noticed afterwards.

## Rules that proved useful

- **Short texts.** A HUD message is on screen only for its seconds; a long one is gone before it is read.
  Aim for a few words: "2/3: click STATS, then DATA".
- **Repeat, do not escalate.** No reaction after 30 seconds usually means the message was missed.
- **Questions cover the view.** A message box is a menu: depending on the game's settings and mods the world may
  pause, it lies over an open Pip-Boy, and FNVVR hides its panels (HUD, compass, name plates) while it is open.
  Ask between steps, not while the person is in the middle of one.
- **Look first, then ask.** Before each question about something to look at: a short message what to look at,
  then a viewing pause with the game running, which ends when the person raises both hands (at most about a
  minute), and only then the question. Every question gets a "Let me re-check" button that repeats the message,
  the pause and the question, so nobody has to answer without having looked. `headset.ask_after_look()` does
  this; questions coming one right after the other were too fast to judge (a session in November 2026).
- **Expect stray presses.** A question can pop up while the person still presses buttons for the game, and the
  press lands on the message box. `headset.ask()` throws away answers within two seconds of the box and asks
  again; `headset.look()` ignores a hands-up signal in the first three seconds of a step. At most three answers
  per `ask_after_look()` (the fourth button is the re-check); `check_buttons()` fails a script before anything
  is shown, and `headset.on_error()` tells the person in the headset when the script stopped.
- **Let the game tell you what happened** (`eval`, `state`, FNVVR's `pipboy`, the hovered interface element),
  and keep questions for what only the person can judge: looks, readability, feel.

## Example

[`examples/headset_session.py`](../examples/headset_session.py) is a complete session with three topics, shaped
after a real one. Its log:

```
15:40:27 notify: Hi! Raise both hands to signal me
15:40:33 notify: 1/4: look at your left wrist
15:40:44 step 1: done
15:40:48 ask: Casing and round corners ok? ['Yes', 'No', 'Not sure']
15:40:59 answer: Yes
15:40:59 ask: Close sign (top right) readable without the laser? ['Yes', 'No']
15:41:09 answer: Yes
15:41:09 notify: 3/4: click STATS, then DATA. Hands up when done
15:41:30 SIGNAL 1
15:41:30 ask: Did DATA open with one click? ['Yes', 'No']
15:41:34 answer: Yes
15:41:34 ask: Were my messages easy to read? ['Yes', 'Too short', 'Too long']
15:41:38 answer: Yes
15:41:38 notify: done
```

The core of it:

```python
import time
from fnvtest import Session, headset

with Session(game=True, vr=True) as s:
    headset.start(s, "Hi! Raise both hands to signal me")
    headset.remind(s, "1/3: look at your left wrist", done=lambda: headset.pipboy(s)["state"] == "open")
    headset.ask(s, "Does the Pip-Boy panel look right?", ["Yes", "No", "Not sure"])
    headset.notify(s, "2/3: click STATS, then DATA. Hands up when done")
    while not headset.signal_count(s):
        time.sleep(0.3)
    headset.ask(s, "Did DATA open with one click?", ["Yes", "No"])
    headset.notify(s, "3/3: done, thank you!")
    s.vr.ask("signal off")
```

## What the person sees

The greeting in the HUD (`headset.start`):

<img src="https://github.com/user-attachments/assets/7d126430-2cdf-4a99-b9de-ea69d8f7f584" width="400" alt="The greeting as the game's HUD message: Raise both hands to signal me">

A question in the game's message box (`ask`), answered with the laser:

<img src="https://github.com/user-attachments/assets/4ece22cf-94ed-4203-b3f5-1c2e2c4924f9" width="360" alt="A real question from a session: Casing and round corners ok? Yes, No, Not sure">

The Pip-Boy on its panel in FNVVR, which a session opened and checked:

<img src="https://github.com/user-attachments/assets/3b17b24f-f24a-4adf-b707-0bb7d4b965fe" width="400" alt="The Pip-Boy shown on FNVVR's menu panel with its casing and rounded corners">

(Emulator captures at full resolution, cropped so that little of the game shows; the images live in
[issue #1](https://github.com/joschi127/FNVVR-Test-Bridge/issues/1), not in the repository.)
