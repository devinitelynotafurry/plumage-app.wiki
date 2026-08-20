# Plumage

Plumage is a swipe-based art discovery client for [e926](https://e926.net/), the SFW furry art platform. Swipe through posts Tinder-style, build tag preferences as you go, and browse without an account.

**Repo:** [devinitelynotafurry/plumage-app](https://github.com/devinitelynotafurry/plumage-app)
**License:** Apache-2.0
**Platform:** Android (Kotlin, Jetpack Compose)

## Wiki contents

* [[Architecture]] — why the app is built the way it is: rate limiter placement, tag budget math, client-side filtering
* [[Setup]] — building and running the project locally
* [[Contributing]] — how to submit changes
* [[FAQ]] — common questions about scope, auth, and data handling

## Quick facts

* No account required. Public e926 posts need no auth key.
* No tracking. All preference and history data stays on-device (DataStore/Room).
* Six-tag budget per request, computed dynamically to account for `order:` and active filter tags.