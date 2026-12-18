---
title: Match Up CMS Guide
hidden: false
---
Match Up is a daily word puzzle. Fans see a grid of words and find the groups of four that belong together, like four clubs in the same league or four positions on the pitch. You build a puzzle for each day, and fans come back for the next one.

**Jump to:** [Quick start](#quick-start) · [All steps](#set-up-match-up) · [Build puzzles](#4-puzzle-builder) · [Points](#6-rewards) · [Go live](#10-publish) · [Add to your site](#add-the-game-to-your-site-or-app) · [Common questions](#common-questions)

## Find the game

1. Log in to the [Arcade CMS](https://arcade-cms.livelikecdn.com/) and select your organisation and application.
2. Select **Match Up** from the list of games.

You'll see every Match Up game in your application, with who created and last updated it and its status (**DRAFT** or **ACTIVE**). Click **Create New**, type a name and click **Create** to start a new one.

Click the **⋯** menu next to a game to **Preview**, **Edit**, **Rename** or **Delete** it, or get its **Embed Code**.

## Quick start

The shortest path to a live game:

1. **[Game settings](#2-game-settings)** - pick the start date and the time the puzzle changes each day.
2. **[Puzzle settings](#3-puzzle-settings)** - choose the grid size and how many mistakes fans can make.
3. **[Puzzle builder](#4-puzzle-builder)** - add a puzzle for each day, by hand or with AI.
4. **[Rewards](#6-rewards)** - pick a reward item and set the points if you want points to count.
5. **[Publish](#10-publish)** - click **Publish Game**, then **Finish**.

## Set up Match Up

Setup takes 10 steps. **Next Step** saves each one, and you can click any step in the left menu to go back to it. Hover over the **?** next to a field for a quick explanation.

In the examples below we build a puzzle with three groups: Harbour League clubs, positions, and things on a pitch.

| Step (click to jump) | What you set | Required? |
| :--- | :--- | :--- |
| [1. Welcome](#1-welcome) | Welcome title, text and button | Optional (can be skipped) |
| [2. Game settings](#2-game-settings) | Start date and daily reset time | Yes |
| [3. Puzzle settings](#3-puzzle-settings) | Grid size, mistakes and replay options | Yes |
| [4. Puzzle builder](#4-puzzle-builder) | The puzzles, one per day | Yes |
| [5. Game copy](#5-game-copy) | Result messages and other text | Optional (defaults provided) |
| [6. Rewards](#6-rewards) | Reward items, leaderboards and points | Yes, if you want points to count |
| [7. Meta](#7-meta) | Share button and a follow-on button | Optional |
| [8. Theming & Branding](#8-theming--branding) | Logos, fonts and colours | Optional (default theme) |
| [9. Localization](#9-localization) | Other languages | Optional |
| [10. Publish](#10-publish) | Put the game live | Yes |

### 1. Welcome

* **Welcome Title** - up to 50 characters, for example "How to Play".
* **Information Text** - a short intro (bold, italics, lists and links).
* **Button Text** - up to 20 characters, for example "Start".

Turn on **Skip this step** if you want fans to go straight into the puzzle.

<Image align="center" width="600px" src="https://files.readme.io/c6767b59c93e3d1ff4f908126b2e359027eeb2811b3e4825acd63e6afba86497-mu-01-welcome.jpg" />

[↑ Back to all steps](#set-up-match-up)

### 2. Game settings

* **Start Date** - the first day the game is available.
* **Reset Time (UTC)** - the time a new puzzle takes over each day. The summary shows it in your own time zone.

[↑ Back to all steps](#set-up-match-up)

### 3. Puzzle settings

| Setting | What it does |
| :--- | :--- |
| **Max Attempts** | How many mistakes a fan can make before the puzzle ends. The default is 4 |
| **Grid Layout** | **4x3** (12 words, 3 groups), **4x4** (16 words, 4 groups) or **4x5** (20 words, 5 groups) |
| **Allow shuffle grid** | Adds a shuffle button so fans can mix up the words |
| **Play Until Next Puzzle** | Fans keep playing the last puzzle until the next one loads |
| **Play Past Puzzles** | Fans can go back to earlier puzzles |
| **Allow Play Again** | Fans can replay a puzzle after finishing it |

<Image align="center" width="600px" src="https://files.readme.io/1d4806c5dd9e24705b85bf933f2c06967be00e8e291d2e0c1cc7ef653ca10909-mu-03-puzzle-settings.jpg" />

[↑ Back to all steps](#set-up-match-up)

### 4. Puzzle builder

Each row is one day's puzzle.

1. Click **Add Date** to add a day. The date and reset time come from [Game settings](#2-game-settings).
2. Open each group (**Category 1**, **Category 2** and so on) and fill in:
   * **Category Name** - up to 50 characters, for example "Harbour League clubs".
   * **Difficulty** - how hard the group is, from Easy to Hard.
   * **Word 1** to **Word 4** - up to 20 characters each. Words are shown in capitals.
3. Open **Hints** to add up to 6 hints for the day, up to 60 characters each. Type a hint and click the arrow to add it.
4. Click **−** next to a day to remove it.

The number of groups depends on the **Grid Layout** you picked. Make sure each word fits only one group, or fans will get stuck.

<Image align="center" width="600px" src="https://files.readme.io/d24e3047bf505159f0bc0fa8cf90eadd0191f59dfc36faa6ab5cfce66cc9caec-mu-04-builder.jpg" />

**Generate with AI** drafts puzzles for you. Type a theme (or pick one like Sports or Geography) and choose how many days to make: 1, 5 or 10. Each puzzle comes with its groups and hints, and you review the drafts before they're added. Check every word before you publish.

> 📘 Show in timezone
>
> Dates are shown in UTC. Turn on **Show in timezone** to see them in your own time zone instead.

[↑ Back to all steps](#set-up-match-up)

### 5. Game copy

The text fans see during the game, split into tabs: **Results**, **How To Play**, **Hint**, **Lives**, **Error** and **Offline**.

On **Results**, set a title for each outcome (up to 40 characters): no mistakes, one, two or three mistakes, and failed. For example "Perfect!" for no mistakes.

<Image align="center" width="600px" src="https://files.readme.io/eedadc44700a8fa181f799995601041667ea7ffdcbd7e47b0709765fb26ac2a1-mu-05-copy.jpg" />

[↑ Back to all steps](#set-up-match-up)

### 6. Rewards

* **Select reward items** - pick up to 2 reward items to give points in.
* **Leaderboard types** - tick **Overall**, **Monthly** or **Weekly**. These leaderboards are created for you when points are given out.
* **Link existing leaderboards** - for each reward item, add any leaderboards you already have, so points count there too.
* **Show Points** - show fans their points, with your own label, for example "Points".
* **Number of points awarded for each group completion** - points for each group a fan finds.
* **Points awarded for completing the game** - bonus points for finishing the puzzle.

<Image align="center" width="600px" src="https://files.readme.io/f9639b6eecc4666800e9598006320afa18778bdce3b369bc3895a4324f3e9831-mu-06-rewards.jpg" />

[↑ Back to all steps](#set-up-match-up)

### 7. Meta

* **Enable Share** - adds a Share button to the result screen. Its colours are set in [Theming & Branding](#8-theming--branding), on the Result tab.
* **Next Best Action** - an optional button on the result screen that opens a page of your choice. Set the **Button Label** (up to 25 characters) and **Button URL**.

[↑ Back to all steps](#set-up-match-up)

### 8. Theming & Branding

* **Theme** - use an existing theme, create a new one, or upload a theme file. Use **Download theme** to save your theme and reuse it.
* **Brand Logo** - at least 60 x 60 pixels, PNG or JPG, up to 1 MB.
* **Game Logo Type** - show a **Game Title** as text (up to 25 characters) or upload a game logo.
* **Primary Font Family** and **Secondary Font Family**.

The other tabs style each screen: Welcome Screen, How to Play, The Game, Hint, Lives, Result, Stats, Setting Screen, Leaderboard, and Error & Offline Screen.

> 🚧 Themes are shared
>
> A theme can be used by more than one game in your application. Any change to an existing theme, including its logos, shows in every game that uses it. To brand one game on its own, choose **New Theme** first.

> 📘 This is the stock design
>
> In the CMS you can change colours, logos, images, fonts and text, but the layout stays the same. If you want a different layout, talk to your LiveLike team about building your own front end.

[↑ Back to all steps](#set-up-match-up)

### 9. Localization

Turn on **Enable translations** to offer the game in more than one language.

* **Configuration** - add languages by code (for example `en` for English), pick the default, choose whether fans can switch language with **Allow Language Switch**, and set fonts for each language.
* **Game Content** - translate the text on each screen.

[↑ Back to all steps](#set-up-match-up)

### 10. Publish

Click **Publish Game** to put the game live, then **Finish**. If you click **Finish** without publishing, the game stays a **DRAFT**.

## Add the game to your site or app

1. Use **Preview** in the **⋯** menu to play the game as a fan would.
2. Choose **Embed Code** in the same menu and copy the code.
3. Send it to your web team with the [Technical Integration Guide](https://docs.livelike.com/docs/arcade). They add it to your page and pass in the signed-in fan's details, so each fan's progress and points are saved to their profile.

For apps, the game can run in a web view. See [Native Share & Download Interface Integration](https://docs.livelike.com/docs/native-share-and-download-interface-integration-ios-android-react-native).

## Common questions

| Question | Answer |
| :--- | :--- |
| **How many groups does a puzzle need?** | It depends on **Grid Layout**: 3 groups for 4x3, 4 for 4x4 and 5 for 4x5. Each group has 4 words. |
| **What happens on a day with no puzzle?** | Turn on **Play Until Next Puzzle** in [Puzzle settings](#3-puzzle-settings) so fans keep playing the last one. Adding puzzles ahead of time avoids gaps. |
| **Can I make a week of puzzles quickly?** | Use **Generate with AI** in the [Puzzle builder](#4-puzzle-builder) and pick 5 or 10 days. Review every word before you publish. |
| **When does the puzzle change?** | At the **Reset Time (UTC)** you set in [Game settings](#2-game-settings). |
| **Can fans catch up on missed days?** | Turn on **Play Past Puzzles** in [Puzzle settings](#3-puzzle-settings). |
| **Points aren't counting** | Pick a reward item and set the points in [Rewards](#6-rewards). |
| **The game is still a draft** | Click **Publish Game** on the [Publish](#10-publish) step. **Finish** on its own doesn't publish. |
| **I changed the theme and another game changed too** | Themes are shared. Choose **New Theme** in [Theming & Branding](#8-theming--branding) to brand one game on its own. |

Need something that isn't covered here? Contact your LiveLike team.
