# BHX Greenlight

An open rulebook and scoring framework for vertical micro-drama scripts.

Greenlight helps writers and producers judge a micro-drama concept before spending money on it. It scores a story on eight parameters, checks story logic and production risk, and blocks risky or unsafe stories.

**Status:** early stage. The rulebook (v1.0) and a control panel prototype exist. The automated scoring engine, trend input and director and cost suggestions are on the roadmap and are not built yet. See [Status](#status).

## Why this exists

Micro-drama is growing fast, but most decisions on what to write still run on guesswork. Greenlight puts a working producer's judgement into explicit, editable rules that anyone can read, test and improve.

It is built from 20+ years of content and production experience, including micro-drama at Kuku TV, regional content at Sun TV Network and marketing content at Amazon India.

## How scoring works

A concept is scored 1 to 10 on each parameter. The concept score is each parameter score times its weight, so the total is out of 100. Weights must add up to 100%.

| Code | Parameter | Question | Weight |
|------|-----------|----------|--------|
| C1 | Hook power | Does episode 1 grab attention in 5 seconds? | 20% |
| C2 | Paywall pull | Is there a must-know moment where people must pay? | 15% |
| C3 | Binge engine | Can the conflict repeat for 50+ episodes? | 15% |
| C4 | Emotional intensity | How strongly will viewers feel? | 15% |
| C5 | Market fit | Does this trope suit this audience and language? | 10% |
| C6 | Freshness | Is it overused right now? | 10% |
| C7 | Trope chemistry | Do the tropes raise each other's stakes? | 10% |
| C8 | Production feasibility | Can it be made in budget? | 5% |

Default verdict thresholds (all editable):

- **Greenlight:** 75 or more
- **Fix first:** 60 or more
- **Concept gate to unlock the beat sheet:** 70
- **No Greenlight** if more than 25% of episodes are red

Every number above is a starting value, not a proven one. Validating them against real release data is on the roadmap.

## Rulebook v1.0

68 rules in five groups. Each rule has an ID, an if-condition, a then-effect and a status (Draft, Supported or Validated). All rules start as Draft until backed by evidence.

| Group | Rules | What it covers |
|-------|-------|----------------|
| R Core story | R-01 to R-20 | Hooks, villains, twists, power shifts, trope use |
| B Episode | B-01 to B-07 | Episode 1 and paywall hooks, red-episode limits, finale |
| L Story logic | L-01 to L-19 | Continuity, timelines, ages, setups and payoffs |
| P Production | P-01 to P-13 | Locations, actor days, night shoots, permissions, AI or VFX shots |
| G Safety | G-01 to G-09 | Rights, real people, minors, real crime, hate and self-harm |

Example: **R-01.** A conflict, humiliation or secret appears in the first 5 seconds of episode 1. Effect: Hook +2.

Safety rules (G group) stop the process and send the story to an admin. They can only be edited by the admin.

## Design: agent pipeline

The planned design uses 22 agents in three layers:

- **Scoring pipeline:** Helper, Story Reader, Guard, Trope Matcher, Beat Mapper, Scorer, Critic, Continuity, Production, Fixer, Reporter.
- **Data pipeline:** Scout, Permission Guard, Collector, Cleaner, Validator, Librarian, Trend Builder, Tracker.
- **Control layer:** Version Manager and Auditor.

Control rules: the team proposes changes, an admin approves them, and changes ship as versions that can be rolled back. Every action is logged. No data source is switched on without proof of permission.

## Status

| Part | State |
|------|-------|
| Rulebook v1.0 (rules, weights, limits) | Written, all rules Draft |
| Control panel (view rules, propose and approve changes, versions, audit log) | Prototype |
| Scoring engine (scores a script against the rules) | Not built |
| Trend input from public ad libraries | Not built. Planned, subject to each source's terms |
| Director and production cost suggestions | Not built |
| Telugu, Tamil, Kannada, Malayalam rule packs | Not built |
| Validation against real show performance | Not started |

## Roadmap

1. Build the scoring engine for the rulebook (input: story spine and beat sheet, output: scores with evidence).
2. Publish a small sample dataset of fictional scripts and scores, so anyone can try it.
3. Add tests so scoring stays stable across releases.
4. Add regional language rule packs (Telugu, Tamil, Kannada, Malayalam).
5. Add a cost estimator for live action and AI production.
6. Check scores against real episode performance and mark rules as Supported or Validated.

## Contributing

Contributions are welcome, especially:

- Better rules, with evidence (list the shows or data that support them).
- Test scripts and sample scores.
- Regional language rule packs.
- Bug reports and doc fixes.

Open an issue before large changes. Issues labelled `good first issue` are a good start. See CONTRIBUTING.md.

## Safety and rights

Greenlight includes rules against using real people, real crimes involving minors, and unlicensed source stories. It is a decision aid, not legal advice.

## License

[MIT or your chosen license] (add a LICENSE file before publishing).

## Author

Bharath C.S. ([LinkedIn: add link]). Built at BHX Media, Bangalore.
