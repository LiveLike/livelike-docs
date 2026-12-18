---
title: Bracket Challenge FAQ
hidden: false
next:
  pages:
    - slug: bracket-challenge-cms-guide
      title: Bracket Challenge CMS Guide
      type: basic
    - slug: bracket-challenge-setup
      title: Set Up a Bracket
      type: basic
    - slug: bracket-challenge-control-panel
      title: 'Run Your Bracket: Control Panel'
      type: basic
---
**Bracket Challenge guide:** [Overview](https://docs.livelike.com/docs/bracket-challenge-cms-guide) · [Set up](https://docs.livelike.com/docs/bracket-challenge-setup) · [Run results](https://docs.livelike.com/docs/bracket-challenge-control-panel) · **FAQ**

Answers to the questions brands ask most about Bracket Challenge. For step by step help, see [Set Up a Bracket](https://docs.livelike.com/docs/bracket-challenge-setup) and [Run Your Bracket](https://docs.livelike.com/docs/bracket-challenge-control-panel).

**Jump to:** [Setting up](#setting-up) · [Branding](#branding) · [Fans and entries](#fans-and-entries) · [Points and results](#points-and-results) · [Errors](#errors)

## Setting up

**Can I run a bracket for a sport other than soccer?**
Yes. Keep **Soccer** selected in **[Tournament setup](https://docs.livelike.com/docs/bracket-challenge-setup#3-tournament-setup)**, upload your teams by CSV and enter results in the [control panel](https://docs.livelike.com/docs/bracket-challenge-control-panel). The bracket works the same way for any sport. Automatic results need a data feed for that sport, so ask your LiveLike team.

**How many teams can a bracket have?**
A knockout can start at the Round of 32, so it holds up to 32 teams. With a group stage in front, you can have more teams in total, as long as the teams that qualify fit the first knockout round. Bigger knockouts, such as a Round of 64, aren't available in the CMS today.

**Can I run a 48 team tournament with 12 groups and a Round of 32?**
Yes. Choose **Group + Knockout (FIFA World Cup)** in [Tournament format](https://docs.livelike.com/docs/bracket-challenge-setup#48-team-world-cup-format). In this format the 8 best third placed teams also reach the Round of 32, and which match each of them plays depends on which groups they come from. That's why it has its own set of rules rather than the standard group setup. Ask your LiveLike team to set it up with you.

**How does a group stage work for fans?**
Fans first pick which teams finish 1st and 2nd (or however many qualify) in each group. Once they've done every group, the knockout opens and they pick the rest of the bracket. You set the groups in **[Tournament format](https://docs.livelike.com/docs/bracket-challenge-setup#5-tournament-format)**, place teams in **[Team assignment](https://docs.livelike.com/docs/bracket-challenge-setup#8-team-assignment)**, and set who plays who in **[Seeding configuration](https://docs.livelike.com/docs/bracket-challenge-setup#6-seeding-configuration)**. After picks lock, you lock each group's qualifiers in the [control panel](https://docs.livelike.com/docs/bracket-challenge-control-panel). See [Group stage results](https://docs.livelike.com/docs/bracket-challenge-control-panel#group-stage-results).

**Some teams skip the first round. How do I add byes?**
Add a placeholder team for each bye in your teams CSV, for example `Bye - pick Team A` with the code `BYE`. Put Team A against its placeholder in **[Seeding configuration](https://docs.livelike.com/docs/bracket-challenge-setup#6-seeding-configuration)**. Once picks lock, publish that match with Team A as the winner.

**My number of teams doesn't fit the bracket.**
Start at the next size up and fill the gaps with byes. For example, for 12 teams, start at the Round of 16 and add 4 byes.

**Which tournament formats are supported?**
**Single Elimination / Knockout**, **Group + Knockout (MLS Leagues Cup)** for any tournament with groups, and **Group + Knockout (FIFA World Cup)** for the 48 team World Cup format. See [Tournament format](https://docs.livelike.com/docs/bracket-challenge-setup#5-tournament-format).

**Can I add a wild card or play-in round?**
Not as a built-in format today. If a few teams skip the first round, you can use byes. For anything else, talk to your LiveLike team.

**How do I change the teams after setting up?**
Use **[Manage Teams](https://docs.livelike.com/docs/bracket-challenge-setup#3-tournament-setup)** in **[Tournament setup](https://docs.livelike.com/docs/bracket-challenge-setup#3-tournament-setup)** to add or change a team and keep your setup, then save the later steps again. Uploading a new teams CSV resets the tournament format and seeding.

**How do I add the game to my website?**
Click the **⋯** menu next to the game and choose **Documentation**. You'll get an embed code to copy, plus a link to the developer guide. Your web team adds the code to the page and passes in the signed-in fan's details. See [Add the game to your site or app](https://docs.livelike.com/docs/bracket-challenge-cms-guide#add-the-game-to-your-site-or-app).

**Can I copy a bracket for a new tournament?**
There's no copy option in the menu today, so you create a new game. To save time, keep your files and reuse them: the teams CSV, the logos file, the theme file from **Download Theme**, and your text from **Export CSV** in **[Game copies](https://docs.livelike.com/docs/bracket-challenge-setup#10-game-copies)**.

**Can I set up a bracket without the CMS?**
If LiveLike Genie is turned on for your account, its Arcade agent can create and set up a bracket for you. Ask your LiveLike team about access.

**What should I set as the end date?**
Just before the first match kicks off. Picks lock at the end date, and the [control panel](https://docs.livelike.com/docs/bracket-challenge-control-panel) opens so you can enter results.

## Branding

**Can I type in our hex codes?**
Yes. Click the colour swatch next to any colour field and type your hex code in the box under the colour picker.

**Is there a quick way to apply our brand colours everywhere?**
Yes. Click **Download Theme** in **[Theming & branding](https://docs.livelike.com/docs/bracket-challenge-setup#12-theming--branding)**, use find and replace in the file to swap the default colours for your brand hex codes, then choose **Upload Theme** and upload it. Keep the file and reuse it for every new game.

**Can I change the layout?**
Not in the CMS. The CMS gives you the stock design, where you can change colours, logos, images, fonts and text. For a different layout or a fully custom look, your developers can build their own design by extending the game's components. Ask your LiveLike team to help you get started.

**I changed the theme and another game changed too. Why?**
Themes are shared. Every game that uses a theme shows your changes to it. To brand one game on its own, choose **New Theme** in [Theming & branding](https://docs.livelike.com/docs/bracket-challenge-setup#12-theming--branding).

**Where do the brand and sponsor logos show?**
Add them in **[Theming & branding](https://docs.livelike.com/docs/bracket-challenge-setup#12-theming--branding)**. In the bracket, your brand logo sits above the champion, and the sponsor logo shows on both sides of the header and under the brand logo. Use a square PNG or JPG, at least 60 x 60 pixels and up to 1 MB.

**What size should logos be?**
At least 60 x 60 pixels, PNG or JPG, up to 1 MB. Team logos are added by image link in the **[Media library](https://docs.livelike.com/docs/bracket-challenge-setup#4-media-library)**.

## Fans and entries

**How do I see how many fans have entered?**
Fans appear on the linked leaderboard with 0 points as soon as they submit, so you can see entries while picks are open. To count entries in your own analytics, use the `game_completed` event from [Bracket Challenge Events](https://docs.livelike.com/docs/bracket-challenge-events). It's sent each time a fan submits, and `is_edit` is true when they change a bracket they already sent.

**Why does everyone show rank "-" on the leaderboard?**
Ranks appear once the first result is published. Until then, everyone has 0 points.

**Do fans have to fill in every match?**
Yes. Fans need to make every pick, and answer the tie breaker if you added one, before they can submit.

**Do fans need to sign in?**
Each fan's bracket is saved to the profile your site passes in. If fans play without signing in, their bracket is tied to that browser, so it's lost if they clear it or switch devices. If you're giving prizes, ask fans to sign in.

**Can fans change their bracket after submitting?**
Yes, until picks lock, if **Allow edit before lock** is on in **[Bracket settings](https://docs.livelike.com/docs/bracket-challenge-setup#13-bracket-settings)**. After the end date, no one can change their picks.

**What happens if a fan comes in after picks lock?**
They can't make picks. They see the bracket with results as they come in.

**Can we show the bracket inside our app?**
Yes. The game can run in an iOS or Android web view. Pass the fan's access token so their bracket is saved to their profile. See the [Technical Integration Guide](https://docs.livelike.com/docs/arcade#bracket-challenge) and [Native Share & Download Interface Integration](https://docs.livelike.com/docs/native-share-and-download-interface-integration-ios-android-react-native).

## Points and results

**How do fans earn points?**
Fans earn the points you set for a round each time a team they picked wins its match in that round. They also earn the tie breaker points if their answer is right. Turn on **[How do points work](https://docs.livelike.com/docs/bracket-challenge-setup#10-game-copies)** in **[Game copies](https://docs.livelike.com/docs/bracket-challenge-setup#10-game-copies)** to explain this to fans.

**How are fans ranked if they finish on the same points?**
The tie breaker question gives extra points to fans who get it right, which separates many of them. If fans are still level after that, ask your LiveLike team how your leaderboard orders them.

**How do we find our winners?**
The leaderboard ranks fans by points. Ask your LiveLike team if you need a list of your top fans for prizes.

**When do fans get their points?**
When you publish a knockout result and click **Confirm & Distribute**, or lock a group's qualifiers, in the [control panel](https://docs.livelike.com/docs/bracket-challenge-control-panel). If your bracket uses a data feed with **Auto-distribute** on, points can go out automatically.

**Why is the control panel locked?**
Picks are still open. It unlocks after the end date in **[Game settings](https://docs.livelike.com/docs/bracket-challenge-setup#2-game-settings)**.

**Why is the next round locked?**
Publish every match in the current round first. In a group bracket, the knockout stays locked until every group's qualifiers are locked.

**I published the wrong score. What do I do?**
Click **Revert Points** on that match, edit the score and publish it again.

**A match ended in a draw. How do I enter it?**
Enter the score, then pick the team that went through from the list that appears.

**Can results be entered automatically?**
Only if your bracket uses a data feed that's set up for it. You'll then see **AI Resolution** and **Auto-distribute** in the [control panel](https://docs.livelike.com/docs/bracket-challenge-control-panel). Not every sport or tournament has a feed, so ask your LiveLike team what's available for yours. Without a feed, you enter results by hand.

**Fans aren't getting points.**
Check that **Enable Rewards & Leaderboard** is on, a reward item and leaderboard are linked in **[Rewards & social](https://docs.livelike.com/docs/bracket-challenge-setup#11-rewards--social)**, and you clicked **Confirm & Distribute** for each match.

## Errors

| What you see                                   | What to do                                                                                     |
| :--------------------------------------------- | :--------------------------------------------------------------------------------------------- |
| **"Failed to save" on Rewards & social**       | Link a leaderboard under **Link Existing Leaderboards**. It's required when rewards are on.     |
| **"Control panel is locked"**                  | Picks are still open. Wait until the end date passes.                                           |
| **"Distribute all ... points first"**          | Publish every match in the current round before the next round.                                 |
| **Team logos don't show**                      | Use the logos file downloaded from **[Media library](https://docs.livelike.com/docs/bracket-challenge-setup#4-media-library)** and only change the `url` column. Check each link opens an image. |
| **"End date and time cannot be in the past"**  | Pick an end date and time later than now, in UTC.                                               |
| **"Total teams across groups (48) exceeds available teams"** | The World Cup format needs 48 teams. Upload all of them in [Tournament setup](https://docs.livelike.com/docs/bracket-challenge-setup#3-tournament-setup) first. |
| **"Knockout Phase Locked"**                    | Lock the qualifiers for every group on the **Group Phase** tab first.                           |
| **Seeding is empty after a change**            | Changing the format, rounds, groups or teams CSV resets seeding. Set the first round again.      |
