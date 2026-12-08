---
title: Bracket Challenge Events
hidden: false
---
Below is a list of analytics events triggered in Bracket Challenge, along with their details.

### **Event List**

| **Event Name** | **Event Trigger Condition** | **Event Properties** *(not included default event properties as outlined [here](https://docs.livelike.com/docs/arcade-analytics))* | **Event Description** |
| :--- | :--- | :--- | :--- |
| **visit\_page** | When the user lands on a bracket page. | `page_name` (welcome\_page, phase1, knockout) | Tracks user navigation between pages. |
| **click\_group** | When the user opens a group. | `group_name` (e.g. mls, liga\_mx) | Tracks group opens. |
| **round\_completed** | When the user completes Phase 1, Knockout or Tie-Breaker. | `round_name` (group\_name, phase1, knockout, tie-breaker)<br />`is_edit` (boolean) | Tracks round completion. |
| **game\_completed** | Every time the user clicks Submit. | `total_predictions`<br />`champion` (name of the champion)<br />`is_journey_final_step` (boolean)<br />`is_edit` (boolean; true when the user edits and resubmits) | Captures bracket submissions. |
| **edit\_bracket** | When the user edits the bracket before lock. | — | Tracks bracket edits. |
| **view\_leaderboard** | When the user views the leaderboard. | `rank` (number) | Tracks leaderboard views. |
| **click\_share** | When the user clicks the Share button. | — | Tracks sharing. |
| **view\_results** | When the user views the results popup. | `total_points`<br />`correct_predictions`<br />`incorrect_predictions` | Tracks result views. |
| **click\_how\_to\_play** | When the user clicks How to Play. | — | Tracks help views. |
