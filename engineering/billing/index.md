# Notes

* [Agent monthly spend limit and how a wake is refused](/engineering/billing/agent-spend-limit.md) - Every agent can carry a monthly spend limit: agents.monthly_spend_limit_usd, a nullable double precision, in USD per UTC calendar month.
* [How an organization’s plan is resolved](/engineering/billing/plan-resolution.md) - resolvePlan(org) in src/billing/plan.ts returns the org's active subscription plan, or the trial plan when the org has no subscription.
* [Seat usage](/engineering/billing/seat-usage.md) - Seats are counted as active members, excluding pending invites.
* [Stripe customer sync](/engineering/billing/stripe-customer-sync.md) - Every org has one Stripe customer, created lazily on first checkout and stored as orgs.stripe_customer_id.
