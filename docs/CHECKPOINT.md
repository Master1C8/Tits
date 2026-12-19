# Current localization status

Date: 2026-09-24
Game: Trials in Tainted Space public `0.9.165`
Checkout: `/Users/antonkrutov/Desktop/Tits`
Delivery type: real-time translation
Source locale: `en`
VN Revival slug: `trials-in-tainted-space`
Glossary: 188 canonical entries; every non-source site locale is structurally
complete in the master repository. Editorial readiness is not inferred from
structure and remains `needs-review` unless separate evidence is supplied.

Shared technical evidence:

- Version `0.1.4` is current. `./scripts/build-tits.sh` passed on 2026-09-24:
  45 Node tests, 76 Python tests, browser smoke, 31-language source
  verification, archive checksums, universal macOS controller, Windows PE32+
  x86-64, signing integrity, and package-content gates.
- macOS archive: `launcher/READY_TO_SHARE/TiTS-Translator-macOS-0.1.4.zip`,
  998,924 bytes, SHA-256
  `fb4a5f09d39fe29228d6acc13b38e4e1670855566bc28112733e7b2a13f99543`.
- Windows archive: `launcher/READY_TO_SHARE/TiTS-Translator-Windows-0.1.4.zip`,
  11,574,599 bytes, SHA-256
  `7c30022471cfd427452d29200990a6055043dfa099310a1351bc606a6c9a4914`.
- Previous version `0.1.3` archives are preserved under
  `.build/previous-release-0.1.3/` rather than in the current release folder.
- Official game archive inspection passed. A clean real macOS launch, local
  helper startup, CDP attachment, and visible translator-panel check passed on
  2026-09-23.
- Windows 11 ARM in Parallels passed a clean local-drive launch of the official
  `TiTS-public-0.9.165-win.zip`, helper startup, CDP attachment, panel injection,
  Russian selection, Google-backed main-menu translation, and visual review on
  2026-09-23. The game must be extracted to the VM-local drive; Electron did
  not start reliably from the Parallels shared macOS filesystem.
- Windows QA evidence was originally captured at
  `.build/windows-qa/windows-russian-translated.png` (SHA-256
  `68a05709cb947d9813f15ff2371716a956a8ef86ff8c51cd0b2648bdad361efa`).
  Parallels shared NAT had no outbound route during the run, so provider access
  was verified through a temporary guest-only host proxy and the Windows proxy
  setting was restored afterward. Repair VM networking before the next live
  provider test.
- Version `0.1.1` adds a TiTS-specific Hebrew control-label correction for the
  five species choices shown in the owner's race-selection screenshot. The
  translator had collected these buttons, but the Hebrew site glossary kept
  their names in Latin script. The correction is confined to exact control
  labels; story text, tooltips, other controls, and other locales retain their
  provider output. Browser smoke and adapter checks passed; the updated build
  has not yet been reinstalled into the live game.
- Version `0.1.2` restores the visible `Capture all languages` button and
  screenshot-number field. The browser smoke test confirms the control is
  visible and enabled and the existing 31-language batch restores settings,
  finalizes evidence, and opens the screenshots folder. In two real macOS
  attempts, the batch saved `en`, `zh`, `ru`, and `es`, then failed on the fifth
  locale, `es-419`, because the helper rejected its numeric region code.
- Version `0.1.3` accepts three-digit numeric region codes in screenshot and
  VN Revival configuration requests and records them accurately in translation
  diagnostics. A mocked capture test now exercises every catalog locale and
  confirms the full 31-file manifest; a separate test covers the `es-419`
  configuration request. The full suite and both package checks passed. Five
  live 31-language batches subsequently completed automated capture, but visual
  review found stat-label overlap and other defects; capture success is not a
  visual pass.
- The TiTS stat-bar presentation now shrinks translated labels within the
  available space and clips only when they still cannot fit, keeping numeric
  values visible. Unit and browser smoke checks passed. The existing 0.1.3
  screenshots predated this change; live visual recapture is pending.
- Follow-up screenshot defects are corrected in the source checkout: compact
  `PHY`/`REF`/`AIM`/`INT`/`WIL`/`LIB` labels retain their exact game abbreviations;
  tray-button text wraps inside the button without covering its hotkey badge;
  provider refusals (including old cached refusals and contextual batches)
  cannot replace game text; capture no longer stamps a visible locale label,
  resets the game text pane to a deterministic edge, and clears pointer hover
  before recording. A refusal leaves source text visible and marks that locale's
  capture as failed rather than presenting a false translation. The full suite
  passes, but live visual recapture/review remains pending. No new release
  archive was built.
- On 2026-09-23, the owner requested removal of all TiTS screenshots. The 159
  generated gameplay PNGs (seven batches, including one empty batch folder)
  and 10 Windows QA PNGs were moved to the macOS Trash under
  `TiTS-screenshots-20260923`; no screenshot evidence remains in the translator
  output directory or project QA folder. Game artwork and app icons were kept.
- Four subsequent numbered screenshot batches produced 109 PNGs. The first
  stopped after 16 locales; the other three completed 31/31. Review found RTL
  shortcut-badge overflow, inconsistent `HP` health-bar translation, and a
  combat capture beginning mid-log. The source checkout now excludes physical
  shortcuts from translation, localizes exact health-bar `HP` without a provider
  request, starts combat captures at the top, and records failure locale/code
  in failed batch manifests. Full automated tests pass; no live recapture or
  visual pass has been performed for these changes. Long scrollable content and
  artwork behind the game's fixed action bar remain viewport limitations.
- A later main-menu batch stopped after 16/31 locales at `id`. Its evidence
  records `failureCode: cancelled`: the Indonesian site configuration loaded,
  but translation did not start. This coincided with a focus change while the
  native game was running. The runtime now keeps an all-locale batch active on
  `visibilitychange`, ignores the translation shortcut during the batch, and
  uses a bounded timer when backgrounded Chromium suspends animation frames.
  Browser regression simulates focus loss before `id` and completes 31/31;
  live recapture and visual review are pending. The partial batch is preserved.
- The translator build now uses the official TiTS public 0.9.165 macOS app icon
  for both macOS and Windows. The exact `icon.icns` was extracted from the
  checksum-verified official archive; its 512 px image supplies the Windows
  icon. The full suite, app-only macOS build, macOS code-signature verification,
  and unpacked Windows build passed on 2026-09-24. No game executable or other
  game payload is bundled.
- The earlier measured 2026-09-23 model-usage snapshot through 16:16:16 UTC
  remains in `data/model-usage-2026-09-23.json`. The complete release-build
  measurement through 20:31:56 UTC is in `docs/MODEL_USAGE_AUDIT.md` and
  `data/model-usage-2026-09-24.json`: 178,631,742 tokens in 16 nonoverlapping
  records. The VN Revival CLI applied and then read back these exact records.
- Screenshot batching now requires a per-installation `.enable-screenshot-batches`
  marker in the local service data directory. Without it, the batch controls
  remain hidden and screenshot helper routes reject requests. The marker is
  intentionally not packaged; this is an accidental-use guard, not hardware
  binding or an authentication mechanism. The marker is enabled on this Mac;
  the full test suite and app-only signed macOS build passed on 2026-09-24.
- Context-aware request handling now supplies each OpenAI-compatible translation
  request with UI role, semantic location, and bounded nearby visible source
  text as untrusted user data. The system instruction explicitly translates
  only the source field, disambiguates by location, and avoids forcing glossary
  mappings onto unrelated senses. The TiTS adapter identifies the main-menu
  `Credits` control as staff acknowledgments; short controls use location-aware
  cache keys, including with Google. Google's text-only endpoint receives no
  separate context field. The full suite and signed app-only macOS build passed
  on 2026-09-24; live game recapture/editorial review is pending.
- The bundled AI prompt no longer includes a worked `Credits` answer. It now
  directs sense selection from context and handles insufficient evidence
  without inventing a meaning. TiTS supplies a general main-menu location hint
  instead of label-specific answer text, and the appended glossary instruction
  applies mappings only to matching senses. Existing installations migrate the
  exact previous bundled default while preserving user-authored prompts.
  Automated checks cover the prompt and request context; live translation
  quality remains unverified.
- The TiTS manifest now adds a short parody/sci-fi/NSFW setting to the default
  AI system prompt, including site-provided locale defaults. It explicitly
  preserves serious scenes and avoids inventing humor or sexual details.
  User-authored custom prompts remain unchanged. Browser smoke verifies both
  bundled and site-default prompt assembly; live translation review is pending.
- On 2026-09-24, four completed numbered capture batches (1–4) supplied 124
  PNGs across the 31 canonical locales. The VN Revival screenshot CLI dry-run
  initially planned 124 additions, but apply rejected source English as an
  official-only locale and rolled back. The revised 30-locale set of 120 PNGs
  was uploaded to the existing `trials-in-tainted-space` production card through
  `game screenshots sync`; apply reported success and page-cache invalidation.
  A fresh dry-run verified 0 additions, 0 replacements, and 120 identical
  skips. English source captures remain local. Game publication, visibility,
  app deployment, and editorial quality status were not changed by this upload.
- On 2026-09-24, the current `0.1.4` macOS and Windows archives were added to
  the existing published, visible VN Revival TiTS card. A fresh `game mod-file
  sync --dry-run` reported `SKIP` with matching SHA-256 for both platforms.
  The card's previously empty `localization.releaseVersion` was set to `0.1.4`
  through `game edit`, which also generated its initial-testing changelog row;
  a second dry-run reported no content changes. The private GitHub project URL
  and final measured Model usage gates were applied and read back before the
  archive upload. No site deployment was performed. The broad `content audit`
  could not run because the running site lacks the `social-posts` collection;
  platform-specific upload/read-back checks succeeded independently.

| Locale | Phase | Glossary | Editorial | Fonts | Textures | Build | Runtime | Visual | Release | Blocker / next action |
|---|---|---|---|---|---|---|---|---|---|---|
| en | source mode | source 188 | needs-review | not-applicable | not-applicable | passed | passed | not-run | not-run | Expand runtime coverage beyond launch and panel injection |
| ar | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| bg | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| cs | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| de | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| el | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| es | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| es-419 | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| fa | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| fil | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| fr | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| he | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| hi | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| hu | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| id | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| it | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| ja | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| ko | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| nl | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| pl | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| pt-BR | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| ro | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| ru | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | passed | passed | not-run | Main menu passed on Windows; expand story, tooltip, and combat coverage |
| sr | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| sw | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| th | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| tr | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| uk | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| vi | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| zh | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |
| zh-TW | real-time | 188/188 | needs-review | not-applicable | not-applicable | passed | not-run | not-run | not-run | Same shared app gate |

This checkpoint records the authorized macOS and Windows runtime work above.
Further source-app mutation, broader visual QA, publication, upload, and
deployment are not authorized by this checkpoint.

## Offline panel regressions, 2026-12-19

Local source after TiTS 0.1.5 (43db452), targeting Windows and macOS. The shared panel follows CoC2 at 7795dff. The existing locale catalog and game adapter are unchanged. Diagnostic JS bundle SHA-256 `82a1ba557fab500baf134c965fbe889dbe3d43d0df620efc1151ec636a805b87`.

The CoC2 repository's `tests/panel-interactions.cjs` accepts this game's generated JS bundle as an argument. Run it with Node, Playwright and an isolated Chromium executable in `VNREVIVAL_CHROME`. A fresh page intercepts helper requests. No provider credentials or live responses are required.

- PASS — Hold model discovery, change selection and release the reply. The displayed, persisted and requested models agree. Other settings remain enabled. Changing endpoint or provider discards stale responses.
- PASS — Invalid custom addresses with credentials, query strings, fragments, remote HTTP and traversal leave the prior valid address in storage. The editor shortcut is ignored and the same shortcut outside it sends the selected model.
- PASS — In a second isolated run, switched through all presets, submitted a masked dummy key once, checked local storage, reopened saved Unicode prompt and glossary settings, and restored an out-of-bounds legacy position. A legacy address containing a query was cleared on reload.
- PASS — Help dispatch remains available during refresh. Dragging the expanded panel and resizing from 1280×720 to 680×460 and 640×480 keeps the panel reachable. Collapse and reopen work.
- PASS — Manual model entry uses an inline field. Enter or leaving the field saves the ID. Escape discards it. Choosing the empty option keeps the existing ID.
- FAIL — At 1280×720 the existing compactGooglePanel test expects less than 400 px. The default panel in headless Chromium measured 484 px both before and after the change. This is viewport-dependent and separate from the resize regression.

The complete test-tits.sh --quiet suite passed under the default browser settings after earlier startup timeouts.

No public archive was created or replaced. Full native launcher and gameplay verification on each target, live providers, real vaults, visual inspection and final external navigation remain open.
