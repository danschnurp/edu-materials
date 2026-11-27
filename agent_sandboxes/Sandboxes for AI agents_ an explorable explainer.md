[Skip to content](#main)

[Sandboxes for AI agents](#top)

[Anatomy](#anatomy) [Trade-offs](#tradeoffs) [Pets vs. cattle](#pets) [Why it’s hard](#hard) [Making it useful](#useful) [Where to start](#start)

An explorable take on Shawn’s essay

# An agent that can’t run your app is guessing.

Coding agents open tidy pull requests and announce that everything works. Without somewhere to actually run the change, that claim is a guess, and you end up doing the testing. A sandbox gives the agent a place to prove its work.

No sandbox“Implemented the change. All checks pass.” You pull the branch and find out.

SandboxSame claim, plus screenshots, API calls, logs and the rows it touched.

Think of it as a flight simulator: real enough that practice counts, fake enough that a crash hurts nobody.

## The anatomy of a sandbox

A practice copy of your app has five parts. Tap one to see what it does.

Blast radius

The worst thing an agent can reach while doing exactly what you asked. It’s the quickest way to judge any setup.

Shawn once asked an agent to check a change to the “delete org” flow. It checked, thoroughly, by deleting the org. Against staging or production that’s an incident. In a sandbox it’s a passing test.

## Realistic, safe, fast: pick two

Every sandbox design trades between behaving like production, keeping mistakes inside, and being cheap enough to start many at once. Here are seven designs seen in practice, placed by how they lean.

Choose two goals to see which designs lean that way.

Tap a node, or use arrow keys.

Sandbox designs compared. Scores out of 5; for blast radius, lower is safer.

Scores are a reading of the essay, out of 5. For blast radius, lower is better.

### Not sure where you land?

Four questions, one suggestion.

Does your stack fit on one machine?

Yes With some trimming No

How is the code organized?

One repo Many repos

Budget for sandboxes?

Tight Some Generous

What must the agent be able to prove?

One service works Services work together Works on real infrastructure Survives real traffic

Answer all four and a suggestion appears here.

## Pets vs. cattle

A pet has a name, and when it gets sick you nurse it back to health. Cattle get numbers and get replaced. Devboxes are pets. Ephemeral sandboxes are cattle. Break both and watch the clock.

### Devbox, the pet

Persistent, named, and full of last week’s leftovers.

one machine, kept alive

devbox-maria

healthy

Agent time spent on its environment**0 min**

### Ephemeral, the cattle

Numbered, disposable, started from a warm snapshot.

one box per task

sandbox #4817

healthy

Agent time spent on its environment**0 s**

An agent shouldn’t spend an hour debugging its own environment. If a sandbox gets weird, throw it out and start a fresh one.

## Why sandboxes are hard

The idea is simple. Building one is where teams get stuck, usually on one of these four.

### Every service drags in a few more

You rarely need just one service. It depends on others, which depend on their own databases, queues and indexes. A mature app may need dozens running before the home page loads.

When it stops fitting, trim: smaller data seeds, and lighter stand-ins for the heaviest services. Clean service boundaries make that easier. Without them, you may have to start big.

[ ] Smaller data seeds [ ] Lighter stand-ins for heavy services

one machine, 32 GB

service data store queue heavy fake or stand-in

### When the code spans many repos

A single monorepo is big to clone but manageable. Code spread over many repos leaves three options, each trading start-up speed against how much the agent can change.

### A second production bill

A full stack per open PR, idle most of the day, adds up fast. Agents make it worse: they open more PRs and leave them open longer.

So switch sandboxes off when nobody’s using them, and share what can be shared. Toggle the policies to see one PR’s sandbox over three days.

[ ] Sleep after an hour of quiet [ ] Wake on the next push [ ] Tear down when the PR closes [ ] Pack all databases onto one server

Open PRs with sandboxes50

Awake**72 h**

Cost, 3 days**$0**

Saved**0%**

Illustrative rates: $1.20 per sandbox-hour, $0.70 when databases share one server.

### How far behind main?

Your own change is always current. The question is how stale everything around it is. Snapshots and images drift until they’re rebuilt.

Rebuild the snapshot

Every 30 min Every 6 hours Nightly Weekly

Merges to main per day120

Ramp rebuilds its sandbox snapshot every 30 minutes.

## Making a sandbox useful

Whatever the design, three things decide whether an agent can actually check its work in it.

### Data

Without data the app isn’t testable, and real bugs live in specific states: a huge account, an expired trial, one missing field. Combine two sources, and never let customer data in.

#### A nightly copy of test accounts

QA, demo and internal orgs are dumped from a read replica, following foreign keys so related rows come along, then published as a dated snapshot each sandbox restores copy-on-write.

#### Seeded scenarios from plain English

Describe the state you need, save it as a reusable template, and create it through the product’s own APIs so the data is valid.

### Access

An agent stuck at the login screen can’t check anything. Give the sandbox a dev-only login that skips SSO and captchas, and mock the password service.

sandbox-4818.dev

Sandbox only

Sign in as any seeded role

### Receipts

Every PR should come with evidence that the change works. A reviewer can skim it in a minute instead of pulling the branch.

Block org deletion while invoices are unpaid #482

Openopened by the coding agent, 3 files changed

AIcoding agent commented

## Where to start

Your team already has ways to test changes. The job is letting agents run the same checks and show the results. You don’t have to build it all at once.

0 of 6

1. [ ] Pick a design that fits your stackIf it fits on one machine, that’s probably Ephemeral. [Take the quiz](#quiz).
2. [ ] Wall it offNo customer data, no production services, no real third-party keys, outbound traffic locked down.
3. [ ] Load test-account dataA nightly snapshot of QA, demo and internal orgs, plus seeded scenarios.
4. [ ] Give the agent a way to log inDev-only, no SSO or captcha, any seeded role.
5. [ ] Record what the agent actually didScreenshots, API calls, logs and rows, attached to the PR.
6. [ ] Read the sessions, fix the top blockerThe first few sessions show exactly where agents get stuck. The most common blocker is your next piece of work.

### Session review, ranked

Each place an agent couldn’t run something, or hacked around it, goes on a list ranked by how often it happens. The platform team works down from the top, and every fix helps every later session. An example:

- 1Stuck at the SSO screen 14 sessions
- 2No data for an expired trial 9
- 3Email provider not faked 6
- 4Search index empty after restore 3

### Source

Based on [“Sandboxes for AI Agents”](https://shmck.substack.com/p/sandboxes-for-ai-agents) by Shawn, published November 15, 2026. The text here is paraphrased, the diagrams are reinterpretations, and the scores, prices and scenarios are illustrative.

### Examples mentioned

- [Stripe Minions](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents)
- [Ramp on Modal](https://modal.com/blog/how-ramp-built-a-full-context-background-coding-agent-on-modal)
- [GitHub Copilot coding agent](https://docs.github.com/copilot/concepts/coding-agent/about-copilot-coding-agent)
- [Lyft’s move to request routing](https://www.infoq.com/news/2022/03/scaling-testing-acceptance-lyft/)
- [Uber SLATE](https://www.uber.com/blog/simplifying-developer-testing-through-slate)
- [Twitter Diffy](https://www.infoq.com/news/2015/09/twitter-diffy)