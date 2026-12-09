---
title: Arcade Game Builder MCP
excerpt: >-
  The Arcade Game Builder lets you add LiveLike Arcade games to your own website
  or app by describing what you want to your AI coding assistant. Your assistant
  connects to **LiveLike Genie** over MCP (Model Context Protocol). Genie gives
  it the official, versioned build guides for each game, so the game it writes
  for you works with your Arcade CMS setup.
deprecated: false
hidden: false
metadata:
  robots: index
---
### What you can do

- **Build a game** into your existing project, or into a new one, in the framework you already use.
- **See which games can be built**, with their current versions.
- **Check which versions** of a game are available.
- **Upgrade** a game you already built to a newer version.

<Callout icon="📘" theme="info">
  ### **Note:** Games are built from the Arcade Game Builder guides, not from the Arcade JavaScript SDK. If you'd rather drop in the ready-made game components, follow the [Technical Integration Guide](https://docs.livelike.com/docs/arcade) instead.
</Callout>

<br />

### Prerequisites:

1. **A Genie login and a producer token** for the application you want to build for. You can add the producer token in either of two ways:
   - in [Genie](https://genie.livelike.ai), after you sign in, or
   - in the Genie window that opens when you connect Genie (Step 1).
2. An AI coding assistant that supports MCP servers, for example [Claude Code](https://docs.claude.com/en/docs/claude-code), Codex, Gemini CLI, Cursor or VS Code with GitHub Copilot. Producers who don't work in a code editor can connect Genie to the Claude desktop app instead (see the **Claude desktop app** tab in Step 1).
3. Your **Client ID** and the **Game ID** of the game you want to build. You can find both in the Arcade CMS. Some games also need an **Instance ID**.

<Callout icon="📘" theme="info">
  ### **Note:** An application can only be selected once a producer token has been added for it.
</Callout>

<br />

### Step 1: Connect Genie

You can let your coding assistant set Genie up for you, or add it yourself.

#### Option A: Let your assistant set it up

Copy the prompt below with the copy button, paste it into your AI assistant (in the terminal or in a desktop app such as Claude or Codex) and send it. Your assistant works out which tool it's running in, adds Genie, and then tells you what to restart and how to sign in.

```text Setup prompt
Set up the LiveLike Genie MCP server for me in this AI coding assistant.

Genie's MCP server URL is https://genie.livelike.ai/mcp. It is a remote (streamable HTTP) MCP server that signs in with OAuth, so no API key is needed.

1. Work out which assistant and surface you are running in, for example Claude Code, Codex CLI, Gemini CLI, Cursor, VS Code with GitHub Copilot, or another agent.
2. Add the server with the name "genie", at user scope so it works in every project, using that assistant's own command or config file:
   - Claude Code: claude mcp add --transport http --scope user genie https://genie.livelike.ai/mcp
   - Codex CLI: codex mcp add genie --url https://genie.livelike.ai/mcp
   - Gemini CLI: gemini mcp add --scope user --transport http genie https://genie.livelike.ai/mcp
   - Cursor: add "genie": { "url": "https://genie.livelike.ai/mcp" } under "mcpServers" in ~/.cursor/mcp.json
   - VS Code: code --add-mcp '{"name":"genie","type":"http","url":"https://genie.livelike.ai/mcp"}'
   - Any other assistant: add https://genie.livelike.ai/mcp as a remote HTTP MCP server named "genie" in its MCP settings.
   If a server named "genie" already exists, don't change it. Tell me instead.
3. Check that the server was added, for example with the assistant's MCP list command.
4. Tell me exactly what to do next:
   - Which app or session to restart so the new server loads. I should come back to this same conversation afterwards, not start a new one.
   - How to sign in to Genie in this assistant (for example /mcp in Claude Code, codex mcp login genie in Codex, /mcp auth genie in Gemini CLI, or Settings > MCP in Cursor). Tell me that a Genie window opens where I sign in and select my application, or add its producer token, and then click OK.
5. When I'm back and signed in, confirm that you can list Genie's tools. Then tell me I can ask: "Using the Arcade Game Builder, which games can I build?"
```

<Callout icon="📘" theme="info">
  ### **Note:** The prompt only adds Genie to your assistant's settings. It doesn't change your project's code. After restarting, reopen the same conversation (for example `claude --continue` in Claude Code) so your assistant can finish the setup.
</Callout>

#### Option B: Add Genie yourself

Pick where you'll use Genie.

<Tabs>
  <Tab title="Claude Code">
    Run this command in your terminal:

    ```shell
    claude mcp add --transport http genie https://genie.livelike.ai/mcp
    ```

    <Callout icon="📘" theme="info">
      ### **Note:** To use Genie in every project on your machine, add `--scope user` to the command above.
    </Callout>

    To sign in, open Claude Code, type `/mcp`, select **genie** and click **Authenticate**.
  </Tab>

  <Tab title="Codex">
    Run these commands in your terminal. The first adds Genie, the second signs you in:

    ```shell
    codex mcp add genie --url https://genie.livelike.ai/mcp
    codex mcp login genie
    ```

    Then restart Codex so it loads Genie.
  </Tab>

  <Tab title="Gemini CLI">
    Run this command in your terminal:

    ```shell
    gemini mcp add --scope user --transport http genie https://genie.livelike.ai/mcp
    ```

    To sign in, start Gemini CLI and run `/mcp auth genie`.
  </Tab>

  <Tab title="Cursor">
    Add Genie to `~/.cursor/mcp.json` to use it in every project, or to `.cursor/mcp.json` in your project to use it there only:

    ```json
    {
      "mcpServers": {
        "genie": {
          "url": "https://genie.livelike.ai/mcp"
        }
      }
    }
    ```

    To sign in, open **Cursor Settings > MCP** and click **Login** next to **genie**. In the Cursor CLI, run `cursor-agent mcp login genie`.
  </Tab>

  <Tab title="VS Code">
    Run this command in your terminal to add Genie for GitHub Copilot:

    ```shell
    code --add-mcp '{"name":"genie","type":"http","url":"https://genie.livelike.ai/mcp"}'
    ```

    To sign in, open the Command Palette, run **MCP: List Servers**, select **genie**, then **Start Server**, and allow the sign-in when VS Code asks.
  </Tab>

  <Tab title="Other assistants">
    Add `https://genie.livelike.ai/mcp` as a remote (HTTP) MCP server named **genie** in your assistant's MCP settings. Genie signs in with OAuth, so you don't need an API key. Then start the server's sign-in from your assistant's MCP settings.
  </Tab>

  <Tab title="Claude desktop app">
    Producers who don't work in a code editor can connect Genie to the Claude desktop app. Genie then works inside your Claude chats, so you can see which Arcade games can be built and which versions are available, without using a terminal.

    <Callout icon="📘" theme="info">
      ### **Note:** Custom connectors work on every Claude plan. On the Free plan you can add one custom connector.
    </Callout>

    **On a Claude Pro or Max plan**

    1. Open the Claude desktop app and go to **Customize > Connectors**.
    2. Click **+ Add**, then **Add custom connector**.
    3. Enter `https://genie.livelike.ai/mcp` and click **Continue**.
    4. Check the name (for example **Genie**). Leave the sign-in method as **OAuth**, then click **Add**.
    5. Click **Connect** next to Genie. A Genie window opens. Sign in if you're asked to.
    6. Select your application, or add its producer token in this window, then click **OK**.

    **On a Claude Team or Enterprise plan**

    An owner of your Claude organization adds Genie once for everyone:

    1. Go to **Organization settings > Connectors**, click **Add**, hover over **Custom** and select **Web**.
    2. Enter `https://genie.livelike.ai/mcp`, click **Continue**, then **Add**.

    Then each producer connects their own Genie account:

    1. Go to **Customize > Connectors** and find **Genie** (it has a **Custom** label).
    2. Click **Connect**. A Genie window opens. Sign in if you're asked to.
    3. Select your application, or add its producer token in this window, then click **OK**.

    **Use Genie in a chat**

    1. Start a new chat in the Claude desktop app.
    2. Click **+** at the lower left of the message box, then **Connectors**, and turn on **Genie**.
    3. Ask, for example: `Using the Arcade Game Builder, which games can I build?`

    <Callout icon="📘" theme="info">
      ### **Note:** A Claude chat can tell you which games and versions are available, but it can't build a game into your website or app. Building is done in a coding assistant.
    </Callout>
  </Tab>
</Tabs>

**Sign in and select your application**

When you start the sign-in in your coding assistant:

1. A Genie window opens. Sign in if you're asked to.
2. Select your application:
   - If you've already added its producer token in Genie, it's listed. Click it.
   - If not, add the producer token for your application in this window.
3. Click **OK**.

Once authenticated, **genie** shows as connected and works with the application you picked.

<br />

### Step 2: Choose a game

Open your project in your coding assistant and ask:

```text
Using the Arcade Game Builder, which games can I build?
```

Genie lists every game that can be built, with its current version. You don't need the exact name. Describe the game (for example "a quiz game") and Genie suggests a match for you to confirm.

<br />

### Step 3: Build the game

Ask your assistant to build the game:

```text
Using the Arcade Game Builder, build the Trivia game into my app.
```

Before writing any code, your assistant asks you a few short questions in one message:

1. **Environment**: development, staging or production.
2. **Client ID**: your LiveLike application Client ID.
3. **Game ID**: the Arcade Game ID of this game.
4. **Instance ID**: only for games that need one. In Trivia it's optional, and if you leave it blank the game picks the current trivia itself.
5. **Theme**: describe the look you want (for example "stadium night, navy and gold"), or say **Surprise me**.
6. **Framework**: asked only when your project is empty. Otherwise the framework you already use is used.

Then it builds the game. Game behaviour such as timers, points, the welcome screen and sharing isn't hard-coded. Each game instance's settings in the Arcade CMS turn these on or off, the same as with the standard Arcade games.

<Callout icon="📘" theme="info">
  ### **Note:** You can also pass `clientId`, `gameId`, `instanceId` and an optional `accessToken` (for signed-in users) as URL parameters. They override the configured values.
</Callout>

<br />

### Step 4: Keep the version record

When the build is done, your assistant adds a file called `livelike/arcade.json` to your project. It records which version of each game you built:

```json
{
  "common": "1.0.0",
  "games": { "trivia": "1.25.1" }
}
```

Commit this file with your code. It's how Genie knows which guides to use when you make changes or upgrade later.

<Callout icon="📘" theme="info">
  ### **Note:** If this file is missing, Genie can't tell which version your game was built with. It asks you for the version, or uses the latest guides.
</Callout>

<br />

### What you can ask

Once Genie is connected, describe what you want in plain language. For example:

**Create a game**

```text
Using the Arcade Game Builder, build the Guess the Word game into my app.
```

**List the games you can build**

```text
Using the Arcade Game Builder, which games can I build?
```

**Check the available versions of a game**

```text
Using the Arcade Game Builder, check my Arcade games for updates.
```

Genie compares the versions in your `livelike/arcade.json` with the latest releases and shows what each newer version adds.

**Upgrade to a newer version**

```text
Using the Arcade Game Builder, upgrade my Trivia game to the latest version.
```

Your assistant applies the changes for every version in between, oldest first, and then updates `livelike/arcade.json`.

<br />

## Please Note

- New builds always use the **latest version** of a game.
- Games are built through your coding assistant. Genie's chat on the web and Claude chats in the desktop app can tell you which games are available, but they can't write code into your app.