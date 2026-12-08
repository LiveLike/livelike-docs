---
title: MatchUp Events
hidden: false
---
Below is a list of analytics events triggered in MatchUp, along with their details.

### **Event List**

| **Event Name** | **Event Trigger Condition** | **Event Properties** *(not included default event properties as outlined [here](https://docs.livelike.com/docs/arcade-analytics))* | **Event Description** |
| :--- | :--- | :--- | :--- |
| **session\_start** | When the user starts a web session. | `session_id` | Marks the beginning of a session. |
| **session\_stop** | When the user exits the web session. | `session_id`<br />`duration` (in seconds)<br />`attempts_used` (number) | Tracks the total session length. |
| **click\_play** | When the user starts the game. | `source_screen` (main\_menu, result\_screen)<br />`game_mode` (daily, random)<br />`top_win_streak` (number)<br />`play_streak` (number)<br />`games_played` (number)<br />`games_won` (number)<br />`best_try` (number) | Tracks when the user starts playing. |
| **game\_completed** | When the game is over. | `lives_left` (attempts remaining)<br />`game_mode`<br />`top_win_streak`<br />`play_streak`<br />`games_played`<br />`games_won`<br />`best_try`<br />`guess_result` (correct, incorrect)<br />`is_journey_final_step` (boolean) | Captures when the game is over. |
| **click\_share** | When the user clicks the Share button after the game is over. | — | Tracks sharing. |
| **click\_stats** | When the user opens stats. | `game_mode`<br />`top_win_streak`<br />`play_streak`<br />`games_played`<br />`games_won`<br />`best_try` | Tracks when the user opens stats. |
| **visit\_page** | When the user visits a page. | `page_name` (leaderboard) | Tracks user navigation between pages. |
| **click\_button** | When the user clicks an in-game button. | `button_name` (clear, shuffle, hint) | Tracks in-game button use. |

> 📘
>
> All MatchUp events also send `game_date` (the date of the puzzle being played).
