# ALS - Accessible Keyboard System

Two small one-switch input tools for people who can press only a single key: an on-screen keyboard that types by binary search, and a screen-wide pointer that clicks the same way.

## How it works

Both tools split a set of options in half and alternate the highlight between the halves once per second (a progress bar shows the timing). Pressing the switch key picks the highlighted half, which is then split again, until one option is left.

**`main.py` - on-screen keyboard**
- Keys are ordered by letter frequency (E, T, A, O, I, N, ...), with punctuation, BACK, SAY, ENTER, CLR, SPACE and arrow keys.
- The switch key is `.` (full stop). Keys can also be clicked with the mouse.
- SAY reads the typed text aloud with text-to-speech.
- Capitalises automatically at the start of the text, after ENTER and after `.`, `!` or `?` followed by SPACE. An `i` typed at the start of a word becomes `I`.

**`click_select.py` - one-switch mouse clicks**
- A transparent, always-on-top overlay covers the whole screen and halves the selected region, alternating between left/right and top/bottom splits.
- The switch key is the spacebar; Esc quits.
- When the region is small enough, a menu offers LEFT CLICK, RIGHT CLICK or CANCEL, and the click happens at the centre of the region.

## Run

Python 3 with Tkinter.

```bash
pip install pyttsx3              # for main.py
pip install pyautogui keyboard   # for click_select.py
python main.py
python click_select.py
```

`click_select.py` captures the spacebar and Esc globally while it runs.
