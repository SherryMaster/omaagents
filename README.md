# OmaAgents

AI coding agent usage for the [Omarchy](https://omarchy.org) bar. One icon
shows your Claude Code / Codex session and weekly limits; click it for a calm
glance at limits with pace, today's tokens and API-equivalent cost, and one
step further for a details report: any period, models, sessions, cache hit
rate and cost mix.

Supports **Claude Code**, **Codex** and **Fireworks** (prepaid balance), and
pools of accounts behind [CPAMC](#account-pools-cpamc): pooled limits, every
account's own windows, one-click kicks for any of them, and one-click sign-in
for accounts whose login died.

## Install

```bash
omarchy plugin add https://github.com/SherryMaster/omaagents --enable
```

Then put it in your bar with `omarchy plugin enable io.github.sherrymaster.omaagents`
(or pick it in the bar settings). Update later with
`omarchy plugin update io.github.sherrymaster.omaagents`.

**Requires** an Omarchy release that ships the agent usage collectors
(`/usr/share/omarchy/bin/omarchy-agent-usage-*`), Python 3, and `jq`. Claude
limits need a signed-in Claude Code CLI; Codex limits need a signed-in Codex
CLI. Usage never leaves your machine except the providers' own limit
endpoints that the Omarchy collectors already call.

**CPAMC pools** also want the companion tools in [`tools/`](tools): run
`tools/install` from the plugin folder once
(`~/.config/omarchy/plugins/io.github.sherrymaster.omaagents`). It symlinks
`codex-kick`, `claude-kick`, `cpamc-login` and `cpamc-claude-models` into
`~/.local/bin`, so plugin updates update them too, registers the
`cpamc-login://` link the CPAMC dashboard's sign-in button uses, and starts
the 10-minute login watcher and model-list refresh.

## How it works

The panel is strictly a display: it watches the usage records that
`bin/usage-update` writes to `~/.local/state/omarchy/agents/usage/` and draws
whatever appears there. `Panel.qml` owns the bar button, the popup, keyboard
and IPC; `GlanceView.qml` and `DetailsView.qml` are its two pages, built from
`components/`; `Analytics.js` holds every calculation (pricing, periods,
summaries, charts) as plain functions tested in `tests/`; `Main.qml` discovers
and watches the records (and handles the optional cross-device aggregation);
`Agent.qml` is the per-record file watcher.

## Panel

The popup has two pages. The first answers "how am I doing" without a click;
everything deeper is one step away.

**Glance**

- **Header** — the agent's mark and name, the signed-in account email, and
  the plan with its renewal countdown ("PRO · RENEWS IN 30 DAYS"). Auth and
  endpoint problems replace the plan line and repeat in a card. On the right,
  one small chip per enabled agent. With synced numbers the email line adds
  "· N devices".
- **Limits** — each allowance's percentage used, a meter with a pace tick
  (where usage would sit if spread evenly over the window), and "Resets in …
  · on pace / N% under / ahead of pace". Prepaid agents show their credit
  balance instead. Under the meters, how old the limits are ("Updated 40s
  ago"), and when the provider refused the last check, why and when the next
  one happens ("· rate-limited, retrying in 45s").
- **Today** — tokens and API-equivalent cost for the glance period (setting,
  default Today) over a 7-day column chart; hover a column for its numbers.
- **Details ›** — opens the report (Enter does too).

**Details**

- **Period** — one row: `Today · 7D · 30D · Cycle · All · …`. The line below
  shows the range with `‹ ›` to step back and forward by the period's own
  length (a day, 7 or 30 days, or a billing cycle). `…` is a custom range: it opens a
  calendar — click the first day, then the last (the range previews as you
  hover), or use This month / Last month / This year. Days with usage carry a
  dot, and the scroll wheel flips months. Click the range summary to reopen it. Cycle appears when a renewal date is
  known.
- **Four figures** — cost, tokens (with active days), daily average per active
  day (with a projection to renewal for the current cycle, otherwise the peak
  day), and cache hit rate with the money the cache saved.
- **By day / week / month** — columns stacked by the period's top models; the
  unit coarsens for long periods. Hover for per-model numbers.
- **Models** — cost and tokens per model with a share bar; hover for the
  input/output/cache split.
- **Mix** — a 100% bar of cost (or tokens when unpriced) by input, output,
  cache write and cache read, labelled with values and shares.
- **Sessions** — the five latest in the period; click one to expand its
  models, tokens, cost, reasoning effort, cache hit rate and last activity.

Cost rates input, output, cache-read and cache-write tokens at standard API
prices — OpenAI's for Codex, Anthropic's for Claude — as an equivalent, not a
charge. Claude's cache writes are split by TTL: 5-minute writes at 1.25x
input, 1-hour writes (Claude Code's default) at 2x. Models without a
published price show an em dash and are excluded from totals. OpenAI's
Standard rates refresh daily into
`~/.local/state/omarchy/agents/api-pricing.json` (the last good copy is kept);
bundled rates for both providers live in `Analytics.js` for offline use. The
estimate uses short-context Standard rates; the records cannot identify
long-context requests or other processing tiers.

**Account and renewal.** Claude's email and subscription start come from
`~/.claude.json`; the renewal assumes monthly billing anchored on the start
date. Codex's email is the `email` claim of the locally stored ChatGPT id
token (decoded on the machine, never sent anywhere); its renewal comes from
the account's live entitlement.

A subscription appears only when it is enabled in settings and has actually
recorded usage — on this machine or on a synced one. With one such agent
there is no switch row at all; with none, the module leaves the bar entirely
rather than sitting there with nothing to say. A CLI installed mid-session
shows up at the next refresh, so nothing polls the disk waiting for it.

That self-hiding is why the widget ships in the default bar layout: a machine
that has never run an AI coding agent draws nothing, and the icon arrives on
its own the first time a scan finds usage. Drop it with
`omarchy plugin disable io.github.sherrymaster.omaagents`.

## Account pools (CPAMC)

[CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) (CPAMC) can hold
many accounts per provider and spread an agent's traffic across them. When
it holds accounts for Codex, Claude, Antigravity (`agy`) or OpenCode Go,
`bin/account-pool` reads each one's
own limits — in parallel, read-only, with the access token CPAMC already
stores — and attaches them to the agent's record as `pool`. It never
refreshes or rewrites a credential: refresh tokens rotate, and a second
writer would break CPAMC's copy.

CPAMC is found through `$CPAMC_CONFIG`, `~/.config/cliproxyapi/config.yaml`
or `~/.cli-proxy-api/config.yaml` (its `auth-dir` and port). The agent counts
as **routed** when its own config sends traffic to that port on localhost —
Codex's `model_provider` base URL in `~/.codex/config.toml`, Claude's
`ANTHROPIC_BASE_URL` in the environment or `~/.claude/settings.json`.
Antigravity and OpenCode accounts serve whatever is pointed at CPAMC, so a
live account of theirs always counts as routed.

Antigravity accounts are read the way `agy` reads its own: Google's Cloud
Code `loadCodeAssist` (plan), `fetchAvailableModels` (the shared Gemini
allowance) and `retrieveUserQuotaSummary` (the Claude/GPT group's 5-hour and
weekly buckets). Their windows carry a `group` ("Gemini", "Claude/GPT"); an
account is only full when every group has a spent window. OpenCode Go
accounts show the rolling 5-hour, weekly and monthly meters from
`opencode.ai/zen/go/v1/usage`.

**CPAMC only.** With CPAMC set up, the panel lists CPAMC and nothing else:
only the agents it holds accounts for get a tab (`account-pool --held`
names them, and `usage-update` runs only their collectors), and only its
accounts are listed — an agent's own sign-in outside CPAMC never shows, and
its limits never stand in for the pool's. Without CPAMC every agent shows as
usual.

The pool replaces the signed-in account everywhere: the bar's
`session | weekly` figures, the header ("7 accounts via CPAMC", "POOL · 3
PLUS + 4 FREE") and the limit meters are the serving tier's averages
("3 Plus pooled"), with "2/3 have room · frees up in 1h 10m · on pace" under
each. **Not routed**, the accounts are flagged "not routed" — the agent
doesn't draw from them right now.

**One account.** With a single account to work with (disabled ones don't
count), the pool vocabulary goes away: the header shows that account's email
"via CPAMC" and "PRO · VIA CPAMC", the meters are its own windows with the
usual reset and pace line, and the section is one row without a tier header
or checkbox — the kick can only mean it. Likewise, a serving tier left with a
single account that has capacity shows that account's windows, not an
average.

**Spent and hidden accounts.** An account that can't serve shouldn't make
the pool look roomier than it is. Two rules keep the totals honest:

- *Out of reach counts as spent.* A spent window blocks the account's other
  windows of the same group until it resets. A window that would reset
  before the block lifts (or, unstarted, whose whole length fits inside it)
  can't be drawn on, so the pooled meters count it as 100%: a weekly-full
  account's untouched 5h window no longer adds a 0% to the session average.
  A window that outlasts the block (a weekly behind a spent 5h) keeps its
  real number, because its room comes back. The row itself still shows the
  raw numbers; its tooltip says "out of reach for 20h (counts as spent)".
- *Hidden accounts stay out of the totals.* A hidden account is left out
  of the pooled meters, the bar figures and the "N pooled" count. It is not
  disabled: CPAMC never hears about it, so it keeps serving, stays listed,
  and is still kicked with the rest.

Accounts are hidden two ways:

| | When | Comes back |
|---|---|---|
| **Auto** (`poolAutoHide`, default `Long waits`) | it's full and can't serve for more than 6 hours (a weekly or monthly window is spent). `Any full` also hides 5h-full accounts; `Off` hides nothing on its own | by itself, the moment it frees up |
| **You** | click the eye on its row, or select rows and press **Hide** / Shift+H | when you click the eye again (or **Show**) |

Your choice beats auto both ways: the eye on an auto-hidden account counts
it anyway, and a hidden-by-you account stays out even with room. Clicking
the eye when auto already agrees just hands the account back to auto.
Choices are saved per agent and email in
`~/.local/state/omarchy/agents/pool-visibility.json`, so they survive
re-logins and restarts, and edits to that file apply at once.

How the meters read with hidden accounts:

- The meters pool the highest-priority tier that still has a counted
  account; when the top tier is all spent, CPAMC overflows to the next tier
  and so do the meters (the tier header's "serving" follows it).
- One counted account left reads as that account ("1 Pro counted · 1
  hidden"), its own reset and pace; several read as an average ("3 Plus
  pooled · 1 hidden"), and the line under each meter adds when the first
  auto-hidden account rejoins ("+1 back in 20h 34m").
- Everything spent: the auto-hidden accounts come back in, so the meters
  say 100% and when room frees up ("2 Pro pooled · all full") instead of
  going blank. Hide every account yourself (a lone account too) and the
  meters do go blank, but the agent keeps its tab and its accounts so
  you can count them again. A tab only goes away once CPAMC holds no
  accounts for that agent (its auth files are removed).
- Session, weekly and monthly windows all follow the same rules, and
  Antigravity's model groups block only their own group: a spent Claude/GPT
  weekly makes its Claude/GPT 5h count as spent, never Gemini's.
- The header adds "· 1 hidden", the accounts line "· 1 hidden", each tier
  header its own count, and the bar tooltip lists every hidden account
  (with "full, back in 20h 34m" for auto ones). Hidden rows show the eye
  slashed and their meters dimmed.

**Accounts.** Accounts group into tiers by CPAMC `priority` — the highest
tier serves while any of it has room, lower tiers are overflow and fold into
a one-line summary until clicked. Each account shows its name, plan and
state, then one line per window: its name, a full-width meter with that
account's own pace tick (where its use would sit if spread evenly over the
time its window has run; the hover tooltip says "on pace" or how far ahead
or under), how much is used and when it resets. The chevron folds an account
to its header line, which then names its fullest window ("wk 47%"); a group
of more than four starts folded. Past ~330 px the account list scrolls in
its own box. States show as glyph and word: `● in use`
(it served tokens within `inUseMinutes`, default 3), `○ idle` (no recent use;
accent-colored when its window hasn't started, so a kick would start it), `■ full · 1h 10m`, `▲ sign in →` (its login died; click to
sign in again), `– disabled`. A folded tier still says "▲ 2 to sign in".

Use is literal tokens. Codex logs every turn's tokens together with the
serving account's rate limits, and each account's reset instants are unique,
so `account-pool` matches the last 15 minutes of turns in
`~/.codex/sessions` to their accounts (tooltip: "In use — 18.2K tokens in the
last 3m"). That read is local and runs on every pass, fast ones included.
Clients that don't write Codex session logs still register through the
account's usage percent rising. A kick only starts a window, so it never
counts as use. The account Codex itself is signed in to carries `SIGN-IN`.
Hover a row for every window's numbers. With `showAccount` off, emails read
"Account 1…N".

**Kick.** Kick any account at any time, whatever its state — idle, running,
full or unchecked. Every account carries a checkbox; click rows to select
them. The action button kicks the selection, or every account that isn't
disabled or signed out when none is selected ("Kick all (2)" / "Kick 2
selected"; Shift+K does the same). A kick is one tiny request through
[`codex-kick` or `claude-kick`](#codex-kick), always sent with `--force`; on
an idle account it starts the window so it resets sooner; the button spins while it runs, the line under the list reports
what happened, and the pool is re-read at once. The button is dimmed with
the reason — in its tooltip and in plain text under the list — only when
the tool is missing, when its `--probe` fails (with the error), or when CPAMC
holds no accounts of that kind.

**Sign in again.** Click an account marked `▲ sign in →` and
[`cpamc-login`](#cpamc-login) opens that account's own browser window on
CPAMC's sign-in page; the row reads `◌ signing in…` until you click Continue
there, then the pool is re-read and the line under the list says how it went.
Click the row again to stop. The sign-in outlives a closed panel, and a
desktop notification says which window to look at.

**Claude accounts** go through the same pool, with three differences.
CPAMC's Claude files carry no plan, so it is read from the account's OAuth
profile once a day ("Pro", "Max 5x", "Max 20x"). The account Claude Code
itself is signed in to is never asked twice: the pool reuses the limits the
Claude collector just fetched (stale marker included), since Anthropic's
endpoint allows about one check per account every two minutes. And Claude
Code transcripts don't record which account served a reply, so token-based
"in use" works when one Claude account serves a routed Claude Code; with
several, an account reads as in use when its usage percent rises.

Account checks reuse a per-account cache in
`~/.cache/omarchy/agent-usage/pool-<agent>-v1.json`: Codex accounts are
re-read at most every 30 seconds, Claude accounts every 150 (Anthropic's
endpoint is strict), with a backoff after refusals. Local-only passes never
touch the network.

### codex-kick

`codex-kick` and `claude-kick` ship in [`tools/`](tools) (one script, with
`claude-kick` a symlink that picks Claude by its name); the panel finds them
on `PATH` or in `~/.local/bin`, where `tools/install` links them. A Claude kick is
a one-word Messages API request on the cheapest model with the account's
CPAMC token; its rate-limit headers report the fresh 5h and weekly windows.
The panel needs two modes from each: `codex-kick --probe` prints `{"ok": true, …}` when it works, and
`codex-kick --json --force <email…>` kicks exactly those accounts, whatever their state, and prints one
JSON object with a per-account `action` (`kicked`, `already_running`,
`limit`, `error`, `would_kick` with `-n`).

### cpamc-login

`tools/cpamc-login` signs a CPAMC account in again without the usual fight.
It runs CPAMC's own sign-in (`cli-proxy-api -codex-login -no-browser`, and the
Claude and Antigravity equivalents), so CPAMC writes the fresh tokens, but:

- it drops `prompt=login` from CPAMC's Codex link, which otherwise forces a
  full password sign-in even when the browser is already signed in;
- it opens the link in the account's own browser profile
  (`~/.local/share/cpamc-login/profiles/<email>`), which stays signed in to
  that one account. After the first sign-in there, a re-login is one click
  on Continue. Never sign out inside that window;
- afterwards it puts back the file's settings (priority, prefix, …) and
  backs up the old file to `~/.local/share/codex-cpamc-backups/relogin-*`.

**Why accounts break.** CPAMC's Codex tokens belong to the browser sign-in
they came from. Signing out of that account in a browser, or switching the
browser to another account, revokes them, and OpenAI then answers
`token_revoked`. Separate profiles keep that from happening.

**The watcher.** `cpamc-login --watch` runs every 10 minutes from a systemd
user timer. When OpenAI says an account's token is revoked (a 401 with its
own error code, never a 403 or a timeout), it parks the account: `disabled`,
a `cpamc_login_broken` marker and a "Sign in again" note, so CPAMC stops
detouring requests through it. Then it shows one notification with a Sign in
button. The panel shows a parked account as `▲ sign in →`, and a successful
sign-in puts it back in rotation.

```bash
cpamc-login                 # every account; ▲ marks the ones to sign in again
cpamc-login broken          # sign in every ▲ account, one after another
cpamc-login 3               # or a number, an email, or part of one
cpamc-login --add codex     # a new account (also claude, antigravity)
```

The panel uses `cpamc-login --json --notify <agent>:<email>`; the CPAMC
dashboard's button opens `cpamc-login://login?provider=…&email=…`.

### cpamc-claude-models

`tools/cpamc-claude-models` puts every model CPAMC serves into Claude Code's
`/model` picker under their display names (`Claude Opus 5.5`,
`Claude Opus 5.5 (High)`, `GPT 6.1 Sol`), each row's description naming the
provider (`Antigravity via CPAMC · 1M context · …`). It reads CPAMC's model
lists and writes three things into `~/.claude/settings.json`:

- `modelPicker`: one row per chat model, replacing the built-in lineup.
  The description gives provider, context window and effort range;
- `env.CLAUDE_CODE_MODEL_CAPABILITIES`: the effort levels each non-Claude
  model supports, so `/model` and `/effort` offer only those (GPT up to
  max, Gemini up to high, GPT-OSS none). Claude models keep Claude Code's
  own knowledge;
- `env.CLAUDE_CODE_MAX_CONTEXT_TOKENS=1000000` plus
  `modelSettings.<id>.autoCompactWindow`: Claude Code assumes 200k for a
  model it doesn't know, so the variable lifts that to 1M and each model's
  window brings it back to the model's real limit (GPT 6.1 500k, GPT 6 272k,
  Gemini 1M).

Image-only models are left out, and so are models the upstream answers
`not_found` for (retired Claude versions), checked once a day with the free
count_tokens call. The tool only removes what it wrote itself, so a saved
effort level stays. A systemd timer reruns it every 10 minutes; new Claude
Code sessions pick the changes up.

```bash
cpamc-claude-models            # update the settings
cpamc-claude-models --list     # show the models and what they get
cpamc-claude-models --remove   # take it all back out
```

## Data

Each agent is one JSON record in `~/.local/state/omarchy/agents/usage/`,
written by the plugin's `bin/usage-update`. That command runs one
`omarchy-agent-usage-<agent>` collector per agent — wrapped by
`bin/codex-collector` and `bin/claude-collector` for those two — and the
widget picks up any record that lands in the directory regardless of who
wrote it.

Refreshing is automatic; there is no button. Each agent with a record gets
its own queue (`UpdateLane.qml`): runs within a queue never overlap, so a
record has one writer at a time, while queues run side by side, so Codex's
few-second RPC never holds Claude back. Requests that arrive while a run is
busy merge into one follow-up instead of being dropped. One clock drives
every queue:

| | Panel open | Panel closed |
|---|---|---|
| Opening the panel | every agent refreshes on the spot | — |
| Claude and Codex local usage | every `fastIntervalSec` (5 s) | with the limits pass |
| Claude limits | every 30 s | every 2 min |
| Codex limits | every 15 s | 15 s while Codex is in use, else 60 s |
| Other agents (Fireworks billing) | `refreshIntervalSec` (5 min), and on open if older than a minute | `refreshIntervalSec` |

Local passes never touch the network: they reuse the last account limits
and only reread session files whose size or mtime changed.

**Collector overlay.** Claude, Codex and Local run Omarchy's own packaged
collectors through `bin/collector-overlay`, which loads each one as a Python
module and wraps a few of its functions instead of rewriting its source, so
an Omarchy update that moves code around no longer breaks the panel. Each
extension is applied on its own; one whose target is gone is skipped with a
warning on stderr, and if the extended run fails the plain packaged collector
runs, so the panel always gets a record. The extensions: `--local-only`, a
3-second scan reuse, the Claude probe backoff, Codex's full history (not just
30 days) in its own rollout cache with per-day `dailyUsage` buckets, the
Codex renewal date, and rollouts sent through CPAMC counted as Codex's
(OpenAI models on a provider whose base URL is CPAMC's port), which the Local
collector then leaves out so they count once.

Codex's session index uses the same change detection. `bin/claude-session-enricher`
adds Claude's full per-day, per-model history and the session index from the
same transcripts, caching each file's parsed messages by size and mtime in
`~/.cache/omarchy/agent-usage/claude-session-index-v1.json`. Session titles
come from Claude Code's own titles, falling back to the first prompt, and
subagent transcripts count toward their parent session.

Anthropic's usage endpoint rate-limits hard — roughly one answer every two
minutes, with 429s (carrying `Retry-After: 0`) for the rest — so Claude's
cadence is paced to that budget and `bin/collector-overlay` backs off
after a refusal (1, 2, 4, then 5 minutes, or longer when a `Retry-After`
asks for it), never probing inside the backoff.
A probe under 15 seconds old is reused. The last good limits stay on screen
marked with their age. Agents without a record yet are found by a discovery
pass every `refreshIntervalSec`. A full forced scan remains available through
`bin/usage-update --force`.

Adding an agent therefore never touches this plugin: ship a collector that
prints the record contract (see the `claude` and `codex` collectors in
`bin/`), and the panel gains a tab. An `assets/<id>.svg` mark is optional —
with an `assets/<id>-light.svg` twin if the mark needs a dark variant for
light surfaces. Agents this plugin ships no mark for use Omarchy's own (in
`/usr/share/omarchy/shell/plugins/agents/assets/`), and the bar glyph stands
in when neither has one.

| Collector | Limits | Local stats |
|---|---|---|
| `claude` | Anthropic's OAuth usage endpoint (5-hour session + 7-day weekly) | `~/.claude/projects` transcripts, opencode sessions on an Anthropic provider, plus `stats-cache.json` and `history.jsonl` as fallback |
| `codex` | The Codex app-server RPC | native Codex CLI session files (plus pi and opencode sessions) |
| `fireworks` | Estimated prepaid balance: configured funding minus rated account costs | Fireworks billing API, grouped by day and model for the last 30 days |

Claude limits need a signed-in CLI; without credentials the panel says so and
falls back to local stats only. A non-default Claude directory is honored via
`CLAUDE_CONFIG_DIR`, Codex via `CODEX_HOME`. Fireworks reads
`FIREWORKS_API_KEY` and `FIREWORKS_ACCOUNT_ID` first, then
`~/.fireworks/auth.ini` (which `firectl set-api-key` creates), then the key
opencode stores in `~/.local/share/opencode/auth.json` when Fireworks is
signed in there.

### Fireworks balance

The collector first asks the account's `:getBalance` endpoint for the real
prepaid ledger. That endpoint exists but is permission-gated, and as of
August 2026 no console-issued API key passes it — Fireworks appears to
reserve it for the dashboard session. The probe stays because it is cheap
and the live figure lights up automatically if Fireworks ever opens it to
keys. Until then the collector falls back to estimating the balance from
configuration in `~/.config/omarchy/agents/fireworks.json`:

```json
{
  "accountId": "",
  "fundedAmount": 20,
  "fundedAt": "2026-07-01"
}
```

Set `fundedAmount` to the credits purchased and optionally `fundedAt` to the
purchase date; with no date, the collector uses the account creation time. It
subtracts rated account costs and the panel labels the result as estimated.
For a later top-up, increase `fundedAmount` by the new credit while keeping
the original `fundedAt`, so both the funding and spend still cover the same
period. `accountId` only matters when one API key can access several
accounts. Without a configured `fundedAmount` the tab still shows token
usage, just no balance. With a live ledger, `fundedAmount` is optional and
only adds the meter and the spent-of-funded line under the real figure.

## Interactions

- Bar: provider logo followed by session and weekly percentages used (`5% | 10%`).
  A missing window is omitted; no limits shows `—`. Left-click opens the panel
  (which refreshes it), right-click refreshes the selected agent without
  opening; middle-click has no action.
- Bar figures and popup limit meters share colors at 25%, 50%, 75%, 90%,
  and 95% used: green, teal, lime, amber, orange, then red.
- Failed refreshes retain last known limits and mark them stale, with their
  age, in the bar tooltip and under the meters. Automatic refresh continues.
- Glance: `h`/`l` or the header chips switch agent, `r` refreshes, Shift+K
  kicks the selected (or every live) pooled account, Shift+H hides the
  selected accounts from the pooled totals (or shows them again when all are
  hidden), Enter opens Details, Esc closes. Clicking an account marked `▲ sign in →` signs it in again.
- Details: `←`/`→` step the period, `1`–`5` pick Today/7D/30D/Cycle/All,
  `j`/`k` scroll, Esc or Backspace go back. Closing the popup returns to the
  glance.
- Tab moves to the neighbouring bar panel, as everywhere in the shell.
- IPC: `omarchy-shell omaagents <open|close|toggle|refresh|next|details|kick>`,
  and `omarchy-shell omaagents login <codex|claude> <email>` to sign an
  account in again (again cancels).
- IPC for the pooled totals, matching an email, id, or a unique part of
  either: `omarchy-shell omaagents hideAccount claude a@b.c` leaves it out,
  `unhideAccount` counts it (even while auto-hidden), `autoAccount` hands it
  back to auto-hide, and `hiddenAccounts` lists what's hidden or overridden.

## Settings

Settings live in the widget's entry in `~/.config/omarchy/shell.json`. The
top-level keys can be set with
`omarchy bar set io.github.sherrymaster.omaagents <key> <value>`:

| Key | Default | What it does |
|---|---|---|
| `glancePeriod` | `"Today"` | Period on the glance: `Today`, `7D`, `30D` or `Cycle` |
| `showAccount` | `true` | Show the account email (turn off for screen sharing) |
| `inUseMinutes` | `3` | A pooled account reads "in use" while it served tokens within this many minutes |
| `poolAutoHide` | `"Long waits"` | Leave spent pool accounts out of the totals: `Long waits` (out for more than 6 hours), `Any full`, or `Off` (only the ones you hide) |
| `refreshIntervalSec` | `300` | Refresh of agents without a faster cadence (Fireworks billing), and discovery of new ones |
| `fastIntervalSec` | `5` | Claude and Codex local usage refresh while the panel is open |
| `syncMode` | `"Off"` | `"On"` writes this machine's snapshot and merges the others |
| `syncDir` | `""` | A folder synced by Syncthing, Dropbox, rsync, … |
| `syncFileName` | `<hostname>.json` | This machine's snapshot file |
| `syncDeviceId` | hostname | Stable device name inside the snapshot |

Numbers need `--json`, or they land in `shell.json` as strings:

```bash
omarchy bar set io.github.sherrymaster.omaagents fastIntervalSec 5 --json
omarchy bar set io.github.sherrymaster.omaagents syncDir '~/Sync/agent-usage'
```

Per-agent enablement is nested, and `set` writes its key literally rather
than walking a dotted path — so pass the whole `providers` object as JSON (or
edit `shell.json` directly):

```bash
omarchy bar set io.github.sherrymaster.omaagents providers '{
  "claude": { "enabled": true },
  "codex": { "enabled": false },
  "fireworks": { "enabled": true }
}' --json
```

`enabled` defaults to `true` for every discovered agent; set it to `false` to
hide a subscription that is installed. Disabled agents are also skipped when
the records regenerate.

With `syncMode` on, every `*.json` snapshot in `syncDir` is merged, so today,
the last 7 days, and the all-time totals cover every machine you code on —
active days are unioned by date rather than summed. Rate limits stay
per-account and are never merged. A record may declare `"scope": "account"`
when its stats are account-global rather than machine-local (Fireworks'
billing API); those merge by taking the widest value instead of summing, so
the same account synced from two machines is not counted twice.

One caveat on "all-time": the Codex collector only reads native session files
touched in the last 30 days, and Fireworks requests the last 30 days from its
billing API, so their totals and day counts cover that window. Claude's cover
every transcript still on disk.

Subscription countdowns use the selected Codex account's live ChatGPT
entitlement, fetched during account refreshes. The next renewal
(or access end for a cancelled subscription) is cached per account; local
usage passes reuse that date without making network requests. The panel
recalculates every second while open,
showing full days, then hours below one day, then minutes below one hour.
Offline refreshes retain a valid cached date. Past login-token dates never
produce an expiry message or an invented future billing period.

## Credits

Started as a clone of Omarchy's built-in `omarchy.agents` bar plugin and its
usage collectors ([basecamp/omarchy](https://github.com/basecamp/omarchy),
MIT). Rebuilt with a two-page panel, Claude daily history, sessions and cost,
account display, and the analytics library.
