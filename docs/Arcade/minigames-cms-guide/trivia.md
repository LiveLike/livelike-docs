---
title: Trivia CMS Guide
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
Trivia is a multiple choice quiz. You write the questions, choose how fast fans have to answer, and set the points for each correct answer. You can run it as a relaxed quiz fans play in their own time, a timed quiz, or Live Trivia where everyone answers together.

**Jump to:** [Quick start](#quick-start) · [All steps](#set-up-your-trivia) · [Questions](#2-questions--choices) · [Quiz styles](#pick-a-quiz-style) · [Points](#4-social-features) · [Add to your site](#add-the-game-to-your-site-or-app) · [Common questions](#common-questions)

## Find the game

1. Log in to the [Arcade CMS](https://arcade-cms.livelikecdn.com/) and select your organisation and application.
2. Select **Trivia** from the list of games.

You'll see every Trivia game in your application, with the number of questions, the schedule time and its status. Click **Create New**, type a name and click **Create** to start a new quiz. It isn't live until you publish it in step 7.

Click the **⋯** menu next to a quiz to **Preview**, **Edit**, **Rename**, **Delete** or **Clone** it, or get its **Embed Code**. **Clone** is the quickest way to start a new quiz with the same settings and look.

## Quick start

The shortest path to a live quiz:

1. **[Questions & Choices](#2-questions--choices)** - add your questions by CSV, by hand or with AI, and pick a quiz style.
2. **[Questions & Choices](#2-questions--choices)** - set the **Correct answer points**.
3. **[Social features](#4-social-features)** - link a reward table and leaderboard if you want points to count.
4. **[Schedule](#7-schedule)** - choose **Publish Now** or a date, and click **Finish**.

Every other step comes with defaults, so you can click **Next Step** past it and come back later.

## Set up your trivia

Setup takes 7 steps. **Next Step** saves each one, and you can go back to any step later. Hover over the **?** next to any field for a quick explanation.

| Step (click to jump) | What you set | Required? |
| :--- | :--- | :--- |
| [1. Welcome screen](#1-welcome-screen) | Start button and how to play | Optional (can be skipped) |
| [2. Questions & Choices](#2-questions--choices) | Questions, quiz style, timer and points | Yes |
| [3. Result screen](#3-result-screen) | Result messages, review, replay and sharing | Optional (defaults provided) |
| [4. Social features](#4-social-features) | Reward table and leaderboard | Yes, if you want points to count |
| [5. Theme setup](#5-theme-setup) | Logos, fonts and colours | Optional (default theme) |
| [6. Localization](#6-localization) | Other languages | Optional |
| [7. Schedule](#7-schedule) | When the quiz goes live | Yes |

### 1. Welcome screen

* **Start Button Label** - the text on the start button, for example "Start Quiz".
* **Show How to Play** - add a how to play screen with a **How to Play Title** and **Instructions** (bold, italics, lists and links).
* **Skip Step** - turn on to send fans straight to the first question.

<Image align="center" width="600px" src="https://files.readme.io/8631ad01dc85ebe6ba7450427f3aa1110dff725cd7ecd32b1ef59d7883831029-tr-01-welcome.jpg" />

[↑ Back to all steps](#set-up-your-trivia)

### 2. Questions & Choices

**Add your questions.** Click **Add questions** and choose how:

* **CSV UPLOAD** - click **Download CSV Template**, fill it in and upload it. Turn on **Replace existing questions** if you want the file to replace what's there. Each row has a `question-type` (`single-select` or `multi-select`), the `question`, up to 4 choices with `true` or `false` next to each one, and an optional `time-interval` in seconds.
* **Manual** - add one question at a time (see below).
* **GenAI** - type a topic and the number of questions (1 to 20), then click **Generate**. Turn on **Overwrite current** only if you want to replace your questions. Always check AI questions and answers before you publish.

<Image align="center" width="600px" src="https://files.readme.io/b27c212026d004b4b137d4e6f79e918c26cff79ed43d0dd05513bea3263e305c-tr-02-questions.jpg" />

**Adding a question by hand**

1. Pick the **Question type**: **Single select** (one right answer) or **Multi select** (more than one).
2. Type the question.
3. Add up to 4 choices with **Add choice**, and tick **Correct** on the right one(s).
4. Optionally set a **Time interval** for this question and a **Video Timestamp** (HH:MM:SS) if the question goes with a video.
5. Click **Save**.

To show fans a short fact after they answer, click **Add attributes** and add `answer_info` with your text. Keep it short, because the card shows up to 3 lines. You can also add `tnc_link` for a link button on the card.

<Image align="center" width="600px" src="https://files.readme.io/f1cad1480b8ec912b731becfa3107b311e09c7f59bbbc174907141642e2dd15c-tr-03-add-question.jpg" />

Use **Export questions** to download all your questions as a file.

#### Pick a quiz style

Click one of the four cards at the top. Each one sets up the timer and the submit button for you.

| Style | How it plays | Good for |
| :--- | :--- | :--- |
| **Time + Submission** | Fans pick an answer and click **Submit** before the timer runs out. They can change their mind until they submit. | A standard quiz with some pressure |
| **Time + No Submission** | The first tap counts. The answer is shown when the timer ends, then the next question loads. | Live Trivia, where everyone answers together |
| **No Time + Submission** | No timer. Fans submit each answer, then move on. | Casual or learning quizzes |
| **No Time + No Submission** | No timer, and the first tap counts. | Quick, casual quizzes |

You can then fine tune:

* **Timer** - **None**, **Global** (the same time for every question) or **Individual** (a time per question). Pick a **Timer type** for how the countdown looks.
* **Time limit between each question** and **After submission immediately show next question**.
* **Correct answer points** and **Incorrect answer points**.
* **Next Button**, **Submit Button label** and **Submitted Button label**.
* **Result duration after submission** - how many seconds the answer stays on screen.
* **Correct/Incorrect feedback** - show fans whether they got it right.

**Live Trivia.** Turn on **Live Trivia** at the top for a quiz everyone plays at the same time. It only works with the **Time + No Submission** style. With any other style, you'll see "Live trivia is disabled for this configuration".

[↑ Back to all steps](#set-up-your-trivia)

### 3. Result screen

* **Result Title** - **Single** shows one title for everyone. **Score Based** shows a different title for 90% and above, 50 to 90%, and below 50%.
* **Show points** - show the fan's points on the result screen.
* **Enable review questions** - let fans look back at their answers after they finish.
* **Replay Mode** - let fans play the quiz again after they finish. This isn't available for Live Trivia.
* **Allow sharing** - let fans share their score. In the **Share message**, `{{score}}` and `{{totalQuestions}}` are filled in by the game. Set the **Deeplink** for where the shared link takes people.
* **Next Best Action** - add a button that sends fans somewhere next, such as another game. Set a label (up to 25 characters) and a link.

<Image align="center" width="600px" src="https://files.readme.io/526fc03a48ce9f2996141c3d645c67e879f23064a83a771c3ef415eef7dc660c-tr-04-result.jpg" />

[↑ Back to all steps](#set-up-your-trivia)

### 4. Social features

Fans earn the **Correct answer points** you set in [step 2](#2-questions--choices). To save those points and rank fans:

* **Select reward table** - where fans' points are collected.
* **Select leaderboard** - where fans are ranked.

Reward tables and leaderboards are set up for your application in the LiveLike CMS. If you don't see the one you need, ask your LiveLike team.

[↑ Back to all steps](#set-up-your-trivia)

### 5. Theme setup

Make the quiz match your brand.

* **Theme** - use an existing theme, create a new one, or upload a theme file. Use **Download theme** to save your theme and reuse it.
* **Brand Logo** and **Sponsor Logo** - at least 60 x 60 pixels, PNG or JPG, up to 1 MB. Each can link to a page, in the same tab or a new one.
* **Trivia logo type** - show a **Trivia title** as text, or upload a **Game Logo** image.
* **Font family**, **Allow animation** and a **Background color (For Desktop)**.

The other tabs style each screen: Welcome Screen, Questions & Choices, Result Screen and Settings Screen.

> 🚧 Themes are shared
>
> A theme can be used by more than one game in your application. Any change to an existing theme, including its logos, shows in every game that uses it. To brand one quiz on its own, choose **New Theme** first.

<Image align="center" width="600px" src="https://files.readme.io/edff43e5fc161a5c8834c8326679601f0ece28ad5eb54e9312611dabe1035b41-tr-05-theme.jpg" />

> 📘 This is the stock design
>
> In the CMS you can change colours, logos, images, fonts and text, but the layout stays the same. If you want a different layout, talk to your LiveLike team about building your own front end.

[↑ Back to all steps](#set-up-your-trivia)

### 6. Localization

Offer the quiz in more than one language.

* **Configuration** - add languages by code (for example `en` for English), pick the default, choose whether fans can switch language, and set a font for each language. **Translate All (Beta)** creates a first draft of every translation.
* **Game Content** - translate the text on each screen.
* **Dynamic Content** - translate your questions and choices.

[↑ Back to all steps](#set-up-your-trivia)

### 7. Schedule

* **Publish Now** - the quiz goes live as soon as you click **Finish**.
* **Schedule** - pick the date and time the quiz goes live, then click **Finish**.

For Live Trivia, also set **Schedule Live Trivia Until**, which is when the live quiz ends.

<Image align="center" width="400px" src="https://files.readme.io/fc58001eb8864bcdcfae1979ecb83961b1088747946a657a292962450fde941c-tr-07-schedule.jpg" />

## Add the game to your site or app

1. Use **Preview** in the **⋯** menu to play the quiz as a fan would.
2. Choose **Embed Code** in the same menu and copy the code.
3. Send it to your web team with the [Technical Integration Guide](https://docs.livelike.com/docs/arcade). They add it to your page and pass in the signed-in fan's details, so each fan's answers and points are saved to their profile.

For apps, the quiz can run in a web view. See [Native Share & Download Interface Integration](https://docs.livelike.com/docs/native-share-and-download-interface-integration-ios-android-react-native).

## Common questions

| Question | Answer |
| :--- | :--- |
| **Next Step is greyed out on Questions & Choices** | Add at least one question first. |
| **"Live trivia is disabled for this configuration"** | Live Trivia needs the **Time + No Submission** style. Click that card, or turn Live Trivia off. |
| **Can fans play again?** | Turn on **Replay Mode** in [Result screen](#3-result-screen). It's not available for Live Trivia. |
| **How do I run a new quiz every week?** | Use **Clone** in the **⋯** menu, then swap in the new questions with a CSV upload and turn on **Replace existing questions**. |
| **Can I check AI questions before fans see them?** | Yes. Generated questions are added to your question list, so read through them before you publish. |
| **Points aren't counting** | Set **Correct answer points** in [step 2](#2-questions--choices), and link a reward table and leaderboard in [Social features](#4-social-features). |
| **I changed the theme and another game changed too** | Themes are shared. Choose **New Theme** in [Theme setup](#5-theme-setup) to brand one quiz on its own. |
| **The quiz didn't go live** | Check you clicked **Finish** on the [Schedule](#7-schedule) step, and that the scheduled time has passed. |

Need something that isn't covered here? Contact your LiveLike team.
