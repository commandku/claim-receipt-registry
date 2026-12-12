# Submission Notes

## Title

Claim Receipt Registry

## Author

Built by gracetyn.

## Category

Intelligent Contract

## One line summary

A consensus verified registry that checks a public claim against one HTTPS
source and stores the verdict as a public receipt.

## Problem

Communities often argue about what an announcement, documentation page, or
public source actually said. Screenshots can be cropped, links can change,
and a single AI checker still asks everyone to trust one operator. A normal
smart contract cannot fetch a page and judge natural language by itself.

## What it does

A user submits one factual claim and one public HTTPS source URL. GenLayer
validators independently fetch the page and ask an LLM whether the page
supports the claim, contradicts it, or does not contain enough evidence.
Validators must agree on the verdict. The contract then stores a JSON receipt
with the claim, source URL, verdict, short evidence note, and submitter.

## Why this fits GenLayer

The hard part is not storage. The hard part is reaching shared agreement on
the meaning of web text. That is exactly the trust problem GenLayer is built
for. The contract uses live web data, LLM judgment, and validator consensus,
then reduces the result to a small verdict field that validators can compare.

## How to use

1. Deploy `claim_receipt_registry.py` on GenLayer Studio Next, chain 61997.
   The constructor takes no arguments.
2. Call `get_count()`. A fresh contract should return `0`.
3. Call `submit_claim(claim, source_url)` with the example below.
4. Wait for the transaction to finalize.
5. Call `get_record(0)` or `get_latest()` and read the JSON receipt.

## Live deployment

- Network: GenLayer Studio Next, chain 61997.
- Contract: `0x6c25Bf268392E7fC959534c32E0431F6C2C80992`
- Explorer: https://explorer-studio-next.genlayer.com/address/0x6c25Bf268392E7fC959534c32E0431F6C2C80992
- Deploy transaction: `0x35c1c36d8cd37d5e79ec7f49416aea2c41599e9025cd4581f95c561cd51ca864`, finalized.
- Receipt 0: `0x77d6adfcb4511d189e00fbb2124e25ebe83a5374703f563630c5cc54ac14dcfa`, finalized, verdict `NOT_ENOUGH_EVIDENCE` for a Python
  claim checked against the FAQ page, because the fetched page text was
  mostly metadata and navigation.
- Receipt 1: `0x9eb042de6d1a761be05917de8580725c7e762faa129ecaffb6199998b7665dc6`, finalized, verdict `SUPPORTED`.
- Read back: `get_count()` returned `2`. `get_record(1)` matched
  `get_latest()`.

## Example input

```text
claim: This page collects short, complete contracts for patterns that come up in almost every GenLayer project.
source_url: https://docs.genlayer.com/developers/intelligent-contracts/examples/snippets.md
```

## Expected output

The receipt contains verdict `SUPPORTED`, the same claim and source URL,
the submitter address, and a short evidence note quoting the opening
sentence of the source page. Evidence wording can vary. The verdict is the
consensus field.

## Second manual check

Check a claim against a page whose fetched text does not answer it. Receipt
0 is the live example: the contract returned `NOT_ENOUGH_EVIDENCE` instead
of forcing weak evidence into a false yes or no answer.

## Deploy steps for Studio Next

1. Open GenLayer Studio Next and connect the builder wallet.
2. Make sure the wallet network is Studio Next, chain 61997.
3. Create a new contract file and paste `claim_receipt_registry.py`, or use
   the Studio file import if available.
4. Check the first two lines still show GenVM v0.4.0 and the pinned
   `py-genlayer` runner hash.
5. Deploy with no constructor arguments. Approve the wallet prompt manually.
6. Wait until deployment is finalized, not only sent.
7. Copy the deployed contract address and deployment transaction link.
8. Run the example `submit_claim` call and approve that wallet prompt
   manually too.
9. Read back `get_count()` and `get_record(0)` before submitting to the
   portal.

Manual wallet approval matters here. In the builder journey deploy, clicks
from browser automation did not surface the OKX Wallet switch prompt, while
the user manual click worked immediately.

## Portal submission checklist

- Use a brand new GitHub repository URL for this contract.
- Do not reuse a repository URL from any earlier GenLayer submission.
- Submit under Intelligent Contract only.
- Include the repository URL, deployed contract address, network name, and
  deployment transaction link if the form asks for them.
- Paste the problem, how it works, example input, and expected output from
  this file into the submission notes.
- Say clearly that it is testnet only and holds no funds.

## Validation done

- Python syntax checked locally with `py_compile`.
- API names checked against official GenLayer docs and the GenVM v0.4
  migration guide.
- Deployed on Studio Next and finalized.
- Two live `submit_claim` calls finalized under full consensus.
- Receipts read back with `get_count`, `get_record`, and `get_latest`.

## Known limits

- One source per receipt.
- Login walls, paywalls, and heavy JavaScript pages may not fetch useful
  text.
- The contract verifies what the selected source says, not whether that
  source is ultimately truthful.
- Points only. No token, payout, or reward is promised.
