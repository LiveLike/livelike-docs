---
title: Play Predictor CMS Guide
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
Play Predictor lets fans answer prediction questions before a match, such as who will win, the final score or the player of the match. After the match, you publish the right answers and fans earn points for every correct prediction. You can run it from a live data feed, or from your own fixtures with a CSV file.

**Jump to:** [Quick start](#quick-start) · [All steps](#set-up-your-game) · [Fixtures](#3-sports--tournament) · [Questions](#6-create-questions) · [Points](#5-rewards--leaderboards) · [Publish results](#publish-results-view-matches) · [Common questions](#common-questions)

## Find the game

1. Log in to the [Arcade CMS](https://arcade-cms.livelikecdn.com/) and select your organisation and application.
2. Select **Play Predictor** from the list of games.

Games are split into **Current & Upcoming** and **History**. Click **Create New**, type a name and click **Create** to start a new game.

Click the **⋯** menu next to a game to **Preview**, **Edit**, **Rename** or **Delete** it, get its **Embed Code**, or **View Matches** to publish results.

## Quick start

The shortest path to a live game:

1. **[Sports & Tournament](#3-sports--tournament)** - pick a live data feed and tournament, or upload your fixtures by CSV.
2. **[Media Library](#4-media-library)** - upload your team logos.
3. **[Rewards & Leaderboards](#5-rewards--leaderboards)** - pick a reward item.
4. **[Create Questions](#6-create-questions)** - keep the sample questions or add your own, and set the points.
5. Click **Finish** on the last step.
6. After each match, publish the right answers in **[View Matches](#publish-results-view-matches)**.

## Set up your game

Setup takes 9 steps. **Next Step** saves each one, and you can go back to any step later. Hover over the **?** next to any field for a quick explanation.

| Step (click to jump) | What you set | Required? |
| :--- | :--- | :--- |
| [1. Welcome & Information Screen](#1-welcome--information-screen) | Nickname screen and how to play | Optional |
| [2. Fixtures](#2-fixtures) | How fixtures are shown and when predictions open | Optional (defaults provided) |
| [3. Sports & Tournament](#3-sports--tournament) | Data feed or CSV fixtures | Yes |
| [4. Media Library](#4-media-library) | Team logos and player photos | Yes |
| [5. Rewards & Leaderboards](#5-rewards--leaderboards) | Reward item and leaderboards | Yes |
| [6. Create Questions](#6-create-questions) | Questions and points | Yes |
| [7. Sponsors](#7-sponsors) | Sponsor logos | Optional |
| [8. Theme & Branding](#8-theme--branding) | Logos, fonts and colours | Optional (default theme) |
| [9. Localization](#9-localization) | Other languages | Optional |

### 1. Welcome & Information Screen

* **Welcome & Nickname Selection Screen** - turn on to ask fans for a nickname, which shows on the public leaderboard. Add a **Title**, **Sub text**, **Terms & Conditions** and a **Button Label**.
* **Information & Rules Screen** - a how to play screen. When it's on, you must add a **Title** and a **Description**, or you can't move to the next step.

<Image align="center" width="600px" src="https://files.readme.io/1cfc607d9990c43434b97bdb4f801f02e6a9b3bb880d7a18587d0bfaeb8579e6-ppr-01-welcome.jpg" />

[↑ Back to all steps](#set-up-your-game)

### 2. Fixtures

* **Show fixtures** - **All** shows every match in a list. **One At A Time** shows one match at a time.
* **Enable round-based fixture** - group fixtures by round.
* **Fixture interactivity** - how long before a match fans can make predictions. **All time (No limit)** or **Enter custom duration** in days.
* **Prediction starts at** - when predictions open, for example 24 hours before the match.
* **Show results until** - how long results stay on screen: **Until next match** or a **Custom duration**.

<Image align="center" width="600px" src="https://files.readme.io/688687d938cfbc6f34af6242fbaf2e2150d664b6d2087b0223950d57417700f4-ppr-02-fixtures.jpg" />

[↑ Back to all steps](#set-up-your-game)

### 3. Sports & Tournament

**Option A: Live Data Feed.** Pick the sport and data provider (you'll see **Verified** once your feed details are in place), then the tournament, teams and fixtures (1, 5 or all).

**Option B: CSV File.** Use this when there's no feed for your sport or competition.

1. Click **Download fixtures template**.
2. Add one row per match: `GAME_ID`, `TEAM_NAME_A`, `TEAM_NAME_B`, the kickoff time in UTC as `mm/dd/yyyy hh:mm:ss` (for example `12/27/2026 15:00:00`), `ROUND_INFO` and `VENUE`.
3. Click **Browse file** and upload it, then check the **Preview**.

<Image align="center" width="600px" src="https://files.readme.io/d60003f1a828a10424d84a5cf83429ae8dd74f901b371b5fcc53ba4533af68d6-ppr-03-sports.jpg" />

[↑ Back to all steps](#set-up-your-game)

### 4. Media Library

1. Click **Download images template**.
2. Add one row per image: `IMAGE_TYPE` (`team` or `player`), an `IMAGE_ID`, the `IMAGE_NAME` and a public `IMAGE_URL`.
3. Click **Browse file** and upload it. Check the **Team logos** and **Players headshots** tabs.

Team names in this file must match your fixtures exactly, or the logos won't line up.

<Image align="center" width="600px" src="https://files.readme.io/feb0f2f1a4e1dae95af21aca6b6751704a0bf0c34df1d4529537f75bedc87d4f-ppr-04-media.jpg" />

[↑ Back to all steps](#set-up-your-game)

### 5. Rewards & Leaderboards

* **Show Points Earned Per Question** - show fans the points for each question once it's resolved.
* **Select reward item** - required. This is where fans collect their points. Use **Create reward** if you need a new one.
* **Enable leaderboards** - pick the **Leaderboard Type** (**Match**, **Round** or **Overall**) and any **Existing leaderboards** you want points added to.

<Image align="center" width="600px" src="https://files.readme.io/01399fe5c3d86f9609ff8eb76e9a5da1c79a08cbd05714d2824cab7ee1a1af27-ppr-05-rewards.jpg" />

[↑ Back to all steps](#set-up-your-game)

### 6. Create Questions

A new game comes with 7 sample questions, one for each question type. Edit or delete them with the **⋯** menu, or click **Add question**.

**Question types**

| Type | What fans do |
| :--- | :--- |
| **Head to Head** | Pick the winner |
| **Head to Head (Draw)** | Pick the winner or a draw |
| **Slider (Circular)** and **Slider (Horizontal)** | Pick a number, for example minutes played or the highest score |
| **Match Score** | Predict the final score |
| **Drop Down (Single-select)** | Pick one option, for example the player of the match |
| **Drop Down (Multi-select)** | Pick several options, for example the top 3 players |

When you add a question, pick the type, write the question, choose a **Category** (**Player**, **Team** or **Other**) and set the score.

**Scoring and flow**

* **Scoring system** - **Global** gives every question the same **Global score**. **Individual** lets you set points per question.
* **Participation score** - turn on to give some points for a wrong prediction too.
* **Question flow** - **Global** uses one set of questions for every fixture. **Fixture Wise** lets you write different questions for each fixture.
* **Button states label** - the text on the submit button before and after submitting.

<Image align="center" width="600px" src="https://files.readme.io/b9165ab6b3a4bebe69d0e54a67d6c66f8cac5d7766280b071a269131645a9462-ppr-06-questions.jpg" />

[↑ Back to all steps](#set-up-your-game)

### 7. Sponsors

Sponsors you add show here with their image, name, brand colour and link. You can then pick a sponsor's logo in [Theme & Branding](#8-theme--branding). If you don't need sponsors, click **Next Step**.

[↑ Back to all steps](#set-up-your-game)

### 8. Theme & Branding

* **Theme** - use an existing theme, create a new one, or upload a theme file. Use **Download theme** to save your theme and reuse it.
* **Brand Logo** - at least 60 x 60 pixels, PNG or JPG, up to 1 MB. Pick a **Sponsor Logo** from the sponsors you added.
* **Predictor Logo Type** - a **Text Label**, or a **Game Logo** image of at least 180 x 180 pixels.
* **Font Family**, and a **Background (Desktop)** that can be a colour, image or video.

The other tabs style each screen: Welcome Screen, Information, Fixtures, Widgets, Leaderboard, Prediction Submitted and Setting.

> 🚧 Themes are shared
>
> A theme can be used by more than one game in your application. Any change to an existing theme, including its logos, shows in every game that uses it. To brand one game on its own, choose **New Theme** first.

<Image align="center" width="600px" src="https://files.readme.io/749b896adecabe13ac9716e76d10c9356c12bd6e675bba1665fa4f0532446dfd-ppr-08-theme.jpg" />

> 📘 This is the stock design
>
> In the CMS you can change colours, logos, images, fonts and text, but the layout stays the same. If you want a different layout, talk to your LiveLike team about building your own front end.

[↑ Back to all steps](#set-up-your-game)

### 9. Localization

* **Configuration** - add languages by code (for example `en` for English), pick the default, choose whether fans can switch language, and set a font for each language.
* **Game Content** - translate the text on each screen.
* **Dynamic Content** - translate your questions and options.

Click **Finish** to save your game.

## Publish results: View Matches

After each match, publish the right answers so fans get their points.

1. Click the **⋯** menu next to your game and choose **View Matches**. You'll see every match with its number of questions, how many are published, and its status.
2. Click the **⋯** menu next to a match and choose **Control Panel**.
3. For each question, pick the correct option or enter the correct number or score.
4. Click **Publish** on each question, or tick several and click **Publish selected**.

The top of the page shows how many predictions are resolved, for example 3/7.

<Image align="center" width="700px" src="https://files.readme.io/bcf1936093a2780be982406425ef6d493eb3db1fe63db5cdf3aa7cbca5b5134d-ppr-cp-1-matches.jpg" />

**AI suggestions.** For data feed games, the control panel can suggest the right answer, marked **AI suggested**. Check it before you publish, because suggestions can be wrong. Turn on **Enable AI resolution** on the View Matches page to have answers resolved automatically.

> 🚧 Check before you publish
>
> Fans' points are worked out from the answers you publish, so check each one first.

## Add the game to your site or app

1. Use **Preview** in the **⋯** menu to play the game as a fan would.
2. Choose **Embed Code** in the same menu and copy the code.
3. Send it to your web team with the [Technical Integration Guide](https://docs.livelike.com/docs/arcade). They add it to your page and pass in the signed-in fan's details, so each fan's predictions and points are saved to their profile.

For apps, the game can run in a web view. See [Native Share & Download Interface Integration](https://docs.livelike.com/docs/native-share-and-download-interface-integration-ios-android-react-native).

## Common questions

| Question | Answer |
| :--- | :--- |
| **"How to play title is required"** | The **Information & Rules Screen** is on. Add a title and description in [step 1](#1-welcome--information-screen), or turn the screen off. |
| **"reward item is required"** | Pick a reward item in [Rewards & Leaderboards](#5-rewards--leaderboards). |
| **"Failed to save widgets" on Create Questions** | Your questions weren't saved. Go back to [Create Questions](#6-create-questions) and save the step again. In **View Matches**, the **Questions** column shows how many each match has. If it keeps happening, contact your LiveLike team. |
| **There's no data feed for my sport or league** | Choose **CSV File** in [step 3](#3-sports--tournament) and upload your fixtures. |
| **Team logos don't show** | Team names in the images file must match the fixtures file exactly. |
| **Can I ask different questions for each match?** | Yes. Set **Question flow** to **Fixture Wise** in [Create Questions](#6-create-questions). |
| **Can fans get points for a wrong answer?** | Yes. Turn on **Participation score**. |
| **Fans aren't getting points** | Check the answers are published in the match's control panel, and a reward item is picked in [step 5](#5-rewards--leaderboards). |
| **I changed the theme and another game changed too** | Themes are shared. Choose **New Theme** in [Theme & Branding](#8-theme--branding) to brand one game on its own. |

Need something that isn't covered here? Contact your LiveLike team.
