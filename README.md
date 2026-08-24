# Tencent Cloud API Skill (tcapi)

An agent skill for calling **Tencent Cloud APIs** via `tccli` — query, create, and manage 200+ cloud products (CVM, COS, CBS, VPC, TKE, MPS, …) from any AI coding agent that supports markdown-based skills (Claude Code, OpenClaw, Cursor, etc.).

English translation of the original [`tencentcloud-api-skill`](https://clawhub.ai/tencent-adm/skills/tencentcloud-api-skill) published by Tencent's open-source org ([@tencent-adm](https://clawhub.ai/tencent-adm)) on ClawHub. Original license: **MIT-0**.

## One-shot install (Claude Code)

Run inside Claude Code:

```
/plugin marketplace add yoosful/tencentcloud-api-skill
/plugin install tcapi@tencentcloud-api-skill
```

Then authenticate once (browser OAuth):

```sh
tccli auth login
```

That's it — ask things like *"list my CVM instances in Singapore"* or *"create a COS bucket"*.

## Alternative: universal installer

```sh
npx skills add yoosful/tencentcloud-api-skill
```

## Alternative: manual install

```sh
git clone --depth 1 https://github.com/yoosful/tencentcloud-api-skill.git
mkdir -p ~/.claude/skills
cp -r tencentcloud-api-skill/skills/tcapi ~/.claude/skills/
```

## What it does

The skill teaches the agent a disciplined 4-step workflow instead of blindly calling APIs:

1. **Look up docs first** — search Tencent Cloud's official documentation cache (`cloudcache.tencentcs.com`) with curl + grep to discover service names, actions, best practices, and data structures
2. **Credentials** — browser-based OAuth via `tccli auth login`, with a security red line: never ask for or print SecretId/SecretKey
3. **Call the API** — `tccli <service> <Action> [--param value ...] [--region <region>]`, JSON for complex parameters, rate-limit awareness (10 req/s default)
4. **Handle errors** — a lookup table for common error codes (`AuthFailure.*`, `InvalidParameterValue`, `RequestLimitExceeded`, …)

## Files

```
├── .claude-plugin/          # Claude Code plugin marketplace manifests
├── skills/tcapi/
│   ├── SKILL.md             # Main skill card (English)
│   └── references/
│       ├── install.md       # How to install tccli
│       ├── refs.md          # Documentation lookup procedure
│       └── auth.md          # Credential configuration (OAuth, multi-account)
└── LICENSE                  # MIT-0
```

## Example usage

Once installed, ask your agent things like:

- "List my CVM instances in Singapore"
- "Create a COS bucket and enable versioning"
- "What MPS actions are available for media processing?"

The agent will look up the correct action in the official docs before calling it.

## License

MIT-0 (same as the original). Attribution to Tencent / @tencent-adm appreciated but not required.
