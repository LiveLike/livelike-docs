---
title: Daily Jigsaw Puzzle Events
hidden: false
---
Below is a list of analytics events triggered in Daily Jigsaw Puzzle, along with their details.

> 📘 Good to know
>
> These are examples of the front-end events currently captured in Daily Jigsaw Puzzle. Some events are only sent when the related feature is turned on for your game (for example sharing, leaderboards, sponsors or groups), so not every event will appear in every setup. To confirm the exact list of events for your integration, please reach out to your LiveLike team.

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
        Once per session, after the game instance loads and before any screen renders.
      </td>
      <td style={{ textAlign: "left" }}>
        `game_date` (YYYY-MM-DD; empty at this point because the puzzle has not loaded yet)  
        `language` (active locale, defaults to `en`)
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
        Once per session, on page unload or component unmount, whichever happens first.
      </td>
      <td style={{ textAlign: "left" }}>
        `duration` (in seconds since session\_start)  
        `game_date`  
        `language`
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
        When the user taps Start on the Welcome screen.
      </td>
      <td style={{ textAlign: "left" }}>
        `source_screen` (welcome)  
        `cols` (number of puzzle columns)  
        `rows` (number of puzzle rows)  
        `image_url` (URL of today's puzzle image)  
        `game_date`  
        `language`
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
        Once when a live run ends (solved or timed out). Not sent when an already-completed puzzle is restored after a page reload.
      </td>
      <td style={{ textAlign: "left" }}>
        `outcome` (solved, timeout)  
        `moves` (number)  
        `score` (number; 0 on a timeout)  
        `duration_seconds` (number)  
        `cols`  
        `rows`  
        `image_url`  
        `game_date`  
        `language`
      </td>
      <td style={{ textAlign: "left" }}>
        Captures the result of each run.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **click\_share**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user taps Share and the share action resolves.
      </td>
      <td style={{ textAlign: "left" }}>
        `share_result` (shared, copied, failed)  
        `source_screen` (welcome, result)  
        `game_date`  
        `language`
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks sharing. `shared` = native share sheet completed, `copied` = copied to clipboard, `failed` = clipboard copy also failed.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **language\_switched**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user confirms a language change in Settings. Only sent if more than one language is enabled.
      </td>
      <td style={{ textAlign: "left" }}>
        `language` (the newly selected locale)  
        `game_date`
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks language changes.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **visit\_page**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user opens a screen or modal. Sent only when the screen actually changes.
      </td>
      <td style={{ textAlign: "left" }}>
        `page_name` (how\_to\_play, leaderboard, stats, game\_screen)  
        `game_date`  
        `language`
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks navigation. `game_screen` is sent again when a modal is closed. Opening Settings is not tracked.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **click\_button**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user taps a button not covered by the events above. Leaderboard buttons are only sent if a leaderboard is enabled.
      </td>
      <td style={{ textAlign: "left" }}>
        `button_name` (mute, unmute, stats, daily, weekly, monthly, linked\_leaderboard, load\_more, previous\_day, next\_day)  
        `game_date`  
        `language`
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks other button taps: sound toggle, stats icon, leaderboard tabs, leaderboard Load More, and the date arrows on the Welcome screen.
      </td>
    </tr>
  </tbody>
</Table>