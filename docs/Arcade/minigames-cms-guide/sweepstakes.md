---
title: Sweepstakes CMS Guide
deprecated: false
hidden: false
link:
  new_tab: false
metadata:
  robots: index
---
A sweepstakes is a prize draw. Fans enter for a chance to win, and winners are picked at random when the draw closes, so anyone can win. You set the prize, how many times a fan can enter, what fans fill in to enter, and your terms. Then you pick the winners from the control panel.

> 📘 Beta
>
> Sweepstakes is in Beta. It shows as **Sweepstakes (Beta)** in the CMS.

**Jump to:** [Quick start](#quick-start) · [All steps](#set-up-your-sweepstakes) · [Entries](#2-contest-details) · [Prize](#5-prize) · [Pick winners](#pick-the-winners) · [Add to your site](#add-the-game-to-your-site-or-app) · [Common questions](#common-questions)

## Find the game

1. Log in to the [Arcade CMS](https://arcade-cms.livelikecdn.com/) and select your organisation and application.
2. Select **Sweepstakes** from the list of games.

You'll see every sweepstakes in your application, with who created and last updated it and its status (**DRAFT** or **ACTIVE**). Click **Create New**, type a name and click **Create** to start a new one.

Click the **⋯** menu next to a sweepstakes to **Preview**, **Edit**, **Rename** or **Delete** it, get its **Embed Code**, or open its **Control Panel** to see entries and pick winners.

## Quick start

The shortest path to a live draw:

1. **[Game settings](#1-game-settings)** - set when the draw opens and closes.
2. **[Contest details](#2-contest-details)** - add a title and choose single or multiple entries.
3. **[Prize](#5-prize)** - add the prize, its image and the number of winners.
4. **[Theme](#7-theme)** - add your brand logo.
5. **[Schedule](#9-schedule)** - choose **Publish Now** and click **Finish**.
6. After the draw closes, [pick the winners](#pick-the-winners) in the Control Panel.

## Set up your sweepstakes

Setup takes 9 steps. **Next Step** saves each one, and you can click any step in the left menu to go back to it. **Next Step** stays greyed out until the required fields on a step are filled in. Hover over the **?** next to a field for a quick explanation.

In the examples below we run a draw to "Win a Northside FC signed shirt", with three winners.

| Step (click to jump) | What you set | Required? |
| :--- | :--- | :--- |
| [1. Game settings](#1-game-settings) | Open and close dates | Yes |
| [2. Contest details](#2-contest-details) | Title, description and entry rules | Yes |
| [3. Legal information](#3-legal-information) | Terms and contest rules | Optional |
| [4. Form fields](#4-form-fields) | What fans fill in to enter | Optional |
| [5. Prize](#5-prize) | Prize, image and number of winners | Yes |
| [6. Results](#6-results) | Messages after entering and after the draw | Optional (defaults provided) |
| [7. Theme](#7-theme) | Logo, font and colours | Yes (brand logo) |
| [8. Sharing](#8-sharing) | Share message and link | Optional |
| [9. Schedule](#9-schedule) | Publish now or save as a draft | Yes |

### 1. Game settings

* **Start date time (UTC)** - when fans can start entering.
* **End date time (UTC)** - when the draw closes.

The summary next to each field shows the time in your own time zone. The end date starts out a week after you create the draw, so set it to your real closing date.

[↑ Back to all steps](#set-up-your-sweepstakes)

### 2. Contest details

* **Title** - up to 100 characters, for example "Win a Northside FC signed shirt".
* **Description** - what fans can win and how (bold, italics, lists and links).
* **Entry Button Label** - up to 40 characters, for example "Enter now".
* **Entry Configuration** - how many times a fan can enter:

| Option | How it works |
| :--- | :--- |
| **Single** | Each fan can enter once, for free. |
| **Multiple**, **Free** entry type | Fans can enter more than once for free, up to **Maximum Entries**. |
| **Multiple**, **Paid** entry type | The first entry is free. Each extra entry costs the **Reward Points** you set, taken from the fan's balance in the **Reward Item** you pick. Fans can enter up to **Maximum Entries** times. |

Quest, Minigames and Custom Action entry types are marked **Coming Soon**.

<Image align="center" width="600px" src="https://files.readme.io/d467be88cc712d21f1f0effebc0f2b1e0187363a5061912565a19a39b5627f5b-sw-02-contest.jpg" />

[↑ Back to all steps](#set-up-your-sweepstakes)

### 3. Legal information

* **Show Terms and Conditions Link** - add your **Terms and Conditions Content**. Turn on **Require Terms and Conditions Acceptance** to make fans tick a box before they enter, and set the **Acceptance Text** (up to 40 characters).
* **Show Contest Rules Link** - add your **Contest Rules Content**. **Require Rules Acceptance** and its **Acceptance Text** work the same way.

Check your terms and rules with your own legal team before you go live.

<Image align="center" width="600px" src="https://files.readme.io/e6c9063a3dfa6dc2fa8d5ab325dbe5266635e935ec58baeaedacea89eca54cb1-sw-03-legal.jpg" />

[↑ Back to all steps](#set-up-your-sweepstakes)

### 4. Form fields

Choose what fans fill in when they enter. Skip this step if you don't need any details.

1. Type a **Field Name** (up to 40 characters), for example "Email address".
2. Pick a **Field Type**: **Name**, **Email**, **Zipcode** or **Phone Number**.
3. Click **Add Field** for the next one.

Tick the box next to a field to make it required, or turn on **All Fields Required**. Only ask for the details you need, and say how you use them in your terms.

<Image align="center" width="600px" src="https://files.readme.io/3a52d4303b61fd7951b56f3f0f3a1bc9df3ef8ef9800b7d45295984cd8c346f3-sw-04-form.jpg" />

[↑ Back to all steps](#set-up-your-sweepstakes)

### 5. Prize

* **Prize Title** - up to 100 characters, for example "Signed Northside FC home shirt".
* **Prize Description** - what the prize is.
* **Prize Image** - required. At least 393 x 393 pixels, up to 1 MB.
* **Number of Winners** - how many winners are picked, for example 3.
* **Max prize redemption per user** - the most times one fan can win.

<Image align="center" width="600px" src="https://files.readme.io/55157e61f38059c090e8f9adfc4738f48266e90c463a389a0488841eaf036b52-sw-05-prize.jpg" />

[↑ Back to all steps](#set-up-your-sweepstakes)

### 6. Results

The messages fans see. Each comes with default text you can change.

* **Participation Title** and **Description** - shown right after a fan enters.
* **Result Title** and **Description – Participated** - shown to fans who entered, once the draw is over.
* **Result Title** and **Description – Not Participated** - shown to fans who arrive after the draw has closed without entering.
* **Extra Chances Title** and **Description** - shown when fans can enter more than once. Change the default text to match how your extra entries work.

<Image align="center" width="600px" src="https://files.readme.io/ba6a2296d56af0a608983ecba9add269fe06a366b9caa446a53ee541bb27d8b8-sw-06-results.jpg" />

[↑ Back to all steps](#set-up-your-sweepstakes)

### 7. Theme

Make the draw match your brand.

* **Theme** - use an existing theme, create a new one, or upload a theme file. Use **Download theme** to save your theme and reuse it.
* **Brand Logo** - required. At least 60 x 60 pixels, PNG or JPG, up to 1 MB.
* **Font Family** and **Background (Desktop)** - a colour or an image.

The other tabs style each screen: Form screen, Ongoing contest screen and End screen.

> 🚧 Themes are shared
>
> A theme can be used by more than one game in your application. Any change to an existing theme, including its logo, shows in every game that uses it. To brand one draw on its own, choose **New Theme** first and give it a name.

<Image align="center" width="600px" src="https://files.readme.io/9101f2c77821c8f8491bf558c8ea2baa6b3f8eefdd5e34614afd83211fe1630f-sw-07-theme.jpg" />

> 📘 This is the stock design
>
> In the CMS you can change colours, logos, images, fonts and text, but the layout stays the same. If you want a different layout, talk to your LiveLike team about building your own front end.

[↑ Back to all steps](#set-up-your-sweepstakes)

### 8. Sharing

Turn on **Enable Sharing Stats** to let fans share that they've entered. Set the **Share message** (up to 100 characters) and a **Deeplink** that brings friends to the draw.

<Image align="center" width="600px" src="https://files.readme.io/184e0999360191f72b65c3f5c00070b83ffb3a707beb58fb2718fb7ff3cd9bed-sw-08-sharing.jpg" />

[↑ Back to all steps](#set-up-your-sweepstakes)

### 9. Schedule

* **Publish Now** - the draw goes live when you click **Finish**.
* **Save Draft** - saves your work without going live.

Fans can enter between the start and end dates you set in [Game settings](#1-game-settings).

<Image align="center" width="600px" src="https://files.readme.io/1bea283253ab877327f59d04f7054d585a78fda93a7280e782a23bf875f606d9-sw-09-schedule.jpg" />

## Pick the winners

1. Choose **Control Panel** in the **⋯** menu next to the draw.
2. The **Entries** tab lists every entry. The **Winners** tab lists the winners once they're picked.
3. After the draw closes, click **Randomly Select Winner**. The number on the button is the **Number of Winners** you set.
4. Click **Export CSV** to download the entries and winners, so you can contact the winners and send their prizes.

Both buttons are greyed out until there are entries to work with.

<Image align="center" width="600px" src="https://files.readme.io/38570af1a46ebe4761b669e9a5730860448eb2eed1c0d62bd34d019eaf265e7a-sw-10-control-panel.jpg" />

## Add the game to your site or app

1. Use **Preview** in the **⋯** menu to try the draw as a fan would.
2. Choose **Embed Code** in the same menu and copy the code.
3. Send it to your web team with the [Technical Integration Guide](https://docs.livelike.com/docs/arcade). They add it to your page and pass in the signed-in fan's details, so each fan's entries are saved to their profile.

For apps, the draw can run in a web view. See [Native Share & Download Interface Integration](https://docs.livelike.com/docs/native-share-and-download-interface-integration-ios-android-react-native).

## Common questions

| Question | Answer |
| :--- | :--- |
| **Next Step is greyed out** | A required field is empty. Check the title, the reward fields for paid entries, the prize image and the brand logo. |
| **Can fans enter more than once?** | Yes. Choose **Multiple** in [Contest details](#2-contest-details) and set **Maximum Entries**. |
| **Can extra entries cost points?** | Yes. Choose **Multiple**, then **Paid**, and set the **Reward Item** and **Reward Points** for each extra entry. The first entry is free. |
| **When can I pick winners?** | After the draw closes. Use **Randomly Select Winner** in the [Control Panel](#pick-the-winners). |
| **How do I contact winners?** | Click **Export CSV** in the Control Panel. Add an email or phone field in [Form fields](#4-form-fields) so you have a way to reach them. |
| **The draw closed early** | Check the **End date time** in [Game settings](#1-game-settings). It starts out a week after the draw was created. |
| **Can fans be made to accept my terms?** | Yes. Turn on **Require Terms and Conditions Acceptance** in [Legal information](#3-legal-information). |
| **I changed the theme and another game changed too** | Themes are shared. Choose **New Theme** in [Theme](#7-theme) to brand one draw on its own. |

Need something that isn't covered here? Contact your LiveLike team.
