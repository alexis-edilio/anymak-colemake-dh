# anymak:Colemak-DH README

This document explains every intentional difference between [kanata.kbd](kanata.kbd#L1) and the anymak-based Colemak-DH variants in this workspace.

- The ISO variant is [kanata-colemak-dh-iso.kbd](kanata-colemak-dh-iso.kbd#L1).
- The ANSI companion is [kanata-colemak-dh-ansi.kbd](kanata-colemak-dh-ansi.kbd#L1).
- The older [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L1) file is kept as a content-identical ISO alias.
- The Corne v4.1 variant is [kanata-colemak-dh-corne.kbd](kanata-colemak-dh-corne.kbd#L1).

The short version is simple:

- The original anymak feature set was kept wherever possible.
- The alpha layer was changed to Colemak-DH.
- Only alpha-dependent behavior was changed.
- Symbol, navigation, timing, one-shot, shortcut, and override logic were left alone.

Because the anymak file has a lot of position-based behavior, these Colemak-DH variants are not pure stock Colemak-DH clones. They are better described as "anymak with a Colemak-DH alpha layer".

## Scope of this comparison

This README primarily compares the current ISO file against the base anymak file:

- Base file: [kanata.kbd](kanata.kbd#L141)
- ISO variant: [kanata-colemak-dh-iso.kbd](kanata-colemak-dh-iso.kbd#L141)
- ANSI companion: [kanata-colemak-dh-ansi.kbd](kanata-colemak-dh-ansi.kbd#L1)
- ISO alias kept for compatibility: [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L141)

Unless a section says otherwise, the detailed tables below refer to the ISO file. The ANSI companion keeps the same anymak logic and alpha taps, but removes `IntlBackslash` from `defsrc` and moves the `z/shift` dual-role onto physical left Shift. In both variants, `@zsft` taps `z` and holds the shifted layer behavior. Most line-specific links below still target [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L1), because that compatibility alias is content-identical to [kanata-colemak-dh-iso.kbd](kanata-colemak-dh-iso.kbd#L1).

All position names below refer to the physical keys from `defsrc` in both files, not to the characters they produce. So "physical W key" means the key declared as `w` in `defsrc`, regardless of what letter that key outputs in a given layer.

## What changed, at a glance

These parts changed:

- The file banner comments were retitled for the Colemak-DH variants.
- The default base layer was renamed from `ende` to `colemak_dh`.
- The base alpha taps were remapped from the anymak:END alpha arrangement to a Colemak-DH-oriented arrangement.
- The `shifted` layer was updated to mirror those new alpha taps.
- The Enter chord was changed from `d c l` to `l u y`, while keeping the same physical three-finger position on the keyboard.
- Alpha-dependent dual-role aliases were renamed and retargeted so their tap outputs match the new alpha layer.
- The ISO variant puts the `z/shift` dual-role on `IntlBackslash`; the ANSI companion puts the same dual-role on physical left Shift.
- The original inactive physical B position stays inactive in both variants.

These parts did not change in the ISO variant:

- `defcfg` and `defvirtualkeys`
- `defsrc`
- `symlayer`
- `navigation`
- `defvar`
- `spacefn`, `alttab`, `paste`, `newtab`, `capsword`, `end_sft`, `oss`, `sym`, `quote`, `relmod`
- Character aliases for umlauts, dead-key helpers, AltGr symbols, and punctuation helpers
- `defoverrides`

Relevant unchanged blocks are still in the same places in both files:

- Symbol layer: [kanata.kbd](kanata.kbd#L166) and [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L166)
- Navigation layer: [kanata.kbd](kanata.kbd#L176) and [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L176)
- Timing variables: [kanata.kbd](kanata.kbd#L189) and [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L189)
- Character aliases: [kanata.kbd](kanata.kbd#L383) and [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L385)
- Overrides: [kanata.kbd](kanata.kbd#L443) and [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L445)

## Important idea: this is Colemak-DH inside the anymak shell

The variant keeps several anymak-specific structural decisions instead of switching to a textbook Colemak-DH file:

- The physical Caps key is still `@sym`, not a normal alpha key.
- The physical apostrophe key is still `@sym`, not a normal apostrophe key.
- The physical slash key is still `@isft`, not a literal slash key.
- The navigation, symbol, and one-shot behavior is still the original anymak behavior.

That means the alpha layer was adapted as far as possible without dismantling the anymak architecture around it.

## Complete change list

## 1. Banner and identity comments

Comment-only changes:

- The opening banner changed from `anymak:END` to `anymak:Colemak-DH`.
- A short derivation note was added to say the file comes from the anymak:END config.

Behavior did not change here.

One thing to be aware of: most of the long introductory comment block was intentionally left inherited from the original file. So the README is more accurate than the banner comments when you want the exact difference between the two configs.

## 2. Base layer changed from END alpha to Colemak-DH alpha

Original base layer:

- [kanata.kbd](kanata.kbd#L141)

Variant base layer:

- [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L141)

This is the core behavioral change. The physical key map is still the same because `defsrc` is unchanged, but the tap outputs on the alpha area were remapped.

### 2.1 Top alpha row

Physical keys covered here:

- `q w e r t y u i o p [ ] \`

| Physical key | Base anymak output | Colemak-DH variant output | Notes |
| --- | --- | --- | --- |
| `q` | `q` | `q` | Unchanged |
| `w` | `@k_del` = tap `k`, hold `Delete` | `@w_del` = tap `w`, hold `Delete` | Tap changed, hold stayed the same |
| `e` | `@o_ret` = tap `o`, hold `Enter` | `@f_ret` = tap `f`, hold `Enter` | Tap changed, hold stayed the same |
| `r` | `u` | `p` | Alpha remap |
| `t` | `y` | `b` | Alpha remap |
| `y` | `v` | `j` | Alpha remap |
| `u` | chord key for `d` | chord key for `l` | Same physical chord position, new tap letter |
| `i` | chord key for `c` | chord key for `u` | Same physical chord position, new tap letter |
| `o` | chord key for `l` | chord key for `y` | Same physical chord position, new tap letter |
| `p` | `f` | `;` | Alpha/punctuation remap |
| `[` | `j` | `[` | Bracket moved back to its physical bracket key |
| `]` | `XX` | `XX` | Unchanged |
| `\` | `del` | `del` | Unchanged |

Row summary:

- Base anymak taps on this row: `q k o u y   v d c l f j`
- Colemak-DH variant taps on this row: `q w f p b   j l u y ; [`

### 2.2 Home row

Physical keys covered here:

- `caps a s d f g h j k l ; ' ret`

| Physical key | Base anymak output | Colemak-DH variant output | Notes |
| --- | --- | --- | --- |
| `caps` | `@sym` | `@sym` | Unchanged |
| `a` | `h` | `a` | Alpha remap |
| `s` | `a` | `r` | Alpha remap |
| `d` | `e` | `s` | Alpha remap |
| `f` | `i` | `t` | Alpha remap |
| `g` | `,` | `g` | Comma leaves the home row here |
| `h` | `g` | `m` | Alpha remap |
| `j` | `t` | `n` | Alpha remap |
| `k` | `r` | `e` | Alpha remap |
| `l` | `n` | `i` | Alpha remap |
| `;` | `s` | `o` | Alpha remap |
| `'` | `@sym` | `@sym` | Unchanged |
| `ret` | `ret` | `ret` | Unchanged |

Row summary:

- Base anymak taps on this row: `h a e i , g   t r n s`
- Colemak-DH variant taps on this row: `a r s t g m   n e i o`

### 2.3 Bottom alpha row and bottom-row mods

Physical keys covered here:

- `lsft IntlBackslash z x c v b n m , . / rsft`

This row is where the most anymak-specific behavior still shows through. These are not plain letters; several keys are dual-role mod keys or smart-shift keys.

| Physical key | Base anymak output | ISO Colemak-DH output | Notes |
| --- | --- | --- | --- |
| `lsft` | `@isft` | `@isft` | Left Shift stays smart shift in the ISO file |
| `IntlBackslash` | `@isft` | `@zsft` = tap `z`, hold smart shift | The ISO extra key now carries the `z/shift` role |
| `z` | `@zwin` = tap `z`, hold `lmet` | `@xwin` = tap `x`, hold `lmet` | Hold stayed the same, tap changed |
| `x` | `@aalt` = tap apostrophe, hold `lalt` | `@calt` = tap `c`, hold `lalt` | Hold stayed the same, tap changed |
| `c` | `@.ctrl` = tap `.` , hold `lctl` | `@dctrl` = tap `d`, hold `lctl` | Hold stayed the same, tap changed |
| `v` | `x` | `v` | Alpha remap |
| `b` | `XX` | `XX` | The inactive B position is preserved |
| `n` | `b` | `k` | Alpha remap |
| `m` | `@pctrl` = tap `p`, hold `rctl` | `@hctrl` = tap `h`, hold `rctl` | Hold stayed the same, tap changed |
| `,` | `@malt` = tap `m`, hold `lalt` | `@commaalt` = tap `,`, hold `lalt` | Hold stayed the same, tap changed |
| `.` | `@wwin` = tap `w`, hold `rmet` | `@dotwin` = tap `.` , hold `rmet` | Hold stayed the same, tap changed |
| `/` | `@isft` | `@isft` | Unchanged |
| `rsft` | `XX` | `XX` | Unchanged |

Row summary by tap output:

- Base anymak: `z ' . x _ b p m w` plus `@isft`
- ISO Colemak-DH variant: `z x c d v _ k h , .` plus smart shift on `lsft` and `/`

ANSI companion difference:

- [kanata-colemak-dh-ansi.kbd](kanata-colemak-dh-ansi.kbd#L1) removes `IntlBackslash` from `defsrc`.
- In the ANSI file, the same `@zsft` dual-role sits on physical `lsft` instead of `IntlBackslash`.
- The physical B position is inactive in both variants.

## 3. The shifted layer was updated to mirror the new alpha taps

Original shifted layer:

- [kanata.kbd](kanata.kbd#L157)

Variant shifted layer:

- [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L157)

The `shifted` layer still serves the same purpose as in the base file:

- It provides the one-shot-shift companion layer.
- It still handles the non-dead `^` and `~` behavior.
- It still works together with the unchanged `defoverrides` block.

What changed is only the alpha tap content inside that layer so it mirrors the new base alpha arrangement:

- Top row changed from `q k o u y   v d c l f j` to `q w f p b   j l u y ; [`
- Home row changed from `h a e i , g   t r n s` to `a r s t g m   n e i o`
- Bottom row changed from `z ' . x _ b p m w` to `z x c d v _ k h , .`

In the ISO file, that `z` tap lives on `IntlBackslash`.
In the ANSI companion, the same `z` tap lives on physical left Shift.

Nothing else in the shifted layer changed.

## 4. The Enter chord changed letters but not fingers

Original chord block:

- [kanata.kbd](kanata.kbd#L304)

Variant chord block:

- [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L304)

Original behavior:

- The three-key Enter chord used the letters `d c l`.

Variant behavior:

- The three-key Enter chord uses the letters `l u y`.

What stayed the same:

- It is still the same physical three-finger chord.
- It still triggers `ret`.
- It still uses the same timeout variable, `$combo-timeout`.

The real `defchords` block and the timing guide now both use `L+U+Y`, so the prose and implementation match.

## 5. Dual-role aliases were renamed and retargeted only where the tap letter changed

Original alias block:

- [kanata.kbd](kanata.kbd#L322)

Variant alias block:

- [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L322)

Only aliases tied directly to moved alpha taps were changed.

### 5.1 One-handed Enter/Delete helpers

| Base alias | Variant alias | Physical position in base layer | What changed |
| --- | --- | --- | --- |
| `o_ret` | `f_ret` | Physical `e` key | Tap changed from `o` to `f`; hold stayed `Enter` |
| `k_del` | `w_del` | Physical `w` key | Tap changed from `k` to `w`; hold stayed `Delete` |

Variant definitions:

- [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L327)
- [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L328)

### 5.2 Bottom-row mod aliases

In addition to the renamed aliases below, both variants add `zsft`: in the ISO file it lives on `IntlBackslash`, and in the ANSI file it lives on physical `lsft`. It taps `z` and holds the same smart-shift behavior used elsewhere in anymak.

| Base alias | Variant alias | Physical position in base layer | What changed |
| --- | --- | --- | --- |
| `zwin` | `xwin` | Physical `z` key | Tap `z` -> `x`, hold stayed `lmet` |
| `aalt` | `calt` | Physical `x` key | Tap apostrophe -> `c`, hold stayed `lalt` |
| `.ctrl` | `dctrl` | Physical `c` key | Tap `.` -> `d`, hold stayed `lctl` |
| `pctrl` | `hctrl` | Physical `m` key | Tap `p` -> `h`, hold stayed `rctl` |
| `malt` | `commaalt` | Physical `,` key | Tap `m` -> `,`, hold stayed `lalt` |
| `wwin` | `dotwin` | Physical `.` key | Tap `w` -> `.`, hold stayed `rmet` |

Variant definitions:

- [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L369) for `zsft` in the ISO file
- [kanata-colemak-dh-ansi.kbd](kanata-colemak-dh-ansi.kbd#L276) for `zsft` in the ANSI file

- [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L369)
- [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L370)
- [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L371)
- [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L372)
- [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L373)
- [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L374)

What did not change in this alias section:

- `spacefn`
- `alttab`
- `paste`
- `newtab`
- `capsword`
- `end_sft`
- `oss`
- `sym`
- `quote`
- `isft`
- `relmod`

## 6. Layers and helpers that stayed exactly the same

This matters because the variant is easy to misunderstand as a full rewrite. It is not.

The following behavior is unchanged from the base anymak file:

- The physical key interception model in `defsrc`
- The symbol layer layout and all its symbol, umlaut, and diacritic behavior
- The navigation layer layout and all navigation shortcuts
- SpaceFn behavior, including leaked-Alt cleanup
- One-shot shift behavior
- Smart shift (`@isft`)
- Timing variables and the timing model
- Character helper aliases and dead-key handling
- Shift overrides in `defoverrides`

In practical terms, this means:

- If you already know the anymak symbol layer, you still know it here.
- If you already know the anymak navigation layer, you still know it here.
- If you rely on anymak timing, hold behavior, or one-shot behavior, it should feel the same.

## 7. Behavior changes you will feel while typing

These are the user-visible consequences of the diff.

### 7.1 What now follows Colemak-DH

- The main alpha taps are now Colemak-DH-oriented.
- The shifted alpha taps mirror that same remap.
- The one-handed Enter/Delete helpers follow the new letters.
- The bottom-row mod taps follow the new letters on those physical keys.
- The three-finger Enter chord now uses the letters `l u y`.

### 7.2 What still behaves like anymak

- The symbol layer entry points are still on the physical Caps and apostrophe keys.
- The slash physical key is still smart shift, not slash.
- The navigation layer is still exactly where anymak expects it.
- The symbol layer is still where anymak expects it.
- The modifier holds on the bottom row mostly stay on the same physical keys; the new exception is the `z/shift` dual-role, which sits on `IntlBackslash` for ISO and left Shift for ANSI.

### 7.3 The biggest non-obvious difference from base anymak

The original anymak file deliberately left the physical B position inactive. Both Colemak-DH variants now preserve that decision again.

The non-obvious difference is instead where `z` lives: on the ISO extra key in [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L145), and on left Shift in [kanata-colemak-dh-ansi.kbd](kanata-colemak-dh-ansi.kbd#L51).

That is the main place where fitting a Colemak-DH alpha arrangement into the existing anymak shell now differs between the ISO and ANSI files.

## 8. If you want to audit the diff quickly

If you only want the minimum set of blocks to inspect, these are the ones that actually changed:

- Banner comments near the top of both files
- Base layer: [kanata.kbd](kanata.kbd#L141) and [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L141)
- Shifted layer: [kanata.kbd](kanata.kbd#L157) and [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L157)
- Enter chord: [kanata.kbd](kanata.kbd#L304) and [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L304)
- Alpha-dependent aliases: [kanata.kbd](kanata.kbd#L322) and [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L322)

Everything else is inherited from the base anymak config.

## 9. Final summary

The variant file is best understood as:

- The original anymak infrastructure
- The original anymak symbol and navigation layers
- The original anymak timing and helper logic
- A Colemak-DH alpha remap placed inside that structure

So the correct mental model is not "brand new Colemak-DH config". It is "the anymak config, with the alpha-producing keys and their dependent tap aliases rewritten for Colemak-DH".

---

## 10. Corne v4.1 variant

File: [kanata-colemak-dh-corne.kbd](kanata-colemak-dh-corne.kbd#L1)

This variant targets a **Corne v4.1 (CRKBD) running stock QWERTY QMK firmware**. It provides the same physical key mapping as the ISO variant, so a user who already knows the ISO layout can switch to a Corne without relearning any key positions. The only difference is the absence of physical row stagger.

### 10.1 Why a separate file is necessary

Neither the ISO nor the ANSI file can be loaded on a Corne as-is and give the correct result. There are two reasons.

**Reason 1 — The Corne has no `IntlBackslash` key.**

The ISO file places Colemak Z (as `@zsft`) on `IntlBackslash`, the ISO extra key between the left Shift and the QWERTY Z key. The Corne has no such key. If the ISO file is loaded unchanged, the Colemak Z position is simply unreachable.

The ANSI file moves `@zsft` onto physical left Shift instead. That gives you Colemak Z on the correct finger, but physical left Shift is no longer a plain shift key. That is intentional for ANSI, where there is nothing else to put on that column, but it is the wrong mapping for users coming from ISO.

The Corne solution is to apply a **one-column inward shift** to the entire bottom-left block: the key that sends `z` in QWERTY (second from the left on the Corne bottom row) takes over the role that `IntlBackslash` played on ISO. Every key further inward shifts one column to match.

**Reason 2 — The Corne's `defsrc` is structurally different.**

The Corne has 42 keys. A full ISO keyboard has well over 80. The keys missing from the Corne that are referenced in the ISO or ANSI `defsrc` include:

- The entire number row (`grv 1 2 3 4 5 6 7 8 9 0 - =`)
- Bracket and backslash keys (`[ ] \`)
- The Caps Lock key (the Corne home-row left pinky sends `lctl` instead)
- The right Shift key (the Corne bottom-row right pinky sends `esc` instead)
- `rmet` and `rctl`

Without a matching `defsrc`, Kanata cannot intercept these positions correctly. A dedicated file with a Corne-specific `defsrc` is the only clean solution.

### 10.2 The one-column inward shift

This is the design principle that makes the Corne config match ISO muscle memory.

On an ISO keyboard the bottom-left block has seven physical columns:

```
col 0   col 1          col 2   col 3   col 4   col 5   col 6
lsft    IntlBackslash  z       x       c       v       b
```

On the Corne the same block has six physical columns, with no `IntlBackslash`:

```
col 0   col 1   col 2   col 3   col 4   col 5
lsft    z       x       c       v       b
```

The column-to-function mapping in the Corne file therefore becomes:

| Corne QWERTY keycode | ISO physical column | anymak function |
| --- | --- | --- |
| `lsft` (col 0) | `lsft` (col 0) | `@isft` — shift |
| `z` (col 1) | `IntlBackslash` (col 1) | `@zsft` — Colemak Z + shift |
| `x` (col 2) | QWERTY `z` (col 2) | `@xwin` — X, hold Win |
| `c` (col 3) | QWERTY `x` (col 3) | `@calt` — C, hold Alt |
| `v` (col 4) | QWERTY `c` (col 4) | `@dctrl` — D, hold Ctrl |
| `b` (col 5) | QWERTY `v` (col 5) | `v` — plain V |
| *(no key)* | QWERTY `b` (col 6) | was `XX` in ISO anyway |

The right side bottom row is identical to the ISO file (`k @hctrl @commaalt @dotwin @isft`), with one addition: the Corne's bottom-right `esc` key occupies the position that `rsft` holds on ISO. Since ISO maps `rsft` to `XX`, the Corne maps `esc` to `XX` in the same layers, and to `@relmod` in the navigation layer (same role ISO's `rsft` had in nav).

### 10.3 Corne `defsrc`

Source: [kanata-colemak-dh-corne.kbd](kanata-colemak-dh-corne.kbd#L56)

```
tab  q  w  e  r  t              y  u  i  o  p  bspc
lctl a  s  d  f  g              h  j  k  l  ;  '
lsft z  x  c  v  b              n  m  ,  .  /  esc
lmet           spc                  ret       ralt
f20
```

Key differences from the ISO `defsrc`:

| ISO `defsrc` entry | Corne `defsrc` entry | Reason |
| --- | --- | --- |
| `grv 1 2 3 4 5 6 7 8 9 0 - =` number row | *(absent)* | Corne has no number row |
| `[ ] \` | *(absent)* | Corne has no bracket keys |
| `caps` (home row left pinky) | `lctl` | Corne firmware sends `lctl` at that position |
| `rsft` (bottom row right pinky) | `esc` | Corne firmware sends `esc` at that position |
| `bspc` (number row, right end) | `bspc` (top row, right end) | Corne's backspace is at the top-right corner of the alpha block |
| `lalt rmet rctl` | *(absent)* | Corne default firmware has no dedicated keys for these |
| `ret` (end of home row) | `ret` (thumb cluster) | Same keycode, different physical location |
| `f20` | `f20` | Optional: configure one extra Corne thumb key in QMK as `KC_F20` |

### 10.4 Base layer

Source: [kanata-colemak-dh-corne.kbd](kanata-colemak-dh-corne.kbd#L66)

The base layer output is identical to the ISO file for every key that exists on both keyboards. The changes are only in how the Corne's firmware-specific keycodes are remapped to anymak functions.

#### Top row

| Physical key (Corne QWERTY) | ISO output | Corne output | Note |
| --- | --- | --- | --- |
| `tab` | `esc` | `esc` | Unchanged |
| `q` | `q` | `q` | Unchanged |
| `w` | `@w_del` | `@w_del` | Unchanged |
| `e` | `@f_ret` | `@f_ret` | Unchanged |
| `r` | `p` | `p` | Unchanged |
| `t` | `b` | `b` | Unchanged |
| `y` | `j` | `j` | Unchanged |
| `u` | chord `l` | chord `l` | Unchanged |
| `i` | chord `u` | chord `u` | Unchanged |
| `o` | chord `y` | chord `y` | Unchanged |
| `p` | `;` | `;` | Unchanged |
| `bspc` | `[` *(ISO `[` key)* | `bspc` | Corne `bspc` kept as backspace; ISO `[` bracket irrelevant on Corne |

The `] \` and `XX del` positions in the ISO top row do not exist on the Corne and are simply absent.

#### Home row

| Physical key (Corne QWERTY) | ISO `defsrc` key | ISO output | Corne output | Note |
| --- | --- | --- | --- | --- |
| `lctl` (left pinky) | `caps` | `@sym` | `@sym` | Corne sends `lctl`, intercepted and mapped to `@sym` |
| `a` | `a` | `a` | `a` | Unchanged |
| `s` | `s` | `r` | `r` | Unchanged |
| `d` | `d` | `s` | `s` | Unchanged |
| `f` | `f` | `t` | `t` | Unchanged |
| `g` | `g` | `g` | `g` | Unchanged |
| `h` | `h` | `m` | `m` | Unchanged |
| `j` | `j` | `n` | `n` | Unchanged |
| `k` | `k` | `e` | `e` | Unchanged |
| `l` | `l` | `i` | `i` | Unchanged |
| `;` | `;` | `o` | `o` | Unchanged |
| `'` | `'` | `@sym` | `@sym` | Unchanged |

The ISO home row also has a trailing `ret` entry (the physical Return key on a full keyboard). The Corne has no Return in the home row; its `ret` comes from the thumb cluster. Since Kanata matches by keycode rather than position, the thumb `ret` is still intercepted and passes through correctly. The dedicated `ret` entry in the Corne `defsrc` is in the mods row instead.

The `\` key (end of the ISO home row on some layouts) does not exist on the Corne and is absent.

#### Bottom row

This is where the one-column inward shift applies. See the full table in section 10.2.

| Physical key (Corne QWERTY) | ISO equivalent | Corne output | Note |
| --- | --- | --- | --- |
| `lsft` | `lsft` | `@isft` | Shift, unchanged from ISO |
| `z` | `IntlBackslash` | `@zsft` | Colemak Z + shift — **column-shifted inward** |
| `x` | QWERTY `z` | `@xwin` | X + Win — column-shifted |
| `c` | QWERTY `x` | `@calt` | C + Alt — column-shifted |
| `v` | QWERTY `c` | `@dctrl` | D + Ctrl — column-shifted |
| `b` | QWERTY `v` | `v` | Plain V — column-shifted |
| *(no key)* | QWERTY `b` | `XX` | Absent; was inactive on ISO anyway |
| `n` | `n` | `k` | Unchanged |
| `m` | `m` | `@hctrl` | Unchanged |
| `,` | `,` | `@commaalt` | Unchanged |
| `.` | `.` | `@dotwin` | Unchanged |
| `/` | `/` | `@isft` | Right shift, unchanged |
| `esc` | `rsft` | `XX` | Corne sends `esc`; blocked in base layer to match ISO `rsft` → `XX` |

The physical escape key is accessible via SpaceFN: hold Space, then tap Space.

#### Modifier/thumb row

| Corne keycode | ISO equivalent | Corne output |
| --- | --- | --- |
| `lmet` | `lmet` | `lmet` |
| `spc` | `spc` | `@spacefn` |
| `ret` | `ret` (end of home row on ISO) | `ret` |
| `ralt` | `ralt` | `ralt` |
| `f20` | `f20` | `@spacefn` |

`lalt` is not a physical Corne key in default QMK firmware. Left Alt is accessible via the `@calt` hold action on the Corne `c` key (Colemak C position).

### 10.5 Shifted layer

Source: [kanata-colemak-dh-corne.kbd](kanata-colemak-dh-corne.kbd#L77)

The shifted layer follows the same column-shift logic as the base layer. No behavioral changes relative to the ISO shifted layer, only the structural `defsrc` adaptations described above.

Notable row-by-row:

- **Top row:** `bspc` stays `bspc` (not `[` as in ISO `[` position); `] \` positions absent.
- **Home row:** `lctl` → `@sym` (same as ISO `caps` → `@sym`); trailing `ret` and `\` absent.
- **Bottom row:** `@isft @zsft x c d v` on the left (column-shifted), `k h , . @isft XX` on the right (matching ISO exactly). The Corne `esc` → `XX`.
- The `@circonflex` and `@tilde` overrides for the number row (ISO `7` and `0`) are absent because the Corne has no number row. `^` and `~` remain available via their sym-layer dead-key macros (`S-6 spc` and `S-grv spc`).

### 10.6 Symbol layer

Source: [kanata-colemak-dh-corne.kbd](kanata-colemak-dh-corne.kbd#L85)

The symbol layer output is identical to the ISO file for every position that exists on both keyboards. The structural differences are:

| ISO sym row | ISO contents | Corne adaptation |
| --- | --- | --- |
| Number row | `@pow1 @pow2 @pow3 @euro @pounds @yen S-6 @less @greater S-grv` | **Absent.** The Corne has no number row. `€ £ ¥ ¹ ² ³` and the bracket-area shortcuts are unreachable from the Corne without a QMK firmware layer. |
| Top alpha row | `S-\` ` @capsword S-2 @oe @mu @deg \ [ ] ' grv @ced XX XX` | Same content. `XX XX` (for `] \`) absent. The `bspc` position (Corne top-right) → `@ced` (ç), matching the ISO `[` → `@ced` ergonomic position. |
| Home row | `XX @etr @itr @ae @ue @ss / RS-9 S-0 S-= - S-9 XX` | Same content. Trailing `XX` (for ISO trailing `ret`) absent. The `lctl` position (Corne home-row left pinky) → `XX`, matching ISO `caps` → `XX`. |
| Bottom row | `lsft lsft XX @curlbraceopen @curlbraceclose XX @pipe S-1 S-/ = S-- XX` | Left side column-shifted: `lsft lsft XX @curlbraceopen @curlbraceclose XX` uses `lsft z x c v b` keycodes. Right side identical. Corne `esc` → `XX`. |
| Mods row | `XX XX XX spc XX XX XX` | `XX spc XX XX` for `lmet spc ret ralt`. |

### 10.7 Navigation layer

Source: [kanata-colemak-dh-corne.kbd](kanata-colemak-dh-corne.kbd#L94)

The navigation layer output is identical to the ISO file for every position that exists on both keyboards.

| ISO nav row | ISO contents | Corne adaptation |
| --- | --- | --- |
| Number row | `XX f1–f12 XX` | **Absent.** F-keys are unreachable from the Corne without a QMK firmware layer. |
| Top alpha row | `C-y C-f C-w @newtab C-S-tab C-tab menu pgdn return ins pgup XX XX XX` | Same left six and right five. `bspc` position → `XX` (matching ISO `[` → `XX`). `] \` positions absent. |
| Home row | `C-z M-S-f C-c @alttab @paste C-x left down up right bspc C-bspc XX` | Same content. `lctl` → `C-z` (matching ISO `caps` → `C-z`). Trailing `XX` (for ISO `ret`) absent. `\` position absent. |
| Bottom row | `lsft lsft C-a tab A-left A-right XX home C-left del C-right @end_sft @relmod` | Left side column-shifted: `lsft lsft C-a tab A-left A-right` uses `lsft z x c v b` keycodes. Right side identical. Corne `esc` → `@relmod` (matching ISO `rsft` → `@relmod`). |
| Mods row | `XX XX XX esc XX XX XX` | `XX esc XX XX` for `lmet spc ret ralt`. SpaceFN hold + Space tap still produces Escape. |

### 10.8 Aliases, timing, combos, and overrides

Source: [kanata-colemak-dh-corne.kbd](kanata-colemak-dh-corne.kbd#L104)

These blocks are identical to the ISO file in all behavioral respects:

- `defvar` timing block — [kanata-colemak-dh-corne.kbd](kanata-colemak-dh-corne.kbd#L104)
- `defchords` Enter chord (`l u y` → `ret`) — [kanata-colemak-dh-corne.kbd](kanata-colemak-dh-corne.kbd#L118)
- `defalias` for spacefn, alttab, paste, newtab, capsword, end\_sft, oss, sym, quote, zsft, xwin, calt, dctrl, hctrl, commaalt, dotwin, isft, relmod — [kanata-colemak-dh-corne.kbd](kanata-colemak-dh-corne.kbd#L127)
- Character aliases (umlauts, dead-key helpers, AltGr symbols, punctuation) — [kanata-colemak-dh-corne.kbd](kanata-colemak-dh-corne.kbd#L182)
- `defoverrides` — [kanata-colemak-dh-corne.kbd](kanata-colemak-dh-corne.kbd#L217)

The `defoverrides` entries for `(lsft 8)` and `(lsft 9)` will never trigger on the Corne (no number row), but they are kept for completeness and are harmless.

### 10.9 What the Corne config cannot provide

These ISO features are structurally impossible without changes to QMK firmware:

| Feature | ISO access | Corne status |
| --- | --- | --- |
| `€ £ ¥` (euro, pound, yen) | Sym layer + number row | Unreachable — no number row |
| `¹ ² ³` (superscripts) | Sym layer + number row | Unreachable — no number row |
| F1–F12 | Nav layer + number row | Unreachable — no number row |
| `^` via shifted-number override | Shifted layer + `7` key | Unreachable — no `7` key; use sym-layer macro (`S-6 spc`) instead |
| `~` via shifted-number override | Shifted layer + `0` key | Unreachable — no `0` key; use sym-layer macro (`S-grv spc`) instead |
| Physical escape key | Bottom-right `esc` passthrough | Blocked (`XX`) in base; use SpaceFN (hold Space → tap Space) |
| Left Alt as a standalone thumb key | `lalt` in mods row | Absent from Corne default firmware; use `@calt` hold on Colemak C position |

### 10.10 Quick audit guide

If you want to verify that the Corne config matches the ISO config in all meaningful ways, these are the only sections that differ structurally:

- `defsrc` — [kanata-colemak-dh-corne.kbd](kanata-colemak-dh-corne.kbd#L56) vs [kanata-colemak-dh-iso.kbd](kanata-colemak-dh-iso.kbd#L126)
- Base layer — [kanata-colemak-dh-corne.kbd](kanata-colemak-dh-corne.kbd#L66) vs [kanata-colemak-dh-iso.kbd](kanata-colemak-dh-iso.kbd#L141)
- Shifted layer — [kanata-colemak-dh-corne.kbd](kanata-colemak-dh-corne.kbd#L77) vs [kanata-colemak-dh-iso.kbd](kanata-colemak-dh-iso.kbd#L157)
- Symbol layer — [kanata-colemak-dh-corne.kbd](kanata-colemak-dh-corne.kbd#L85) vs [kanata-colemak-dh-iso.kbd](kanata-colemak-dh-iso.kbd#L166)
- Navigation layer — [kanata-colemak-dh-corne.kbd](kanata-colemak-dh-corne.kbd#L94) vs [kanata-colemak-dh-iso.kbd](kanata-colemak-dh-iso.kbd#L175)

Everything else — timing, aliases, combos, character definitions, overrides — is identical.

### 10.11 Summary

The Corne variant is best understood as:

- The ISO variant, with a Corne-specific `defsrc` replacing the full-keyboard one.
- The bottom-left block shifted one column inward so the Corne `z` keycode takes over the `IntlBackslash` role.
- The home-row left-pinky `lctl` intercepted and mapped to `@sym`, matching what `caps` does on ISO.
- The bottom-right `esc` intercepted and blocked in base layers, matching what `rsft` does on ISO.
- The number row and bracket keys absent from all layers, because the Corne has none.
- All timing, navigation, symbol, modifier, and helper logic exactly the same as the ISO variant.