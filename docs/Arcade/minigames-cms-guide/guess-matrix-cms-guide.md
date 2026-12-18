---
title: Guess Matrix CMS Guide (Early Access)
hidden: false
---
Guess Matrix gives fans a new grid puzzle every day. Each row and each column has a header, such as a team or a role, and fans fill each square with an answer that fits both its row and its column. You build the daily boards from a CSV file and check them in the CMS before they go live.

> 📘 Early Access
>
> Guess Matrix is in Early Access. Screens and options may change. Talk to your LiveLike team before you plan a launch around it.

**Jump to:** [Quick start](#quick-start) · [All steps](#set-up-guess-matrix) · [Upload boards](#4-media-library) · [Check boards](#5-board-setup) · [Go live](#11-live-game-manager) · [Add to your site](#add-the-game-to-your-site-or-app) · [Common questions](#common-questions)

## Find the game

1. Log in to the [Arcade CMS](https://arcade-cms.livelikecdn.com/) and select your organisation and application.
2. Select **Guess Matrix** from the list of games.

You'll see every Guess Matrix game in your application, with who created and last updated it and its status (for example **INACTIVE** or **ACTIVE**). Click **Create New**, type a name and click **Create** to start a new one.

Click the **⋯** menu next to a game to **Preview**, **Edit**, **Rename**, **Clone** or **Delete** it, or get its **Embed Code**.

## Quick start

1. **[Game settings](#2-game-settings)** - pick the start date and the daily reset time.
2. **[Board settings](#3-board-settings)** - choose the grid size and time limit.
3. **[Media library](#4-media-library)** - download the template, fill in your boards and upload the CSV.
4. **[Board setup](#5-board-setup)** - check that every square has at least one answer.
5. **[Live game manager](#11-live-game-manager)** - click **Publish Game**, then **Finish**.

## Set up Guess Matrix

Setup takes 11 steps. **Next Step** saves each one, and you can click any step in the left menu to go back to it.

| Step (click to jump) | What you set | Required? |
| :--- | :--- | :--- |
| [1. Welcome screen](#1-welcome-screen) | Nickname, how to play and terms | Optional (defaults provided) |
| [2. Game settings](#2-game-settings) | Start date and daily reset time | Yes |
| [3. Board settings](#3-board-settings) | Grid size, time limit and replay | Yes (defaults provided) |
| [4. Media library](#4-media-library) | Headers, answers and images for each day | Yes |
| [5. Board setup](#5-board-setup) | Which header goes on each row and column | Yes |
| [6. Rewards & configuration](#6-rewards--configuration) | Points and reward items | Optional |
| [7. Social features](#7-social-features) | Share button and a call to action | Optional |
| [8. Game copies](#8-game-copies) | Text on each screen | Optional (defaults provided) |
| [9. Theme setup](#9-theme-setup) | Logos, fonts and colours | Optional (default theme) |
| [10. Localization](#10-localization) | Other languages | Optional |
| [11. Live game manager](#11-live-game-manager) | Put the game live | Yes |

### 1. Welcome screen

* **Nickname Selection** - a title (up to 50 characters) and sub text (up to 150) for the screen where fans pick a nickname.
* **How to Play** - a title (up to 50 characters) for the rules screen.
* **Play Now Button Label** - up to 30 characters. The default is "Start".
* **Show Terms & Conditions** - adds a link to your terms. Paste the link and set the **Link Text** (up to 50 characters).

[↑ Back to all steps](#set-up-guess-matrix)

### 2. Game settings

* **Start Date** - the first day of the game. Boards can only be added from this date onwards.
* **Reset Time (UTC)** - the time each day's board changes over, in UTC.

[↑ Back to all steps](#set-up-guess-matrix)

### 3. Board settings

* **Grid Layout** - **3x3** (9 squares), **4x4** (16) or **5x5** (25).
* **Time Limit (seconds)** - how long fans have to fill the grid. The default is 60. Enter 0 for no limit.
* **Play Until Next Puzzle** - fans keep playing the last board on days without a new one.
* **Play Past Puzzles** - fans can go back to earlier days.
* **Allow Play Again** - fans can replay a board.

**Enable Tutorial** is marked Coming Soon and can't be turned on yet.

[↑ Back to all steps](#set-up-guess-matrix)

### 4. Media library

This is where your boards come from. Each date in your CSV becomes one board.

1. Click **Download Template**. It has the columns `year,month,day,type,name,image_url,tags`.
2. Add rows for each day. Each row has one of three types:

| Type | What it is | Tags |
| :--- | :--- | :--- |
| **corner-image** | The picture in the top-left corner of the board, for example your league logo | Not needed |
| **header** | A row or column title, for example "Northside FC" or "Goalkeeper" | One short code for the header, for example `[nfc]` |
| **item** | A possible answer, for example a player | The codes of every header it fits, for example `[nfc,gk]` |

3. Click **Click to upload CSV** and pick your file. A preview shows each date with its count of headers, items and corners.
4. Check the preview and click **Apply**. You can remove a row with the bin icon before you apply.

<Image align="center" width="600px" src="https://files.readme.io/281e0f54fafd0a263ef34faed8bbc16a111b3a01a23e7d1b63aa4b09c52e6085-gm-04-csv-preview.jpg" />

> 🚧 Uploading a CSV replaces what's there
>
> The preview is labelled **REPLACE MODE**, so treat each file as the full set of boards. Click **Export CSV** first if you want a copy of what's in the library now.

After the upload, **Boards in this library** lists each date. Click a board to see its **Headers**, **Items** and **Corner**, and click any one of them to edit it. Click the date to move a board to a different day. Use **Add Header** to add one more header, and **Add Board** to add a day by hand.

The board needs one header for each row and each column, so a 3x3 grid uses 6 headers.

<Image align="center" width="600px" src="https://files.readme.io/1b61433af55d1cc23c49c8d59170f265e4cb2165780ab7feabebf807e52d6436-gm-04-media.jpg" />

[↑ Back to all steps](#set-up-guess-matrix)

### 5. Board setup

1. Pick a day in **Board Date**. Use **Prev puzzle**, **Today** and **Next puzzle**, or open the month. Dots show which days are **Saved**, **Unsaved** and **Today**.
2. In **Board**, pick a header for each row and each column from the drop-downs.
3. Each square shows how many items fit both its row and its column. Click a square to see them.

Check that every square shows at least 1 match, so each square has an answer. If one shows none, add an item with both header codes in the [media library](#4-media-library).

<Image align="center" width="600px" src="https://files.readme.io/66c9b0158af772724c9a37cda771b4a61e57d69e8ebaff881dcbbaa3d106d74b-gm-05-board.jpg" />

[↑ Back to all steps](#set-up-guess-matrix)

### 6. Rewards & configuration

* **Points per Correct Answer** - the default is 10.
* **Select Reward Items** - the reward items fans earn points in.

[↑ Back to all steps](#set-up-guess-matrix)

### 7. Social features

* **Enable Share** - adds a **Share** button to the result screen. Its colours are set in [Theme setup](#9-theme-setup).
* **Next Best Action** - an optional button on the result screen, for example "Join the community". Set a **Button Label** (up to 25 characters) and the **Button URL** it opens.

[↑ Back to all steps](#set-up-guess-matrix)

### 8. Game copies

The English text on each screen, in tabs: Welcome, Nickname, Settings, Game, Game Over, Result, Campaign Status Screen, Leaderboard and No Internet. The preview updates as you type. Text in other languages is edited in [Localization](#10-localization).

[↑ Back to all steps](#set-up-guess-matrix)

### 9. Theme setup

* **Theme** - choose **Existing** or **New**. Use **Upload JSON** and **Download theme** to reuse a theme.
* **Brand Logo** - 60 x 60 recommended.
* **Game Logo** - a **Text** title or an **Image** (180 x 180 recommended).
* **Sponsor Logo** - shown next to the "Powered by" label.
* **Primary Font Family** - titles, buttons and body text.
* **Secondary Font Family** - scores, dates, the leaderboard and labels.

Logos can be PNG, JPG or SVG, up to 1 MB. The other tabs style each screen, from the header and welcome screen to the result screen and leaderboard.

<Image align="center" width="600px" src="https://files.readme.io/040d9cbc64ea992ff5bc59b68cae4b2d8929f23a16dd06d03adf4e174ad684cd-gm-09-theme.jpg" />

> 🚧 Themes are shared
>
> A theme can be used by more than one game in your application. Any change to an existing theme, including its logos, shows in every game that uses it. To brand one game on its own, choose **New** first.

> 📘 This is the stock design
>
> In the CMS you can change colours, logos, images, fonts and text, but the layout stays the same. If you want a different layout, talk to your LiveLike team about building your own front end.

[↑ Back to all steps](#set-up-guess-matrix)

### 10. Localization

Turn on **Enable Localisation** to offer the game in more than one language.

* Click **Add language** to add one. Default text is ready for English, French, German, Spanish, Portuguese and Italian. Other languages start empty.
* **Show Language Switcher** - lets fans switch language. It only appears when more than one language is on.
* **Translations** - edit the text for each screen. Filter by **Missing only** or **Has issues**, or use **AI Translate** to fill in a first draft. Check AI translations before you go live.

[↑ Back to all steps](#set-up-guess-matrix)

### 11. Live game manager

Click **Publish Game** to put the game live, then **Finish**.

## Add the game to your site or app

1. Use **Preview** in the **⋯** menu to play the game as a fan would.
2. Choose **Embed Code** in the same menu and copy the code.
3. Send it to your web team with the [Technical Integration Guide](https://docs.livelike.com/docs/arcade). They add it to your page and pass in the signed-in fan's details, so each fan's scores are saved to their profile.

## Common questions

| Question | Answer |
| :--- | :--- |
| **How do I add a new day?** | Add rows with that date to your CSV and upload it in the [Media library](#4-media-library), or click **Add Board**. |
| **A square shows 0 matches** | Add an item whose tags include both that row's and that column's header codes. See [Board setup](#5-board-setup). |
| **Can one answer fit more than one square?** | Yes. Give the item every header code it fits, for example `[nfc,cap]`. |
| **Will uploading a new CSV keep my old boards?** | Treat each upload as the full set. Click **Export CSV** first, add your new days to that file, then upload it. |
| **What happens on a day with no board?** | Turn on **Play Until Next Puzzle** in [Board settings](#3-board-settings), or add boards ahead of time. |
| **Can fans play earlier boards?** | Turn on **Play Past Puzzles** in [Board settings](#3-board-settings). |
| **When does the new board appear?** | At the **Reset Time** in [Game settings](#2-game-settings), in UTC. |
| **Can I start with an existing game?** | Choose **Clone** in the **⋯** menu, then edit the copy. |
| **I changed the theme and another game changed too** | Themes are shared. Choose **New** in [Theme setup](#9-theme-setup) to brand one game on its own. |

Need something that isn't covered here? Contact your LiveLike team.
