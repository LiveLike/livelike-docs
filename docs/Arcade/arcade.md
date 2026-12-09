---
title: Technical Integration Guide
excerpt: >-
  This guide outlines the steps for integrating the Arcade Games onto your
  website using the LiveLike Web SDK and Arcade Javascript SDK.
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
  pages:
    - type: basic
      slug: minigames-cms-guide
      title: MiniGames CMS Guide
---
## Click [here](https://docs.livelike.com/docs/minigames-cms-guide) to check out CMS Guide for setting up games.

### Prerequisites:

1. LiveLike Web SDK: LiveLike Web SDK Documentation
2. Arcade Game JavaScript SDK
3. Game ID and Instance ID: Obtain these from the Arcade CMS for the specific game you want to integrate.

<br />

### Step 1: Integrate LiveLike Web SDK

1. Follow the instructions provided in the LiveLike Web SDK documentation ([Web SDK](https://docs.livelike.com/docs/getting-started-with-the-web-sdk)) to integrate the LiveLike Web SDK into your website.
2. This involves adding the LiveLike SDK script and initializing the SDK with your project credentials.

<br />

### Step 2: Add the Arcade Game JavaScript SDKs

- **Guess The Word**: Add the following script tag to your HTML page:

```html
<script type="module" src="https://arcade-web.livelikecdn.com/guess-the-word-2.28.2.js"></script>

```

- **Guess The Image**: Add the following script tag to your HTML page:

```html
<script type="module" src="https://arcade-web.livelikecdn.com/guess-the-image-1.14.1.js"></script>

```

- **Trivia**: Add the following script tag to your HTML page:

```html
<script type="module" src="https://arcade-web.livelikecdn.com/trivia-1.25.1.js"></script>

```

- **Pick Your Team**: Add the following script tag to your HTML page:

```html
<script type="module" src="https://arcade-web.livelikecdn.com/pick-your-team-1.35.1.js"></script>
```

- **Play Predictor**: Add the following script tag to your HTML page:

```html
<script type="module" src="https://arcade-web.livelikecdn.com/predictor-1.23.0.js"></script>

```

- **Guess What**: Add the following script tag to your HTML page:

```html
<script type="module" src="https://arcade-web.livelikecdn.com/guess-what-1.12.2.js"></script>

```

- **Spin The Wheel**: Add the following script tag to your HTML page:

```html
<script type="module" src="https://arcade-web.livelikecdn.com/spin-the-wheel-1.10.0.js"></script>

```

- **Skill Game**: Add the following script tag to your HTML page:

```html
<script type="module" src="https://arcade-web.livelikecdn.com/skill-game-0.5.0.js"></script>

```

- **Sweepstakes**: Add the following script tag to your HTML page:

```html
<script type="module" src="https://arcade-web.livelikecdn.com/sweepstakes-0.5.0.js"></script>

```

- **Scratch Card**: Add the following script tag to your HTML page:

```html
<script type="module" src="https://arcade-web.livelikecdn.com/scratch-card-0.4.0.js"></script>
```

<br />

- **Play Predictor +**: Add the following script tag to your HTML page:

```html
<script type="module" src="https://arcade-web.livelikecdn.com/predictor-plus-1.7.3.js"></script>
```

<br />

- **Daily Jigsaw Puzzle**: Add the following script tag to your HTML page:

```html
<script type="module" src="https://arcade-web.livelikecdn.com/daily-jigsaw-puzzle-0.1.1.js"></script>
```

<br />

- **Matchup**: Add the following script tag to your HTML page:

```html
<script type="module" src="https://arcade-web.livelikecdn.com/matchup-0.9.1.js"></script>
```

<br />

- **Guess Matrix**: Add the following script tag to your HTML page:

```html
<script type="module" src="https://arcade-web.livelikecdn.com/guess-matrix-0.1.0.js"></script>
```

<br />

- **Bracket Challenge**: Add the following script tag to your HTML page:

```html
<script type="module" src="https://arcade-web.livelikecdn.com/bracket-challenge-0.10.0.js"></script>
```

<br />

### Step 3: Embed Game Component

- In the body section of your HTML page, add the appropriate game component tag and replace the placeholders with your actual values:
- #### **Guess The Word** (<Anchor target="_blank" href="https://stackblitz.com/edit/livelike-gtw-bzlbxnum?file=package.json">Demo</Anchor>)

```html
<ll-guess-the-word accessToken=${accessToken} profileId=${profileId} clientId=${clientId} gameId=${gameId} instanceId=${instanceId}></ll-guess-the-word>

```

- #### **Guess The Image** (<Anchor target="_blank" href="https://stackblitz.com/edit/vitejs-vite-7wiwh6jm?file=index.html">Demo</Anchor>)

```html
<ll-guess-the-image accessToken=${accessToken} profileId=${profileId} clientId=${clientId} gameId=${gameId} instanceId=${instanceId}></ll-guess-the-image>

```

- #### **Trivia**: (<Anchor target="_blank" href="https://stackblitz.com/edit/vitejs-vite-utaxefne?file=package.json">Demo</Anchor>)

```html
<ll-trivia accessToken=${accessToken} profileId=${profileId} clientId=${clientId} gameId=${gameId} instanceId=${instanceId}></ll-trivia>

```

> 📘
>
> **Note:** `instanceId` is optional. If you don't pass it, `<ll-trivia>` will automatically pick the right trivia to show based on the current time and the schedule of available trivia instances for the given `gameId`.

- #### **Pick Your Team**: (<Anchor target="_blank" href="https://stackblitz.com/edit/vitejs-vite-nez9f9nx?file=package.json">Demo</Anchor>)

```html
<ll-pick-your-team accessToken=${accessToken} profileId=${profileId} clientId=${clientId} gameId=${gameId} instanceId=${instanceId}></ll-pick-your-team>
```

- #### **Play Predictor**: (<Anchor target="_blank" href="https://stackblitz.com/edit/vitejs-vite-bnf79vqn?file=package.json">Demo</Anchor>)

```html html
<ll-predictor accessToken=${accessToken} profileId=${profileId} clientId=${clientId} gameId=${gameId} instanceId=${instanceId}></ll-predictor>
```

- #### **Guess What**: (<Anchor target="_blank" href="https://stackblitz.com/edit/vitejs-vite-atjqhe2q?file=package.json">Demo</Anchor>)

```html html
<ll-guess-what accessToken=${accessToken} profileId=${profileId} clientId=${clientId} gameId=${gameId} instanceId=${instanceId}></ll-guess-what>
```

- #### **Spin The Wheel**: (<Anchor target="_blank" href="https://stackblitz.com/edit/vitejs-vite-lu5379v7?file=index.html">Demo</Anchor>)

```html html
<ll-spin-the-wheel accessToken=${accessToken} profileId=${profileId} clientId=${clientId} gameId=${gameId} instanceId=${instanceId}></ll-spin-the-wheel>
```

- #### **Skill Games**: (<Anchor target="_blank" href="https://stackblitz.com/edit/livelike-skill-game">Demo</Anchor>)

```html html
<ll-skill-game accessToken=${accessToken} profileId=${profileId} clientId=${clientId} gameId=${gameId} instanceId=${instanceId}></ll-skill-game>
```

- #### **Sweepstakes**

```html html
<ll-sweepstakes accessToken=${accessToken} profileId=${profileId} clientId=${clientId} gameId=${gameId} instanceId=${instanceId}></ll-sweepstakes>
```

- #### **Scratch Card**

```html html
<ll-scratch-card accessToken=${accessToken} profileId=${profileId} clientId=${clientId} gameId=${gameId} instanceId=${instanceId}></ll-scratch-card>
```

- #### **Play Predictor +**: (<Anchor target="_blank" href="https://stackblitz.com/edit/predictor-plus">Demo</Anchor>)

```html html
<ll-predictor-plus accessToken=${accessToken} profileId=${profileId} clientId=${clientId} gameId=${gameId} instanceId=${instanceId} lang="en"></ll-predictor-plus>
```

- #### **Daily Jigsaw Puzzle**

```html html
<ll-djp accessToken=${accessToken} profileId=${profileId} clientId=${clientId} gameId=${gameId} instanceId=${instanceId}></ll-djp>
```

- #### **Matchup**

```html html
<ll-matchup accessToken=${accessToken} profileId=${profileId} clientId=${clientId} gameId=${gameId} instanceId=${instanceId}></ll-matchup>
```

- #### **Guess Matrix**

```html html
<ll-guess-matrix accessToken=${accessToken} profileId=${profileId} clientId=${clientId} gameId=${gameId} instanceId=${instanceId}></ll-guess-matrix>
```

- #### **Bracket Challenge**

```html html
<ll-bracket-challenge accessToken=${accessToken} profileId=${profileId} clientId=${clientId} gameId=${gameId} instanceId=${instanceId}></ll-bracket-challenge>
```

> 📘
>
> **Note:** `lang` is optional. If you don't pass it, `<ll-predictor-plus>` will automatically pick configured default language.

### Required Parameters:

- **profileId** and **accessToken**: These values are obtained through the LiveLike platform for user authentication.
- **clientId**, **gameId** and **instanceId**: These are unique identifiers for a specific game instance within an application and can be retrieved from the Arcade CMS.

> 📘
>
> **instanceId** not required in Trivia game

## Please Note

- Games that require **social sharing or download image enablement** (_for games that supports it_) from native Android or iOS apps also need corresponding configuration on the app side. Please refer to the implementation guide here for detailed setup instructions. [here](https://docs.livelike.com/update/docs/native-share-and-download-interface-integration-ios-android-react-native#/)