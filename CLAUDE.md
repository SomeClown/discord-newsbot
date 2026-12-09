# discord-newsbot

A Discord bot that reads the internet every morning so a ~50-person server
doesn't have to: daily AI-summarized news digest for Borderlands 4, Palworld,
and Diablo IV, plus `/news recent` and `/news search` commands.

- **Design (source of truth):** `docs/design.md`; §15 (with its "As built") is the current, public-app design, and it supersedes the single-server parts of the older sections (marked where they apply). §16 (SHiFT code details, v3.1.0) sits on top of it, and its "As built (2026-10-09)" supersedes the approved text above it where they differ.
- **Current plan:** `docs/plans/2026-10-23-industry-news.md` (v3.3.0, 11 tasks plus 4 qa fix batches, built 2026-10-23 and 24, PR #71, in production since 2026-10-24; design `docs/design.md` §18 with its "As built (2026-10-23)"). Before it: `docs/plans/2026-10-22-terminal-look.md` (v3.2.0, 8 tasks, built and qa'd 2026-10-22, PR #65, in production since 2026-10-22; design `docs/design.md` §17 with its "As built (2026-10-22)"). Before it: `docs/plans/2026-10-09-shift-details.md` (v3.1.0, 12 tasks, released and in production since 2026-10-19; its §9 is the release runbook). Before that: `docs/plans/2026-09-30-public-app.md` (v3.0.0, 18 tasks, all done; D1 to D15 are the owner's decisions). The v1 plan, `docs/plans/2026-09-23-v1-implementation.md`, is history: the owner accepted every SPEC-DEV default in its section 4 on 2026-09-23 (digest at 09:00 America/Los_Angeles).
- **Tooling:** Python 3.14, plain `venv` + `pip` (no uv; the owner knows pip and that's the point).
  Setup: `python3.14 -m venv .venv && source .venv/bin/activate && pip install -r requirements-dev.txt && pip install -e . --no-deps`.
  `requirements.txt` is the lock file; regenerate it with `scripts/lock.sh`, never by hand.
- **Gate:** `ruff check . && ruff format --check . && pytest -q` (venv active). About 17,300 tests, several minutes locally and about 10 in CI; expect only the 2 APScheduler xfails, and check pytest's real exit code. CI's count is lower (about 16,900 passed, 415 skipped) because at least 302 of the skips are differential tests that need old commits, which its shallow checkout doesn't have; that's deliberate. The suite never touches the real network: `tests/network_guard.py` answers every DNS lookup with a test address and makes a real connection raise, *and* records the attempt so a test fails at teardown even if the code under test swallowed the error (the collectors catch `Exception`, so the raise alone once let a blocked connection pass as an ordinary "source failed"). `@pytest.mark.real_network` opts a test out; `blocked_attempts.acknowledge()` is for a test that blocks one on purpose.
- Any prompt change needs an owner-reviewed `/newsbot preview` before merging.
- **Releases:** every release updates `CHANGELOG.md` (move `[Unreleased]` into the new `[X.Y.Z] - date` section and add its compare link; Keep a Changelog 1.1.0, admin- and self-hoster-visible changes only) and the README's "What's new" in the release PR, then publishes the version's section as a GitHub Release after the tag: `gh release create vX.Y.Z --verify-tag --title "vX.Y.Z" --notes-file <section>`. Each section stands alone so it pastes as release notes. Steps in the README's "Releasing".
- **Status:** the bot is public. Production runs the version in `TAG` on the Droplet (see `docs/deploy.md`); the rollback for each release is in `CHANGELOG.md` and `docs/history.md`. Release, config-change and incident history, with the owner's decisions and their reasons, is in `docs/history.md`; read the matching entry before touching a feature it covers.
- **Servers:** Rage Quit Tavern (friend's server, comped, guild 1401806745898061824), PacketQueue (owner's home server, 1552824311608512532, owner alerts in `#prod-alerts`), PacketQueue Dev (dev bot test server, 1555333346664517722). Never send dev-bot test traffic to PacketQueue.
- **Project site:** `site/` via GitHub Pages (project page, privacy policy, terms). Update the policy if the bot starts storing anything new about users.
- **Prod config gotcha (v3):** `admin_channel_id` stays Rage Quit Tavern's own admin channel (the import copies it into their row), and the owner's bot-wide alert channel is its own key, `owner_channel_id`, which must be in `home_guild_id` (PacketQueue, D9: 1552824311608512532). Prod's config keeps `admin_channel_id` as in v2.2 and adds `home_guild_id` and `owner_channel_id`. With `owner_channel_id` unset the owner alerts fall back to `admin_channel_id`, which is right for single-server self-hosts and v2-shaped files and wrong for prod. Also: `comped_guild_ids` holds Rage Quit Tavern and, since 2026-10-21, the friend's survival-games server (924768641021530243), never the home server (how to comp a server, and how to take a comp back: `docs/deploy.md` §19). Every comped server's games go into the prompt's game list, so the second server lengthened Rage Quit Tavern's list; the owner checked Rage Quit Tavern's `/newsbot preview` on 2026-10-22, after v3.1.3 was deployed, and it looked right (Haiku 5.5's first summaries in prod). Their summaries aren't shared, since the two servers follow different games, so each pays its own Claude cost (about $0.01 per game per day). The catalog must keep Borderlands 4, Palworld, Diablo IV first, in that order, for the same reason.
- **Rage Quit Tavern's news channels are read-only (owner, 2026-10-31):** the bot's channels (game channels, `#shift-codes`, industry news if on) sit in one category where @everyone is denied Send Messages, Send Messages in Threads and both Create Threads permissions; reactions stay on. The bot's role has its own category allows (View Channel, Send Messages, Embed Links) plus Mention @everyone on `#shift-codes`, and the admin role has View Channels, Send Messages, Manage Channels and Manage Permissions there (Discord refused the @everyone change until it did). So a permission alert from that server most likely means one of the bot role's allows went missing, say after a channel sync; put it back, no restart needed. Discord can't show a custom message to someone without Send Messages, so the "post in #the-speakeasy-lounge instead" note is each channel's topic and a pinned message; the lounge and the admin channel stay open. AutoMod (which can show a custom block message) was considered and turned down: it can only exempt channels, not target them, so every new channel would need exempting.
- **CI health (2026-11-03; #86, #87, #90):** `main` was never red. Of the 21 red runs since 2026-10-08, 18 were Dependabot bumping half of a pair that pins the other exactly (`httpx2` with `httpcore2`, `pydantic` with `pydantic-core`), so `.github/dependabot.yml` now groups them. One was a timing flake on #74, and two were summary tests on 2026-10-09 that haven't come back and weren't investigated. #85 then flaked the same way. The flakes shared a shape: healthy work and a real-time limit competing on a busy runner. A measurement showed no stall after a cancelled guild, so a stalled runner is the likely cause, not a proven one. The fix is a longer limit plus `FakeChannel.slow`, a real delay on a healthy send, longer than the old limit, so the tight limit can't creep back unnoticed.
- **Never run `docker compose ... config` (or anything that resolves `env_file`) against the real `.env`/`.env.dev`.** It prints every secret in plain text. Lint compose files against dummy env files in a scratch directory. (Learned the hard way on 2026-09-24; all four dev credentials had to be rotated.)
- **Never run two bot processes with the same token.** Both receive every interaction and race; the loser logs `Unknown interaction (10062)`. Stop the local dev bot before starting the Droplet copy, and vice versa. On macOS the process shows as `Python -m newsbot` (capital P), so `pkill -f "python -m newsbot"` misses it. A dev bot can also be running as a Docker container (`docker ps`; Docker Desktop's CLI is at `/Applications/Docker.app/Contents/Resources/bin/docker` if it isn't on PATH): check both before starting one. A `docker-compose.dev.yml` container from 2026-09-26 ran unnoticed for 33 hours alongside the native dev bot.
- **Content policy (owner, 2026-09-24):** guides and walkthroughs, deals and sales, and Shift/redeem codes are all wanted in the digest. Don't tune the prompt to drop them.

## To-do

Open work first, then the parked ideas, then everything finished, kept because the reasons are worth having. Reshuffled 2026-11-04 from a list that had been "ranked by effort" since 2026-09-26 and had long since stopped being ranked by anything. Deploy windows, for anything that restarts the bot: never 09:00–09:15 America/Los_Angeles, and avoid about 07:55–08:05 (quote time).

### Next release

- **Python 3.15 base image** (Dependabot #97, open): its own piece of work, with a local image build and a real run, not a drive-by merge.
- **Take the Reddit code out** (see Later or parked; the owner chose to keep it out of v3.5.0).

### Droplet (owner runs everything; record in `docs/deploy.md` §16)

- **Delete the 2026-10-25 snapshot** once the owner's happy; the tidy that needed it is done.
- **Delete `config.pre-gta6.yaml`** from `/opt/newsbot` after a clean week, about 2026-11-25 (the Grand Theft Auto VI entry, 2026-11-18).
- **Delete `config.pre-quote-off.yaml`** from `/opt/newsbot` about 2026-11-25 as well (the daily quote switched off, 2026-11-18; see the entry under the catalog notes). It's a copy from after the GTA VI edit, so it goes stale with the next config change; turning the quote back on is one word in `config.yaml`, not a restore.
- **Delete `config.pre-reddit-drop.yaml`** from `/opt/newsbot` after a clean week, about 2026-11-28 (the Reddit sources taken out of prod's config, 2026-11-21).
- **Delete `config.pre-bl4-quotes.yaml`** from `/opt/newsbot`, on or after 2026-11-05. Kept on purpose: `data/newsbot.pre-public-20261019.db` (the undo for going public), `config.pre-lounge.yaml` and `config.v1.yaml`. Also to delete: `data/newsbot.pre-purge.db` if a bad batch was ever purged (plan §9).
- **Repair cloud-init** (found 2026-11-04): `cloud-init-main` fails on every boot, so the system reads `degraded`. Stale local diversions of two DigitalOcean files are the cause; `cloud-final` also failed once and isn't fully explained. Not urgent. Take a fresh snapshot first, because a working cloud-init might re-run first-boot steps.
- **DigitalOcean agents' apt repos** (found 2026-11-04): `do-agent` 0.5.1 and `droplet-agent` 1.4.3 get no updates (current: 3.9.4 and 1.4.4), because their only configured source is dead. Moving means running DigitalOcean's install scripts as root, one at a time. Owner to decide; nothing's broken today.
- **`pool-league-scheduler`'s own docs** still describe its venv and Pi-hole as live; the venv went on 2026-11-04, and `league.db`, the `/root` copies and the legacy `DATABASE_URL` line are still to clear out, per its Decommission steps.
- **SSH, checked 2026-11-04:** password and keyboard-interactive login are off, and 14 days of accepted logins were all key-based and all the owner's user. `PermitRootLogin` was `yes`, and is now `prohibit-password` through `/etc/ssh/sshd_config.d/00-root-login.conf` (owner, 2026-11-04). `fail2ban` and UFW are off on purpose: with keys only, the steady login attempts are noise.
- **Before any planned reboot,** run the TTM check in `docs/deploy.md` §16. Not a task, a habit: a `qxl` display bug hung a reboot on 2026-11-05 for about 25 minutes.

### Checks only the owner can close

- **After v3.5.0 (deployed 2026-11-22):** the 21:00 PT owner report in `#prod-alerts` should carry the new `Claude spend:` line; the 2026-11-23 digests are the first real summaries on anthropic 2.10.0, so read a few (and see whether a story talks about its own source item again); the next SHiFT code shows the new log fields (`pinged: true` for a turn whose only ping was a follow-up).
- Masked links on a phone once the new digests post (v3.4.0).
- The Anthropic console for the industry calls' spend, and PacketQueue's first industry post (v3.3.0).
- New servers joining (`#prod-alerts`, `/owner servers`). Still worth watching.

### Later or parked

- **Take the Reddit code out** (2026-11-21): `newsbot/reddit.py`, the rotation and backoff in `pipeline/collect.py`, the codes-only default for reddit.com, `reddit_rotation_hours`, and the tests around them (`tests/test_reddit_rotation.py`, much of `tests/test_codes_only.py`). Nothing can use it since Reddit retired its feeds. Keep `codes_only` itself if another source wants it (mentalmars' table has its own type). A config that still sets `reddit_rotation_hours` has to keep loading, or the release is a breaking one.
- **Parts 2 and 3 of the public app:** bring your own key, and a paid Discord subscription, possible only after verification at about 75 servers (nothing submitted yet; see the status entry above).
- **Part 3 and Reddit:** the Reddit access request promised that Reddit data would not be used in any paid feature without Reddit's written approval. If a paid tier ever arrives, SHiFT codes spotted on `r/Borderlands4` must stay out of it unless that approval exists.
- **Later, from the v3.1.0 SHiFT details design** (on hold: the owner wants to think through the direction first, 2026-10-23; nothing designed yet) (`docs/design.md` §16, 2026-10-09): read a code's reward and expiry out of every source's free text (Reddit, Bluesky search, press), not just mentalmars' tables and Gearbox's official posts; and (done as v3.2.0, above, as terminal text with no images or color) a bigger beautification project.
- **Later: a self-hosted link shortener** (owner, 2026-10-29; an option for future expansion, nothing designed): Shlink (or similar) on the Droplet behind the host nginx, on a short domain of the owner's, so short links and their click counts stay in-house instead of with a third party. Possibly part of monetization (click numbers a paid tier could show its servers, or the owner could show sponsors), possibly just to keep everything in-house. Costs: the domain, one more service to back up and update, and every posted link depending on the Droplet being up; a privacy-policy update for the click records. Sizing from the link counts above: about 600 new links a month now, at most about 5,300. Masked links (v3.4.0, above) are built first and may make it unnecessary for compactness alone.
- **Later: X (Twitter) as a source** (owner, 2026-10-29; researched 2026-10-31; **parked by the owner 2026-10-31**, see the last point): Gearbox posts most SHiFT codes on X, which isn't a source (see the finished entry on prod SHiFT alerts), and Pocketpair and some other studios post their news there too. What the research found, from X's own docs (docs.x.com pricing, Developer Policy, display requirements):
  - **Cost is small.** The API is pay-per-use since February 2026 (Basic's $200/month tier is retired, no free reads): $0.005 per post returned, $0.010 per user lookup, the same post not charged twice in one UTC day, a cap of 3 million post reads a month. Reading 3 Gearbox and Borderlands accounts hourly with `since_id` comes to roughly 1,000 posts a month, about $5; about 25 official game accounts for news, about $20. Whether an hourly poll that returns nothing costs anything isn't stated (it's billed per post returned, so probably not).
  - **The terms are the real question.** The Developer Policy says pay-per-use is for "hobbyists, prototyping, early-stage integrations, and limited end-users"; beyond that, an Enterprise plan (third-party sources say about $42,000 a month). A public bot in any number of servers may not count as limited, so ask X's Policy Support before shipping it, the same trap Reddit's terms were.
  - **Showing posts is heavy; reading codes is light.** Displaying a post means unmodified full text, the X logo, the author's picture, name and @handle, a linked timestamp and edits shown as they happen, which a digest summary can't honor. Stored X content has to be kept current and removed within 24 hours of a deletion. A codes-only reader (extract the code, keep the post's URL, show "via Gearbox on X") avoids most of that; news from X would mean posting the link and letting Discord unfurl it, not summarizing it.
  - **Does it add anything? Barely, so far (owner's prod query, 2026-10-31).** Two new codes from 2026-10-19 to 10-31, neither seen by an official source: one reached mentalmars and the Bluesky search in the same pass (confirmed at once); the other was on Bluesky at 08:10 UTC and mentalmars at 13:10, so it posted unpinged and its ping waited 5 hours. The code itself was in the channel at once either way; X would only have moved one ping earlier, about one code a week. Recommendation: park it, and look again if codes start going a day without a second source (mentalmars stops updating, say). (Query gotcha: `alerted_codes.pinged` is always 0 in v3; per-server pings live in `guild_code_posts` and `guild_code_followups`.)
- **Follow-ups not done** (none block the rollout): move SHiFT delivery into its own job if the bot gets big (it runs inside the collection hook's 120-second budget, so at about 170 or more SHiFT-enabled servers a big code drop drains over several hourly passes; v3.1.0 brings that day sooner, because the edit reserve makes a drop span more messages and the edit pass shares the same budget, and the 170 figure hasn't been re-measured); and the load test fakes Discord (about 50 sends a second overall, 5 per 5 seconds per channel), so its timings describe the bot's pacing and not Discord's real limits.
- **Parked small fixes** (found in the v3.4.x builds' reviews, 2026-10-29; none urgent):
  - A lone surrogate in a URL path (`http://a.com/\ud800`) makes `canonicalize()` raise `UnicodeEncodeError` at `quote(...)`, and `_shown_link`, `_link_line` and `_headline_line` raise with it. Predates v3.4.0; it needs a feed item carrying one.
  - A non-string Brave `description` still reaches `clean_text` (title and URL are checked since v3.4.2; the description predates that).
  - Content farms: `explicit.bing.net` thumbnails are deliberately kept; add them only if farms start using them. Off-topic company blogs (one SEO post on a software company's blog came through for Wardogs on 2026-10-30, never became a story) go into prod's `exclude_domains` if the same few keep recurring; no code for them.

### Finished

See `docs/history.md`, "Finished".

## Documentation voice (read this before writing a docstring)

The owner wants the code documented thoughtfully, in their own voice: plain,
literate, a little irreverent, and quickest to laugh at itself. Think of a
senior engineer who has been paged at 3 a.m. by their own clever code and has
made peace with it. The full voice guide is the owner's `my-writing-style`
skill (`references/registers/code-comments.md` and `references/ai-patterns.md`
there); what follows is the code-sized version. If this section and the skill
ever disagree, the skill wins.

**Accuracy first, jokes second.** A docstring's job is to tell the next reader
what the thing does, why it exists, and what will bite them. The humor rides
along on top of that; it never replaces it. If a joke would make a comment
less clear, cut the joke. Nobody debugging a failed digest at 9:04 a.m. wants
to decode a pun.

**Where the voice goes:**
1. **Module docstrings** get the most personality: a short paragraph on what
   the module is for, why it's shaped the way it is, and (where true) the
   dead end we tried first. This is where an analogy earns its keep.
2. **Public function and class docstrings** are mostly straight: one-line
   summary, then args/returns/raises where they aren't obvious from type
   hints. A dry aside in parentheses is welcome when something is genuinely
   odd.
3. **Inline comments** explain *why*, never *what*. They are where the
   self-deprecation lives: "This retry exists because I assumed the feed would
   always be valid XML. It is not. It never was." A short sentence-case label
   over a block of several lines ("# Format and print the digest header") is
   fine; narrating single obvious lines is not.
4. **README and runbook** read like a person explaining the project to a peer
   over coffee, not like a product page.

**The grain of the voice:**
- First person is fine ("I", "we"); the author is in the code.
- Contractions always. Plain words over clever ones, except when an
  unexpectedly fancy word ("ostensibly", "vagaries", "proverbial") is the joke.
- Self-deprecation lands on the code and its author. Never on the reader,
  the server's members, or anyone trying to learn.
- Don't make a named company the butt of a joke. State facts about third
  parties plainly ("the feed returns 403 to datacenter IPs") and let the
  facts be funny on their own.
- Admit what we don't know: "As far as I can tell, this is fine. I have been
  wrong before; see git log."
- "We" is the program and its author together: "if the token is stale we
  re-auth and try once more."
- Docstrings tell the truth about the code's state: "This needs more work",
  "prototype; the goal is to fold the three formatters into one." Deprecations
  are loud and point to the replacement: "DEPRECATED: use `send_digest()`."
- TODOs read like a status report, not a shrug: what's wrong, what's been
  tried, what's next.
- Concrete, slightly absurd analogies from outside tech are the house style
  (dedupe is "the bouncer checking whether you've already been inside
  tonight").
- Keep it PG-13. The repo may be shared with other servers.
- Em dashes rarely; colons, semicolons, and parentheses do that work.
  `--` is a dash too (not just an em dash character) and shouldn't be used
  as one either, for the same reason.
- Superlatives get softened ("one of the more fragile parts", not "the most
  fragile part").

**Hard nos:** corporate jargon (leverage, robust, best practice, deep dive,
actionable, synergy), AI-assistant filler ("It's worth noting that",
"This function simply..."), exclamation points, emoji in code comments, and
comment-per-line narration of obvious code. Also out:
- Tech-slang metaphors: load-bearing, blast radius, footgun, yak shaving,
  belt-and-suspenders, through-line, escape hatch (literal technical uses
  excepted).
- Hype words and inflated verbs: seamless, pivotal, cutting-edge, delve;
  navigate, harness, foster, streamline, facilitate, spearhead. Say the plain
  thing ("use", "lead", "help").
- Dead code and debugger lines left in (`breakpoint()`, commented-out
  blocks), and empty `:param:` stubs. Delete them or fill them in.

Humor density is roughly one light touch per module, and it lands where
something earned it: the `except` block that gives up, the genuinely odd
workaround, a labeled easter egg. A file where every comment is a bit is as
tiring as a file with none.

**Examples of the target:**

```python
"""Normalize and dedupe collected items.

Every source has its own ideas about what a URL is. Some append tracking
parameters the way toddlers append jam to furniture; some flip between http
and https depending on the phase of the moon. This module sands all of that
down to one canonical form so the database's UNIQUE constraint can play
bouncer: if you've already been inside tonight, you're not getting back in.
"""
```

```python
# Discord gives us three seconds to acknowledge an interaction. The pipeline
# takes considerably longer than three seconds, a fact I learned the way
# everyone does. Defer first, think later.
await interaction.response.defer(ephemeral=not public)
```

```python
def canonicalize_url(url: str) -> str | None:
    """Return the canonical form of ``url``, or None if it isn't http(s).

    Strips utm_* and other tracking parameters, lowercases scheme and host,
    and drops the trailing slash. Does not merge http with https; that's a
    later problem, and future me is welcome to it.
    """
```
