---
name: verify-email
description: Check whether an email address really exists before sending outreach, importing a lead list or accepting a sign-up. Asks the receiving mail server (SMTP check, no email is sent) on top of syntax, MX, disposable and role-address checks, and returns deliverable, undeliverable, catch_all, risky or unknown. agentsvc.io, $0.005 per address or $0.15 for a list of up to 50, no account.
---

# Verify email addresses

`POST https://agentsvc.io/api/v1/proxy/email-verify` with `{"email": "jane@example.com"}` asks the mail server whether the mailbox exists. No email is sent. $0.005 per address. Results are cached for 6 hours, so a repeated address answers instantly.

## What `data.status` means

- `deliverable`: the mailbox exists.
- `undeliverable`: it does not exist. Remove the address.
- `catch_all`: the domain accepts every address, so the mailbox cannot be confirmed.
- `risky`: disposable address or full mailbox.
- `unknown`: the server refused the check or uses greylisting. Try again later.

Also returned: `is_disposable`, `is_role_address` (info@, support@), `is_free_provider`, `mx_records` and the raw SMTP answer.

Only need syntax, MX and disposable checks without asking the mail server? `email-validate` does that with the same body.

## A whole list in one call

`POST https://agentsvc.io/api/v1/proxy/email-verify-batch` with `{"emails": ["a@example.com", "b@example.org"]}` checks up to 50 addresses in one paid call. Duplicates are removed. You get a status per address, a summary, `send_to` (safe to mail) and `retry` (server did not answer, try again later). Charged only if at least one address got a result.

Which one to use: up to 30 addresses `email-verify` is cheaper or equal, from 31 addresses use `email-verify-batch`. Split longer lists into blocks of 50 and check the rest (30 or fewer) one by one.

No address yet? `POST https://agentsvc.io/api/v1/proxy/email-finder` with `{"domain": "example.com"}` reads the website of a business, returns its contact address and verifies it in the same call. $0.008, not charged when none is found. Addresses of individual people are left out.

Moving over from Hunter or a similar verifier: send `"format": "hunter"` with `email-verify` to get the usual fields (`status` valid, invalid, accept_all, webmail, disposable or unknown).

## Try it free

```sh
curl -s -X POST https://agentsvc.io/api/v1/try/email-verify -H "Content-Type: application/json" -d '{}'
```

## Call it

With a credit token (bought at https://agentsvc.io/credits for $5 or more in USDC on Base, kept in `AGENTSVC_TOKEN`). A list of up to 30 addresses, one per line (for longer lists use the batch call):

```sh
while read email; do
  curl -s -X POST https://agentsvc.io/api/v1/proxy/email-verify \
    -H "Authorization: Bearer $AGENTSVC_TOKEN" -H "Content-Type: application/json" \
    -d "{\"email\":\"$email\"}" | jq -r '[.data.email, .data.status] | @tsv'
done < leads.txt
```

A long list in blocks of 50:

```sh
split -l 50 leads.txt block_
for f in block_*; do
  jq -Rn '{emails: [inputs | select(length > 0)]}' "$f" |
    curl -s -X POST https://agentsvc.io/api/v1/proxy/email-verify-batch \
      -H "Authorization: Bearer $AGENTSVC_TOKEN" -H "Content-Type: application/json" -d @- |
    jq -r '.data.results[]? | [.email, .status] | @tsv'
done
```

Without a token the endpoint answers 402 and any x402 client pays it in USDC (Base, Solana, Polygon or Arbitrum): https://agentsvc.io/docs#quickstart. With the Zero CLI: `zero fetch https://agentsvc.io/api/v1/proxy/email-verify -d '{"email":"…"}'`

## Rules

Tell the user the total before checking a long list: full blocks of 50 with `email-verify-batch`, the rest one by one with `email-verify`. Remove duplicates first. Never ask for a private key in the chat.

Guide: https://agentsvc.io/guides/verify-email
