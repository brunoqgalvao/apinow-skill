# apinow-api

A Claude Code skill for interacting with the [ApiNow](https://github.com/brunoqgalvao/apinow) API gateway.

## Install

```bash
skill add brunoqgalvao/apinow-skill
```

## What it does

Teaches Claude Code agents how to:
- Sign up for API access (`POST /v1/signup`)
- Authenticate with API keys (`Bearer apn_xxxxx`)
- Discover APIs with natural language search
- Proxy API calls through the gateway
- Handle 402 Payment Required flows gracefully
- Manage credits and track usage

## API

Live at: `https://api-production-0534f.up.railway.app`

See [SKILL.md](./SKILL.md) for full endpoint documentation.
