# anymak:Colemak-DH README

This document explains every intentional difference between [kanata.kbd](kanata.kbd#L1) and [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L1).

The short version is simple:

- The original anymak feature set was kept wherever possible.
- The alpha layer was changed to Colemak-DH.
- Only alpha-dependent behavior was changed.
- Symbol, navigation, timing, one-shot, shortcut, and override logic were left alone.

Because the anymak file has a lot of position-based behavior, the Colemak-DH variant is not a pure stock Colemak-DH clone. It is better described as "anymak with a Colemak-DH alpha layer".

## Scope of this comparison

This README compares the current files in this workspace:

- Base file: [kanata.kbd](kanata.kbd#L141)
- Variant file: [kanata-colemak-dh.kbd](kanata-colemak-dh.kbd#L141)

All position names below refer to the physical keys from `defsrc` in both files, not to the characters they produce. So "physical W key" means the key declared as `w` in `defsrc`, regardless of what letter that key outputs in a given layer.

## What changed, at a glance

These parts changed:

- The file banner comment was retitled for the Colemak-DH variant.
- The default base layer was renamed from `ende` to `colemak_dh`.
- The base alpha taps were remapped from the anymak:END alpha arrangement to a Colemak-DH-oriented arrangement.
- The `shifted` layer was updated to mirror those new alpha taps.
- The Enter chord was changed from `d c l` to `l u y`, while keeping the same physical three-finger position on the keyboard.
- Alpha-dependent dual-role aliases were renamed and retargeted so their tap outputs match the new alpha layer.
- The original inactive physical B position is no longer inactive; it now outputs `z`.

These parts did not change:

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

| Physical key | Base anymak output | Colemak-DH variant output | Notes |
| --- | --- | --- | --- |
| `lsft` | `@isft` | `@isft` | Unchanged |
| `IntlBackslash` | `@isft` | `@isft` | Unchanged |
| `z` | `@zwin` = tap `z`, hold `lmet` | `@xwin` = tap `x`, hold `lmet` | Hold stayed the same, tap changed |
| `x` | `@aalt` = tap apostrophe, hold `lalt` | `@calt` = tap `c`, hold `lalt` | Hold stayed the same, tap changed |
| `c` | `@.ctrl` = tap `.`, hold `lctl` | `@dctrl` = tap `d`, hold `lctl` | Hold stayed the same, tap changed |
| `v` | `x` | `v` | Alpha remap |
| `b` | `XX` | `z` | Original inactive B position is no longer inactive |
| `n` | `b` | `k` | Alpha remap |
| `m` | `@pctrl` = tap `p`, hold `rctl` | `@hctrl` = tap `h`, hold `rctl` | Hold stayed the same, tap changed |
| `,` | `@malt` = tap `m`, hold `lalt` | `@commaalt` = tap `,`, hold `lalt` | Hold stayed the same, tap changed |
| `.` | `@wwin` = tap `w`, hold `rmet` | `@dotwin` = tap `.`, hold `rmet` | Hold stayed the same, tap changed |
| `/` | `@isft` | `@isft` | Unchanged |
| `rsft` | `XX` | `XX` | Unchanged |

Row summary by tap output:

- Base anymak: `z ' . x _ b p m w` plus `@isft`
- Colemak-DH variant: `x c d v z k h , .` plus `@isft`

The most important structural consequence on this row is that the original anymak choice to leave the physical B key inactive was not preserved. The Colemak-DH variant uses that position for `z`.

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
- Bottom row changed from `z ' . x _ b p m w` to `x c d v z k h , .`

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

This was changed correctly at the real `defchords` block, but there is one inherited documentation mismatch inside the variant file: the long timing guide still mentions `D+C+L` in prose. The actual chord implementation is `L+U+Y`.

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

| Base alias | Variant alias | Physical position in base layer | What changed |
| --- | --- | --- | --- |
| `zwin` | `xwin` | Physical `z` key | Tap `z` -> `x`, hold stayed `lmet` |
| `aalt` | `calt` | Physical `x` key | Tap apostrophe -> `c`, hold stayed `lalt` |
| `.ctrl` | `dctrl` | Physical `c` key | Tap `.` -> `d`, hold stayed `lctl` |
| `pctrl` | `hctrl` | Physical `m` key | Tap `p` -> `h`, hold stayed `rctl` |
| `malt` | `commaalt` | Physical `,` key | Tap `m` -> `,`, hold stayed `lalt` |
| `wwin` | `dotwin` | Physical `.` key | Tap `w` -> `.`, hold stayed `rmet` |

Variant definitions:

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
- The modifier holds on the bottom row are still on the same physical keys as before.

### 7.3 The biggest non-obvious difference from base anymak

The original anymak file deliberately left the physical B position inactive. The Colemak-DH variant does not. It uses that physical key for `z`.

That is the main place where preserving "all anymak features" collided with fitting a Colemak-DH alpha arrangement into the existing anymak shell.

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