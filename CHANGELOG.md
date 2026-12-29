
## 4.4.10
- Pip-Boi 420: corrected only the lower dock progress bar height and width to fully fill the shell opening.
- Synced Frame Studio preview dock to the same corrected geometry.

# 4.4.7

- Restored selectable Pip-Boi 420 and persistence; added Classic, Racing and Gangs filters.
- Four chassis variants share the exact Carbon Racer glass, dock and alpha geometry.
- Styled FX controls and bounded the scrolling frame list.

# Changelog

## 4.4.6 — interactive effects pass

- Added saved Full, Low and Off visual quality preferences; defaults to Full.
- Added clipped scanner particles, optical sweep, category accents, completion/cancel feedback and pointer-reactive Studio depth.
- Preserved the five existing chassis cutout and track geometries and excluded the hidden legacy chassis from new live effects.
- Guarded stale session messages and delayed stage transitions, and reduced redundant readout updates.
- No third-party dependencies added.

## 4.4.4 — live chassis and progress-track alignment

- Bound Frame Studio to the usable NUI viewport so the complete editor, preview, controls, and save actions remain visible under Enhanced-resolution UI zoom.
- Align the live HTML screen and progress track to each frame's measured 1672×941 chassis cutout, including dock-safe insets for Carbon Racer and Arcade Chrome.
- Keep all five chassis proportional in the editor and in-game; progress fills now animate by width without stretching or escaping their tracks.
- DOM-measured Street Glass, Neon Runner, Carbon Racer, Tactical Grid, and Arcade Chrome at 4096×2160 with a cancellable hamburger progress action.

## 4.4.3 — frame studio fit and responsive preview

- Preserve the native 1672×941 aspect ratio for all five Frame Studio chassis instead of stretching them into a wide fixed-height box.
- Match each preview's live-content window to the exact per-frame screen cutout used by the in-game progress HUD.
- Widen the desktop studio, keep every frame thumbnail proportional, and add compact-height rules so the complete editor remains usable on shorter displays.

## 4.3.7 — item-specific consume artwork fallback

- Added text-based asset candidate fallback so consume/medical/tool-style actions can resolve a real item image even when the caller only supplies a label.
- Added smart presets for burger, hamburger, sandwich, tosti, taco and pizza so common food items prefer their own art before category fallbacks.
- Fixed the hamburger consume case where the UI could drop to a generic consume/food image instead of probing the specific item image first.

## 4.3.6 — medical treatment artwork

- Recognize doctor/EMS treatment and trauma labels before food keywords, preventing "treating" from matching "eat".
- Show the bundled IFAK trauma kit for medical progress without a supplied item image, retaining explicit image choices and medical fallbacks.
- Keep the medical sidebar selected for treatment labels when no image metadata is available.

## 4.3.0 — public multi-framework release hardening

- Removed deprecated `lua54 'yes'`; current FiveM uses Lua 5.4 automatically.
- Switched NUI callback registration to the current `RegisterNuiCallback` API.
- Fixed `center-top` placement so the documented option is now actually honored.
- Added ox-style `position = 'top'` mapping to `center-top`.
- Added a `Progressbar` alias alongside `Progress` for third-party compatibility.
- Added a `qb-progressbar` provided-resource/export alias for scripts using that non-official resource name.
- Added `/rsprogressdiag` with environment, NUI, ox_lib and duplicate-provider diagnostics.
- Rewrote README and installation notes for Qbox, QBCore, ESX, ox-style, standalone, Legacy and Enhanced owners.
- Preserved the working Qbox behavior, QBCore callback safety, ESX compatibility, server-side prop validation and UI design.
- No external `rs_bridge`, inventory or framework dependency was added.

## v4.2.0 — Universal Qbox/QBCore hardening

- Unified the runtime engine with the proven RS Blood Progressbar v4.2.1 compatibility core while preserving the Field Terminal NUI and artwork.
- Added once-only QBCore callable-reference callback handling and Lua-authoritative completion for standard QB progress calls.
- Added session IDs so stale NUI callbacks cannot finish a newer action.
- Added a completion watchdog, deterministic cleanup, and safer `inv_busy` ownership.
- Kept the extracted resource folder name `progressbar` for drop-in QBCore/Qbox configuration.
- Kept ESX and ox-style adapters plus the optional append-only ox_lib bridge.
- Added `/rsfieldqbtest` when `Config.devMode = true` to exercise the exact QBCore wrapper callback path.
- Removed the stale two-build warning; this is one universal Qbox/QBCore/ESX/standalone resource.

## v4.1.0 — Field Terminal Release Cleanup

- Rebranded the product and NUI as RS Field Terminal Progressbar.
- Removed the previous franchise-adjacent branding and old branded frame artwork.
- Rebuilt the rugged field-terminal housing in local HTML/CSS.
- Removed the hard dependency on rs_bridge; the resource is framework-agnostic.
- Added explicit QBCore, Qbox, ESX, Ox Core/ox_inventory, and standalone install instructions.
- Added `provide 'esx_progressbar'` for ESX replacement compatibility.
- Preserved `provide 'progressbar'` and standard QBCore progress exports/events.
- Preserved optional ox_lib routing while documenting that working Ox installations should remain untouched.
- Enforced `canCancel = false` for player key cancellation.
- Fixed cancellation state so callbacks receive cancelled actions correctly.
- Hardened server prop tracking with count, type, model, proximity, and network-owner validation.
- Corrected the prop cleanup event spelling while retaining an old-event compatibility listener.
- Removed browser-only preview/development fixture from the production NUI.

## v4.0.1

- Added developer API documentation and provider compatibility helpers.
- Added local NUI scaling support and release documentation.
