---
title: Bracket Challenge CMS Guide
hidden: false
next:
  pages:
    - slug: bracket-challenge-setup
      title: Set Up a Bracket
      type: basic
    - slug: bracket-challenge-control-panel
      title: 'Run Your Bracket: Control Panel'
      type: basic
    - slug: bracket-challenge-faq
      title: Bracket Challenge FAQ
      type: basic
---
**Bracket Challenge guide:** **Overview** · [Set up](https://docs.livelike.com/docs/bracket-challenge-setup) · [Run results](https://docs.livelike.com/docs/bracket-challenge-control-panel) · [FAQ](https://docs.livelike.com/docs/bracket-challenge-faq)

Bracket Challenge lets fans predict a whole tournament before it starts. They pick a winner for every match, from the first round to the final, and earn points as the real results come in. It works for straight knockout tournaments and for tournaments with a group stage before the knockout. Later rounds are worth more, so fans stay in the race until the last match.

This guide covers everything you do in the Arcade CMS, from setting up a bracket to entering results and giving fans their points.

## Jump to what you need

| I want to... | Go to |
| :----------- | :---- |
| Build a bracket quickly | [Quick start](https://docs.livelike.com/docs/bracket-challenge-setup#quick-start-the-shortest-path-to-a-working-knockout-bracket) |
| Upload my teams and logos | [Teams](https://docs.livelike.com/docs/bracket-challenge-setup#3-tournament-setup) and [logos](https://docs.livelike.com/docs/bracket-challenge-setup#4-media-library) |
| Set up a group stage | [Groups](https://docs.livelike.com/docs/bracket-challenge-setup#5-tournament-format), then [team assignment](https://docs.livelike.com/docs/bracket-challenge-setup#8-team-assignment) |
| Set points and the leaderboard | [Rewards & social](https://docs.livelike.com/docs/bracket-challenge-setup#11-rewards--social) |
| Add our logos, sponsor and colours | [Theming & branding](https://docs.livelike.com/docs/bracket-challenge-setup#12-theming--branding) |
| Put the game on our site or app | [Add the game to your site](#add-the-game-to-your-site-or-app) |
| Enter results and give out points | [Run Your Bracket](https://docs.livelike.com/docs/bracket-challenge-control-panel) |
| Enter group stage results | [Group stage results](https://docs.livelike.com/docs/bracket-challenge-control-panel#group-stage-results) |
| Fix a wrong result | [Fix a wrong result](https://docs.livelike.com/docs/bracket-challenge-control-panel#fix-a-wrong-result) |
| Fix an error message | [Errors](https://docs.livelike.com/docs/bracket-challenge-faq#errors) |

## How a bracket runs

Every bracket goes through the same five stages. You only work in the CMS at stage 1 and stage 4.

| Stage                | What happens                                                                                                  | What you do                                                                 |
| :------------------- | :------------------------------------------------------------------------------------------------------------ | :-------------------------------------------------------------------------- |
| **1. Set up**        | You build the bracket in the CMS and publish it.                                                              | Follow [Set Up a Bracket](https://docs.livelike.com/docs/bracket-challenge-setup). |
| **2. Before picks open** | Fans see a countdown until the start date.                                                                | Make sure the game is on your site or app, then share it with your fans.                                     |
| **3. Picks open**    | Fans make their group picks (if you have a group stage), pick a winner for every match, answer the tie breaker if you added one, and submit. They join the leaderboard with 0 points. | Nothing. You can watch entries come in on the leaderboard.                  |
| **4. Picks lock**    | At the end date, brackets lock and the [control panel](https://docs.livelike.com/docs/bracket-challenge-control-panel) opens.                                                   | Lock each group's qualifiers (if you have groups), then enter each knockout result and give out points. See [Run Your Bracket](https://docs.livelike.com/docs/bracket-challenge-control-panel). |
| **5. Results**       | Fans see their correct picks, their points and their rank after every result you publish.                     | Keep entering results until the final, then enter the tie breaker answer.   |

## Before you start

Have these ready. It makes setup much quicker.

* **Your teams** - names, short names or 3 letter codes, and a logo link for each team.
* **The tournament format** - how many teams, which rounds, and who plays who in the first round.
* **Your dates** - when picks open, and when they lock (usually just before the first match).
* **Points** - how many points a correct pick is worth in each round.
* **A tie breaker question** - a question with a number for an answer, such as total goals in the final.
* **A reward item and a leaderboard** - set up for your application in the LiveLike CMS. Ask your LiveLike team if you don't have them.
* **Your brand** - your brand logo, a sponsor logo if you have one, fonts and your brand hex codes.
* **Where the game will live** - a page on your site or in your app. Your web team adds the game there with an embed code.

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

Click the **⋯** menu next to a game to:

* **Preview** - play the game as a fan would.
* **Edit** - change any setup step.
* **Control Panel** - enter results and give out points once picks lock.
* **Rename** or **Delete** the game.
* **Documentation** - get the embed code that adds this game to your website, plus a link to the developer guide. Share it with your web team.
* **Unpublish Game** - take a live game offline.

## What fans see

* A countdown until picks open, then a bracket they fill in by tapping the team they think will win each match.
* A count of how many picks they've made and a countdown to when picks lock.
* A tie breaker question to answer before they can submit.
* If you have a group stage, a screen for each group where they pick the teams that go through, before the knockout opens.
* After submitting, a share image of their bracket (if sharing is on) and a **View Leaderboard** button.
* After each result, their correct picks, points earned and rank.

<Image align="center" width="720px" src="https://files.readme.io/3b99bd5ad446ed7dd4fc568708ead94912e3dcc06fa2b79976d0b8523ae8ce39-bc-fan-bracket-branded.jpg" />

The example above uses placeholder brand and sponsor logos. You add yours in [Theming & branding](https://docs.livelike.com/docs/bracket-challenge-setup#12-theming--branding).

> 📘 This is the stock design
>
> What you see here is the ready-made Bracket Challenge design, styled with your own logos, colours and fonts from the CMS. You can also build a more custom design by extending the game's components. Ask your LiveLike team to help you get started.

## Add the game to your site or app

1. Click the **⋯** menu next to your game and choose **Documentation**.
2. Copy the embed code and send it to your web team, with a link to the [Technical Integration Guide](https://docs.livelike.com/docs/arcade#bracket-challenge).
3. Your web team adds the code to your page and passes in the signed-in fan's details, so each fan's bracket is saved to their profile.

For apps, the game can run in a web view. See [Native Share & Download Interface Integration](https://docs.livelike.com/docs/native-share-and-download-interface-integration-ios-android-react-native) for sharing and saving images inside your app.

## Words used in this guide

| Word | What it means |
| :--- | :------------ |
| **Pick** | A fan's choice of winner for one match. |
| **Seeding** | Who plays who in the first round of the bracket. |
| **Bye** | A free pass to the next round for a team that skips the first round. You add one as a placeholder team. |
| **Lock** | The moment picks close, at the end date you set. After this, fans can't change their bracket. |
| **Publish a result** | Saving the real result of a match in the [control panel](https://docs.livelike.com/docs/bracket-challenge-control-panel), so fans can see it. |
| **Distribute points** | Giving fans the points for a published result. Fans' scores and ranks update straight away. |
| **Tie breaker** | An extra question with a number answer that helps separate fans on the same points. |
| **Qualifying teams** | In a group stage, how many teams from each group go through to the knockout. |
| **Lock qualifiers** | Confirming in the [control panel](https://docs.livelike.com/docs/bracket-challenge-control-panel) which teams went through from a group. |

## Guide pages

1. [Set Up a Bracket](https://docs.livelike.com/docs/bracket-challenge-setup) - every setup step, in order.
2. [Run Your Bracket](https://docs.livelike.com/docs/bracket-challenge-control-panel) - enter results, give out points and fix mistakes.
3. [Bracket Challenge FAQ](https://docs.livelike.com/docs/bracket-challenge-faq) - answers to common questions.

To add the game to your site or app, see the [Technical Integration Guide](https://docs.livelike.com/docs/arcade#bracket-challenge). To track how fans play, see [Bracket Challenge Events](https://docs.livelike.com/docs/bracket-challenge-events).
