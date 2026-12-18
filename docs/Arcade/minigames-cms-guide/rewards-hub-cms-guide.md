---
title: Rewards Hub (Beta) CMS Guide
hidden: false
---
Rewards Hub is one page where fans see their points and badges, find ways to earn more, and jump into your games. It ties your Arcade games and quests together, so fans have a home to come back to between games.

> 📘 Beta
>
> Rewards Hub is in Beta. It shows as **Rewards Hub (Beta)** in the CMS. The **Reward store** step is marked **Coming soon**.

**Jump to:** [Quick start](#quick-start) · [All steps](#set-up-your-rewards-hub) · [Points and badges](#1-badge-setup) · [Games](#3-play-games) · [Go live](#6-live-game-manager) · [Add to your site](#add-the-hub-to-your-site-or-app) · [Common questions](#common-questions)

## Find the game

1. Log in to the [Arcade CMS](https://arcade-cms.livelikecdn.com/) and select your organisation and application.
2. Select **Rewards Hub (Beta)** from the list of games.

You'll see every Rewards Hub in your application, with who created and last updated it and its status (**DRAFT** or **ACTIVE**). Click **Create New**, type a name and click **Create** to start a new one.

Click the **⋯** menu next to a hub to **Preview**, **Edit**, **Rename** or **Delete** it, or get its **Embed Code**.

## Quick start

The shortest path to a live hub:

1. **[Badge setup](#1-badge-setup)** - choose **New Theme**, add a title and pick the reward item fans' points come from.
2. **[Earn points](#2-earn-points)** - turn on quests, earn history or both.
3. **[Play games](#3-play-games)** - pick the games to list in the hub.
4. **[Live game manager](#6-live-game-manager)** - click **Publish Game**, then **Finish**.

## Set up your Rewards Hub

Setup takes 6 steps. **Next Step** saves each one, and you can click any step in the left menu to go back to it. **Next Step** stays greyed out until the required fields on a step are filled in. The phone on the right shows a live preview as you go.

| Step (click to jump) | What you set | Required? |
| :--- | :--- | :--- |
| [1. Badge setup](#1-badge-setup) | Theme, title, points and badge colours | Yes (title and reward item) |
| [2. Earn points](#2-earn-points) | Quests and earn history | Yes, one of the two |
| [3. Play games](#3-play-games) | Which games are listed | Yes, if games setup is on |
| [4. Reward store](#4-reward-store) | Coming soon | - |
| [5. Leaderboard](#5-leaderboard) | A leaderboard tab | Optional |
| [6. Live game manager](#6-live-game-manager) | Put the hub live | Yes |

### 1. Badge setup

This step sets the look of the top of the hub: the title, the points panel and the badges.

* **Theme** - **Use Existing** or **New Theme**. Every colour on this page is saved to the theme, so choose **New Theme** and give it a name before you change anything.
* **Headers** - the **Title** at the top of the hub (up to 15 characters, for example "Fan Rewards"), with its background, text and info icon colours.
* **Points Config** - turn **Points** on to show fans their balance. Pick the **First Selected Reward Item** the balance comes from. This is required. Turn on **Second Selected Reward Item** to show a second balance.
* **Empty state text** - what fans see when they have no points yet, for example "No points yet? Play a game to get started!"
* **Badges** - colours for the badge row, progress bar and badge descriptions.

The badges themselves, and the points needed to unlock each one, come from your application's badge settings. Ask your LiveLike team if you need to add or change badges.

<Image align="center" width="600px" src="https://files.readme.io/f788d67f7d828bda56da9b0feaeadf8b064c56eb678b528019732c1e7cd19593-rh-01-badges.jpg" />

> 🚧 Themes are shared
>
> A theme can be used by more than one hub in your application. Any colour you change on an existing theme shows in every hub that uses it. Choose **New Theme** first to style one hub on its own.

[↑ Back to all steps](#set-up-your-rewards-hub)

### 2. Earn points

Turn on **Earn points** to add an Earn Points tab, then turn on at least one of these:

* **Enable quests** - shows your quests, with each task, its progress, its points and a **Claim** button.
* **Earn history** - shows a list of the points each fan has earned, with the date and what they did.

The colour fields set the look of this tab. Quests are set up in your application, not in this step. Ask your LiveLike team if you need help creating them.

<Image align="center" width="600px" src="https://files.readme.io/f5f1bdb011fa8e79deabc4c0d0f19e0f6ab7f596943b7571d37a014e78e22485-rh-02-earn.jpg" />

[↑ Back to all steps](#set-up-your-rewards-hub)

### 3. Play games

Turn on **Games setup** to add a Play Games tab.

1. Click **Select Games** and tick the games to list, for example Trivia and Guess The Word.
2. For each game, choose which game from your application to link in its **Select ... Instance** list.

Under **Listed Games** you'll see the game categories: Knowledge, Prediction, Chance, Experiences and Community. The colour fields set the look of the game cards.

<Image align="center" width="600px" src="https://files.readme.io/6dcf8eaa6c8cdf78720d7a3d4ff088c66c560ab8721c72589e222e6186783ed0-rh-03-games.jpg" />

[↑ Back to all steps](#set-up-your-rewards-hub)

### 4. Reward store

The reward store is marked **Coming soon**. Leave it off and click **Next Step**.

[↑ Back to all steps](#set-up-your-rewards-hub)

### 5. Leaderboard

Turn on **Leaderboard** to add a leaderboard tab. Pick at least one leaderboard in **Select Leaderboard**, then set the colours, including how the fan's own row looks. Leave it off if you don't need it.

[↑ Back to all steps](#set-up-your-rewards-hub)

### 6. Live game manager

Click **Publish Game** to put the hub live, then **Finish**. If you click **Finish** without publishing, the hub stays a **DRAFT**.

## Add the hub to your site or app

1. Use **Preview** in the **⋯** menu to see the hub as a fan would.
2. Choose **Embed Code** in the same menu and copy the code.
3. Send it to your web team with the [Technical Integration Guide](https://docs.livelike.com/docs/arcade). They add it to your page and pass in the signed-in fan's details, so each fan sees their own points, badges and quests.

## Common questions

| Question | Answer |
| :--- | :--- |
| **Next Step is greyed out on Badge setup** | Pick a **First Selected Reward Item**, and keep the **Title** to 15 characters or fewer. |
| **"Please enable either earn history or quests"** | Turn on **Enable quests**, **Earn history** or both in [Earn points](#2-earn-points). |
| **"Please select at least one game"** | Pick a game in **Select Games** in [Play games](#3-play-games), or turn **Games setup** off. |
| **"Please select at least one leaderboard"** | Pick a leaderboard in [Leaderboard](#5-leaderboard), or turn it off. |
| **How do I change the badges?** | Badges come from your application's badge settings. Ask your LiveLike team. |
| **Can fans spend points in the hub?** | The reward store is marked **Coming soon**. |
| **I changed a colour and another hub changed too** | Themes are shared. Choose **New Theme** in [Badge setup](#1-badge-setup) to style one hub on its own. |
| **The hub is still a draft** | Click **Publish Game** on the [Live game manager](#6-live-game-manager) step. |

Need something that isn't covered here? Contact your LiveLike team.
