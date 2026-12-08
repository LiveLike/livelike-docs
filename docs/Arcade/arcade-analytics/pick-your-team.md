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

> **Note:** For a practical implementation reference, explore our [demo](https://stackblitz.com/edit/vitejs-vite-g5txt3ae?file=package.json), where event listeners have been integrated and forwarded to Google Analytics (GA).

### **Event List**

| **Event Name** | **Event Trigger Condition** | **Event Properties** *(not included default event properties as outlined [here](https://docs.livelike.com/docs/arcade-analytics))* | **Event Description** |
| :--- | :--- | :--- | :--- |
| **session\_start** | When the user lands on the welcome page, the fixture screen or the playground. | — | Marks the beginning of a session. |
| **session\_stop** | When the user exits the web session. | `duration` (in seconds) | Tracks the total session length. |
| **visit\_page** | When the user visits any page. | `page_name` (welcome, team\_selection, team\_fixture, playground) | Tracks user navigation between pages. `team_fixture` = team selection confirmation screen, `playground` = timeline / questions feed. |
| **view\_fixture** | When the user views a fixture card. | `fixture_details` (team names, date, start time)<br />`fixture_state` (predict\_now, edit\_now, awaiting\_results, view\_results, locked)<br />`ll_program_name`<br />`ll_program_id` | Captures when users view fixtures. |
| **start\_create\_team** | When the user first adds a player. | `team_name` (custom name of the team)<br />`choosen_team` (name of the team, e.g. Chelsea)<br />`fixture_detail`<br />`fixture_name`<br />`fixture_id`<br />`tournament_name`<br />`tournament_calendar_id` | Tracks the start of team creation. |
| **team\_player\_picked** | When the team is saved by the user. | `position`<br />`player_name`<br />`fixture_name`<br />`fixture_id`<br />`tournament_name`<br />`tournament_calendar_id` | Captures each player picked and their position. |
| **game\_completed** | When the user saves the created team. | `team_name`<br />`choosen_team`<br />`fixture_detail`<br />`time_spent` (time from start\_create\_team to team saved)<br />`selected_players` (list of selected players)<br />`is_journey_final_step` (boolean)<br />`fixture_name`<br />`fixture_id`<br />`tournament_name`<br />`tournament_calendar_id` | Captures when the user has finalized the team. |
| **click\_share** | When the user clicks the Share button after game over. | `fixture_name`<br />`fixture_id`<br />`tournament_name`<br />`tournament_calendar_id` | Tracks sharing of created teams. |
| **click\_download** | When the user clicks the Download button after game over. | `fixture_name`<br />`fixture_id`<br />`tournament_name`<br />`tournament_calendar_id` | Tracks when users download the final team. |
| **click\_edit** | When the user clicks the Edit button after game over. | `fixture_name`<br />`fixture_id`<br />`tournament_name`<br />`tournament_calendar_id` | Tracks when users edit previously created teams. |
