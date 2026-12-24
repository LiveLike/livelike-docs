---
title: iOS SDK 2.122
author: LJupcho Nastevski
hidden: false
published_at: '2026-12-24T16:13:11.406Z'
type: fixed
---
* Fixed an issue that caused non accessible or removed image urls to cause a crash when loading image widgets.
* Fixed an issue that caused `Comments` and `Messages` to not be parsed when new `ChatFilters`  and `CommentFilters` were added. Added multiple filters:
  * ai
  * masked
  * moderator
  * unknown - defaults on an unknown filter.