<<<<<<< HEAD
# PokéCal ⚡

> **Play! Pokémon TCG Event Sync for Google Calendar, Apple Calendar, and Outlook via Open iCalendar (RFC 5545 / Webcal)**

[![Python 3.12+](https://img.shields.io/badge/python-3.12+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Open Standard](https://img.shields.io/badge/RFC-5545%20iCalendar-success.svg)](https://datatracker.ietf.org/doc/html/rfc5545)

PokéCal synchronizes Pokémon Trading Card Game (TCG) tournaments—including **Weekly Leagues**, **League Challenges**, **League Cups**, and **Prereleases**—from the official **Play! Pokémon Event Locator** (`events.pokemon.com`) directly to your calendar.

Because it outputs standard RFC 5545 `.ics` (iCalendar / Webcal) feeds, **zero Google Cloud API keys, OAuth screens, or developer credentials are required**. End-users can simply subscribe via *"Add from URL"*.

---

## Features

- **Open Calendar Standard (RFC 5545):** Seamlessly import into Google Calendar, Apple Calendar, Microsoft Outlook, or Thunderbird.
- **Offline Timezone Mapping:** Automatically derives exact IANA timezones (e.g., `Europe/Paris`) from store venue GPS coordinates with no external API quotas.
- **Deterministic Deduplication:** Generates stable, deterministic UIDs (`pokemon-tcg-{store_guid}-{date}-{hash}@pokecal`) to avoid duplicate entries across syncs.
- **Rich Event Formatting:** Categorized emoji tags (🏆 for Cups, 🥇 for Challenges, 🎁 for Prereleases, 🎴 for Leagues), complete venue addresses, official direct URLs, and custom refresh intervals (`X-PUBLISHED-TTL: PT6H`).
- **Headless OutSystems Scraping:** Uses Python Playwright to cleanly render the single-page application (SPA) and extract real-time tournament schedules.
- **Store Search & Favorites:** `pokecal search <city>` finds stores near a town and saves your favorites to the Postgres database, per Discord user ID.
- **Automated GitHub Pages Publishing:** Ready-to-use GitHub Action (`.github/workflows/sync.yml`) runs daily and hosts your calendar feed for free.
- **Scheduled Copilot Issue Implementation:** An optional workflow processes one well-scoped `agent-ready` issue daily and opens a pull request.

---

## Quick Start

### 1. Installation

PokéCal uses [`uv`](https://github.com/astral-sh/uv) for fast, reproducible dependency management:

```bash
# Clone the repository
git clone https://github.com/your-username/pokecal.git
cd pokecal

# Install dependencies and Playwright Chromium
uv sync
uv run playwright install chromium
```

### PostgreSQL for a future bot

The Discord bot is not part of PokéCal yet, and the current CLI does not connect to this database. To start PostgreSQL for future bot development or hosting:

```bash
cp .env.example .env
# Set POSTGRES_PASSWORD in .env to a strong, unique password before hosting.
docker compose up -d
```

The database is available on `localhost:${POSTGRES_PORT:-5432}` from the host. A bot added to this Compose project can connect to `db:5432` on the Compose network. Data persists in the `postgres_data` volume; `docker compose down` preserves it, while `docker compose down -v` deletes it. The host port is bound to localhost and is not exposed publicly.

### 2. Configuration

Stores are saved per user in Postgres (schema is created automatically). Users are keyed by their Discord user ID (a snowflake, stored as text). Each user also has a random `feed_token` (created on first sync) used as the feed file name instead of the Discord ID. Stores are shared: the `stores` table holds each store once, keyed by its location GUID, and `user_stores` links users to it with their own `enabled` flag and `filters` (`game_categories`, `event_types`, `exclude_keywords`).

Connection (same variables as `.env.example`; export them in your shell or pass them through your container environment):
- `DATABASE_URL`, or `POSTGRES_PASSWORD` (required) with optional `POSTGRES_USER`, `POSTGRES_DB`, `POSTGRES_PORT`, `POSTGRES_HOST` (default `localhost`; use `db` inside the Compose network).

Output (all optional):
- `POKECAL_OUTPUT_DIR` (default `dist`), `POKECAL_CALENDAR_NAME`, `POKECAL_CALENDAR_DESCRIPTION`, `POKECAL_DEFAULT_TIMEZONE` (default `Europe/Paris`).

Filter behaviour:
- `game_categories`: keep events whose game matches (default `["TCG"]`).
- `event_types`: optional. When omitted or empty, all event types are kept. Otherwise an event is kept if its type contains one of the listed words, case-insensitively (`"Cup"` matches `League Cup`).
- `exclude_keywords`: optional. Drop events whose title or type contains any listed word, case-insensitively.

### 3. Generate Calendar Feeds

```bash
uv run pokecal sync
```

This writes one feed per user to `dist/<feed_token>.ics` with all upcoming tournaments for that user's enabled stores.

---

## CLI Commands

PokéCal includes a rich command-line interface:

### `pokecal sync`
Scrapes each user's enabled stores and writes `<output dir>/<feed_token>.ics`, where the feed token is a random, unguessable per-user string stored in the database (stable across syncs, so subscribed URLs keep working; console output never prints Discord IDs):
```bash
uv run pokecal sync
# Only some users (repeatable):
uv run pokecal sync --user 80351110224678912 --user 53908232506183680
```
Each distinct store is scraped once per run and its events are reused for every user having it enabled (each user's filters are applied afterwards). Users are isolated: if any store of a user fails, that user's previous `.ics` is left untouched and the other users still sync. Exit code is `0` on success, `1` if any user failed, `2` on usage errors (invalid or unknown `--user`, database unavailable).

### `pokecal regenerate-token --user <discord_id>`
Replaces the user's feed token (e.g. if the URL leaked) and removes the old local file. Run `pokecal sync` afterwards and re-subscribe with the new URL.

### `pokecal inspect-store <url>`
Parses a Play! Pokémon Event Locator URL to extract the store name, GUID, coordinates, and local timezone:
```bash
uv run pokecal inspect-store "<STORE_URL>"
# Also test fetching live events directly:
uv run pokecal inspect-store "<STORE_URL>" --fetch
```

### `pokecal search <city> --user <discord_id>`
Searches the locator for stores around a city and saves favorites for the given Discord user:
```bash
uv run pokecal search Lyon --user 80351110224678912
# Options: --range 50, --km
```
A visible browser window opens (the locator blocks headless browsers). Pick a town from the autocomplete suggestions, then enter the numbers of the stores to save. Each favorite is stored as a `LocationDetail` URL carrying the store's own GUID and coordinates; duplicates are skipped. The search itself is not persisted.

---

## Subscribing to Your Feed

### Google Calendar
1. On your computer, open [Google Calendar](https://calendar.google.com).
2. On the left, next to **Other calendars**, click **+** &rarr; **From URL**.
3. Enter the URL of your hosted `.ics` file (e.g. your GitHub Pages URL: `https://your-username.github.io/pokecal/<feed_token>.ics`).
4. Click **Add calendar**. Google Calendar will periodically fetch updates automatically!

### Apple Calendar (iOS / macOS)
1. Open Calendar on Mac or iOS.
2. Select **File** &rarr; **New Calendar Subscription...**
3. Paste the `.ics` or `webcal://` URL and click **Subscribe**.

### Outlook
1. Go to Outlook Calendar &rarr; **Add Calendar** &rarr; **Subscribe from web**.
2. Paste your `.ics` URL and save.

---

## Automated GitHub Pages Deployment

A ready-to-run GitHub Action is provided in [`.github/workflows/sync.yml`](.github/workflows/sync.yml).

Every day at 04:00 UTC (or manually via `workflow_dispatch`), the workflow:
1. Spawns an automated runner.
2. Scrapes the latest event schedule for all configured stores.
3. Generates the updated `.ics` file.
4. Deploys the feed to GitHub Pages at `https://<username>.github.io/<repo>/<feed_token>.ics`.

To activate GitHub Pages in your repository:
- Go to **Settings** &rarr; **Pages**.
- Under **Build and deployment**, select **Source: GitHub Actions**.

## Scheduled Copilot Issue Implementation

The optional [Copilot issue workflow](.github/workflows/copilot-issues.yml) runs at 04:00 UTC and processes one open issue labeled `agent-ready`. It is also available from the Actions tab with an optional issue number. The workflow claims the issue with `agent-working`, asks Copilot to implement it and run relevant tests, then opens a pull request using the repository template.

To enable it, add a `COPILOT_TOKEN` repository secret: a fine-grained personal access token with only the **Copilot Requests** permission, belonging to an account licensed for GitHub Copilot. The agent runs with that token alone; branch push, pull request and label changes are done by a separate step using the workflow's `GITHUB_TOKEN`, so also enable **Settings** &rarr; **Actions** &rarr; **General** &rarr; **Allow GitHub Actions to create and approve pull requests**. Only issues authored by repository members, and comments from members, are given to the agent, and changes under `.github/` are rejected.

Issues created with the **Agent task (user story)** template are ready for this workflow when their scope and acceptance criteria are complete. If Copilot needs clarification or a product decision, it creates no pull request, adds a comment with the questions, replaces `agent-working` with `needs-refinement`, and stops. Add `agent-ready` again after resolving the questions to return the issue to the queue.

---

## Testing

Run the unit test suite with pytest:

```bash
uv run pytest
```

Tests are **unit tests only**: they run offline and use recorded fixtures or mocks instead of the live site. End-to-end tests are intentionally out of scope for this project.

## Development

Contributors and AI development agents must read [`AGENT.md`](AGENT.md) before changing code. It covers the required inspection of the live site before scraping work, the planned store search feature, and the testing rules.

## Roadmap

- **Store search (implemented):** `pokecal search <city>`; see CLI Commands. Favourite stores may be in different towns from the search point.
- **Discord bot (planned, later):** a Discord interface built on the official Discord API. Out of scope for now.

---

## License

MIT License. See [LICENSE](LICENSE) for details.
=======
# agent-workflow-template

GitHub template with integrated workflows for implementing agent-ready issues and
processing pull request review feedback with GitHub Copilot CLI.

## Requirements

- Add a repository secret named `COPILOT_TOKEN`. It is used to authenticate the
  Copilot CLI and must have the `Copilot Requests` permission.
- Refine an issue or pull request before applying the `agent-ready` label.
- Keep implementation pull requests in the same repository; the PR follow-up
  workflow does not process fork branches.

Both workflows run on `ubuntu-latest`, use the repository `GITHUB_TOKEN` for
GitHub API operations, and serialize runs with concurrency groups. Copilot is
not given a write-capable GitHub credential; the workflow validates and publishes
its output afterward.

## Issue implementation

**Workflow:** `.github/workflows/copilot-issues.yml`
**Name:** `Implement agent-ready issue`

### How it starts

- Automatically when an issue receives the `agent-ready` label.
- Manually through **Actions → Implement agent-ready issue → Run workflow**.
  An optional issue number can target one specific open issue.

The selected issue must be open, must not be a pull request, must have the
`agent-ready` label, and must be authored by a repository owner, member,
collaborator, or `github-actions[bot]`. Without a manual issue number, all
eligible open issues are selected in creation order and processed as a matrix.

### What it does

1. Verifies `COPILOT_TOKEN` and changes `agent-ready` to `agent-working`.
2. Snapshots the issue body and trusted comments into a temporary `.copilot/`
   directory.
3. Runs Copilot CLI to implement the issue, following `AGENT.md` and the
   repository instructions.
4. If clarification is required, posts the generated question, changes the
   issue to `needs-refinement`, and makes no tracked-file changes.
5. Otherwise, creates `copilot/issue-<number>`, commits and pushes the changes,
   and opens a pull request using the generated title and body.
6. On failure, returns the issue to `agent-ready` unless a pull request was
   already created.

Copilot is instructed not to modify `.github/`, add dependencies, use GitHub
credentials, or commit changes itself. The publish step also rejects changes
under `.github/`.

The pull request body includes a **Review map** (reading order, a Mermaid diagram
of the change, and up to three risk spots with questions for the reviewer). New
pull requests are labeled `agent-done`, so owner comments on them get a read-only
explanation.

## Pull request review follow-ups

**Workflow:** `.github/workflows/copilot-pr-followups.yml`
**Name:** `Address PR review feedback`

### How it starts

- Automatically when a pull request receives the `agent-ready` label.
- Automatically when the repository owner comments on a pull request that is
  labeled `agent-ready` or `agent-done` (inline review comment or PR comment).
  Comment-triggered runs are read-only: Copilot answers questions and never
  changes code.
- Manually through **Actions → Address PR review feedback → Run workflow**.
  An optional pull request number can target one specific PR.

The PR must be open, labeled `agent-ready` (or `agent-done` for comment triggers),
and have a branch in the same repository. It is processed only when the repository
owner has submitted new review feedback since the workflow's last marker. PRs
already labeled `agent-working` are skipped.

### What it does

1. Changes `agent-ready` to `agent-working` and snapshots the PR, diff, and
   owner reviews/comments.
2. Uses the latest owner review state to choose a mode:
   - `CHANGES_REQUESTED`: Copilot may update the PR branch.
   - `APPROVED` or `COMMENTED`: read-only; Copilot may only prepare explanations.
3. Validates the generated summary, threaded review replies, and any explicitly
   requested follow-up issues.
4. Pushes code changes to the existing PR branch when allowed, replies to
   inline comments, creates requested follow-up issues, and posts a summary.
5. Marks the PR `agent-done` after success; on failure it removes
   `agent-working` so it can be retried.

Follow-up issues receive the `follow-up` label and must be refined before adding
`agent-ready`. Copilot may not modify `.github/`, create issues on its own
initiative, or change code when the owner has not requested changes.

## Labels used

| Label | Meaning |
| --- | --- |
| `agent-ready` | Queued for the corresponding workflow |
| `agent-working` | Currently being processed |
| `needs-refinement` | Issue needs clarification before implementation |
| `agent-done` | Copilot processed the latest owner feedback; owner comments get read-only replies |
| `follow-up` | Issue created explicitly from a PR review |
>>>>>>> template/master
