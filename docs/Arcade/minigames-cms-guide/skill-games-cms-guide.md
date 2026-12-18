---
title: Skill Games CMS Guide
hidden: false
---
Skill games are quick arcade games that fans play for a high score, such as penalty kicks, darts, golf, basketball or word games. They all share the same setup in the CMS, so this one guide covers every skill game. Each fan's score turns into reward points and counts towards the leaderboard.

Ask your LiveLike team which skill games are available for your application.

**Jump to:** [Quick start](#quick-start) · [All steps](#set-up-a-skill-game) · [Attempts and schedule](#2-general-config) · [Points](#3-rewards--configuration) · [Game art](#5-assets) · [Go live](#8-live-game-manager) · [Add to your site](#add-the-game-to-your-site-or-app) · [Common questions](#common-questions)

## Find the game

1. Log in to the [Arcade CMS](https://arcade-cms.livelikecdn.com/) and select your organisation and application.
2. Select the skill game you want from the list of games, for example **Penalty Kicks**.

You'll see every instance of that game in your application, with who created and last updated it and its status (**DRAFT** or **ACTIVE**). Click **Create New**, type a name and click **Create** to start a new one.

Click the **⋯** menu next to a game to **Preview**, **Edit**, **Rename** or **Delete** it, or get its **Embed Code**.

## Quick start

1. **[General config](#2-general-config)** - set the start and end dates and how many attempts fans get.
2. **[Rewards & configuration](#3-rewards--configuration)** - pick the reward item fans earn points in.
3. **[Assets](#5-assets)** - swap in your own images if you want to.
4. **[Live game manager](#8-live-game-manager)** - click **Publish Game**, then **Finish**.

## Set up a skill game

Setup takes 8 steps and is the same for every skill game. **Next Step** saves each one, and you can click any step in the left menu to go back to it.

| Step (click to jump) | What you set | Required? |
| :--- | :--- | :--- |
| [1. Welcome](#1-welcome) | Nickname, how to play and terms | Optional (defaults provided) |
| [2. General config](#2-general-config) | Dates, attempts and score limits | Yes (defaults provided) |
| [3. Rewards & configuration](#3-rewards--configuration) | Reward items and a points cap | Optional |
| [4. Social sharing](#4-social-sharing) | Share button and message | Optional |
| [5. Assets](#5-assets) | The game's images and sounds | Optional (stock art provided) |
| [6. Theme](#6-theme) | Logos, fonts and colours | Optional (default theme) |
| [7. Localization](#7-localization) | Other languages | Optional |
| [8. Live game manager](#8-live-game-manager) | Put the game live | Yes |

### 1. Welcome

* **Nickname Selection Section** - a **Nickname Title** (up to 50 characters) and **Nickname Sub Text** (up to 150) for the screen where new fans choose the name shown on the leaderboard.
* **How to Play** - a **Title** (up to 50 characters) and a **Description**. You can use bold, italics and links.
* **Show Terms & Conditions** - shows your terms on the welcome screen. Add the text, the **Terms & Conditions Link** and the **Link Text** (up to 50 characters).

[↑ Back to all steps](#set-up-a-skill-game)

### 2. General config

**Schedule**

* **Start Date & Time (UTC)** - when the game becomes available.
* **End Date & Time (UTC)** - when it closes. By default this is about a month after the start.

The summary next to each date shows it in your own time zone.

**General**

* **Attempts** - tick **Unlimited**, or untick it and enter how many attempts each fan gets.
* **Reset interval (hours)** - use with a set number of attempts to give fans new attempts after this many hours.
* **Submission limit** - the highest score that can be submitted. Enter 0 for no limit.
* **Only keep a player's best score** - runs that don't beat a fan's best are thrown away, with no score and no points.

<Image align="center" width="600px" src="https://files.readme.io/5281c3dbd31295503cd023daab201385e1e7aff9bb4e2535042abda72d0d41e6-sk-02-general.jpg" />

> 📘 Use the submission limit
>
> Set it a little above the best score a fan could really get. Anything higher is rejected, which keeps the leaderboard fair.

[↑ Back to all steps](#set-up-a-skill-game)

### 3. Rewards & configuration

* **Select Reward Items** - the reward items fans earn points in.
* **Reward Limit** - the most points a fan can earn, per **Daily** or **Monthly** period. Leave it at 0 if you don't want a cap.

Fans get reward points equal to their game score from each attempt. Their leaderboard score is the total of all their attempts.

[↑ Back to all steps](#set-up-a-skill-game)

### 4. Social sharing

Turn on **Enable Share** to add a **Share** button to the result screen. Its colours are set in [Theme](#6-theme).

* **Deep Link URL** - the link fans share.
* **Share Message** - the text fans share. `#score` and `#bestScore` are replaced with the fan's latest and best score, and `#gameName` with the game's name. A preview shows how it will look.

[↑ Back to all steps](#set-up-a-skill-game)

### 5. Assets

Every image and sound in the game, in two tabs: **Images** and **Audio**. Click **Download** to get a file and **Replace** to upload your own version, for example a background with your stadium or a ball in your colours.

<Image align="center" width="600px" src="https://files.readme.io/6d3c5fd6a4722d1df52fc68581f597ee9019e6cd8fe59be133d5568793c593cf-sk-05-assets.jpg" />

> 📘 Keep the same size
>
> Download the original first and keep your version the same size and file type, so it fits the game.

[↑ Back to all steps](#set-up-a-skill-game)

### 6. Theme

* **Theme** - choose **Existing** or **New**. Use **Upload JSON** and **Download theme** to reuse a theme.
* **Brand Logo** - 60 x 60 recommended.
* **Game Logo** - a **Text** title or an **Image** (180 x 180 recommended).
* **Sponsor Logo** - shown next to the "Powered by" label.
* **Primary Font Family** - titles, buttons and body text.
* **Secondary Font Family** - scores, dates, the leaderboard and labels.

Logos can be PNG, JPG or SVG, up to 1 MB. The other tabs style each screen: Header, Welcome Screen, Profile Screen, Information Screen, Setting Screen, Score Screen, Leaderboard, Reward History, Campaign Status Screen and No Internet Screen.

> 🚧 Themes are shared
>
> A theme can be used by more than one game in your application. Any change to an existing theme, including its logos, shows in every game that uses it. To brand one game on its own, choose **New** first.

> 📘 This is the stock design
>
> In the CMS you can change colours, logos, images, sounds, fonts and text, but the layout and gameplay stay the same. If you want something different, talk to your LiveLike team about a custom build.

[↑ Back to all steps](#set-up-a-skill-game)

### 7. Localization

Turn on **Enable Localisation** to offer the game in more than one language.

* Click **Add language** to add one.
* **Show Language Switcher** - lets fans switch language. It only appears when more than one language is on.
* **Translations** - edit the text for each screen. Filter by **Missing only** or **Has issues**, or use **AI Translate** to fill in a first draft. Check AI translations before you go live.
* Use **Download Template** and **Upload CSV** to edit translations in a file.

Some text has placeholders in curly brackets, such as `{count} attempts left`. Keep them as they are in every language.

[↑ Back to all steps](#set-up-a-skill-game)

### 8. Live game manager

Click **Publish Game** to put the game live, then **Finish**.

## Add the game to your site or app

1. Use **Preview** in the **⋯** menu to play the game as a fan would.
2. Choose **Embed Code** in the same menu and copy the code.
3. Send it to your web team with the [Technical Integration Guide](https://docs.livelike.com/docs/arcade). They add it to your page and pass in the signed-in fan's details, so each fan's scores are saved to their profile.

## Common questions

| Question | Answer |
| :--- | :--- |
| **Is setup different for each skill game?** | No. Every skill game has the same 8 steps. Only the art in [Assets](#5-assets) changes. |
| **How do I limit how often fans play?** | Untick **Unlimited** next to **Attempts** and set a **Reset interval** in [General config](#2-general-config). |
| **How many points do fans get?** | Their game score from each attempt. Cap it with **Reward Limit** in [Rewards & configuration](#3-rewards--configuration). |
| **Does the leaderboard show the best score or the total?** | The total of all attempts. To count only better runs, turn on **Only keep a player's best score** in [General config](#2-general-config). |
| **How do I stop impossible scores?** | Set a **Submission limit** in [General config](#2-general-config). |
| **Can I use my own images?** | Yes. Use **Replace** in [Assets](#5-assets). |
| **The game is still a draft** | Click **Publish Game** on the [Live game manager](#8-live-game-manager) step. |
| **I changed the theme and another game changed too** | Themes are shared. Choose **New** in [Theme](#6-theme) to brand one game on its own. |

Need something that isn't covered here? Contact your LiveLike team.
