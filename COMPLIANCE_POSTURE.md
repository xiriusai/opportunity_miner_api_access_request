# Compliance Posture

`opportunity_miner` is designed to keep live Reddit access blocked unless the local compliance gate is explicitly approved and runtime access is intentionally enabled.

## Defaults

- Reddit live access disabled by default
- LLM extraction disabled by default
- No Reddit author identifiers stored by default
- No AI training or fine-tuning on Reddit content
- No posting, voting, commenting, messaging, or moderation actions

## Evidence Handling

For local testing, evidence records are designed to retain only what is needed for audit and operator review:

- subreddit
- search query
- timeframe
- permalink
- evidence status
- short excerpt when allowed
- deletion/unavailable status

Deleted, removed, or unavailable content should be removed or marked unavailable according to Reddit requirements and the approved access terms.

## Privacy Boundary

The app analyzes repeated market-level patterns in public discussions. It is not intended to analyze, score, rank, identify, or profile individual Redditors.

## Commercial Boundary

This request is for non-commercial local MVP testing only. Any public, paid, subscription, customer-facing, or commercial use would require separate Reddit permission or approval before live Reddit access is used for that purpose.
