# Cleanverse publish review

This file summarizes the current publish-readiness review for the Cleanverse payment skill.

## Status

Recommended status: **ready for internal team review / pre-release**.

## Already fixed in this review

### 1. Skill discovery and naming

- Payment skill frontmatter renamed to `cleanverse`.
- Product wording normalized toward **Cleanverse** in the payment skill.
- Human-language discovery improved around trusted global payments, clean-funds circulation, verified-counterparty payment, and agent-commerce settlement.
- Added reference docs:
  - `skills/cleanverse/references/glossary.md`
  - `skills/cleanverse/references/quick-api-map.md`
  - `skills/cleanverse/references/retrieval-and-boundaries.md`
  - `skills/cleanverse/references/use-cases.md`

### 2. Safer default browser behavior

- `skills/cleanverse/scripts/get_deposit_address.py` no longer auto-opens the browser by default.
- Browser opening now requires explicit `--open-browser`.

### 3. Syntax / basic integrity checks

- `python3 -m py_compile` passed for `get_deposit_address.py`.

## Must-confirm before publishing

### 1. Source-of-truth for supported chains/tokens

Static docs and examples may drift. Team should confirm that:

- `query_chain_config` is the authoritative live source
- README / SKILL / API doc wording does not overstate support compared with live config

### 2. Naming consistency

Team should verify all public docs and install examples are intentionally consistent.

### 3. API semantics vs wording

Confirm that public wording around:

- trusted payments
- clean-funds circulation
- Access Pass / Access Token
- verified-counterparty payments

matches approved product and legal language.

## Strongly recommended follow-ups

1. Add smoke tests / examples that verify:
   - `query_chain_config`
   - `get_magiclink`
   - `query_apass`
   - deposit-address flow

2. Add comprehensive test coverage for payment flows

## Reviewer summary

The Cleanverse payment skill is in good shape for publication. The main safety issues have been addressed, including safer browser defaults and improved skill discovery. The remaining work is focused on testing and documentation alignment.
