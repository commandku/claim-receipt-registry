# Example Claims

Use these after deployment to check the three verdict paths. Each example
uses one public HTTPS source and one factual claim.

## Supported

```text
claim: This page collects short, complete contracts for patterns that come up in almost every GenLayer project.
source_url: https://docs.genlayer.com/developers/intelligent-contracts/examples/snippets.md
expected verdict: SUPPORTED
```

## Not enough evidence

```text
claim: GenLayer will reach one million daily users next month.
source_url: https://docs.genlayer.com/FAQ
expected verdict: NOT_ENOUGH_EVIDENCE
```

The FAQ does not answer a future user count claim, so the contract should
refuse to force a yes or no answer.

## Contradicted

Pick a claim that the chosen source clearly denies, then record the source
sentence in your test notes before submitting. A good contradicted test has
one short source sentence that says the opposite of the claim, with no room
for interpretation.

## Reading receipts back

```text
get_count()
get_record(0)
get_latest()
```

Receipts are JSON strings with the claim, source URL, verdict, short
evidence note, submitter, and record id.
