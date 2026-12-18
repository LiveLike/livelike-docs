---
title: Guess What CMS Guide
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
Guess What? is a naming game. Fans race the clock to name every answer on a list, like the clubs in a league or the players in a famous team. You can run it in two ways: fans type the answers in (**Fill In The Blank**), or fans tap the right tiles from a grid that also holds decoys (**Selection Mode**).

**Jump to:** [Quick start](#quick-start) · [All steps](#set-up-your-guess-what) · [Answers](#4-quiz-setup) · [Points and leaderboards](#7-rewards) · [Add to your site](#add-the-game-to-your-site-or-app) · [Common questions](#common-questions)

## Find the game

1. Log in to the [Arcade CMS](https://arcade-cms.livelikecdn.com/) and select your organisation and application.
2. Select **Guess What?** from the list of games.

You'll see every Guess What game in your application, with who created and last updated it and its status (**DRAFT** or **ACTIVE**). Click **Create New**, type a name and click **Create** to start a new game. It isn't live until you publish it in step 9.

Click the **⋯** menu next to a game to **Preview**, **Edit**, **Rename**, **Delete** or **Clone** it, or get its **Embed Code**. **Clone** is the quickest way to start a new game with the same settings and look.

## Quick start

The shortest path to a live game:

1. **[Quiz Setup](#4-quiz-setup)** - pick a format, give the game a title and add your answers.
2. **[Quiz Setup](#4-quiz-setup)** - check the **Time Limit** and **Points per Correct Answer**.
3. **[Rewards](#7-rewards)** - pick a reward item and leaderboard if you want points to count.
4. **[Schedule](#9-schedule)** - choose **Publish Now** or a date, and click **Finish**.

Every other step comes with defaults, so you can click **Next Step** past it and come back later.

## Set up your Guess What

Setup takes 9 steps. **Next Step** saves each one, and you can click any step in the left menu to go back to it. Hover over the **?** next to any field for a quick explanation.

In the examples below we build a game called "Name the four Harbour League founding clubs".

| Step (click to jump) | What you set | Required? |
| :--- | :--- | :--- |
| [1. Welcome screen](#1-welcome-screen) | Start button and welcome text | Optional (can be skipped) |
| [2. Rules setup](#2-rules-setup) | How to play and terms | Optional |
| [3. Result screen](#3-result-screen) | Result messages and replay | Optional (defaults provided) |
| [4. Quiz setup](#4-quiz-setup) | Format, title, timer, points and answers | Yes |
| [5. Theme setup](#5-theme-setup) | Logos, fonts and colours | Optional (default theme) |
| [6. Social features](#6-social-features) | Sharing, a follow-on button and fan-made games | Optional |
| [7. Rewards](#7-rewards) | Reward items and leaderboards | Yes, if you want points to count |
| [8. Localization](#8-localization) | Other languages | Optional |
| [9. Schedule](#9-schedule) | When the game goes live and ends | Yes |

### 1. Welcome screen

The first screen fans see. Turn on **Skip this step** if you want fans to go straight into the game.

* **Button Label** - the text on the start button, up to 20 characters. For example "Start".
* **Welcome text** - turn this on to add a **Welcome text title** (up to 100 characters) and **Text information** (bold, italics, lists and links).

The phone on the right shows a live preview as you type.

<Image align="center" width="600px" src="https://files.readme.io/f656b4b90f37fbdb40d289314ac22e7ca30c8c97f10a56d0ee8ca204dc624b7d-gw-01-welcome.jpg" />

[↑ Back to all steps](#set-up-your-guess-what)

### 2. Rules setup

Turn on **Rules** to give fans a how to play page.

* **Rules title** - for example "How to play".
* **Rules information** - the rules themselves (bold, italics, lists and links).
* **Terms & Conditions** and **URL** - a short terms note and a link to your full terms page.

<Image align="center" width="600px" src="https://files.readme.io/a1d5295443a31c0abdddc8916c12a598ff4297020d36bd58e7dfd78e5c1de064-gw-02-rules.jpg" />

[↑ Back to all steps](#set-up-your-guess-what)

### 3. Result screen

What fans see when the game ends.

* **Allow Play Again** - fans can replay the same game.
* **Allow Play More** - fans can move on to your other Guess What games.
* **Result Title** - show one **Single** message to everyone, or pick **Score Based** to show a different message by score. Each range has a **Min Score %**, a **Max Score %** and a **Result Title** of up to 100 characters. Click **+ Add Range** to add more.

The default ranges are 0 to 50%, 51 to 90% and 91 to 100%. Make sure your ranges cover 0 to 100 with no gaps, so every fan gets a message.

<Image align="center" width="600px" src="https://files.readme.io/f8b8dfd2dbe30c8f194f6eccaa6b22acb52d2eb7755a81e9ce65545fb1582bf0-gw-03-result.jpg" />

[↑ Back to all steps](#set-up-your-guess-what)

### 4. Quiz setup

This is where you build the game itself.

**Game Format** - pick how fans answer:

| Format | How fans play | Best for |
| :--- | :--- | :--- |
| **Fill In The Blank** | Type each answer in. Accepted spellings count. | Lists fans know well, like a famous line-up |
| **Selection Mode** | Tap the right tiles in a grid that also holds decoys | Quick, mobile-friendly play and harder lists |

**Arrange In Sequence** and **Grid Format** are marked **Coming Soon** and can't be picked yet.

**Input Method** - how you add the answers:

* **Manual Input** - type them into the table at the bottom of the step.
* **CSV Upload** - click **Browse file** to upload a list. Use **Template** next to the upload for the expected layout. In Selection Mode each row is `label,type`, where type is `correct`, `decoy` or left blank, and the header row is optional.
* **AI Generate (Beta)** - describe the game in up to 100 characters and click **Generate**. Check every answer before you publish.

**Game details:**

* **Game Title** and **Quiz Subtitle** - up to 100 characters each. For example "Name the four Harbour League founding clubs".
* **Tags** - up to 2 tags of up to 10 characters each. Press comma or Enter after each one.
* **Time Limit (seconds)** - from 10 to 10000. The default is 300.
* **Points per Correct Answer** - at least 1. The default is 10.
* **Allow Give Up** - fans can give up before the time runs out.
* **Enable Get Hint** (Fill In The Blank) - fans can reveal hints. **Get Hint Reveal Count** sets how many.

<Image align="center" width="600px" src="https://files.readme.io/24c56ac2abcdeeadbbca82b0b6de0dc4e51cac131b8f10d75e5ff92c2ebe5fc5-gw-04-quiz.jpg" />

#### Fill In The Blank answers

Each row is one answer fans need to find.

* **Answers** - the answer as you want it shown, for example "Northside FC".
* **Valid Answers** - other spellings you'll accept, separated by commas, for example "Northside, Northside Football Club".
* **+ Add Column** - adds an extra column of clues, like "Home ground". Type the column name in the header box, then fill in a clue for each row.
* **+ Add Row** - adds another answer. Use the bin icon to remove a row or column.

<Image align="center" width="600px" src="https://files.readme.io/138d416a374be57b21e2f53f815a19fac4143e9365931aecb2c80e4266fdaaf5-gw-04d-answers.jpg" />

#### Selection Mode answers

* **Selection Mode Setup** - **Grid Wise** gives a fixed grid of **4x2** (8 tiles), **4x3** (12), **4x4** (16) or **4x5** (20). **Asymmetric** lets you add tiles one at a time with **+ Add Label**, up to 20.
* **Answer Pool** - type a label for each tile and mark it **CORRECT** or **DECOY**. You need at least one of each. The counters at the top show how many of each you have.
* **Preview** - shows the grid as fans will see it, with the correct tiles highlighted.

<Image align="center" width="600px" src="https://files.readme.io/f083139674704d1cb000b63957b3bcce5136944bf5ec7bca5304c6f7a0b2318d-gw-04a-selection-setup.jpg" />

<Image align="center" width="600px" src="https://files.readme.io/c3cd5b4b95bfb7b7e52db2462e16823822653dfd23161a870aa9c545cde7b768-gw-04b-selection-pool.jpg" />

<Image align="center" width="600px" src="https://files.readme.io/a4d449584ff524c85037b50942d2722ea1cd526d9cf35585d723ff209c49aaae-gw-04c-preview.jpg" />

[↑ Back to all steps](#set-up-your-guess-what)

### 5. Theme setup

Make the game match your brand.

* **Theme** - use an existing theme, create a new one, or upload a theme file. Use **Download theme** to save your theme and reuse it.
* **Brand Logo** and **Sponsor Logo** - upload your logos. The sponsor logo is a good spot for a partner brand.
* **Game logo type** - show a **Title** and **Subtext** as text, or upload a **Game Logo** image.
* **Font Family** and **Background color (For Desktop)**.

The other tabs style each screen: Welcome screen, Game screen, How to play, Give Up, Result Screen, Game List Screen, UGC Screen, Leaderboard, Setting Screen and No Game Screen.

> 🚧 Themes are shared
>
> A theme can be used by more than one game in your application. Any change to an existing theme, including its logos, shows in every game that uses it. To brand one game on its own, choose **New Theme** first.

<Image align="center" width="600px" src="https://files.readme.io/7956b4da0c47cec4c5394c0c34d6c26bbe9351d1239e716c8aa876de6e8d3dc8-gw-05-theme.jpg" />

> 📘 This is the stock design
>
> In the CMS you can change colours, logos, images, fonts and text, but the layout stays the same. If you want a different layout, talk to your LiveLike team about building your own front end.

[↑ Back to all steps](#set-up-your-guess-what)

### 6. Social features

All optional.

* **Enable Sharing Stats** - fans can share their result. Set the **Share message** and a **Deeplink** that brings friends back to the game.
* **Enable Next Best Action** - adds a button on the result screen that takes fans to a page of your choice. Set the **Button Label** (up to 25 characters) and **Button URL**. For example "Explore more games".
* **Allow UGC** - fans can make their own Guess What game and share it with friends. Each fan can make up to 3, and each link expires after 24 hours.

<Image align="center" width="600px" src="https://files.readme.io/867081055d5c0204b744d556deaf2ae5fe52260de648218e3cf027a4738cd939-gw-06-social.jpg" />

[↑ Back to all steps](#set-up-your-guess-what)

### 7. Rewards

Turn on **Enable Rewards & Leaderboards** so fans' points are saved and ranked. The points for each correct answer come from [Quiz setup](#4-quiz-setup). This step sets who gets ranked and rewarded.

* **Reward Items** - pick one or more. The first one you pick is the **Primary**.
* **Existing Leaderboards** - for each reward item, pick the leaderboards it counts towards. The list only shows leaderboards for that reward item.
* **Show Points** - show fans the points they earn, with your own **Points label**, for example "Points".

<Image align="center" width="600px" src="https://files.readme.io/a31ab195d02f7f410a49358cb488d1cf443348a0c4e645d0a2b901cd761ed313-gw-07-rewards.jpg" />

New to reward items and leaderboards? Your LiveLike team can help you set them up.

[↑ Back to all steps](#set-up-your-guess-what)

### 8. Localization

Offer the game in more than one language.

* **Configuration** - add languages by code (for example `en` for English), pick the default, choose whether fans can switch language with **Allow Language Switch**, and set a font for each language.
* **Game Content** - translate the text on each screen.

<Image align="center" width="600px" src="https://files.readme.io/f35ef7e47752248fdebd6323f23d0cebd6a39280a6421b6b60d20f7d58d1cd66-gw-08-localization.jpg" />

[↑ Back to all steps](#set-up-your-guess-what)

### 9. Schedule

* **Publish Now** - the game goes live as soon as you click **Finish**.
* **Schedule** - pick the date and time the game goes live, then click **Finish**.
* **Quiz End Time** - turn this on and set **Quiz Ends At** to close the game. After that, fans who haven't played see a "Quiz is ended" message.

Times are in the time zone shown under each field.

<Image align="center" width="600px" src="https://files.readme.io/69c3651a982da3699879525b23165dc85804dd803d9dacd0e0fefe795c944449-gw-09-schedule.jpg" />

## Add the game to your site or app

1. Use **Preview** in the **⋯** menu to play the game as a fan would.
2. Choose **Embed Code** in the same menu and copy the code.
3. Send it to your web team with the [Technical Integration Guide](https://docs.livelike.com/docs/arcade). They add it to your page and pass in the signed-in fan's details, so each fan's points are saved to their profile.

For apps, the game can run in a web view. See [Native Share & Download Interface Integration](https://docs.livelike.com/docs/native-share-and-download-interface-integration-ios-android-react-native).

## Common questions

| Question | Answer |
| :--- | :--- |
| **Which format should I pick?** | **Fill In The Blank** is best when fans know the list well. **Selection Mode** is quicker on a phone and decoys make it harder. |
| **Will a fan's spelling count?** | In Fill In The Blank, add the spellings you'll accept in **Valid Answers**, separated by commas. |
| **"At least two tiles are required"** | In Selection Mode, mark at least one tile **CORRECT** and one **DECOY**. |
| **Can I see the grid before it goes live?** | Click **Preview** under the Answer Pool, or use **Preview** in the **⋯** menu for the whole game. |
| **Can I check AI answers before fans see them?** | Yes. Generated answers go into your answer table, so read through them before you publish. |
| **How do I run a new game every week?** | Use **Clone** in the **⋯** menu, then change the title and answers. |
| **Can fans play again?** | Turn on **Allow Play Again** in [Result screen](#3-result-screen). **Allow Play More** sends them to your other Guess What games. |
| **Points aren't counting** | Set **Points per Correct Answer** in [Quiz setup](#4-quiz-setup), then turn on **Enable Rewards & Leaderboards** and pick a reward item and leaderboard in [Rewards](#7-rewards). |
| **I changed the theme and another game changed too** | Themes are shared. Choose **New Theme** in [Theme setup](#5-theme-setup) to brand one game on its own. |
| **The game didn't go live** | Check you clicked **Finish** on the [Schedule](#9-schedule) step, and that the scheduled time has passed. |
| **Fans see "Quiz is ended"** | The **Quiz Ends At** time in [Schedule](#9-schedule) has passed. Change it, or turn **Quiz End Time** off. |

Need something that isn't covered here? Contact your LiveLike team.
