# Unity: Mono and IL2CPP

Notes from building Cheat Engine tables for Unity games with this bridge. Offsets marked *version-specific* were
measured on Unity 6 (Mono, x64); check them on your build before relying on them.

## Which one is it?

| You see in the game folder | Runtime | Cheat Engine support |
|---|---|---|
| `<Game>_Data\Managed\Assembly-CSharp.dll` | **Mono** | Built in: **Mono → Activate mono features**, or `LaunchMonoDataCollector()` in Lua |
| `GameAssembly.dll` + `global-metadata.dat` | **IL2CPP** | No collector. Call the `il2cpp_*` exports of `GameAssembly.dll` yourself |

## Mono

### Find things by name, not by address

Addresses change on every launch. Class and field names usually don't. Start the collector, then:

| Goal | Cheat Engine Lua |
|---|---|
| Find a class | `mono_findClass(namespace, name)` |
| List fields with offsets and types | `mono_class_enumFields(class)` |
| Static field storage | `mono_class_getStaticFieldAddress(domain, class)` |
| List methods | `mono_class_enumMethods(class)` |
| Get a method's machine code address | `mono_compile_method(method)` |
| Find live objects of a class | `mono_class_findInstancesOfClassListOnly(domain, class)` |
| Name an object | vtable at `obj+0` → `MonoClass*` at `vtable+0` → `mono_class_getName` |
| Check inheritance | `mono_class_getParent`, walked up the chain |
| Which method is this code in? | `mono_getJitInfo(address)` → `mono_method_getClass` / `mono_method_getName` |

Check both the **offset and the type** of each field you rely on, and stop if one has changed. That turns a game update
into a clear error instead of a silent bad write.

### Memory layouts (x64, *version-specific*)

| Thing | Layout |
|---|---|
| Any object | vtable at `+0x00` |
| Reference array | length at `+0x18`, elements from `+0x20` |
| String | length at `+0x10`, UTF-16 characters from `+0x14` |
| `List<T>` | items array at `+0x10`, size at `+0x18` |
| `Dictionary<K,V>` (.NET Core style) | entries array at `+0x18`, count at `+0x40`. Entry: hash `+0`, next `+4`, key `+8`, value `+16` |
| Unity `Object` | native pointer (`m_CachedPtr`) at `+0x10` |

**Check whether array elements are structs** (`mono_class_isValueType`) before treating them as pointers. Walking an
array of inline structs as if it held object references writes into whatever the "pointers" happen to hit.

### Calling game methods

Mono x64 uses the normal Windows calling convention:

- `this` (or the first argument of a static method) goes in `rcx`, then `rdx`, `r8`, `r9`.
- Structs bigger than 8 bytes (`Vector3`, `Quaternion`) are passed **by reference**.
- A `float` argument goes in the matching `xmm` register (second argument → `xmm1`).

Most game methods must run on Unity's **main thread**. A reliable way is to hook a method that runs every frame
(an `Update`), and from the hook call a queued function pointer from `mono_compile_method`, one call per frame.

- JIT code often has no free memory within ±2 GB, so a 5-byte relative jump can't reach your code. Use a 14-byte
  absolute jump (`FF 25 00 00 00 00` + 8-byte address), and suspend the game while you patch.
- Treat Cheat Engine's "allocate memory far away?" prompt as fatal: answering **Yes** writes a jump that can't reach.
- Only call simple methods. An exception thrown inside the called method unwinds through your stub and will likely
  crash the game.
- When turning the hook off, restore the original bytes with the game suspended, and leave the stub memory allocated
  in case a frame is still inside it.

### Keeping the game responsive

- **Never scan the heap from a timer.** `mono_class_findInstancesOf` walks the whole heap on Cheat Engine's injected
  collector thread, and the game waits. On a 4 GB heap that froze a game for minutes. Find objects once, then follow
  references from known roots.
- "Mono script: about to timeout" means a collector request is stuck. Choose **Cancel** and turn the feature off;
  **Abort** only stops Cheat Engine waiting.
- Cheat Engine keeps a closed game's process open. Before acting, check that the attached PID is still the running
  game.

### Finding what is busy

If the game stalls, sample per-thread CPU time and look at each busy thread's instruction pointer. An address in no
module is JIT code: `mono_getJitInfo(rip)` names the method. A busy thread that started when you enabled something is
usually a Cheat Engine collector request.

## IL2CPP

There is no collector, but `GameAssembly.dll` exports the runtime API. Resolve by name with
`il2cpp_domain_get` → `il2cpp_domain_assembly_open` → `il2cpp_assembly_get_image` → `il2cpp_class_from_name`, then
`il2cpp_class_get_field_from_name` / `il2cpp_class_get_method_from_name`, and call with `il2cpp_runtime_invoke`.

Lessons that each cost a crash:

- **GC handles are pointer-sized.** Store `il2cpp_gchandle_new` results as 64-bit values. Truncating them to 32 bits
  crashes later with an access violation in `GameAssembly.dll`.
- **Instance or static?** Check the method flags (`il2cpp_method_get_flags`) and pass a real instance for instance
  methods. Many managers expose a static `get_Instance` (sometimes inherited from a generic singleton base).
- Free every handle you create (`il2cpp_gchandle_free`).

## Cheat Engine Lua pitfalls

- A function that returns two values expands inside a table constructor or argument list. Write
  `return (field(...))` with extra parentheses when you want only the first value.
- `autoAssemble(script, targetself)`: passing `true` as the second argument runs the script **inside Cheat Engine**,
  not the game.
- Restore original values on every failure path, not only on a clean disable.
