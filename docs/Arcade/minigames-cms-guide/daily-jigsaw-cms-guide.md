---
title: Daily Jigsaw Puzzle CMS Guide (Early Access)
hidden: false
---
Daily Jigsaw Puzzle gives fans a new picture puzzle every day. Fans put the pieces back together against the clock, and they score more for finishing faster in fewer moves. You add one image for each day.

> 📘 Early Access
>
> Daily Jigsaw Puzzle is in Early Access. Screens and options may change. Talk to your LiveLike team before you plan a launch around it.

**Jump to:** [Quick start](#quick-start) · [All steps](#set-up-daily-jigsaw) · [Scoring](#1-settings) · [Puzzles](#3-puzzles) · [Go live](#8-live-game-manager) · [Add to your site](#add-the-game-to-your-site-or-app) · [Common questions](#common-questions)

## Find the game

1. Log in to the [Arcade CMS](https://arcade-cms.livelikecdn.com/) and select your organisation and application.
2. Select **Daily Jigsaw Puzzle** from the list of games.

You'll see every jigsaw game in your application, with who created and last updated it and its status (**DRAFT** or **ACTIVE**). Click **Create New**, type a name and click **Create** to start a new one.

Click the **⋯** menu next to a game to **Preview**, **Edit**, **Rename** or **Delete** it, or get its **Embed Code**.

## Quick start

1. **[Settings](#1-settings)** - pick the start date and the time a new puzzle drops each day.
2. **[Puzzles](#3-puzzles)** - add an image for each day and choose the grid size.
3. **[Live game manager](#8-live-game-manager)** - click **Publish Game**, then **Finish**.

## Set up Daily Jigsaw

Setup takes 8 steps. **Next Step** saves each one, and you can click any step in the left menu to go back to it.

| Step (click to jump) | What you set | Required? |
| :--- | :--- | :--- |
| [1. Settings](#1-settings) | Schedule, time limit, replay and scoring | Yes (defaults provided) |
| [2. Game copies](#2-game-copies) | Text on each screen | Optional (defaults provided) |
| [3. Puzzles](#3-puzzles) | One image per day and its grid size | Yes |
| [4. Theme setup](#4-theme-setup) | Logos, fonts and colours | Optional (default theme) |
| [5. Social features](#5-social-features) | Sharing and a countdown | Optional |
| [6. Rewards & Leaderboard](#6-rewards--leaderboard) | Leaderboards and points | Optional |
| [7. Localization](#7-localization) | Other languages | Optional |
| [8. Live game manager](#8-live-game-manager) | Put the game live | Yes |

### 1. Settings

**Schedule**

* **Game Start Date** - the first day of the game.
* **Daily Puzzle Drop Time** - the time a new puzzle appears each day, in UTC. The summary shows it in your own time zone.

**Gameplay**

* **Time Limit (seconds)** - how long fans have to finish. The default is 60.
* **Allow playing same puzzle until next puzzle is added** - fans keep playing the last puzzle on days without a new one.
* **Allow playing past puzzles** - fans can go back to earlier days.
* **Show close button** - shows a close button in the game.

**Scoring**

| Field | Default |
| :--- | :--- |
| **Total score** | 1000 |
| **Minimum score** | 100 |
| **Time penalty (per second)** | 2 |
| **Move penalty (per move)** | 20 |

Score = Total score − (Time penalty × seconds taken) − (Move penalty × moves made). It never goes below the Minimum score, but fans who run out of time score 0.

For example, a fan who finishes in 30 seconds with 10 moves scores 1000 − 60 − 200 = 740.

<Image align="center" width="600px" src="https://files.readme.io/c7be49d96f8af5dffb33ff5efbe40b07fee1c5e84d39b9f6c6de0c220124a4a7-dj-01-settings.jpg" />

[↑ Back to all steps](#set-up-daily-jigsaw)

### 2. Game copies

The text on each screen, in tabs: Welcome Screen, Result Screen, Returning Player, Game Screen, Timeout Screen, Error / Offline, Leaderboard and How to Play. The preview updates as you type. Use **Import CSV** and **Export CSV** to edit the text in a file.

[↑ Back to all steps](#set-up-daily-jigsaw)

### 3. Puzzles

Each row is one day's puzzle.

1. Click **Add new row**. The next date is filled in for you.
2. Click the pencil next to **Image URL**, paste a link to your image, and click the tick. Use the eye icon to preview it.
3. Set **Cols** and **Rows** for that day's grid, for example 4 x 4. Each day can have a different size.
4. Click the **x** at the start of a row to remove it.

Turn on **Show in local timezone** to see dates in your own time zone instead of UTC.

<Image align="center" width="600px" src="https://files.readme.io/87fd9917fc2432cc92195f1fc134dce559e6127b2f76d95a2862a6daa5464b06-dj-03-puzzles.jpg" />

> 📘 Bigger grids are harder
>
> A 3 x 3 grid has 9 pieces and a 5 x 5 grid has 25. Start easy early in the week and make it harder towards the weekend.

[↑ Back to all steps](#set-up-daily-jigsaw)

### 4. Theme setup

* **Theme** - use an existing theme or create a new one. Use **Upload Theme** and **Download Theme** to reuse a theme.
* **Brand Logo**, **Sponsor Logo**, **Game logo type** (a **Title** or a **Game Logo** image) and **Game font**.

The other tabs style each screen: Welcome Screen, Timeout Screen, Game Screen, How to Play, Result Screen, Setting Screen and Leaderboard.

> 🚧 Themes are shared
>
> A theme can be used by more than one game in your application. Any change to an existing theme, including its logos, shows in every game that uses it. To brand one game on its own, choose **New theme** first.

> 📘 This is the stock design
>
> In the CMS you can change colours, logos, images, fonts and text, but the layout stays the same. If you want a different layout, talk to your LiveLike team about building your own front end.

[↑ Back to all steps](#set-up-daily-jigsaw)

### 5. Social features

* **Enable Sharing** - fans can share their result. Set a **Share message (Win)**, a **Share message (Loss)** (up to 200 characters each) and a **Deeplink**. The default win message uses `{{date}}`, `{{time}}` and `{{moves}}` to fill in the fan's result.
* **Enable Countdown** - shows a countdown to the next puzzle.

[↑ Back to all steps](#set-up-daily-jigsaw)

### 6. Rewards & Leaderboard

Turn on **Enable Leaderboard** to rank fans. Pick the **Reward Items**, choose the durations in **Create New Leaderboards** (these are created for you when points are given out), and set the **Points Label**.

[↑ Back to all steps](#set-up-daily-jigsaw)

### 7. Localization

Turn on **Enable translations** to offer the game in more than one language.

* **Configuration** - add languages by code (for example `en` for English), pick the default, choose whether fans can switch language with **Allow Language Switch**, and set a font for each language.
* **Game Content** - translate the text on each screen.

[↑ Back to all steps](#set-up-daily-jigsaw)

### 8. Live game manager

Click **Publish Game** to put the game live, then **Finish**. If you click **Finish** without publishing, the game stays a **DRAFT**.

## Add the game to your site or app

1. Use **Preview** in the **⋯** menu to play the game as a fan would.
2. Choose **Embed Code** in the same menu and copy the code.
3. Send it to your web team with the [Technical Integration Guide](https://docs.livelike.com/docs/arcade). They add it to your page and pass in the signed-in fan's details, so each fan's scores are saved to their profile.

## Common questions

| Question | Answer |
| :--- | :--- |
| **What happens on a day with no puzzle?** | Turn on **Allow playing same puzzle until next puzzle is added** in [Settings](#1-settings), or add puzzles ahead of time. |
| **Can fans play earlier puzzles?** | Turn on **Allow playing past puzzles** in [Settings](#1-settings). |
| **How is the score worked out?** | Total score minus time and move penalties, never below the Minimum score. Running out of time scores 0. See [Settings](#1-settings). |
| **Can I upload images?** | Puzzles use a link to your image. Host it somewhere public and paste the link. |
| **Can each day be a different size?** | Yes. Set **Cols** and **Rows** for each row in [Puzzles](#3-puzzles). |
| **When does the new puzzle appear?** | At the **Daily Puzzle Drop Time** in [Settings](#1-settings), in UTC. |
| **The game is still a draft** | Click **Publish Game** on the [Live game manager](#8-live-game-manager) step. |
| **I changed the theme and another game changed too** | Themes are shared. Choose **New theme** in [Theme setup](#4-theme-setup) to brand one game on its own. |

Need something that isn't covered here? Contact your LiveLike team.
