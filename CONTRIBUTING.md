# Contribution Guidelines

Thanks for helping grow this list! Here's how to add a new AI coding tool.

## How to Submit

1. Fork this repository
2. Add a new row to the table in `README.md`
3. Open a pull request

## Table Format

Each row requires:

| Field | Required | Description |
|-------|----------|-------------|
| **Name** | ✅ | Tool name as a markdown link: `[Name](https://url.com)` |
| **Tags** | Optional | Comma-separated tags (see below) |
| **Notes** | Optional | Brief description, e.g. "Built by Anthropic" |
| **Promo** | Optional | Short current free tier, trial, or subsidized offer as a markdown link to an official first-party source |

### Available Tags

- `ide` — Product is primarily an IDE with built-in agent
- `cli` — Terminal-based coding agent
- `own-model` — Uses proprietary LLMs (or fine-tuned OSS models)
- `background` — Async/remote execution without active user steering
- `app-builder` — No-code "vibe coding" web platforms
- `gui` — Graphic interface for orchestrating agents / swarms
- `gateway` — Shared inference provider, not a standalone coding agent
- `oss` — Open source
- `extension` — An extension/plugin for an editor or IDE not owned by the product

## Example

```markdown
| [My Tool](https://mytool.dev/) | cli, background | Built by Acme Corp | [1 month free](https://mytool.dev/promo-terms) |
```

## Guidelines

- Keep entries alphabetically sorted
- Verify the URL works
- Only include publicly available tools
- For promo changes, link an official product, documentation, support, blog, or
  social source directly from the Promo cell and state the date you verified
  the offer in the pull request. Include a concrete end date in the table when
  the vendor publishes one.
