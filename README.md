# ShipSafe for Claude Code

Independent verification for code you didn't fully write.

This plugin adds [ShipSafe](https://ship-safe.co)'s scanner to your Claude Code
session as an MCP server, so your agent can check the code it just wrote —
in-loop, without leaving the editor. It runs `npx -y @ship-safe/mcp@0.6.5`;
nothing is installed globally, and no secrets are baked into this repository.

## What it does

- **Free local scan, no ShipSafe account.** Runs ShipSafe's full pattern
  engine — every rule, not a sample — against secrets, injection, common
  auth misconfigurations, misconfiguration, and known-CVE dependencies (via
  the OSV database, reading your lockfiles or a pinned `requirements.txt`).
  This works with no login and no limit.
- **AI deep analysis, with a login.** A free ShipSafe account includes one AI
  scan; the monthly plans include more AI scans plus a one-paste fix prompt
  ([pricing](https://ship-safe.co/pricing)) — the one-time Pro Audit plan
  includes one AI scan, run from the web app, but not the fix prompt. The AI
  pass adds
  reasoning-heavy classes a pattern can't see alone: auth logic, IDOR and
  business-logic bugs, with limited cross-file context. Log in from the
  editor (ask your agent — it calls the `shipsafe_login` tool) or from a
  terminal with `npx @ship-safe/cli login`.
- **Scanned files aren't kept.** If you ask to save a scan to your dashboard
  (`upload`) or report a false positive, the flagged finding (title, file,
  line, and a code snippet) is stored in your ShipSafe account. Secrets the
  tool recognizes are redacted (`[REDACTED]`) on your machine, both in what
  your agent sees and in the finding you save or report, and the server
  redacts a saved finding again when it arrives. The AI pass sends whole
  source files as they are. Nothing scanned leaves your machine except
  what's listed in [What it sends, and where](#what-it-sends-and-where).

## What it cannot find

ShipSafe reports what it found and what it could not check — never that your
app is "secure." Specifically:

- **The free pattern layer is deliberately high-precision, low-recall.** It
  misses a large share of real bugs by design. The AI pass catches more and
  gives up some precision to do it.
- **No AI reasoning without a login on a free account** — but on any paid
  plan, including the one-time Pro Audit, every scan asks for the AI pass
  automatically, and it runs for as long as the plan has AI scans left (see
  [What it sends, and where](#what-it-sends-and-where)). Logic bugs, IDOR,
  and business-logic auth flaws are reasoning classes the pattern layer
  cannot see by itself.
- **Live checks reach further than the URL you point them at, once you opt
  in.** By default, the server sends read-only GET requests only to an app
  URL you give it and confirm you own (`shipsafe_dast`, `shipsafe_scan_url`).
  `shipsafe_scan_api` is disabled by default — it does nothing until the
  operator sets `SHIPSAFE_MCP_ALLOW_ACTIVE_API=true`. With
  `validateSecrets: true` **and** the operator's
  `SHIPSAFE_MCP_ALLOW_ACTIVE_PROBE=true` both set, `shipsafe_scan_url` also
  contacts back ends named inside your app's own JS bundle — a Supabase
  project, a Firebase Realtime Database, `firestore.googleapis.com` — and one
  of those calls (an RPC function the bundle references) is a real POST, not
  a read-only request. See [What it sends, and where](#what-it-sends-and-where)
  for the full list.
- **A full scan skips dot-directories** (`.vscode/`, `.storybook/`, etc.),
  except the workflows, composite actions and `copilot-instructions.md`
  under `.github/`. Name a path directly (e.g.
  `paths: [".storybook/main.ts"]`) to scan it anyway.
- **A file named exactly `.env` or `.env.local` is never read** — it has no
  file extension, so it never matches a supported language.
- **Files over 1 MB, symlinks, and gitignored files are skipped.** Lockfiles
  are the exception: they are read up to 5 MB, gitignored or not.
- **The AI pass sees at most 100 files, 100 KB each, 4 MB total per scan.**
- **Not a replacement for a professional security audit.**

Setup for other editors: <https://ship-safe.co/docs/mcp>.

## What it sends, and where

The free local scan sends your dependencies' package names and versions to
`api.osv.dev`, with no login required — that runs on every scan that finds a
lockfile or a `requirements.txt` with pinned versions. When one of them has a
known flaw with a CVE number, the scan also looks that number up in two
public lists (the second row below). Everything else happens only when you
take the specific action described, with one exception: the AI pass is
automatic on a paid plan, not opt-in. Read that row carefully.

- **Package names and versions**, read from your lockfiles or a pinned
  `requirements.txt`, go to `api.osv.dev` for the dependency/CVE check, on
  every scan, with no login required.
- **CVE numbers** of known flaws in your dependencies go to `api.first.org`,
  which answers how likely each one is to be exploited. In the same step the
  scan downloads CISA's public list of exploited flaws from `www.cisa.gov`;
  that request says nothing about your project. Neither needs a login.
- **Source file contents** go to `ship-safe.co/api/cli/ai-scan` for the AI
  pass — capped at 100 files, 100 KB each, 4 MB total per scan. A full scan
  can also send a short record of each local finding (rule, weakness type,
  file, line, severity and a hash of its text), so the answer adds only what
  the local scan missed. On a free account this only happens with `ai: true`.
  **On any paid plan — including the one-time Pro Audit — it happens
  automatically on every scan**, unless you pass `ai: false`. Once the plan's
  AI scans are used up, the files still go out, but only the pattern rules
  run on them, and the answer says so. An AI scan you bought on its own, the
  Pro Audit's included, is never spent from here: run it in the web app.
  `shipsafe_fix_prompt` triggers the AI pass too: it runs a full AI scan
  first, using one of your plan's AI scans, before it generates the prompt.
- **Findings** go to `ship-safe.co/api/cli/scan`, only if you ask to save a
  scan to your dashboard (`upload: true`); the stored finding includes a
  code snippet (up to 10,000 characters), with the secrets the tool
  recognizes redacted before it is sent and again before it is stored, plus
  your local project path.
- **A redacted code snippet** goes to `ship-safe.co/api/cli/false-positive`,
  only when `shipsafe_report_false_positive` is called (requires login).
- **Login** uses the device flow: `ship-safe.co/api/cli/device-code` and
  `/device-token`, then `/api/cli/profile` to check your plan and AI quota.
- **Live-probe targets** (`shipsafe_dast`, `shipsafe_scan_url`,
  `shipsafe_scan_api`) get requests only to the URL you give them and confirm
  you own — with one exception. With `validateSecrets: true` **and** the
  operator's `SHIPSAFE_MCP_ALLOW_ACTIVE_PROBE=true` both set,
  `shipsafe_scan_url` also follows back-end references it finds inside your
  app's own JS bundle: the Supabase project named there (table reads, a
  storage-bucket listing, and calling any RPC function the bundle
  references — a real POST that runs the function, not a read-only request),
  the Firebase Realtime Database, and `firestore.googleapis.com`. These are
  not limited to the URL you supplied.
- **`shipsafe_scan_api` with `login`** POSTs each test account's email and
  password to the Supabase Auth URL or `loginUrl` you supply, to obtain a
  token for the IDOR/BOLA checks.
- **Credential providers** (OpenAI, Stripe, GitHub, SendGrid, Slack, GitLab)
  get one read-only call each, only when `validateSecrets: true` is set on
  `shipsafe_scan_url` **and** the operator has also set
  `SHIPSAFE_MCP_ALLOW_ACTIVE_PROBE=true` — to check whether a key already
  leaked in your deployed bundle still works.
- **Local writes, never sent anywhere:** your login token at
  `~/.shipsafe/token.json` (mode `0600`), and per-directory scan-diff
  snapshots (finding keys only, no code) at `~/.shipsafe/mcp-history/`.

### All 9 tools

| Tool | What it does | Network |
|---|---|---|
| `shipsafe_scan` | Pattern + dependency scan of local source; AI deep scan with login | Free/no login: local + `api.osv.dev`, plus `api.first.org` and `www.cisa.gov` when a dependency has a known CVE. Free account: source files → `ship-safe.co/api/cli/ai-scan` only with `ai:true`. **Any paid plan: automatic**, unless `ai:false`. |
| `shipsafe_fix_prompt` | Generates one paste-ready fix prompt for every finding (needs a login on a monthly plan) | Runs a full AI scan first (source files → `ship-safe.co/api/cli/ai-scan`, uses one of your plan's AI scans), then redacted findings → `ship-safe.co/api/cli/fix-prompt` |
| `shipsafe_status` | Shows login state, plan, and AI scan quota | `ship-safe.co/api/cli/profile`, if logged in |
| `shipsafe_scan_history` | Scans local git history for secrets that were committed and later deleted from HEAD | Local only — reads git history with `git`, never writes or pushes |
| `shipsafe_dast` | Probes a live app you point it at: security headers, cookie flags, CORS, leaked stack traces | The URL you provide; forced-browsing paths (`/.env`, `/admin`, …) only with the operator's `SHIPSAFE_MCP_ALLOW_ACTIVE_PROBE=true` |
| `shipsafe_scan_url` | DAST probe plus fetches deployed client JS bundles to find leaked secrets and exposed source maps | The URL you provide and its JS assets; with `validateSecrets:true` **and** the operator's `SHIPSAFE_MCP_ALLOW_ACTIVE_PROBE=true`, also the 6 credential providers below, plus any Supabase/Firebase/Firestore back end named in the bundle (one call is a real POST, not read-only) |
| `shipsafe_report_false_positive` | Reports a wrong finding to ShipSafe's shared false-positive database | Redacted snippet → `ship-safe.co/api/cli/false-positive` |
| `shipsafe_scan_api` | Tests a live API you own for IDOR/BOLA using two disposable test-account tokens, or two test-account logins | The API base URL you provide, using the tokens you supply; with `login`, first POSTs each test account's email and password to the Supabase Auth URL or `loginUrl` you give it; requires the operator's `SHIPSAFE_MCP_ALLOW_ACTIVE_API=true` |
| `shipsafe_login` | Device-flow login, so the CLI and this server share one session | `ship-safe.co/api/cli/device-code`, `/device-token`; writes `~/.shipsafe/token.json` |

## Install

Requires Node.js 18+, with `npx` on your `PATH`.

**1. From this repo's marketplace:**

```
claude plugin marketplace add Tgoldi/shipsafe-claude-plugin
claude plugin install shipsafe@shipsafe
```

**2. From Anthropic's directory**, once this listing is live: add it from
**Customize → Plugins** on claude.ai. It then reaches Claude Code as
`shipsafe@synced`. A local MCP server like this one only loads in Claude Code
and in a Cowork session running on your own computer — it does nothing in
claude.ai Chat.

**For local development, without a marketplace, for one session:**

```
claude --plugin-dir ./shipsafe-claude-plugin
```

If you already have a manual `claude mcp add shipsafe` entry from before this
plugin existed, remove it first — otherwise the tools load twice.

Once installed, ask your agent: *"scan this project with ShipSafe and fix
what it finds."*

## Configuration

No configuration or API key is required for the free local + dependency
scan. Every setting below is an environment variable. The server runs over
stdio and inherits your shell's environment variables, so set it before
starting Claude Code, not in a tool call. A plugin install has no MCP-config
file of its own to edit; export the variable in your shell profile, or in
the terminal you launch Claude Code from.

- `SHIPSAFE_MCP_ALLOW_ACTIVE_PROBE=true` — let `shipsafe_dast` and
  `shipsafe_scan_url` make unsolicited requests: forced-path probing, live
  credential checks, and, for `shipsafe_scan_url` with `validateSecrets:true`,
  contacting a Supabase/Firebase/Firestore back end named in the target's own
  JS bundle.
- `SHIPSAFE_MCP_ALLOW_PRIVATE_HOSTS=true` — let those same tools probe a
  localhost or private-network target.
- `SHIPSAFE_MCP_ALLOW_ACTIVE_API=true` — let `shipsafe_scan_api` send your
  test bearer tokens to the target base URL you supply.

Each is off by default and can only be turned on by a human editing their own
shell or MCP client config — never by anything a tool call or scanned file
can set.

## License

This plugin — the manifest and MCP configuration in this repository — is MIT
licensed (see [LICENSE](./LICENSE)). It contains no ShipSafe source code: it
runs the published `@ship-safe/mcp` npm package, which is proprietary and
licensed under ShipSafe's Terms (<https://ship-safe.co/terms>); only this
wrapper is MIT.

## Support

<support@ship-safe.co> · <https://ship-safe.co>
