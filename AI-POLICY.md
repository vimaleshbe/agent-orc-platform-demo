# AI Use and Attribution Policy

This policy exists because a lot of code is now read, summarized, and rewritten
by AI agents. It sets out what is acceptable when AI is used with AgentOrch.

## Scope (read this first)

The rights to the **source code** come from the **AGPL-3.0** in `LICENSE`. This
document does **not** add conditions to those rights and is not a modification
of the AGPL. It governs:

- use of the **AgentOrch name, logo, and brand** (see `TRADEMARK.md`);
- use of the **documentation, prompts, screenshots, and hosted demo**;
- the **contributions** you submit to this project (see `CLA.md`); and
- statements you make about the origin of your work.

Where this policy and the AGPL appear to conflict about code rights, the AGPL
controls. Where they concern the brand or a contribution, this policy controls.

## The core rule

**Using an AI model to reproduce, paraphrase, or restructure this project does
not create an independent work.** A model output that is substantially derived
from AgentOrch is a derivative work of AgentOrch and remains subject to the
AGPL-3.0. The person or company operating the model is responsible for that
output, not the model.

Consequences that follow from copyright law, not from this document:

- Removing license headers, renaming symbols, translating to another language,
  or asking a model to "rewrite this in your own words" does not remove the
  license obligations.
- Distributing or hosting such a derivative without the corresponding source
  is a license violation, and the AGPL-3.0 terminates automatically.
- Presenting an AI-assisted clone as original work is a misrepresentation of
  authorship and may also infringe the AgentOrch trademark if the name is used.

## Prohibited uses

You may not, without a separate written agreement:

1. Use AgentOrch source, docs, or prompts to **train or fine-tune a model whose
   purpose is to reproduce or substitute for AgentOrch**.
2. Use an AI agent to **strip attribution**, obfuscate origin, or generate a
   superficially different codebase from this one for the purpose of avoiding
   the AGPL-3.0 or this policy.
3. Scrape this repository or its docs to build a **competing hosted service or
   product under the AgentOrch name**.
4. Submit AI-generated contributions that you do not have the right to license,
   or that reproduce third-party proprietary code.

## What we ask

- **Keep attribution.** Preserve `LICENSE`, `NOTICE`, `TRADEMARK.md`, and all
  SPDX headers in any copy or derivative.
- **AI-assisted contributions are welcome.** No disclosure is required. You are
  responsible for the result: it must be yours to license and must not
  reproduce third-party proprietary code.
- **Name forks honestly.** A fork must be renamed, must not use the logo, and
  must say it is not affiliated with the AgentOrch project.
- **Respect the machine-readable opt-outs.** `robots.txt`, `ai.txt`, and any
  `noai`/`noindex` directives express the project's wishes to crawlers. They
  are not a technical lock, but ignoring them is evidence of bad faith.

## What we do not claim

We do not claim that AI is forbidden. AI-assisted development of **your own**
code, and AI-assisted **use** of AgentOrch under the AGPL, are both fine. The
line is reproduction and relicensing of this project's work without compliance.

## Enforcement

We rely on, in order:

1. **The AGPL-3.0** — automatic termination for non-compliant distribution or
   network use, and source-disclosure obligations.
2. **Trademark law** — the name and logo cannot be used by a clone (see
   `TRADEMARK.md`).
3. **Platform notices** — takedown requests for infringing mirrors and packages.
4. **Public provenance** — signed releases and timestamps (see `PROVENANCE.md`)
   make the origin of this code demonstrable.

## For maintainers and AI coding agents

See `AGENTS.md` for the rules that apply to AI agents operating inside this
repository.

---

*This is a project policy, not legal advice. Have counsel review it before you
rely on it in a dispute.*
