---
title: Daily Jigsaw Puzzle Events
hidden: false
---
Below is a list of analytics events triggered in Daily Jigsaw Puzzle, along with their details.

### **Event List**

| **Event Name** | **Event Trigger Condition** | **Event Properties** *(not included default event properties as outlined [here](https://docs.livelike.com/docs/arcade-analytics))* | **Event Description** |
| :--- | :--- | :--- | :--- |
| **session\_start** | Once per session, after the game instance loads and before any screen renders. | `game_date` (YYYY-MM-DD; empty at this point because the puzzle has not loaded yet)<br />`language` (active locale, defaults to `en`) | Marks the beginning of a session. |
| **session\_stop** | Once per session, on page unload or component unmount, whichever happens first. | `duration` (in seconds since session\_start)<br />`game_date`<br />`language` | Tracks the total session length. |
| **click\_play** | When the user taps Start on the Welcome screen. | `source_screen` (welcome)<br />`cols` (number of puzzle columns)<br />`rows` (number of puzzle rows)<br />`image_url` (URL of today's puzzle image)<br />`game_date`<br />`language` | Tracks when the user starts playing. |
| **game\_completed** | Once when a live run ends (solved or timed out). Not sent when an already-completed puzzle is restored after a page reload. | `outcome` (solved, timeout)<br />`moves` (number)<br />`score` (number; 0 on a timeout)<br />`duration_seconds` (number)<br />`cols`<br />`rows`<br />`image_url`<br />`game_date`<br />`language` | Captures the result of each run. |
| **click\_share** | When the user taps Share and the share action resolves. | `share_result` (shared, copied, failed)<br />`source_screen` (welcome, result)<br />`game_date`<br />`language` | Tracks sharing. `shared` = native share sheet completed, `copied` = copied to clipboard, `failed` = clipboard copy also failed. |
| **language\_switched** | When the user confirms a language change in Settings. | `language` (the newly selected locale)<br />`game_date` | Tracks language changes. |
| **visit\_page** | When the user opens a screen or modal. Sent only when the screen actually changes. | `page_name` (how\_to\_play, leaderboard, stats, game\_screen)<br />`game_date`<br />`language` | Tracks navigation. `game_screen` is sent again when a modal is closed. Opening Settings is not tracked. |
| **click\_button** | When the user taps a button not covered by the events above. | `button_name` (mute, unmute, stats, daily, weekly, monthly, linked\_leaderboard, load\_more, previous\_day, next\_day)<br />`game_date`<br />`language` | Tracks other button taps: sound toggle, stats icon, leaderboard tabs, leaderboard Load More, and the date arrows on the Welcome screen. |
