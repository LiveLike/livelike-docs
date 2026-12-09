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
   - in [Genie](https://genie-dev.livelike.ai), after you sign in, or
   - in the Genie window that opens when you connect Genie (Step 1).
2. An AI coding assistant that supports MCP servers, for example [Claude Code](https://docs.claude.com/en/docs/claude-code). Producers who don't work in a code editor can connect Genie to the Claude desktop app instead (see the **Claude desktop app** tab in Step 1).
3. Your **Client ID** and the **Game ID** of the game you want to build. You can find both in the Arcade CMS. Some games also need an **Instance ID**.

<Callout icon="📘" theme="info">
  ### **Note:** An application can only be selected once a producer token has been added for it.
</Callout>

<br />

### Step 1: Connect Genie

Pick where you'll use Genie.

<Tabs>
  <Tab title="Coding assistant">
    **Add the Genie MCP to your coding assistant**

    Run this command in your terminal:

    ```shell
    claude mcp add --transport http genie https://genie.livelike.ai/mcp
    ```

    <Callout icon="📘" theme="info">
      ### **Note:** To use Genie in every project on your machine, add `--scope user` to the command above. Other coding assistants can connect by adding `https://genie.livelike.ai/mcp` as a remote (HTTP) MCP server.
    </Callout>

    **Authenticate with Genie and select your application**

    1. Open your coding assistant and open its MCP server list. In Claude Code, type `/mcp`.
    2. Select **genie**.
    3. Click **Authenticate**.
    4. A Genie window opens. Sign in if you're asked to.
    5. Select your application:
       - If you've already added its producer token in Genie, it's listed. Click it.
       - If not, add the producer token for your application in this window.
    6. Click **OK**.

    Once authenticated, **genie** shows as connected and works with the application you picked.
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
      ### **Note:** A Claude chat can tell you which games and versions are available, but it can't build a game into your website or app. Building is done in a coding assistant (see the **Coding assistant** tab).
    </Callout>
  </Tab>
</Tabs>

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
