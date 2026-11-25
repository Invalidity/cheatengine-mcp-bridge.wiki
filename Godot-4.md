# Godot 4

Notes from building a Cheat Engine table for a Godot 4 game with this bridge. There was almost no public Godot +
Cheat Engine material, so this page records what we measured. Offsets are *version-specific* (measured on Godot 4.x,
x64, a release build); check them on your target.

## How GDScript state is stored

Everything a script holds is a `Variant`, and a script's member variables sit in one contiguous array in the order
they're declared. Once you find the script instance, every member is at a fixed index.

### `Variant` (24 bytes)

| Offset | Content |
|---|---|
| `+0x00` | `u32` type |
| `+0x08` | payload: `int64`, `double`, a bool byte, or a pointer (String data, Dictionary, Array) |
| `+0x10` | `Object*` when the type is Object |

Common type numbers: `1` bool, `2` int, `3` float, `4` String, `24` Object, `27` Dictionary, `28` Array. Check them
against your build.

### Objects and scripts

| Path | Points to |
|---|---|
| `Object + 0x60` | `ScriptInstance` (a `GDScriptInstance` for GDScript) |
| `GDScriptInstance + 0x10` | the owning `Object` |
| `GDScriptInstance + 0x18` | the `GDScript` |
| `GDScriptInstance + 0x28` | the members: `Variant[]` in declaration order |
| `GDScript + 0x3C0` | the script's `res://` path (a String; the Resource path at `+0x140` holds it too) |

### Strings, arrays and dictionaries

| Type | Layout |
|---|---|
| `String` | points to UTF-32 characters. The length (including the terminator) is at `ptr - 8` |
| Copy-on-write buffer (`CowData`) | a 32-byte header in front of the data: padding at `data - 32`, reference count at `data - 24`, capacity at `data - 16`, length at `data - 8` |
| `Array` | refcount at `+0x00`, the `CowData` pointer at `+0x10` (24-byte Variants), typed-array info at `+0x20` |
| `Dictionary` | private data: first element at `+0x20`. Element: next at `+0x00`, key Variant at `+0x10`, value Variant at `+0x28` |

## Finding the autoloads without pointer paths

Autoload singletons (the game's `Global`, `GameState` and so on) are script instances like any other:

1. Read the `GDScriptInstance` vtable address once (it's in the game executable, so it's stable for that build).
2. Scan memory for pointers to that vtable. A game typically has a few thousand script instances; the scan takes a
   few seconds.
3. For each hit, read the script path (`GDScript + 0x3C0`) and keep the ones whose `res://` path matches the script you want.

This survives game and PC restarts with no pointer scanning, as long as the executable doesn't change. Getting the
member order right is easiest from the script source: list each script's `var` declarations in order.

## Writing values

- **Writing a member directly skips its setter.** For example, writing HP doesn't trigger the "on HP changed" logic
  or a death check. Usually that's what you want; occasionally it isn't.
- **Locking a value with a timer isn't enough.** Damage between ticks still gets through. Instead, put a hardware write
  watch on the member's payload: every write to an `int` member goes through one instruction, the INT case of
  `Variant`'s copy (`mov [rdi+08],rax` with `rdi` the destination Variant). Hook it, compare `rdi` with your target,
  and replace lower values. It costs one compare per int copy.

## Making your own Strings or Arrays

If you create a `String` or `Array` buffer in Cheat Engine memory for the game to use:

- Fill in the **whole 32-byte header**: a huge reference count (for example `2^62`) at `data - 24` (we also wrote it
  into the padding at `data - 32`), the capacity at `data - 16` and the length at `data - 8`. With that refcount the
  game never frees your buffer and copies it before changing it.
- A buffer with reference count 0 looks unused: the game edits it in place or frees it, and that crashed the game
  several rooms later. If the game reads your string as empty, check the header first.

## Other notes

- Settings and saves are usually in `%APPDATA%\Godot\app_userdata\<Game>\`, often as plain JSON. Back them up before
  testing.
- Godot release builds keep their debug and QA command-line flags only if the developer left them in. Check the
  game's own source for `OS.is_debug_build()` before relying on one.
- `autoAssemble(script, targetself)`: passing `true` as the second argument runs the script inside Cheat Engine,
  not the game.
