---
title: Persona CMS Guide
hidden: false
---
Persona is a personality quiz. Fans answer a few questions and find out which type of fan they are, like "The Matchday Regular" or "The Stats Expert". You write the personalities and the questions, and each answer points to one personality.

> 📘 No stock design
>
> Persona doesn't have a theme step, and its **⋯** menu has no **Preview** or **Embed Code**. In the CMS you set up the content. The screens fans see are built by your web team, or by your LiveLike team. See [Add the quiz to your site or app](#add-the-quiz-to-your-site-or-app).

**Jump to:** [Quick start](#quick-start) · [All steps](#set-up-your-persona-quiz) · [Personalities](#2-personalities) · [Questions](#3-questions) · [Go live](#6-live-game-manager) · [Common questions](#common-questions)

## Find the game

1. Log in to the [Arcade CMS](https://arcade-cms.livelikecdn.com/) and select your organisation and application.
2. Select **Persona** from the list of games.

You'll see every Persona quiz in your application, with who created and last updated it and its status (**DRAFT** or **ACTIVE**). Click **Create New**, type a name and click **Create** to start a new one.

Click the **⋯** menu next to a quiz to **Edit**, **Rename** or **Delete** it.

## Quick start

The shortest path to a live quiz:

1. **[Personalities](#2-personalities)** - add your personalities, plus the fallback.
2. **[Questions](#3-questions)** - add your questions, each with options that point to a personality, and choose how many each fan gets.
3. **[Live game manager](#6-live-game-manager)** - click **Publish Game**, then **Finish**.

## Set up your Persona quiz

Setup takes 6 steps. **Next Step** saves each one, and you can click any step in the left menu to go back to it. Hover over the **?** next to a field for a quick explanation.

In the examples below we build "What kind of Northside fan are you?" with two personalities and a fallback.

| Step (click to jump) | What you set | Required? |
| :--- | :--- | :--- |
| [1. Welcome screen](#1-welcome-screen) | Start button, intro, sign-up form and how to play | Optional (can be skipped) |
| [2. Personalities](#2-personalities) | The results fans can get | Yes |
| [3. Questions](#3-questions) | The questions and what each answer points to | Yes |
| [4. Game copies](#4-game-copies) | Other text the quiz shows | Optional |
| [5. Localization](#5-localization) | Other languages | Optional |
| [6. Live game manager](#6-live-game-manager) | Put the quiz live | Yes |

### 1. Welcome screen

* **Start Button Label** - the text on the start button, for example "Find out".
* **Show Welcome Content** - a **Title** and **Description** for the start screen, for example "What kind of Northside fan are you?"
* **Show Sign-up Form** - asks fans for their email before they start. It sends one required email field. Set the **Form Title**, **Form Description**, **Form Button Text** and **Copyright Text**.
* **Show How to Play** - a **How to Play Title** and **Instructions**.

Turn on **Skip Step** to mark this step done without a welcome screen.

<Image align="center" width="600px" src="https://files.readme.io/9cd8382b98c017dd020edc08822a60c700c426cd6fa1b177a3b226ceabf98849-pe-01-welcome.jpg" />

[↑ Back to all steps](#set-up-your-persona-quiz)

### 2. Personalities

The results fans can get. You can add up to 20.

1. Click **Add personality**, then click the row to open it.
2. Type a **Name** (up to 100 characters) and a **Description**, then click **Done**.
3. Fill in the **Fallback** personality too. It's required, and fans get it when their answers don't point to one personality.

Rows marked **Name missing** or **Description missing** still need work. The **Needs info** filter shows just those.

<Image align="center" width="600px" src="https://files.readme.io/4fc03fac0239684e7a479b7df32da562ec257090d11b88283a7804e29711a467-pe-02-personalities.jpg" />

Other options on this step:

* **Upload CSV** - add personalities from a file. Click **Download Template** for the right layout, and **Export CSV** to download what you have.
* **Additional properties** - optional extra fields for every personality. Click **Manage** to set them up.
* **Allow deleting personalities still used by questions** - off by default, so you can't remove a personality that answers still point to.

[↑ Back to all steps](#set-up-your-persona-quiz)

### 3. Questions

Each fan gets a random set of questions from your pool.

1. Click **Add question**.
2. Type the question in **What is your question**, for example "How do you spend match day?", and an optional **Sub text** line under it.
3. Add at least 2 options. For each one, pick the **Personality** it points to, type the **Option text** and an optional **Adjective**, for example "Loyal". Click **Add option** for more.
4. Click **Save**. The badge at the top shows how many options are ready.
5. Set **Questions per play** - how many questions each fan gets from the pool.

<Image align="center" width="600px" src="https://files.readme.io/2ece97726c5b4c88db38410fee46b66daa6289e71fb457540053bf86075d8e2c-pe-03-question.jpg" />

When you click **Next Step**, a **Save questions** box shows how many questions are new, edited, deleted and unchanged. Choose how to save:

* **Save Changes Only** - updates what changed and keeps existing questions as they are, so translations keep working. Use this one.
* **Wipe And Replace All** - deletes every question and saves them again. Translations of your questions stop matching and need redoing.

<Image align="center" width="600px" src="https://files.readme.io/5dd111804051129cb3bbb61fcaca149f3fa3d9639b65df86619d0174316b5f61-pe-04-save-questions.jpg" />

[↑ Back to all steps](#set-up-your-persona-quiz)

### 4. Game copies

Other text the quiz shows, in your default language. Click **Add copy** and fill in the **Label** and **Value**, or click **Upload CSV** (with **Download Template** for the layout). Other languages go in [Localization](#5-localization).

[↑ Back to all steps](#set-up-your-persona-quiz)

### 5. Localization

Turn on **Enable translations** to offer the quiz in more than one language.

* **Configuration** - add languages by code (for example `en` for English), pick the default, choose whether fans can switch language with **Allow Language Switch**, and set a font for each language.
* **Game Content** - translate the quiz text.
* **Dynamic Content** - translate your personalities and questions.

[↑ Back to all steps](#set-up-your-persona-quiz)

### 6. Live game manager

Click **Publish Game** to put the quiz live, then **Finish**. If you click **Finish** without publishing, the quiz stays a **DRAFT**.

## Add the quiz to your site or app

Persona doesn't come with a ready-made design or embed code. The screens fans see are built on top of the quiz you set up here. Share the [Technical Integration Guide](https://docs.livelike.com/docs/arcade) with your web team, and talk to your LiveLike team about the best way to build it for your site or app.

## Common questions

| Question | Answer |
| :--- | :--- |
| **What is the fallback personality?** | The result fans get when their answers don't point to one personality. It's required. |
| **Can an option point to the fallback?** | No. Options point to your other personalities. |
| **How many personalities can I add?** | Up to 20. |
| **Do all fans get the same questions?** | No. Each fan gets a random set from your pool. Set how many in **Questions per play**. |
| **Which save option should I pick for questions?** | **Save Changes Only**. **Wipe And Replace All** breaks question translations. |
| **I can't delete a personality** | Answers still point to it. Change those answers first, or turn on **Allow deleting personalities still used by questions**. |
| **Where is Preview or Embed Code?** | Persona has no stock design, so those aren't in the menu. See [Add the quiz to your site or app](#add-the-quiz-to-your-site-or-app). |
| **The quiz is still a draft** | Click **Publish Game** on the [Live game manager](#6-live-game-manager) step. |

Need something that isn't covered here? Contact your LiveLike team.
