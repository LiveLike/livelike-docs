---
title: Pick Your Team Events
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
Below is a list of analytics events triggered in Pick Your Team, along with their details.

> 📘 Good to know
>
> These are examples of the front-end events currently captured in Pick Your Team. Some events are only sent when the related feature is turned on for your game (for example sharing, leaderboards, sponsors or groups), so not every event will appear in every setup. To confirm the exact list of events for your integration, please reach out to your LiveLike team.

**Note:** For a practical implementation reference, explore our [demo](https://stackblitz.com/edit/vitejs-vite-g5txt3ae?file=package.json), where event listeners have been integrated and forwarded to Google Analytics (GA).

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
        When the user lands on the welcome page, the fixture screen or the playground.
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
        **session\_stop**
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
        **visit\_page**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user visits any page.
      </td>
      <td style={{ textAlign: "left" }}>
        `page_name` (welcome, team\_selection, team\_fixture, playground)
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks user navigation between pages. `team_fixture` = team selection confirmation screen, `playground` = timeline / questions feed.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **view\_fixture**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user views a fixture card. Only sent if the game uses fixtures.
      </td>
      <td style={{ textAlign: "left" }}>
        `fixture_details` (team names, date, start time)  
        `fixture_state` (predict\_now, edit\_now, awaiting\_results, view\_results, locked)  
        `ll_program_name`  
        `ll_program_id`
      </td>
      <td style={{ textAlign: "left" }}>
        Captures when users view fixtures.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **start\_create\_team**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user first adds a player.
      </td>
      <td style={{ textAlign: "left" }}>
        `team_name` (custom name of the team)  
        `choosen_team` (name of the team the user picked, e.g. Team A)  
        `fixture_detail`  
        `fixture_name`  
        `fixture_id`  
        `tournament_name`  
        `tournament_calendar_id`
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks the start of team creation.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **team\_player\_picked**
      </td>
      <td style={{ textAlign: "left" }}>
        When the team is saved by the user.
      </td>
      <td style={{ textAlign: "left" }}>
        `position`  
        `player_name`  
        `fixture_name`  
        `fixture_id`  
        `tournament_name`  
        `tournament_calendar_id`
      </td>
      <td style={{ textAlign: "left" }}>
        Captures each player picked and their position.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **game\_completed**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user saves the created team.
      </td>
      <td style={{ textAlign: "left" }}>
        `team_name`  
        `choosen_team`  
        `fixture_detail`  
        `time_spent` (time from start\_create\_team to team saved)  
        `selected_players` (list of selected players)  
        `is_journey_final_step` (boolean)  
        `fixture_name`  
        `fixture_id`  
        `tournament_name`  
        `tournament_calendar_id`
      </td>
      <td style={{ textAlign: "left" }}>
        Captures when the user has finalized the team.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **click\_share**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user clicks the Share button after game over (if enabled).
      </td>
      <td style={{ textAlign: "left" }}>
        `fixture_name`  
        `fixture_id`  
        `tournament_name`  
        `tournament_calendar_id`
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks sharing of created teams.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **click\_download**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user clicks the Download button after game over (if enabled).
      </td>
      <td style={{ textAlign: "left" }}>
        `fixture_name`  
        `fixture_id`  
        `tournament_name`  
        `tournament_calendar_id`
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks when users download the final team.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **click\_edit**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user clicks the Edit button after game over (if enabled).
      </td>
      <td style={{ textAlign: "left" }}>
        `fixture_name`  
        `fixture_id`  
        `tournament_name`  
        `tournament_calendar_id`
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks when users edit previously created teams.
      </td>
    </tr>
  </tbody>
</Table>