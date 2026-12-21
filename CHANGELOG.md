# Changelog

All notable changes to hermes-agent-squads. The builder's update watcher reads this file
(`scripts/watch_upstream.py`); keep entries short and dated.

## 2.37.7 - 2026-12-21

### Fixed

- `project_sync.py`: a worker that already holds the project folder under its own slug (Hermes now lists it as
  `<slug>-<worker>`) counts as synced and is noted once. The `<squad>-projects` cron tried `project create` in every
  worker again and exited 1 on "folder already belongs to project".

## 2.37.6 - 2026-12-10

### Fixed

- `watch_upstream.py`: a mapped docs page Hermes renamed from `.md` to `.mdx` (`user-guide/configuration`,
  `features/tool-gateway`) is read from its new name, so its changes still wake the digest.

## 2.37.5 - 2026-12-09

### Fixed

- `watch_upstream.py`: the docs signal reads Hermes' new docs root (`apps/docs/content/en`) and falls back to
  `website/docs`. Since Hermes moved its docs, `git archive <ref> website/docs` failed and no docs change woke the
  digest.

## 2.37.4 - 2026-11-03

### Fixed

- squad-hub 2.1.6: "Remove worktree" takes the lane out of the Squads pane. It archives the worktree's chats (a chat
  whose folder is gone kept the lane listed), and a worktree git no longer knows ("is not a working tree") counts as
  removed instead of failing on every click. Git's refusal for local changes still keeps the worktree and its chats.

## 2.37.3 - 2026-11-03

### Fixed

- squad-hub-plus 1.0.3 is on by default in every window: `squadctl apply` writes its desktop half straight to
  `desktop-plugins/squad-hub-plus/`, unstamped, and keeps none in a bot's `plugins/`. Desktop stamped the copy it made
  as a package half, which loads off until a switch is flipped, so the Squads pane's worktrees, folder picker and
  floating sides did nothing on a fresh install. An explicit off in Capabilities > Plugins stays off.

## 2.37.2 - 2026-11-03

### Fixed

- squad-hub 2.1.5, squad-hub-plus 1.0.2: "New worktree…" in the Squads pane creates the worktree and opens its first
  chat in it, like Desktop's own button. With Squads Hub Plus off, nothing is created: an error says so and opens its
  switch, with the `git worktree add` command as detail. The clipboard is no longer overwritten with that command.

## 2.37.1 - 2026-11-03

### Fixed

- web 3.9.3: the versions gate (`tools/quality/fresh.mjs`) passes Biome 2.6, whose new `noNull` rule failed every
  new Next.js and TanStack base on the squad's own file. Astro bases still stop at `astro add tailwind` while the
  newest Tailwind is younger than the 3-day release age (`astro add` asks for it regardless).

## 2.37.0 - 2026-11-03

### Added

- shared browser on Linux: `scripts/hpy shared_browser.py install|start|stop|uninstall|login` runs the browser as a
  `systemctl --user` service (no sudo), keeps the visible/headless choice and imports only the display variables a
  visible window needs; macOS keeps launchd. The profile probe now matches the profile path literally. Contributed
  by @oliveralerubio (#26).

## 2.36.3 - 2026-11-03

### Fixed

- squadctl: a `bundled:` keep is found after Hermes 0.22.6 moved it to `optional-skills` (design-md,
  hermes-agent-skill-authoring) or folded it into another skill (docx into microsoft-office). `plan --self` and
  `plan web|jobs` failed with "bundled skill not found" on that Hermes.

## 2.36.2 - 2026-11-03

### Fixed

- squadctl: a plain `apply <squad>` now updates an optional bot that is already installed. It skipped it unless
  `--with` named it again, so after every squad update the bot drifted (`status` showed jobs-inbox drift 1).
  `--with` is still the only way to install one.
- squadctl: running a skill's script no longer counts as drift. The skill hash included `__pycache__`, so a gate
  script run in a bot's copy (or in the repo) showed that bot as drifted until the next apply.

## 2.36.1 - 2026-11-03

### Fixed

- jobs 4.18.1: a region in `hiring_countries` resolves. `hiring_countries: [LATAM]` on a LATAM-wide posting was read
  as "not ISO country codes" and FLAGged location and eligibility for a candidate in Colombia, so every such posting
  asked the owner; the same scope as `remote_region:latam` alone passed. Each entry is now an assigned ISO code or a
  region name of the region table (folded: `latam`, `Latin America`, `latinoamérica`), a mixed list is the union,
  and anything else (`XYZ`, `Remote`, a state, `XX`) stays FLAG.

## 2.36.0 - 2026-11-02

### Fixed

- jobs 4.18.0: one employer posting is one opening. Blacksmith Agency lists one Ashby posting under about six LinkedIn
  city titles; each title got its own key, so a second title of an already applied posting passed every gate and
  reached review. The canonical employer URL (`job_key.py --employer-url`, from the `apply_url` link_check calls an
  ATS or employer site) is now a dedupe key: `seen_state.py add` turns a second listing into an alias of the first
  entry (status kept, a history line on its opening), `candidates` never selects a re-listing or a posting a
  tracker row holds, `apply_link.py` discards a re-listing as soon as its employer posting is set, and
  `score_analysis.py check` and the submit gate refuse it. A link with no resolved employer URL keeps its portal key.

## 2.35.5 - 2026-10-30

### Fixed

- squad-hub 2.1.4: card lines in a chat read "Card not found" in a Desktop window on the `default` profile. That
  profile does not load squad-hub's backend, so the gateway answered 404 "Plugin not found" for every card. Kanban
  reads now go through a squad bot's profile that loads it, and keep using that one.

## 2.35.4 - 2026-10-29

### Fixed

- squad-hub-plus 1.0.1: Desktop's Kanban plugin stays on in a manager's window. It ships off and closing its tab
  switches it off, so "Kanban board" led to Plugins instead of the board. squad-hub-plus now stores it on at every
  start and after a tab close; other plugins' choices are untouched.

## 2.35.3 - 2026-10-29

### Fixed

- squad-hub 2.1.3: "Kanban board" with Desktop's Kanban plugin off opened the bare Plugins list, so it looked like a
  wrong link. It now opens the Kanban row itself and, once that is switched on, the board that was asked for.

## 2.35.2 - 2026-10-29

### Fixed

- squad-hub 2.1.2: "+" opens the new chat in place, like Desktop's own "New session". It opened a session tab each
  time, so the strip filled with chats nobody closed and Desktop restored them all on the next launch. A just-started
  chat takes its auto-title from `session.title` at once instead of reading "New chat" until the next list refetch.

## 2.35.1 - 2026-10-29

### Fixed

- squad-hub 2.1.1: Desktop chats show in the Squads list again. Hermes 0.22.5 stores a Desktop chat with source
  `gui` or `local` and the surface in `created_source`; the list read `source` alone and dropped every new chat, so
  they appeared only under Sessions. It now reads `created_source` first and accepts `gui`.
- squad-hub-plus: its stylesheet is attached to the page, so floating sides and the title-bar side buttons work
  (#25, by @angyearroyave).

## 2.35.0 - 2026-10-29

### Added

- jobs 4.17.0: Upwork in `optimizing-profiles` as a **paste-kit** platform. Upwork's terms ban scripts acting on an
  account, so the writer never opens upwork.com: it drafts within Upwork's limits, now built into
  `check_profile_copy.py` (title 70, overview 5,000, 20 skills, portfolio title 70 / description 600, each with its
  help page), and `profile_diff.py verify-paste` judges the profile page text the user copies back (a cut overview,
  an old title and a skill named only in prose fail). New card `Mode: PROFILE-VERIFY`.
- `shared_browser.py install --visible` runs the shared service as a normal window on the same profile and loopback
  port, for a site whose bot check refuses a headless browser; only the headless flag changes. `--headless` goes back,
  and a plain `install` (squadctl, auto-update) keeps the owner's choice.

## 2.34.0 - 2026-10-29

### Changed

- Squads Hub 2.1.0 is now **catalog-clean**: the Desktop half uses the plugin SDK only — the gateway's own session,
  project and Kanban doors instead of the app's private bridge, storage and REST namespaces, no selectors on core
  markup, no capture-phase double-click. Every feature the SDK cannot express moved, unchanged, to a new repo-only
  plugin **squad-hub-plus**, which `squadctl apply` installs and enables beside squad-hub on the same managers: the
  floating sides, creating and removing git worktrees, the native folder picker and the Kanban page's board
  preselection. Without it the list still works and a worktree action copies the exact `git worktree …` command.
- The crons pane looks like Bot Mode's Cronjobs pane (same Desktop pieces and Hermes' own words) and its switch
  pauses or resumes a job on its bot. The Squads layout has three columns: the crons are a tab beside the files over
  the terminal, so the chat keeps about 600 px at Desktop's first-launch window.

### Fixed

- Shared browser: closing a run's tabs waits until Chrome has really destroyed them, so the next read never sees a
  tab it just closed (the release gate failed on this now and then).

### Removed

- Hiding the Bots tab and the profile selector, the `.env` double-click and the worktree PR chips: they changed
  Hermes' own window without adding to the squads view. "Env files…" reveals the folder.
- squad-hub reads boards and cards through its own GET-only backend (`dashboard/plugin_api.py`, no tab of its own) on
  `hermes_cli.kanban_db`, because the SDK has no door to another plugin's REST.

## 2.33.1 - 2026-10-29

### Fixed

- Web 3.9.2: web-qa's chrome-devtools MCP runs headless and isolated, pinned to 1.12.0; it no longer opens a visible
  Chrome on the owner's desktop.
- `squadctl apply` re-adds an MCP server whose command or args changed in the manifest (`mcp update <name>`); an
  installed server used to keep its old launch line forever.
- The shared-browser sweep also stops a real-profile copy browser (`<profile>/browser-profile/<browser>`) whose
  profile turned `browser.use_real_profile` off: Hermes never stops one it did not launch, and a leftover holds the
  owner's browser app until a reboot.

## 2.33.0 - 2026-10-29

### Changed

- Squads Hub 2.0. The timeline is gone: every board link (the manager's menu and chip, cards, the palette) opens
  Desktop's own Kanban page on that squad's board. A **Crons** pane right of the files lists the scheduled jobs of the
  squad in view: name, the bot that runs it, what it does, its schedule in words, next run and a failed last run.
- Managers get Nous's official Advanced Delegation plugin on Hermes 0.22.5+, with a profile route to each bot of
  their squad; the delegation mode stays the user's (`/delegation profiles`).
- `auto_update.py` says when a release needs a newer Hermes, before touching any bot, and asks to restart Desktop
  (and turn the plugin on the first time) when Squads Hub changed.

### Fixed

- Squads Hub: the terminal in the floating right side takes typing (Desktop's terminal overlay sat under the lifted
  pane host); a chat of another bot opened as a tab no longer stays pending; a manager's chip and its menu count the
  same cards; "Clean up…" on a bot reaches its chats outside any project.

## 2.32.0 - 2026-10-28

### Changed

- The shared browser blocks no site. Its service no longer maps Gmail, Drive, Docs, Gemini, AI Studio and other
  Google apps to `~NOTFOUND`, so a bot can use Gemini there; `status` drops the blocked-host lists and the proxy
  warning. jobs 4.16.0: scout, writer and applier clear their `website_blocklist`.

## 2.31.0 - 2026-10-28

### Added

- jobs 4.15.0: the review teaches the writer. A defect the reviewer corrects in a second opening becomes a line in
  `<P>/writing-lessons.md` (`jobs-contract/scripts/lessons.py add`: one line, de-duplicated by wording, at most 25,
  no contact data or confidential term), and the writer reads it before every draft. Lessons used to live only in the
  reviewer's memory, so the writer repeated the same defects and every review corrected them again.

## 2.30.1 - 2026-10-28

### Fixed

- jobs 4.14.1: the eligibility gate no longer reads "citizenship", "nationality" or "residency" in an equal-opportunity
  or anti-discrimination statement as a requirement (`score_analysis.py` `EEO_RE`). A remote LATAM posting whose only
  such word was its EEO boilerplate asked a Colombian citizen whether he was eligible. A clause that still states a
  requirement ("and US citizenship is required") keeps its verdict.

## 2.30.0 - 2026-10-28

### Added

- jobs 4.14.0: scheduled mail check. `jobs-followups` runs Mon-Sat at 9:00 and 17:00 with `followup_gate.py
  --check-mail`, which files a jobs-inbox card every slot (key `jobs:inbox:<project>:<date>T<HH>`, `since` yesterday),
  not only when a follow-up is due; a jobs-inbox without connected mail gets none and one line says so. jobs-inbox
  files no manager card when it finds nothing new, so a quiet check sends nothing.

## 2.29.0 - 2026-10-28

### Fixed

- jobs 4.13.0: jobs-inbox reads job mail over IMAP (`triaging-inbox/scripts/mail.py`), read-only (EXAMINE, BODY.PEEK,
  All Mail, the user's own mail left out), with a Google app password stored in the macOS Keychain. The squad relied on
  a Gmail connector that Nous Portal's connector catalog does not have, so `hermes connectors connect gmail` could
  never work. The user connects mail by telling the manager "connect my mail": two macOS dialogs, no terminal
  (`leading-job-search/references/connecting-mail.md`). `code_wait.py` checks the IMAP login instead of a connector
  account; jobs-inbox drops the `connections` toolset.

## 2.28.2 - 2026-10-28

### Changed

- web 3.9.1: a vulnerable dependency moves to its newest release at least 3 days old, even across a major,
  instead of the lowest patch. Before a card closes, each major `security_fix.py` reports under `majors` is reviewed
  against its release notes and migration guide: breaking changes are fixed, and useful new features are noted.

## 2.28.1 - 2026-10-28

### Fixed

- model_advisor: a squad installed with an owner overlay (`local/squads/<key>/squad.yaml`) is advised on the repo
  manifest with the overlay merged over it, as squadctl reads it; it no longer read the overlay alone and stopped on
  `KeyError: 'lane'`.

## 2.28.0 - 2026-10-28

### Changed

- web 3.9.0: every new site starts on a stricter base, because AI-written code needs hard limits. Biome turns every
  rule of every group into an error. A new oxlint layer runs all categories, type-aware. ESLint now runs every
  SonarJS rule. jscpd flags 3-line clones, knip runs every rule, and logic is 100 % covered. Renders are never
  tested, and `useMemo`/`useCallback`/`memo` are banned (the React Compiler memoizes). dependency-cruiser enforces
  Atomic Design levels. A per-file ratchet allows zero findings and zero comments in a new file, and a repo-wide
  regression baseline means an adopted repo's debt never grows. The only exceptions, each with its reason, are in
  `site-contract/references/rule-exceptions.md`.

## 2.27.1 - 2026-10-28

### Fixed

- squadctl: a fallback row's `reasoning` can map the bot's primary model to an effort (`{<model>: max, default:
  high}`). A bot whose primary is the fallback model no longer gets a `reasoning_overrides` entry that silently
  replaced its own effort.
- squadctl: a models file's `retries:` sets `agent.api_max_retries` on every bot, so a dropped connection gets
  more tries on the primary before the fallback chain (or, with `fallback: []`, the pause) takes over; the value
  is kept in `local/installed.yaml`.

## 2.27.0 - 2026-10-28

### Added

- Builder maintainer mode: `watch_upstream.py --docs-ref origin/main` digests Hermes docs changes on `main` before they
  ship in a release. A maintainer turns it on in the builder overlay (`cron.builder-watch.args`).
- Upstream changes become proposals: digest items carry `status: open | applied | declined`, the builder offers open
  ones at the start of a chat, and the digest reply names the installed squad each change touches.
- squad-hub 1.5.0: Desktop's own Kanban sidebar row shows again (prefs saved by 1.3-1.4 bring it back once), and on a
  Hermes with the card badge slot a card that waits on you wears a red "Needs you" badge on the official board.

### Fixed

- Ready for Hermes config v52 (after 0.22.5): squadctl installs the managed Chromium with post-setup key `chromium`
  and falls back to `agent_browser` on older Hermes; before, every browsing bot would have ended without a browser.
- `builder-update` prunes automatic backups under `local/backups/` older than 14 days (newest 3 of each kind stay;
  hand exports are never touched), so every builder stops growing with each update.
- hermes-platform references: Warm Bot Backends is gone (one gateway serves every bot); `browser_exec` needs the
  `terminal` toolset; config v52 browser keys; gateway-run group chats and `hosted_rooms`.

## 2.26.8 - 2026-10-28

### Fixed

- squad-hub 1.4.6: a floating side can be resized again. It left the flow, so Desktop's sash moved a track the side
  no longer read; each shown side now has its own grip on its inner edge (double-click resets it), the width is kept
  across restarts and a docked side's room in the row follows it.
- squad-hub: a plain click on a chat in the list opens it where you are, like Desktop's own list, instead of stacking
  a new tab every time; ⌘/Ctrl-click or the row menu opens a new tab.

## 2.26.7 - 2026-10-28

### Fixed

- squad-hub 1.4.5: Desktop's side buttons (and ⌘B, ⌘J) dock a floating side: the chat narrows smoothly to make room
  instead of the side floating over it, and the docked side stays docked across restarts until the same button
  releases it to float and auto-hide again.

## 2.26.6 - 2026-10-27

### Fixed

- jobs 4.12.2: residence wording that names a region holding the candidate's country ("based in Europe or Latin
  America" for a candidate in Colombia) passes the eligibility gate instead of asking the owner.
- jobs: an employer's regional Teamtailor board (`<board>.na.teamtailor.com`) is an official ATS link; an unknown
  second label is still refused.
- jobs: the filter and the manager read meaning, not keywords: a role that offers remote as an option is remote, and a
  worker question a stated rule already answers is settled by the manager, not asked.
- Messaging channels carry less noise: a card-finished wake that needs nothing from the owner stays silent, replies
  use a short Discord format, questions with likely answers use buttons (`clarify`), a filed search posts nothing,
  and application notices open with a bold title and a link without a preview card.

## 2.26.5 - 2026-10-27

### Fixed

- Every bot's base SOUL says that every message to the user, progress notes included, is in the language of the
  user's last message, even when tools answer in English. Before, the rule sat once at the end of each role and bots
  slipped into English in their notes between tool calls.

## 2.26.4 - 2026-10-27

### Fixed

- jobs 4.12.1: a remote opening that hires only in countries where the user cannot work is rejected. The location gate
  passed every `remote_region:<x>` and the eligibility gate read a single country, so a posting hiring in Ukraine and
  14 EU countries passed both (eligibility as `eligibility_unverified`) for a candidate in Colombia and reached
  auto-apply. One helper now turns the scope into countries for both gates: opening.md `hiring_countries` (new, ISO
  codes, wins over `work_mode`), else `remote_country:<CC>`, else a region table (EU, EEA, Europe, EMEA, LATAM, North
  America, US-Canada, Americas, APAC; worldwide is no restriction). No workable country: location FAIL
  (`remote only in <list>, not in your countries`) and eligibility FAIL. A region the table does not hold, or a
  non-ISO list entry: FLAG on both, never PASS. The scout and the analyst record `hiring_countries`.
- Tests: the start-search silence test no longer fails when the suite runs during the noon report hour.

## 2.26.3 - 2026-10-27

### Fixed

- squad-hub 1.4.4: the width you drag between the chat and a preview stays. With floating sides on, the plugin forced
  the chat to fill the row, so every drag snapped back to the default split; it now fills the row only when no other
  column shows.

## 2.26.2 - 2026-10-26

### Fixed

- squad-hub 1.4.3:
  - Previews no longer come back on their own. Entering a chat that had shown a preview dispatched a `preview.open`
    700 ms later. Desktop keeps a chat's preview tabs in the rail of the profile on screen when they were opened, so a
    chat entered again could find its tab in a rail that is not in view; the restore then added a new tab to the rail
    in view on every visit, which looked like the bot opening the preview again. A preview now reopens only on your
    click (the status-bar chip, a chat's menu, the palette command or the shortcut); one you closed stays closed.
  - A chat compressed into a new session id keeps its remembered previews.
  - A preview a chat's turn opens is filed under that chat even while Desktop is moving focus to another one: the
    focused chat pair read in between no longer overwrites what `session.info` said.
  - Clean up no longer offers a worktree whose status could not be read (it read as "no changes, nothing to push").
  - The Desktop-cards setting is asked of a bot that cannot take it once every ten minutes instead of at every refresh of
    the list, and switching the plugin off and on again quickly leaves it on.
  - Switching the plugin off leaves no timer behind, and switching it back on starts from a clean state (the layout the
    plugin noted before no longer reads as a layout you just picked).
  - Lighter: the layout, Squads-layout and floating-side polls pause while the window is hidden, the stored layout is
    parsed only when it changes, a row re-renders only for its own fold state and its own previews, the trees are built
    once per snapshot for the list, the counter, the intros and the shortcuts, the timeline bars are not rebuilt on
    hover, and timeouts clear their timers. Unused icons and strings are gone.
- The squad-hub agent half checks card ids and board names against the whole string (a board name ending in a line
  break passed and split the card line) and sees `hermes kanban --board=<slug> create`.
- Tests: squad-hub's Desktop half now runs through its real `register()` against a fake Desktop host
  (`tests/test_squad_hub_host.py`); the textual checks and the tests that held the preview restore as the spec are gone.

## 2.26.1 - 2026-10-26

### Fixed

- squad-hub 1.4.2: floating sides work in a layout whose chat zone hides its tab strip or fronts a chat tab (they never
  started there), and the right side opens over a preview, which swallowed the pointer at that edge. A side that does
  not float keeps Desktop's own title-bar toggle instead of a dead button.
- squad-hub 1.4.2: opening a chat clears its "unread" mark whichever bot owns it and however it came to the front
  (Desktop cleared it only for the window's own bot, so the status bar kept counting it); an unread mark older than 3
  days no longer counts.
- squad-hub 1.4.2: Desktop's profile selector and the Bots tab are visible again (1.3.0 hid them by default; hiding
  them stays a setting).
- squad-hub 1.4.2: a manager's row says what its board holds ("3 waiting on you", "8 waiting on you · seen") and a click lists those
  cards, each one click from its question; it was a bare number that opened the timeline.
- squad-hub 1.4.2: a chat brought to the front that the list does not know yet refreshes the list at once; Clean up
  names why a step failed (git refuses a worktree with untracked files).

## 2.26.0 - 2026-10-26

### Changed

- jobs 4.12.0: a platform the reviewed list does not name no longer stops an application. `link_check.py` gives it the
  new verdict `new_platform` (an employer's own careers site, an ATS not listed yet, with no sign of fraud): it is
  applied to like any ATS and the report names the platform. Only a sign of fraud stops it (`unverified`: look-alike
  of a listed brand, including one that embeds a whole listed domain, shortener, form or chat link, hidden or raw-IP
  host, bare apex). `official_hosts.json` records known platforms; it is no longer a gate. echojobs.io is listed as an
  aggregator, so its pages stay kit only.

## 2.25.1 - 2026-10-26

### Changed

- squad-hub 1.4.1: Clean up works on 2 days: chats unused for 2 days are archived, and worktrees unused for 2 days
  (with nothing to lose) are ticked for removal, which frees their disk space and keeps their branch.

### Fixed

- `squadctl upgrade` refreshes the files of a plugin this repo ships (squad-hub, shared-browser-tabs) inside a private
  bot the repo does not install, when that bot already carries it; its config and everything else stay untouched.
  Before, such a copy stayed on the version first copied.
- jobs 4.11.2: Dover (`app.dover.com/apply/<company>/<id>`) is a listed ATS. Unlisted, a verified Dover requisition was
  refused as the employer link and the reviewer blocked an application that passed every lens.

## 2.25.0 - 2026-10-26

### Added

- squad-hub 1.4.0:
  - **Clean up** in a project's menu: lists worktrees with nothing to lose (clean, pushed, no pending chat, no open PR;
    ticked when the PR is merged or closed) and idle chats older than a week, each ticked or not by what is safe, then
    archives the chats and removes the worktrees in one click. Nothing is deleted; a removed worktree keeps its branch.
  - Capabilities of a bot show a picker with the other bots of its squad, so connectors and skills of a worker are
    reachable from its manager's row.

## 2.24.1 - 2026-10-26

### Fixed

- squad-hub 1.3.1: opening a project no longer keeps its shortcut list on top of the folders, which showed every
  pending chat twice. Shortcuts show only while the project is closed; once open, each chat sits in its own folder,
  and the folders holding a chat that needs you start unfolded.

## 2.24.0 - 2026-10-26

### Changed

- squad-hub 1.3.0, a quieter list:
  - Floating sides are on by default. Saved settings from older versions switch to it once; turning it off afterwards
    sticks.
  - The Squads theme is applied on every bot (Desktop keeps one theme per bot) and comes back after a bot switch; a
    switch in the plugin settings turns that off.
  - A project with more than three folders no longer unfolds in the list: its row opens the project in the list's own
    view, with a back button.
  - A bot without projects lists what needs you plus its three newest chats; the rest fold under "Older chats".
  - A Desktop section holding a single bot (a hand-made bot filed under its company's name) shows that bot on the
    first level, beside the managers, instead of as a one-member group.
  - The bell groups cards by board, newest board first, with a clear button per board.
  - The Kanban sidebar row is hidden by default (squads read their boards in the list, the bell and the timeline).

### Fixed

- `squadctl apply` removes an unstamped, outdated copy of squad-hub's desktop half from `desktop-plugins/`: Desktop took
  it for a hand install and never refreshed it, so the window kept running an old version. Desktop copies the current
  half on its next start.
- jobs 4.11.1: the manager archives a card that a new card replaces, instead of commenting "superseded" on it; the
  blocked old card kept asking the user in the bell and on the manager's row.

## 2.23.0 - 2026-10-26

### Added

- `scripts/test_changed.py` runs only the tests a change since `origin/main` can break, in parallel (`-n auto` with
  pytest-xdist): a script selects the tests that load it and those of every script that imports or runs it, a squad
  file the tests of that squad, a test file itself and the tests importing it, plus the cheap repo-wide checks. A
  shared harness file (`tests/conftest.py`, `tests/fakes/`, `scripts/squadctl.py` and its modules, the schema, the
  base SOUL) or a path no test reaches runs the whole suite. `--list` shows the selection, `--full` runs everything.
- `release.py` gates pytest on that selection, in parallel; `--full` runs the whole suite. The whole suite in parallel
  takes about 6 minutes on 8 cores (20 serially). CI runs the whole suite with `-n auto`.

### Fixed

- squad-hub 1.2.0: coming back to a chat that was showing a preview puts it back on its own when the Desktop lost it
  (switching to another bot's chat drops the page of the one left behind), without a turn of the bot. A preview closed
  before leaving stays closed.
- web 3.8.1: the manager no longer reopens the live view on its own every time the user returns to the chat; that
  turn was the slow, reloading reopen. It opens the tab when the base exists, on request, or when the tab is gone.

## 2.22.0 - 2026-10-26

### Fixed

- jobs 4.11.0, from the second 2026-10-26 end-to-end round:
  - One review round names every instance of a wrong claim: truthfulness draft findings and unanswerable stretches
    carry `claim_terms`, and `aggregate_review.py` lists every sentence of the CV, letter, recruiter message and
    answers that makes the same claim, adding one hard correction for the instances no correction rewrites. The
    writer runs the new `jobs-contract/scripts/claim_sweep.py` on each correction before handing back.
  - A code a form mails after Submit (Greenhouse's 8 characters) goes to jobs-inbox: the new
    `submitting-applications/scripts/code_wait.py` files the `Mode: CODE` card and waits with the form open;
    `extract_code.py` reads letter-and-digit codes; `check_submission.py` refuses a NOT_POSSIBLE that names an
    e-mailed code without `code_request {card, outcome}`.
  - Language dropdowns come from `form_answer.py language` (the highest option not above the declared CEFR level:
    "Limited Working Proficiency" for a B2); the review blocks an ILR label above the declared level in any outward
    file, answers.md notes included.
  - The reviewer passes each lens child the schema `aggregate_review.py --schema <lens>` prints
    (`references/lens-schemas.json`), so Hermes corrects a malformed block inside the child; a lens that still
    breaks the contract blocks as `transient`, not as a question. A missing `claim_terms` is a warning, never a stop.
  - "Working remotely" needs `work_mode: remote` on the current experience in achievements.yaml (new optional key,
    validated): the renderer refuses it as `work_mode_unbacked` and the review blocks it; profile.md `work_mode` is
    the search preference. `extract_code.py` digit codes are whole tokens (never the tail of `ABC12345`).
- squadctl: a bot's `delegation.max_children` sets `delegation.oneshot_max_children`, the delegate_task budget of a
  kanban run (Hermes's one-shot default is 2); the jobs reviewer gets 12 (five lenses plus re-runs).

## 2.21.1 - 2026-10-26

### Fixed

- jobs 4.10.1: adding a skill on LinkedIn was still refused. Once a skill is picked, the add-skill dialog ticks "Follow
  this skill to keep up with relevant content.", and the save guard refuses any box the step did not set. `skill_add`
  now unticks that box (in English or Spanish) and the guard still refuses every other box. The plan also refuses an
  `education_create` row for a school and degree the profile already holds, so re-running a file adds no duplicate.

## 2.21.0 - 2026-10-26

### Fixed

- jobs 4.10.0, from the 2026-10-25 end-to-end round:
  - The submit gate reads the analysis gate list from jobs-contract (`jobs_common.GATE_NAMES`), so the applier needs
    no skill of the scout's; `analyzing-jobs` is off the applier again.
  - `check_submission.py --method` takes the employer ATS name (`ashby`, `greenhouse`, `lever`, ...): it counts as
    `no_login_form` and must be the ATS the apply link is on.
  - The reviewed posting is the apply link: `aggregate_review.py --posting-url` writes the requisition the
    truthfulness lens verified into `apply_url` (through `apply_link.py`) and into the review; APPROVED is refused
    while `apply_url` is an aggregator, a job board or an unknown host. `digest_fields.py` hands the applier the
    review's link, then `apply_url`, never a URL from the opening body (another city's requisition went out).
  - A correction inside text no employer reads (a NOTE TO SELF, headings, anything in `answers.md` outside its
    [FIELD] blocks, `strategy.md`, `kit.md`) is applied in place and never makes a round NOT_APPROVED.
  - `form_questions.py` reads a form's questions from the Greenhouse, Ashby and Lever public job-board APIs before the
    writer drafts; the review refuses a kit that leaves a required free-text question without its [FIELD].
  - `form_answer.py` types salary (posted range midpoint, never below the floor, converted to the form's period) and
    notice period (shortest option of at least the stored days) from `application-data.yaml` `salary_answer` and
    `notice_period_days`; `validate_profile.py` flags prose rules that cannot be typed.
  - `card_key.py` prints a card's idempotency key from the project slug (a path becomes the slug); the writer and
    reviewer run it instead of building the key.
  - `jobs-search` says each day what it decided: the search filed, "no search today" on weekends, "search paused";
    a catch-up rerun of the same slot stays quiet.
  - LinkedIn capture: a one-role company's skills line without its `Skills:` label (`Railway, Cloudflare and +1
    skill`) is read as skills; `parse_profile.py --role-skills` takes each role form's ticked boxes
    (`profile_form.Page.ticked_skills()`), and `profile_diff.py verify` reports a role whose page line hides skills as
    unreadable instead of "field not on the profile".
- `board_watch.py` reports a card the block-loop detector moved to `triage` at once, with its last block reason
  (unblock and promote refuse triage and the auto-decomposer rewrites it), and a card whose worker crashed until the
  dispatcher gave up shows the crash instead of reading as a question.
## 2.20.3 - 2026-10-26

### Fixed

- jobs 4.9.3, from a LinkedIn "review and fill the gaps" run that left three things unapplied:
  - Adding a skill failed on every name: LinkedIn's add-skill form is an open `<dialog>` whose field is an `<input>`
    with no `type` attribute, and the form finder only looked for `input[type="text"]`, so it climbed past the dialog
    and found no form. It now accepts typeless inputs and prefers the open dialog that holds Save.
  - `Page.run` crashed on every text step: their `expect` is the list of accepted texts, and `run` called `.get` on it.
  - The Languages section had no allowed form. `own_profile.py` opens `/details/languages/edit/forms/<new|id>/`,
    `profile_form.py` adds a `language_create` structure row (LinkedIn's own proficiency labels; a level it does not
    offer or a language already listed is refused at plan time), `parse_profile.py` reads `/details/languages/`
    into `languages`, and `profile_diff.py verify` checks the row.
  - A school saved with one year ("2025") failed verify: the dates line shows that year alone, now read as both its
    start and its end.

## 2.20.2 - 2026-10-26

### Fixed

- jobs 4.9.2: the applier holds `analyzing-jobs`. Its submit gate loads `score_analysis.py` from that skill, which only
  the scout had, so every gate crashed and no auto-apply went out. The ownership test now also follows sibling-skill
  paths inside scripts (`SKILLS / "<skill>"`), not only the run paths written in SKILL.md.
- jobs 4.9.2: `jobs-contract/scripts/apply_link.py` sets `apply_url` in `opening.md` to the employer's own ATS posting
  (portal, job-board and look-alike links refused). The reviewer runs it when its truthfulness lens locates the
  posting after intake, the scout when the analysis finds it: a posting the reviewer found never reached `apply_url`,
  and the applier stopped on the LinkedIn listing.
- jobs 4.9.2: `jobs-contract/scripts/upload_copy.py` prints the `CV_<Name>_<Surname>.pdf` to upload and writes it from
  `cv_ats.pdf` when an older kit lacks it or it is stale; the applier no longer names the file by hand (one kit went
  out under a different name than the others).
- jobs 4.9.2: a required free-text form question the record can answer (strength, ownership, priorities, first 90
  days) goes to the writer as one support card and is entered as `consult:<card>`, never blocked as a user question.

## 2.20.1 - 2026-10-26

### Fixed

- squad-hub 1.1.1: the empty chat names the squad ("Web") instead of the bot title ("Web manager"); the pane's bot
  lost `ui_meta` on the way to the chat. README screenshots with invented data.

## 2.20.0 - 2026-10-25

### Fixed

- An update never takes away what a bot learned: when a bot and the repo change the same lines of a squad skill (or
  of a builder skill), the bot's lines stay live, every other change still lands, and the new upstream version waits
  in `local/backups/.../upstream/` with one `pending` line, reported once. Before, the repo version replaced the bot's
  copy and the lesson only survived in a backup.
- web 3.8.0: `save_progress.py` commits from a private index (`git commit --only`), so files another builder left
  staged never block a save or ride along in it, and two saves at the same moment both land; parallel cards no longer
  sit blocked for an hour.
- squad-kanban plugin, on every squad bot: a card a manager files from the terminal (`hermes kanban create`,
  `kanban_chain.py`) now notifies the chat that filed it, through Hermes's own auto-subscribe; before, only the
  `kanban_create` tool did, and finished cards went unreported. A worker with unsaved changes for 30 minutes is
  reminded to save the finished piece.

### Added

- web 3.8.0: the manager splits a milestone with several deliverables into a contract card, parallel one-deliverable
  cards and an integration card (`leading-web/references/coordinating-builders.md`); builders that need each other
  wait on support cards, and the manager shows every completion as it lands.
- web 3.8.0: a renders board (`live_renders.py`): each modeller overwrites its newest render, the manager keeps the
  board open as a tab beside the chat, and it refreshes itself.
- web 3.8.0 and jobs 4.9.1: lessons the web and jobs managers learned on real runs are now part of the squad
  (reference-site teardowns, repo handoffs, review rounds that do not converge).

## 2.19.0 - 2026-10-25

### Added

- squad-hub, squads at work: a manager's row wears its Kanban board's count (blocked, in review, running), and a
  read-only **timeline** shows each bot's runs over 6 h to 7 days in one legend shared with the cards (queued, waiting
  on another card, in progress, blocked, in review, done, failed, stopped) beside **What went wrong**: Hermes' Kanban
  diagnostics plus failed runs, long waits and cards waiting on you. A click opens the card.
- squad-hub bell in the status bar: cards blocked for your answer on every board and chats asking a question or an
  approval in every bot with a chat open, newest first. A click opens the chat or the card's detail (what it asks,
  history, **Answer in a chat** with the board's manager); clear one or all, and a card returns only if it blocks
  again. A system notification (and a pet line) when a new card blocks while Hermes is in the background, switchable.
- squad-hub PR chip per worktree (open, draft, merged; uncommitted changes) on an open folder.
- squad-hub cards in the chat: `::squad-task{board id}` and `::squad-board{board}` render a live card; the plugin's new
  agent half appends the cards a turn filed when a Desktop reply did not show them.
- Every manager asks with suggested answers (`clarify`) instead of "reply ok": the squad-hub agent half adds the rule
  to managers' prompts (not to cron runs or workers). `squadctl apply` ships squad-hub to every manager and enables
  its agent half (disabled again for a bot that stops being a manager, or that lists it under `plugins.disable`);
  the desktop half stays opt-in. The Desktop title is **Hermes Agent Squads Hub**; the install key stays `squad-hub`. The web onboarding summary ends in clarify choices.
- jobs 4.9.0: an apply or submit approval is asked with `clarify` choices; the clicked choice counts as the user's
  answer in `consent.json` (`words`), same as a typed yes. Nothing is written from a card, a digest or an inferred yes.
- jobs 4.9.0: onboarding offers `auto_apply: auto` first and recommended; the README says applying is automatic by
  default and the user tunes the manager from the CVs already sent.

- squad-hub empty chat: the squad's name in large letters (the official `chat.empty` slot and the SDK `Wordmark`) and,
  below, the project, folder and worktree the chat works in; a switch turns it off. squadctl stamps `squadName` on every
  bot's `ui_meta`.
- web 3.7.2: the onboarding summary ends in clarify choices.

### Fixed

- squad-hub: session events no longer refetch boards, PR chips and the timeline (a `gh pr list` per folder on every
  Kanban heartbeat); a board read that times out keeps its last cards instead of notifying them again; done cards in
  chat stop polling; a run that never started reads as failed; the Kanban page link shows only when that plugin is on.
- squad-hub agent half writes card lines only where the desktop half can draw them (plugin setting `desktop_cards`,
  set by the desktop half); the bell asks only live backends and never wakes a sleeping bot; a cleared chat question
  stays cleared while it waits; the watcher and card dialog live in a title-bar slot the user cannot hide; stuck cards
  survive the timeline cap first; `hermes_requires` is `>=0.22.2`.

## 2.18.0 - 2026-10-25

### Added

- squad-hub: an opt-in Hermes Desktop plugin (`squads/_plugins/squad-hub`) that replaces the bots tab and the profile
  selector with one list, bot > project > folder > worktree > chat. A chat opens as a tab under its own bot, so several
  bots and projects work side by side without the window reload of a profile switch; projects hold several folders,
  each with its own worktrees; closed previews are remembered per chat and reopen in one click; a bot's scheduled jobs,
  messaging, Kanban and capabilities open from its menu. The list loads in about 60 ms.
- squad-hub look: a Lucide icon per bot (picked from what the bot does, overridable per bot), a local squad with no
  manager shown as one group of its bots, and the **Squads** theme (Catppuccin-inspired, low contrast, Inter for the
  interface), registered but never applied on its own.
- squad-hub keeps big projects quiet: a project with several folders lists, right under its own row and whether it is
  open or not, the chats that are working, unread or in view, each with the folder it lives in, so a pending chat is
  one click away without opening its folder. Its folders start folded and a folded folder still wears the status dot
  of what needs you inside. A folded bot, squad group or project keeps those chats listed under its row too, worktree
  chats and chats outside a project included, so a pending chat never needs a bot, project or folder opened. Unread
  covers Desktop's own finished-while-away marker, not only the backend flag.
- squad-hub floating sides (opt-in): the left list and the right files/terminal column float over the chat, shown when
  the pointer nears that screen edge and hidden when it leaves, pinned or released by the title-bar side buttons, ⌘B and
  ⌘J (which would otherwise fold the zone inside the floating panel); the panel and its content slide and fade as one,
  slower in than out, and hide about 0.1 s after the pointer leaves; a **Squads** layout (files over a short
  terminal, no global Review: it follows each chat) in the layout editor.
- squad-hub env files open in the system editor (double-click in the file tree, or "Env files…" on a folder): Desktop's
  viewer blocks them by design and the plugin never reads them.
- squad-hub: a status-bar count of chats working or unread across every bot, `⌘⇧U` for the next one, an empty-chat
  header with the bot and the place it works, `@` completion of the project's folders and worktrees, a project's own
  icon and colour (shared with Sessions), distinct project and folder glyphs, and "Open the browser" per project.
- README: a diagram of how a squad works and a Squad Hub section; the plugin README credits its author and links.
- squad-hub: every change to Desktop's own window is a switch in its settings (the `.env` double-click joins floating
  sides, the hidden Bots tab and profile selector); the settings page ends with the author's credits and links; it
  passes `hermes plugins validate`, desktop surface included.
- hermes-platform: `references/desktop-plugins.md`, what a Desktop plugin can add, the host doors, the hard limits and
  how to work around a missing surface.
- `squadctl apply --self` ships the package into the builder profile; Desktop lists it in Capabilities > Plugins, off
  until the user turns it on.
- `release.py`: a red pytest gate names the failing tests instead of only counting them.
- `tests/test_squad_hub_model.py`: the plugin's model (which bots show, chat-to-lane placement, search, preview memory,
  icons, groups, what needs you) run under node on real payload shapes, plus the disk-plugin load contract.

## 2.17.1 - 2026-10-25

### Added

- jobs 4.8.1: the top-skill pins are applied by `profile_form.py` too, so they follow the approved skills. `plan`
  emits one `top_skills` step after every skills step; `Page.top_skills` opens the About form (where LinkedIn keeps
  the "Show your top skills" section, measured on a real apply: the top-skills overlay only displays them), keeps the
  pins already in place, removes the rest, adds the missing ones from LinkedIn's typeahead in the approved order,
  checks the pins and the unchanged About text, then saves once. A pin the approved `skills` list does not keep, more
  than 5 pins or a duplicate are refused before any browser work.

## 2.17.0 - 2026-10-25

### Added

- jobs 4.8.0: the writer fills LinkedIn's forms with a script, not with prose. `optimizing-profiles/scripts/
  profile_form.py` plans the apply form by form (`plan --phase structure|text`) and its `Page` class performs each
  step inside `browser_exec`: guard, open the form in its language tab, prove the form shows the entry the row names,
  set only the approved values, read them back, Save. Encoded from the first live apply:
  - "Add position" opens with "I am currently working in this role" ticked; saved like that the new role became the
    current job and LinkedIn rewrote the headline to "<title> at <company>". The step clears the box and sets the end
    date, and `plan` refuses a new position without `to`.
  - Replacing a headline appended to it; the step selects the old text whole (never the page, on an empty editor)
    and compares the field with the approved text before Save.
  - No Save while "Notify network" is on or "End current position as of now" is ticked; a delete only on the form
    whose title and company match the row.
  - A rename and its new dates are one form and one Save; skills are added and removed one per form.
  - `apply_all` runs a whole plan at a person's pace: 25-70 s between saves, a 3-6 min break every 6, words typed a few
    at a time, at most 40 saves a day. Progress lives in a state file, so a run longer than one browser call resumes
    without repeating a save, and a sign-in, checkpoint or restriction page stops everything at once. Nothing tries to
    hide the automation (no fingerprint or user-agent tricks).
  - Tests drive a real headless Chrome over `--remote-debugging-pipe` against a fixture of the measured form.

### Fixed

- `own_profile.py` allowed every `/edit/` page: the post-Save prompts (`next-action`: share the new position, people
  you may know, Premium), the photo, banner, public-URL and Featured forms. Only the intro, About, position, education
  and skill forms pass now (plus the top-skills overlay from 2.16.1).
- `profile_diff.py verify` compared dates as substrings: swapped dates and "2023" against "Oct 2023" passed. Dates are
  parsed and compared start to start, end to end. `education_title` now checks the degree, and `education_create` is
  a kind verify knows.
- `check_profile_copy.py --structure` removed a school whose degree was renamed, then reported it as not covered.
- `parse_profile.py` dropped a company with a single role (LinkedIn renders it without a role list), so a position
  the bot had just created never reached `current.json`. Captures now keep each entry's edit-form URL.
- Step 8 of the skill now passes `--structure`; the five sentences that still said titles and dates were the user's,
  that the user pastes the text, or that the form reference was read-only are gone; evals match the browser flow.

## 2.16.1 - 2026-10-25

### Fixed

- jobs 4.7.1, from the first real apply of form edits (32 of 36 rows landed):
  - A position's delete dialog says only "Delete role" and names no entry, so the rule "confirm only when the dialog
    names it" held every delete. The proof is now the entry's own form (its title and company).
  - Pinned top skills are edited only in the own `overlay/top-skills-details/`, which the profile guard refused with
    every other overlay. That one overlay is allowed; contact info and other overlays stay refused.
  - A role skill missing from the profile's `skills` list (LinkedIn adds it there) made `skills` fail verify after a
    clean apply. `check_profile_copy.py` reports it before the apply as `role_skill_not_listed`.
  - Skill names come from LinkedIn's picker: a name it does not offer ("Workers", "AI") is replaced by one it does.

## 2.16.0 - 2026-10-24

### Added

- jobs 4.7.0: the bot fills the whole form. `approved.json` `structure` rows carry the edits a user approves on a
  position or education form — a title, the dates, a new position, a deletion — and PROFILE-APPLY applies them before
  the texts, then re-reads the profile. Titles, dates, positions and education are profile entries, not settings;
  account settings stay the user's.
  - `profile_diff.py verify` checks `structure` rows against the profile as it ends up (date tokens LinkedIn shows,
    "Present" for present/actualidad; a delete row must find nothing).
  - `check_profile_copy.py --structure` checks a copy against the profile those edits produce, so a copy written for
    the final titles passes before the edits land.
  - The capture reference documents the position and education form fields and the delete dialog; the audit's
    "manual edits" list becomes `structure` rows at the user's yes.

### Fixed

- `check_profile_copy.py` refused a role skill spelled in the user's own achievements ("WhatsApp", "Workers") because
  the corpus skipped achievement text; the docstring always said tags and text count. Only `verified` achievements
  feed the corpus now.

## 2.15.0 - 2026-10-24

### Added

- jobs 4.6.0: roles are recognised by the work, not by the literal word. Companies name the same work many ways and
  new names spread fast (Forward Deployed Engineer postings grew more than tenfold in a year); a real run dropped
  "Forward Deployed Engineer" from a headline because no achievement held those words, though the achievements
  describe exactly that work.
  - `jobs-contract/scripts/role_families.json`: role families (forward-deployed, ai-engineer, full-stack, tech-lead,
    solutions-architect), each with its titles, the signals that show the work, a definition, `emerging` and sources.
    `jobs_common.recognised_roles()` recognises a family when the user names one of its titles or when their own
    evidence holds enough of its signals; `positioning_titles()` returns every title they may be presented under.
  - `profile.md` `positioning_titles`: titles the user chose beyond their job titles. The CV headline check, the
    LinkedIn copy checker and the portal prefilter accept every title of a recognised family; experience entries
    keep their real titles.
  - `market_keywords.py` groups posting titles into `role_families` and lists `offer_positioning`: families the
    work fits that the profile does not name yet. The manager offers each once and a yes updates the profile.
  - LinkedIn guidance: an emerging positioning title may lead the headline, appears in at least three places
    (headline, About first line, skills, matching roles), and the title it grew out of (full stack) keeps its place.
  - The copy checker no longer calls a term a gap when the profile as it is now holds it (an older market file).
## 2.14.3 - 2026-10-24

### Fixed

- Root cause of the home-folder search: a bot's skills told it to run a script of a skill another bot holds, so the
  script was not in its profile and the bot went looking for it. `tests/test_skill_ownership.py` now walks every bot of
  every squad and fails when a skill it holds runs a script (by `$HERMES_HOME/skills/...` path or by name after
  "run") from a skill it does not hold; it caught two more such orders in jobs.
- jobs 4.5.3: the manager computes the consent kit hash with `jobs-contract/scripts/kit_hash.py` (one definition in
  `jobs_common.kit_sha256`, which the submit gate also uses) instead of the applier's `check_submission.py`. Adding a
  job board moves to the scout, which holds `portals.py`: the manager asks the five answers and files a
  `Mode: PORTAL` card.
- Every bot's base: a tool, access or file its skills name that is missing is reported to the user for the builder,
  never hunted for.

## 2.14.2 - 2026-10-24

### Fixed

- Bots no longer search the home folder or `/`: on macOS that walk raised a privacy prompt for each private folder
  (Desktop, Downloads, Photos, other apps' data), attributed to `osascript` because the gateway runs under it. The base
  SOUL now says so next to the project rule.
- jobs 4.5.2: the manager presenting the LinkedIn copy reads the writer's files and no longer looks for the writer's
  check scripts, which live in the writer's profile; that hunt was what reached the home folder.


## 2.14.1 - 2026-10-24

### Fixed

- jobs 4.5.1: the review no longer loops. `aggregate_review.py --apply` (the reviewer always passes it) writes every
  wording, spelling and positioning fix itself (`applied`; a re-run finds it in place) and lists judgement fixes under
  `polish`, which the reviewer carries out and re-renders (it now holds rendering-cv). Only hard items decide the
  verdict: truth, dropped company claims, render defects, keyword coverage, market and language rules, unanswerable
  stretches, confidential terms. A real application took 7 rounds for 3 spellings and 1 phrasing; it now closes in one.
- The reviewer and the manager asked the user for facts the user had already given. Grounding now reads every file the
  user wrote (`achievements.yaml`, `profile.md`, `application-data.yaml` saved answers, the user's own CV in
  `documents/cv/`); the manager searches them and its memory before asking, and copies a fact it finds into
  `achievements.yaml`. A detail no document claims (which vector store sat behind "vector retrieval") is an interview
  question, never a block or a question to the user.

## 2.14.0 - 2026-10-24

### Fixed

- jobs 4.5.0: a LinkedIn optimisation covers the whole profile in every profile language. A real run drafted roles
  under the titles in `achievements.yaml`, so three roles LinkedIn names differently were never paired and kept no
  description; education and the skills under each role had no copy; and both languages were verified against one
  capture of a page that mixes them, so `verify` said 4 of 12 and the run called it noise.
  - `check_profile_copy.py --current` refuses a copy that leaves a role or school of the profile uncovered
    (`role_not_covered`, `education_not_covered`), names one the profile does not hold (`unknown_role`,
    `unknown_education`) or is written in a language the profile does not have (`wrong_language`). Education blocks
    (400 characters), `role_skills` (5 per role) and `top_skills` (5) are checked like the rest.
  - `parse_profile.py` reads the profile's own "Profile language" card (`profile_languages`), moves LinkedIn's
    "Top skills" line out of the About text (`top_skills`), and no longer takes a role's first bullet for its location.
  - `profile_diff.py verify` takes one capture per language and checks each approved row against its own language;
    skills compare as a set, ignoring LinkedIn's order and casing. `diff` offers education, role skills and top skills.
  - The capture reference documents the language card, the per-language edit forms and the education form.

## 2.13.2 - 2026-10-24

### Added

- jobs 4.4.2: related tools play for the candidate. `jobs-contract/scripts/skill_families.json` groups tools a holder
  of one picks up in days (SQL dialects and managed SQL; GitHub, GitLab and their CLIs; Jest and Vitest; Express,
  Koa and Fastify; LangChain and LlamaIndex; ...). A posting tool whose family the candidate holds is covered in the
  analysis (no gap), may sit next to the held tool in the CV ("SQL (PostgreSQL, Azure SQL)": `render_cv.py` reports
  `related_tool`, never `unsupported_tool`), is grounded for the review, and a form's "have you used <tool>?" is
  answered yes naming the held tool, never "not familiar". Another paradigm (React vs Angular) is never one family.
- `jobs-notices` runs hourly; the hour's sends each arrive in their own message with their own CV (`hermes send` for
  all but the newest). LinkedIn Easy Apply keeps `easy_apply_gap_minutes` (default 1) between two submissions: a
  closer gate says `easy_apply_gap` and the seconds to wait, never a kit.
- The CV a recruiter receives is `CV_<Name>_<Surname>.pdf`: `render_cv.py` writes it as a byte copy of `cv_ats.pdf`
  (which the review, the gates and the kit hash keep reading), ASCII, given name and first surname, or
  `contact.yaml` `short_name`. A re-render or a failed render removes earlier copies; the notice attaches it only
  while it matches `cv_ats.pdf` byte for byte.

## 2.13.1 - 2026-10-24

### Added

- jobs 4.4.1: `profile.md` `keep_off_public_profile` for names a CV, letter or form answer sent to one employer may
  carry but a public profile may not (clients of the current employer, team size). Only the LinkedIn copy checker
  refuses them (`not_public`); `confidential_terms` stays the never-anywhere list. The manager files a name the user
  keeps off LinkedIn into the scoped list without asking.

### Fixed

- web 3.7.1: the versions gate (`tools/quality/fresh.mjs`) read only pnpm 9 lockfiles. pnpm 12 quotes scoped names
  with double quotes, so every scoped package of a fresh base was reported "the lockfile nothing" and `pnpm quality`
  failed on a site nobody had touched.

## 2.13.0 - 2026-10-24

### Added

- jobs 4.4.0: cron `jobs-notices` (`application_notices.py`, every 5 minutes, `notify: true`) posts each sent
  application once, one per message, read at a glance on a phone: role and company, score, work mode, posted and sent
  dates, a one-line `brief` of the job (new `analysis.json` key, written by analyzing-jobs in the user's language) and
  the apply link, with the CV that was sent attached through a `MEDIA:` line. Its first run marks older applications as
  posted, so an install never replays history.
- Manatal career pages (`careers-page.com/<board>`, where recruitment agencies publish) are a known ATS for
  `link_check.py`; their postings were `unverified` and could never be applied to automatically.

### Changed

- Under `auto_apply: auto` the owner's channel gets only sent applications and questions the squad cannot answer: an
  approved match files the applier card with no digest, a search ends with `kanban_complete`, WATCH, NOT_APPROVED,
  NOT_POSSIBLE and non-eligibility FLAGs stay in the project files (`show my pipeline`, then `force <ID>`), an
  eligibility FLAG is one line ("Do you qualify?"), and NEEDS_DATA asks every question of a form in one message, then
  saves the answers. A notice needs `submission.json` `SUBMITTED`: an `applied` the owner reported is never announced
  as a send. `digest_fields.py` prints the brief, posted date and work mode. A digest under `try`/`ask` attaches its CV (`MEDIA:`) instead of
  printing a local path, and carries the brief.
- `board_watch.py` prints a card's block reason as the message itself (no board header, no indent); a worker's
  question names the worker and its card on one line, and a stale card keeps the first line of its reason. A run
  prints at most one card that carries a file (`MEDIA:`), so each CV arrives with its own opening.
- A bot with `notify: true` crons gets `cron.wrap_response: false`: a notice no longer arrives wrapped in "Cronjob
  Response" and "stop reminder" lines. The channel prompt `squadctl connect` writes says files go as `MEDIA:` lines.

### Fixed

- `board_watch.py` skipped every question of a chain filed from a Desktop or CLI session: those chains hand a `tui`
  notify subscription to each card, which the watch read as "a chat already got it". The owner, reading the squad from
  a phone channel, received nothing until they asked. Only a messaging-platform subscription counts now.

## 2.12.1 - 2026-10-24

### Added

- jobs 4.3.1: lessons a live jobs manager learned, merged back so updates keep them. `digest_fields.py` prints every
  opening's verdict, score, gates, apply link, kit and review in one pass (`references/digest-sources.md` says which
  file holds each field); `references/manager-pitfalls.md` covers delivery checks, corrections while applications are
  in flight, standing rules, `CONFIDENTIAL:` notes and easy-to-miss profile keys; promotions keep one experience entry
  per title (`jobs-contract/references/protected-facts.md`).

## 2.12.0 - 2026-10-24

### Added

- jobs 4.3.0: `profile.md` `confidential_terms` (clients, brands and internal projects of the current employer, a
  second job). The renderer (`confidential_term`), the LinkedIn copy checker, the review aggregator (a `privacy`
  correction no lens verdict can pass) and the submit gate all refuse an outward text that names one.
- Readable length as defects, not hints: a CV summary over 50 words, more than 5 bullets in the latest role or 3 in any
  other, a letter body over 250 words (`too_long`); a LinkedIn About over 1,500 characters or an experience description
  over 600.

### Changed

- The jobs manager asks only for a missing fact, an `apply`, a public write, `RESET`, a payment or a credential. A
  correction the user gives is the approval: it is written to the profile and every open document in the same turn
  and reported after (`leading-job-search/references/autonomy.md`). Stated facts no longer wait for a second "ok";
  stretch bullets are softened by the writer instead of stopping the card; LinkedIn is approved once, on the final copy.
- LinkedIn About and experience guidance: who you are in the first lines, no career history, two to four one-line
  bullets per role, sectors instead of client names.

### Removed

- The senior-stage warning asking for a number in the CV summary: it pushed team size into a public document.

## 2.11.0 - 2026-10-23

### Added

- `squadctl connect <bot> <platform>`: binds a manager to a Discord, Telegram, Slack, Mattermost or Matrix channel
  (home channel, mention-free replies, a channel prompt) and sends a test message through `hermes send`. On Discord it
  finds the channel by name or creates it with `--create`; before the invite is accepted it prints the invite link.
- Cron field `notify: true`: the job's output goes to the bot's connected channel, or to Bot Chat while none is
  connected or its token is gone. jobs 4.2.0 (`jobs-search`, `jobs-followups`, `jobs-watch`), web 3.7.0
  (`web-watch`) and marketing 3.4.0 (`marketing-plan-week`, `marketing-report`, `marketing-watch`) mark their
  owner-facing jobs.
- `doctor` checks each connected channel: token present, every notify job delivering there.

### Fixed

- `apply` and `upgrade` reset every squad cron to the manager's Bot Chat, so a job moved to a chat channel went back
  silently on the next update and the owner stopped receiving digests there.

## 2.10.2 - 2026-10-23

### Changed

- `hermes-platform` plugins reference: `plugins list` wraps long names, so check the Status column or the config
  list before reporting a plugin off.

## 2.10.1 - 2026-10-23

### Changed

- Builder skills carry the generic lessons learned on installed machines: model files the advisor's JSON shape only
  (`assigning-models`); real-run stage hand-offs and contract tests after lint (`authoring-skills`); composed SOULs
  checked by the update-path test (`changing-bots`); fetch, back up and renumber before a release, with history
  scrubbing in its own reference (`contributing-upstream`); machine-shared crons take a lock and a stamp
  (`designing-squads`); connector probes, pending sign-ins and client allowlists (`finding-capabilities`); apply traps
  in their own reference, per-bot content checks and one machine-wide sweep (`installing-squads`); exact project paths
  only (`managing-projects`).

## 2.10.0 - 2026-10-23

### Changed

- Every shipped bot that browses uses the machine's one shared signed-in browser: web 3.6.0 (`web-frontend`,
  `web-qa`, `web-frontend-pro`) and marketing 3.3.0 (`marketing-research`, `marketing-producer`) join jobs.
  GitHub, Cloudflare and Vercel stay on their CLIs.
- `squadctl` no longer mirrors the owner's `browser.use_real_profile` onto any bot, managers included; apply turns
  off a copy an older version left and clears its pin. The owner's own chats keep the setting.
- The browser sweep ships on every squad's manager but runs once per machine: a lock and a 150-minute stamp make the
  other fires exit untouched.
- Base rule for every bot: signed-in browsing only through the shared browser.

## 2.9.2 - 2026-10-23

### Fixed

- `squadctl doctor` finds bun in `~/.bun/bin`, where its official installer puts it and where the portal wrapper runs
  it from; it warned "app bun not found" on machines where the job search worked.

## 2.9.1 - 2026-10-23

### Fixed

- `shared_browser.py install` reloads a changed service job: `launchctl bootout` returns while launchd still lists
  the job, so the reload was skipped and an update left the machine with no shared browser.

### Changed

- `designing-squads`: judging bots and their children take the reasoning lane; an account that must not meet browsing
  gets its own worker; read squadctl and the schema before proposing a topology; a publish needs the version bump, the
  CHANGELOG entry and an independent review. Irreversible steps may run on a recorded standing consent with caps.
- `installing-squads`: after an apply, check that the shared browser is listening.

## 2.9.0 - 2026-10-22

### Added

- Shared signed-in browser. A bot manifest with `shared_browser: true` (toolset `browser`) drives one headless
  Chromium per machine, signed in once by the owner, instead of a browser of its own. `squadctl` points the bot's
  `browser.cdp_url` at it, keeps `browser.use_real_profile` off, installs the `shared-browser-tabs` plugin (one tab per
  task, `new_tab` navigates in place, the tab and its harness daemon are closed when the turn ends) and adds a
  no-agent `browser-sweep` cron to the manager every 3 hours for tabs a crashed run left. `scripts/shared_browser.py`
  runs the browser as a launchd service and opens the sign-in window (`login <url>`: a plain window, because Google
  refuses sign-in where a debugging port is open). The builder profile and unmarked bots never use it.
- Jobs squad 4.1.0:
  - Portals `computrabajo`, `elempleo` and `talent` (zero dependencies, schema.org JSON-LD over HTTP).
  - `browsing-linkedin` (scout): LinkedIn hiring-post search in the shared browser, read-only, Boolean terms and a
    recency window; job listings stay with the portal tool.
  - `recommending-platforms` (scout): job platforms per country from independent evidence.
  - `optimizing-profiles` (writer): reads the user's own LinkedIn profile, drafts copy from verified achievements, and
    after the user approves each field edits it and re-reads to verify (`own_profile.py`, `profile_diff.py`,
    `check_profile_copy.py`).
  - `auto_apply: auto`: a standing consent recorded once, with `daily_apply_cap` and `daily_easy_apply_cap`;
    `check_submission.py` enforces an approved review, a PURSUE analysis with no gate FAIL, `apply_threshold` and the
    caps, under a project lock with a reservation per open gate (`apply_state.py`), so parallel applier runs never pass
    the cap and a real submit is never left unrecorded; the applier gains
    LinkedIn Easy Apply (`easy-apply.md`).
  - New optional bot `jobs-inbox` (Gmail connector, no web, no browser): job mail and the verification codes other
    bots ask for (`Mode: CODE`, `extract_code.py`). Gmail leaves `jobs-writer`.
- Profile key `linkedin_browse` (default true, asked once) and a `profile` chain.
- Reference `hermes-platform/references/browser.md`; decisions D-042 to D-044 and C-13.

### Changed

- `jobs-scout`, `jobs-writer` and `jobs-applier` run on the shared browser. Its headless service cannot resolve the
  Google mail, files and account hosts (`--host-resolver-rules`); the bots' blocklist is a literal-URL filter on top. `jobs-scout` and `jobs-applier` no longer block `linkedin.com`.
- `squadctl` no longer mirrors the owner's `browser.use_real_profile` to the builder itself, nor to a `shared_browser`
  bot: a builder chat browsing there opened the owner's sessions in a profile copy.
- The bots' base rule allows the shared browser (`browser.cdp_url`) besides the real-profile copy.
- `followup_gate.py` files its inbox card for `jobs-inbox` (`--inbox`; `--writer` still works).
- `squadctl`: a bot manifest with an empty `website_blocklist: []` clears a blocklist an earlier version installed.

## 2.8.0 - 2026-10-22

### Changed

- Every install goes through its official installer, never through files or versions written by hand. Web squad
  3.5.0: a new site starts from its framework's own create CLI (`create-astro`, `create-next-app`, the TanStack CLI);
  each package the template named is re-added with `pnpm add <name>@<its major>`, the squad's tools with
  `pnpm add -D <name>` and no version, Tailwind through `astro add`, Biome's config from the CLI or `biome init`,
  extending the squad's rules. `stacks.json` holds no package version except a stated constraint.
- One command lays a site's base: `site_base.py --site <folder>` reads stack, slug, provider and repo folder from
  `site.yaml`.
- Release-age rule from 14 to 3 days: known npm attacks were pulled within hours to two days. pnpm itself runs at its
  newest release 3 days old (12.14.0 today; the machines had 10.34.6), pinned per site with `npm pkg set
  packageManager`; build approvals move to `allowBuilds` (pnpm 12 fails on a setting it does not know).
- Security fixes never wait: `security_fix.py` installs the lowest release that clears every advisory (a direct
  dependency through `pnpm add`, a transitive one through an override). A fix younger than 3 days goes under
  `minimumReleaseAgeExclude` as exact releases, its own family only (next@16.4.1 with @next/*@16.4.1), is logged in
  the site's `decisions.md` and removed once old enough. The base runs it before the first gate; the deps gate
  names it when it fails.
- New gate step `quality:fresh` (12 steps): a dependency pnpm never resolved, an exact pin, or a major behind the
  newest one old enough to install fails. Exceptions live in `tools/quality/fresh-allow.json`, each with its reason:
  a major the create CLI chose, a stated constraint, `@types/node` following the runtime, or a trust hold.
- A release pnpm's trustPolicy flags as a possible takeover is never installed: the base holds the package at its
  last trusted release and says so (lefthook 2.2.2 was published by hand without the provenance of 2.2.1).
- The scanners install and update through Homebrew; nuclei's templates through nuclei, else a shallow clone of the
  official repository. The squad no longer downloads, pins or checksums a binary. `web` and `web-qa` require
  Homebrew.
- When the gate fails on the template's own code, `site_base.py` says so under `next`; the code is fixed, never a
  rule, and the same command finishes the base and its first commit.
- Every bot's base rules: libraries and new projects come from their official installer.

### Fixed

- type-coverage ignore globs reached `sh` unquoted and were expanded before the tool saw them; the gate's own
  scripts and reports were type-checked as project code under a template's `**/*` include.

## 2.7.0 - 2026-10-22

### Added

- Web squad 3.3.0: every site starts on a strict base the manager installs before the first card
  (`site_base.py --install`): strict TypeScript, Biome (no `any`, complexity, size and parameter caps), the SonarJS
  rules run locally through ESLint, dependency-cruiser architecture rules, jscpd, knip and Vitest coverage, as one
  `pnpm quality` gate that lefthook runs on every commit and push. All three stacks start green.
- `web_access.py`: reuses a GitHub or Cloudflare login the user already has; otherwise installs the CLI and starts
  its login, returning the approval page (code included) for the manager to open as a tab beside the chat.
- `live_view.py`: the manager keeps the site's dev server running and shows it in the tab beside the chat from the
  first minute; the tab reloads as files are saved.
- `save_progress.py`: builders commit each finished piece on `web/<ID>` (never `main`) and log it for status.

### Security and code quality for web sites

- The strict base grows from 7 to 11 steps: type coverage at 100 % (an `any` that arrives through a library is caught),
  gitleaks over the files and the whole history, a license check (GPL, AGPL, SSPL, non-commercial or unknown licenses
  cannot ship), and a vulnerability and malicious-package check with osv-scanner and `pnpm audit`.
  `eslint-plugin-security` and `no-unsanitized` join the Sonar rules; dependency-cruiser also keeps `src/domain` free
  of UI and framework imports. Response headers (CSP, HSTS, framing, referrer, permissions, cross-origin) ship from
  the first commit.
- Supply chain in every site's `pnpm-workspace.yaml`: no release younger than 14 days, no trust downgrade, no
  unapproved install script, a forced patched `sharp` (the previous base carried a high advisory through wrangler).
- `security_tools.py` installs osv-scanner, gitleaks, nuclei and Semgrep at pinned versions in one user folder: single
  binaries checked against the release's SHA-256 file, Semgrep through uv.
- Web QA reviews with six lenses: the new code-review lens (architecture, SOLID, scalability, security by trace, test
  quality) reads `engineering-rules.md`, and `code_audit.py` gives it evidence: each gate step, Semg

... [OUTPUT TRUNCATED - 1,078 chars omitted out of 51,006 total] ...

ver granted when the user has not, and never re-granted
  to a bot the user switched off. Every bot's base rules forbid the improvised routes: starting a browser, a
  debugging port, a copied profile, reading cookie or keychain files, asking for cookies.
- Every bot gets every provider the user connected, on every `squadctl apply` and every daily update: each API key
  found in the root or builder env file (copied into the bot's env file, mode 600, never printed) and each
  user-installed provider plugin, not only the providers of the bot's own lanes. Before, the copy waited for an
  `apply --yes` the builder's skills never passed, the daily update only printed a reminder, and a bot switched to
  another of the user's providers had no key for it. A copy follows a rotated source key; a key set by hand in a
  bot is kept. `local/providers-exclude.txt` keeps a provider out of the bots. `--yes` is accepted and no longer
  needed.
- `cf auth whoami` and `wrangler whoami` exit 0 when logged out; the access check now reads their answer.
- The deployer no longer asks the user to install or log in to a CLI: a missing login goes to the manager.
- Bots show a web page or dev server in the side tab, never inline in the chat.
- Independent review fixes: the live server is reused while it shows a compile error and is stopped when it never
  comes up; a progress save commits only the builder's own paths; only the manager switches the shared working tree's
  branch; CLIs are found in Homebrew, nvm and the user's bin on a bare PATH; a waiting login is reused, never doubled;
  Vercel logins go through the same tab flow; `cf` and `vercel` are pinned; a repo's own `quality` script and a
  commented `tsconfig.json` no longer escape the strict gate; a new base ships a seed test and fails with no tests.

## 2.6.2 - 2026-10-21

### Fixed

- `squadctl apply --yes` prepared only the provider of a bot's main model. Its `delegate_task` children, auxiliary
  slots, chain stages and fallback chain can run on other providers: a writer on a subscription with research
  children on an API provider failed every delegation with "no key". Apply now copies the key and the provider
  plugin for every provider the bot runs on; doctor checks them all, and `upgrade` names any key still waiting for
  `apply --yes`.

### Changed

- Bot SOUL base: preview tabs belong to the chat that opens them (one per session, project and bot), are opened
  again in the chat where the user wants them and are never pinned; outside the Desktop app the bot sends the URL.
  The jobs manager opens the pipeline dashboard as a tab.

## 2.6.1 - 2026-10-21

### Fixed

- `squadctl apply --yes` skipped the provider-key copy when `hermes auth list` showed the root key as an `env:` row:
  that row is the CLI's own environment, not the bot's store, so the bot started on its fallback model. Only stored
  credentials now count; the root key is copied into the bot (mode 600).

## 2.6.0 - 2026-10-21

Jobs squad 4.0: a job search built around one person.

### Added

- Personalised onboarding (`profiling-candidates`): reads `documents/`, a pasted CV or an interview; career stage,
  optional age, CEFR language levels, market CV conventions, eligibility per country, deal-breakers, energizers,
  writing style. Conflicts between sources are resolved with the user one at a time.
- Gates before scoring: scam or closed, eligibility, language (flag and discard gap steps), location, role,
  seniority, contract and salary, avoid lists and deal-breakers. Weights, bands and decisions are computed by
  `score_analysis.py`; the user tunes them in `profile.md`.
- Model survey per bot on every install: the advisor recommends economical models first (`cost` per candidate in
  `model-roles.yaml`); a premium model is the pick only on `critical` lanes (design-pro, code-complex, review) or when
  nothing cheaper is connected, and the reason says which.
- Fresh openings only: each weekday check reads the postings that appeared since the previous one (default one
  check at 12:00 in the user's time zone, up to four via `search_times`; Monday covers the weekend). The window goes to
  LinkedIn in minutes (`--max-age-hours`) and to `prefilter --since`.
- Portal search (`searching-portals`): LinkedIn public listings and freehire as zero-dependency bun tools behind
  `portals.py` (search, detail, health). `adding-portals` guides a board for any market.
- Batch ranking (`ranking-openings`) over `searches/seen.json` with deadline sweep, retry bookkeeping and staleness.
- Posting guard: fetched text is cleaned and flagged for hidden text, instructions aimed at an AI, hidden links and
  invisible characters. Polite fetch with robots.txt.
- Documents: three ATS-safe HTML templates, cover letter rendering, page budget from the market, relevance-weighted
  cutting, `verify_pdf.py` (text layer, page count, ASCII dates) and `verify_layout.py` (holes, stranded headings).
- Review: grounding across all sources, exact replace corrections, company claims kept only when verified from a
  page the reviewer found, language and market checks, interview-backtrack test; `aggregate_review.py`.
- Outcomes and follow-ups (`tracking-outcomes`, `tracker.py`), job mail through the Gmail connector on `jobs-writer`
  (`triaging-inbox`, read-only), cron `jobs-followups`, offline `reports/dashboard.html`, skill-gap study plans
  (`planning-upskilling`, `skill_gaps.py`), and a salary benchmark over the user's own data (`salary_lookup.py`).

### Changed

- `jobs-reviewer` gains `terminal` and `web` (company-claim checks); `jobs-applier` and the manager gain `terminal`.
- `jobs-scout` requires `bun`.

## 2.5.2 - 2026-10-21

### Fixed

- A data root outside the one that owns the installed Hermes (a test's temp root, the release gate's root) made
  Hermes sync its own ~350 MB dependency environment from an empty uv cache before answering; squadctl's 120 s
  runtime probe timed out on a loaded machine and the release gates went red for correct code. squadctl now asks
  the runtime from an empty home inside the owning root (no sync), and a borrowing root links its uv cache to the
  owner's shared cache. New `scripts/hermes_home.py`.

## 2.5.1 - 2026-10-21

### Changed

- `managing-projects`: pitfalls for bot-chosen folders, what `project_sync.py --setup` does, and repos without a
  `repo/` subfolder; gateway channels name the project folder in their prompt.

## 2.5.0 - 2026-10-21

### Changed

- Projects live where the user creates them. Squads no longer impose `~/Projects/<squad>/`: the bot base, the
  builder SOUL and the web, marketing and jobs managers work in the project the chat runs in (the folder the user
  picked with "+" in Desktop Sessions) and never choose a folder themselves. Squads 3.2.0.
- `project_sync.py --setup` (run by `apply`) creates no folder; it resets the `desktop.repo_scan_roots:
  [~/Projects/<squad>]` that 2.2.0-2.4.1 set in every bot to `[]` and keeps any other list.
- Web squad: the site repo is `site.yaml -> repo.path` (`repo` for a new site, `.` when the project folder already is
  the git repo); skills use `<repo>` and `check_site.py` defaults `--repo` to it.

### Fixed

- `squadctl apply --src <checkout>` ran the builder's installed `project_sync.py` instead of the one being applied.

## 2.4.1 - 2026-10-20

### Changed

- `contributing-upstream`: after an update, read every `Needs you:` line, move generic rules from the backups upstream and keep squad-, fleet- or user-specific ones local; never clear a merge conflict by overwriting the installed skill.

## 2.4.0 - 2026-10-20

Updates keep what the bots learned.

### Fixed

- Updates no longer overwrite skill improvements made on the machine. Hermes's background skill review patches the
  skills a session used, shipped ones included; `hermes profile update` (builder) and `squadctl apply`/`upgrade`
  (squad bots) replaced those skills whole. Both now merge the local edit with the new version (`scripts/merge3.py`,
  three-way, stdlib): an edit to a file the update did not change is kept, separate changes are combined, an overlap
  installs the new version and reports `Needs you` with the local copy in `local/backups/`.
- Runtime dot files under `skills/` (`.usage.json`, `.curator_ledger.jsonl`) are no longer reported as edited
  shipped files; edits are backed up only when an update actually replaces files.

### Changed

- `authoring-skills`: check every hand-off between stages and create every skill a manifest names before `plan`.
- `changing-bots`: confirm each listed squad skill exists before `plan`.
- `contributing-upstream`: run the release in the background, update the builder after it, and two test pitfalls
  (paths with spaces, `PYTHONPATH` in a Hermes shell).

## 2.3.1 - 2026-10-20

### Fixed

- `contributing-upstream`: create the test venv with `env -u PYTHONPATH`; a Hermes shell's `PYTHONPATH` hid the venv's packages and failed the schema gate test.

## 2.3.0 - 2026-10-20

The builder watches the Hermes docs, and its Hermes references are re-verified against v0.22.2.

### Added

- `watch_upstream.py` third signal: the local Hermes docs each `hermes-platform` reference was verified against
  (`scripts/data/doc-sources.json`). A change wakes the digest with a unified diff and the affected references;
  new and deleted docs pages are reported. The first run seeds the baseline silently; no tokens on quiet ticks.
- `squadctl doctor` warns on a paused squad cron job, with the resume command (a paused job never fires).
- `tracking-updates`: digests doc diffs, and an audit mode for each minor Hermes release.

### Changed

- All 18 `hermes-platform` references re-verified against Hermes v0.22.2 docs and source. Corrections include:
  `profile update` merges cron jobs by id and installs new ones paused; a failing cron script still wakes the agent
  with `## Script Error`; pinned cron jobs never use `fallback_providers`; cron script env is sanitized; scratch
  kanban workspaces are deleted on completion; `kanban_request_changes` lands `todo` while parents are open; the
  stale-claim reclaim needs a heartbeat over 1 h old; `--scheduled-at` is documented but absent from the CLI;
  `message_agent` needs a `Bot Chat` title plus a Bot-Mode-managed install; delegated children of a kanban worker
  cannot close cards; `approvals.mode`, `approvals.deny` and the yolo bypasses; plugin enablement is per profile,
  `--ref` pins and plugin packs; MCP `tools.include/exclude`, `${VAR}` and default-on sampling; the gateway's
  default-deny allowlist; default-off toolsets.
- `hermes-platform` points at `verified_against` in `doc-sources.json`.

### Fixed

- `test_watch_upstream.py`: the fake `hermes` binary quotes its fixture path (failed in a checkout path with spaces).

## 2.2.0 - 2026-10-17

One update path, bots composed from the installed Hermes, and squad Projects in the Desktop.

### Changed

- SOUL.md is composed from the installed Hermes identity, the Hermes base, the bot's role and an optional
  `local/squads/<key>/souls/<bot>.append.md` (kept across updates). A SOUL the user edited stays pending until
  `--confirm soul:<bot>`, then is backed up.
- Base toolsets come from the installed Hermes instead of a hard-coded list.
- One update path: `scripts/auto_update.py`, run daily by the no-agent cron `builder-update` and by "update yourself",
  updates the builder profile and runs `squadctl upgrade` on every installed squad. It keeps learned skills,
  memories, model choices and SOUL edits, and skips a squad with running cards until the next run.

### Added

- `keep_awake.py` cron (`<squad>-awake`): holds sleep off on macOS while cards run.
- `project_sync.py`: copies a manager's Projects to every worker of its squad and binds the squad board; cron
  `<squad>-projects` every 10 minutes (web, marketing, jobs). `apply <squad>` runs `project_sync.py --setup`, which
  creates `~/Projects/<squad>` and points each bot's Desktop repo scan at it.
- `web-frontend-pro` soul.

### Removed

- v1 migration (`migrate_v1.py`) and the old lane aliases.

## 2.1.0 - 2026-10-17

Every squad bot now starts from what makes the default Hermes profile work: Hermes context, web search, terminal and
delegation.

### Fixed

- `always_disabled` held `search`, which is `web_search`: every bot lost web search even with `web` on. It also held
  `desktop_ui` and `project`, so managers could never open the preview pane beside the chat, and `code_execution`.
- Bots had a role-only SOUL: they did not know they run inside Hermes. Every bot's SOUL.md now starts with
  `squads/_base/hermes-base.md` (identity, harness facts: preview pane, background servers, deferred tools,
  delegation to cheaper models, keyless web search, how to ask for a missing tool).
- Managers had no terminal, browser or cron. Bot toolsets are now the role's base (`BASE_TOOLSETS`, plus
  `MANAGER_TOOLSETS` for the manager) plus the manifest's; a worker drops a base toolset only with `withhold:`
  (web-deployer: web, code_execution; marketing-creative and jobs-writer: web). Managers never withhold.
- Delegation ran on the bot's own model. Every bot's `delegation.model` now comes from the cheap `research` lane
  unless its manifest names another lane.
- A clean machine had no browser for the bots: `apply` runs `hermes tools post-setup agent_browser`. The builder's
  bootstrap config has web, browser and delegation before "set me up".

### Added

- `squadctl doctor`: a `<bot>:web` check (toolset on, `search` not disabled, a backend or the keyless tier).
- `leading-web`: live view step (dev server in the background + preview pane).
- Tests: no always-disabled toolset shares a tool with the base (checked against the Hermes source), every bot gets
  the Hermes base and its SOUL, managers cannot withhold, doctor fails a bot without web search, apply installs the
  browser.

## 2.0.11 - 2026-10-16

### Changed

- README and squad READMEs: descriptive titles, a plain first paragraph and a short FAQ so people and AI search
  find and quote the project. `llms.txt` summary matches.

### Fixed

- `release.py` no longer passes the Hermes runtime's `PYTHONPATH`/`PYTHONHOME` to the `--python` interpreter, which
  broke `jsonschema` in the test venv.

## 2.0.10 - 2026-10-16

### Fixed

- `test_readme_install_command_uses_real_flags` skips when `hermes` is not installed (CI) instead of failing.
- `release.py`: on red checks it pushes `release/<version>` and opens the PR with `gh pr create --head`; the old
  `--push` flag does not exist in `gh`.

## 2.0.9 - 2026-10-16

### Changed

- README: what the project does, the builder's flow as the only diagram, install, and a squad table linking to each
  squad's README. PuntoyComaTech header badges and footer.
- Squad READMEs (`squads/<key>/README.md`): purpose, a colored vertical flow, what you can ask, bots, schedule,
  requirements and files, with a link back and the same footer.

## 2.0.8 - 2026-10-16

Squads are opt-in: "set me up" installs the builder, then asks which squads to add.

### Changed

- `installing-squads`: after `apply --self` the builder asks once "Only the builder (default), Web, Marketing,
  Jobs, or Everything?" and installs nothing more without an answer. Several squads share one model table and
  one OK.
- README rewritten: what the project does, what a squad is, the install choice, and vertical diagrams.
  Squad READMEs use vertical diagrams too.
- `AGENTS.md` and `llms.txt`: an agent asked to install this repo installs only the builder; squads and models
  stay the user's choice.

### Added

- Tests: `apply --self` creates no squad profile; README diagrams are vertical, its squad links match the repo,
  its install flags exist in `hermes profile install --help`, and the agent install rule is present.

## 2.0.7 - 2026-10-16

Every bot gets the install's fallback chain, overlays edit repo lists in place, and `plan` names config it
will never touch.

### Added

- `fallback:` in the models file (provider/model/reasoning rows) reaches every bot as `fallback_providers`,
  its children as `delegation.fallback_providers` and `agent.reasoning_overrides`, and is saved in
  `installed.yaml`. `model_advisor.py` recommends a chain when a pick runs on a quota-limited provider.
- Overlay list edits: `skills.keep_add`/`keep_remove` and `plugins.enable_add`/`enable_remove` follow the repo
  lists instead of freezing a copy. A hub keep dropped from the manifest is uninstalled; a hub skill the bot
  installed itself stays.
- `squadctl plan` notes plugins enabled on a bot that its manifest does not declare (kept, never removed) and
  profile-level `kanban.*` keys, which the gateway dispatcher never reads.
- `catalog_search.py --shelf` and `--hermes-version`; plugin hits list `shelf`, `requires_hermes` and
  `known_issues`.
- `skill_lint.py` rule `no-issue-notes`: no upstream issue numbers or harmless-warning notes in bot context.
- References: `memory.md`; credential pools and `prompt_caching.cache_ttl`; Agent Plugins v1 packages and
  `plugins.isolation`; project-skill trust (`managing-projects` trusts a repo that ships skills); every
  auxiliary slot and its lane; connector guest identity and several accounts per app; the renamed tools
  `todo_list`, `cronjob_manage`, `process_manage` and the shipped `tools.tool_search.defer`; Hermes release
  channels (`--set-channel`).

### Fixed

- `apply` fails when Hermes rejects a toolset (it exits 0 and prints "Unknown toolset"); invalid YAML names
  the file and line; a `bots:` model pin that beats its lane is a plan note.
- `cf` and `wrangler` run from PATH, a local npx copy or npx on first use; `doctor` never downloads.
- `model_advisor.py` counts providers available only through a credential pool, `custom:<name>` included.

### Tests

- QA pass merged: real-hermes tests run whenever `hermes` is on PATH; the fake's toolsets match real Hermes;
  the web fixture is the shipped manifest and test models cover every lane; a contract test fails when
  Hermes adds an auxiliary slot squadctl does not route.

## 2.0.6 - 2026-10-15

Bots keep what they learn: apply never deletes their skills, and every bot has memory by default.

### Changed

- `squadctl apply` records what it installed in `skills/.squad-installed.json` and removes only those paths
  (or `.squad-sha` copies, or symlinks into the squad source). Any other skill shows per bot as `learned`
  in `plan` and `apply` and stays.
- Built-in memory is on unless a bot sets `memory: false` (squadctl adds the `memory` toolset). Every SOUL
  has one line on what its memory holds: job pitfalls and fixes, never secrets.
- `designing-squads`: the QA lane is `kanban_request_review(reviewer=...)`; open-ended cards use `goal_mode`.

### Added

- `references/kanban.md`: Review lane, Dispatcher config (root-only keys with defaults), Goal-mode cards.
- `references/cron-and-gates.md`: `--pin`/`--unpin`, `--paused`, `--interpreter`, `--continuity`,
  `cron.catch_up_missed`, `[CRON_FAILURE]`, `cron.failure_repeat_alert_hours`, `hermes cron incidents`.
- `squadctl doctor` warns on a squad agent cron job with no model pin; `apply` restores it.

## 2.0.5 - 2026-10-15

The update watcher stops dropping section-scoped Hermes changes, and squads set no kanban cap.

### Fixed

- `watch_upstream.py` matches keywords against the bullet and its heading; every bullet under Upgrade notes,
  Kanban, Cron, Delegation, Plugin system, Skills and Profiles is priority, and priority bullets over the cap go to
  `<tag>.overflow.md` (`context.overflow`) instead of being dropped. Goal, delegation, memory providers, credential
  pools, connectors and provider plugins are priority keywords. Tested on the recorded v0.22.0 body.
- `watch_upstream.py --squads-ref` (default `HEAD`, the branch `hermes profile update` clones) replaces the
  hardcoded `main`.

### Removed

- The kanban cap: `apply --set-root-kanban-cap` and the `root` key of the apply output are gone. `squadctl doctor`
  warns on any home (root or profile) that sets `kanban.max_in_progress_per_profile`.
- Source citations, decision ids and decision-log pointers from bot-loaded files (`skills/`, `squads/`, script
  comments); `references/cost-levers.md`. A contract test keeps them out.

### Changed

- `references/delegation.md` documents `output_schema`, `images`, `steer`/`stop`, `independent_completions`,
  `fallback_providers` and `child_timeout_seconds`. `hermes-platform` finds the Hermes source through
  `hermes --version` and warns that `config get` flags valid keys outside the schema.

## 2.0.4 - 2026-10-15

The distribution ships the builder plus `web`, `marketing` and `jobs`: the web squad is web-only and
the root kanban cap is opt-in.

### Removed

- The `studio` squad (manifest, four skills, three souls). No board, profile, fixture or reference to
  it remains; `web-frontend-pro` asks the card's requester for offline renders instead of ordering them.

### Changed

- `web-frontend` and `web-frontend-pro` keep `impeccable`, `scrollcraft`, `claude-design`, `design-md`
  and `popular-web-designs`. `hyperframes`, `dream-loop` and `auteur` are out: video rendering and
  taste, not site work.
- `building-3d-motion` gains `references/animation-libraries.md` — GSAP/ScrollTrigger, Lenis, Motion,
  three.js/R3F + drei, Theatre.js and Lottie/Rive, each with its bundle cost and reduced-motion switch.
- `squadctl plan` and `squadctl doctor` never propose `kanban.max_in_progress_per_profile`; `apply
  --set-root-kanban-cap` is the only writer and runs on the user's ask (V-12).
- Squad `version` 3.1.1 in `web`, `marketing` and `jobs`.

### Fixed

- Stale references: `start_search.py --lead` is `--manager`, the marketing templates are named by the
  skill that owns them, `site-contract` names `check_site.py`, and the review-round wording in the
  jobs and web lenses and evals matches the rules that cap rounds.

## 2.0.3 - 2026-10-15

Fixes from the builder's real `web` install, and deploys through the vendors' own CLIs.

### Changed (deploys)

- Deploys ride on the CLIs' own logins (`gh auth login`, `cf auth login`, `wrangler login`; `vercel login` only
  where a project targets Vercel). `web-deployer` no longer passes `CLOUDFLARE_API_TOKEN`,
  `CLOUDFLARE_ACCOUNT_ID`, `GH_TOKEN` or `VERCEL_TOKEN` through its environment and no longer suggests
  `vercel_mcp`; tokens stay documented as the CI/headless path only (D-036).
- `web-deployer` declares `requires.apps: [cf, wrangler, gh]`. `squadctl doctor` reports each required app
  (PATH, the macOS app path, or `npx --no-install` for an npm-packaged CLI) and then its stored login, reading
  only the exit status of `gh auth status` / `cf auth whoami` / `wrangler whoami` — no account, masked token or
  other probe output can reach a check.
- `deploying-sites`: `cf` first (`cf cli search` before any remembered form, `cf schema`, `--dry-run`), Wrangler
  only for what `cf` lacks or for a project that ships a Wrangler config (then `cf migrate` before any
  `cf dev|build|deploy`); `deploy.md`'s third field is `creds` (logins by name, never values).

### Fixed

- squadctl `ensure_board`: inside a Kanban worker (delegated child context) it checks
  `hermes kanban boards list` first and reports "pending owner action: boards create"
  only when the board is actually missing.
- Credentials: `apply --yes` copies a provider's API key (name and value, never printed)
  from the root source into the bot's profile env file (mode 600); `doctor` checks per
  bot that the provider's key is present in the profile env file or the profile auth
  store, and `models ok` no longer passes for a bot that cannot authenticate.
- model_advisor: provider detection unions every probe (in-process, runtime,
  `hermes auth list`) with the provider key names in the root and profile env files
  (names only; values never leave the file), so a provider the first probe misses is
  still detected; key-home reporting counts the same names per scope.
- Per-card reasoning effort is documented as it really is: `kanban create`, `set-model`
  and the `kanban_create` tool carry model+provider only; the task's `reasoning_effort`
  (dispatcher passes `--reasoning`) is writable only from the kanban dashboard. CLI
  paths: `agent.reasoning_overrides`, `delegation.reasoning_effort`, cron
  `--reasoning-effort`, or a dedicated profile (V-07).
- Version: `distribution.yaml` is the single source of truth; the builder manifest is
  versionless and `status` reads the distribution version.

## 2.0.2 - 2026-10-15

Squad structure: managers, visible bots and sections, web roles and `web-frontend-pro` (S1-S3).

### Fixed (S1)

- squadctl apply: a board created from inside a Kanban worker becomes a pending owner
  action instead of failing the run; a provider that is a user plugin of the builder is
  copied into each bot's profile (and `doctor` flags a missing copy); `mcp add` answers
  the real prompt order and fails loudly when the server does not land enabled; a
  provider change clears the stale `model.base_url`/`api_mode`; the machine-wide
  `kanban.max_in_progress_per_profile` is reported by plan and written only by
  `apply --set-root-kanban-cap`; the provider key name is an owner note, never read;
  `doctor [<squad>]` filters to one squad.

### Changed (S2)

- model_advisor: per-provider auto-detection with key-home reporting, local
  `providers-exclude.txt` (detected, never recommended) and role lanes across families
  (`manager`, `frontend`, `design-pro`, `code-complex`, `code-routine`, `review`,
  `deploy`, `research`, `digest`, `aux`, `vision`) with alias compat for deprecated
  lane names.

### Changed (S3)

- Managers (C-11): exactly one manager per squad, profile name = the squad key, title
  `<Name> manager`; workers are `<key>-<role>`. The manifest field `lead` is now
  `manager` and role `lead` is `manager`; lane `lead` is `manager` in every shipped
  manifest (the aliases stay so older manifests resolve).
- All bots are visible: squadctl files the Desktop sections `Managers` (managers) and
  one section per squad (workers) through `ui_meta.hermes-bots` (V-12).
- Web squad: canonical lanes (`manager`, `frontend`, `code-routine`, `review`,
  `deploy`); `web-backend` runs `code-routine` and the manager pins the `code-complex`
  model per card on hard problems; optional `web-frontend-pro` (lane `design-pro`,
  installed only with `squadctl apply web --with web-frontend-pro`) with the new
  `building-3d-motion` skill (three.js/R3F, GSAP, Blender pipeline, perf budgets and
  fallbacks).
- `deploying-sites` refuses to deploy without the project's `deploy.md` (target,
  command, env names, rollback; template provided).
- `designing-squads` holds the squad Rules (naming, visibility, cap, credentials,
  skill sources) and the Topology (delegate_task subagents vs Kanban workers; single
  bot with or without a board; one board per squad, one Project per repo).

### Fixed (release gate)

- squadctl: provider plugins installed at the root home are copied like builder ones;
  providers with no API-key env var (OAuth, external process) get no credentials note.
- squadctl `inventory`: documents the local fleet read-only (C-12).
- hermes-platform references: tool-search bridge lists `tool_describe`; `message_agent`
  also reaches a Bot Chat opened from the CLI; per-profile credential and provider
  plugin resolution added.

## 2.0.1

- release.py: `private` gate blocks local-only names listed in the maintainer's `local/private-terms.txt`.
- contributing-upstream: never publish local fleets.

## 2.0.0 - 2026-10-15

Full redesign as a profile distribution (see `docs/decisions.md`).

### Added

- The repo root is the builder's profile distribution: `hermes profile install ... --name
  builder --alias`, updated with `hermes profile update builder` (V-01).
- `squadctl` (`plan`, `apply`, `uninstall`, `status`, `doctor`, `project`, `chain`) with an
  idempotent plan, OK, apply flow (V-10).
- `model_advisor.py` (lane table per bot from the user's providers), `catalog_search.py`
  (plugins, skills, MCP, connectors), `skill_lint.py` (format gate), `kanban_chain.py`
  (chain to dependent cards), `gate_lib.py` (wakeAgent helpers), `watch_upstream.py` (daily
  zero-LLM update gate) (V-08, V-09, V-14).
- `scripts/hpy` runs every tool under the Hermes runtime interpreter (no PyYAML needed);
  `scripts/release.py` gates maintainer pushes to main.
- `scripts/board_watch.py`: a `<key>-watch` cron on every manager posts blocked and stale cards
  to the manager's Bot Chat (V-05).
- Squad manifests schema 2 (`squads/_schema/squad.schema.json`) with bots, chains, cron
  gates and per-card lanes.
- Ten builder skills under `skills/`, including `hermes-platform` (18 verified Hermes
  reference topics with citations) (V-09).
- `scripts/migrate_v1.py`: detects a v1 install (legacy profiles, `~/Hermes/projects/*`,
  `deliver.py` crons), registers the folders as native Projects, removes the deliver crons and
  archives the orchestrator into `local/backups/`; `--dry-run` and `--json`.

### Changed

- One visible manager per squad replaces the global orchestrator; workers are hidden and run
  one card at a time (V-02, V-12).
- Native Hermes Projects replace imposed `~/Hermes` folder layouts (V-04).
- Kanban notify and `bot-chat:<manager>` delivery replace `deliver.py` and the outbox (V-05).
- Profiles are created with `--no-skills`, pruned per role; squad skills are copied with a
  sha marker (V-06).
- Real, tested scripts replace prose scripts (V-03).
- The jobs analyst merges into the scout; review work pins the review lane per card (V-17).

### Removed

- `base/`, `START-HERE.md`, `README.es.md`, `00-evaluation/` (decisions condensed in
  `docs/decisions.md`), the v1 prose migrations (replaced by `scripts/migrate_v1.py`).