# Claim Receipt Registry

Built by gracetyn.

A small GenLayer Intelligent Contract that turns a public claim check into a
consensus verified receipt.

Anyone can submit one factual claim and one public HTTPS source. GenLayer
validators independently fetch the source and use an LLM to decide whether
the source supports the claim, contradicts it, or does not contain enough
evidence. The accepted result is stored on chain with the claim, source URL,
short evidence note, and submitter address.

This is useful when a community, grant program, bounty board, or research
group needs a shared record of what a source actually said. A normal smart
contract cannot read a web page and judge natural language. A single AI bot
can, but everyone must trust that one operator. Claim Receipt Registry puts
the judgment under GenLayer validator consensus and keeps the receipt public.

## Contract

File: `claim_receipt_registry.py`

Target: GenLayer Studio Next, chain 61997, GenVM v0.4.0.

The header pins the current v0.4 Python runner:

```python
# v0.4.0
# { "Depends": "py-genlayer:kzybg95x1gn21dw72m7hyg0maaap04n4nx55j9yt6fkdqxtz6bz0" }
```

## Methods

### `submit_claim(claim, source_url)`

Write method. Checks one claim against one HTTPS source and stores a receipt.
Returns the new record ID, starting from 0.

Inputs:

- `claim`: 1 to 500 characters.
- `source_url`: public HTTPS URL, 1 to 500 characters.

The page text sent to the LLM is capped at 6000 characters. The stored
evidence note is capped at 280 characters.

### `get_record(record_id)`

View method. Returns the JSON receipt for one record ID, or an empty string
when the ID does not exist.

### `get_count()`

View method. Returns how many receipts have been stored.

### `get_latest()`

View method. Returns the newest JSON receipt, or an empty string before the
first submission.

## Verdicts

- `SUPPORTED`: the source clearly supports the whole claim.
- `CONTRADICTED`: the source clearly says the opposite.
- `NOT_ENOUGH_EVIDENCE`: the source is silent, vague, partial, outdated, or
  not clearly about the claim.

Validators compare only the verdict field. Evidence wording may differ between
LLMs, so it is stored from the accepted leader result but is not required to
match word for word.

## Live testnet deployment

Deployed on GenLayer Studio Next, chain 61997.

- Contract: `0x6c25Bf268392E7fC959534c32E0431F6C2C80992`
- Explorer: https://explorer-studio-next.genlayer.com/address/0x6c25Bf268392E7fC959534c32E0431F6C2C80992
- Deploy transaction: `0x35c1c36d8cd37d5e79ec7f49416aea2c41599e9025cd4581f95c561cd51ca864`, finalized.
- Receipt 0 transaction: `0x77d6adfcb4511d189e00fbb2124e25ebe83a5374703f563630c5cc54ac14dcfa`, finalized, verdict
  `NOT_ENOUGH_EVIDENCE`. The fetched FAQ page was mostly metadata, so the
  contract refused to invent support.
- Receipt 1 transaction: `0x9eb042de6d1a761be05917de8580725c7e762faa129ecaffb6199998b7665dc6`, finalized, verdict `SUPPORTED`.
- Read back after both calls: `get_count()` returned `2`, and
  `get_record(1)` matched `get_latest()`.

## Example

Input:

```text
claim: This page collects short, complete contracts for patterns that come up in almost every GenLayer project.
source_url: https://docs.genlayer.com/developers/intelligent-contracts/examples/snippets.md
```

Receipt 1 returned verdict `SUPPORTED` with evidence quoting the opening
sentence of the source page. The submitter and evidence wording will differ
in a real call. The important consensus field is the verdict.

A weak source should not be forced into a yes or no answer. For example, a
claim about a future token price checked against a general documentation page
should return `NOT_ENOUGH_EVIDENCE`.

## Safety notes

- The claim and fetched page are treated as untrusted data in the prompt.
- Instructions inside the page are explicitly ignored.
- Only HTTPS sources are accepted.
- Claim, URL, page, and evidence sizes are capped.
- The LLM must return one of three verdicts. Anything else is rejected.
- Validators rerun the fetch and judgment themselves. They do not accept the
  leader result just because it is well formatted.
- Storage writes happen after consensus, outside the nondeterministic block.

## Limits

- One source per receipt. This keeps the first version small and auditable.
- Pages that need login, heavy JavaScript rendering, or a paywall may return
  little useful text and should produce `NOT_ENOUGH_EVIDENCE` or fail fetch.
- The contract checks what the chosen source says. It does not prove that the
  source itself is truthful.
- This is a testnet builder contract. It holds no funds and makes no token or
  reward promise.

## Official references used

- GenLayer Code Snippets, pass web content to an LLM:
  https://docs.genlayer.com/developers/intelligent-contracts/examples/snippets
- GenLayer Calling LLMs:
  https://docs.genlayer.com/developers/intelligent-contracts/features/calling-llms
- GenLayer Equivalence Principle:
  https://docs.genlayer.com/developers/intelligent-contracts/equivalence-principle
- GenVM v0.4 migration guide:
  https://sdk.genlayer.com/v0.6.0-rc12/executors/v0.4/python-sdk/migration-guide.html
- GenVM v0.4 available runners:
  https://sdk.genlayer.com/v0.6.0-rc12/executors/v0.4/python-sdk/available-runners.html
