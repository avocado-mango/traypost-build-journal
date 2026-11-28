# Case study: putting a gate in front of mailbox provisioning

## The problem

Creating an agent mailbox calls an external provider. As onboarding became automated, multiple verified accounts could queue provisioning requests. Without a shared control, one worker's local limit would not bound the total activity across workers. Retries and uncertain outcomes could add further provider calls and cost.

## The design

The application records address reservations and provisioning jobs durably. Before a worker claims a job, it checks a shared database gate. The gate has an operator-controlled pause and a rolling 24-hour cap on claims across workers. It starts paused on deployment; an operator explicitly enables it after review.

Each claim consumes capacity before the external request, including a retry or an attempt interrupted by a crash. This is conservative: an attempt can count even if it never reaches the provider. In return, a crash or an additional worker cannot silently bypass the shared budget. A database lock serializes the decision across workers.

When the gate is paused or at capacity, reservations remain queued for later. A pause blocks new claims; it cannot cancel a provider request that is already in flight. Logs record gate state changes, but a log event alone is not an alert.

## Rollout and verification

The change was reviewed, merged, and deployed with its gate initially paused. A subsequent explicit operator action enabled it. Database checks confirmed that the worker could use the gated claim function and that ordinary authenticated users and the worker could not call the unchecked claim function directly.

The test coverage included the default pause, operator enable and pause, the shared cap, the rolling window, and direct bypass permissions, alongside existing mailbox worker regression tests. After rollout the worker reported an open gate, but the queue was empty: a fresh controlled reservation is still needed to verify the entire provider flow through the new gate.

## What this does not solve

The gate limits provisioning claims, not account signups, authentication email volume, or provider billing as a whole. Monitoring and tested alert delivery remain important. It also does not replace verification of account ownership or a policy for deleting provider mailboxes and associated data.

## What I learned

The useful boundary was the point where a worker claims work, not the sign-up page. It protects a shared external resource regardless of which account created a job or how many workers are running. The cost is a deliberately conservative limit and the operational responsibility to monitor queued work.
