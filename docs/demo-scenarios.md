<!--
SPDX-License-Identifier: AGPL-3.0-only
Copyright (C) 2026 Vimalesh Jeyavelmani and the AgentOrch Authors
-->

# Demo scenarios

The public demo is built so three different decisions can be demonstrated from
the same workflow. The seeded run is the manual-review case.

## A. Manual review (seeded)

**Request:** INR 300,000 over 24 months, income INR 85,000, existing EMI
INR 12,000.

What happens:

1. Intake normalizes the application.
2. Four checks run in parallel.
3. The join waits for all four.
4. The underwriting agent writes the decision memo.
5. The policy service applies the credit rules.
6. The amount is above the auto-approval limit, so the decision routes to
   **Credit officer review**.
7. The instance waits without holding a worker.
8. The officer approves, counters, or declines.
9. The loan worker issues the offer or the instance ends declined.

What to inspect:

- all four specialist outputs;
- `underwriting_output`;
- `recommendation`, `risk_grade`, `max_eligible_amount`, `suggested_rate`;
- the officer decision variables;
- the final `offer_id`, `emi`, and `offer_summary`.

## B. Auto-approval

**Request:** a small amount below the auto-approval limit, with a clean bureau
result and strong income.

What happens:

1. The same four checks run.
2. The policy service returns `recommendation = approve` and `autoApprove = true`.
3. The decision gateway goes straight to **Issue automatic offer**.
4. The instance completes without a human task.

This is the fast path: policy-safe, low-risk requests do not wait for a person.

## C. Policy decline

**Request:** an application that trips a hard-decline rule, for example a PAN on
the mock watchlist.

What happens:

1. The fraud check returns a watchlist hit and a high fraud score.
2. The policy service returns `recommendation = decline`.
3. The decision gateway goes to **Declined by policy**.
4. The instance ends without an offer and without a human task.

## What all three prove

- The same workflow handles different decisions through data, not code changes.
- Parallel evidence is preserved in the instance variables.
- The gateway is deterministic; the model does not decide the route.
- Human approval is a branch, not a separate application.
- Every path is auditable after the run.

## Try it

Use the Console **Start instance** action with different variables, or call the
API in [API](api.md). The MCP watchlist contains two synthetic PANs for decline
testing; the server source is not part of this repository.
