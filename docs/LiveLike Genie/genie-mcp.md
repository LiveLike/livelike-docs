---
title: Genie MCP
excerpt: >-
  Use Genie's agents and tools from Claude, ChatGPT, Grok Build, VS Code, Codex,
  Gemini CLI and any other MCP client.
deprecated: false
hidden: false
metadata:
  robots: index
---

The Genie MCP server lets the AI assistant or coding tool you already use work on your LiveLike application. It's the same Genie you use in Producer Suite, with the same agents. Your assistant can create widgets, set up quests, look up analytics or moderate a chat room, all on the application you connect.

| Setting | Value |
| --- | --- |
| **Server URL** | `https://genie.livelike.ai/mcp` |
| **Transport** | Streamable HTTP |
| **Sign-in** | OAuth 2.1 with dynamic client registration, or a producer token sent as a bearer token |
| **Scope** | One Blast application per connection |

> 📘 Genie must be enabled for your application
>
> If it isn't yet, contact your Account Manager or email [support@livelike.com](mailto:support@livelike.com). See [LiveLike Genie](https://docs.livelike.com/docs/genie-introduction).

## Before you start

You need one of these:

- **A Genie sign-in.** Open Genie from **Producer Suite → Business Tools → Genie** in the same browser first. When you connect, Genie lists the applications you can use and you pick one.
- **A producer token** for the application. Use this when you're not signed in to Genie in that browser, or for tools that can't do OAuth. See [Get a producer token](#get-a-producer-token).

## How connecting works

1. Add the Genie server URL to your AI tool. The steps for each tool are in [Set up your AI tool](#set-up-your-ai-tool).
2. Your tool opens a Genie page in your browser.
3. Choose the application the tool may work on, or paste a producer token, and select **Connect**.
4. You're sent back to your tool, which is now connected.

Your tool then acts as you, on that one application. To work on another application, add a second connection or reconnect and pick the other one.

### Choose an application

If you're signed in to Genie, the **Your applications** tab lists every application you can open. Pick one and select **Connect**.

![Genie connect page with the Your applications tab open and a list of applications to choose from](https://files.readme.io/d2a4b2364cc299634acd329654407e7d14a7ce8a4381bd2739032701d9d83e28-genie-mcp-connect-applications.png)

### Or paste a producer token

On the **Producer token** tab, paste a producer token and select **Connect**. Genie finds the application from the token. If you aren't signed in to Genie, this is the only option on the page.

![Genie connect page with the Producer token tab open and a token field](https://files.readme.io/a85206cf6944576e0481b88be2bc41ff2ba5eeb24dfe6b6182787d30a8638f89-genie-mcp-connect-producer-token.png)

### Get a producer token

1. In Producer Suite, open your application's settings page: `https://cf-blast.livelikecdn.com/apps/<your-client-id>/update`.
2. Scroll to **API Access Tokens**.
3. Select **New Access Token** and copy the token.

![API Access Tokens section of an application's settings in Producer Suite, with the New Access Token button](https://files.readme.io/69d14de58c753d6ec7cf2bc87fd8576b69c1533455f3491dc422b6b4b7756b31-producer-suite-api-access-tokens.png)

> 🚧 Treat a producer token like a password
>
> Anyone who has the token can act on your application as you. Don't commit it to a repository or paste it into shared chats. To revoke it, select **Delete** next to it in **API Access Tokens**.

## Set up your AI tool

Use `livelike-genie` as the server name and `https://genie.livelike.ai/mcp` as the URL. Every tool below signs in through the Genie connect page shown above. Most can also send a producer token as a header instead. That header form is listed under each tool as **With a producer token**.

Open the tool you use. Menus in these tools change often. If a label below doesn't match what you see, look for the tool's MCP or connectors settings.

<Accordion title="Claude Code">

```bash
claude mcp add --transport http livelike-genie https://genie.livelike.ai/mcp
```

Add `--scope user` to make it available in every project. Then start Claude Code, run `/mcp`, select **livelike-genie** and choose **Authenticate**. Your browser opens the Genie connect page.

**With a producer token:**

```bash
claude mcp add --transport http livelike-genie https://genie.livelike.ai/mcp \
  --header "Authorization: Bearer $LIVELIKE_PRODUCER_TOKEN"
```

With a header set, Claude Code doesn't fall back to the Genie connect page. Remove the header to sign in with OAuth instead.

</Accordion>

<Accordion title="Claude (claude.ai and Claude Desktop)">

1. Open **Customize → Connectors** ([claude.ai/customize/connectors](https://claude.ai/customize/connectors)), then select **+ Add → Add custom connector**.
2. Enter **LiveLike Genie** as the name and `https://genie.livelike.ai/mcp` as the URL.
3. Under **Sign-in method**, choose **OAuth**, then **Automatic registration (DCR)**.
4. Select **Add**, then **Connect**, and complete the Genie connect page.

On Team and Enterprise plans, an owner adds the connector under **Organization settings → Connectors**. Members then select **Connect**.

**With a producer token:** choose **API key** as the sign-in method, send it as **Authorization: Bearer**, and paste the token.

</Accordion>

<Accordion title="ChatGPT">

Custom MCP servers are available on ChatGPT Business, Enterprise and Edu, on the web.

1. Open **Plugins**, select **+**, then **Add custom MCP server**.
2. Enter **LiveLike Genie** as the name and `https://genie.livelike.ai/mcp` as the URL.
3. Choose **OAuth** for authentication, accept the risk notice and select **Create as a plugin**.
4. ChatGPT opens the Genie connect page the first time it uses a Genie tool.

ChatGPT signs in with OAuth only. It can't send a producer token.

On Business, only admins and owners can publish custom servers to the workspace.

</Accordion>

<Accordion title="Grok Build (formerly Cursor)">

Add Genie to `~/.cursor/mcp.json`, or to `.cursor/mcp.json` in a project:

```json
{
  "mcpServers": {
    "livelike-genie": {
      "url": "https://genie.livelike.ai/mcp"
    }
  }
}
```

The configuration applies in the editor and in the Grok Build TUI. Open **Customize** in the sidebar, turn on **livelike-genie** and sign in when it asks.

**With a producer token:**

```json
{
  "mcpServers": {
    "livelike-genie": {
      "url": "https://genie.livelike.ai/mcp",
      "headers": { "Authorization": "Bearer ${env:LIVELIKE_PRODUCER_TOKEN}" }
    }
  }
}
```

Set `LIVELIKE_PRODUCER_TOKEN` in your shell profile so Grok Build can read it.

</Accordion>

<Accordion title="VS Code (GitHub Copilot)">

Run **MCP: Add Server** from the Command Palette, choose **HTTP**, enter `https://genie.livelike.ai/mcp` and name it `livelike-genie`. Or add it to `~/.copilot/mcp-config.json` yourself:

```json
{
  "mcpServers": {
    "livelike-genie": {
      "type": "http",
      "url": "https://genie.livelike.ai/mcp",
      "tools": ["*"]
    }
  }
}
```

Sign in when VS Code prompts you, or select **Authenticate** in the server's actions.

Older VS Code versions read `.vscode/mcp.json` instead, with a top-level `servers` key:

```json
{
  "servers": {
    "livelike-genie": {
      "type": "http",
      "url": "https://genie.livelike.ai/mcp"
    }
  }
}
```

**With a producer token:** add `"headers": { "Authorization": "Bearer ${LIVELIKE_PRODUCER_TOKEN}" }` and set `LIVELIKE_PRODUCER_TOKEN` in the environment VS Code runs in.

</Accordion>

<Accordion title="OpenAI Codex">

```bash
codex mcp add livelike-genie --url https://genie.livelike.ai/mcp
codex mcp login livelike-genie
```

In the Codex app or IDE extension, select **Authenticate** next to the server instead of running `codex mcp login`. The configuration lands in `~/.codex/config.toml`:

```toml
[mcp_servers.livelike-genie]
url = "https://genie.livelike.ai/mcp"
```

**With a producer token:** add `bearer_token_env_var = "LIVELIKE_PRODUCER_TOKEN"` to that block and set the variable in your shell.

Older Codex versions also need this in `~/.codex/config.toml` for remote servers:

```toml
[features]
experimental_use_rmcp_client = true
```

</Accordion>

<Accordion title="Gemini CLI">

Add Genie to `~/.gemini/settings.json`, or to `.gemini/settings.json` in a project:

```json
{
  "mcpServers": {
    "livelike-genie": {
      "httpUrl": "https://genie.livelike.ai/mcp"
    }
  }
}
```

Then run `/mcp auth livelike-genie` inside Gemini CLI. Sign-in opens a browser, so run it on a machine with one.

Gemini CLI uses `httpUrl` for Streamable HTTP. `url` means the older SSE transport, which Genie doesn't serve. On the free tier and Google One, Gemini CLI has been replaced by Antigravity CLI; see the Antigravity section.

**With a producer token:** add `"headers": { "Authorization": "Bearer <producer-token>" }` to the server entry.

</Accordion>

<Accordion title="Antigravity">

Add Genie to `~/.gemini/config/mcp_config.json`, or to `.agents/mcp_config.json` in a workspace. In the Antigravity editor, open **MCP Servers → Manage → View raw config**.

```json
{
  "mcpServers": {
    "livelike-genie": {
      "serverUrl": "https://genie.livelike.ai/mcp"
    }
  }
}
```

Or, with Antigravity CLI:

```bash
agy mcp add --type http livelike-genie https://genie.livelike.ai/mcp
```

Then type `/mcp`, select **livelike-genie** and choose **Authenticate**.

**With a producer token:** add `"headers": { "Authorization": "Bearer <producer-token>" }` to the server entry, or pass `-H "Authorization: Bearer <producer-token>"` to `agy mcp add`.

</Accordion>

<Accordion title="Windsurf and Devin Desktop">

In Devin Desktop (formerly Windsurf):

```bash
devin mcp add livelike-genie https://genie.livelike.ai/mcp
devin mcp login livelike-genie
```

Or select **Customize → MCPs**, add the server, then **Authenticate**. The user configuration is `~/.config/devin/mcp_config.json`, with `url` as the key.

In the Windsurf editor, add Genie to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "livelike-genie": {
      "serverUrl": "https://genie.livelike.ai/mcp"
    }
  }
}
```

**With a producer token:** add `"headers": { "Authorization": "Bearer <producer-token>" }` to the server entry.

</Accordion>

<Accordion title="Any other MCP client">

Point the client at `https://genie.livelike.ai/mcp` over Streamable HTTP. Genie answers unauthenticated requests with `401` and a `WWW-Authenticate` header pointing at `https://genie.livelike.ai/.well-known/oauth-protected-resource/mcp`. It publishes its OAuth metadata at `https://genie.livelike.ai/.well-known/oauth-authorization-server`, supports dynamic client registration and PKCE (`S256`), and issues refresh tokens. A client that can't do OAuth can send `Authorization: Bearer <producer-token>` on every request instead.

</Accordion>

## Check the connection

Ask your assistant:

> Which LiveLike application am I connected to?

It should call the **Who Am I** agent and name the application you chose. If it doesn't use Genie, mention Genie in the request, for example "Use Genie to list my programs".

## How the Genie MCP server works

Genie has hundreds of tools. Loading all their schemas into your assistant up front would crowd out your conversation, so the server exposes five tools instead. Your assistant uses them to find the agent it needs, read that agent's instructions, and run its tools.

| Tool | Arguments | What it does |
| --- | --- | --- |
| `list_agents` | none | Lists the agents available on your application, with what each one does. |
| `get_agent` | `agent`, optional `tools` | Returns one agent's instructions and its tools, each with an `access` level. Pass `tools` to get the input schemas of the tools you'll run. |
| `call_read_tool` | `agent`, `tool`, `arguments` | Runs a tool whose access is `read`. Changes nothing. |
| `call_write_tool` | `agent`, `tool`, `arguments` | Runs a `write` tool: creates or updates something. |
| `call_destructive_tool` | `agent`, `tool`, `arguments` | Runs a `destructive` tool: deletes, archives, publishes, schedules or sends. It may not be reversible. |

A typical request goes like this:

1. **"Create a poll for tonight's game."** The assistant calls `list_agents` and picks `widget`.
2. It calls `get_agent` with `agent: "widget"` and `tools: ["create_text_poll_widget"]` to get the instructions and the poll's input schema.
3. It calls `call_write_tool`:

```json
{
  "agent": "widget",
  "tool": "create_text_poll_widget",
  "arguments": {
    "program_id": "<program-uuid>",
    "question": "Who wins tonight?",
    "options": [{ "description": "Home" }, { "description": "Away" }]
  }
}
```

4. Genie creates the poll and returns it with a link to it in Producer Suite.

A call tool refuses any tool above its own access level, so a `destructive` tool can't run through `call_read_tool` or `call_write_tool`. Your AI tool's approval settings therefore still apply. Most tools ask before running a tool marked destructive, so keep that approval on.

## Agents and their tools

Your application sees the agents below. Arcade appears only when Arcade is enabled for your application. Connectors you've added in Genie, such as Slack or Sportradar, also appear as agents named `connector__<name>`, with tools that depend on the connector.

| Agent | `agent` value | Tools | What it covers |
| --- | --- | --- | --- |
| [Widgets](#widgets) | `widget` | 34 | Create, update, schedule and manage widgets in a program: polls, quizzes, predictions, cheer meters, emoji sliders, asks, alerts, video alerts, rich posts and social embeds. |
| [Arcade](#arcade) | `arcade` | 87 | LiveLike Arcade mini-games: find, create and set up games, their prizes, content and schedules, and the Arcade Game Builder that builds a game into your own app. Available when Arcade is enabled for your application. |
| [Programs](#programs) | `program` | 6 | Create, update, delete, start and stop programs, the containers for one event's content. |
| [Quests](#quests) | `quest` | 21 | Quests, their tasks, task actions, rewards and badges. |
| [Quest A/B Tests](#quest-ab-tests) | `quest_ab_test` | 2 | Create and list quest A/B tests. A test can't be changed once created. |
| [Rewards](#rewards) | `reward` | 17 | Reward items (points and currencies), reward tables and their entries, reward actions and transactions. |
| [Leaderboards](#leaderboards) | `leaderboard` | 10 | Leaderboards, their entries and views, and linking them to programs. |
| [Streaks](#streaks) | `streak` | 15 | Periodic and consecutive-action streaks, their milestones and widget targets. New streaks start as drafts. |
| [Badges](#badges) | `badge` | 4 | Badge achievements. |
| [Sponsors](#sponsors) | `sponsor` | 4 | Sponsors that can be attached to programs, widgets and chat rooms. |
| [Chat Rooms](#chat-rooms) | `chat_room` | 12 | Chat rooms, their members, seed messages and links to programs. |
| [Comment Boards](#comment-boards) | `comment_board` | 5 | Comment boards. Comments themselves are handled by Moderation. |
| [Moderation](#moderation) | `moderator` | 13 | Moderate chat rooms and comments: delete messages, mute profiles, handle comment reports and manage bans. |
| [Moments](#moments) | `moment` | 12 | Story-style Moments and the Moment Collections that group them into trays. |
| [Profile Groups](#profile-groups) | `profile_group` | 11 | Profile groups (user segments), their members and profile lookups. |
| [Assets](#assets) | `asset` | 5 | Images in the application's media library. |
| [Files](#files) | `stored_file` | 4 | Files you have attached to or received from Genie. |
| [LiveLike Analytics](#livelike-analytics) | `livelike_analytics` | 10 | Answer data questions from LiveLike Analytics: saved reports, dashboards and read-only SQL, always scoped to your application. |
| [LiveLike Knowledge Base](#livelike-knowledge-base) | `livelike_knowledge_base` | 2 | LiveLike's product guides, API and SDK references, with source links. |
| [Skills](#skills) | `skills` | 14 | Genie Skills: saved instructions Genie applies in later conversations. |
| [Who Am I](#who-am-i) | `who_am_i` | 2 | Which producer and Blast application this connection acts as. |
| [Web Search](#web-search) | `web` | 1 | Real-time web search. |

### Widgets

`agent`: `widget`. Create, update, schedule and manage widgets in a program: polls, quizzes, predictions, cheer meters, emoji sliders, asks, alerts, video alerts, rich posts and social embeds.

| Tool | Access | What it does |
| --- | --- | --- |
| `list_widgets` | read | List widgets in a program, with optional filters. |
| `get_widget` | read | Fetch one widget by kind and UUID. |
| `delete_widget` | destructive | Delete one widget by kind and UUID. |
| `schedule_widget` | destructive | Schedule one widget to publish at an ISO 8601 time. |
| `create_text_poll_widget` | write | Create a text poll. |
| `update_text_poll_widget` | write | Update a text poll. |
| `create_image_poll_widget` | write | Create an image poll. |
| `update_image_poll_widget` | write | Update an image poll. |
| `create_text_quiz_widget` | write | Create a text quiz. |
| `update_text_quiz_widget` | write | Update a text quiz. |
| `create_image_quiz_widget` | write | Create an image quiz. |
| `update_image_quiz_widget` | write | Update an image quiz. |
| `create_text_prediction_widget` | write | Create a text prediction. |
| `update_text_prediction_widget` | write | Update a text prediction. |
| `publish_prediction_followup_widget` | destructive | Set the correct option and publish a prediction follow-up. |
| `create_image_prediction_widget` | write | Create an image prediction. |
| `update_image_prediction_widget` | write | Update an image prediction. |
| `create_image_number_prediction_widget` | write | Create an image number prediction. |
| `update_image_number_prediction_widget` | write | Update an image number prediction. |
| `publish_number_prediction_followup_widget` | destructive | Set the correct numbers and publish a number-prediction follow-up. |
| `create_cheer_meter_widget` | write | Create a cheer meter. Every side needs an image URL. |
| `update_cheer_meter_widget` | write | Update a cheer meter. |
| `create_emoji_slider_widget` | write | Create an emoji slider. Every option is an emoji image URL. |
| `update_emoji_slider_widget` | write | Update an emoji slider. |
| `create_text_ask_widget` | write | Create a text ask that collects free-text answers. |
| `update_text_ask_widget` | write | Update a text ask. |
| `create_alert_widget` | write | Create an alert. Needs text, an image URL, or both. |
| `update_alert_widget` | write | Update an alert. |
| `create_video_alert_widget` | write | Create a video alert from a public video URL. |
| `update_video_alert_widget` | write | Update a video alert. The video URL is required on every update. |
| `create_rich_post_widget` | write | Create a rich post. Content is HTML. |
| `update_rich_post_widget` | write | Update a rich post. |
| `create_social_embed_widget` | write | Create a social embed from oEmbed-compatible post URLs. |
| `update_social_embed_widget` | write | Update a social embed. Editing the items replaces all of them. |

### Arcade

`agent`: `arcade`. LiveLike Arcade mini-games: find, create and set up games, their prizes, content and schedules, and the Arcade Game Builder that builds a game into your own app. Available when Arcade is enabled for your application.

| Tool | Access | What it does |
| --- | --- | --- |
| `add_fixtures` | destructive | Add matches from the game's feed (Opta or MLS) to a Predictor+ (PPR+), Pick Your Team or Bingo game, by match_id from find_matches. |
| `bingo_create_game` | destructive | Create a Bingo game in one call from matches found with find_matches. |
| `bracket_create_game` | destructive | Create a ready-to-play Bracket Challenge game in one call from the producer's teams file. |
| `bracket_distribute_points` | destructive | Give out the points of a Bracket Challenge game's published results, as its CMS control panel's Publish Points does. |
| `bracket_get_bracket` | read | Show a Bracket Challenge game's bracket. |
| `bracket_publish_results` | destructive | Publish a Bracket Challenge game's results once picks lock, as its CMS control panel does. |
| `bracket_revert_points` | destructive | Take back the points a Bracket Challenge game gave out for some of its results, as its CMS control panel's revert does. |
| `bracket_update_ai` | destructive | Switch a Bracket Challenge game's automatic results, as its CMS control panel does, for a bracket that follows the MLS Cup Playoffs in the MLS feed. |
| `bracket_update_settings` | destructive | Change a Bracket Challenge game's settings, as its CMS steps do. |
| `csv_start_upload` | write | Get a link to upload the producer's CSV file of matches or players, for the tools that take an upload_id. |
| `csv_update_fixtures` | destructive | Change the matches of a Predictor+ (PPR+) or Pick Your Team game whose matches came from the producer's file, from a new file, as the CMS's upload does. |
| `find_matches` | read | Find football matches in the app's Opta or MLS feed for Predictor+ (PPR+), Pick Your Team and Bingo games. |
| `get_game` | read | Get one Arcade game. |
| `get_game_texts` | read | Show the text players see in a game, and the switches that show it. |
| `get_media_library` | read | Show the teams and players in a Predictor+, Pick Your Team, Bingo or Bracket Challenge game's media library, with each one's image. |
| `gti_create_game` | destructive | Create a ready-to-play Guess the Image game in one call. |
| `gti_get_schedule` | read | Show a Guess the Image game's answers by date, in the game's timezone. |
| `gti_set_answer_time` | destructive | Change when each day's answer arrives in a Guess the Image game, the CMS's word reset time. |
| `gti_set_answers` | destructive | Set Guess the Image answers by date, in the game's timezone, from a CSV file the producer attaches to their message. |
| `gti_update_settings` | destructive | Change a Guess the Image game's play settings, as its CMS word database and social features steps do. |
| `gtw_create_game` | destructive | Create a ready-to-play Guess the Word game in one call. |
| `gtw_get_schedule` | read | Show a Guess the Word game's words by date, in the game's timezone. |
| `gtw_set_word_time` | destructive | Change when each day's word arrives in a Guess the Word game. |
| `gtw_set_words` | destructive | Set Guess the Word answers by date, in the game's timezone. |
| `image_upload` | destructive | Get a link to upload a picture, for the tools that take a picture's upload_id, such as a Sweepstakes prize picture or brand logo. |
| `list_fixtures` | read | Show a Predictor+ (PPR+), Pick Your Team or Bingo game. |
| `list_games` | read | List this app's Arcade games, newest first, with game_type, status, setup progress and links to the CMS and to play it. |
| `list_prize_options` | read | Every one of the app's reward items, reward tables or leaderboards, as the options of a dropdown the producer picks from. |
| `list_prizes` | read | List the app's prizes in LiveLike. |
| `matchup_add_puzzles` | destructive | Add puzzles on a topic to a Matchup game, made by Arcade's AI in the game's grid, as the CMS's Generate with AI adds them. |
| `matchup_create_game` | destructive | Create a ready-to-play Matchup game in one call. |
| `matchup_get_schedule` | read | Show a Matchup game's puzzles by date, in the game's timezone. |
| `matchup_set_puzzle_time` | destructive | Change when each day's puzzle arrives in a Matchup game, the CMS's reset time. |
| `matchup_update_settings` | destructive | Change a Matchup game's play settings, as its CMS puzzle settings and meta steps do. |
| `ppr_plus_add_question` | destructive | Add a question to a Predictor+ (PPR+) game. |
| `ppr_plus_cancel_fixture` | destructive | Cancel a Predictor+ (PPR+) fixture that was abandoned, washed out or ended with no result. |
| `ppr_plus_create_game` | destructive | Create a Predictor+ (PPR+) game in one call, from feed matches found with find_matches or from the producer's file of matches. |
| `ppr_plus_delete_fixture` | destructive | Delete a fixture from a Predictor+ (PPR+) game, with its questions, before it kicks off. |
| `ppr_plus_delete_question` | destructive | Delete a question from a Predictor+ (PPR+) game. |
| `ppr_plus_distribute_results` | destructive | Send out the points of a Predictor+ (PPR+) fixture whose answers are published, or of every such fixture with all. |
| `ppr_plus_list_questions` | read | List a Predictor+ (PPR+) game's questions with each question_id, kind, choices, points and version. |
| `ppr_plus_publish_answers` | destructive | Publish the right answers to a Predictor+ (PPR+) fixture's questions after it's played. |
| `ppr_plus_resolve_fixture` | destructive | Ask AI to work out a Predictor+ (PPR+) fixture's answers from the feed again now, for a fixture that has kicked off. |
| `ppr_plus_revert_distribution` | destructive | Take back the points a Predictor+ (PPR+) fixture sent out, so its answers can be published again and its points sent once more. |
| `ppr_plus_update_ai` | destructive | Switch a Predictor+ (PPR+) game's AI resolution, which works out each fixture's answers from the feed after kickoff, and its auto-distribute. |
| `ppr_plus_update_fixture` | destructive | Change when predictions open and close for one fixture of a Predictor+ (PPR+) game, as time before kickoff, or reset it to the game's own window. |
| `ppr_plus_update_layout` | destructive | Change which fixtures a Predictor+ (PPR+) game shows players, and its prediction window. |
| `ppr_plus_update_question` | destructive | Change a Predictor+ (PPR+) game's question. |
| `prize_game_create_game` | destructive | Create a prize game in one call: spin the wheel, a scratch card, Lucky Doors or Kicks. |
| `prize_game_get` | read | Read a prize game's prizes, wheel and plays: spin the wheel, a scratch card, Lucky Doors or Kicks. |
| `prize_game_rewards` | read | Read a prize game's reward history, newest first, as the CMS's Reward History tab shows it. |
| `prize_game_update_plays` | destructive | Change a prize game's plays. |
| `prize_game_update_prizes` | destructive | Change a prize game's prizes and their chances. |
| `pyt_add_players` | destructive | Add or change players and team logos in a Pick Your Team game whose matches came from the producer's file, from roster lines. |
| `pyt_create_game` | destructive | Create a Pick Your Team game in one call, from feed matches found with find_matches or from the producer's file of matches. |
| `pyt_distribute_result` | destructive | Send out a Pick Your Team fixture's results for a team whose lineup is saved: players are credited and see them. |
| `pyt_resolve_fixture` | destructive | Ask AI to read a Pick Your Team match's lineups from the feed now and save them as its results. |
| `pyt_revert_distribution` | destructive | Take back the results a Pick Your Team fixture sent out for a team, so its lineup can be saved again. |
| `pyt_save_result` | destructive | Save the lineup a Pick Your Team fixture's team really played, which players are scored against. |
| `pyt_update_ai` | destructive | Switch a Pick Your Team game's AI resolution, which reads each match's lineups from the feed 30 minutes after kickoff and saves them as its results. |
| `rename_game` | destructive | Rename one Arcade game; the old name is kept in its history. |
| `set_game_status` | destructive | Show (ACTIVE) or hide (INACTIVE) one Arcade game for players; trivia goes live with trivia_publish. |
| `skill_game_create_game` | destructive | Create a game from a skill game uploaded for the app, such as Tennis Jump (see skill_game_list_titles). |
| `skill_game_list_titles` | read | List the skill games uploaded for this app, such as Tennis Jump, which skill_game_create_game makes games from. |
| `skill_game_replace_zip` | destructive | Put an uploaded zip live as a skill game's files. |
| `skill_game_start_zip_upload` | write | Get a link to upload a skill game's zip, for skill_game_replace_zip or skill_game_upload_title. |
| `skill_game_update_settings` | destructive | Change when a skill game opens and closes, how many plays players get, whether only a new best score counts, or the most points a player earns a day or month. |
| `skill_game_upload_title` | destructive | Add a new skill game to the app from its zip, as the CMS's create dialog does; producers then make games from it with skill_game_create_game. |
| `sweepstakes_create_game` | destructive | Create a ready-to-run Sweepstakes game in one call. |
| `sweepstakes_draw_winners` | destructive | Draw a Sweepstakes contest's winners at random from its entries, as the CMS control panel's Randomly Select Winner button does, once entries have closed. |
| `sweepstakes_get_contest` | read | Read one Sweepstakes contest. |
| `sweepstakes_update_settings` | destructive | Change a Sweepstakes contest: when entries open and close, how players enter, the form they fill in, and its prize. |
| `trivia_add_questions` | destructive | Add questions to the end of a trivia game, timed and scored like its other questions. |
| `trivia_create_game` | destructive | Create a trivia game in one call. |
| `trivia_delete_questions` | destructive | Delete questions from a trivia game, by question_id from trivia_list_questions; the others keep their order and ids. |
| `trivia_list_questions` | read | List a trivia game's questions in play order, with each question_id, its choices (correct ones marked), points, seconds and version. |
| `trivia_publish` | destructive | Publish a trivia game now, or schedule it to go live later; this is how trivia goes live. |
| `trivia_update_question` | destructive | Change one trivia question: its text, its choices, its timer, its points or its place in the game. |
| `update_game_texts` | destructive | Change text players see in a game, or the switches that show it. |
| `update_media_images` | destructive | Set or clear images in a Predictor+, Pick Your Team, Bingo or Bracket Challenge game's media library. |
| `update_rewards` | destructive | Change what a Predictor+ (PPR+), Guess the Word, Guess the Image, Matchup, Bracket Challenge, Pick Your Team, Bingo, skill or trivia game awards. |
| `builder_list_games` | read | Game Builder: List the games it can build into the user's app, with their current versions, and the common docs version. |
| `builder_start_game_build` | read | Game Builder: Start here to build a game into the user's app. |
| `builder_list_game_docs` | read | Game Builder: List the doc topics of the common docs or of one game, at a version. |
| `builder_get_game_doc` | read | Game Builder: Return one doc (API reference, screen spec, feature, guide) at a version. |
| `builder_check_game_updates` | read | Game Builder: Compare the versions in the user's livelike/arcade.json with the latest. |
| `builder_get_upgrade_steps` | read | Game Builder: Upgrade steps from one version to another, the steps of every version in between, oldest first. |

### Programs

`agent`: `program`. Create, update, delete, start and stop programs, the containers for one event's content.

| Tool | Access | What it does |
| --- | --- | --- |
| `get_programs` | read | List programs. |
| `get_program` | read | Fetch one program by UUID or custom ID. |
| `create_program` | write | Create a program. |
| `partial_update_program` | write | Update a program. |
| `delete_program` | destructive | Delete a program. |
| `program_action` | destructive | Start or stop a program. |

### Quests

`agent`: `quest`. Quests, their tasks, task actions, rewards and badges.

| Tool | Access | What it does |
| --- | --- | --- |
| `get_quests` | read | List quests or fetch one quest. |
| `create_quest` | write | Create a quest with its tasks, rewards and leaderboards. |
| `update_quest` | write | Update a quest. |
| `delete_quest` | destructive | Delete a quest. |
| `archive_quest` | destructive | Archive a quest, keeping its data. |
| `get_quest_tasks` | read | List quest tasks or fetch one. |
| `create_quest_task` | write | Create a quest task. |
| `update_quest_task` | write | Update a quest task. |
| `delete_quest_task` | destructive | Delete a quest task. |
| `get_quest_task_actions` | read | List quest task actions or fetch one. |
| `create_quest_task_action` | write | Link a reward action to a quest task. |
| `update_quest_task_action` | write | Update a quest task action. |
| `delete_quest_task_action` | destructive | Delete a quest task action. |
| `get_quest_rewards` | read | List quest rewards or fetch one. |
| `create_quest_rewards` | write | Add rewards to a quest. |
| `update_quest_reward` | write | Update a quest reward. |
| `delete_quest_reward` | destructive | Delete a quest reward. |
| `get_quest_badges` | read | List the badges of a quest. |
| `create_quest_badge` | write | Create a badge for a quest. |
| `attach_quest_badges` | write | Attach existing badges to a quest. |
| `delete_quest_badge` | destructive | Delete a quest badge. |

### Quest A/B Tests

`agent`: `quest_ab_test`. Create and list quest A/B tests. A test can't be changed once created.

| Tool | Access | What it does |
| --- | --- | --- |
| `get_quest_ab_tests` | read | List quest A/B tests. |
| `create_quest_ab_test` | write | Create a quest A/B test with its variants. |

### Rewards

`agent`: `reward`. Reward items (points and currencies), reward tables and their entries, reward actions and transactions.

| Tool | Access | What it does |
| --- | --- | --- |
| `get_reward_items` | read | List reward items or fetch one. |
| `create_reward_item` | write | Create a reward item. |
| `update_reward_item` | write | Update a reward item. |
| `delete_reward_item` | destructive | Delete a reward item. |
| `get_reward_tables` | read | List reward tables or fetch one. |
| `create_reward_table` | write | Create a reward table. |
| `update_reward_table` | write | Update a reward table. |
| `delete_reward_table` | destructive | Delete a reward table. |
| `get_reward_table_entries` | read | List the entries of a reward table or fetch one. |
| `create_reward_table_entry` | write | Add an entry (a reward rule) to a reward table. |
| `update_reward_table_entry` | write | Update a reward table entry. |
| `delete_reward_table_entry` | destructive | Delete a reward table entry. |
| `get_reward_transactions` | read | List reward transactions or fetch one. |
| `get_reward_actions` | read | List reward actions or fetch one. |
| `create_reward_action` | write | Create a custom reward action. |
| `update_reward_action` | write | Update a reward action. |
| `delete_reward_action` | destructive | Delete a reward action. |

### Leaderboards

`agent`: `leaderboard`. Leaderboards, their entries and views, and linking them to programs.

| Tool | Access | What it does |
| --- | --- | --- |
| `get_leaderboards` | read | List leaderboards or fetch one by UUID. |
| `get_leaderboard_by_custom_id` | read | Fetch one leaderboard by custom ID. |
| `create_leaderboard` | write | Create a leaderboard. |
| `update_leaderboard` | write | Update a leaderboard by UUID. |
| `update_leaderboard_by_custom_id` | write | Update a leaderboard by custom ID. |
| `delete_leaderboard` | destructive | Delete a leaderboard. |
| `get_leaderboard_entries` | read | List leaderboard entries. |
| `get_leaderboard_entry` | read | Fetch one profile's leaderboard entry. |
| `get_leaderboard_views` | read | List leaderboard views. |
| `manage_leaderboard_program_link` | write | Link or unlink a leaderboard and a program. |

### Streaks

`agent`: `streak`. Periodic and consecutive-action streaks, their milestones and widget targets. New streaks start as drafts.

| Tool | Access | What it does |
| --- | --- | --- |
| `get_streaks` | read | List streaks or fetch one. |
| `create_periodic_streak` | write | Create a periodic (daily, weekly, monthly) streak. |
| `create_consecutive_action_streak` | write | Create a consecutive-action streak. |
| `update_periodic_streak` | write | Update a periodic streak. |
| `update_consecutive_action_streak` | write | Update a consecutive-action streak. |
| `publish_streak` | destructive | Publish a streak. |
| `archive_streak` | destructive | Archive a periodic streak. |
| `archive_consecutive_action_streak` | destructive | Archive a consecutive-action streak. |
| `delete_streak` | destructive | Delete a draft streak. |
| `get_streak_milestones` | read | List the milestones of a streak. |
| `create_streak_milestone` | write | Create a streak milestone. |
| `update_streak_milestone` | write | Update a streak milestone. |
| `delete_streak_milestone` | destructive | Delete a streak milestone. |
| `add_program_widgets_as_streak_targets` | write | Make a program's widgets count toward a streak. |
| `clone_streak` | write | Clone a streak into a new draft. |

### Badges

`agent`: `badge`. Badge achievements.

| Tool | Access | What it does |
| --- | --- | --- |
| `get_badges` | read | List badges or fetch one. |
| `create_badge` | write | Create a badge. |
| `update_badge` | write | Update a badge. |
| `delete_badge` | destructive | Delete a badge. |

### Sponsors

`agent`: `sponsor`. Sponsors that can be attached to programs, widgets and chat rooms.

| Tool | Access | What it does |
| --- | --- | --- |
| `get_sponsors` | read | List sponsors or fetch one. |
| `create_sponsor` | write | Create a sponsor. |
| `update_sponsor` | write | Update a sponsor. |
| `delete_sponsor` | destructive | Delete a sponsor. |

### Chat Rooms

`agent`: `chat_room`. Chat rooms, their members, seed messages and links to programs.

| Tool | Access | What it does |
| --- | --- | --- |
| `list_chat_rooms` | read | List chat rooms. |
| `get_chat_room` | read | Fetch one chat room by UUID or custom ID. |
| `check_chat_room_duplicate` | read | Check recent rooms for the same or a very similar topic. |
| `create_chat_room` | write | Create a chat room. |
| `create_chat_room_if_absent` | write | Create a chat room only when no recent room has the same topic. |
| `update_chat_room` | write | Update a chat room. |
| `delete_chat_room` | destructive | Delete a chat room. |
| `list_chat_room_members` | read | List the members of a chat room. |
| `add_chat_room_member` | write | Add a profile to a chat room. |
| `remove_chat_room_member` | destructive | Remove a profile from a chat room. |
| `manage_chat_room_program_link` | write | Link or unlink a chat room and a program. |
| `send_chat_room_message` | destructive | Send a message into a chat room. Messages are public. |

### Comment Boards

`agent`: `comment_board`. Comment boards. Comments themselves are handled by Moderation.

| Tool | Access | What it does |
| --- | --- | --- |
| `list_comment_boards` | read | List comment boards. |
| `get_comment_board` | read | Fetch one comment board by UUID or custom ID. |
| `create_comment_board` | write | Create a comment board. |
| `update_comment_board` | write | Update a comment board. |
| `delete_comment_board` | destructive | Delete a comment board. |

### Moderation

`agent`: `moderator`. Moderate chat rooms and comments: delete messages, mute profiles, handle comment reports and manage bans.

| Tool | Access | What it does |
| --- | --- | --- |
| `delete_chat_room_message` | destructive | Delete one chat room message. |
| `mute_chat_profile` | destructive | Mute a profile in one chat room, or everywhere in the application. |
| `remove_chat_mute` | destructive | Remove a mute. |
| `get_comment_reports` | read | List reported comments. |
| `dismiss_comment_report` | destructive | Dismiss one comment report. |
| `dismiss_all_reports_for_comment` | destructive | Dismiss every report on one comment. |
| `create_comment_board_ban` | destructive | Ban a profile from one comment board, or from comments across the application. |
| `get_comment_board_bans` | read | List comment board bans. |
| `get_comment_board_ban` | read | Fetch one comment board ban. |
| `delete_comment_board_ban` | destructive | Remove a comment board ban. |
| `create_program_ban` | destructive | Ban a profile from a program. |
| `get_program_bans` | read | List program bans. |
| `delete_program_ban` | destructive | Remove a program ban. |

### Moments

`agent`: `moment`. Story-style Moments and the Moment Collections that group them into trays.

| Tool | Access | What it does |
| --- | --- | --- |
| `get_moment_collections` | read | List moment collections, or fetch one with its moments. |
| `create_moment_collection` | write | Create a moment collection. It starts unpublished. |
| `update_moment_collection` | write | Update a moment collection. |
| `delete_moment_collection` | destructive | Delete a moment collection. Its moments are kept. |
| `publish_moment_collection` | destructive | Publish a moment collection now, or schedule it. |
| `unpublish_moment_collection` | destructive | Unschedule or withdraw a moment collection. |
| `get_moments` | read | List moments, optionally within one collection, or fetch one. |
| `create_moment` | write | Create a moment. It starts unpublished. |
| `update_moment` | write | Update a moment. |
| `delete_moment` | destructive | Delete a moment from every collection it is in. |
| `publish_moment` | destructive | Publish a moment now, or schedule it. |
| `unpublish_moment` | destructive | Unschedule or withdraw a moment. |

### Profile Groups

`agent`: `profile_group`. Profile groups (user segments), their members and profile lookups.

| Tool | Access | What it does |
| --- | --- | --- |
| `get_profile_groups` | read | List profile groups or fetch one. |
| `create_profile_group` | write | Create a profile group. |
| `update_profile_group` | write | Update a profile group. |
| `delete_profile_group` | destructive | Delete a profile group. |
| `get_profile_group_members` | read | List the members of a profile group. |
| `add_profile_group_members` | write | Add members to a profile group. |
| `remove_profile_group_members` | destructive | Remove members from a profile group. |
| `get_profile` | read | Fetch one profile. |
| `get_profiles_with_groups` | read | List profiles that belong to at least one group. |
| `get_profile_groups_for_profile` | read | List the groups one profile belongs to. |
| `select_eligible_chat_room_profiles` | read | Pick random profiles of the application for chat room membership. |

### Assets

`agent`: `asset`. Images in the application's media library.

| Tool | Access | What it does |
| --- | --- | --- |
| `get_media_assets` | read | List media assets or fetch one. |
| `upload_assets` | write | Upload an image from a public URL. |
| `upload_media_asset_from_stored_file` | write | Upload a file you attached in a Genie chat. |
| `update_media_asset` | write | Update an asset's description and tags. |
| `delete_media_asset` | destructive | Delete a media asset. |

### Files

`agent`: `stored_file`. Files you have attached to or received from Genie.

| Tool | Access | What it does |
| --- | --- | --- |
| `find_stored_files` | read | Find your files. |
| `read_stored_file` | read | Read part of one of your files. |
| `update_stored_file` | write | Rename a file or change its metadata. |
| `delete_stored_file` | destructive | Delete one of your files. |

### LiveLike Analytics

`agent`: `livelike_analytics`. Answer data questions from LiveLike Analytics: saved reports, dashboards and read-only SQL, always scoped to your application.

| Tool | Access | What it does |
| --- | --- | --- |
| `get_livelike_analytics_saved_reports` | read | List every saved report on your dashboards. |
| `list_livelike_analytics_dashboards` | read | List your dashboards. |
| `get_livelike_analytics_dashboard` | read | Get a dashboard's reports and their filters. |
| `run_livelike_analytics_saved_report` | read | Run a saved report. |
| `get_livelike_analytics_cards` | read | Get the query behind up to 10 saved reports. |
| `get_livelike_analytics_schema` | read | Get the tables most relevant to a question. |
| `explore_livelike_analytics_database` | read | Browse the full allowed schema. |
| `get_livelike_analytics_table_relationships` | read | Get join paths between tables. |
| `execute_livelike_analytics_query` | read | Run a read-only SQL query. |
| `export_livelike_analytics_query_to_csv` | write | Export a query's rows as a downloadable CSV file. |

### LiveLike Knowledge Base

`agent`: `livelike_knowledge_base`. LiveLike's product guides, API and SDK references, with source links.

| Tool | Access | What it does |
| --- | --- | --- |
| `query_livelike_knowledge_base` | read | Ask the Knowledge Base a question and get a grounded answer. |
| `retrieve_livelike_knowledge` | read | Get raw passages from the Knowledge Base. |

### Skills

`agent`: `skills`. Genie Skills: saved instructions Genie applies in later conversations.

| Tool | Access | What it does |
| --- | --- | --- |
| `list_skills` | read | List the skills you can see, with your installed and enabled state. |
| `discover_skills` | read | List skills you can install. |
| `get_skill` | read | Get one skill with its full instructions. |
| `install_skill` | write | Add a skill to your set. |
| `uninstall_skill` | write | Remove a skill from your set. |
| `enable_skill` | write | Enable an installed skill. |
| `disable_skill` | write | Disable an installed skill. |
| `set_my_activation` | write | Choose whether a skill applies automatically or only when you ask. |
| `create_skill` | destructive | Create a skill. |
| `update_skill` | destructive | Edit a skill you own or can edit. |
| `delete_skill` | destructive | Delete a skill permanently. |
| `set_skill_status` | destructive | Archive or reactivate a skill. |
| `set_default_activation` | destructive | Set a skill's default activation for new users. |
| `share_skill` | destructive | Share a skill with another user of your application. |

### Who Am I

`agent`: `who_am_i`. Which producer and Blast application this connection acts as.

| Tool | Access | What it does |
| --- | --- | --- |
| `get_current_application_context` | read | Return the application this connection acts on. |
| `get_current_blast_identity` | read | Return the producer identity this connection acts as. |

### Web Search

`agent`: `web`. Real-time web search.

| Tool | Access | What it does |
| --- | --- | --- |
| `search_web` | read | Search the public web. |


## Limits

| Applies to | Limit |
| --- | --- |
| `list_agents` and `get_agent` | 100 calls a minute |
| Read tools | 200 calls a minute |
| Write tools | 100 calls a minute |
| Destructive tools | 50 calls a minute |
| Sign-in | Access tokens last 1 hour and your tool refreshes them automatically. If the connection goes unused for 30 days, sign in again. |

Limits apply per connection. When one is reached, Genie says how many seconds to wait.

Some Genie features need the Genie app itself and aren't available over MCP: Research, Studio, Tasks, comment and chat classification for moderation, and saving a conversation as a skill.

## Disconnect

- **OAuth connection:** remove the server or connector in your AI tool. Its last access token expires within the hour.
- **Producer token:** delete the token in **API Access Tokens** in Producer Suite.

## Troubleshooting

| Message | What to do |
| --- | --- |
| This connection request is invalid or has expired. | The connect page waited too long. Start the connection again from your AI tool. |
| Choose one of your applications, or enter a client ID and producer token. | Select an application, or paste a token, before **Connect**. |
| Blast sign-in failed | The producer token is wrong or was deleted. Create a new one. |
| That token has no Blast application. | Use a token from the application's **API Access Tokens**. |
| Rate limit reached | Wait the number of seconds in the message, then retry. |
| The Arcade agent isn't listed | Arcade isn't enabled for this application. Contact your Account Manager. |

Still stuck? Contact [LiveLike support](https://docs.livelike.com/docs/support).
