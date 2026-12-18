---
title: Kicks CMS Guide (Early Access)
hidden: false
---
Kicks is an instant-win penalty game. Fans take a shot and win whatever prize is waiting for them. You decide which prizes can be won, how likely each one is, how many of each you have, and how often fans get a new shot.

> 📘 Early Access
>
> Kicks is in Early Access. Screens and options may change. Talk to your LiveLike team before you plan a launch around it.

**Jump to:** [Quick start](#quick-start) · [All steps](#set-up-kicks) · [Prizes](#3-create-products) · [Odds](#4-rewards-probability) · [Who won what](#see-who-won-what) · [Add to your site](#add-the-game-to-your-site-or-app) · [Common questions](#common-questions)

## Find the game

1. Log in to the [Arcade CMS](https://arcade-cms.livelikecdn.com/) and select your organisation and application.
2. Select **Kicks** from the list of games.

You'll see every Kicks game in your application, with who created and last updated it and its status (**DRAFT** or **ACTIVE**). Click **Create New**, type a name and click **Create** to start a new one.

Click the **⋯** menu next to a game to **Preview**, **Edit**, **Rename** or **Delete** it, or open its **Reward History**.

## Quick start

The shortest path to a live game:

1. **[Welcome & Information screen](#1-welcome--information-screen)** - add your how to play text, or turn the rules screen off.
2. **[Game settings](#2-game-settings)** - set the number of prize slots, how often fans get a shot, and the dates it runs.
3. **[Create products](#3-create-products)** - add your prizes.
4. **[Rewards probability](#4-rewards-probability)** - put a prize in every slot and make the odds add up to 100%.
5. **[Schedule](#6-schedule)** - choose **Publish Now** and click **Finish**.

## Set up Kicks

Setup takes 6 steps. **Next Step** saves each one, and you can click any step in the left menu to go back to it. Hover over the **?** next to a field for a quick explanation.

In the examples below we build a daily game with three prize slots: two "Better luck next time!" and one "Signed Match Ball".

| Step (click to jump) | What you set | Required? |
| :--- | :--- | :--- |
| [1. Welcome & Information screen](#1-welcome--information-screen) | Start button and how to play | Yes, if the rules screen is on |
| [2. Game settings](#2-game-settings) | Number of prize slots, shots, reset time and dates | Yes |
| [3. Create products](#3-create-products) | The prizes | Yes |
| [4. Rewards probability](#4-rewards-probability) | Which prize goes where, and the odds | Yes |
| [5. Theme & Branding](#5-theme--branding) | Theme and background | Optional (default theme) |
| [6. Schedule](#6-schedule) | Publish now or save as a draft | Yes |

### 1. Welcome & Information screen

* **Enable Welcome Screen** - show a start screen before the game. Set the **Button Label**, for example "Take a penalty".
* **Information & Rules Screen** - add a how to play page with a **Rules title** and **Rules information** (bold, italics, lists and links).

While the rules screen is on, **Rules information** can't be empty. You'll see "How to play description is required" until you add some text.

[↑ Back to all steps](#set-up-kicks)

### 2. Game settings

| Field | What it does | Example |
| :--- | :--- | :--- |
| **Number of rewards** | How many prize slots the game has. You fill each one in [step 4](#4-rewards-probability) | 3 |
| **Card type** | **Free**. Paid and Quest are marked **Coming Soon** | Free |
| **Number of free rewards** | The pool of free prizes the game can give out. If your prizes are unlimited or handled outside the game, set a large number | 10000 (the default) |
| **Goal** | What the game is for: Retentions, User Acquisition or User Engagement | Retentions |
| **Reset interval** | How often fans get a new shot: 1, 3, 6, 12, 24 or 36 hours, or **Never reset** for a one-off. It starts on **Never reset** | 24 hours |
| **Start date time** and **End date time** | When fans can play. Times are in UTC, with your local time shown next to them | Your campaign dates |
| **Show user points** | Show fans their points balance, from the reward item you pick | Off |

> 🚧 Check the end date and reset
>
> The **End date time** starts out a few days after you create the game, and **Reset interval** starts on **Never reset**. Change both to match your campaign.

<Image align="center" width="600px" src="https://files.readme.io/8288d35e2a302bc1b33ae17c617517e49e58a63d3a462f57c9ee40981f87c6e4-ki-02-settings.jpg" />

[↑ Back to all steps](#set-up-kicks)

### 3. Create products

Products are the prizes. **Better luck next time!** is built in for the slots with no prize. Click **Add product** to add your own, and **What these fields mean** for a full explanation of every field.

* **Name** (up to 60 characters), **Description** and **Product image** - what fans see when they win.
* **Reward type** - **Points** (added to a reward item you pick), **Coupon**, **Spins**, or **None (physical / manual)** for prizes you hand out yourself.
* **Unlimited quantity** - no stock limit. This can't be changed after you save.
* **Total quantity**, **Daily limit** and **Max per user** - how many you have, the most that can be won in a day (the day resets at midnight UTC), and the most one fan can win. 0 in **Max per user** means no limit.
* **Win message**, **Link** and **Button text** - what fans see when they win, with a button to your claim page.

The product form is the same one used in [Spin The Wheel](https://docs.livelike.com/docs/spin-the-wheel-cms-guide#3-create-products), which has screenshots of every field.

> 🚧 Some details lock after you save
>
> Once fans may have won a prize, its reward details can't be changed. Stock, limits, name, image and weight can still be edited.

[↑ Back to all steps](#set-up-kicks)

### 4. Rewards probability

Put a prize in each slot and set the odds.

1. For each slot, choose a product from **Select product**.
2. Type the chance of winning it in **PROB %**.
3. Make sure **Probability** shows **100%**, then click **Next Step**.

In our example the match ball has a 10% chance and "Better luck next time!" 90% across two slots.

<Image align="center" width="600px" src="https://files.readme.io/aacb1148583c9e417e2be8d16f0fb9bea8c76089da23c9f5bf591185bda5e71b-ki-04-probability.jpg" />

> 📘 Odds and stock work together
>
> Stock and limits cap how many of a prize can be won, whatever the odds say. Keep a "Better luck next time!" or an unlimited prize in the game so every shot still has a result.

[↑ Back to all steps](#set-up-kicks)

### 5. Theme & Branding

* **Theme** - use an existing theme, create a new one, or upload a theme file. Use **Download theme** to save your theme and reuse it.
* **Background (Desktop)** - a colour or an image.

> 🚧 Themes are shared
>
> A theme can be used by more than one game in your application. Any change to an existing theme shows in every game that uses it. To brand one game on its own, choose **New Theme** first.

> 📘 This is the stock design
>
> In the CMS you can change the theme and background, but the layout stays the same. If you want a different layout, talk to your LiveLike team about building your own front end.

[↑ Back to all steps](#set-up-kicks)

### 6. Schedule

* **Publish Now** - the game goes live when you click **Finish**.
* **Save Draft** - saves your work without going live.

Fans can only play between the start and end dates you set in [Game settings](#2-game-settings).

## See who won what

Choose **Reward History** in the **⋯** menu next to a game. It lists every prize won, newest first. Use it to send out prizes you hand out yourself, like the match ball in our example.

## Add the game to your site or app

1. Use **Preview** in the **⋯** menu to try the game as a fan would.
2. Kicks doesn't have an **Embed Code** option in the menu. Ask your LiveLike team for the details your web team needs, and share the [Technical Integration Guide](https://docs.livelike.com/docs/arcade) with them.

## Common questions

| Question | Answer |
| :--- | :--- |
| **"How to play description is required"** | Add text to **Rules information** in [step 1](#1-welcome--information-screen), or turn **Information & Rules Screen** off. |
| **Next Step won't move past Rewards probability** | Every slot needs a product, and **Probability** must show exactly 100%. |
| **The game stopped working** | Check the **End date time** in [Game settings](#2-game-settings). It starts out a few days after the game was created. |
| **Fans only get one shot ever** | **Reset interval** starts on **Never reset**. Set it to 24 hours for a daily shot. |
| **How do fans get physical prizes?** | Use **None (physical / manual)** as the reward type, add a **Link** and **Button text** to your claim page, and check **Reward History** to see who won. |
| **I changed the theme and another game changed too** | Themes are shared. Choose **New Theme** in [Theme & Branding](#5-theme--branding) to brand one game on its own. |

Need something that isn't covered here? Contact your LiveLike team.
