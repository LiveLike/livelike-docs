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
Guess The Word is a daily word puzzle. Every fan gets the same hidden word and a set number of tries to guess it. After each guess, coloured tiles show which letters are correct and in the right place. A new word goes live every day, which makes it a great daily habit for your fans.

## Find the game

1. Log in to the [Arcade CMS](https://arcade-cms.livelikecdn.com/) and select your organisation and application.
2. Under **Knowledge**, select **Guess The Word**.

You'll see every Guess The Word game in your application, with its status (**Draft** or **Active**), who created it and when it was last updated.

| Option | What it does |
| :--- | :--- |
| **Create New** | Start a new game from scratch |
| **Game Instances** | See and manage all your games |
| **Activity Logs** | See recent changes made to your games |
| **What's New** | Read about the latest updates to the game |

Click the **⋯** menu next to a game to **Preview**, **Edit**, **Rename**, **Delete**, **Pin** it to the top of the list, get its **Embed Code**, or **Publish** / **Unpublish** it.

## Set up your game

Setup takes 9 steps. Click **Next Step** to save each step and move on. You can come back and edit any step later.

### 1. Game settings

- **Game Start Date** - the first day your game goes live. Tip: line it up with your launch promotion.
- **Word Reset Time (UTC)** - when the new word goes live each day. The summary shows the time in your local timezone, so you can check it suits your fans.

### 2. Rules setup

Set up the **How to play** screen that explains the game to new players.

- **Rules title** and **Rules information** - format the text with bold, italics and links.
- **Terms & Conditions URL** - link to your terms, if needed.

### 3. Game copies

Write the text fans see throughout the game.

- **Welcome screen** - a welcome message and the start button label.
- **End screen** - the message shown when the game is over.
- **Result screen** - choose one of two styles:
  - **Single** - one title for every result.
  - **Score based** - a different title depending on how many tries the fan needed, from 1 to 6, plus a title for when they don't find the word.

<Image align="center" src="https://files.readme.io/f0d1224c5d53067e314e8e7b33aba769bb095d3b0abdaed4c9d8356038518139-ScreenRecording2024-12-18at10.59.15-ezgif.com-video-to-gif-converter.gif" />

### 4. Word database

Add the words for each day.

- **Word list** - one row per day, with a column for each word length. Use **Add New Column** to add another word length and **Add new row** to add another day. Turn on **Show in local timezone** to see dates in your own timezone.
- **Bulk upload words** - download the template, fill in your words and dates, and upload it.
- **Generate using AI** - create a set of words automatically, then review and edit them.
- **Upload allowed words** - if your words aren't in the standard dictionary, such as player or team names, upload a CSV of extra words that fans are allowed to guess.
- **Disable dictionary words** - only accept the words in your own list.
- **Allow playing same word until next word is added** - keeps the game playable if you haven't added the next day's word yet.
- **Enable Prefill Letters** - show some letters to fans at the start, to make the puzzle easier.

> 📘 Good to know
>
> Load at least a few weeks of words before you launch, so the game never runs out.

<Image align="center" src="https://files.readme.io/ea25ca9686b59ac764e6db480e680566118ab2cd093f5ea91a0035a676c85514-ezgif-2-9b6a19bee6.gif" />

### 5. Theme setup

Make the game match your brand.

- **Theme** - use an existing theme, create a new one, or upload a theme file. You can also download a theme to reuse it in another game.
- **Logos** - your brand logo (recommended aspect ratio 4:1) and a sponsor logo, each with an optional link.
- **Game logo** - show the game name as text or upload a logo image.
- **Fonts** - one font for the letters in the word grid, and one for all other text.
- **Background** - a solid colour or an image. For images, we recommend 1080 x 1920 pixels.
- **Screens** - fine-tune colours and copy for each screen: welcome, end, game, how to play, rules, result and stats, hints, leaderboard and settings.

The layout of the game stays the same. You can change colours, images, fonts and text, but not move or resize parts of the game.

<Image align="center" src="https://files.readme.io/7068cc08423bfee8b8806475ddc8be970380b516e77f854739ff54ee5b05cd3c-ezgif-5-70918d4920.gif" />

### 6. Social features

- **Enable Sharing Stats** - let fans share their result.
- **Next Best Action** - add a button on the result screen that sends fans somewhere next, such as another game or a page in your app. Set the button label (up to 25 characters) and the link.
- **Enable Countdown** - after today's game, show a countdown to the next word.

### 7. Rewards

- **Points** - award points for actions in the game. This is the recommended way to give points.
- **Rewards & Leaderboards** - turn on rewards and a leaderboard for the game.
- **Reward table (legacy)** - if you use an older reward table, link it to your leaderboard in the LiveLike CMS.

### 8. Localization

Offer the game in more than one language.

- **Language** - add languages by code (for example, `en` for English), pick the default, and choose whether fans can switch language.
- **Font** - set a font for each language.
- **Keyboard** - pick the default keyboard layout and choose whether fans can switch it.
- **Game Content** - translate the game's text for each language.

### 9. Live game manager

- **Publish Game** - make your game live. Once live, you can **Unpublish** it at any time.
- **Notification Email** - add an email address to receive updates about your game.

## After you publish

- Use **Preview** to play the game as a fan would.
- Use **Embed Code** to add the game to your site or app. See the [Technical Integration Guide](https://docs.livelike.com/docs/arcade).
- Track how fans play with [Guess The Word Events](https://docs.livelike.com/docs/guess-the-word-events).
