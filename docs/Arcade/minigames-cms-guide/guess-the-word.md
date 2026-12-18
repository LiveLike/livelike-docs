---
title: Guess The Word CMS Guide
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
Guess The Word is a daily word puzzle. Every fan gets the same hidden word and up to six tries to guess it. After each guess, coloured tiles show which letters are in the word and which are in the right place. A new word goes live every day, and you can add hints to help fans who get stuck.

**Jump to:** [Quick start](#quick-start) · [All steps](#set-up-your-game) · [Word database](#4-word-database) · [Rewards](#7-rewards) · [Add to your site](#add-the-game-to-your-site-or-app) · [Common questions](#common-questions)

## Find the game

1. Log in to the [Arcade CMS](https://arcade-cms.livelikecdn.com/) and select your organisation and application.
2. Under **Knowledge**, select **Guess The Word**.

You'll see every Guess The Word game in your application, with its status (**Draft** or **Active**), who created it and when it was last updated.

| Option | What it does |
| :--- | :--- |
| **Create New** | Name your game and start setting it up. New games are saved as a **Draft** until you publish them. |
| **Game Instances** | See and manage all your games |
| **Activity Logs** | See recent changes made to your games |
| **What's New** | Read about the latest updates to the game |

Click the **⋯** menu next to a game to **Preview**, **Edit**, **Rename**, **Delete**, **Pin** it to the top of the list, get its **Embed Code**, or **Publish** / **Unpublish** it.

## Quick start

The shortest path to a live game:

1. **[Game settings](#1-game-settings)** - set the start date and the time the word changes each day.
2. **[Word database](#4-word-database)** - add your words, or use **Generate using AI** or **Bulk upload words**.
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
| [4. Word database](#4-word-database) | The word for each day, and hints | Yes |
| [5. Theme setup](#5-theme-setup) | Logos, fonts and colours | Optional (default theme) |
| [6. Social features](#6-social-features) | Sharing, next best action and countdown | Optional |
| [7. Rewards](#7-rewards) | Points and leaderboards | Yes, if you want points |
| [8. Localization](#8-localization) | Other languages | Optional |
| [9. Live game manager](#9-live-game-manager) | Publish and notifications | Yes |

### 1. Game settings

- **Game Start Date** - the first day your game goes live. Tip: line it up with your launch promotion.
- **Word Reset Time (UTC)** - when the new word goes live each day. The time is set in UTC, and the summary below it shows the same time in your local timezone, so you can check it suits your fans.

<Image align="center" width="600px" src="https://files.readme.io/993909d65471488028e763bff8708d806e08cdcb67d19f30eea03ad48d4eeb05-gtw-1-game-settings.jpg" />

[↑ Back to all steps](#set-up-your-game)

### 2. Rules setup

- **How to play screen** - turn on to show fans how to play.
- **Rules** - turn on to add your own rules screen.
- **Rules title** and **Rules information** - format the text with bold, italics, lists and links.
- **Terms & Conditions** and **URL** - add a short line about your terms and link to them, if needed.

<Image align="center" width="600px" src="https://files.readme.io/e81352d3910d41515dbdaaa114b1a5b413dfc8fa1777509aed81ec3eaeda1ac7-gtw-2-rules-setup.jpg" />

[↑ Back to all steps](#set-up-your-game)

### 3. Game copies

Write the text fans see throughout the game. Each field comes with a default you can keep or change. To start a new line, add `<br>`.

- **Welcome screen** - a welcome message and the start button label.
- **End screen** - the message shown when the game is over, for example a reminder to come back tomorrow.
- **Result screen** - choose one of two styles:
  - **Single** - one title for every result.
  - **Score based** - a different title depending on how many tries the fan needed, from 1 to 6, plus a title for when they don't find the word.

<Image align="center" width="600px" src="https://files.readme.io/23d138227a32c35f808bd7b557eb1cdf81d14d32154666c08e5cea5f0da3ffcb-gtw-3-game-copies.jpg" />

[↑ Back to all steps](#set-up-your-game)

### 4. Word database

This is where you add the word for each day, along with any hints.

**Add your words**

1. Click **Add New Column** and pick a word length, from 5 to 10 letters. You can add more than one length.
2. Click **Add new row**. Each row is one day, and new rows follow on from the last date.
3. Click the pencil icon in a row to type the word, then confirm it.

Prefer not to type each word? You have two faster options:

- **Bulk upload words** - download the template, fill in your dates and words, and upload it.
- **Generate using AI** - type a topic (for example, your sport or club), pick a word length and click **Generate**. A set of daily words is created for you to review and edit. Turn on **Overwrite current** only if you want to replace words you've already added.

<Image align="center" width="600px" src="https://files.readme.io/0e7faa06d89747d9bd029722d13d7226a4d9b52421c211dea42a537323f78186-gtw-4a-word-database.jpg" />

**Add hints**

Click the bulb icon next to a word to add up to 6 short hints. Press Enter or **Add** after each one, then **Save**. During the game, fans tap the bulb to reveal hints one at a time. The number on the bulb shows how many hints a word has.

<Image align="center" width="380px" src="https://files.readme.io/85ddf8465fc96599fb71dc29ca3f1c3bcdb45bb50d18bc98744fc23a17f8e620-gtw-4b-hints.jpg" />

**Choose which guesses are accepted**

By default, fans can only guess real words from the standard dictionary. If your words include names, places or other words that aren't in the dictionary, you have two options:

- **Upload allowed words** - upload a CSV of extra words that should count as valid guesses. Download the **Template** to see the format. This keeps the dictionary check for everything else.
- **Disable dictionary words** - accept any combination of letters as a guess, even one that isn't a real word (for example, AAAAA).

**Other settings**

- **Allow playing same word until next word is added** - if no word is set for a day, fans keep playing the last word instead of seeing an empty game.
- **Enable Prefill Letters** - the first letter of the word is shown at the start, and letters a fan has placed correctly are carried into the next row.
- **Show in local timezone** - see the dates in the word list in your own timezone instead of UTC.

> 📘 Good to know
>
> Load at least a few weeks of words before you launch, so the game never runs out. If you don't want fans to ever see an empty game, also turn on **Allow playing same word until next word is added**.

[↑ Back to all steps](#set-up-your-game)

### 5. Theme setup

Make the game match your brand. Each tab has a live preview, so you can see your changes as you go.

**Brand & Theme name**

- **Theme** - use an existing theme, create a new one, or upload a theme file. Use **Download theme** to save your theme and reuse it in another game.
- **Logos** - your brand logo (recommended aspect ratio 4:1) and a sponsor logo, each with an optional link.
- **Game logo** - show the game name as text or upload a logo image.
- **Fonts** - one font for the letters in the word grid, and one for all other text.
- **Background** - a solid colour or an image. For images, we recommend 1080 x 1920 pixels.

> 🚧 Themes are shared
>
> A theme can be used by more than one game in your application. Any change to an existing theme, including its logos, shows in every game that uses it. To brand one game on its own, choose **New Theme** first.

<Image align="center" width="600px" src="https://files.readme.io/0c274f4a3eacbfdf4dff5e8a31cb071ced4231064da2475fd3b4451b415eef66-gtw-5a-theme-brand.jpg" />

**Screen by screen**

Use the tabs to style each screen: Welcome, End, Game, How to play, Rules, Result & Stats, Hint screen, Leaderboard and Settings. For example:

- **Game screen** - reorder the logos in the header, and set the colours of the letter tiles for each state (default, correct, wrong position and not in the word) and of the keyboard.
- **Hint screen** - set the colours of the hints panel, the revealed and locked hints, and the **Reveal next hint** button.

<Image align="center" width="600px" src="https://files.readme.io/8c60c8873e4dd1e1d221a5a131e5d4aff092d6def119f4e85c854796a4ffd10b-gtw-5b-theme-game-screen.jpg" />

<Image align="center" width="600px" src="https://files.readme.io/781228083efc232904d05f062691cfb5e821b17580858b0c14d207aed57169e2-gtw-5c-theme-hint-screen.jpg" />

> 📘 This is the stock design
>
> In the CMS you can change colours, logos, images, fonts and text, but the layout stays the same. For a fully custom look, your developers can build their own front end on top of the game. The **BYOG** (Build Your Own Game) tab on the game list explains the APIs for this, such as fetching today's word and saving fan stats.

[↑ Back to all steps](#set-up-your-game)

### 6. Social features

- **Enable Sharing Stats** - let fans share their result.
- **Next Best Action** - add a button on the result screen that sends fans somewhere next, such as another game or a page in your app. Set the button label (up to 25 characters) and the link.
- **Enable Countdown** - after today's game, show a countdown to the next word.

<Image align="center" width="600px" src="https://files.readme.io/fff89d2854ce64d1b30d35f5d1ba3db3cbd52844498cdfb7d74f68c5e31e6e3b-gtw-6-social-features.jpg" />

[↑ Back to all steps](#set-up-your-game)

### 7. Rewards

Turn on **Configure points per action** to award points.

- **Play game** and **Win game** - points for playing and for finding the word.
- **Win by attempt** - extra points depending on how many tries the fan needed. Fewer tries earn more points.
- **Reward items** - pick at least one reward item. The first (primary) reward item is the one fans collect their points in.
- **Leaderboards** - choose which leaderboards to create: **Overall**, **Weekly** and **Monthly**.
- **Show Points** - show points in the game, with your own label (for example, "Points" or "Coins").

<Image align="center" width="600px" src="https://files.readme.io/3e3f2b53aa00c2cea21fbf4f6853f3c97b5e83d6c787e2715bc5aa4991d14f28-gtw-7-rewards.jpg" />

> 📘 Good to know
>
> Reward items are set up for your application in the LiveLike CMS. If you don't see the one you need, ask your LiveLike team.

[↑ Back to all steps](#set-up-your-game)

### 8. Localization

Offer the game in more than one language.

**Configuration**

- **Language** - add languages by code (for example, `en` for English), pick the default, and choose whether fans can switch language.
- **Font** - set a font for each language.
- **Keyboard** - pick the default keyboard layout and choose whether fans can switch it.

**Game Content**

Translate the text on each screen. Pick a language and a screen, then type the translations, use **Get AI Translations** to create a first draft, or use **Export** and upload a CSV to translate everything at once.

<Image align="center" width="600px" src="https://files.readme.io/ab3f735a0fb2d62010e8bc270cea60a18283703c70dfd06419f999a6eb5c78a0-gtw-8-localization.jpg" />

[↑ Back to all steps](#set-up-your-game)

### 9. Live game manager

- **Upcoming word** - check the next word that will go live.
- **Publish Game** - make your game live. Once live, you can **Unpublish** it at any time.
- **Update Notification Email** - add the email addresses that should receive notifications about this game.

<Image align="center" width="600px" src="https://files.readme.io/c2906b489d774f27a3d1e67ed3d6260ef613507e2dd880e6a351495483ee25a9-gtw-9-live-game-manager.jpg" />

[↑ Back to all steps](#set-up-your-game)

## Add the game to your site or app

1. Use **Preview** in the **⋯** menu to play the game as a fan would.
2. Choose **Embed Code** in the same menu and copy the code.
3. Send it to your web team with the [Technical Integration Guide](https://docs.livelike.com/docs/arcade). They add it to your page and pass in the signed-in fan's details, so each fan's progress and points are saved to their profile.

For apps, the game can run in a web view. See [Native Share & Download Interface Integration](https://docs.livelike.com/docs/native-share-and-download-interface-integration-ios-android-react-native).

- Track how fans play with [Guess The Word Events](https://docs.livelike.com/docs/guess-the-word-events).

## Common questions

| Question | Answer |
| :--- | :--- |
| **Fans see "Word does not exist" for a valid answer** | The word isn't in the standard dictionary. Add it to an allowed words CSV, or turn on **Disable dictionary words**. |
| **The game is empty today** | There's no word for today's date. Add one in the word database, and turn on **Allow playing same word until next word is added** so this doesn't happen again. |
| **The new word goes live at the wrong time** | The reset time is in UTC. Check the summary under **Word Reset Time** to see it in your local time. |
| **I changed the theme and another game changed too** | Themes are shared. Choose **New Theme** in [Theme setup](#5-theme-setup) to brand one game on its own. |
| **Can I use my own word list for non-dictionary words?** | Yes. Upload an allowed words CSV in [Word database](#4-word-database), or turn on **Disable dictionary words**. |
| **Can I build my own game design?** | Yes, with your own front end. See the **BYOG** tab on the game list in the CMS. |
| **Points aren't showing** | Make sure **Configure points per action** is on, a reward item is selected and **Show Points** is turned on. |

Need something that isn't covered here? Contact your LiveLike team.
