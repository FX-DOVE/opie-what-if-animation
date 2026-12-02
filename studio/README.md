# Opie What-If Studio

The Remotion project behind **Opie What-If Animation**, maintained by FX Dove Enterprise (FX-DOVE).

One topic line in, a finished 15-25 second episode out. Every frame is SVG drawn in code: an original cast on one
rig (Pip in his royal-blue FX Dove hoodie, Mo, sister, mum, the suit), rooms in real perspective, light from lamps
and windows, sound synced to every action, mastered to -14 LUFS.

## Run it

From the repository root, copy this folder once and install:

```bash
cp -r studio ./opie-what-if-studio
cd opie-what-if-studio && npm install
```

Then:

- Browse the episodes: `npm run studio` (opens Remotion Studio; try `Rewind`, `CopyPaste`, and `Cast`)
- Typecheck: `npm run typecheck`
- Render the cast sheet after changing a look: `npx remotion still src/index.ts Cast out/cast.png`

Episodes are made by following the skill pipeline in `../SKILL.md` (script, voice, shot list, storyboard,
self-check, animation, sound, master). The scripts in `../scripts/` run from this studio folder.

## What's here

| Path | What |
|---|---|
| `src/engine/` | The rig and cast, sets, room kit, light, UI, fonts, and the episode engine |
| `src/episodes/` | `rewind` and `copy-paste`: two finished example episodes, ready to render |
| `src/studio.config.ts` | Render size, frame rate, and the optional local title font |
| `src/CastSheet.tsx` | The cast sheet composition (`Cast`) for checking every look |
| `library/sfx/` | The starter sound-effect library, shared by every episode |
| `public/<slug>/` | Per-episode voice, effects and music stems |

## Brand look

Pip's hero look (`pipHood` in `src/engine/rig.tsx`) is the FX Dove brand: royal-blue hoodie `#15548A` with shade
`#124775` and mustard drawstrings. His face carries the acting and is unchanged. To re-skin the cast, edit `LOOKS`
in `src/engine/rig.tsx`, then re-render the cast sheet and check it before animating.

## Licence

MIT — see `../LICENSE` and `../NOTICE.md`. Remotion, fonts and ElevenLabs audio keep their own terms, listed in
the root README.
