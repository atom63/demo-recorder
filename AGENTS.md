# Agent guide: demo-recorder

A project-agnostic recorder for scripted UI demo videos, its SOP and its Claude skill.

| Path | Contents |
| --- | --- |
| `SOP.md` | The procedure and the rules. Projects and agents read this; keep it current with the code. |
| `src/director.ts` | Cursor, camera calls, timing, captions, spec marks, encoder. |
| `src/camera.ts` | Shots, point-to-point legs, the ffmpeg `perspective` camera. |
| `src/motion.ts` | The curve token type and the default camera motion. |
| `src/cli.ts`, `bin/` | The `demo-recorder` CLI (`init`, `sheet`, record). Runs TypeScript through tsx, no build. |
| `src/verify.ts` | `verifyMotion`, the motion rule as a CI check for projects. |
| `skills/record-ui-demo/SKILL.md`, `templates/` | What `init` copies into a project. |
| `examples/basic` | A one-file app and a scene; the end-to-end check. |

## Rules

- Nothing project-specific in `src/`: selectors of a particular app go in that app's scenes or its `ui` adapter.
- Every concurrent motion reads the one `CameraMotion` token; no per-call durations or curves.
- After a change: `npm run typecheck`, `npm run verify`, and record the example (`npm run example`) and look at
  its contact sheet (`node bin/demo-recorder.mjs sheet examples/basic/demos/preview/rings.mp4`).
- Conventional Commit titles, English bodies. Projects pin a commit (or a `vX.Y.Z` tag).
