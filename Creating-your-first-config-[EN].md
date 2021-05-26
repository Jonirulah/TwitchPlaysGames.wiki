We just need to get to the Documents\TwitchPlays-Storage\Config folder, I obviously recommend to use any code editor (Visual Studio Code, Atom or whatever) for editing.

So we open our code editor and we can put the next
```yaml
name: CONFIG_NAME it can be whatever you want ex: Configuration for Cooking MAMA (NDS) KEKW
author: YOUR_NAME

commands:
  a:
    key-press-type: maintain (it can be "maintain" or "single-tap")
    keys-order: sametime (it can be "sametime" or "sequential")
    press-time: 0.1 (press-time is only needed in "maintain")
    keys-to-press:
      key: L

  izquierda:
    key-press-type: single-tap
    keys-order: sequential
    keys-to-press:
      key: A

  select:
    key-press-type: maintain
    press-time: 0.5
    keys-order: sequential
    keys-to-press:
      key: BACKSPACE

  start:
    key-press-type: single-tap
    keys-order: sametime
    keys-to-press: 
      key: ENTER
```
 - Those are all the special keys you can use on the emulator (DOWN,LEFT,RIGHT,UP).<br>
```yaml
VK_SHIFT - Shift key
VK_CONTROL - Ctrl key
VK_MENU - Alt key

For example if you want to use SHIFT+ENTER
You would do the next.

  command:
    key-press-type: maintain
    keys-order: sametime
    press-time: 0.5
    keys-to-press:
      key: VK_SHIFT
      key: ENTER

More special characters.

SCROLLLOCK, VK_SPACE, VK_LSHIFT, VK_PAUSE, VK_MODECHANGE,
BACK, VK_HOME, F23, F22, F21, F20, VK_HANGEUL, VK_KANJI,
VK_RIGHT, BS, HOME, VK_F4, VK_ACCEPT, VK_F18, VK_SNAPSHOT,
VK_PA1, VK_NONAME, VK_LCONTROL, ZOOM, VK_ATTN, VK_F10, VK_F22,
VK_F23, VK_F20, VK_F21, VK_SCROLL, TAB, VK_F11, VK_END,
LEFT, VK_UP, NUMLOCK, VK_APPS, PGUP, VK_F8, VK_CONTROL,
VK_LEFT, PRTSC, VK_NUMPAD4, CAPSLOCK, VK_CONVERT, VK_PROCESSKEY,
ENTER, VK_SEPARATOR, VK_RWIN, VK_LMENU, VK_NEXT, F1, F2,
F3, F4, F5, F6, F7, F8, F9, VK_ADD, VK_RCONTROL,
VK_RETURN, BREAK, VK_NUMPAD9, VK_NUMPAD8, RWIN, VK_KANA,
PGDN, VK_NUMPAD3, DEL, VK_NUMPAD1, VK_NUMPAD0, VK_NUMPAD7,
VK_NUMPAD6, VK_NUMPAD5, DELETE, VK_PRIOR, VK_SUBTRACT, HELP,
VK_PRINT, VK_BACK, CAP, VK_RBUTTON, VK_RSHIFT, VK_LWIN, DOWN,
VK_HELP, VK_NONCONVERT, BACKSPACE, VK_SELECT, VK_TAB, VK_HANJA,
VK_NUMPAD2, INSERT, VK_F9, VK_DECIMAL, VK_FINAL, VK_EXSEL,
RMENU, VK_F3, VK_F2, VK_F1, VK_F7, VK_F6, VK_F5, VK_CRSEL,
VK_SHIFT, VK_EREOF, VK_CANCEL, VK_DELETE, VK_HANGUL, VK_MBUTTON,
VK_NUMLOCK, VK_CLEAR, END, VK_MENU, SPACE, BKSP, VK_INSERT,
F18, F19, ESC, VK_MULTIPLY, F12, F13, F10, F11, F16,
F17, F14, F15, F24, RIGHT, VK_F24, VK_CAPITAL, VK_LBUTTON,
VK_OEM_CLEAR, VK_ESCAPE, UP, VK_DIVIDE, INS, VK_JUNJA,
VK_F19, VK_EXECUTE, VK_PLAY, VK_RMENU, VK_F13, VK_F12, LWIN,
VK_DOWN, VK_F17, VK_F16, VK_F15, VK_F14
```