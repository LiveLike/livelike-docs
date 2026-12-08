---
title: Play Predictor+ Events
hidden: false
---
Below is a list of analytics events triggered in Play Predictor+, along with their details.

> 📘 Good to know
>
> These are examples of the front-end events currently captured in Play Predictor+. Some events are only sent when the related feature is turned on for your game (for example sharing, leaderboards, sponsors or groups), so not every event will appear in every setup. To confirm the exact list of events for your integration, please reach out to your LiveLike team.

**Note:** For a practical implementation reference, explore our [demo](https://stackblitz.com/edit/predictor-plus), where event listeners have been integrated and forwarded to Google Analytics (GA).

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
        `page_name` (upcoming, results, leaderboard)
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks user navigation between pages.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **view\_fixture**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user views a fixture card.
      </td>
      <td style={{ textAlign: "left" }}>
        `fixture_details` (team names, date, start time)  
        `fixture_state` (predict\_now, edit\_now, awaiting\_results, view\_results, locked)  
        `ll_program_name`  
        `ll_program_id`
      </td>
      <td style={{ textAlign: "left" }}>
        Captures when users view match fixtures.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        **widget\_interacted**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user submits a response to a question.
      </td>
      <td style={{ textAlign: "left" }}>
        `widget_type` (image prediction, text quiz, text\_poll)  
        `widget_state` (active, submitted, expired, result)  
        `question_type` (head-to-head, slider, match score)  
        `question_name`  
        `option_index` (starts from 1)  
        `option_submitted`  
        `fixture_id`  
        `fixture_name`  
        `ll_program_name`  
        `ll_program_id`
      </td>
      <td style={{ textAlign: "left" }}>
        Captures each answer the user submits.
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
        **game\_completed**
      </td>
      <td style={{ textAlign: "left" }}>
        When the user clicks submit prediction.
      </td>
      <td style={{ textAlign: "left" }}>
        `fixture_details` (team names, date, start time)  
        `fixture_state` (play, edit\_prediction)  
        `total_questions` (number)  
        `ll_program_name`  
        `ll_program_id`
      </td>
      <td style={{ textAlign: "left" }}>
        Tracks submissions. `play` = first submission, `edit_prediction` = resubmission after editing.
      </td>
    </tr>
  </tbody>
</Table>