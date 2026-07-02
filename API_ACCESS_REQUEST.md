# Reddit Data API Access Request

## Subject

Non-commercial Data API access request for `opportunity_miner` local MVP testing

## Request

I am requesting non-commercial Reddit Data API access for local MVP testing of an app named `opportunity_miner`.

The app is operated only by my developer account `/u/severalbutcheraprons`. It is not public, not monetized, not offered as a subscription service, and not used to provide reports or data access for fees.

The app will only read selected public subreddit search results when I explicitly run a local test. It will not post, comment, vote, message users, manipulate Reddit features, profile individual Redditors, infer sensitive traits, or use Reddit content for AI model training or fine-tuning.

## Purpose

The purpose is to test compliance-gated software mechanics:

- OAuth access
- rate-limit handling
- deletion/unavailable-content handling
- evidence links
- minimal excerpts
- audit logging

## Requested User-Agent

```text
windows:opportunity_miner:v0.1.0 (by /u/severalbutcheraprons)
```

## Initial Test Scope

Initial local tests will focus on selected public subreddit searches for:

- `r/shopify`
- `r/ecommerce`
- `r/smallbusiness`

Example test topic:

```text
customer support pain points for Shopify and small ecommerce store owners
```

## Data Budget

The app requests only eligible free Reddit Data API access for local testing. The local app will enforce a lower safety ceiling, proposed at 60 QPM or less, and will monitor Reddit rate-limit headers.

## Devvit Limitation

This app cannot be built as a Devvit app because it is not an on-platform Reddit community app. It is an external local development tool that needs read-only Data API access for selected public subreddit search tests. It does not create Reddit-native UI, does not run inside a community, does not post or modify Reddit content, and does not need Devvit hosting, UI toolkit, realtime events, community settings, Redis storage, moderation actions, or in-app purchases.
