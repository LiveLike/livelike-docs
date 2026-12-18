---
title: Pick Your Team CMS Guide
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
Pick Your Team lets fans pick a starting XI before a match. After the match, you publish the real lineup and fans earn points for every player they got right. You can run it from a live data feed, or from your own fixtures and squads with a CSV file.

**Jump to:** [Quick start](#quick-start) · [All steps](#set-up-your-game) · [Fixtures](#2-sports--tournament) · [Squads](#3-media-library) · [Points](#5-rewards-and-social) · [Control panel](#run-your-game-control-panel) · [Common questions](#common-questions)

## Find the game

1. Log in to the [Arcade CMS](https://arcade-cms.livelikecdn.com/) and select your organisation and application.
2. Select **Pick Your Team** from the list of games.

You'll see every Pick Your Team game in your application with its status. Click **Create New**, type a name and click **Create** to start a new game. It stays a **Draft** until you publish it.

Click the **⋯** menu next to a game to **Preview**, **Edit**, **Rename** or **Delete** it, get its **Embed Code**, or open the **Control Panel**.

## Quick start

The shortest path to a live game:

1. **[Sports & Tournament](#2-sports--tournament)** - pick a live data feed and tournament, or upload your fixtures by CSV.
2. **[Media library](#3-media-library)** - for CSV games, upload your squads. Feed games get squads from the feed.
3. **[Rewards and Social](#5-rewards-and-social)** - set the points per correct player and pick a reward item.
4. **[Schedule](#8-schedule)** - choose **Publish Now** and click **Finish**.
5. After each match, publish the real lineup in the **[Control panel](#run-your-game-control-panel)**.

## Set up your game

Setup takes 8 steps. **Next Step** saves each one, and you can go back to any step later. Hover over the **?** next to any field for a quick explanation.

| Step (click to jump) | What you set | Required? |
| :--- | :--- | :--- |
| [1. Welcome screen](#1-welcome-screen) | Start button, welcome text, terms and rules | Optional (can be skipped) |
| [2. Sports & Tournament](#2-sports--tournament) | Data feed or CSV fixtures, and how fans pick | Yes |
| [3. Media library](#3-media-library) | Squads, team logos and player photos | Yes for CSV games |
| [4. Layout](#4-layout) | How fixtures are shown and when picks open and lock | Optional (defaults provided) |
| [5. Rewards and Social](#5-rewards-and-social) | Points, leaderboards and sharing | Yes, if you want points |
| [6. Theme & Branding](#6-theme--branding) | Logos, fonts and colours | Optional (default theme) |
| [7. Localization](#7-localization) | Other languages | Optional |
| [8. Schedule](#8-schedule) | Publish now or save a draft | Yes |

### 1. Welcome screen

* **Button Label** - the text on the start button.
* **Welcome text** - turn on to add a **Welcome text title** and **Text information**. Use `<br>` to start a new line.
* **Terms & Conditions** and **URL** - a short line about your terms and a link to them.
* **Rules** - turn on to add a rules screen.
* **Skip this step** - turn on to send fans straight into the game.

A phone preview on the right shows your changes as you go.

<Image align="center" width="600px" src="https://files.readme.io/004c5611bfebd270b7edeaf2e0c96d0fffce6a0a34ae4c7d5f1a564f77c4bb41-pyt-01-welcome.jpg" />

[↑ Back to all steps](#set-up-your-game)

### 2. Sports & Tournament

Choose the sport, then where your fixtures come from.

**Option A: Live Data Feed**

1. Pick the data provider under **Select data source**. You'll see **Verified** once your application's feed details are in place.
2. **Select tournament**, then the teams and fixtures to include (1, 5 or all).
3. Turn on **Auto-add new fixtures** to add new fixtures for your teams automatically. New fixtures are added every 6 hours.

<Image align="center" width="600px" src="https://files.readme.io/3adc8cc07a7526c66bbd3157831ff65e8f4c5136c80d5f2e161026c7cc59a921-pyt-02-sports.jpg" />

**Option B: CSV File**

Use this when there's no feed for your sport or competition.

1. Click **Download Template**. Each row is one fixture with `MATCH_ID`, `TEAM_A`, `TEAM_B`, `MATCH_TIME` (in UTC, for example `2026-12-27T15:00:00Z`), `ROUND`, `VENUE` and `TOURNAMENT`.
2. Fill it in, then click the upload box and pick your file.
3. Check the preview. It shows how many fixtures are new, updated or unchanged. Click **Apply**.
4. To add one more fixture by hand, click **Add fixture**. To remove one, click the bin icon.

<Image align="center" width="700px" src="https://files.readme.io/dac3a7b1fb5b9ca68a9f7b59a7af5593fc0535d0e0270975bc84b29b393cb1b7-pyt-02c-preview.jpg" />

<Image align="center" width="600px" src="https://files.readme.io/ede3ee896fa918d0a311a2e0b3edf4e81501b7e414822cdb1b2aa10aad53ee6b-pyt-02b-csv.jpg" />

**For both options**

* **End Prediction Before** - how many hours and minutes before kickoff picks close.
* **Show past fixtures** - **All**, **Only If Participated** or **None**.
* **Let users pick players** - from the **Same Team** only, or from **All Teams** in the fixture.
* **Enable formation option** - let fans arrange their players in a formation.
* **Always show fixture selection** - show the fixture list even when there's only one fixture.

[↑ Back to all steps](#set-up-your-game)

### 3. Media library

Add your squads, team logos and player photos.

1. Click **Download roster template**. It already lists your teams.
2. Fill in one row per team and one row per player:
   * `TYPE` - `team` or `player`.
   * `TEAM_NAME` - must match the team name from your fixtures.
   * For players, `NAME` and `POSITION` (`Goalkeeper`, `Defender`, `Midfielder` or `Attacker`).
   * Optional: `JERSEY_NO`, `COUNTRY`, `IMAGE_URL` (a public image link) and `FOOT` (`Left` or `Right`). On a `team` row, `IMAGE_URL` is the team logo.
3. Click **Browse file** and upload it.
4. Pick a team under **Preview** to check its logo and players. You can edit a player in the table, add one with **Add player**, or remove one with the bin icon.

Each team needs at least 11 players, including every position. If any row is wrong, the whole file is rejected, so check positions and team names first. For player photos, use at least 400 x 900 pixels and up to 1 MB.

<Image align="center" width="600px" src="https://files.readme.io/13149f2bc6993b83b57d677b6e700b86b1ee14e310d91c15e3acf6b37158006f-pyt-03-media.jpg" />

[↑ Back to all steps](#set-up-your-game)

### 4. Layout

* **Schedule type** - **Multiple** shows several fixtures at once. **One by One** shows one fixture at a time. If you picked more than one team, use **Multiple**, so fans don't miss matches that kick off at the same time.
* **Fixture visibility** - when fixtures appear in the fan's list: **All Time**, **Daily**, **Weekly**, **Monthly** or **Custom**.
* **Show results only for participated fixtures** - the Results tab only shows fixtures where the fan picked a team.
* **Prediction timing** (in UTC):
  * **Predictions open** - how long before kickoff picks open, or turn on **Always ON**.
  * **Predictions lock** - how long before kickoff picks close. This replaces **End Prediction Before** from step 2.
  * **Results visible** (One by One only) - how long after kickoff the result stays on screen, or **Until next match**.

<Image align="center" width="600px" src="https://files.readme.io/73179e3c1c19de124f78659f57885789181271a5f39c2a023bf0e70bde3fbf70-pyt-04-layout.jpg" />

[↑ Back to all steps](#set-up-your-game)

### 5. Rewards and Social

**Rewards**

1. Turn on **Enable points per correct answer** and set the **Points per correct answer**. Fans earn this for each player they picked who's in the real lineup.
2. Tick **Reward Points for correct formation** to also give points for the right formation. This needs **Enable formation option** on in step 2.
3. Set a **Points Label**, for example "Points".
4. Under **Select reward item**, pick up to 2 reward items to collect points in.
5. Under **Select leaderboard types**, pick **Monthly** or **Fixture**. These leaderboards are created for you when points go out.

<Image align="center" width="600px" src="https://files.readme.io/604cac3000d4d207587a3beaabc408865ebf823eae28e13e440ce76e361e7fae-pyt-05-rewards.jpg" />

**Social**

* **Allow share image** - let fans share an image of their team. Set the **Share message** and the **Deeplink**, which is where the shared link takes people.
* **Include Image URL?** - creates a link with a preview image. Leave it on so the link shows a preview on every platform.
* **Subdomain** - your own name for share links.
* **Allow download image** - let fans save the image of their team.
* **Next Best Action** - an optional button in the "Predictions Submitted" popup that sends fans somewhere next. Set a label (up to 25 characters) and a link. Leave the link blank to hide it.

> 📘 Good to know
>
> Reward items are set up for your application in the LiveLike CMS. If you don't see the one you need, ask your LiveLike team.

[↑ Back to all steps](#set-up-your-game)

### 6. Theme & Branding

* **Theme** - use an existing theme, create a new one, or upload a theme file. Use **Download theme** to save your theme and reuse it.
* **Brand Logo** and **Sponsor Logo** - at least 60 x 60 pixels, PNG or JPG, up to 1 MB.
* **PYT logo type** - a **Title** and **Subtext** as text, or a **Game Logo** image.
* **Font family**, **Hashtag message** and a **Background color (For desktop)**.

The other tabs style each screen: Welcome screen, Team / fixtures, The playground, Match results, Players list, Information, Settings, Leaderboard, Share and Submitted popup.

> 🚧 Themes are shared
>
> A theme can be used by more than one game in your application. Any change to an existing theme, including its logos, shows in every game that uses it. To brand one game on its own, choose **New Theme** first.

<Image align="center" width="600px" src="https://files.readme.io/5380fc1a4360aa6661a989a1f2ae77e9b41c5766cac95ae25a723283ffc0ac6c-pyt-06-theme.jpg" />

> 📘 This is the stock design
>
> In the CMS you can change colours, logos, images, fonts and text, but the layout stays the same. If you want a different layout, talk to your LiveLike team about building your own front end.

[↑ Back to all steps](#set-up-your-game)

### 7. Localization

Add languages by code (for example `en` for English), pick the default, choose whether fans can switch language, and set a font for each language. Use the **Game Content** tab to translate the text fans see.

[↑ Back to all steps](#set-up-your-game)

### 8. Schedule

* **Publish Now** - the game goes live when you click **Finish**.
* **Save Draft** - keep it as a draft and finish later.

## Run your game: control panel

After each match, publish the real lineup so fans get their points. Click the **⋯** menu next to your game and choose **Control Panel**.

### Automatic lineups (data feed games)

Games that use a live data feed show two switches at the top:

* **Enable AI resolution** - the lineup is filled in from the data feed 30 minutes after kickoff.
* **Enable auto-distribute** - points then go out automatically. This needs AI resolution on.

With both on, you don't need to do anything after each match. CSV games don't have these switches, so you publish each lineup by hand.

### Publish a lineup by hand

**1. Select a fixture.** Use the filters to find it: **Past**, **Future**, **Not saved**, **Saved** or **Distributed**. You can also search by fixture ID, team ID or team name.

<Image align="center" width="700px" src="https://files.readme.io/8598532a9b2857ec00f2ffd88524a609b270537f76229100a3cc5d577b5a3562-pyt-cp-1-fixture.jpg" />

**2. Select a team.** Pick the team whose lineup you're entering. Click the copy icon to copy the fixture ID.

<Image align="center" width="700px" src="https://files.readme.io/aca2f744ae152d6b094cbf163679ffec9a4f475c930d17849488aa5eb98f0dcf-pyt-cp-2-team.jpg" />

**3. Select the starting XI.**

1. Pick the **Formation** the team played, or **Custom**.
2. Use **Start from** to load the **Saved lineup**, the **Feed lineup** or the team's **Last lineup**, then adjust. Or add players one by one with **+**. Filter by position or search by name to find them.
3. When all 11 are in the **Starting XI**, click **Save lineup**.
4. Click **Distribute** to give fans their points.

<Image align="center" width="700px" src="https://files.readme.io/210970856576aab479f1379119edbd5c7778eef18c12481d5d63a7ea5feaff8a-pyt-cp-3-players.jpg" />

> 🚧 Check before you distribute
>
> Points go to fans as soon as you click **Distribute**, so check the lineup and formation first.

## Add the game to your site or app

1. Use **Preview** in the **⋯** menu to play the game as a fan would.
2. Choose **Embed Code** in the same menu and copy the code.
3. Send it to your web team with the [Technical Integration Guide](https://docs.livelike.com/docs/arcade). They add it to your page and pass in the signed-in fan's details, so each fan's team and points are saved to their profile.

For apps, the game can run in a web view. See [Native Share & Download Interface Integration](https://docs.livelike.com/docs/native-share-and-download-interface-integration-ios-android-react-native).

## Common questions

| Question | Answer |
| :--- | :--- |
| **There's no data feed for my sport or league** | Choose **CSV File** in [step 2](#2-sports--tournament) and upload your fixtures, then your squads in [step 3](#3-media-library). |
| **My roster file was rejected** | One bad row rejects the whole file. Check every player has a `POSITION` of `Goalkeeper`, `Defender`, `Midfielder` or `Attacker`, team names match your fixtures, and each team has at least 11 players with every position. |
| **How do I add fixtures later?** | For feed games, turn on **Auto-add new fixtures**. For CSV games, upload a new file or click **Add fixture**. The preview shows what's new or updated before you apply it. |
| **Fans see two matches at the same time but can only pick one** | Set **Schedule type** to **Multiple** in [Layout](#4-layout). |
| **Picks closed too early or too late** | Check **Predictions lock** in [Layout](#4-layout). It replaces the setting in step 2. All times are in UTC. |
| **Fans aren't getting points** | Check points are on and a reward item is picked in [step 5](#5-rewards-and-social), then make sure the lineup is saved and distributed in the [control panel](#run-your-game-control-panel). |
| **Can points go out automatically?** | Yes, for data feed games. Turn on **Enable AI resolution** and **Enable auto-distribute** in the control panel. |
| **I changed the theme and another game changed too** | Themes are shared. Choose **New Theme** in [Theme & Branding](#6-theme--branding) to brand one game on its own. |

Need something that isn't covered here? Contact your LiveLike team.
