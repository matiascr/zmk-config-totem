# Totem keymap: Colemak-DH + Mac

File: [`config/totem.keymap`](../config/totem.keymap). Mainline ZMK only, no modules.
Checked: preprocesses and parses against current ZMK headers, 38 bindings on all 7 layers. Not yet built into firmware.

Legend: `ctl/A` = tap A, hold Ctrl. `⌘ ⌥ ⌃ ⇧` = Cmd, Opt, Ctrl, Shift. `✦` = Hyper (⌘⇧⌃⌥). `os-` = one-shot (tap, then the next key gets the mod).

## BASE (Colemak-DH)
```
         Q      W      F      P      B   |   J      L      U      Y      '
       ⌃/A    ⌥/R    ⌘/S    ⇧/T      G   |   M    ⇧/N    ⌘/E    ⌥/I    ⌃/O
FUN/-    Z      X      C      D      V   |   K      H      ,      .      /      ;
            ✦/Esc  SYM/Tab NAV/Spc       |   Bksp  NUM/Ent  ✦/Del
```

## NAV (hold Space) – Mac editing + shortcuts, vim arrows
Arrows sit where H J K L are on QWERTY.
```
       Esc    ⌘[back  MissCtl ⌘]fwd Spotlight | LineStart PgDn  PgUp  LineEnd  ⌥⌫(del word)
      os-⌃   os-⌥   os-⌘   os-⇧    os-✦      |    ←       ↓     ↑      →      Del
  ·   Undo    Cut    Copy   Paste   Redo     |  Word←   DocEnd DocTop Word→    ·    ·
                ·      ·     [held]          |  Bksp   Enter   Del
```

## NUM (hold Enter, right middle thumb) – numpad on the left
```
         *      7      8      9      +   |   ·      ·      ·      ·      ·
         /      4      5      6      -   |   ·      ⇧      ⌘      ⌥      ⌃
  ,      :      1      2      3      =   |   ·      ·      ·      ·      ·      ·
                .   (SYM→FUN)  0          |  Bksp  [held]    ·
```

## SYM (hold Tab, left middle thumb) – number-row order
Top row is the shifted number row. Parens moved one key left so `[ ]` and `{ }` stack under them. Home row has the unshifted symbol, its shifted pair right below.
```
         !      @      #      $      %   |   ^      &      (      )      *
         `      -      =      \      :   |   <      >      [      ]      ?
 ->      ~      _      +      |      "   |  =>      ·      {      }      ·      ·
```

## FUN (hold Tab + Enter together in any order, or the left outer pinky key; tap that key for -)
```
       BT0    BT1    BT2    BT3   BTclr  |   ·     F7     F8     F9    F12
      Prev   Vol-   Play   Vol+   Next   |   ·     F4     F5     F6    F11
held  Mute   Bri-   Bri+   ⌘⇧4   →GAME   |   ·     F1     F2     F3    F10   Boot
       Boot (left outer thumb)
```

## GAME (QWERTY, Windows bindings)
Turn on with the left hand only: hold the left outer pinky key, tap the key under F (Game). It stays on until you leave it: right outer thumb, or the left outer key while holding GFN.
Left side is QWERTY shifted one column right. W sits on the middle finger's home key, S below it and X above it, so the middle finger rests instead of reaching. A and D on ring and index. Pinky gets Tab/Shift/Ctrl. Modifiers are plain Ctrl, Alt and Win, no hold-taps, so no lag.
```
       Tab     Q      X      E      R    |   Y      U      I      O      P
        ⇧      A      W      D      F    |   H      J      K      L      '
 Esc   Ctrl    Z      S      C      V    |   N      M      ,      .      /     Ent
              Alt    GFN   Space         |  Bksp   Ent   →BASE
```
GFN (hold left-middle thumb): arrows on the W/A/S/D keys, T G B on the index-stretch column like on a normal keyboard, I and M below, Win on the right thumb.
```
         1      2      3      4      T   |  F1..F5
         ·      ←      ↑      →      G   |  F6..F10
→BASE   5      I      ↓      M      B   |  6 7 8 9 0  F11
                ·    [held]   ·          |  Win    ·     ·
```

## Why this design
- **Timeless home-row mods** (urob): mods only fire when the next key is on the other hand and you weren't mid-typing, which avoids most misfires that make HRMs annoying. Same order on both hands.
- **One-shot mods on NAV** (Callum/Seniply idea): hold Space with the left thumb, tap ⌘ then a key. A second, misfire-free way into any shortcut, and Undo/Cut/Copy/Paste sit right under the mods.
- **Thumbs**: Symbols and Numbers sit on the mirrored middle thumb keys (Tab left, Enter right); hold both for Function. Nav is on the left thumb for the right-hand arrows. Backspace is a plain key with no lag. Function is also on the left pinky so the gaming switch needs only the left hand.
- **Numpad on the left, 0 on the thumb**: digits in a 3×3 block, the most common number entry pattern on 34-38 key boards.
- **Symbols** keep the number-row order you already know (Getreuer's layer was the v1 starting point), with every bracket pair stacked on the same two fingers.
- **Hyper** on both outer thumbs (hold), so ✦+any letter works with either hand.

Sources: [urob/zmk-config](https://github.com/urob/zmk-config), [Seniply](https://stevep99.github.io/seniply), [Getreuer symbol layer](https://getreuer.info/posts/keyboards/symbol-layer/index.html), Miryoku, Callum oneshot mods.
