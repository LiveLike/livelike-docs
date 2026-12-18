---
title: Bracket Challenge CMS Guide
hidden: false
---
Bracket Challenge lets fans predict a whole knockout tournament before it starts. They pick a winner for every match, from the first round to the final, and earn points as the real results come in. Later rounds are worth more, so the leaderboard stays open until the last match.

## Find the game

1. Log in to the [Arcade CMS](https://arcade-cms.livelikecdn.com/) and select your organisation and application.
2. Under **Prediction**, select **Bracket Challenge**.

You'll see every Bracket Challenge game in your application, with its status (**Draft** or **Active**), who created it and when it was last updated.

| Option             | What it does                                                                                        |
| :----------------- | :-------------------------------------------------------------------------------------------------- |
| **Create New**     | Name your game and start setting it up. New games are saved as a **Draft** until you publish them. |
| **Game Instances** | See and manage all your games                                                                       |
| **Activity Logs**  | See recent changes made to your games                                                               |
| **What's New**     | Read about the latest updates to the game                                                           |

Click the **⋯** menu next to a game to **Preview**, **Edit**, open the **Control Panel**, **Rename** or **Delete** it. Live games also have **Unpublish Game**.

## Set up your game

Setup takes 15 steps. Click **Next Step** to save each step and move on. You can come back and edit any step later. Hover over the **?** next to any field for a quick explanation.

### 1. Welcome

Choose what fans see before they start their bracket. Turn on **Skip this step** if you don't need any of these screens.

* **Sign Up Form** - ask fans for their details before they play. Add a form title and description, then add fields. Each field has a name, a type (**Text Input**, **Email**, **Phone**, **Number** or **Date**) and a **Required** checkbox. You can also set the button text and a copyright line.
* **Welcome Screen** - shown when the sign up form is off. Add a welcome title, the start button label (for example "Start Playing"), a short description and a link to your terms.
* **Information & Rules Screen** - a "How to play" screen. Add a title and description, plus a terms link and its label if needed.

<Image align="center" width="600px" src="https://files.readme.io/717b55da289ee276321886d43ec03bef979c3f31d133dc49eaf7a689369cec13-bc-01-welcome.jpg" />

### 2. Game settings

* **Start date time (UTC)** - when fans can start making their picks.
* **End date time (UTC)** - when picks lock. Fans can't change their bracket after this time.

The summary next to each field shows the same time in your local timezone. Tip: set the end date to just before the first match kicks off.

<Image align="center" width="600px" src="https://files.readme.io/599be38db61093c2a5be72555fa079e5afc86ef95e884b102889e050345dd3ad-bc-02-game-settings.jpg" />

### 3. Tournament setup

Pick the sport, then choose where your teams come from. **Soccer** is the only sport in the list today. For any other sport, such as college football or basketball, keep **Soccer** selected and upload your teams by CSV. The bracket works the same way.

* **Data Feed** - choose a data feed connected to your application, then the tournament and the teams (1, 5 or all). Ask your LiveLike team which feeds are set up for you.
* **CSV Upload** - works for any sport or event. Click **Download teams template**, add one row per team and upload it. `TEAM_ID` and `TEAM_NAME` are required, along with `TEAM_SHORT_NAME` or `TEAM_CODE`. Check your teams in the **Preview** table.

Turn on **Manage Teams** to add a team by hand (name, short name and code) without uploading a new file.

<Image align="center" width="600px" src="https://files.readme.io/3d83666f65c35c957f2493e7454d305f666f205d18d4626381c4380f0a987322-bc-03-tournament-setup.jpg" />

**Add byes**

If some teams skip the first round, add a placeholder team for each bye in your CSV, for example `Bye - pick Team A` with the code `BYE`. In step 6, put Team A against its placeholder. Fans pick the real team, and once picks lock you publish a result where the real team wins, so it moves into the next round.

> 📘 Good to know
>
> Changing the data source or the tournament, or adding and removing teams in the CSV, means you'll need to set up the tournament format, seeding and team assignment again. Changes made in **Manage Teams** keep your setup, but you'll need to save the later steps again.

### 4. Media library

Add a logo for every team.

1. Click **Download team logos template**. It already lists your teams.
2. Add an image link for each team in the `url` column.
3. Upload the file and check the logos in the table.

Team names in this file must match the names from step 3. To change one team's logo, use the **⋯** menu next to it.

<Image align="center" width="600px" src="https://files.readme.io/3fc562aefad8a5d5b0fc09b7c35886e0b4e831bf9326489529b9008353c894e0-bc-04-media-library.jpg" />

### 5. Tournament format

Choose how your tournament is played.

* **Single Elimination / Knockout** - every match is a knockout, from the first round to the final.
* **Group + Knockout** - a group stage followed by knockout rounds. You set the groups, how many teams are in each and how many qualify. There's also a preset for a 48 team tournament with 12 groups and a Round of 32.

Then turn on the knockout rounds you need: **Round of 32**, **Round of 16**, **Quarter Final**, **Semi Final**, **Final** and **3rd Place**. For example, an 8 team knockout starts at the Quarter Final. The biggest knockout starts at the Round of 32, so it holds up to 32 teams. If your number of teams doesn't fill the first round, use byes (see step 3).

<Image align="center" width="600px" src="https://files.readme.io/1cd206279772e52fd81c28561a9f6f6b11c236736471d27ba749752c969d23a9-bc-05-tournament-format.jpg" />

> 📘 Good to know
>
> The Final and the 3rd Place match each need at least one round before them. Changing the format, the rounds or the groups resets your seeding.

### 6. Seeding configuration

Set up the first round of matches.

* Pick the two teams for each first round match, or click **Auto-fill** to place your teams at random.
* Later rounds fill in for you. For example, the first semi final is played by the winners of QF-1 and QF-2, and the 3rd Place match by the two semi final losers.

<Image align="center" width="600px" src="https://files.readme.io/4aed93db23b733aac740e3eb9098dbfaf02dd1e24f03942c2cc36eb7f89f8864-bc-06a-seeding.jpg" />

Click **Seeding preview** (the eye icon) to see the full bracket, and **Back to editor** to make changes.

<Image align="center" width="600px" src="https://files.readme.io/c4f8239687782bdabf8e5b8c8363881766a88cf6b9a219b4136724376559df80-bc-06b-seeding-preview.jpg" />

### 7. Tie breaker

Turn on **Enable Tie Breaker Question** to separate fans who finish on the same points. Write a question that has a number for an answer, such as "How many goals will be scored in the final?". Fans type their answer when they submit their bracket. Click **Add New Question** to add more than one.

You enter the correct answer in the control panel once it's known.

<Image align="center" width="600px" src="https://files.readme.io/9ef5b078b2af3a58d5839ff826c1dd6bc22c32f0f2875a2720dcafb26497b4aa-bc-07-tie-breaker.jpg" />

### 8. Team assignment

For **Group + Knockout** formats, place your teams into their groups here. For **Single Elimination / Knockout**, there's nothing to do in this step because teams are placed in the seeding step.

### 9. Schedule matches

Set how each round is named in the game.

* **Custom Label** - the round name fans see, for example "Quarter Finals".
* **Set Subtext** - a short line under the round name, such as its dates.

<Image align="center" width="600px" src="https://files.readme.io/3ea56f30b9c55aed21bb3d5eb08b01f2d4405a38525a6e68185a772de2fc3ea6-bc-09-schedule-matches.jpg" />

### 10. Game copies

Write the text fans see throughout the game. Each field comes with a default you can keep or change, and the phone preview updates as you type.

* Use the tabs to find each part of the game: **States**, **Popups**, **Tiebreaker**, **Knockout**, **Primary Header**, **Others**, **Snackbars**, **Error Screen** and **How do points work**.
* On **States**, pick a stage to edit its header and body text: **Pre-Launch**, **Open**, **Locked**, **Results**, **Completed** and more.
* Words in curly braces, such as `{score}`, are filled in for each fan. Keep the braces as they are, or remove the word to leave it out.
* Use **Export CSV** and **Import CSV** to edit all the text in one file.

<Image align="center" width="600px" src="https://files.readme.io/f9198b615dc3be7375bfd57a13bb059a2a6a23a46c06f45430d8c3680025b8e4-bc-10-game-copies.jpg" />

### 11. Rewards & social

Turn on **Enable Rewards & Leaderboard** to award points.

* **Points per round** - set the points for each correct pick, by round. Make later rounds worth more, for example 20 for a quarter final, 40 for a semi final and 80 for the final.
* **Points for Tie Breaker Questions** - points for a correct tie breaker answer.
* **Points Label** - how points are named in the game, for example "pts".
* **Select Reward Items** - choose up to 2 reward items to collect points in.
* **Link Existing Leaderboards** - pick the leaderboard for each reward item. Points are added to it when you distribute results. This is required when rewards are on.

Fans are added to the leaderboard with 0 points as soon as they submit their bracket, so you can see who has entered while picks are still open. Ranks show as "-" until the first result is published.

<Image align="center" width="600px" src="https://files.readme.io/dd44ff6246d2fe679409e32a4f5cad26144ed1284291eea2137106750293a778-bc-11a-rewards.jpg" />

**Social sharing**

* **Allow share image** - let fans share an image of their bracket.
* **Share message** - the message used before a fan submits their bracket.
* **Submitted Share Message** - the message used after they submit. `{winner_team}` is replaced with the team the fan picked to win.
* **Deeplink** - where the shared link takes people.
* **Include Image URL?** - creates a link with a preview image. The deeplink sits inside that preview page.
* **Subdomain** - your own name for share links, for example `myteam.livelike.games`.

<Image align="center" width="600px" src="https://files.readme.io/677a844ff7179d72cea8d0743f154fcfc5b2bb50b84f2647c19895ebb6573003-bc-11b-social.jpg" />

> 📘 Good to know
>
> Reward items and leaderboards are set up for your application in the LiveLike CMS. If you don't see the one you need, ask your LiveLike team.

### 12. Theming & branding

Make the game match your brand.

**Brand & Theme Name**

* **Theme** - use an existing theme, create a new one or upload a theme file. Use **Download Theme** to save it and reuse it in another game.
* **Brand logo** and **Sponsor logo** - at least 60 x 60 pixels, PNG or JPG, up to 1 MB.
* **Game logo** - show the game name as text or upload a logo image.
* **Fonts** - a primary and secondary font (woff, ttf or otf).
* **Background** - turn on a global background for every screen.

<Image align="center" width="600px" src="https://files.readme.io/0aa3af4a0fcfb1a62291310f5c3fe7328edd1b746e2663638f4bbc0882795f0c-bc-12a-theme-brand.jpg" />

**Screen by screen**

Each tab styles one part of the game, with a live preview: Header, Welcome, Groups, Teams, Awaiting Results, Results Published, Popups, Knockout, Tiebreaker, Candidate Picker, Leaderboard, How to play, Settings, Share, Snackbar, Error and Loading.

<Image align="center" width="440px" src="https://files.readme.io/08910c667f140eb104fd4dfe0753f61413f73b4d2b4b4c90481e8f0f3d6e284d-bc-12b-theme-welcome.jpg" />

On **Knockout**, you set the colours of the bracket itself: the round tabs, match cards, picked teams before and after submitting, correct and incorrect picks, teams that didn't qualify and the **Submit Bracket** button.

<Image align="center" width="440px" src="https://files.readme.io/c32e36a43745f62e2e2e051bb21ae8ab03c99eafc38a90dc336a71e6c3c8e152-bc-12c-theme-knockout.jpg" />

**Use your brand colours**

* **One colour at a time** - click the colour swatch next to a field, then type your hex code (for example `#0B3D2E`) in the box under the colour picker.
* **All colours at once** - click **Download Theme** to get a file with every colour in the game. Open it in any text editor and use find and replace to swap the default colours for your brand hex codes. Then choose **Upload Theme** and upload the file. Every screen updates, and you can still fine tune single fields after.

Tip: once a theme looks right, keep the file. You can upload it to every new game so you only set your colours once.

The layout of the game stays the same. You can change colours, images, fonts and text, but not move or resize parts of the game.

### 13. Bracket settings

* **Show qualifying seeds** - show where each empty slot comes from, such as "QF1 Winner".
* **Show scores** - show match scores once results are in.
* **Team name format** - show teams by **Code** or **Short Name**.
* **Show team logos / flags** - show each team's logo.
* **Allow edit before lock** - let fans change their bracket after submitting, until picks lock.
* **Use compact group picker** - for small groups, fans rank teams in one compact view.
* **Enable Auto-Pick magic button** - a button that fills empty picks at random. It's hidden once picks lock, and it never fills the tie breaker.
* **Enable View Schedule** - after a fan submits, show a **View Schedule** button that opens your schedule link in a new tab.
* **Bracket tree shape** - **Mirror** (two halves meeting at the final) or **Linear** (left to right).

<Image align="center" width="600px" src="https://files.readme.io/0ebac1fdbd12fb805cd48888d423753da148f41fdd5347010eab4ea1e2a2db03-bc-13-bracket-settings.jpg" />

### 14. Localization

Offer the game in more than one language.

* **Configuration** - add languages by code (for example, `en` for English), pick the default, choose whether fans can switch language and set a font for each language.
* **Game Content** - translate the text on each screen. Pick a language and a screen, then type the translations, use **Get AI Translations (Beta)** or upload a CSV. Use **Export** to download the current text.
* **Dynamic Content** - translate team names, by hand, with a CSV or with AI translations.

<Image align="center" width="600px" src="https://files.readme.io/1bce61dc3aca756c06041c04198df792ac60bb4cf4822f85fb8e0d6339a468c0-bc-14-localization.jpg" />

### 15. Publish

Choose **Publish Now** to make the game live, or **Save Draft** to finish later. Then click **Finish**.

<Image align="center" width="600px" src="https://files.readme.io/a423600ddfe4929532d7147a07e22c74fee7958dfeb2eb8fcf14127fdf88c471-bc-15-publish.jpg" />

## Run the game in the control panel

Use the control panel to enter results and give fans their points. Open it from the **⋯** menu next to your game and select **Control Panel**.

The control panel unlocks once the end date from step 2 has passed and picks are locked.

<Image align="center" width="600px" src="https://files.readme.io/ed51e1f9e225b72cefebba69962a41f3c5f18743170e05e37286465036236e6d-bc-cp-0-locked.jpg" />

### Enter results

The **Knockout** tab shows your bracket under **Fixtures & Results**. Work through one round at a time:

<Image align="center" width="600px" src="https://files.readme.io/aa471e5a6eb616245e603fde03cd45a7d6c890640364c4f9a9c283d50e3b4278-bc-cp-1-knockout.jpg" />

1. **Enter the score** for both teams in a match and click **Save**. If the score is tied (for example a match won on penalties), pick the winner from the list that appears. The match shows **Awaiting**, and the winner moves into the next round.

<Image align="center" width="400px" src="https://files.readme.io/9aca44990a751b291f535918e28f1de1597fbacc2502328fdd70d359228cd5a1-bc-cp-2-saved.jpg" />

2. **Check the result**, then click **Publish**. Use **Edit** first if anything is wrong.
3. **Confirm** the final score and click **Confirm & Distribute**. Points go to every fan who picked the winner.

<Image align="center" width="340px" src="https://files.readme.io/93b2c1c4917ae61083f0560e03800d3dce7136a99f83091cde196794cec9c4ee-bc-cp-3-publish.jpg" />

4. The match now shows **Done**. To fix a result after this, click **Revert Points**, edit the score and publish it again.

<Image align="center" width="400px" src="https://files.readme.io/65c8d3f9fc9bebfd6aba5b8a391a3a68336f0fb719eb0e9d163c1effdd90d23d-bc-cp-4-done.jpg" />

The next round unlocks once every match in the current round has been published. Until then, its matches show "Distribute all ... points first".

> 📘 Good to know
>
> **Auto-fill** fills the remaining matches with random scores. It's meant for testing, and nothing is saved until you click **Save** on a match.
>
> If your bracket uses a data feed, you may also see **AI Resolution** at the top. It enters results from the feed for you, and **Auto-distribute** then gives fans their points automatically. Ask your LiveLike team if you'd like to use it.

### Enter the tie breaker answer

On the **Tie Breaker** tab, type the correct answer to each tie breaker question once it's known, then click **Save**.

<Image align="center" width="420px" src="https://files.readme.io/3af6d94942309dfd8c6ca8ffa34274d6a1b7ab475f7ca477cd63bc7fcc033043-bc-cp-5-tie-breaker.jpg" />

## After you publish

* Use **Preview** to play the game as a fan would.
* Add the game to your site or app. See the [Technical Integration Guide](https://docs.livelike.com/docs/arcade#bracket-challenge).
* Track how fans play with [Bracket Challenge Events](https://docs.livelike.com/docs/bracket-challenge-events).

## Common questions

| Question                                              | Answer                                                                                                                              |
| :---------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------- |
| **"Failed to save" on Rewards & social**              | Link a leaderboard under **Link Existing Leaderboards**. It's required when rewards are on.                                         |
| **The control panel is locked**                       | Picks are still open. The control panel unlocks after the end date in **Game settings**.                                            |
| **The next round is locked**                          | Publish and distribute every match in the current round first.                                                                      |
| **I published the wrong score**                       | Click **Revert Points** on that match, edit the score and publish it again.                                                         |
| **Fans can't change their bracket**                   | Picks lock at the end date. Before that, fans can only change a submitted bracket if **Allow edit before lock** is on.              |
| **I need to change the teams after setting up**       | Use **Manage Teams** in **Tournament setup** to keep your setup, then save the later steps again. A new teams CSV resets the format and seeding. |
| **How do I see how many fans have entered?**          | Fans appear on the linked leaderboard with 0 points as soon as they submit. To count entries in your own analytics, use the `game_completed` event from [Bracket Challenge Events](https://docs.livelike.com/docs/bracket-challenge-events). It's sent each time a fan submits, and `is_edit` is true when they change a bracket they already sent. |
| **Can I run a bracket for a sport other than soccer?** | Yes. Keep **Soccer** selected, upload your teams by CSV and enter results in the control panel. Automatic results need a data feed for that sport, so ask your LiveLike team. |
| **Some teams skip the first round**                   | Add a bye placeholder team for each one. See **Add byes** in step 3.                                                               |
| **How do I match our brand colours quickly?**          | Type hex codes in the colour picker, or edit the downloaded theme file and upload it. See **Use your brand colours** in step 12.     |
| **A match ended in a draw**                            | Enter the score, then pick the team that went through from the list that appears.                                                   |
| **Can brackets be set up without the CMS?**            | Yes. The Genie Arcade agent can create and set up a bracket for you. Ask your LiveLike team to turn it on.                         |
