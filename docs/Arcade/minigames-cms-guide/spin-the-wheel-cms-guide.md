---
title: Spin The Wheel CMS Guide
deprecated: false
hidden: false
metadata:
  robots: index
---
Spin The Wheel gives fans a free spin on a prize wheel. You decide what's on the wheel, how likely each prize is, how many of each prize you have, and how often fans get a new spin. It works well as a daily reason to come back.

**Jump to:** [Quick start](#quick-start) · [All steps](#set-up-your-wheel) · [Prizes](#3-create-products) · [Odds](#4-sections) · [Who won what](#see-who-won-what) · [Add to your site](#add-the-game-to-your-site-or-app) · [Common questions](#common-questions)

## Find the game

1. Log in to the [Arcade CMS](https://arcade-cms.livelikecdn.com/) and select your organisation and application.
2. Select **Spin The Wheel** from the list of games.

You'll see every wheel in your application, with who created and last updated it and its status (**DRAFT** or **ACTIVE**). Click **Create New**, type a name and click **Create** to start a new wheel.

Click the **⋯** menu next to a wheel to **Preview**, **Edit**, **Rename** or **Delete** it, get its **Embed Code**, or open its **Reward History**.

## Quick start

The shortest path to a live wheel:

1. **[Spin settings](#2-spin-settings)** - click **Add spin**, set the number of sections and the dates it runs.
2. **[Create products](#3-create-products)** - add your prizes.
3. **[Sections](#4-sections)** - put a prize in every section and make the odds add up to 100%.
4. **[Schedule](#7-schedule)** - choose **Publish Now** and click **Finish**.

The other steps come with defaults, so you can click **Next Step** past them and come back later.

## Set up your wheel

Setup takes 7 steps. **Next Step** saves each one, and you can click any step in the left menu to go back to it. Hover over the **?** next to a field for a quick explanation.

In the examples below we build a "Daily Spin" with six sections: three "Better luck next time!", two "100 Bonus Points" and one "Matchday Scarf".

| Step (click to jump) | What you set | Required? |
| :--- | :--- | :--- |
| [1. Welcome & Information screen](#1-welcome--information-screen) | Start button and how to play | Optional |
| [2. Spin settings](#2-spin-settings) | Spins, sections, reset time and dates | Yes |
| [3. Create products](#3-create-products) | The prizes | Yes |
| [4. Sections](#4-sections) | Which prize goes where, and the odds | Yes |
| [5. Theme & Branding](#5-theme--branding) | Logos, fonts and colours | Optional (default theme) |
| [6. Localization](#6-localization) | Other languages | Optional |
| [7. Schedule](#7-schedule) | Publish now or save as a draft | Yes |

### 1. Welcome & Information screen

* **Enable Welcome Screen** - show a start screen before the wheel. Set the **Button Label**, for example "Spin now".
* **Information & Rules Screen** - add a how to play page with a **Rules title** and **Rules information** (bold, italics, lists and links).

<Image align="center" width="600px" src="https://files.readme.io/76dd61347d5effc88dee4b66c144bb5d1f91199963818084743e50493dd23c04-stw-01-welcome.jpg" />

[↑ Back to all steps](#set-up-your-wheel)

### 2. Spin settings

A spin is a way for fans to get a turn on the wheel. You need at least one. Click **Add spin** and fill in:

| Field | What it does | Example |
| :--- | :--- | :--- |
| **Name** | Up to 20 characters | Daily Spin |
| **Number of sections** | How many slices the wheel has | 6 |
| **Center pin image** | The pointer in the middle. JPG, PNG or WEBP, at least 200 x 200 pixels, up to 1 MB | Default pin |
| **Spin type** | **Free**. Paid and Quest spins are marked **Coming Soon** | Free |
| **Number of free spins** | How many spins a fan gets each time the spin refills | 1 |
| **Goal** | What the spin is for: Retentions, User Acquisition or User Engagement | Retentions |
| **Minimum spin time (sec)** | How long the wheel turns before it stops | 4 |
| **Reset interval** | How often fans get their spins back, in hours and minutes. Turn on **Never reset** for a one-off spin | 24 hr |
| **Start date time** and **End date time** | When fans can use the spin. Times are in UTC, with your local time shown underneath | Your campaign dates |

Click **Create spin**. Your spins are listed with their type, sections and reset time.

> 🚧 Check the end date
>
> The **End date time** starts out a few days after you create the spin. Set it to the real end of your campaign, or the wheel stops before you expect.

<Image align="center" width="600px" src="https://files.readme.io/4c5206432a283677bc1c493be60f7d530fccc9b35587021bed6ae49764951188-stw-02a-create-spin.jpg" />

**Show user points** - tick this to show fans their points balance on the wheel, then pick the reward item it counts.

<Image align="center" width="600px" src="https://files.readme.io/27301a83f8cafcee58129f4c1648c0480c851d7829ea0d6af275095197044d8a-stw-02-spins.jpg" />

[↑ Back to all steps](#set-up-your-wheel)

### 3. Create products

Products are the prizes. **Better luck next time!** is built in for the "no prize" sections. Click **Add product** to add your own, and **What these fields mean** for a full explanation of every field.

**Product details:**

* **Name** - up to 20 characters, for example "100 Bonus Points".
* **Description** - a short note shown to fans.
* **Product image** - JPG, PNG or WEBP, uploaded or pasted as a link.

<Image align="center" width="600px" src="https://files.readme.io/eed3be5c0f7f96f099e3890a3eb67770eaf67f6102d1970661cdbe672954ba00-stw-03b-product-top.jpg" />

**Reward:**

| Reward type | What the fan gets |
| :--- | :--- |
| **Points** | Points added to a reward item you pick. Tick **Enable leaderboard** to count them on the leaderboard too |
| **Coupon** | A coupon prize |
| **Spins** | More spins |
| **None (physical / manual)** | Nothing is sent automatically. Use it for prizes you hand out yourself, like merchandise |

**Stock and limits:**

* **Unlimited quantity** - no stock limit. This can't be changed after you save.
* **Total quantity** - how many you have. It goes down each time one is won.
* **Daily limit** - the most that can be won in one day. The day resets at midnight UTC.
* **Max per user** - the most one fan can win. 0 means no limit.
* **Available from a set time** and **Never expires** - when the prize can be won.

**After the win:**

* **Win message** - shown when a fan wins, up to 200 characters.
* **Link** and **Button text** - a button on the win screen, for example "Claim prize" linking to your claim page.

<Image align="center" width="600px" src="https://files.readme.io/38b2cd71beff743cc85fd0ce62c0d7312aeddc6b0937fafb34cd83d5098b1be6-stw-03a-product-reward.jpg" />

**+ Add variants** lets one product come in options, like sizes. Each variant has its own **Weight**, and a higher weight means it's picked more often. Turn on **Prize pack** to let the fan choose the variant instead.

> 🚧 Some details lock after you save
>
> Once fans may have won a prize, its reward details can't be changed. Stock, limits, name, image and weight can still be edited.

<Image align="center" width="600px" src="https://files.readme.io/a858b0679f6249da6716db40d9f0307e54fa5f6e8cfc2cd1979eac07b8067638-stw-03-products.jpg" />

**Export** and **Import** let you save the product list as a file and load one back in.

[↑ Back to all steps](#set-up-your-wheel)

### 4. Sections

Put a prize in each slice of the wheel and set the odds.

1. If you have more than one spin, pick it from **Select spin**.
2. For each section, choose a product from **Select product**.
3. Type the chance of landing on it in **PROB %**.
4. Make sure **Probability** shows **100%**, then click **Next Step**.

You can use the same product in more than one section. In our example the scarf has a 4% chance, the bonus points 36% across two sections, and "Better luck next time!" 60% across three.

<Image align="center" width="600px" src="https://files.readme.io/e10296507132f6112d6e0dbbf9785c5776ccb1f8020da71188b45ce06e885426-stw-04-sections.jpg" />

> 📘 Odds and stock work together
>
> Stock and limits cap how many of a prize can be won, whatever the odds say. Keep a "Better luck next time!" or an unlimited prize on the wheel so every spin still has something to land on.

[↑ Back to all steps](#set-up-your-wheel)

### 5. Theme & Branding

Make the wheel match your brand.

* **Theme** - use an existing theme, create a new one, or upload a theme file. Use **Download theme** to save your theme and reuse it.
* **Brand Logo** and **Sponsor Logo** - at least 60 x 60 pixels, PNG or JPG, up to 1 MB. The sponsor logo is a good spot for a partner brand.
* **Game Logo Type** - show a text label, or upload a **Game Logo** image (2:1, PNG or JPG, up to 1 MB).
* **Font Family** and **Background (Desktop)** - a colour or an image.

The other tabs style each screen: Welcome screen, Information, The game, Success, Reward History and Setting screen.

> 🚧 Themes are shared
>
> A theme can be used by more than one game in your application. Any change to an existing theme, including its logos, shows in every game that uses it. To brand one wheel on its own, choose **New Theme** first.

<Image align="center" width="600px" src="https://files.readme.io/dffc190f9024fbcc4828d54c7ab49b1699ea898866df0f7bf33cd9f9099dfa7b-stw-05-theme.jpg" />

> 📘 This is the stock design
>
> In the CMS you can change colours, logos, images, fonts and text, but the layout stays the same. If you want a different layout, talk to your LiveLike team about building your own front end.

[↑ Back to all steps](#set-up-your-wheel)

### 6. Localization

Offer the wheel in more than one language.

* **Configuration** - add languages by code (for example `en` for English), pick the default, choose whether fans can switch language with **Allow Language Switch**, and set a font for each language.
* **Game Content** - translate the text on each screen.
* **Dynamic Content** - translate your own content, like prize names.

[↑ Back to all steps](#set-up-your-wheel)

### 7. Schedule

* **Publish Now** - the wheel goes live when you click **Finish**.
* **Save Draft** - saves your work without going live.

Fans can only spin between the start and end dates you set in [Spin settings](#2-spin-settings).

<Image align="center" width="600px" src="https://files.readme.io/4023bb548b83a6a15a8dc3d83ad217dea11099f72b7d678cdd6c999e040b40b0-stw-07-schedule.jpg" />

## See who won what

Choose **Reward History** in the **⋯** menu next to a wheel. It lists every prize won, newest first, with prize totals at the top. Use it to send out prizes you hand out yourself, like the scarf in our example.

## Add the game to your site or app

1. Use **Preview** in the **⋯** menu to try the wheel as a fan would.
2. Choose **Embed Code** in the same menu and copy the code.
3. Send it to your web team with the [Technical Integration Guide](https://docs.livelike.com/docs/arcade). They add it to your page and pass in the signed-in fan's details, so each fan's spins and prizes are saved to their profile.

For apps, the wheel can run in a web view. See [Native Share & Download Interface Integration](https://docs.livelike.com/docs/native-share-and-download-interface-integration-ios-android-react-native).

## Common questions

| Question | Answer |
| :--- | :--- |
| **Next Step won't move past Sections** | Every section needs a product, and **Probability** must show exactly 100%. |
| **"Failed to save" on Sections** | Click **Next Step** again. If it keeps happening, contact your LiveLike team. |
| **The wheel stopped working** | Check the **End date time** in [Spin settings](#2-spin-settings). It starts out a few days after the spin was created. |
| **How do I give fans a spin every day?** | Set **Reset interval** to 24 hours and **Number of free spins** to 1. |
| **Can I limit how many of a prize are won?** | Yes. Use **Total quantity**, **Daily limit** and **Max per user** on the product. |
| **Can I change a prize to unlimited later?** | Turn **Unlimited quantity** on or off before you save. It can't be changed after. |
| **How do fans get physical prizes?** | Use **None (physical / manual)** as the reward type, add a **Link** and **Button text** to your claim page, and check **Reward History** to see who won. |
| **Do points count on the leaderboard?** | Tick **Enable leaderboard** on the points product. |
| **Can fans pay for extra spins?** | Paid and Quest spins are marked **Coming Soon** in the CMS. Ask your LiveLike team about timing. |
| **I changed the theme and another game changed too** | Themes are shared. Choose **New Theme** in [Theme & Branding](#5-theme--branding) to brand one wheel on its own. |

Need something that isn't covered here? Contact your LiveLike team.
