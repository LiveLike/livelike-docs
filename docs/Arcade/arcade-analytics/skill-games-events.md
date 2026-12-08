---
title: Skill Games Events
hidden: false
---
Below is a list of analytics events triggered in Skill Games, along with their details.

> 📘 Good to know
>
> These are examples of the front-end events currently captured in Skill Games. Some events are only sent when the related feature is turned on for your game (for example sharing, leaderboards, sponsors or groups), so not every event will appear in every setup. To confirm the exact list of events for your integration, please reach out to your LiveLike team.

**Note:** For a practical implementation reference, explore our [demo](https://stackblitz.com/edit/livelike-skill-game), where event listeners have been integrated and forwarded to Google Analytics (GA).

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
        **visit\_game**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user lands on the game's home screen.
      </td>
      <td style={{ textAlign: "left" }}>
        `game_id`  
        `game_name`  
        `attempt_id`  
        `source` (welcome\_screen, result\_screen)
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks game visits.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **play\_game**
      </td>
      <td style={{ textAlign: "left" }}>
        When a game starts.
      </td>
      <td style={{ textAlign: "left" }}>
        `game_id`  
        `game_name`  
        `attempt_id`
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks when the user starts playing.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **game\_prop**
      </td>
      <td style={{ textAlign: "left" }}>
        On every in-game action (for example every ball kicked or shot taken). Only sent for games with scores or leaderboards.
      </td>
      <td style={{ textAlign: "left" }}>
        `game_name`  
        `score` (current score)  
        `lives_left` (attempts remaining; -1 if the game has no lives)  
        `tap_counter` (resets on Play Again)
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks in-game actions. Required for games with leaderboards or points.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **level\_start**
      </td>
      <td style={{ textAlign: "left" }}>
        When a level starts playing (after any intro or countdown). Only sent for games with levels.
      </td>
      <td style={{ textAlign: "left" }}>
        `level_id` (string)  
        `level_number` (1-based position)  
        `level_count` (total levels)  
        `try_number` (Nth start of this level in the current attempt; resets on Play / Play Again)  
        `misc_data` (string array of game-specific key:value pairs, e.g. `objects_total:100`)
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks the start of each level.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **level\_end**
      </td>
      <td style={{ textAlign: "left" }}>
        When a level ends: completed, failed or abandoned. Only sent for games with levels.
      </td>
      <td style={{ textAlign: "left" }}>
        `level_id`  
        `level_number`  
        `try_number`  
        `outcome` (won, lost, quit)  
        `score`  
        `duration` (in seconds)  
        `misc_data` (e.g. `objects_found:12`)
      </td>
      <td style={{ textAlign: "left" }}>
        Captures the result of each level.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **submit\_score**
      </td>
      <td style={{ textAlign: "left" }}>
        When the game is over.
      </td>
      <td style={{ textAlign: "left" }}>
        `score`  
        `game_id`  
        `game_name`  
        `attempt_id`  
        `tap_counter`  
        `duration` (in seconds)
      </td>
      <td style={{ textAlign: "left" }}>
        Captures the final score of an attempt.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **attempt\_quit**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user quits an attempt before it ends.
      </td>
      <td style={{ textAlign: "left" }}>
        `score_value`  
        `game_id`  
        `game_name`  
        `attempt_id`  
        `duration` (in seconds)
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks abandoned attempts.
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
        **nickname\_change**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user confirms a nickname change (if applicable).
      </td>
      <td style={{ textAlign: "left" }}>
        `source_page` (welcome, profile)  
        `old_name`  
        `new_name`
      </td>
      <td style={{ textAlign: "left" }}>
        Logs nickname changes.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **visit\_page**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user visits any page.
      </td>
      <td style={{ textAlign: "left" }}>
        `page_name` (e.g. leaderboard, end screen)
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
        When the user clicks a button.
      </td>
      <td style={{ textAlign: "left" }}>
        `button_name`
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks other button clicks.
      </td>
    </tr>
  </tbody>
</Table>