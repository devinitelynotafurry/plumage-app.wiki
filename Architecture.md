# Architecture

Stack: Kotlin, Jetpack Compose, Material 3, Room, Hilt, Retrofit/OkHttp, Coil, Jetpack DataStore, Compose Navigation.

## Rate limiter placement

The rate limiter lives at the **repository layer**, not as an OkHttp interceptor.

An interceptor sits below Coil in the request path, so it would throttle image loads along with API calls, stalling the swipe UI every time a thumbnail needs to load. Putting the limiter in the repository means it only gates calls to the e926 API (search, post lookup) and leaves image fetches on their own unthrottled OkHttp client.

## Client-side format filtering

Format filtering (webm/gif/etc.) is applied client-side after the response comes back, not as a `type:` tag in the query.

e926 caps queries at six tags. Every filter tag spent on format is a tag not available for the user's actual search intent (species, rating modifiers the user cares about, `order:`). Filtering post-fetch trades a bit of wasted bandwidth on filtered-out posts for keeping the tag budget free.

## Tag budget computation

The six-tag limit isn't a static allocation. It's computed dynamically per request:

- `order:` (if set) consumes one slot
- active client-selected filter tags consume slots
- remaining slots go to the user's search/preference tags

This has to be recalculated on every request since which tags are "overhead" changes with what the user has toggled.

## Nullability: `file.url`

e926's API returns `file.url` as nullable then it's null for deleted or restricted posts. Every consumer of the post model has to treat this as an absent-image case (skip, placeholder, or filter out) rather than assuming a URL is always present. This is a real API behavior, not defensive-programming overkill.

## Why the commit history is sparse

The app was built and iterated on locally before the GitHub repo was created, so the history doesn't show the incremental development. The README's technical depth and this page are the better signal of how the app was actually built.