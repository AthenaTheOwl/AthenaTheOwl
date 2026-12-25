# Athena, No. 16

<!-- -------------------------------------------------------------- -->

> *some assembly required.*
>
> optimization depth, AI evals, product judgment,
> semiconductor maps, and one large passion project under glass.
> the door is still unmarked.

<!-- -------------------------------------------------------------- -->

```
AI · mechanism design · systems thinking · supply chain · logistics
semiconductors · data science
carGO Health · Amazon · Qualcomm | MIT SDM · NTU EEE
```

```
room 16 | basement | est. 2026
no cookies, no analytics, no asks.
```

## // bio

I build independently now. Most of it happens in the gap between a working
demo and the eval suite that decides whether the demo gets to become a product:
small, evaluated tools with the decisions written down and the gates wired into
CI, and the rest is essays about what I find there. I'm a generalist and I pick
things up fast; got a hard problem, in any field? I'm always glad to talk. I also
write speculative fiction; that's the No. 14-16 cluster, and it serializes next
door on Royal Road.

the discipline: every
decision lives in `decisions/`, every brief is gate-tested, every agent
run is auditable. active product repos run the same control plane:
shared schemas, shared gate scripts, shared dream-retrospective cadence.
the cross-repo charter is
[athena-site/ops/control-plane.md](https://github.com/AthenaTheOwl/athena-site/blob/main/ops/control-plane.md).

## // latest

newest first. the essays live on [the site](https://athena-site-six.vercel.app/essays/).

- [The eighth module](https://athena-site-six.vercel.app/essays/the-eighth-module/): seven fuel-cell modules shipped. the factory booked a loss. would you build an eighth?
- [Who stops the clock?](https://athena-site-six.vercel.app/essays/who-stops-the-clock/): a training script stopped its timer at 10.6 seconds. then it saved the weights.
- [Two places to put a megawatt](https://athena-site-six.vercel.app/essays/two-places-to-put-a-megawatt/): two grid applications, one proposed data center, and who pays if the planner counts both.
- [The ruler fails its own gate](https://athena-site-six.vercel.app/essays/the-ruler-fails-its-own-gate/): how much agreement is left between a model judge and a human once you subtract chance?
- [A second vendor is not a second supply chain](https://athena-site-six.vercel.app/essays/a-second-vendor-is-not-a-second-supply-chain/): walk upstream from two accelerator vendors. twenty-six suppliers appear on both lists.

the latest [AI Field Brief](https://ai-field-brief.vercel.app/briefs/2026-W52) counts what a review queue never showed anyone.
two researchers planted attacks in Anthropic's agent monitoring 861 times. 2% reached
a human reviewer. none was flagged. they knew the weak points in advance, and
[METR's report](https://metr.org/blog/2026-12-22-anthropic-control-assessment/) gives the other limits.
plant a few in your own queue and see who notices.

## // start here

- **five wrong answers and five position flips.** how many pairs do you have to read? [seven](https://github.com/AthenaTheOwl/judge-kappa#which-five).
- **one more warehouse.** pass 17% of a port’s import growth through to thirty fictional customers. two sites will do. [try 18%](https://github.com/AthenaTheOwl/Robust-Facility-Location#how-much-room-did-two-warehouses-leave).
- **one more meeting.** a [printable card game](https://github.com/AthenaTheOwl/promotion-vs-pip/blob/main/docs/first-game.pdf) for three to five people who suspect their last promotion was a clerical error.

[negotiate a contract](https://procurement-negotiation-lab.vercel.app/),
[trace a supplier](https://chip-supply-chain-map.vercel.app/) or
[search the rest of the projects](https://athena-site-six.vercel.app/labs/).

## // active

**[No. 26, agent-key-inventory](https://github.com/AthenaTheOwl/agent-key-inventory)**: *what an agent session can reach.*
env keys, cloud profiles, git and registry tokens, ssh keys, MCP servers: the
authority an agent inherits, by name and location only, never values, diffed
against what was used.

**[No. 25, judge-kappa](https://github.com/AthenaTheOwl/judge-kappa)**: *is this judge fit to grade?*
chance-corrected agreement with human labels, test-retest, and position-swap
flips. saved verdicts in, one exit code out.

**[No. 24, eval-forge](https://github.com/AthenaTheOwl/eval-forge)**: *evals as gates, not dashboards.*
change the event that makes a refund eligible. if the judge still gives the
same answer, the pair fails. [try both responses](https://github.com/AthenaTheOwl/eval-forge/blob/main/examples/refund_pair_pack.yaml).

**[No. 23, agent-notary-layer](https://github.com/AthenaTheOwl/agent-notary-layer)**: *receipts for agent-to-agent actions.*
the sender signs the action hash, both parties' identities and the previous
receipt's ID. an auditor can check who signed that record without seeing
the purchase order.

**[No. 22, grid-silicon](https://github.com/AthenaTheOwl/grid-silicon)**: *how real is that datacenter?*
approved capacity held steady between ERCOT’s October and November snapshots.
the sum of individual peaks fell 282 MW. pick any two months and see what moved.

**[No. 21, sports-prediction-os](https://github.com/AthenaTheOwl/sports-prediction-os)**: *soccer beyond who-will-win.*
Chelsea took 19 shots to Aston Villa's eight and lost 2–0. eight of the 19 came from the 88th minute on. [read the match](https://github.com/AthenaTheOwl/sports-prediction-os/blob/main/src/sports_os/reports/2026-12-21-chelsea-aston-villa.md) or change the denominator in the shot lab.

**[No. 20, trace-to-eval-harness](https://github.com/AthenaTheOwl/trace-to-eval-harness)**: *failed traces become eval cases.* <!-- voice_lint:allow banned-harness -->
python CLI that ingests failed AI traces, creates human-reviewed eval
cases, validates CDCP run-evidence packets, and wraps runs in
runtime-agnostic bundles for replay and adapter comparison.

**[No. 19, mcp-security-lab](https://github.com/AthenaTheOwl/mcp-security-lab)**: *MCP configs before runtime.*
python CLI that scans MCP server configs for command execution,
transport, tool-scope, and prompt-injection risk, then writes JSON and
markdown policy reports.

**[No. 18, ai-field-brief](https://github.com/AthenaTheOwl/ai-field-brief)**: *weekly AI digest with concrete moves.*
a week of systems briefs, checked against the original papers, releases and
measurements. each issue names a decision and what would change it.
[read the briefs](https://ai-field-brief.vercel.app/).

**[No. 17, procurement-negotiation-lab](https://github.com/AthenaTheOwl/procurement-negotiation-lab)**: *mechanism design, made interactive.*
a workbench for AI-mediated procurement coordination under private
information: oracle, ADMM, weighted-Nash plaintext, bounded-leakage
weighted-Nash, v1 MPC reference path, multi-party SDK, property tests,
and run-evidence records.
[live demo](https://procurement-negotiation-lab.vercel.app/).

**[No. 13, supplier-risk-rag-agent](https://github.com/AthenaTheOwl/supplier-risk-rag-agent)**: *RAG with receipts.*
SEC filing excerpts in, cited answers out. retrieval, citation
faithfulness, abstention, regression evals, and a monthly EDGAR refresh
path. the repository includes the [baseline evaluation report](https://github.com/AthenaTheOwl/supplier-risk-rag-agent/blob/main/reports/baseline_eval_report.html).

**[No. 12, chip-supply-chain-map](https://github.com/AthenaTheOwl/chip-supply-chain-map)**: *the chip supply chain as a dependency graph.*
89 nodes, 211 edges, 120 sources. follow the Micron–Apple agreement to the expected start of production. [try the map](https://chip-supply-chain-map.vercel.app/)
to see where an export restriction or a packaging shortage travels next.
the eleven shock scenarios can be combined.

**[No. 11, athena-site](https://github.com/AthenaTheOwl/athena-site)**: *the front door.*
personal site, essays, portfolio doors, lens paths, and the
procurement-negotiation-lab embedded as the flagship demo. hosts the
cross-repo control-plane charter under `ops/`.

**[No. 10, ai-supply-chain-copilot-prd](https://github.com/AthenaTheOwl/ai-supply-chain-copilot-prd)**: *a product teardown.*
PRD for an AI supply-chain exception copilot with explicit trust
boundaries and a build plan that reuses the live portfolio blocks.

**[No. 02, LLM-evaluation-framework](https://github.com/AthenaTheOwl/LLM-evaluation-framework)**: *quality is more than one score.*
three passes and a crash. change the denominator, watch the check fail, then download the evaluation.

## // starforge cluster: published serial + in-progress game adaptation

[play the offline ChoiceScript edition](https://github.com/AthenaTheOwl/starforge-choicescript-demo#try-it)
or [open the Twine route map](https://github.com/AthenaTheOwl/starforge-twine-demo#try-it).
both start at the same unpleasant piece of paperwork.

curated Act 1-safe public exhibits from Starforge, a published creative
serial on [Royal Road](https://www.royalroad.com/fiction/149065/starforge-canticles)
and an in-progress hobby narrative-game adaptation. these are clean
review copies, not workshop dumps: released material only, later acts
kept private, source included, runtime junk excluded, validation gates
added.

**[No. 16, starforge-rpg-prototype](https://github.com/AthenaTheOwl/starforge-rpg-prototype)**: *an Act 1 Godot RPG prototype exhibit.*
party data, combat systems, branching dialogue, quests, scenes, UI
scripts, and static project validation for the hobby adaptation.

**[No. 15, starforge-renpy-demo](https://github.com/AthenaTheOwl/starforge-renpy-demo)**: *an Act 1 Ren'Py adaptation exhibit.*
released narrative scenes, dialogue files, combat vignettes, state
systems, and UI screens with lint/static validation.

**[No. 14, starforge-narrative-tools](https://github.com/AthenaTheOwl/starforge-narrative-tools)**: *the public slice and the operating system around it.*
released Act 1 prose/spec slice plus Python conversion and validation
tooling for moving long-form writing toward game-ready data.

## // how I build

spec-driven. every R-* requirement carries an `owner_role:` token and at
least one DEC-* decision before it ships. every weekly cycle runs a
dream-retrospective that produces promotion candidates for AGENTS.md,
SKILL.md, regression tests. executable gate scripts (spec_check,
voice_lint, validate_decisions, validate_roles, validate_tools,
validate_policies, validate_schemas, validate_registry) fail builds when
artifacts drift.

the cross-repo charter:
[athena-site/ops/control-plane.md](https://github.com/AthenaTheOwl/athena-site/blob/main/ops/control-plane.md).

works for a solo builder. scaling it to a team would add PR review +
policy-engine runtime + dashboard.

## // solved

**[No. 06, Robust-Facility-Location](https://github.com/AthenaTheOwl/Robust-Facility-Location)**: *where to build, when you do not know demand.*
nominal, robust, ellipsoidal, adaptive. side-by-side, with stress tests.

**[No. 05, semiconductor-e2e-manufacturing-optimization](https://github.com/AthenaTheOwl/semiconductor-e2e-manufacturing-optimization)**: *wafers, monte carlo, two-stage adaptive.*
the same toolkit, pointed at a fab.

**[No. 04, world-food-program-robust-simulator](https://github.com/AthenaTheOwl/world-food-program-robust-simulator)**: *humanitarian logistics, under uncertainty.*
on the Syria teaching network, how many days of higher diesel prices pay for a change of plan? set the switching cost and see.

**[No. 03, MIT-SDM-Thesis-on-System-Dynamics-Modeling-of-Bitcoin](https://github.com/AthenaTheOwl/MIT-SDM-Thesis-on-System-Dynamics-Modeling-of-Bitcoin)**: *a thesis. system dynamics. bitcoin.*
all model files, replicable. essay: [The best fit was fed the answer](https://athena-site-six.vercel.app/essays/the-best-fit-was-fed-the-answer/).

## // in the drawer

**[No. 09, leetcode](https://github.com/AthenaTheOwl/leetcode)**: *the obligatory grind, captured for completeness.*

**[No. 08, MIT-AI-Fall20](https://github.com/AthenaTheOwl/MIT-AI-Fall20)**: *coursework, kept for posterity.*

**[No. 07, News-Bias-Multi-Agent-Pipeline](https://github.com/AthenaTheOwl/News-Bias-Multi-Agent-Pipeline)**: *agents reading agents reading the news.*
one power auction came up short. PJM, its market monitor and a coal trade group each say why. open all three and check who brought evidence.

No. 08 and No. 09 were opened and run in september 2026: [The drawer has a test suite](https://athena-site-six.vercel.app/essays/the-drawer-has-a-test-suite/).

## // contact

github: [@AthenaTheOwl](https://github.com/AthenaTheOwl)
site: [athena-site](https://athena-site-six.vercel.app/)
email: vigneshthegreat@gmail.com

## // royal road

speculative fiction lives next door.
[Starforge Canticles](https://www.royalroad.com/fiction/149065/starforge-canticles)
is serializing chapter-by-chapter; the No. 14-16 repos are the
engineering exhibits around that work.

## // license

each repo declares its own. code mostly Apache-2.0 / MIT. content
(briefs, essays) mostly CC BY 4.0.

<!-- -------------------------------------------------------------- -->

```
built downstairs.
```
