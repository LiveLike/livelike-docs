---
title: Set Up a Bracket
hidden: false
next:
  pages:
    - slug: bracket-challenge-control-panel
      title: 'Run Your Bracket: Control Panel'
      type: basic
    - slug: bracket-challenge-faq
      title: Bracket Challenge FAQ
      type: basic
---
**Bracket Challenge guide:** [Overview](https://docs.livelike.com/docs/bracket-challenge-cms-guide) · **Set up** · [Run results](https://docs.livelike.com/docs/bracket-challenge-control-panel) · [FAQ](https://docs.livelike.com/docs/bracket-challenge-faq)

This page walks you through setting up a Bracket Challenge in the Arcade CMS, one step at a time. For an overview of how a bracket runs, see the [Bracket Challenge CMS Guide](https://docs.livelike.com/docs/bracket-challenge-cms-guide).

## Start a new bracket

1. In the [Arcade CMS](https://arcade-cms.livelikecdn.com/), go to **Prediction** > **Bracket Challenge**.
2. Click **Create New**, type a name for your game and click **Create**.
3. Work through the steps below. Click **Next Step** to save each step and move on.

Good to know:

* You can come back and edit any step later. Click a step in the list on the left to jump to it.
* Hover over the **?** next to any field for a quick explanation.
* Your game stays a **Draft** until you publish it in [step 15](#15-publish), so you can take your time.

> 👍 Quick start: the shortest path to a working knockout bracket
>
> 1. **[Game settings](#2-game-settings)** - set when picks open and lock.
> 2. **[Tournament setup](#3-tournament-setup)** - choose **CSV Upload** and upload your teams (see the [sample file](#sample-teams-file) below).
> 3. **[Media library](#4-media-library)** - download the logos file, add a logo link for each team and upload it.
> 4. **[Tournament format](#5-tournament-format)** - choose **Single Elimination / Knockout** and turn on your rounds.
> 5. **[Seeding configuration](#6-seeding-configuration)** - pick the first round matches, or click **Auto-fill**.
> 6. **[Rewards & social](#11-rewards--social)** - set points per round, then pick a reward item and a leaderboard.
> 7. **[Publish](#15-publish)** - choose **Publish Now** and click **Finish**.
>
> Every other step is optional or comes with defaults, so you can click **Next Step** past it and come back later.

| Step (click to jump)          | What you set                                      | Required?                       |
| :---------------------------- | :------------------------------------------------ | :------------------------------ |
| [1. Welcome](#1-welcome) | Sign up form, welcome screen and how to play      | Optional                        |
| [2. Game settings](#2-game-settings) | When picks open and lock                          | Yes                             |
| [3. Tournament setup](#3-tournament-setup) | Your teams                                        | Yes                             |
| [4. Media library](#4-media-library) | Team logos                                        | Yes                             |
| [5. Tournament format](#5-tournament-format) | Knockout or groups, and which rounds              | Yes                             |
| [6. Seeding configuration](#6-seeding-configuration) | Who plays who in the first round                  | Yes                             |
| [7. Tie breaker](#7-tie-breaker) | A question to separate fans on the same points    | Optional                        |
| [8. Team assignment](#8-team-assignment) | Teams in each group                               | Only for Group + Knockout       |
| [9. Schedule matches](#9-schedule-matches) | Round names and dates                             | Optional                        |
| [10. Game copies](#10-game-copies) | All the text fans see                             | Optional (defaults provided)    |
| [11. Rewards & social](#11-rewards--social) | Points, leaderboard and sharing                   | Yes, if you want points         |
| [12. Theming & branding](#12-theming--branding) | Logos, fonts and colours                          | Optional (default theme)        |
| [13. Bracket settings](#13-bracket-settings) | How the bracket looks and behaves                 | Optional (defaults provided)    |
| [14. Localization](#14-localization) | Other languages                                   | Optional                        |
| [15. Publish](#15-publish) | Go live or save a draft                           | Yes                             |

Running a group stage? Do the same steps, plus the group parts of [step 5](#5-tournament-format), [step 6](#6-seeding-configuration) and [step 8](#8-team-assignment).

### Sample teams file

Copy this into a text editor, save it as `teams.csv` and swap in your own teams. The first line must stay exactly as it is.

```csv
TEAM_ID,TEAM_NAME,TEAM_SHORT_NAME,TEAM_CODE,COUNTRY_ID,COUNTRY_NAME
T01,Northside FC,Northside,NOR,,
T02,Riverside United,Riverside,RIV,,
T03,Harbour City,Harbour,HAR,,
T04,Lakeview Rovers,Lakeview,LAK,,
T05,Hillcrest Athletic,Hillcrest,HIL,,
T06,Eastport Town,Eastport,EAS,,
T07,Westfield Wanderers,Westfield,WES,,
T08,Southbay FC,Southbay,SOU,,
```

### Sample logos file

You don't need to type this one. In [step 4](#4-media-library), **Download team logos template** gives you a file that already lists your teams, and you only fill in the `url` column. It looks like this:

```csv
id,name,short_name,code,url
T_T01,Northside FC,Northside,NOR,https://example.com/logos/northside.png
T_T02,Riverside United,Riverside,RIV,https://example.com/logos/riverside.png
```

## 1. Welcome

Choose what fans see before they start their bracket. Turn on **Skip this step** if you don't need any of these screens.

**Option A: Sign up form.** Ask fans for their details before they play.

1. Turn on **Sign Up Form**.
2. Add a **Form Title** and **Form Description**.
3. Under **Form Fields**, add a field for each detail you want. Give each one a name, pick a type (**Text Input**, **Email**, **Phone**, **Number** or **Date**) and tick **Required** if fans must fill it in. Click **+ Add Field** for more.
4. Set the **Button Text** and an optional **Copyright Text**.

**Option B: Welcome screen.** Show a simple intro instead. This option appears when the sign up form is off.

1. Turn on **Welcome Screen**.
2. Add a **Welcome Title** and a **Start Button Label** (for example "Start Playing").
3. Add a short **Information Text**, and a **Terms & Conditions** line and **URL** if needed.

**How to play screen.** Turn on **Information & Rules Screen** to add a "How to play" screen. Add a **Title** and a **Description** (you can use bold, italics, lists and links), plus a terms link and its label if needed.

<Image align="center" width="600px" src="https://files.readme.io/717b55da289ee276321886d43ec03bef979c3f31d133dc49eaf7a689369cec13-bc-01-welcome.jpg" />

[↑ Back to all steps](#start-a-new-bracket)

## 2. Game settings

Set when fans can play. Both times are in UTC, and the summary next to each field shows the same time in your local timezone.

* **Start date time (UTC)** - when picks open. Before this, fans see a countdown.
* **End date time (UTC)** - when picks lock. After this, fans can't make or change picks, and your [control panel](https://docs.livelike.com/docs/bracket-challenge-control-panel) opens so you can enter results.

Tip: set the end date to just before the first match kicks off. The end date can't be in the past.

<Image align="center" width="600px" src="https://files.readme.io/599be38db61093c2a5be72555fa079e5afc86ef95e884b102889e050345dd3ad-bc-02-game-settings.jpg" />

[↑ Back to all steps](#start-a-new-bracket)

## 3. Tournament setup

Add the teams in your tournament.

**Sport.** **Soccer** is the only sport in the list today. For any other sport, such as college football or basketball, keep **Soccer** selected and upload your teams by CSV. The bracket works the same way. Then check the text in [Game copies](#10-game-copies) reads right for your sport.

**Data source.** Choose where your teams come from:

* **Data Feed** - choose a data feed connected to your application, then the tournament and the teams (1, 5 or all). With a feed, results can also come in automatically. Ask your LiveLike team which feeds are set up for you.
* **CSV Upload** - works for any sport or event.

**To upload your teams by CSV:**

1. Click **Download teams template**.
2. Add one row per team. Fill in `TEAM_ID` (any unique ID, such as `T01`), `TEAM_NAME`, and at least one of `TEAM_SHORT_NAME` or `TEAM_CODE` (a short code such as `NOR`). `COUNTRY_ID` and `COUNTRY_NAME` are optional.
3. Save it as a .csv file and click **Browse file** to upload it.
4. Check your teams in the **Preview** table.

**Manage Teams.** Turn this on to add a team by hand (name, short name and code) without uploading a new file.

<Image align="center" width="600px" src="https://files.readme.io/3d83666f65c35c957f2493e7454d305f666f205d18d4626381c4380f0a987322-bc-03-tournament-setup.jpg" />

**Add byes.** If some teams skip the first round, add a placeholder team for each bye in your CSV, for example `Bye - pick Team A` with the code `BYE`. In [step 6](#6-seeding-configuration), put Team A against its placeholder. Fans pick the real team, and once picks lock you publish a result where the real team wins, so it moves into the next round.

> 📘 Changing teams later
>
> Changing the data source or the tournament, or adding and removing teams in the CSV, means you'll need to set up the tournament format, seeding and team assignment again. Changes made in **Manage Teams** keep your setup, but you'll need to save the later steps again.

[↑ Back to all steps](#start-a-new-bracket)

## 4. Media library

Add a logo for every team.

1. Click **Download team logos template**. It already lists your teams.
2. Add an image link for each team in the `url` column. Use a public link that ends in an image (for example `.png` or `.jpg`).
3. Click **Browse file**, upload the file and check the logos in the table.

Only fill in the `url` column. Keep the other columns exactly as they are in the downloaded file, so each logo matches its team. To change one team's logo later, use the **⋯** menu next to it and choose **Edit**.

<Image align="center" width="600px" src="https://files.readme.io/3fc562aefad8a5d5b0fc09b7c35886e0b4e831bf9326489529b9008353c894e0-bc-04-media-library.jpg" />

[↑ Back to all steps](#start-a-new-bracket)

## 5. Tournament format

Choose how your tournament is played. Under **Select Format** you'll see these options:

| Option in the CMS | Use it for |
| :---------------- | :--------- |
| **Single Elimination / Knockout** | A straight knockout, from the first round to the final. |
| **Group + Knockout (MLS Leagues Cup)** | A group stage with groups you set up yourself, followed by knockout rounds. Use this for any tournament with groups, whatever the competition. |
| **Group + Knockout (FIFA World Cup)** | The 48 team World Cup format only. See [48 team World Cup format](#48-team-world-cup-format) below. |

The names in brackets show which tournament each group format was first built for. They work for other competitions with the same structure.

In both group formats, fans first pick which teams finish 1st and 2nd (and so on) in each group, then fill in the knockout rounds.

Then turn on the knockout rounds you need: **Round of 32**, **Round of 16**, **Quarter Final**, **Semi Final**, **Final** and **3rd Place**.

**Setting up your groups (Group + Knockout (MLS Leagues Cup) only):**

1. Click **+ Add Group** for each group.
2. For each group, set the **Group Name** (for example "Group A"), the **No of Teams** in it and how many **Qualifying Teams** go through to the knockout.
3. Turn on the knockout rounds that follow the groups. The number of qualifying teams across all groups should fill your first knockout round. For example, 2 groups with 2 qualifiers each fill a Semi Final.
4. To remove a group, click the bin icon next to it.

<Image align="center" width="600px" src="https://files.readme.io/524b7ba547756e4cb7236da78aad7626280b8179be7fa28a77e8f9e3514f0e1c-bc-05g-group-format.jpg" />


| Number of teams in the knockout | Start at        |
| :------------------------------ | :-------------- |
| 32                              | Round of 32     |
| 16                              | Round of 16     |
| 8                               | Quarter Final   |
| 4                               | Semi Final      |

The biggest knockout starts at the Round of 32, so it holds up to 32 teams. If your number of teams doesn't fill the first round (for example 12 teams), start at the next size up and use byes (see [step 3](#3-tournament-setup)).

<Image align="center" width="600px" src="https://files.readme.io/1cd206279772e52fd81c28561a9f6f6b11c236736471d27ba749752c969d23a9-bc-05-tournament-format.jpg" />

> 📘 Good to know
>
> The Final and the 3rd Place match each need at least one round before them. Turning a round on or off, adding or removing a group, or changing how many teams qualify resets your seeding. Changing the format itself resets both your seeding and your team assignment.

### 48 team World Cup format

Choose **Group + Knockout (FIFA World Cup)** for a 48 team tournament with 12 groups of 4. The top 2 in each group and the 8 best third placed teams go through to a Round of 32. Which Round of 32 match each third placed team plays in depends on which groups they come from, and this format follows those rules for you.

* Upload all 48 teams in [step 3](#3-tournament-setup) first. With fewer teams you'll see "Total teams across groups (48) exceeds available teams".
* The 12 groups (Group A to Group L, 4 teams each) and every round from the Round of 32 to the Final and 3rd Place are set for you and can't be changed.
* Place the teams into their groups in [step 8](#8-team-assignment).

Talk to your LiveLike team before you go live with this format, so they can check your setup.

[↑ Back to all steps](#start-a-new-bracket)

## 6. Seeding configuration

Set up the first round of matches.

1. For each first round match (for example QF-1), pick the two teams from the lists. Or click **Auto-fill** to place your teams at random.
2. Check the later rounds. They fill in for you. For example, the first semi final is played by the winners of QF-1 and QF-2, and the 3rd Place match by the two semi final losers.

<Image align="center" width="600px" src="https://files.readme.io/4aed93db23b733aac740e3eb9098dbfaf02dd1e24f03942c2cc36eb7f89f8864-bc-06a-seeding.jpg" />

Click **Seeding preview** (the eye icon) to see the full bracket, and **Back to editor** to make changes.

<Image align="center" width="600px" src="https://files.readme.io/c4f8239687782bdabf8e5b8c8363881766a88cf6b9a219b4136724376559df80-bc-06b-seeding-preview.jpg" />

**For Group + Knockout**, the first knockout round is filled from the groups instead of by team:

1. For each match, pick a **Group** and a **Position** for both sides. For example, SF-1 could be Group A Position 1 against Group B Position 2, and SF-2 Group B Position 1 against Group A Position 2.
2. Pick the matches that feed the later rounds. For example, set the Final to **SF-1 Winner** against **SF-2 Winner**, and the 3rd Place match to **SF-1 Loser** against **SF-2 Loser**. Unlike a knockout bracket, these don't fill in for you.

<Image align="center" width="600px" src="https://files.readme.io/a54f3cfe188de07c7968a5c515d10d837d9ff33b5be59c22018b7ecfa0d7b440-bc-06g-group-seeding.jpg" />

[↑ Back to all steps](#start-a-new-bracket)

## 7. Tie breaker

A tie breaker gives fans one more way to earn points, which helps separate fans who finish on the same score.

1. Turn on **Enable Tie Breaker Question**.
2. Write a question that has a number for an answer, such as "How many goals will be scored in the final?".
3. Keep **Tie Breaker Answer Type** as **Input Field**. Fans type a number.
4. Click **Add New Question** if you want more than one.

Fans must answer the tie breaker before they can submit their bracket. You enter the correct answer in the [control panel](https://docs.livelike.com/docs/bracket-challenge-control-panel) once it's known, and fans who got it right earn the tie breaker points you set in [step 11](#11-rewards--social).

<Image align="center" width="600px" src="https://files.readme.io/9ef5b078b2af3a58d5839ff826c1dd6bc22c32f0f2875a2720dcafb26497b4aa-bc-07-tie-breaker.jpg" />

[↑ Back to all steps](#start-a-new-bracket)

## 8. Team assignment

This step is only for **Group + Knockout**. For **Single Elimination / Knockout**, there's nothing to do, because teams are placed in [step 6](#6-seeding-configuration). Click **Next Step** to move on.

To place teams into groups:

1. Click **Search for teams** under a group.
2. Tick each team that plays in that group. The counter (for example "4 / 4 teams selected") shows when the group is full. Teams already in another group are greyed out.
3. Press **Esc** or click outside the list to close it. To take a team out, click the **×** on its tag.
4. Repeat for every group, then click **Next Step**.

<Image align="center" width="600px" src="https://files.readme.io/31f3b9a9ae2b5c27d493b2461e6ecf7fda0c9a9101fc6b00bc0c391a491b5bef-bc-08g-team-assignment.jpg" />

Fans then pick the teams they think will go through from each group, in order (1st, 2nd and so on), before the knockout opens for them.

<Image align="center" width="400px" src="https://files.readme.io/ae90ebb8116c612bca3b03f1b0bcbf898284680b89c1d691c464593c35bc3a00-bc-fan-group-picks.jpg" />

[↑ Back to all steps](#start-a-new-bracket)

## 9. Schedule matches

Set how each round is named in the game.

* **Custom Label** - the round name fans see, for example "Quarter Finals".
* **Set Subtext** - a short line under the round name, such as its dates (for example "Jan 10 - 11").

<Image align="center" width="600px" src="https://files.readme.io/3ea56f30b9c55aed21bb3d5eb08b01f2d4405a38525a6e68185a772de2fc3ea6-bc-09-schedule-matches.jpg" />

[↑ Back to all steps](#start-a-new-bracket)

## 10. Game copies

Write the text fans see throughout the game. Every field comes with a default, so you only need to change what you want. The phone preview updates as you type.

| Tab                    | What it covers                                                                                                                                        |
| :--------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **States**             | The header and message for each stage: **Pre-Launch**, **Open**, **Closed**, **Group Picks**, **Phase 1 Submitted**, **Locked**, **Results** and **Completed** |
| **Popups**             | Popups such as the result summary (total score and correct picks)                                                                                     |
| **Tiebreaker**         | The tie breaker button, popup and result messages                                                                                                     |
| **Knockout**           | The submit and update buttons, round names, and labels such as "Champion" and "Awaiting results"                                                      |
| **Primary Header**     | The tabs and links at the top of the game                                                                                                             |
| **Others**             | Countdowns, leaderboard labels, empty states and other small text                                                                                     |
| **Snackbars**          | Short messages, such as when a fan tries to submit an unfinished bracket                                                                              |
| **Error Screen**       | What fans see if they go offline or something doesn't load                                                                                            |
| **How do points work** | Turn on a "How do points work?" screen and explain your scoring in your own words                                                                     |

Words in curly braces, such as `{points}` or `{n}`, are filled in for each fan. Keep the braces as they are, or remove the word to leave it out. Use **Export CSV** and **Import CSV** to edit all the text in one file.

<Image align="center" width="600px" src="https://files.readme.io/f9198b615dc3be7375bfd57a13bb059a2a6a23a46c06f45430d8c3680025b8e4-bc-10-game-copies.jpg" />

Tip: turn on **How do points work** and list your points per round. It's the question fans ask most.

[↑ Back to all steps](#start-a-new-bracket)

## 11. Rewards & social

**Points and leaderboard**

1. Turn on **Enable Rewards & Leaderboard**.
2. Under **Points per Rounds**, set the points for each correct pick in each round. Make later rounds worth more, for example 20 for a quarter final, 40 for a semi final and 80 for the final.
3. Set **Points for Tie Breaker Questions**.
4. Set a **Points Label**, which is how points are named in the game (for example "pts").
5. Under **Select Reward Items**, pick up to 2 reward items to collect points in.
6. Under **Link Existing Leaderboards**, pick the leaderboard for each reward item. Points are added to it when you give out points for a result.

**Group stage points (Group + Knockout only).** You'll also see:

* **Points per Correct Team Selection** - points for each team a fan picked that goes through from its group.
* **Points per Correct Rank Prediction** - points for each team a fan placed in the right position in its group.

> 🚧 Link a leaderboard
>
> Linking a leaderboard is required when rewards are on. If you click **Next Step** without one, you'll see "Failed to save".

Fans are added to the leaderboard with 0 points as soon as they submit their bracket, so you can see who has entered while picks are still open. Ranks show as "-" until the first result is published.

<Image align="center" width="600px" src="https://files.readme.io/dd44ff6246d2fe679409e32a4f5cad26144ed1284291eea2137106750293a778-bc-11a-rewards.jpg" />

**Social sharing**

* **Allow share image** - let fans share an image of their bracket.
* **Share message** - the message used before a fan submits their bracket.
* **Submitted Share Message** - the message used after they submit. `{winner_team}` is replaced with the team the fan picked to win.
* **Deeplink** - where the shared link takes people, such as your game page.
* **Include Image URL?** - creates a link with a preview image. The deeplink sits inside that preview page. Leave it on so the link shows a preview on every platform.
* **Subdomain** - your own name for share links, for example `myteam.livelike.games`.

<Image align="center" width="600px" src="https://files.readme.io/677a844ff7179d72cea8d0743f154fcfc5b2bb50b84f2647c19895ebb6573003-bc-11b-social.jpg" />

> 📘 Good to know
>
> Reward items and leaderboards are set up for your application in the LiveLike CMS. If you don't see the one you need, ask your LiveLike team.

[↑ Back to all steps](#start-a-new-bracket)

## 12. Theming & branding

Make the game match your brand. A preview shows your changes as you make them.

**Brand & Theme Name**

* **Theme** - use an existing theme, create a new one or upload a theme file.

> 🚧 Themes are shared
>
> A theme can be used by more than one game in your application. Any change you make to an existing theme, including its logos, shows in every game that uses it. To brand one game on its own, choose **New Theme** first.

* **Brand logo** and **Sponsor logo** - at least 60 x 60 pixels, PNG or JPG, up to 1 MB. A square logo works best. In the bracket, your brand logo sits above the champion, and the sponsor logo shows on both sides of the header and under the brand logo.
* **Game logo** - show the game name as text or upload a logo image.
* **Fonts** - a primary and secondary font (woff, ttf or otf).
* **Background** - turn on a global background for every screen.

<Image align="center" width="600px" src="https://files.readme.io/0902708772c4f9d0ac70eb5853d9bf88a657d8f985ef08a2b59a592030a79527-bc-12a-theme-brand-logos.jpg" />

Here's how the two logos look in the bracket. This example uses placeholder logos, so swap in your own.

<Image align="center" width="720px" src="https://files.readme.io/3b99bd5ad446ed7dd4fc568708ead94912e3dcc06fa2b79976d0b8523ae8ce39-bc-fan-bracket-branded.jpg" />

**Screen by screen**

Each tab styles one part of the game: Header, Welcome, Groups, Teams, Awaiting Results, Results Published, Popups, Knockout, Tiebreaker, Candidate Picker, Leaderboard, How to play, Settings, Share, Snackbar, Error and Loading.

<Image align="center" width="600px" src="https://files.readme.io/08910c667f140eb104fd4dfe0753f61413f73b4d2b4b4c90481e8f0f3d6e284d-bc-12b-theme-welcome.jpg" />

On **Knockout**, you set the colours of the bracket itself: the round tabs, match cards, picked teams before and after submitting, correct and incorrect picks, teams that didn't qualify and the **Submit Bracket** button.

<Image align="center" width="600px" src="https://files.readme.io/c32e36a43745f62e2e2e051bb21ae8ab03c99eafc38a90dc336a71e6c3c8e152-bc-12c-theme-knockout.jpg" />

**Use your brand colours**

* **One colour at a time** - click the colour swatch next to a field, then type your hex code (for example `#0B3D2E`) in the box under the colour picker.
* **All colours at once** - this is the fastest way:
  1. Click **Download Theme**. You get a file with every colour in the game.
  2. Open it in any text editor and use find and replace to swap the default colours for your brand hex codes.
  3. Choose **Upload Theme**, click **Browse file** and upload the file. Every screen updates.
  4. Fine tune single fields if you need to.

Tip: once a theme looks right, keep the file. You can upload it to every new game, so you only set your colours once.

> 📘 This is the stock design
>
> In the CMS you can change colours, logos, images, fonts and text, but the layout stays the same. That's the ready-made Bracket Challenge design. If you want a different layout or a fully custom look, your developers can build their own design by extending the game's components. Ask your LiveLike team to help you get started.

[↑ Back to all steps](#start-a-new-bracket)

## 13. Bracket settings

| Setting                           | What it does                                                                                           | Default |
| :-------------------------------- | :----------------------------------------------------------------------------------------------------- | :------ |
| **Show qualifying seeds**         | Shows where each empty slot comes from, such as "QF1 Winner"                                           | On      |
| **Show scores**                   | Shows match scores once results are in                                                                 | On      |
| **Team name format**              | Shows teams by **Code** (for example NOR) or **Short Name**                                            | Code    |
| **Show team logos / flags**       | Shows each team's logo                                                                                 | On      |
| **Allow edit before lock**        | Lets fans change their bracket after submitting, until picks lock                                      | On      |
| **Use compact group picker**      | For small groups, fans rank teams in one compact view                                                  | On      |
| **Enable Auto-Pick magic button** | Adds a button that fills empty picks at random. It's hidden once picks lock and never fills the tie breaker. | Off     |
| **Enable View Schedule**          | After a fan submits, shows a **View Schedule** button that opens your schedule link in a new tab. Add the link in **View Schedule Link**. | Off     |
| **Bracket tree shape**            | **Mirror** (two halves meeting at the final) or **Linear** (left to right)                             | Mirror  |

<Image align="center" width="600px" src="https://files.readme.io/0ebac1fdbd12fb805cd48888d423753da148f41fdd5347010eab4ea1e2a2db03-bc-13-bracket-settings.jpg" />

[↑ Back to all steps](#start-a-new-bracket)

## 14. Localization

Offer the game in more than one language.

* **Configuration** - add languages by code (for example, `en` for English), pick the default, choose whether fans can switch language and set a font for each language.
* **Game Content** - translate the text on each screen. Pick a language and a screen, then type the translations, use **Get AI Translations (Beta)** or upload a CSV. Use **Export** to download the current text.
* **Dynamic Content** - translate team names, by hand, with a CSV or with AI translations.

<Image align="center" width="600px" src="https://files.readme.io/1bce61dc3aca756c06041c04198df792ac60bb4cf4822f85fb8e0d6339a468c0-bc-14-localization.jpg" />

[↑ Back to all steps](#start-a-new-bracket)

## 15. Publish

* **Publish Now** - makes the game live. Fans see the countdown until your start date.
* **Save Draft** - keeps the game as a draft, not live, so you can finish later.

Then click **Finish**.

<Image align="center" width="600px" src="https://files.readme.io/a423600ddfe4929532d7147a07e22c74fee7958dfeb2eb8fcf14127fdf88c471-bc-15-publish.jpg" />

[↑ Back to all steps](#start-a-new-bracket)

## Before you go live

Run through this checklist:

* Use **Preview** from the **⋯** menu and play the whole bracket as a fan would.
* Check the start and end dates in your local time.
* Check every team name and logo.
* Check the first round matchups in the seeding preview.
* Make sure a reward item and a leaderboard are linked, and **[How do points work](#10-game-copies)** explains your scoring.
* Test the share link on your phone.
* Send the embed code to your web team. See [Add the game to your site or app](https://docs.livelike.com/docs/bracket-challenge-cms-guide#add-the-game-to-your-site-or-app).

Next: [Run Your Bracket](https://docs.livelike.com/docs/bracket-challenge-control-panel) once picks lock. Stuck? See the [FAQ](https://docs.livelike.com/docs/bracket-challenge-faq).
