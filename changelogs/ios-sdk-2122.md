---
title: iOS SDK 2.122
author: LJupcho Nastevski
hidden: false
published_at: '2026-12-24T16:13:11.406Z'
type: fixed
---
* Fixed a crash that could occur when an image widget's image URL was unavailable or did not return a valid image.
* Fixed an issue where chat messages and comments with an unrecognized filter type failed to parse.
* Added new `ChatFilter` and `CommentFilter` cases:
  * `ai` - filtered by AI moderation
  * `moderator` - filtered by a moderator
  * `masked` - content has been masked
  * `unknown` - fallback for filter types this SDK version does not recognize