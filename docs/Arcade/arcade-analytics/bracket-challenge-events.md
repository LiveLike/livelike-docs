---
title: Bracket Challenge Events
hidden: false
---
Below is a list of analytics events triggered in Bracket Challenge, along with their details.

> 📘 Good to know
>
> These are examples of the front-end events currently captured in Bracket Challenge. Some events are only sent when the related feature is turned on for your game (for example sharing, leaderboards, sponsors or groups), so not every event will appear in every setup. To confirm the exact list of events for your integration, please reach out to your LiveLike team.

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
        **visit\_page**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user lands on a bracket page.
      </td>
      <td style={{ textAlign: "left" }}>
        `page_name` (welcome\_page, phase1, knockout)
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks user navigation between pages.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **click\_group**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user opens a group. Only sent if the bracket has groups; skipped for a single bracket.
      </td>
      <td style={{ textAlign: "left" }}>
        `group_name` (e.g. group\_a)
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks group opens.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **round\_completed**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user completes a round (e.g. Phase 1, Knockout or Tie-Breaker). Rounds depend on how the bracket is set up.
      </td>
      <td style={{ textAlign: "left" }}>
        `round_name` (group\_name, phase1, knockout, tie-breaker)  
        `is_edit` (boolean)
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks round completion.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **game\_completed**
      </td>
      <td style={{ textAlign: "left" }}>
        Every time the user clicks Submit.
      </td>
      <td style={{ textAlign: "left" }}>
        `total_predictions`  
        `champion` (name of the champion)  
        `is_journey_final_step` (boolean)  
        `is_edit` (boolean; true when the user edits and resubmits)
      </td>
      <td style={{ textAlign: "left" }}>
        Captures bracket submissions.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **edit\_bracket**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user edits the bracket before lock.
      </td>
      <td style={{ textAlign: "left" }}>
        —
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks bracket edits.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **view\_leaderboard**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user views the leaderboard. Only sent if a leaderboard is enabled.
      </td>
      <td style={{ textAlign: "left" }}>
        `rank` (number)
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks leaderboard views.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **click\_share**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user clicks the Share button.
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
        **view\_results**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user views the results popup.
      </td>
      <td style={{ textAlign: "left" }}>
        `total_points`  
        `correct_predictions`  
        `incorrect_predictions`
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks result views.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **click\_how\_to\_play**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user clicks How to Play.
      </td>
      <td style={{ textAlign: "left" }}>
        —
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks help views.
      </td>
    </tr>
  </tbody>
</Table>