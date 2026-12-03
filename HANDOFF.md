# DS3 VR hand-off

Last updated 2026-12-02. Read this first, then `docs/HANDOFF_DLSS.md` for the DLSS internals.

## Where things stand

| | |
|---|---|
| Current release | **2.0.1**, published from `main`. `main` and `v2` both point at commit `14909f4` (2026-10-29). Tags `v0.10.0`, `v1.0.0`, `v1.0.1`, `v2.0.0`, `v2.0.1`. |
| Development branch | `v2`. `release.yml` only publishes from `main`, so work on `v2` never ships by accident. |
| Installed on Steve's PC | `G:\SteamLibrary\steamapps\common\DARK SOULS III\Game\dinput8.dll`, 2.0.1 build (built Oct 29 2026 09:34:29), md5 `d956416ee5180681c4c2216b16a65d21`, size 2087625 bytes. Same file as `D:\Projects\DS3VR\switch\v2.0.1\dinput8.dll`. DLSS files in `Game\ds3vr\` (`ds3vr_ngx.dll`, `nvngx_dlss.dll`). |
| Last logged run | 2026-10-29 12:59 to 13:03 on Steve's PC, Quest 3 through Virtual Desktop (VDXR 1.1.0), 3308x3264 per eye, frame limiter 72 fps, DLAA (CNN). Log: DLSS did its job on 100% of frames, about 713 frames per 10 s (about 71 fps), DLSS GPU time 1.5 ms per frame for both eyes (DLSS 1.2 ms, copies and motion vectors 0.3 ms), 0 failed evaluations. |
| Earlier numbers, Pimax Dream Air on SteamVR, 4896x3772 per eye, RTX 5090 | DLAA off 62 to 65 fps (CPU bound, GPU 65 to 70%); DLAA CNN 57 to 62 fps (2.4 to 3.1 ms); Transformer 52 to 56 fps (4.5 to 5.1 ms). At 3066x2160 per eye a steady 72 fps. |

There is no build in progress. Nothing has changed in the code since 2.0.1.

## What 2.0.x is

Native-stereo VR for Dark Souls III (Steam 1.15.2, DX11), third person, gamepad. Both eyes come from the same game tick: geo-11 plus Helifax's DS3 fix (updated by masterotaku) in `katanga_vr` direct mode. Our `dinput8.dll` proxy opens geo-11's shared stereo texture (KATANGA), submits it to an OpenXR swapchain, adds head tracking through a camera hook, puts the HUD on its own panel and draws an ImGui VR menu with themed tabs (LB / RB). 2.0 added NVIDIA DLSS (DLAA recommended; Quality to Ultra Perf upscaling marked experimental), AMD CAS sharpening, decoupled pitch, and Virtual Desktop (VDXR) support. First person was removed (cost 15 to 25 fps; code kept on `archive/v2-first-person`).

## Build

- `sh build.sh` (mingw-w64, gcc win32 threads) gives `build/dinput8.dll`, `build/ds3vr-patcher.exe` and `build/DS3VR-<ver>/`. It takes 8 to 10 minutes; run it in the background.
- `ds3vr_ngx.dll` is built by `.github/workflows/ngx.yml` (Visual Studio) and committed to the `ngx-build` branch.
- To release: bump `src/version.h`, add `dist/release-notes/<ver>.md`, merge to `main`. GitHub Actions publishes in about 1.5 minutes. Only when Steve says so, after he has tested the dll in his own Game folder.
- Commits are credited to the handle `scubasteve2365` (`scubasteve2365@users.noreply.github.com`), never Steve's real name or email.

## Rules learned

- Re-stage and hash every file deployed to Steve's PC. Deploy with a new file name each time; a deploy tool once reused a cached copy and still reported success.
- Test every new feature for performance with it switched off before stacking the next one. Reboot between comparison runs.
- Hooks are installed only when a feature is in use (DLSS camera and sampler hooks, worker-thread draw hooks).

## Open items

1. DLSS quality: object motion vectors (enemies and the player trail slightly), a reactive mask for fire, spells and particles, and why about 97% of main-camera uploads count as "another view".
2. Upscaling test settings (Pairing, Halves, mip bias) still need Steve's verdict; they stay on the Developer tab.
3. Player support: a Quest 2 player on the Meta OpenXR runtime reported double vision on 1.0.1 (2026-10-23). The ask was to try SteamVR or Virtual Desktop and send a new log; no answer is recorded. 2.0 docs now point Quest owners to Virtual Desktop (VDXR).
4. Optional: OpenXR lens visibility mask for GPU savings; frame-rate cap at refresh divisors; per-headset world scale calibration (1.0 is calibrated to the Pimax Dream Air).
5. Housekeeping Steve can do on GitHub: delete the stale branches `v2-dlss`, `v2-rebuild`, `v2-clean`, `dlss-wip`, `ci-probe`. Keep `main`, `v2`, `ngx-build`, `archive/v2-first-person`. The Nexus DLAA mod leftovers are already gone from the Game folder (checked 2026-12-02).

## What Steve should test next in a headset

Nothing is waiting. If DLSS work resumes: same spot, DLSS Off vs DLAA vs Quality, compare the XR frame counts in `ds3vr.log`.
