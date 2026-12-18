---
title: Guess The Image CMS Guide
deprecated: false
hidden: false
metadata:
  robots: index
---
Guess The Image is a daily picture puzzle. Every fan sees the same image and has a set number of tries to name it. A new image goes live every day. You can make it harder by pixelating the image, or use **Guess the Visual** to show a clue image first and reveal the answer image at the end.

**Jump to:** [Quick start](#quick-start) · [All steps](#set-up-your-game) · [Images and answers](#4-word-database) · [Rewards](#7-rewards) · [Add to your site](#add-the-game-to-your-site-or-app) · [Common questions](#common-questions)

## Find the game

1. Log in to the [Arcade CMS](https://arcade-cms.livelikecdn.com/) and select your organisation and application.
2. Select **Guess The Image** from the list of games.

You'll see every Guess The Image game in your application, with its status (**Draft** or **Active**), who created it and when it was last updated. Click **Create New**, type a name and click **Create** to start a new game. It stays a **Draft** until you publish it.

Click the **⋯** menu next to a game to **Preview**, **Edit**, **Rename** or **Delete** it, or get its **Embed Code**.

## Quick start

The shortest path to a live game:

1. **[Game settings](#1-game-settings)** - set the start date and the time the image changes each day.
2. **[Word database](#4-word-database)** - add an answer and an image link for each day, and set the number of tries.
3. **[Rewards](#7-rewards)** - turn on points if you want a leaderboard.
4. **[Live game manager](#9-live-game-manager)** - click **Publish Game**.

Every other step comes with defaults, so you can click **Next Step** past it and come back later.

## Set up your game

Setup takes 9 steps. **Next Step** saves each one, and you can go back to any step later. Hover over the **?** next to any field for a quick explanation.

| Step (click to jump) | What you set | Required? |
| :--- | :--- | :--- |
| [1. Game settings](#1-game-settings) | Start date and daily reset time | Yes |
| [2. Rules setup](#2-rules-setup) | How to play and rules screens | Optional |
| [3. Game copies](#3-game-copies) | The text fans see | Optional (defaults provided) |
| [4. Word database](#4-word-database) | The image and answer for each day, and the number of tries | Yes |
| [5. Theme setup](#5-theme-setup) | Logos, fonts and colours | Optional (default theme) |
| [6. Social features](#6-social-features) | Sharing and countdown | Optional |
| [7. Rewards](#7-rewards) | Points and leaderboards | Yes, if you want points |
| [8. Localization](#8-localization) | Other languages | Optional |
| [9. Live game manager](#9-live-game-manager) | Publish | Yes |

### 1. Game settings

* **Game Start Date** - the first day your game goes live.
* **Word Reset Time (UTC)** - when the new image goes live each day. The summary below it shows the same time in your local timezone, so you can check it suits your fans.

<Image align="center" width="600px" src="https://files.readme.io/abcf3603b935ef719680d37aceba008802525aa7d4cef4c3ba20a5a9a0f9587a-gti-01-settings.jpg" />

[↑ Back to all steps](#set-up-your-game)

### 2. Rules setup

* **How to play screen** - turn on to show fans how to play.
* **Rules** - turn on to add your own rules screen.
* **Rules title** and **Rules information** - format the text with bold, italics, lists and links.
* **Terms & Conditions** and **URL** - add a short line about your terms and link to them, if needed.

<Image align="center" width="600px" src="https://files.readme.io/d91f0d9c8a6110dc3aef058ad7eff8b8d3f6e671018cb31b9c025e7c4bc1263f-gti-02-rules.jpg" />

[↑ Back to all steps](#set-up-your-game)

### 3. Game copies

Write the text fans see. Each field comes with a default you can keep or change. To start a new line, add `<br>`.

* **Welcome screen** - a welcome message and the start button label.
* **End screen** - the message shown when the game is over, for example a reminder to come back tomorrow.
* **Result screen** - one title for when the fan gets it right and one for when they don't.

<Image align="center" width="600px" src="https://files.readme.io/7129b53e4905a2454d922b581e7090710497f2e2e4a0a854df1706d04b39b3e8-gti-03-copies.jpg" />

[↑ Back to all steps](#set-up-your-game)

### 4. Word database

This is where you add the image and the answer for each day. A new game comes with sample entries for the next 15 days, so replace them with your own.

**Add your images**

1. Each row is one day. Click the pencil icon in the **Letter** column to type the answer, for example the player or place in the image.
2. Click the pencil icon in the **ImageURL** column to add a public link to the image. Click the eye icon to check it.
3. Click **Add new row** to add the next day. Click the **×** at the start of a row to remove it.

For the best look, use images in one of these shapes: 4:3, 4:2, 4:1 or 16:9.

**Choose how the game plays**

* **Attempts** - how many tries fans get for each image. The default is 2.
* **Enable pixelation mode** - the image starts pixelated, which makes it harder to guess.
* **Guess the Visual** - adds a **ResultURL** column. Fans see the first image as the clue, for example "guess where the ball is", and the result image is shown once they've guessed or run out of tries.
* **Allow playing same word until next word is added?** - if no image is set for a day, fans keep playing the last one instead of seeing an empty game.
* **Show in local timezone** - see the dates in the list in your own timezone instead of UTC.

<Image align="center" width="600px" src="https://files.readme.io/22f449ccd602e9d60627b0425475197cd19f6ee8386374bf89ec15564b39b9d4-gti-04-database.jpg" />

> 📘 Good to know
>
> Load at least a few weeks of images before you launch, so the game never runs out. **Upload allowed words** and **Generate using AI** are marked "Coming Soon" in the CMS and aren't available yet.

[↑ Back to all steps](#set-up-your-game)

### 5. Theme setup

Make the game match your brand.

**Brand & Theme name**

* **Theme** - use an existing theme, create a new one, or upload a theme file. Use **Download theme** to save your theme and reuse it in another game.
* **Brand Logo** and **Sponsor Logo** - your logos for the game.
* **Game logo type** - show the game name as a **Text Label** with your own **Title**, or upload a **Game Logo** image.
* **Fonts** - a **Word grid font** for the letters fans type, and a **Game font** for all other text.
* **Allow animation** and **Enable global background** - turn these on if you want them.

> 🚧 Themes are shared
>
> A theme can be used by more than one game in your application. Any change to an existing theme, including its logos, shows in every game that uses it. To brand one game on its own, choose **New Theme** first.

<Image align="center" width="600px" src="https://files.readme.io/dc09a65c8a0950d926d4e81cbf1e2c6a1f6b90db27e5da4082ea252de56a1cd9-gti-05-theme.jpg" />

**Screen by screen**

Use the tabs to style each screen: Welcome screen, End screen, Game screen, How to play, Rules, Result & Stats, Leaderboard and Setting.

> 📘 This is the stock design
>
> In the CMS you can change colours, logos, images, fonts and text, but the layout stays the same. If you want a different layout, talk to your LiveLike team about building your own front end.

[↑ Back to all steps](#set-up-your-game)

### 6. Social features

* **Enable Sharing Stats** - let fans share their result. Set the **Share message** and the **Deeplink**, which is where the shared link takes people.
* **Enable Countdown** - after today's game, show a countdown to the next image.

<Image align="center" width="600px" src="https://files.readme.io/e1501bff20fcd6534a092e1c51f67b9a42dbf98b8b33f2453db29101a9ddc259-gti-06-social.jpg" />

[↑ Back to all steps](#set-up-your-game)

### 7. Rewards

Turn on **Configure points per action** to award points.

* **Play game** and **Win game** - points for playing and for getting the answer. The defaults are 5 and 50.
* **Win by attempt** - extra points depending on which try the fan got it on. There's one field for each try you set in **Attempts**. Fewer tries should earn more points.
* **Reward items** - pick at least one reward item. The first (primary) reward item is the one fans collect their points in.
* **Leaderboard types** - choose which leaderboards to create.
* **Show Points** - show points in the game, with your own **Points label** (for example "Points" or "Coins").

<Image align="center" width="600px" src="https://files.readme.io/a4f69b25d638ce0615e395b3475cbfd11a5b9354e52c8cbbc3259ea8375ae8e7-gti-07-rewards.jpg" />

> 🚧 Pick a reward item
>
> With points on, you need at least one reward item. Without one, you'll see "Select at least one reward item" when you click **Next Step**. Reward items are set up for your application in the LiveLike CMS. If you don't see the one you need, ask your LiveLike team.

[↑ Back to all steps](#set-up-your-game)

### 8. Localization

Offer the game in more than one language.

* **Language** - add languages by code (for example `en` for English), pick the default, and choose whether fans can switch language.
* **Font** - set a font for each language.
* **Keyboard** - pick the default keyboard layout and choose whether fans can switch it.

Use the **Game Content** tab to translate the text fans see.

<Image align="center" width="600px" src="https://files.readme.io/0c0b63817da5e59b00d3ec47b4cd09c9c34e07dff454306acb3d1c456df5396a-gti-08-localization.jpg" />

[↑ Back to all steps](#set-up-your-game)

### 9. Live game manager

Check **Today's word** and the **Upcoming word**, with their images, then click **Publish Game** to make your game live.

<Image align="center" width="400px" src="https://files.readme.io/930f406b6cbc95ca39d6f9c18c0f6bac1bd9ca2bc0c1506b78e9917147af0598-gti-09-manager.jpg" />

## Add the game to your site or app

1. Use **Preview** in the **⋯** menu to play the game as a fan would.
2. Choose **Embed Code** in the same menu and copy the code.
3. Send it to your web team with the [Technical Integration Guide](https://docs.livelike.com/docs/arcade). They add it to your page and pass in the signed-in fan's details, so each fan's progress and points are saved to their profile.

For apps, the game can run in a web view. See [Native Share & Download Interface Integration](https://docs.livelike.com/docs/native-share-and-download-interface-integration-ios-android-react-native).

## Common questions

| Question | Answer |
| :--- | :--- |
| **The game is empty today** | There's no image for today's date. Add one in the [Word database](#4-word-database), and turn on **Allow playing same word until next word is added** so this doesn't happen again. |
| **The new image goes live at the wrong time** | The reset time is in UTC. Check the summary under **Word Reset Time** to see it in your local time. |
| **The image looks stretched or cut off** | Use one of the recommended shapes: 4:3, 4:2, 4:1 or 16:9. |
| **The image doesn't show** | Check the link opens the image in a browser and is public. Click the eye icon in the word list to preview it. |
| **"Select at least one reward item"** | Points are on, so pick a reward item in [Rewards](#7-rewards), or turn points off. |
| **Points aren't showing** | Make sure **Configure points per action** is on, a reward item is selected and **Show Points** is turned on. |
| **I changed the theme and another game changed too** | Themes are shared. Choose **New Theme** in [Theme setup](#5-theme-setup) to brand one game on its own. |
| **Can I make it harder?** | Turn on **Enable pixelation mode**, or lower the number of **Attempts**. |

Need something that isn't covered here? Contact your LiveLike team.
