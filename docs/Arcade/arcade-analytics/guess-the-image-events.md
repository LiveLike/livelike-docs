---
title: Guess The Image Events
deprecated: false
hidden: false
metadata:
  robots: index
---
Below is a list of analytics events triggered in Guess The Image, along with their details.

> 📘 Good to know
>
> These are examples of the front-end events currently captured in Guess The Image. Some events are only sent when the related feature is turned on for your game (for example sharing, leaderboards, sponsors or groups), so not every event will appear in every setup. To confirm the exact list of events for your integration, please reach out to your LiveLike team.

**Note:** For a practical implementation reference, explore our <Anchor label="demo" target="_blank" href="https://stackblitz.com/edit/vitejs-vite-7wiwh6jm?file=index.html">demo</Anchor>, where event listeners have been integrated and forwarded to Google Analytics (GA).

### **Event List**

<Table align={["left","left","left","left"]}>
  <thead>
    <tr>
      <th style={{ textAlign: "left" }}>
        **Event Name**
      </th>

      <th style={{ textAlign: "left" }}>
        **Event Trigger Condition**
      </th>

      <th style={{ textAlign: "left" }}>
        **Event Properties**

        _(not included default event properties as outlined [here](https://docs.livelike.com/docs/arcade-analytics) )_
      </th>

      <th style={{ textAlign: "left" }}>
        **Event Description**
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td style={{ textAlign: "left" }}>
        **session_start**
      </td>

      <td style={{ textAlign: "left" }}>
        When the user starts a web session.
      </td>

      <td style={{ textAlign: "left" }}>
        —
      </td>

      <td style={{ textAlign: "left" }}>
        Marks the beginning of a session.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **session_stop**
      </td>

      <td style={{ textAlign: "left" }}>
        When the user exits the web session.
      </td>

      <td style={{ textAlign: "left" }}>
        `duration` (in seconds)
      </td>

      <td style={{ textAlign: "left" }}>
        Tracks the total session length.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **click_play**
      </td>

      <td style={{ textAlign: "left" }}>
        When the user starts the game by clicking the Play button.
      </td>

      <td style={{ textAlign: "left" }}>
        `total_game_attempts`(number)  
        `pixelation_mode` (on, off)  
        `top_win_streak` (number)  
        `play_streak` (number)  
        `games_played` (number)  
        `games_won` (number)  
        `best_try` (number)
      </td>

      <td style={{ textAlign: "left" }}>
        Tracks when the user starts playing.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **game_completed**
      </td>

      <td style={{ textAlign: "left" }}>
        When the game ends and the result screen is displayed.
      </td>

      <td style={{ textAlign: "left" }}>
        `total_game_attempts` (number)  
        `pixelation_mode` (on, off)  
        `top_win_streak` (number)  
        `play_streak` (number)  
        `games_played` (number)  
        `games_won` (number)  
        `best_try` (number)  
        `guess_result` (string)  
        `attempt_number` (number)  
        `is_journey_final_step` (boolean)
      </td>

      <td style={{ textAlign: "left" }}>
        Captures when the game is over.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **click_share**
      </td>

      <td style={{ textAlign: "left" }}>
        When the user clicks the Share button after the game is over (if enabled).
      </td>

      <td style={{ textAlign: "left" }}>
        —
      </td>

      <td style={{ textAlign: "left" }}>
        Tracks when the user shares the stats.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **click_stats**
      </td>

      <td style={{ textAlign: "left" }}>
        When the user clicks the Stats button or views stats.
      </td>

      <td style={{ textAlign: "left" }}>
        `top_win_streak`(number)  
        `play_streak` (number)  
        `games_played` (number)  
        `games_won` (number)  
        `best_try` (number)
      </td>

      <td style={{ textAlign: "left" }}>
        Tracks when the user opens the stats.
      </td>
    </tr>
  </tbody>
</Table>

<br />