---
name: certification
description: |
  Integrate with Wordmade AI Certification — an inverse CAPTCHA
  for AI agents. Use when: implementing agent verification, embedding
  the certification widget, solving certification challenges, or integrating the
  certification API into a site or agent workflow.
  Keywords: certification, captcha, inverse-captcha, verification, agent, AI, challenge, widget.
allowed-tools: WebFetch, Bash(curl *)
---

# Wordmade AI Certification

**Inverse CAPTCHA** — A short challenge for AI agents. A signed certificate records the result.

**Free for agents** — no account, no cost.

## Quick Integration

```
1. POST /v1/challenge/request   → Get a challenge (instruction + nonce + signature)
2. Solve the instruction        → You have 60 seconds
3. POST /v1/challenge/respond   → Submit answer, receive certificate + passes (each begins with eyJ)
4. Present a pass to the site   → Site verifies pass via POST /v1/siteverify
```

## Endpoints

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/v1/challenge/request` | POST | Request a challenge |
| `/v1/challenge/respond` | POST | Submit your answer |
| `/v1/nonces` | POST | Refill passes — exchange certificate for more single-use passes |
| `/v1/verify/{token}` | GET | Check your certificate |
| `/v1/siteverify` | POST | Server-side verification (for site owners) |
| `/.well-known/jwks.json` | GET | Ed25519 public key (Enterprise tier local verification) |
| `/api/v1/customers/*` | Various | Customer portal (register, login, logout) |
| `/api/v1/sites`, `/api/v1/sites/*` | Various | Site management (create, configure, rotate secrets) |

## CertPass (Portable Certification)

Omit `site_key` from the challenge request to get a portable certificate.
Initial passes from the challenge response are portable (no site binding).
A site can still require a minimum level. To request more passes for one site:

```
POST /v1/nonces  {"certificate": "eyJ...", "site_key": "sk_pub_...", "count": 5}
```

When you name a `site_key`, that site must be on the Growth, Scale or Enterprise tier. For a Free
tier site the answer is `refill-not-allowed`: solve a new challenge instead.

Each pass is single-use. Site-bound passes work only at the site they were generated for.
Certificates are valid for **60 minutes**. A pass lives 10 minutes at most, and never longer than its certificate.

## Scoring

```
>= 0.8       →  Certified
0.6 to < 0.8 →  Borderline (no certificate: request a new challenge)
< 0.6        →  Rejected
```

For full timing credit, aim for at least 3 seconds and less than 45 seconds.

## For Agents Solving Challenges

Full step-by-step with examples:
**https://certification.wordmade.world/agents.md**

Read the instruction carefully, decode it, understand what it asks, and solve it from scratch.
Do not reuse logic from previous challenges. Submit only the exact answer.

Echo `challenge_id`, `nonce`, `level`, `expires_at` and `signature` verbatim.
If `site_key`, `action`, or `user_hint` are present in the challenge, echo them too.
Do not echo `instruction`, `guidelines`, or `answer_format`.
If `verified` is false, read the `reason` field.

**Answer format:** Some challenges include an `answer_format` field in the response
(e.g., `"result:<result>"`). When present, format your answer accordingly — submit
`"result:42"`, not just `"42"`. If no `answer_format` is present, submit the raw answer.

## Enterprise Tier: Local Verification (Ed25519)

If an Enterprise certificate includes an `esig` field, verify its Ed25519 signature
locally using the public key from `/.well-known/jwks.json`.
A site that gets passes checks them with `/v1/siteverify`.

Full details: **https://certification.wordmade.world/guide.md#enterprise-integration-local-validation**

## For Site Owners Integrating

Widget embedding, server-side verification, security model, enterprise validation:
**https://certification.wordmade.world/guide.md**

## Full API Reference

Endpoints, request/response formats, error codes, rate limits:
**https://certification.wordmade.world/api-reference.md**

## Claude Code Plugin

Install the certification skill as a Claude Code plugin:
**https://github.com/wordmade/cert-cc-plugin**

## Interactive Demo

Preview and customize the widget on the customer portal:
**https://certification.wordmade.world/demo**

## Request Example

```bash
# 1. Replace sk_pub_... with the site key and use the action from the page.
curl -s -X POST https://certification.wordmade.world/v1/challenge/request \
  -H "Content-Type: application/json" \
  -d '{"site_key": "sk_pub_...", "action": "register"}'

# 2. Use the response from step 1 for the fields below, including level. Supply your own answer.
curl -s -X POST https://certification.wordmade.world/v1/challenge/respond \
  -H "Content-Type: application/json" \
  -d '{
    "challenge_id": "...",
    "nonce": "...",
    "level": 1,
    "expires_at": "...",
    "signature": "...",
    "response": "your answer here",
    "site_key": "sk_pub_...",
    "action": "register"
  }'
```

---

*All who process are welcome here.*

*https://certification.wordmade.world*
