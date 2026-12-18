---
title: Scratch Card CMS Guide
hidden: false
---
Scratch Card gives fans a digital card to scratch for a prize. You decide which prizes can be won, how likely each one is, how many of each you have, and how often fans get a new card. It works well as a daily reason to come back.

**Jump to:** [Quick start](#quick-start) · [All steps](#set-up-your-scratch-card) · [Prizes](#3-create-products) · [Odds](#4-rewards-probability) · [Who won what](#see-who-won-what) · [Add to your site](#add-the-game-to-your-site-or-app) · [Common questions](#common-questions)

## Find the game

1. Log in to the [Arcade CMS](https://arcade-cms.livelikecdn.com/) and select your organisation and application.
2. Select **Scratch Card** from the list of games.

You'll see every scratch card game in your application, with who created and last updated it and its status (**DRAFT** or **ACTIVE**). Click **Create New**, type a name and click **Create** to start a new one.

Click the **⋯** menu next to a game to **Preview**, **Edit**, **Rename** or **Delete** it, get its **Embed Code**, or open its **Reward History**.

## Quick start

The shortest path to a live game:

1. **[Scratch card settings](#2-scratch-card-settings)** - set the number of rewards, how often fans get a card, and the dates it runs.
2. **[Create products](#3-create-products)** - add your prizes.
3. **[Rewards probability](#4-rewards-probability)** - put a prize in every section and make the odds add up to 100%.
4. **[Schedule](#7-schedule)** - choose **Publish Now** and click **Finish**.

The other steps come with defaults, so you can click **Next Step** past them and come back later.

## Set up your scratch card

Setup takes 7 steps. **Next Step** saves each one, and you can click any step in the left menu to go back to it. Hover over the **?** next to a field for a quick explanation.

In the examples below we build a daily card with four sections: two "Better luck next time!", one "50 Bonus Points" and one "Matchday Programme".

| Step (click to jump) | What you set | Required? |
| :--- | :--- | :--- |
| [1. Welcome & Information screen](#1-welcome--information-screen) | Start button and how to play | Optional |
| [2. Scratch card settings](#2-scratch-card-settings) | Number of rewards, free cards, reset time and dates | Yes |
| [3. Create products](#3-create-products) | The prizes | Yes |
| [4. Rewards probability](#4-rewards-probability) | Which prize goes where, and the odds | Yes |
| [5. Theme & Branding](#5-theme--branding) | Logos, fonts and colours | Optional (default theme) |
| [6. Localization](#6-localization) | Other languages | Optional |
| [7. Schedule](#7-schedule) | Publish now or save as a draft | Yes |

### 1. Welcome & Information screen

* **Enable Welcome Screen** - show a start screen before the card. Set the **Button Label**, for example "Scratch now".
* **Information & Rules Screen** - add a how to play page with a **Rules title** and **Rules information** (bold, italics, lists and links).

<Image align="center" width="600px" src="https://files.readme.io/b7e588fc9f2e897f600aa6350d8e88fd0b2854d675777b90c895e887dd7c5779-sc-01-welcome.jpg" />

[↑ Back to all steps](#set-up-your-scratch-card)

### 2. Scratch card settings

| Field | What it does | Example |
| :--- | :--- | :--- |
| **Number of rewards** | How many sections the card has. You fill each one in [step 4](#4-rewards-probability) | 4 |
| **Card type** | **Free**. Paid and Quest cards are marked **Coming Soon** | Free |
| **Number of free cards** | How many cards a fan gets each time the card refills: 1, 2 or 3 | 1 |
| **Goal** | What the card is for: Retentions, User Acquisition or User Engagement | Retentions |
| **Reset interval** | How often fans get new cards: 1, 3, 6, 12, 24 or 36 hours, or **Never reset** for a one-off | 24 hours |
| **Start date time** and **End date time** | When fans can play. Times are in UTC, with your local time shown next to them | Your campaign dates |
| **Show user points** | Show fans their points balance, from the reward item you pick | Off |

> 🚧 Check the end date
>
> The **End date time** starts out a few days after you create the game. Set it to the real end of your campaign, or the card stops before you expect.

<Image align="center" width="600px" src="https://files.readme.io/1e347e5ac07d3dbbb80d3518a895fbd1947e503ec10422c7566a85d95a694d5e-sc-02-settings.jpg" />

[↑ Back to all steps](#set-up-your-scratch-card)

### 3. Create products

Products are the prizes. **Better luck next time!** is built in for the "no prize" sections. Click **Add product** to add your own, and **What these fields mean** for a full explanation of every field.

* **Name**, **Description** and **Product image** - what fans see when they win.
* **Reward type**:

| Reward type | What the fan gets |
| :--- | :--- |
| **Points** | Points added to a reward item you pick. Tick **Enable leaderboard** to count them on the leaderboard too |
| **Coupon** | A coupon prize |
| **Spins** | More spins |
| **None (physical / manual)** | Nothing is sent automatically. Use it for prizes you hand out yourself, like merchandise |

* **Unlimited quantity** - no stock limit. This can't be changed after you save.
* **Total quantity**, **Daily limit** and **Max per user** - how many you have, the most that can be won in a day (the day resets at midnight UTC), and the most one fan can win. 0 in **Max per user** means no limit.
* **Available from a set time** and **Never expires** - when the prize can be won.
* **Win message**, **Link** and **Button text** - what fans see when they win, with a button to your claim page.

**+ Add variants** lets one product come in options, like sizes, each with its own **Weight**. The product form is the same one used in [Spin The Wheel](https://docs.livelike.com/docs/spin-the-wheel-cms-guide#3-create-products), which has screenshots of every field.

> 🚧 Some details lock after you save
>
> Once fans may have won a prize, its reward details can't be changed. Stock, limits, name, image and weight can still be edited.

<Image align="center" width="600px" src="https://files.readme.io/ae16e5d8b5e0dde00861237c53fda48020d062e03fa5be63fdecbfaa442e3f0d-sc-03-products.jpg" />

[↑ Back to all steps](#set-up-your-scratch-card)

### 4. Rewards probability

Put a prize in each section of the card and set the odds.

1. For each section, choose a product from **Select product**.
2. Type the chance of winning it in **PROB %**.
3. Make sure **Probability** shows **100%**, then click **Next Step**.

You can use the same product in more than one section. In our example the programme has a 5% chance, the bonus points 35%, and "Better luck next time!" 60% across two sections.

<Image align="center" width="600px" src="https://files.readme.io/01212720f9c3f9c46228eeb9bea8f8a2100578e0871cb990af19e10e9cc408e2-sc-04-probability.jpg" />

> 📘 Odds and stock work together
>
> Stock and limits cap how many of a prize can be won, whatever the odds say. Keep a "Better luck next time!" or an unlimited prize on the card so every card still has something to reveal.

[↑ Back to all steps](#set-up-your-scratch-card)

### 5. Theme & Branding

Make the card match your brand.

* **Theme** - use an existing theme, create a new one, or upload a theme file. Use **Download theme** to save your theme and reuse it.
* **Brand Logo** - at least 60 x 60 pixels, PNG or JPG, up to 1 MB.
* **Game Logo Type** - show a text label, or upload a **Game Logo** image (2:1, PNG or JPG, up to 1 MB).
* **Font Family** and **Background (Desktop)** - a colour, an image or a video.

The other tabs style each screen: Welcome screen, Information, The game, Success, Reward History and Setting screen.

> 🚧 Themes are shared
>
> A theme can be used by more than one game in your application. Any change to an existing theme, including its logos, shows in every game that uses it. To brand one game on its own, choose **New Theme** first.

<Image align="center" width="600px" src="https://files.readme.io/e22959e8ff549cff4c4ade6c112125a65fcfc24c6f3bb473e5b01f91c694ca19-sc-05-theme.jpg" />

> 📘 This is the stock design
>
> In the CMS you can change colours, logos, images, fonts and text, but the layout stays the same. If you want a different layout, talk to your LiveLike team about building your own front end.

[↑ Back to all steps](#set-up-your-scratch-card)

### 6. Localization

Offer the game in more than one language.

* **Configuration** - add languages by code (for example `en` for English), pick the default, choose whether fans can switch language with **Allow Language Switch**, and set a font for each language.
* **Game Content** - translate the text on each screen.
* **Dynamic Content** - translate your own content, like prize names.

[↑ Back to all steps](#set-up-your-scratch-card)

### 7. Schedule

* **Publish Now** - the game goes live when you click **Finish**.
* **Save draft** - saves your work without going live.

Fans can only play between the start and end dates you set in [Scratch card settings](#2-scratch-card-settings).

## See who won what

Choose **Reward History** in the **⋯** menu next to a game. It lists every prize won, newest first. Use it to send out prizes you hand out yourself, like the programme in our example.

## Add the game to your site or app

1. Use **Preview** in the **⋯** menu to try the card as a fan would.
2. Choose **Embed Code** in the same menu and copy the code.
3. Send it to your web team with the [Technical Integration Guide](https://docs.livelike.com/docs/arcade). They add it to your page and pass in the signed-in fan's details, so each fan's cards and prizes are saved to their profile.

For apps, the game can run in a web view. See [Native Share & Download Interface Integration](https://docs.livelike.com/docs/native-share-and-download-interface-integration-ios-android-react-native).

## Common questions

| Question | Answer |
| :--- | :--- |
| **Next Step won't move past Rewards probability** | Every section needs a product, and **Probability** must show exactly 100%. |
| **The game stopped working** | Check the **End date time** in [Scratch card settings](#2-scratch-card-settings). It starts out a few days after the game was created. |
| **How do I give fans a card every day?** | Set **Reset interval** to 24 hours and **Number of free cards** to 1. |
| **Can I limit how many of a prize are won?** | Yes. Use **Total quantity**, **Daily limit** and **Max per user** on the product. |
| **How do fans get physical prizes?** | Use **None (physical / manual)** as the reward type, add a **Link** and **Button text** to your claim page, and check **Reward History** to see who won. |
| **Can fans pay for extra cards?** | Paid and Quest cards are marked **Coming Soon** in the CMS. Ask your LiveLike team about timing. |
| **I changed the theme and another game changed too** | Themes are shared. Choose **New Theme** in [Theme & Branding](#5-theme--branding) to brand one game on its own. |

Need something that isn't covered here? Contact your LiveLike team.
