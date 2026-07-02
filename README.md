# opportunity_miner API Access Request

This repository is a public, review-safe description of `opportunity_miner`, a non-commercial local MVP testing app requesting read-only Reddit Data API access.

The full local development source is not published here because the current request is for API access review, not public product distribution. Source code can be provided to Reddit for review if required.

## Request Summary

- Reddit operator account: `/u/severalbutcheraprons`
- App/request name: `opportunity_miner`
- Requested User-Agent: `windows:opportunity_miner:v0.1.0 (by /u/severalbutcheraprons)`
- Local test dashboard: `http://localhost:3180`
- Requested access: read-only Reddit Data API access for manually triggered local tests
- Initial test subreddits: `r/shopify`, `r/ecommerce`, `r/smallbusiness`

## Non-Commercial Local Testing

This request is for local MVP testing only.

The app is not public, not monetized, not offered as a subscription service, and not used to provide Reddit data access, reports, or services for fees.

## What The App Does

`opportunity_miner` tests a compliance-gated workflow for selected public subreddit research. During a local test, the operator manually chooses a niche/topic, subreddits, timeframe, and search modes. The app then uses read-only API access to retrieve selected public search results and record a local audit trail.

The local workflow is intended to test:

- OAuth access
- descriptive User-Agent use
- low-volume read-only query execution
- rate-limit header handling
- deletion/unavailable-content handling
- evidence links and minimal excerpts
- local audit logging

## What The App Does Not Do

The app does not:

- post
- comment
- vote
- send messages
- moderate communities
- automate engagement
- manipulate Reddit features
- collect private data
- profile individual Redditors
- infer sensitive traits
- use Reddit content for AI model training or fine-tuning

## Devvit Fit

This is not a Reddit-native community app, game, mod tool, post/comment experience, or interactive subreddit feature.

The required capability is external OAuth-based, read-only Data API access for selected public subreddit searches and permalink-backed local audit records. The app does not need Devvit hosting, Reddit-native UI, realtime events, community settings, moderation actions, Redis storage, or in-app purchases.
