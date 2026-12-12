# Architecture

Claim Receipt Registry is intentionally small. The contract does one job:
turn a claim plus a public source into a consensus checked verdict receipt.

## Flow

1. A submitter calls `submit_claim(claim, source_url)`.
2. The contract validates length and requires an HTTPS source.
3. The leader validator fetches the source page and asks an LLM for a
   verdict and a short evidence note.
4. Other validators repeat the fetch and judgment independently.
5. Validators only need to agree on the verdict field, which keeps the
   consensus surface small and comparable.
6. The accepted receipt is stored in a JSON records string with a u256 count.

## Why the verdict is the consensus field

Evidence wording naturally varies between LLM runs. Forcing exact evidence
text agreement would make honest validators disagree. The verdict is the
decision that matters, so the contract compares only that field and stores
the leader evidence note as supporting context.

## Safety choices

- Claim and page text are treated as untrusted data in the prompt.
- Instructions inside the claim or page are explicitly ignored.
- Only three verdict values are accepted.
- Page text and evidence length are capped.
- The contract holds no funds and has no admin role.

## Known limits

- One source per receipt.
- Login walls, paywalls, and heavy JavaScript pages may not fetch useful
  text.
- The contract verifies what the selected source says. It does not prove
  the source itself is ultimately truthful.
