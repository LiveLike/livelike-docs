---
title: Bracket Challenge FAQ
hidden: false
---
Answers to the questions brands ask most about Bracket Challenge. For step by step help, see [Set Up a Bracket](https://docs.livelike.com/docs/bracket-challenge-setup) and [Run Your Bracket](https://docs.livelike.com/docs/bracket-challenge-control-panel).

## Setting up

**Can I run a bracket for a sport other than soccer?**
Yes. Keep **Soccer** selected in **Tournament setup**, upload your teams by CSV and enter results in the control panel. The bracket works the same way for any sport. Automatic results need a data feed for that sport, so ask your LiveLike team.

**How many teams can a bracket have?**
A knockout can start at the Round of 32, so it holds up to 32 teams. With a group stage in front, you can have more teams in total, as long as the teams that qualify fit the first knockout round. For bigger brackets, ask your LiveLike team.

**Can I run a 48 team tournament with 12 groups and a Round of 32?**
Yes, there's a separate preset for it. In this format the 8 best third placed teams also reach the Round of 32, and which match each of them plays depends on which groups they come from. That's why it has its own set of rules rather than the standard group setup. Ask your LiveLike team to set it up with you.

**How does a group stage work for fans?**
Fans first pick which teams finish 1st and 2nd (or however many qualify) in each group. Once they've done every group, the knockout opens and they pick the rest of the bracket. You set the groups in **Tournament format**, place teams in **Team assignment**, and set who plays who in **Seeding configuration**.

**Some teams skip the first round. How do I add byes?**
Add a placeholder team for each bye in your teams CSV, for example `Bye - pick Team A` with the code `BYE`. Put Team A against its placeholder in **Seeding configuration**. Once picks lock, publish that match with Team A as the winner.

**My number of teams doesn't fit the bracket.**
Start at the next size up and fill the gaps with byes. For example, for 12 teams, start at the Round of 16 and add 4 byes.

**Which tournament formats are supported?**
**Single Elimination / Knockout** and **Group + Knockout**. For other formats, ask your LiveLike team.

**How do I change the teams after setting up?**
Use **Manage Teams** in **Tournament setup** to add or change a team and keep your setup, then save the later steps again. Uploading a new teams CSV resets the tournament format and seeding.

**How do I add the game to my website?**
Click the **⋯** menu next to the game and choose **Documentation**. You'll get an embed code to copy, plus a link to the developer guide. Your web team adds the code to the page and passes in the signed-in fan's details.

**Can I set up a bracket without the CMS?**
Yes. The Genie Arcade agent can create and set up a bracket for you. Ask your LiveLike team to turn it on.

**What should I set as the end date?**
Just before the first match kicks off. Picks lock at the end date, and the control panel opens so you can enter results.

## Branding

**Can I type in our hex codes?**
Yes. Click the colour swatch next to any colour field and type your hex code in the box under the colour picker.

**Is there a quick way to apply our brand colours everywhere?**
Yes. Click **Download Theme** in **Theming & branding**, use find and replace in the file to swap the default colours for your brand hex codes, then choose **Upload Theme** and upload it. Keep the file and reuse it for every new game.

**Can I change the layout?**
Not in the CMS. The CMS gives you the stock design, where you can change colours, logos, images, fonts and text. For a different layout or a fully custom look, your developers can build their own design by extending the game's components. Ask your LiveLike team to help you get started.

**Where do the brand and sponsor logos show?**
Add them in **Theming & branding**. In the bracket, your brand logo sits above the champion, and the sponsor logo shows on both sides of the header and under the brand logo. Use a square PNG or JPG, at least 60 x 60 pixels and up to 1 MB.

**What size should logos be?**
At least 60 x 60 pixels, PNG or JPG, up to 1 MB. Team logos are added by image link in the **Media library**.

## Fans and entries

**How do I see how many fans have entered?**
Fans appear on the linked leaderboard with 0 points as soon as they submit, so you can see entries while picks are open. To count entries in your own analytics, use the `game_completed` event from [Bracket Challenge Events](https://docs.livelike.com/docs/bracket-challenge-events). It's sent each time a fan submits, and `is_edit` is true when they change a bracket they already sent.

**Why does everyone show rank "-" on the leaderboard?**
Ranks appear once the first result is published. Until then, everyone has 0 points.

**Do fans have to fill in every match?**
Yes. Fans need to pick every match and answer the tie breaker before they can submit.

**Can fans change their bracket after submitting?**
Yes, until picks lock, if **Allow edit before lock** is on in **Bracket settings**. After the end date, no one can change their picks.

**What happens if a fan comes in after picks lock?**
They can't make picks. They see the bracket with results as they come in.

**Can we show the bracket inside our app?**
Yes. It works in iOS and Android web views. Pass the fan's access token so their bracket is saved to their profile. See the [Technical Integration Guide](https://docs.livelike.com/docs/arcade#bracket-challenge).

## Points and results

**How do fans earn points?**
Fans earn the points you set for a round each time a team they picked wins its match in that round. They also earn the tie breaker points if their answer is right. Turn on **How do points work** in **Game copies** to explain this to fans.

**When do fans get their points?**
When you publish a result and click **Confirm & Distribute** in the control panel, or automatically if your bracket uses a data feed with auto-distribute on.

**Why is the control panel locked?**
Picks are still open. It unlocks after the end date in **Game settings**.

**Why is the next round locked?**
Publish every match in the current round first.

**I published the wrong score. What do I do?**
Click **Revert Points** on that match, edit the score and publish it again.

**A match ended in a draw. How do I enter it?**
Enter the score, then pick the team that went through from the list that appears.

**Can results be entered automatically?**
Yes, if your bracket uses a data feed. Turn on **AI Resolution** and **Auto-distribute** in the control panel. For sports without a feed, enter results by hand. Ask your LiveLike team about adding a feed.

**Fans aren't getting points.**
Check that **Enable Rewards & Leaderboard** is on, a reward item and leaderboard are linked in **Rewards & social**, and you clicked **Confirm & Distribute** for each match.

## Errors

| What you see                                   | What to do                                                                                     |
| :--------------------------------------------- | :--------------------------------------------------------------------------------------------- |
| **"Failed to save" on Rewards & social**       | Link a leaderboard under **Link Existing Leaderboards**. It's required when rewards are on.     |
| **"Control panel is locked"**                  | Picks are still open. Wait until the end date passes.                                           |
| **"Distribute all ... points first"**          | Publish every match in the current round before the next round.                                 |
| **Team logos don't show**                      | Check that the team names in your logos file match step 3, and that each link opens an image.   |
| **Seeding is empty after a change**            | Changing the format, rounds, groups or teams CSV resets seeding. Set the first round again.      |
