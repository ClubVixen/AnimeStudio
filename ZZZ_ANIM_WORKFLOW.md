# ZZZ model + embedded animation extraction (GUI workflow)

Findings and changes for getting `Avatar_Female_Size02_*` models out with animations actually
bound to the skeleton.

## Correction to my first pass

My initial patches targeted the CLI. Three of those four bugs were CLI-only and do not affect
your workflow:

- The one-bundle-at-a-time load loop — CLI only. The GUI loads everything you select into one
  session already.
- The missing animation list — CLI only. The GUI has always passed clips explicitly via
  *Export Animator with selected AnimationClip*.
- Transposed `AnimationClip` / `Font` type guards — CLI only. I checked
  `AnimeStudio.GUI/Studio.cs:367-368` and the GUI's guards are correct. The CLI copy had
  drifted.

Those CLI fixes are still worth having (they make the CLI usable for debugging), but they
were not your problem. The two below are, and both live in shared code.

## The two bugs that affect the GUI

Both are in `AnimeStudio.Utility/ModelConverter.cs`, used by GUI and CLI alike.

### 1. Unresolved bone paths silently produce dead tracks

```csharp
var path = FixBonePath(GetPathFromHash(binding.path));   // returns null on a miss
var track = iAnim.FindTrack(path);                       // builds a track anyway
```

`GetPathFromHash` resolves a CRC against `bonePathHash` (built from the model's transform
hierarchy) or falls back to the Avatar's `m_TOS`. On a miss it returns the literal string
`"unknown <hash>"`; `FixBonePath` then fails to find that in the frame tree and returns
`null`; `FindTrack(null)` cheerfully creates a curve attached to nothing.

The FBX comes out full of animation data bound to no bones. It opens clean, looks correct,
and nothing moves. There was no error anywhere. **This is the failure mode you were seeing.**

### 2. `bonePathHash` was never built for optimized-hierarchy models

This is the more interesting one, and I think it explains why it's specifically the LOD
models that fail.

```csharp
if (!hasTransformHierarchy)
{
    ConvertTransforms(m_Transform, null);
    DeoptimizeTransformHierarchy();
    // CreateBonePathHash was never called on this branch
}
else
{
    ...
    CreateBonePathHash(m_Transform);   // only ever called here
}
```

When `m_Animator.m_HasTransformHierarchy` is false — Unity's optimized rig, which is exactly
what shipped character/LOD models use — `bonePathHash` stays **completely empty**. Every
lookup then depends solely on `avatar.FindBonePath(hash)`, i.e. on the Avatar's `m_TOS`
covering every bone the clip touches. Any bone it doesn't list resolves to `unknown <hash>`
and its curves die per bug 1.

`DeoptimizeTransformHierarchy` does rebuild the real hierarchy from the Avatar skeleton — but
nothing was hashing that rebuilt tree.

**Fix:** added a `CreateBonePathHash(ImportedFrame)` overload that walks the reconstructed
frame hierarchy and populates the table (full path plus every suffix, mirroring the Transform
version), called right after `DeoptimizeTransformHierarchy()`.

## Diagnostics added

Per clip, in the normal GUI log (`loggerEventType` 30 already includes Debug/Info/Warning):

```
[Anim] Avatar_Female_Size02_Anbi_Attack01: bound 312/312 curves (100%).
```

Clip is genuinely bound. Should play.

```
[Anim] ...: bound 4/312 curves (1.3%) - 308 curve(s) matched no bone and will be inert.
[Anim] ...: unmatched paths (first 10 of 88): unknown 3141592653, ...
```

The old silent failure, now visible. `unknown <hash>` means it resolved against neither the
model hierarchy nor an Avatar — the Avatar's bundle probably isn't loaded.

```
[Anim] ...: skipped 290 non-Transform binding(s) [Animator]...
```

A Unity Humanoid/muscle clip. See the last section.

## Build

```
dotnet build AnimeStudio.GUI/AnimeStudio.GUI.csproj -c Debug
```

## GUI workflow

1. **Load the Avatar's bundle too.** This is the step most likely to have been missing. Use
   the asset browser to find, for `Avatar_Female_Size02`:
   - the model / its **Animator**
   - the **Avatar** object for the shared `Avatar_Female_Size02` skeleton
   - the `Avatar_Female_Size02*` **AnimationClips**

   All three must be in the same loaded session.

2. **Check Export Options → Types.** `Avatar` must have **Parse** ticked. It defaults to
   `parse:true, export:false`, which is correct — but your saved `user.config` overrides the
   shipped default, so if you've ever hit OK in that dialog it's worth confirming. If Avatar
   isn't parsed, `m_Animator.m_Avatar.TryGet()` fails and every hash goes unresolved.

3. **Select the Animator *and* the clips together** in the asset list, then right-click →
   *Export Animator with selected AnimationClip*. The menu item only appears when the
   selection contains at least one `Animator` **and** at least one `AnimationClip`
   (`MainForm.cs:1718`) — if you don't see it, that's why. Note it uses a single Animator, so
   select one model at a time.

4. **Read the `[Anim]` lines in the log.** That tells you whether it worked, rather than
   having to load the FBX to find out.

## On "converting generic to humanoid"

Worth being clear, because it changes what's worth attempting.

**Humanoid isn't a thing that exists in FBX.** It's a Unity-side retargeting abstraction:
muscle-space curves plus an Avatar human description mapping muscles onto a rig. FBX stores
only per-bone transform tracks. So there's no "convert generic to humanoid" step available in
the extractor — the export format has no concept to convert *to*.

Two cases, which the new diagnostic distinguishes:

- **Bindings are `Transform`** — generic clip. This is the good case. If it isn't playing,
  it's bugs 1–2 above, not a humanoid problem.
- **Bindings are `Animator`/muscle** — true Humanoid clip. `ReadCurveData` drops these
  (`default: curveIndex++`) because rebuilding bone transforms needs the Avatar's human
  description plus an IK solve. Not fixable in the extractor; you'd retarget in Blender
  (Rigify / Auto-Rig Pro) or reimport to Unity against a matching Humanoid avatar.

I expect ZZZ character clips are generic and your problem is entirely bugs 1–2. The first run
will settle it — high bind percentages mean humanoid conversion is a non-issue.

## The `abort()` dialog from AnimeStudio.ACLNative2.dll

Not related to the bone-path work — the stack trace shows it happens inside
`ACLLibs.DBACL.DecompressTracksZZZ`, during clip decompression, before any of the conversion
code runs.

**Cause:** only a Debug build of the native library exists
(`AnimeStudio.ACLNative2/x64/Debug/`). ACL's `ACL_ASSERT` macros are compiled in for debug
builds and call `abort()` on failure, which the MSVC debug runtime surfaces as that dialog.

**Fix:** build `AnimeStudio.ACLNative2.vcxproj` as **Release | x64** and make sure the GUI
picks up that DLL. Asserts compile out and the decompressor stops aborting.

The clips it hits are transform-only ones — `m_ScalarData` returns null (you'll see
"ZZZACLClip lacks scalar tracks" / "Transform tracks only" just before the abort), and the
native transform-only path is where the assert lives.

### Mitigations added on the managed side

- **Per-clip isolation** in `ConvertAnimations`. Previously one clip failing in native ACL
  threw all the way out and killed the entire character export — that's why you lost all of
  Jufufu to a single bad clip. Each clip is now wrapped, the half-built clip is discarded, and
  the rest of the model still exports.
- **Alignment fix** in `ACL.cs`. `AlignAndCopyData` allocated `data.Length + 8` but aligned up
  to 16 — alignment can advance the pointer by up to 15 bytes, so the copy could run past the
  end of the allocation. Now allocates 16 bytes of headroom.
- **GI path fix** (not your path, but clearly wrong): `DecompressTracks(data, db, ...)` copied
  into the *unaligned* base pointer while handing the *aligned* pointer to the native call, so
  the decompressor read from an offset that was never written whenever `AllocHGlobal` returned
  a non-16-aligned block.

## Reading the diagnostics

```
[Anim] Avatar_Female_Size01_Jufufu_Ani_SwitchIn_Attack_Ex_Start: bound 170400/170400 (100%).
```

This is the good case — the skeleton binding is working.

The non-Transform binding note now only escalates to a Warning when the skipped count actually
exceeds the bone curve count, which is the real signature of a Humanoid clip. A small tail of
skipped `Animator` bindings next to a healthy transform count (2240 vs 170400) is normal and is
now logged at Debug instead.

## Avatar fallback ("can't find Avatar to deoptimize")

`m_Animator.m_Avatar` is a PPtr, and ZZZ ships several different Avatars under the same name
in different blocks. When it resolves to the wrong one — or fails to resolve — `avatar` ends
up null and `DeoptimizeTransformHierarchy` throws.

`ModelConverter.Options` now has an `avatarOverride`, and `Exporter.BuildWithBestAvatar`
retries the export against each loaded Avatar until one succeeds:

1. Try the Animator's own PPtr first (unchanged behaviour when it works).
2. On failure, gather every loaded `Avatar`, preferring ones whose name matches the
   referenced Avatar.
3. Construct a **fresh** ModelConverter per attempt — construction mutates internal state, so
   retrying in place would corrupt it.
4. Log which candidate won:

```
[Avatar] Avatar_Female_Size02_Unagi_Transform: default Avatar failed (...). Trying other loaded Avatars...
[Avatar] Avatar_Female_Size02_Unagi_Transform: succeeded with Avatar 'Avatar_Female_Size02' (candidate 2 of 7).
```

If every candidate fails you get an explicit error saying the right block isn't loaded, rather
than a stack trace.

**This only works if the candidate Avatars are actually loaded**, which is what the additive
loading below is for.

## QoL: additive loading

`Load Selected` in the asset browser replaced the session every time (`LoadPaths` called
`ResetForm`, which calls `assetsManager.Clear()`).

**Hold Shift while clicking Load Selected** to merge into the current session instead. So you
can load all the animation clips, then Shift-load the animators, then Shift-load the Avatar
blocks, and have all three resident — which is what cross-bundle PPtr resolution and the
Avatar fallback both need.

Implementation note: `AssetsManager.LoadFiles` already appends to `assetsFileList`, so additive
loading is mostly just "don't call ResetForm". But `BuildAssetData` only ever *appends* to
`exportableAssets`, and the scene tree and type-filter menu are appended to as well — so
`ResetForm` was split into `ResetForm(bool clearLoadedFiles)`. The additive path calls
`ResetForm(false)`, which clears the views but keeps the loaded assets, so the rebuild doesn't
duplicate everything already listed.

## QoL: multi-select type filter

This one was already implemented and just unusable. `FilterAssetList` collects **every** checked
item in the filter menu, and the items are `CheckOnClick = true` — but the dropdown closed on
each click, so ticking a second type meant reopening the menu, and it felt like a single
selection.

Fixed by cancelling the dropdown's `Closing` event when the reason is `ItemClicked`. You can
now tick Animator *and* AnimationClip (and anything else) in one pass; the menu stays open
until you click away.

## Fix: Shift-load wiped the session / "Expected Mhy but got Normal"

The first cut of additive loading didn't work, for a reason that wasn't obvious: `updateGame()`
calls `ResetForm()` internally (`MainForm.cs:2371`), and the asset browser called it
immediately *before* `LoadPaths`:

```csharp
_parent.Invoke(() => _parent.updateGame((int)ResourceMap.GetGameType()));
_parent.Invoke(() => _parent.LoadPaths(files, additive, filePaths.ToArray()));
```

So the session was cleared before the additive load could merge into it. The flag was correct;
it just never got the chance.

That same call also explains the second error. `updateGame` reassigns
`Studio.Game = GameManager.GetGame(...)` from `ResourceMap.GetGameType()`. When the resource
map has no game type recorded it yields a plain `Normal` game, and `.blk` loading then fails
its cast with:

```
Game type mismatch, Expected Mhy but got Normal (Game) !!
```

**Fix:** only call `updateGame` when the game actually changes, and never during an additive
load. During an additive load with a mismatched map, the current game selection is kept and a
warning is logged rather than silently clobbering it.

This also makes normal (non-additive) loads slightly more robust — previously every browser
load triggered a full game switch plus reset even when the game hadn't changed.

## The AnimatorController parse errors

```
[Error] Unable to load object ... Type AnimatorController
System.IO.EndOfStreamException: Unable to read beyond the end of the stream.
   at AnimeStudio.ConditionConstant..ctor(...)
```

**Pre-existing and harmless for this workflow.** ZZZ's `AnimatorController` layout differs from
stock Unity, so the reader overruns the stream. `AssetsManager.ReadAssets` catches this per
object, so the rest of the file still loads — it's noise, not a failure.

You don't need `AnimatorController` at all here: you're passing clips explicitly via *Export
Animator with selected AnimationClip*, which bypasses `CollectAnimationClip` (the only thing
that reads the controller). **Untick Parse for `AnimatorController` in Export Options → Types**
to silence the errors and speed up loading.

Same applies to `AnimationClip Recorded (n) had no streaming data when it was expected!` —
those are editor-recorded stub clips with no data, unrelated to the character animations.

## Still unverified

I can't compile: the Linux sandbox has no .NET SDK and is a separate filesystem from your
Windows install. Send me any build errors.
