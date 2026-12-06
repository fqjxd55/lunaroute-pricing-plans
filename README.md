# luna route free trial: 7 days free, then $19.99 to $499.99 a month — how long it lasts, what you pay after, and which plan to pick (full plan table)

LunaRoute's free trial runs **7 days**, and you start it from the signup page without choosing a plan first. When it ends, the cheapest paid option is **Personal Agent at $19.99/month** for one request at a time; if you keep two coding agents busy in parallel, **Pro at $99/month** buys two priority concurrent requests, and the coding plans top out at **Teams, $499.99/month for 10**.

What you pay is set by how many requests you want running at once. Token volume doesn't enter into it, which is why the trial itself tells you less than you'd expect about your eventual bill.

> **Quick pick:** one person with one agent → Personal Agent, $19.99/month. Two or more agents running at the same time, or a small team → Pro, $99/month. 👉 [Start the 7-day free trial](https://app.lunaroute.com/start?plan=trial_7d&billing=monthly&ref=LRDMVHCWKN)

## Every LunaRoute plan and what it costs

| Plan | Priority concurrent requests | Monthly | Yearly | Best for | Sign up |
| --- | --- | --- | --- | --- | --- |
| Personal Agent | 1 request at a time, scheduled as capacity allows | $19.99 | $199.99 | One person, one agent | [Start](https://app.lunaroute.com/start?plan=trial_7d&billing=monthly&ref=LRDMVHCWKN) |
| Pro | 2 | $99 | Not listed | Two agents running in parallel | [Start](https://app.lunaroute.com/start?plan=trial_7d&billing=monthly&ref=LRDMVHCWKN) |
| Max | 4 | $199.99 | Not listed | A single developer juggling several agents | [Start](https://app.lunaroute.com/start?plan=trial_7d&billing=monthly&ref=LRDMVHCWKN) |
| Apex | 6 | $299 | Not listed | Heavy parallel runs, priority email support | [Start](https://app.lunaroute.com/start?plan=trial_7d&billing=monthly&ref=LRDMVHCWKN) |
| Teams | 10 | $499.99 | Not listed | Teams that need per-member concurrency controls | [Start](https://app.lunaroute.com/start?plan=trial_7d&billing=monthly&ref=LRDMVHCWKN) |
| Teams capacity block (add-on) | +10 per block, plus overflow capacity | $499.99 | $4,999.99 | Adding capacity without changing tier | [Start](https://app.lunaroute.com/start?plan=trial_7d&billing=monthly&ref=LRDMVHCWKN) |

Two things in that table are easy to misread. **Personal Agent is not a priority lane.** It runs one request at a time, scheduled as capacity becomes available, so it behaves differently from the four coding plans where concurrency is scheduled ahead of other traffic. Teams adds per-member controls over priority and overflow concurrency, dedicated Slack support, and capacity bundles you add from Billing rather than by upgrading.

Annual pricing is published for two items only: Personal Agent at $199.99/year and Teams capacity blocks at $4,999.99/year per block. The middle plans are quoted monthly. Confirm the figure on the checkout screen before you pay, since trial offers and plan listings on any provider can lag each other.

## How to start the trial without losing a day to setup

1. **Create your account.** The trial link carries `plan=trial_7d&billing=monthly`, so the 7-day trial is preselected. Whether the form asks for a card isn't stated on the trial page; go by what the signup screen shows.
2. **Connect Claude Code with one command.** Run `npx @lunaroute/cli setup claude-code`. It prints the environment variables to apply and stops there. It does **not** write Claude Code's configuration or your shell profile. Paste them in yourself and restart Claude Code, or the CLI will look connected while Claude Code keeps talking to Anthropic.
3. **Point everything else at the gateway.** OpenAI-compatible clients use `https://gw.lunaroute.com/v1` with an `lr_` key. If your Anthropic client appends `/v1/messages` on its own, use the gateway root `https://gw.lunaroute.com` rather than the `/v1` base URL. Codex takes the same treatment and runs on GLM 5.3.

Then hand it the job you've been putting off. A trial spent on hello-world prompts tells you nothing about whether overflow holds up when three agents hit the queue at once.

## What the trial turns into: fixed concurrency vs per-token bills

LunaRoute's own summary of the coding plans is **$99 to $499.99 per month for 2 to 10 priority concurrent requests**, with available overflow included. Nothing in that sentence changes when your agents run longer, retry more, or resend context on every step.

Annual billing is where the arithmetic gets concrete. Personal Agent at $199.99/year against 12 monthly payments of $19.99 ($239.88) saves **$39.89**, roughly two months of the plan. A Teams capacity block at $4,999.99/year against $5,999.88 saves **$999.89**. Those are the only two annual prices LunaRoute publishes, and both come from its plan listing rather than a checkout screen, so verify before committing a year.

The comparison that actually decides this is against per-token pricing. At Together AI's published serverless rates, 10 million input tokens and 2 million output tokens on GLM 5.3 come to about **$22.80**; the same volume on DeepSeek V4.1 Flash is about **$5.40**. One month of Personal Agent costs roughly the same as that first figure. Agent workloads blow past 12 million tokens quickly because each step can resend the whole context, but if you open Claude Code a few times a week, per-token billing will undercut $19.99 comfortably.

If your agents run daily and the meter is the thing making you trim context, the fixed plan is the cheaper habit. 👉 [See the trial signup and pick your concurrency level](https://app.lunaroute.com/start?plan=trial_7d&billing=monthly&ref=LRDMVHCWKN)

## Four things worth testing inside the 7 days

**Model fit, including context length.** GLM 5.3 on LunaRoute is a vision-capable NVFP4 build with **512K context**, not the 1M-context FP4 build Together serves. If a monorepo genuinely needs the full 1M window on GLM, test that in the trial rather than discovering it in week three. DeepSeek 4.1 Flash ships with original weights and **1M context**, and Meta Muse Spark Open is served from US servers with a fixed price and zero retention.

**Overflow under real load.** Overflow is not a guarantee. It uses whatever capacity is free, extra requests can wait longer during busy periods, and queue limits and timeouts still apply, so clients should use bounded retries. Run your heaviest parallel job at the hour you normally work and watch what queues.

**Retention defaults and their exceptions.** Zero data retention is on by default for LunaRoute-hosted inference: prompts and responses are processed in memory and discarded. Three exceptions matter. Account, usage and billing metadata are retained. Generated images and URL-based document artifacts can be kept for up to seven days. Traffic to third-party providers, including your own API keys, follows that provider's policy.

**The add-on tools.** Web search, OCR and document conversion, plus image generation and editing, come through a hosted MCP server. Optional metered tools bill separately from your plan, so decide during the trial which ones you actually want.

## Who should skip it

- **You need fine-tuning.** LunaRoute doesn't offer it. SFT or DPO work belongs on a platform that does.
- **You want raw GPUs.** Dedicated GPUs sit under Enterprise, not on a self-serve page.
- **You need a wide catalog.** Chat, image, video, audio and embeddings across 200+ models is a different product category; LunaRoute runs a deliberately small set of open-weight models plus decision, embedding and image models.
- **Your usage is occasional.** A few sessions a week costs less on per-token billing than any monthly plan here.
- **You want a permanent free tier.** None is listed. The 7-day trial is the only free entry point.

## LunaRoute vs Together AI vs ModelLane

|  | LunaRoute | Together AI | ModelLane |
| --- | --- | --- | --- |
| How you pay | Fixed monthly, sized by priority concurrency | Per token for serverless, per GPU-hour on dedicated endpoints | Per routed request: $199/month for 500,000, then $25 per 100,000 |
| Entry price | $19.99/month, one request at a time | Pay as you go; $15 minimum on an org's first credit purchase | Free sandbox with 25,000 routed requests/month |
| Free trial | 7 days | None | None |
| Catalog | Curated open-weight set | 200+ models across chat, image, video, audio, embeddings | Routing across OpenAI, Anthropic, Google, Mistral, Groq, DeepSeek, Ollama, vLLM |
| Fine-tuning | No | Yes, SFT and DPO | Not its role; you bring providers |
| Data retention | Zero retention by default, with the metadata, artifact and third-party exceptions above | Prompts and responses stored by default; ZDR is an org setting, applied going forward and not retroactively | Model-provider charges and policies follow your own keys |

Together is the choice when you need breadth, fine-tuning, GPU clusters or video and audio models in the same account. ModelLane fits teams that already hold provider keys and want routing policy, failover and per-route cost visibility across them, with a free sandbox to build against. LunaRoute is narrower on purpose: daily agent work on a small set of open models, one predictable line on the invoice, and retention that doesn't depend on someone remembering a settings toggle.

## FAQ

**How long is the LunaRoute free trial?** Seven days. That's stated on the trial landing page, and the signup button carries `plan=trial_7d`.

**Does the trial need a credit card?** The trial page doesn't say either way. Check the signup form before you enter anything.

**Is there a free version after the trial?** No. Plan listings show a free trial but no free tier, so the cheapest path afterwards is Personal Agent at $19.99/month.

**Can I use it with Claude Code and Codex?** Yes. Claude Code sets up with `npx @lunaroute/cli setup claude-code`, and Codex points at the same gateway. Both run on the included open-weight models, so usage counts against your plan rather than a token meter.

**Which models are included?** GLM 5.3 with vision and 512K context, DeepSeek 4.1 Flash with 1M context, and Meta Muse Spark Open, alongside decision, embedding and image models. Included inference is subject to model, plan, queue and capacity limits.

**LunaRoute's own comparison table says "Free trial: No". Which is right?** The comparison page, dated 8 October 2026, still lists No in its at-a-glance row. The trial landing page, its `plan=trial_7d` signup link and the mid-October launch coverage all say 7 days. Treat the promo page as the current state and the table row as a stale or template entry; the signup screen settles it in ten seconds.

## Picking your plan before the trial ends

One agent and one person: Personal Agent at $19.99/month, and skip the annual commitment until you know the workflow sticks. Two agents in parallel or a single developer running long refactors: Pro at $99. Four to six concurrent agents: Max or Apex, priced at $199.99 and $299. A team that needs per-member concurrency limits and Slack support: Teams at $499.99, with capacity blocks added later if you outgrow 10.

Before you pay, confirm three things on the checkout screen: the plan price you're actually being charged, whether a card is required at signup, and whether the annual rate is offered for the tier you picked. Then apply the printed environment variables properly and restart Claude Code, because a half-configured client is the most common way a 7-day trial gets spent debugging instead of building.

👉 [Start the LunaRoute free trial](https://app.lunaroute.com/start?plan=trial_7d&billing=monthly&ref=LRDMVHCWKN)
