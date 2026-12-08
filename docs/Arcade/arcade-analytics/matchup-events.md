---
title: MatchUp Events
hidden: false
---
Below is a list of analytics events triggered in MatchUp, along with their details.

> 📘 Good to know
>
> These are examples of the front-end events currently captured in MatchUp. Some events are only sent when the related feature is turned on for your game (for example sharing, leaderboards, sponsors or groups), so not every event will appear in every setup. To confirm the exact list of events for your integration, please reach out to your LiveLike team.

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
        **session\_start**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user starts a web session.
      </td>
      <td style={{ textAlign: "left" }}>
        `session_id`
      </td>
      <td style={{ textAlign: "left" }}>
        Marks the beginning of a session.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **session\_stop**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user exits the web session.
      </td>
      <td style={{ textAlign: "left" }}>
        `session_id`  
        `duration` (in seconds)  
        `attempts_used` (number)
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks the total session length.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **click\_play**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user starts the game.
      </td>
      <td style={{ textAlign: "left" }}>
        `source_screen` (main\_menu, result\_screen)  
        `game_mode` (daily, random)  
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
        **game\_completed**
      </td>
      <td style={{ textAlign: "left" }}>
        When the game is over.
      </td>
      <td style={{ textAlign: "left" }}>
        `lives_left` (attempts remaining)  
        `game_mode`  
        `top_win_streak`  
        `play_streak`  
        `games_played`  
        `games_won`  
        `best_try`  
        `guess_result` (correct, incorrect)  
        `is_journey_final_step` (boolean)
      </td>
      <td style={{ textAlign: "left" }}>
        Captures when the game is over.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **click\_share**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user clicks the Share button after the game is over (if enabled).
      </td>
      <td style={{ textAlign: "left" }}>
        —
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks sharing.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **click\_stats**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user opens stats.
      </td>
      <td style={{ textAlign: "left" }}>
        `game_mode`  
        `top_win_streak`  
        `play_streak`  
        `games_played`  
        `games_won`  
        `best_try`
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks when the user opens stats.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **visit\_page**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user opens the leaderboard (if enabled).
      </td>
      <td style={{ textAlign: "left" }}>
        `page_name` (leaderboard)
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks user navigation between pages.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **click\_button**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user clicks an in-game button. `hint` is only sent if hints are enabled.
      </td>
      <td style={{ textAlign: "left" }}>
        `button_name` (clear, shuffle, hint)
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks in-game button use.
      </td>
    </tr>
  </tbody>
</Table>

> 📘
>
> All MatchUp events also send `game_date` (the date of the puzzle being played).