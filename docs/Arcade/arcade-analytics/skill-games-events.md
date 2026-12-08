---
title: Skill Games Events
hidden: false
---
Below is a list of analytics events triggered in Skill Games, along with their details.

### **Event List**

| **Event Name** | **Event Trigger Condition** | **Event Properties** *(not included default event properties as outlined [here](https://docs.livelike.com/docs/arcade-analytics))* | **Event Description** |
| :--- | :--- | :--- | :--- |
| **visit\_game** | When the user lands on the game's home screen. | `game_id`<br />`game_name`<br />`attempt_id`<br />`source` (welcome\_screen, result\_screen) | Tracks game visits. |
| **play\_game** | When a game starts. | `game_id`<br />`game_name`<br />`attempt_id` | Tracks when the user starts playing. |
| **game\_prop** | On every in-game action (for example every ball kicked or shot taken). | `game_name`<br />`score` (current score)<br />`lives_left` (attempts remaining; -1 if the game has no lives)<br />`tap_counter` (resets on Play Again) | Tracks in-game actions. Required for games with leaderboards or points. |
| **level\_start** | When a level starts playing (after any intro or countdown). | `level_id` (string)<br />`level_number` (1-based position)<br />`level_count` (total levels)<br />`try_number` (Nth start of this level in the current attempt; resets on Play / Play Again)<br />`misc_data` (string array of game-specific key:value pairs, e.g. `objects_total:100`) | Tracks the start of each level. |
| **level\_end** | When a level ends: completed, failed or abandoned. | `level_id`<br />`level_number`<br />`try_number`<br />`outcome` (won, lost, quit)<br />`score`<br />`duration` (in seconds)<br />`misc_data` (e.g. `objects_found:12`) | Captures the result of each level. |
| **submit\_score** | When the game is over. | `score`<br />`game_id`<br />`game_name`<br />`attempt_id`<br />`tap_counter`<br />`duration` (in seconds) | Captures the final score of an attempt. |
| **attempt\_quit** | When the user quits an attempt before it ends. | `score_value`<br />`game_id`<br />`game_name`<br />`attempt_id`<br />`duration` (in seconds) | Tracks abandoned attempts. |
| **click\_share** | When the user clicks the Share button after the game is over (if enabled). | — | Tracks sharing. |
| **nickname\_change** | When the user confirms a nickname change (if applicable). | `source_page` (welcome, profile)<br />`old_name`<br />`new_name` | Logs nickname changes. |
| **visit\_page** | When the user visits any page. | `page_name` (e.g. leaderboard, end screen) | Tracks user navigation between pages. |
| **click\_button** | When the user clicks a button. | `button_name` | Tracks other button clicks. |
