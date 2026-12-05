# price-reframing-framework

A Claude skill that reframes a product, service, or SaaS price with honest comparative anchoring. It works out what the buyer will compare the price to, replaces that comparison with a fitting one built from the buyer's own numbers, and writes the script or copy that sets the comparison up before the price lands.

It produces a playbook with these sections: default anchor trap, pre-price sequence (discovery questions and an ownership step), the reframe math with a second angle, ready-to-use script or copy, and a stress test.

## What it covers

- Consumers and prosumers: per-use or per-day framing against small habits, using conservative lifespans
- Business buyers: payback against payroll, lost hours, churn, or the cost of doing nothing
- Small-business owners spending their own money: the business case, then the cash cost made concrete
- Enterprise: contrast against real build-it-yourself or premium-vendor costs
- Every channel: live calls, pricing pages (where the price is visible at once), proposals, and objections that have already been raised
- Per-seat, usage-based, annual vs monthly, and local currencies and benchmarks

## Honesty guardrails

Anchors must be real prices, the math must be conservative and shown, and there is no fake urgency. The skill tells you when framing won't help: a weak offer, a buyer with no budget authority, or a cheaper option that really does fit better. Invented reference prices are deceptive pricing in many jurisdictions, and they lose trust once a buyer checks.

## Install

**Claude Code:** copy the `price-reframing-framework/` folder into `~/.claude/skills/` (all projects) or `.claude/skills/` (one project).

```bash
git clone https://github.com/sairintechnologycom/price-reframing-framework.git
cp -r price-reframing-framework/price-reframing-framework ~/.claude/skills/
```

**Claude.ai:** zip the `price-reframing-framework/` folder and upload it under Settings → Capabilities → Skills.

## Example prompts

- "Clients keep saying my $3,000/month retainer is too expensive. Help me handle that on calls."
- "Write the pricing section for our ₹24,999/year analytics plan aimed at D2C founders."
- "How do I present a $40k implementation fee to a mid-market CFO?"

See [`references/examples.md`](price-reframing-framework/references/examples.md) for three worked playbooks.

## License

MIT
