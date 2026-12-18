---
title: Android SDK 3.1.0
author: Viktor Manev
hidden: false
published_at: '2026-12-18T13:05:23.739Z'
---
## Improvements

- Updated `sdk.reaction().getUserReactionsCount()` to include the current user's access token by default. This enables personalized reaction counts with `selfReactedUserReactionId` across multiple reaction spaces without creating individual reaction sessions.
- This change brings Android in line with iOS for retrieving personalized reaction counts across multiple reaction spaces in a single request.

### Authentication Changes

The reaction count API was originally designed to support anonymous access, allowing integrators to retrieve aggregate reaction counts without sending a user access token.

With the introduction of `setGetRequestInterceptor()`, integrators now have more granular control over authentication and can selectively enable anonymous requests for any supported GET endpoint by removing the authorization header.

For example, to retrieve reaction counts anonymously:

```kotlin
sdk.setGetRequestInterceptor { request ->
    if (request.url.encodedPath == "/api/v1/user-reactions-count/") {
        request.headers.removeAuth()
    }
}
```

This approach provides consistent authentication behavior across the SDK while preserving the flexibility to make anonymous requests where supported.

### Breaking Changes

- Removed the deprecated `reactionSpaceId` parameter from `GetUserReactionsCountRequest`. Use `reactionSpaceIds` for both single and multiple reaction spaces.