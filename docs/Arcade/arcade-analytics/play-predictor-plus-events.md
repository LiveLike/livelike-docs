---
title: Play Predictor+ Events
hidden: false
---
Below is a list of analytics events triggered in Play Predictor+, along with their details.

### **Event List**

| **Event Name** | **Event Trigger Condition** | **Event Properties** *(not included default event properties as outlined [here](https://docs.livelike.com/docs/arcade-analytics))* | **Event Description** |
| :--- | :--- | :--- | :--- |
| **session\_start** | When the user starts a web session. | — | Marks the beginning of a session. |
| **session\_stop** | When the user exits the web session. | `duration` (in seconds) | Tracks the total session length. |
| **visit\_page** | When the user visits any page. | `page_name` (upcoming, results, leaderboard) | Tracks user navigation between pages. |
| **view\_fixture** | When the user views a fixture card. | `fixture_details` (team names, date, start time)<br />`fixture_state` (predict\_now, edit\_now, awaiting\_results, view\_results, locked)<br />`ll_program_name`<br />`ll_program_id` | Captures when users view match fixtures. |
| **widget\_interacted** | When the user submits a response to a question. | `widget_type` (image prediction, text quiz, text\_poll)<br />`widget_state` (active, submitted, expired, result)<br />`question_type` (head-to-head, slider, match score)<br />`question_name`<br />`option_index` (starts from 1)<br />`option_submitted`<br />`fixture_id`<br />`fixture_name`<br />`ll_program_name`<br />`ll_program_id` | Captures each answer the user submits. |
| **nickname\_change** | When the user confirms a nickname change (if applicable). | `source_page` (welcome, profile)<br />`old_name`<br />`new_name` | Logs nickname changes. |
| **game\_completed** | When the user clicks submit prediction. | `fixture_details` (team names, date, start time)<br />`fixture_state` (play, edit\_prediction)<br />`total_questions` (number)<br />`ll_program_name`<br />`ll_program_id` | Tracks submissions. `play` = first submission, `edit_prediction` = resubmission after editing. |
