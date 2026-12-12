# Changelog

All notable changes to this project are documented in this file.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and the project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Security

- Updated Pipecat to 1.18.0 to support Pillow 13.0.0. The Python lockfile also includes security
  fixes for certifi, dnspython and the OpenTelemetry API.

### Fixed

- With meeting access on, stopping the server right after a browser disconnected could fail with
  "Application shutdown failed" and skip the rest of shutdown, leaving the database unclosed. A
  connection that fails to close is now logged and shutdown continues.
- A new slide that the browser uploads only as its periodic screenshot gets its own summary again.
  Since `screen.change_threshold` became 0.5, the server reused the previous summary for any
  picture below that threshold; it now reuses a summary only when the picture is practically
  unchanged.
- A device following a live meeting on another device shows "Connected" in the header while its
  event stream is open, instead of "Not connected"; it still says this device is not transcribing.
- A rejected typed question's notice (too long, queue full) goes only to the device that asked;
  devices following the meeting still see notices about the speech and language services.
- Following devices keep their read-only event stream during an interruption and automatically
  receive new captions when the host resumes. Typed questions stay disabled until the host returns;
  a deleted meeting is cleared when the event stream's detail refresh reports it missing ([#21]).
- Dragging over speaker names to select several captions now scrolls the caption list when the
  pointer reaches its top or bottom edge, so the selection can extend to captions that were out of
  view.

### Changed

- A device following a meeting catches up after a dropped connection or a server restart: it
  receives only what it missed when the server still has it, and otherwise the whole meeting again,
  including speaker corrections, screenshots and task progress made while it was away. A device
  that stops reading is disconnected after 15 seconds without slowing the transcription, and each
  open tab counts once in the host's list of watching devices ([#21]).
- A device following a meeting gets captions, speaker corrections, screenshots, tasks and the
  assistant's answers pushed to it as they happen, instead of reloading the captions every three
  seconds ([#21]). The new `GET /api/sessions/{id}/events` route is a server-sent event stream;
  answers to questions typed there stay text only and are never spoken in the room.
- The screen panel under the captions takes about a third less height: the latest screenshot's
  summary sits next to the panel's title, and each thumbnail's time is shown on the thumbnail.
  On a small laptop screen this leaves more room for the captions.
- On a phone the area above the captions takes about 40% less height: the top bar fits on one
  line, the meeting title is smaller with **Keep** and **Export** shown as icons beside it, the
  "running on another device" notice is shorter, and the speakers stay on one line that scrolls
  sideways. In a browser tab the page no longer leaves an empty strip the height of the status bar
  at the top on browsers that report it as a safe area.
- When no text box, menu or tab has focus, `↑` `↓` scroll the captions or the report, and `←` `→`
  pick the previous or next screenshot (framed, with its summary next to the panel's title)
  instead of scrolling the thumbnail strip.

### Fixed

- Explicit requests to hand document preparation to the background agent take priority over an
  immediate meeting summary. The assistant is instructed to confirm delegation only after the
  task is accepted and to check task status before reporting progress. The desktop task panel
  now stays visible when empty, making it clear when no task has been created.
- The assistant distinguishes the running summary from the report generated after the meeting.
  Requests to note a correction no longer instruct the background agent to edit an ungenerated
  report; separately requested document drafts remain delegable.
- `←` and `→` step through an enlarged screenshot again; the dialog had stopped them from reaching
  the page since the client moved to the new components in 0.4.0.

### Added

- Single sign-on: people can log in with their organization account through OpenID Connect
  (authorization code flow with PKCE, any number of providers in `server.oidc`), or be recognized
  from the user-name header of a trusted reverse proxy (`server.proxy_auth`). Who may log in can
  be limited to listed users or groups. The access password keeps working next to it, also while
  the provider is offline, and the login page shows a button per provider ([#24]). With
  `server.meeting_access`, each person who signs in through OpenID Connect gets their own principal
  next to the local accounts, and the provider's `host_users` and `host_groups` decide who may start
  and host meetings; the reverse-proxy header cannot be combined with it.
- Optional meeting access with local accounts ([#22]). With `server.meeting_access = true`, each
  person logs in with an account from `[[server.local_users]]` and sees only the meetings they host
  or were granted; hosts add watchers or other hosts by principal id. It needs no identity provider
  and works offline. Only the recording login can use the assistant's tools; other logins get
  text answers without tools. Meetings recorded before can be assigned to an owner with
  `agentic-meeting access claim` while the server is stopped.
- Hosts can share a meeting through a meeting password or one-time links that expire after
  24 hours by default and at most seven days. People without an account join as guests that can
  only watch that meeting; revoking a share ends their access within a second ([#22]).
- Hosts can see an access log of who opened or exported a meeting, downloaded task files, or
  changed its members and shares ([#22]).
- `agentic-meeting serve` locks its data directory: a second server on the same directory refuses
  to start, and the offline `access` commands refuse to run while a server uses it.
- The meeting page shows **N 条旁听连接** (N following connections) while other devices follow the
  meeting; clicking it lists each connection by platform and browser, such as _iPhone · Safari_, and
  since when it has been watching ([#21]).
- Several meetings can run at the same time on one machine ([#23]). Set
  `session.max_live_meetings` above 1: each live meeting gets its own pipeline, diarization stream
  and realtime LLM slot (`realtime_slot + k`; move `background_slot` out of that range and raise
  `launch.parallel`), and the ASR server is launched with one slot per meeting. When every place is
  taken, starting another meeting is refused with a message saying how many are running; resuming
  a meeting that is already live on another device still works. Speech synthesis
  (`tts.max_concurrent`), screen summaries, the running summary and background tasks take turns
  across meetings. With `server.meeting_access`, hosts record their own meetings side by side and
  a new recording never replaces a meeting its caller does not host. With the default of 1, a new
  meeting still takes over the live one.
- First step towards remembering speakers across meetings ([#25]), off by default. With
  `speaker_memory.backend = "sherpa_onnx"` and a speaker-embedding model, the server cuts short
  clips in which only one person speaks, has a new local speaker service turn each into a
  voiceprint, and stores it with the caption, so speaker corrections and merges carry it along and
  transcript retention removes it. `GET /api/speakers` reports how many seconds each speaker has,
  and `DELETE /api/sessions/{id}/voice` erases a meeting's voiceprints while keeping its
  transcript (hosts only when meeting access is on, recorded in the access log). The service needs `uv sync --extra speaker`, runs on the CPU, listens only on a
  loopback address and is started by `serve --with-services`. Recognizing people in later meetings
  comes in a later release.
- Hosts can remember a speaker's voice as a voice profile ([#25]). With speaker memory on, a
  speaker chip offers **声纹…** (Voice…): after the speaker has said `speaker_memory.min_enroll_secs`
  (20 s by default) in the meeting, the host names a new profile or picks an existing one and must
  confirm that the person agreed. The speaker is linked to the profile and takes its name. The same
  dialog unlinks a speaker and lists every profile to rename or delete; deleting a profile also
  deletes that person's voice clips in every meeting. The new `/api/voice-profiles` and
  `/api/speakers/{idx}/voice-profile` routes exist only while the feature is on; in meeting access
  mode enrolling and unlinking need the host role and are recorded in the access log, and guests
  cannot see profiles.
- Remembered voices are recognized in later meetings ([#25]). Once a speaker has said
  `speaker_memory.min_match_secs` (10 s by default), the server compares them with the voice
  profiles and the host sees **可能是 林晓** (Maybe 林晓) next to the speaker. ✓ renames the speaker
  and links the profile, ✗ stops that suggestion for the meeting, and nothing changes without a
  click. `match_threshold` and `match_margin` decide how sure a suggestion must be; with
  `auto_update` a confirmed meeting is added to the profile as a sample. Suggestions go only to the
  recording page and to hosts through `GET /api/speaker-suggestions`, never to following devices.
- `speaker_memory.store_session_voice = false` keeps a meeting's voiceprints only in memory until
  its recording connection ends ([#25]); profiles still keep their samples. With speaker memory on,
  the recording page now says that voiceprints are being computed, and shows a notice when the
  speaker service stops and when it is back.
- Voice profiles can expire ([#25]): `retention.voice_profiles_days` deletes a profile that long
  after its last enrollment or confirmed suggestion, together with the voice clips of the speakers
  linked to it. With the server stopped, `agentic-meeting voice-profiles list` and
  `voice-profiles delete <id>` show and delete profiles.
- The application image includes the `speaker` extra, and `compose.yaml` has a `speaker` service
  (profile `speaker`, model in `SPEAKER_MODEL`) that runs the speaker service on the host network
  at `127.0.0.1:8084` ([#25]).
- `scripts/calibrate_speaker_threshold.py` measures how a speaker-embedding model scores the same
  person and different people on your own recordings, and suggests a `speaker_memory.match_threshold`
  ([#25]).

### Fixed

- Stopping `agentic-meeting serve` on Windows: `Ctrl+Break` now stops it like `Ctrl+C` instead of
  ending the process before the inference services are stopped, and pressing either key again
  while it is still shutting down quits at once, killing the inference services, where it used to
  do nothing. The last wait in uvicorn's shutdown, which could keep the server at "Shutting down"
  with no way out, now gives up after two seconds. ([#80])
- With `--with-services`, the inference services are now given their grace period to exit after
  `Ctrl+C`; the stop used to be cut off right after sending them the stop signal. ([#80])

[#21]: https://github.com/weizyyy/Agentic-Meeting/issues/21
[#22]: https://github.com/weizyyy/Agentic-Meeting/issues/22
[#23]: https://github.com/weizyyy/Agentic-Meeting/issues/23
[#24]: https://github.com/weizyyy/Agentic-Meeting/issues/24
[#25]: https://github.com/weizyyy/Agentic-Meeting/issues/25
[#80]: https://github.com/weizyyy/Agentic-Meeting/pull/80

## [0.4.0] - 2026-10-14

This release completes the v0.4 milestone: the web client is redesigned on a design system with
light and dark themes, is available in Chinese and English, works on phones and on a shared
meeting-room display, and can be used with a keyboard and a screen reader.

Upgrading from 0.3.0: no configuration change is required, but `screen.change_threshold` now
defaults to 0.5 instead of 0.04, so fewer screenshots count as changed. The task and report tables
each gain two columns for translated failure reasons, added automatically on start. Firefox 128 is
now the oldest supported Firefox. The server's messages keep their Chinese text, so other clients
keep working.

### Added

- The web client is rebuilt on Tailwind CSS 4, shadcn components and
  [Pipecat UI](https://ui.pipecat.ai) ([#58], [#61], [#65], [#66]). A theme menu in the top bar follows the system or picks light or
  dark, and Pipecat's microphone control mutes and unmutes and picks the microphone and speaker.
  The title row has **保留** (Keep) and an **导出** (Export) menu; each caption puts the speaker
  and times on one line above the text, assistant answers are tinted, and **跟随最新** (Follow
  latest) appears while you scroll back. The screen panel sits under the captions, the assistant
  shows its state with Pipecat's voice bars, and task details and enlarged screenshots open in
  dialogs, with **上一张** (Previous) and **下一张** (Next) buttons next to the arrow keys. The
  meeting list slides in from the right, and deleting a meeting asks for confirmation in a dialog
  instead of the browser's own prompt.
- The report is laid out section by section, with the action items as a checklist, instead of as
  plain text. On a wide window a **会议资料** (Meeting materials) card beside it counts the
  utterances, tasks and screenshots and links to the captions and the full archive ([#67]).
- **演示模式** (Presentation mode) in the top bar shows the meeting full screen for a shared
  meeting-room display: dark, with the last three captions in large type and the assistant's state
  and answer. `Esc` returns to the workspace ([#68]).
- The interface is available in Chinese and English. It follows the browser's language by default,
  and the language button in the top bar switches it on the spot without interrupting the meeting;
  dates and numbers follow the chosen language ([#69]). Notices the server sends during a meeting
  (a service is unavailable, a typed message is queued, the meeting is being transcribed), errors
  from server requests (a wrong password, a screenshot that is too large) and the reasons a
  background task or report failed follow it too ([#70], [#71], [#72]). Browser console messages
  and command-line output stay in Chinese.
- On a phone the meeting page splits into **字幕** (Captions), **助理** (Assistant), **任务**
  (Tasks) and **画面** (Screen) tabs, and the top bar shrinks to icons. The page can be added to the
  home screen and opens there without the browser's address bar. Phone browsers cannot share the
  screen, so the share button is left out there ([#73]).
- A device following a meeting without holding the connection, such as a phone, can type questions
  to the assistant. They join the same queue as questions typed on the meeting's own page, and the
  answer appears in the captions. The follower view now also refreshes background tasks ([#74]).
- Recording from a phone keeps the screen on where the browser allows it, and a yellow line under
  the tabs says that locking the phone or switching away can cut off the recording. When the
  system stopped the microphone for a few seconds or more, a notice says for how long. The user
  guide lists what each phone browser can do ([#75]).
- The page works better with a keyboard and screen readers. Text and controls meet the WCAG AA
  contrast ratio in both themes, the caption area shows a focus ring and scrolls with the arrow
  keys, new notices and answers to typed questions are announced, presentation mode hides the page
  behind it from screen readers and the keyboard, and animations are skipped when the system asks
  for reduced motion ([#77]).
- The README shows the redesigned page on a desktop, in presentation mode and on a phone ([#76]).

### Changed

- Firefox 128 is now the oldest supported Firefox (was 114), because the stylesheet uses features
  it added. Chrome, Edge and Safari minimums are unchanged ([#58]).
- The `notice` data-channel message carries a `code` and `params` next to its Chinese `text`, so the
  page can show it in its own language. Error responses from `/api` likewise carry `code` and
  `params` next to `error`. Tasks and reports (`/api/tasks`, the `task` message,
  `/api/sessions/{id}/report`) carry `error_code` and `error_params` next to their failure reason
  `error`, and the database gains the matching columns, added on start. Clients that only read
  `text` or `error` keep working ([#70], [#71], [#72]).
- The microphone level meter and its quiet-input chip in the top bar are replaced by the bars on
  the microphone button. A microphone that stays too quiet is still reported by the server's notice
  ([#58]).
- `screen.change_threshold` defaults to 0.5 (was 0.04), in the built-in default, the example
  configuration and the page's own fallback ([#64]). Only larger changes on a shared screen count
  as a new picture, so the timeline and the assistant's context collect fewer screenshots; set it
  back to 0.04 to keep the old behavior.

### Removed

- The Playwright browser end-to-end tests, their test server and the _Browser end-to-end_ CI job.
  In 14 failed runs they caught one product defect; the other 13 were problems in the tests
  themselves, and the job was the slowest in CI. Server behavior stays covered by `tests/e2e/`
  ([#63]).

[#58]: https://github.com/weizyyy/Agentic-Meeting/pull/58
[#61]: https://github.com/weizyyy/Agentic-Meeting/pull/61
[#63]: https://github.com/weizyyy/Agentic-Meeting/pull/63
[#64]: https://github.com/weizyyy/Agentic-Meeting/pull/64
[#65]: https://github.com/weizyyy/Agentic-Meeting/pull/65
[#66]: https://github.com/weizyyy/Agentic-Meeting/pull/66
[#67]: https://github.com/weizyyy/Agentic-Meeting/pull/67
[#68]: https://github.com/weizyyy/Agentic-Meeting/pull/68
[#69]: https://github.com/weizyyy/Agentic-Meeting/pull/69
[#70]: https://github.com/weizyyy/Agentic-Meeting/pull/70
[#71]: https://github.com/weizyyy/Agentic-Meeting/pull/71
[#72]: https://github.com/weizyyy/Agentic-Meeting/pull/72
[#73]: https://github.com/weizyyy/Agentic-Meeting/pull/73
[#74]: https://github.com/weizyyy/Agentic-Meeting/pull/74
[#75]: https://github.com/weizyyy/Agentic-Meeting/pull/75
[#76]: https://github.com/weizyyy/Agentic-Meeting/pull/76
[#77]: https://github.com/weizyyy/Agentic-Meeting/pull/77

## [0.3.0] - 2026-10-12

This release completes the v0.3 milestone: the web client keeps working across microphone
permission changes, reconnections and screen-sharing interruptions in Chrome, Edge, Firefox and
Safari, and `agentic-meeting check` estimates the GPU memory of the configured local services.

Upgrading from 0.2.1: nothing to change. Configuration, database and containers work as before.

### Added

- `agentic-meeting check` prints a GPU memory estimate: the size of the weight files of every
  service it launches on the GPU, and their total. Context caches and runtime buffers come on top,
  so the figure is a lower bound ([#57]).

### Changed

- The browser end-to-end tests cover a connection that closes unexpectedly, a manual resume after
  automatic retries give up, a meeting taken over by a second page, microphone permission granted
  after a refusal, the assistant's voice blocked by autoplay, and screen captures that arrive after
  the meeting ended ([#55], by [@gad-en1nd]).
- The user guide and README state which desktop browsers have been checked by hand on macOS
  ([#55], [#56]).
- Lowering GPU memory requirements ([#16]) is now a long-term goal outside any release; the roadmap
  lists it under Not scheduled ([#59]).

### Fixed

- Automatic peer replacement keeps the microphone track used by the new peer instead of stopping
  it while closing the old connection. Ending the meeting still releases sender tracks ([#55], by
  [@gad-en1nd]).
- Starting or resuming after microphone permission is restored retries device initialization
  without requiring a page reload ([#55], by [@gad-en1nd]).
- Screen sharing releases streams returned after the meeting ends or disconnects, and repeated
  clicks while the screen picker is open no longer request another capture ([#55], by
  [@gad-en1nd]).

[#16]: https://github.com/weizyyy/Agentic-Meeting/issues/16
[#55]: https://github.com/weizyyy/Agentic-Meeting/pull/55
[#56]: https://github.com/weizyyy/Agentic-Meeting/pull/56
[#57]: https://github.com/weizyyy/Agentic-Meeting/pull/57
[#59]: https://github.com/weizyyy/Agentic-Meeting/pull/59

## [0.2.1] - 2026-10-11

This release adds container images for the application and every inference service, and makes the
web page explain why a browser cannot hold a meeting or play the assistant's voice.

Upgrading from 0.2.0: nothing to change. Configuration, database and the native installation work
as before; the containers are an additional way to run the same system.

### Added

- Container images and a Docker Compose setup for Linux ([#49]): an application image and a speech
  synthesis image in CPU, CUDA and Vulkan variants, with `llama-server` from llama.cpp's own images
  at the pinned build. Each inference service runs in its own container and can be started, moved or
  replaced separately; model weights are mounted from the host and never built into an image.
  Override files add NVIDIA GPUs, Vulkan devices and, opt-in, the code sandbox through the host's
  Docker. The release workflow publishes the images and the sandbox image to GHCR, starting with
  this release (`ghcr.io/weizyyy/agentic-meeting`, `-tts` and `-sandbox`, tagged `0.2.1-cpu`,
  `0.2.1-cuda`, `0.2.1-vulkan` and so on). The images have not yet been run with real models, and
  the Vulkan variant is experimental. See `docs/containers.md`.
- The web page states the supported browsers (Chrome and Edge 111, Firefox 114, Safari 16.4) and
  explains why a browser cannot hold a meeting: too old to run the page, not opened over HTTPS, or
  missing WebRTC, microphone capture or Web Audio. Starting and resuming are blocked in such a
  browser, and past meetings stay readable ([#47]).
- When the browser's autoplay policy blocks the assistant's voice, the page says so and offers a
  button that turns it on, instead of staying silent ([#47]).

### Changed

- The browser end-to-end tests cover cancelling the screen-sharing picker, a screen that fails to
  open and stopping sharing from the browser's own control in Chromium, Firefox and WebKit ([#53]),
  and wait for the server to accept the connection before pushing captions, which removes an
  intermittent failure on slow runners ([#51]).

### Fixed

- Names from `session.members` now show as buttons next to the rename input and the new-speaker
  input, so they can be picked with one click. They used to be offered only as browser
  autocomplete, which hid them while the input still held the current name, and they never loaded
  at all in the first meeting when the page was opened before any meeting existed ([#48]).
- With several background tasks, the task panel no longer squeezes the assistant's answer down to a
  single line: the answer keeps at least four lines, the task panel shrinks first (to about one
  task in a 900-pixel-high window) and scrolls, and a window too short for everything scrolls the
  right column instead of overlapping panels ([#50]).

[#47]: https://github.com/weizyyy/Agentic-Meeting/pull/47
[#48]: https://github.com/weizyyy/Agentic-Meeting/pull/48
[#49]: https://github.com/weizyyy/Agentic-Meeting/pull/49
[#50]: https://github.com/weizyyy/Agentic-Meeting/pull/50
[#51]: https://github.com/weizyyy/Agentic-Meeting/pull/51
[#53]: https://github.com/weizyyy/Agentic-Meeting/pull/53

## [0.2.0] - 2026-10-10

This release makes it safe to let other people reach an instance: an access password, TURN and
deployment guidance, health endpoints and data retention.

Upgrading from 0.1.x: existing configuration files keep working, since every new key is optional and
the new features are off by default, except the transcription notice when a meeting starts
(`session.recording_notice`). The database gains a few columns on the first start; no manual
migration is needed.

Welcome to [@gad-en1nd], who made their first contributions in this release: the health, readiness
and metrics endpoints ([#33]), data retention and complete meeting deletion ([#38]), condition-based
waits in the tests ([#39]) and the browser end-to-end test suite ([#40], merged as [#43]). Thank
you!

### Added

- Optional access password for the web application (`server.password_env`,
  `server.auth_session_days`): a login page, a signed HTTP-only session cookie that lasts 7 days by
  default, logout, CSRF protection for state-changing requests including WebRTC signaling, and a
  limit of 5 failed logins per address in 5 minutes. Login requests larger than 16 KiB are refused
  without being read into memory. Every `/api` endpoint is covered; without a password nothing
  changes. `check` and `serve` warn when the server listens beyond the local machine without a
  password. `scripts/soak.py` logs in when a password is configured. ([#30], [#37])
- TURN servers with credentials in `server.ice_servers`: an entry can be a table with `urls`,
  `username` and `credential_env` (the TURN password stays in the environment). The browser now
  receives the same ICE servers from the new `GET /api/ice` endpoint; before, `server.ice_servers`
  applied to the server side only and the browser connected without any. `check` and `serve` warn
  when TURN is configured without an access password. ([#32])
- A deployment guide (`docs/deployment.md`): Caddy and nginx examples with the headers, upload size
  and streaming the application needs, when and how to use TURN with a coturn example that relays
  only to the meeting server, a checklist before exposing an instance, and troubleshooting. ([#36])
- Anonymous JSON `GET /healthz`, `/readyz` and `/metrics` endpoints for process liveness,
  transcription readiness and basic connection, caption-lag, queue, retained-task and HTTP-service
  gauges. Optional service failures allow degraded readiness; incomplete metrics preserve available
  observations. Responses exclude meeting content and credentials, while numeric gauges expose load.
  English and Chinese guidance explains how to request and interpret them. ([#33], by [@gad-en1nd])
- Optional retention periods (`[retention]`) for transcripts, screenshots, reports and digests, and
  finished task files, each set separately and disabled by default. A meeting marked Keep is exempt
  from automatic cleanup. Deleting a meeting removes its records and files completely and retries
  parts that failed, with a visible pending state. The page shows a fixed transcription indicator
  and a configurable notice when a meeting starts. A data governance guide in English and Chinese
  explains where data goes, which copies survive and what deletion cannot reach. ([#38], by
  [@gad-en1nd])

### Changed

- The automated tests are end-to-end. `uv run pytest` starts the real application with fake
  inference services and drives it over HTTP and WebRTC with a real speech recording; a Playwright
  suite runs the built web client in Chromium, Firefox and WebKit against the real server. Both run
  in CI on every pull request without a GPU, model weights or network access. The earlier unit tests
  were removed. ([#41]; browser suite [#43] and condition-based waits [#39] by [@gad-en1nd])
- A pinned repository-wide Prettier formatter for client code, JSON, YAML and Markdown, with shared
  configuration, `npm run format` / `npm run format:check`, pre-commit and CI checks. ([#31])
- CI runs only the jobs that the changed files can affect: Python tests for server code, tests and
  scripts, the client build for the web client, browser end-to-end tests for either side of the
  meeting page. A documentation-only change runs only the Prettier check. ([#45])
- `SECURITY.md` lists the supported versions and covers the anonymous health endpoints, TURN
  credentials, the deployment checklist and the limits of deletion.

### Fixed

- On a slow or busy machine, a meeting connection could stay stuck without the page ever receiving
  its session, and the first words after connecting could be held back until the assistant
  answered only the start of a question. Loading the voice activity and turn-detection models
  blocked the server for a few seconds while the connection was being set up, and their first
  inference delayed the start of the audio. Both now happen in a worker thread before the meeting
  starts. ([#46])
- `/readyz` no longer briefly reports `not_ready` with a storage `timeout` while service probes
  refresh. Each probe used to reload the CA certificates on the event loop, which on slower machines
  stalled it past the 0.5-second storage budget; the certificates are now loaded once per process.
  ([#44])
- A single `Ctrl+C` during a meeting now stops `agentic-meeting serve` (and then the inference
  services started with `--with-services`). Previously the server waited for the meeting to end,
  which only happened on a second `Ctrl+C`. ([#42])
- The web client no longer depends on `c.daily.co`. The Pipecat SDK's default media manager
  downloaded a script from that host and sent error reports to `sentry.io` when a meeting started,
  so browsers without access to it could not connect at all. The page now uses the SDK's
  `WavMediaManager`, which makes no requests of its own, and switches the connection to the new
  microphone track itself when the system default microphone changes. ([#35])

[#30]: https://github.com/weizyyy/Agentic-Meeting/pull/30
[#31]: https://github.com/weizyyy/Agentic-Meeting/pull/31
[#32]: https://github.com/weizyyy/Agentic-Meeting/pull/32
[#33]: https://github.com/weizyyy/Agentic-Meeting/pull/33
[#35]: https://github.com/weizyyy/Agentic-Meeting/pull/35
[#36]: https://github.com/weizyyy/Agentic-Meeting/pull/36
[#37]: https://github.com/weizyyy/Agentic-Meeting/pull/37
[#38]: https://github.com/weizyyy/Agentic-Meeting/pull/38
[#39]: https://github.com/weizyyy/Agentic-Meeting/pull/39
[#40]: https://github.com/weizyyy/Agentic-Meeting/pull/40
[#41]: https://github.com/weizyyy/Agentic-Meeting/pull/41
[#42]: https://github.com/weizyyy/Agentic-Meeting/pull/42
[#43]: https://github.com/weizyyy/Agentic-Meeting/pull/43
[#44]: https://github.com/weizyyy/Agentic-Meeting/pull/44
[#45]: https://github.com/weizyyy/Agentic-Meeting/pull/45
[#46]: https://github.com/weizyyy/Agentic-Meeting/pull/46
[@gad-en1nd]: https://github.com/gad-en1nd

## [0.1.1] - 2026-10-09

### Added

- Support for Python 3.13 and 3.14. The locked versions of existing dependencies are unchanged;
  `audioop-lts` is added for these interpreters. CI tests all three versions on Windows and Linux.
- A roadmap (`ROADMAP.md`) with milestones and issues on GitHub.
- Optional pre-commit hooks that mirror the CI lint and format checks.

### Changed

- The artifact download endpoint also verifies that the task directory lies inside the data
  directory, in addition to the existing check that the file lies inside the task directory.
- Documentation: a single 12 GB graphics card is documented as the minimum for the local speech
  models (ASR at Q8 and the 0.6B speech synthesis model use slightly more than 10 GB together with
  the other local services). The earlier figure of about 6.5 GB was the sum of services measured
  one at a time.
- The README states what the project is for, that it is under heavy development, and that it has
  no sign-in yet.
- The code of conduct is now the full text of Contributor Covenant 3.0, in English and Chinese.

## [0.1.0] - 2026-10-09

First public release.

### Added

- **Transcription** — streaming ASR through `llama-server`, speaker diarization through
  NeMo-Speech.cpp, automatic input gain, merging of adjacent segments into readable captions, and
  storage in SQLite with keyword (FTS5) and semantic (sqlite-vec) search.
- **Assistant** — wake-word activation with configurable aliases, spoken and text answers,
  barge-in, typed questions answered in text only, and tools for recall, running summaries and
  reading the shared screen, including earlier screenshots.
- **Realtime LLM access modes** — a llama.cpp deployment with dedicated slots and cache warm-up, or
  any OpenAI-compatible chat completions endpoint.
- **Screen timeline** — change-triggered screenshots, per-picture summaries, and optional
  attachment of original screenshots to work done by the agent model.
- **Background agent** — task delegation with progress reporting and cancellation, built on the
  OpenAI Agents SDK with MCP servers and a Docker sandbox.
- **Sessions** — resume after disconnects, device changes and server restarts; read-only viewing
  from other devices; speaker renaming, merging and per-caption reassignment.
- **After the meeting** — structured reports and export to Markdown, JSON and ZIP.
- **Operations** — `agentic-meeting check`, `services up/status` and `serve`; supervised inference
  services that are terminated with the parent process; notices in the UI when a service is degraded.
- **Tooling** — `scripts/soak.py` (headless end-to-end replay), `scripts/eval_realtime_model.py`
  (tool-selection and latency checks for candidate models) and `scripts/mic_check.py`.

### Known limitations

- End-to-end verification has been done on Windows 11 only. On Linux the unit-test suite passes;
  macOS is untested.
- The longest continuous run tested is 54 minutes.
- The web UI, prompts and CLI messages are available in Chinese only.

[Unreleased]: https://github.com/weizyyy/Agentic-Meeting/compare/v0.4.0...HEAD
[0.4.0]: https://github.com/weizyyy/Agentic-Meeting/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/weizyyy/Agentic-Meeting/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/weizyyy/Agentic-Meeting/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/weizyyy/Agentic-Meeting/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/weizyyy/Agentic-Meeting/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/weizyyy/Agentic-Meeting/releases/tag/v0.1.0
