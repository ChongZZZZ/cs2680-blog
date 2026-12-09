---
title: "From Closed World to Open World: An Open-Weight Travel Agent with Verifiable Plans"
date: 2026-12-08
authors: ["Chong Zhao"]
summary: "I created a travel agent on an open-weight model, Qwen3.6-35B-A3B, that matches or beats a frontier model at a fraction of the cost on the TravelPlanner benchmark. Then I applied the same structure to the open world, with a fact store of live lookups, each with its source."
tags: ["agent-design", "evaluation", "tool-use"]
toc: true
cover: "cover.webp"
coverAlt: "Day 1 of a Boston trip on my agent's itinerary page: the day's heading and costs, and its numbered stops on two maps."
draft: false
---

## Introduction

Planning a trip today means asking an LLM for a draft, then checking opening hours, fees and travel times by hand
after every change. Sometimes the plan it suggests does not fit the schedule, or does not look good. Frontier models also cost a lot.

When my friends and I travel as a group, I am usually the planner, and I have found that organizing and planning a
trip takes a lot of time. So I wanted to build a structure that makes it more efficient. With the app, my plans and
sightseeing spots could be saved for future use, and I could share a plan with others so they can comment on it.

That is why I built this project. I mainly tested the agent on a closed-world benchmark. Then I moved it to real-world scenarios, backed by a fact store of live lookups.

<div style="text-align:center"><img src="tripday.webp" alt="a Boston trip on my product's itinerary page: a map with numbered stops, then a timeline with actions and links." style="width:70%;max-width:420px;min-width:260px"></div>

*Figure 1. Day 1 of a Boston trip from my agent, as the itinerary page shows it: a map of the day's stops in order and each fact with a link to its source.*

### Gaps

There are two gaps between today's tools and the planner I wanted.

**The cost gap.** Frontier models plan best, but they are expensive, and checking their plans makes them more so.

- *A frontier model with a check loop.* Valmeekam et al. [3] tested OpenAI's o1-preview. On its own, it passed 10% of the 180 validation queries of TravelPlanner [1]. When code checked each plan and sent the failures back for repair, it passed 65%, but the cost rose from $68 to <span>$</span>432.
- *A large search.* Mind Evolution reaches 95.6% but it makes 174 model calls for each query [4].

**The verifiability gap.** Without a check, a plan is rarely fully correct.

- *On TravelPlanner,* GPT-4-Turbo passes only 4.4% of queries when the data is given, and 0.6% when it must search
  for the data itself [1]. A check-and-repair loop helps, lifting GPT-4 to 20.6% [5]. But in this setting, it is the code that decides when to check.
- *In ChatGPT and Mindtrip* [6], an AI app built for trip planning, which I ran on my own requests, neither checks the plan against the budget or the opening hours.

To close these gaps, my contributions are:

- **Closed world: closes both gaps.** On TravelPlanner, when the agent must search first, it passes 98.4% against GPT-5.6 Sol's 50.8% at 2.4% of the cost, on the 63 queries GPT-5.6 Sol ran. When all facts are given, the check loop alone ties Sol at 17.6% to 20% of the cost; the full agent ties it at 25.8%, just over my 25% bar.
- **Open world: improves verifiability.** Code checks each plan against the request, and every fact carries its source or is marked as an estimate. Six cities are stored. For them, a plan takes a median of 1.6 minutes of model time.
- **Serving.** On my own GPU with the Assignment 4 engine, a request took about half the time, though it cost more
  per trip with one user. The closed-world results replicated on the course GPU.

## Part 1: Closed world (TravelPlanner)

### The benchmark

TravelPlanner [1] is a public benchmark for planning trips. Each query is a trip request, which includes origin and destination, the dates, the number of people, a budget, and sometimes extra requirements such as a cuisine or a room type. It also provides a fixed database of flights, hotels, restaurants, attractions and driving distances for agents to make tool calls for retrieving. It has two modes:

- **Sole planning.** The reference data for the trip is handed to the model together with the request, so the
  model's only task is to make a plan.
- **Two-stage planning.** The model must first search the database with tools, and then make a plan that satisfies the request.

The benchmark has 45 training and 180 validation queries. This project used the 45 training queries for
all tuning, and the 180 validation queries for evaluation.

TravelPlanner comes with its own evaluator in code. It looks every item up in the database, and runs two groups of checks:
- **8 commonsense checks**, for example that every place exists in the database and that no restaurant is repeated.
- **5 hard checks** on the requirements in the request, such as the budget, the room rule, the room type, the cuisine and the transport.

A plan passes only if every check holds. The final pass rate is my main metric.

### Design

<div style="text-align:center"><img src="ladder.webp" alt="The four layers. Layers 3 and 4 differ only in who decides when to check: code, or Qwen." style="width:60%;max-width:380px;min-width:260px"></div>

*Figure 2. The four layers.*

I built the planner as a ladder of four layers. Each layer adds one part to the layer below, so I can measure
what each part adds. Following are the specific implementations for the two modes in TravelPlanner.

<div style="text-align:center"><img src="layers-sole.webp" alt="Sole planning, layers 1 to 4. Layer 1: Qwen writes the plan in one call with TravelPlanner's prompt. Layer 2: the same call with the GEPA-tuned prompt. Layer 3: code runs the evaluator's checks and sends failures back for Qwen to fix, until all pass or there is no progress, then submits the best version. Layer 4: a Qwen agent picks the Plan, Check or Submit tool at each step and decides when to stop." style="width:100%"></div>

<div style="text-align:center"><img src="layers-two.webp" alt="Two-stage planning, layers 1 to 4. Layers 1 and 2: TravelPlanner's ReAct search agent on Qwen collects the data, then Qwen plans with TravelPlanner's prompt or the tuned prompt. Layers 3 and 4: a scripted search parses the request and calls the database tools, then the same check loop or agent as in sole planning writes the plan." style="width:100%"></div>

*Figure 3. Each layer in detail. Top: sole planning. Bottom: two-stage. The tuned prompt comes from GEPA [2].*

### How I evaluate

- **Baseline 1, the strongest existing system.** GPT-5.6 Sol and GPT-6.1-Sol through the API, given the same input in both settings. I also pasted 9 queries into the ChatGPT app, one chat each.
- **Baseline 2, doing it by hand.** I planned 3 queries myself, with Codex CLI as a helper, and timed each one.
- **Workload.** The 180 validation queries in each setting. The only exception is that GPT-5.6 Sol ran on 63 of them in two-stage planning, because of its high cost.
- **Metrics.** The pass rate from the benchmark's own checker, billed dollars a query, model calls a query, and time.
- **Claim.** The claim from my proposal: in each mode, my agent comes within 5 points of
  GPT-5.6 Sol's pass rate, at no more than 0.25 of its cost, and passes more queries than Qwen alone.
- **Protocol.** All design and tuning used the 45 training queries, and the code was frozen before any validation run. I conducted three repeats on 45 queries to show the run-to-run spread and had a rerun on a GPU of the course cluster to replicate every reading.

### Results

<div style="display:flex;flex-wrap:wrap;gap:16px;align-items:flex-start">
<div style="flex:1 1 300px;min-width:0"><p style="text-align:center;font-weight:700;margin:0 0 6px">Sole planning</p><img src="sole.svg" alt="Sole planning: pass rate against billed cost a query for each layer, GPT-5.6 Sol and GPT-6.1 Sol." style="max-width:100%"></div>
<div style="flex:1 1 300px;min-width:0"><p style="text-align:center;font-weight:700;margin:0 0 6px">Two-stage planning</p><img src="twostage.svg" alt="Two-stage planning: pass rate against billed cost a query for each layer, GPT-5.6 Sol and GPT-6.1 Sol." style="max-width:100%"></div>
</div>

*Figure 4. Pass rate against billed dollars a query (log scale), with 90% Wilson intervals. Guarded final pass rate: TravelPlanner's final pass rate, except that a plan also fails if it writes its transport in a way that skips TravelPlanner's checks. Grey area: within 5 points of the reference model at no more than 0.25 of its cost (GPT-5.6 Sol on the left, GPT-6.1 Sol on the right). In two-stage, the layers and GPT-5.6 Sol are on the 63 queries GPT-5.6 Sol ran, and GPT-6.1 Sol is on all 180.*

**Sole planning: checking does most of the work.** The tuned prompt adds 16.7 points and the check loop 18.9 more. My agent passes 180 of 180 against GPT-5.6 Sol's 179, so the quality part of the claim holds. The cost part does not hold: the agent costs 0.258 of Sol's cost, just over the 0.25 bar. The check loop alone (layer 3) already meets both bars: 97.8% at 0.176 of Sol's cost, and 99.4% at 0.20 with the untuned prompt. So once the loop is in place, the tuned prompt no longer helps: 176 passes against 179 untuned, at slightly lower cost (not tested for significance).

**Two-stage planning: searching is the hard part.** With TravelPlanner's search agent, Qwen passes only 21 of 180, and
the tuned prompt does not help. The scripted search plus the check loop (layer 3) lifts it from 10.6% (with the tuned prompt) to 97.8%, 87.2 points, on all 180. My agent has a higher pass rate than GPT-5.6 Sol (98.4% against 50.8%, on the 63 queries GPT-5.6 Sol ran), at 0.024 of GPT-5.6 Sol's cost, so the claim holds. My agent also beats GPT-6.1 Sol (96.1% against 57.8%, on all 180), at 0.147 of its cost.

**Against people.** I also compared the agent with the ways a person would plan today. On 9 sole-planning queries, GPT-5.6 Sol and my agent both got all 9 right. Sol was faster, but it cost about three times as much. ChatGPT in the app took about a minute of my time per query, and its replies passed all 9. Planning 3 other queries myself, I got all 3 right, but each one took me 2.7 to 10.9 minutes.

![Dot chart of time per query on a log scale. On the same 9 queries, GPT-5.6 Sol takes about 14 seconds, my agent about 4 minutes and ChatGPT about 1 minute of my time. On 3 other queries, planning by hand takes 3 to 11 minutes.](people.svg)

*Figure 5. How long each query took, in sole planning (log scale). Each dot is one query and the bar is the median.*

#### Other observations

- **Searching is where the frontier model struggles.** In two-stage planning, GPT-5.6 Sol made 24.2 calls a query, and 14 of its 63 runs hit the step limit. Meanwhile, GPT-6.1 Sol made 23.5 calls, and 46 of its 180 runs hit the step limit. 
- **The results are stable.** Over three repeats on 45 queries, my design of the check loop and the agent moved by at most 2.2 points, while Qwen (Layer 1) alone in sole planning swung by 20. A rerun on the course GPU gave the same layer results.

## Part 2: Open world

### Design

<div style="text-align:center"><img src="agentloop.webp" alt="Flow of the open-world agent: read and parse the request, search into a fact store, an agent loop where Qwen picks Plan, Check, Search more or Submit, then arrange the days into an itinerary page." style="width:60%;max-width:380px;min-width:260px"></div>

*Figure 6. The open-world agent.*

Part 2 keeps the structure of Part 1, but replaces TravelPlanner's fixed database with facts looked up live.

- **The fact store.** It works like RAG over structured data. To build a city, a model reads travel blogs and guides to pick its spots, and code looks up each spot's hours, price and position on the web, along with hotels, flights and distances. Each fact is stored once, in TravelPlanner's table format and keyed by the lookup that found it, with its source page and the date it was retrieved. A value with no page, such as a city's average restaurant price, is marked as an estimate. The planner retrieves facts from these tables instead of searching again, so a stored city needs no lookups.
- **The agent loop.** Before the loop starts, Qwen parses the request into its cities, dates, party size and budget, code checks each value, and code pulls the matching facts from the store, looking up any that are missing. Then, as in layer 4, Qwen picks the next step itself: Plan, Check, Search more or Submit. If the fact does not exist in the fact store, it triggers a web search. Code then arranges each day on a map, and the itinerary page shows each fact with its source.

### How I evaluate

- **Baselines.** ChatGPT and Mindtrip, in their apps, on my own requests, timed by hand. I used the apps because the course API could not easily search the web.
- **Workload.** 12 real requests that I wrote, each run twice. Five of them name a region, such as Massachusetts or Kansai, instead of one city.
- **Metrics.** The pass rate from TravelPlanner's checks over the stored facts, minutes per request, and the share of places whose opening hours or links the reply states.

### Results

**Pass rate.** Of the four designs from Part 1 that I tested on real requests, my agent passed the most runs: 21 of 24
(87.5%) over the 12 requests, against 20 (83.3%) for the check loop, 3 (12.5%) with TravelPlanner's search and 2
(8.3%) with the tuned prompt. 

<div style="display:flex;flex-wrap:wrap;gap:16px;align-items:flex-start">
<div style="flex:1 1 300px;min-width:0"><p style="text-align:center;font-weight:700;margin:0 0 6px">Time per request</p><img src="p2time.webp" alt="Minutes per request on a log scale for ChatGPT, Mindtrip, my agent and live lookups." style="max-width:100%"></div>
<div style="flex:1 1 300px;min-width:0"><p style="text-align:center;font-weight:700;margin:0 0 6px">What the reply states</p><img src="p2trace.webp" alt="Share of places with opening hours stated and with links given, for ChatGPT and Mindtrip, one dot per request." style="max-width:100%"></div>
</div>

*Figure 7. Left: minutes per request (log scale). ChatGPT and Mindtrip were run by hand, and my agent was timed with the facts stored. Live lookups are the time to add a new city. Right: the share of places whose hours or link each reply states.*

**Time per request.** I ran ChatGPT and Mindtrip by hand on 4 requests, and each took an average of 4.0 minutes of my time. With the city's facts already stored, my agent averaged
3.0 minutes of model time on the 4 requests of Nov 28 (median 1.6). When the facts had to be looked up
live, the web searches alone took 1.5 to 50 minutes per request. So with a well-kept fact store, my agent is about as fast as the apps.

**Verifiability.** ChatGPT stated opening hours for 68% to 100% of its places and Mindtrip for 0% to 71%,
and neither checked the plan against the budget. My agent's plan passes TravelPlanner's checks on the stored facts, and each fact carries its source or is marked as an estimate. But the check does not cover opening hours yet: 13 of 16 plans put a meal outside the stated hours, and on the day in Figure 1, 4 of 5 costs are estimates.

## Where it did worse

- **The agent added no passes over the fixed loop in the closed world setting, but improved in the open world setting.** In the closed world, letting Qwen decide when to check changed the pass rate by +2.2 points in sole planning and −1.7 in two-stage, neither significant, at 1.46 to 1.53 times the cost. However, in the open world, on harder real requests, the agent passed one more run than the loop. This fits the idea that letting the model decide helps more when the task is complex, but one run is too few to show it.
- **Region requests failed.** My agent cannot tell a region from a city. Every failure of my agent in the open world
  was on a request that names a region; for example, Kansai failed in all four ways of planning. To fix this, I can
  let the agent first identify whether the destination is a region, and expand it into its cities before it searches.
- **New cities are slow.** Looking up a city's facts the first time took up to 50 minutes. To fix this, I can build
  the fact stores of popular cities ahead of time, and run a new city's lookups in parallel. With this design, the
  traveller gets a faster response on the first lookup.
- **Meals outside opening hours.** In 13 of 16 plans, my agent put at least one meal outside the restaurant's stated
  hours. To improve this, I can add a check that each meal falls inside the restaurant's stated hours.

## Limitations, failures and threats

- **Small test sets in the open world setting.** In the open world setting, I ran only 4 requests in ChatGPT and Mindtrip and 12 requests in my agent, which gives limited insight into how the pipeline behaves in the real world. However, the open world is an extension: its goal was to build the app and show that the same structure works on real trips, not to be a full benchmark. 
- **A public benchmark with blind spots.** TravelPlanner's validation queries are public, so the models may have seen them. Its evaluator does not check everything, for example a flight's date. My extra checks flagged 26 passes, and counting all of them as failures changes no conclusion.

## Goals and what changed

I reached my 75% and 100% goals, and part of the 125% goal, as stated in the proposal.

- **75%: reached.** I built the ladder and used it to compare Qwen with GPT-5.6 Sol one layer at a time, starting with sole planning stage.
- **100%: reached.** I ran all four layers in both modes (sole-planning and two-stage) and tested the claim in each, with three repeats and both baselines. I also built the open-world agent, compared it with ChatGPT and Mindtrip on real requests, and showed it with the poster and a live demo, along with this post and the repository.
- **125%: partly.** I replicated the closed-world results on the course GPU. Instead of repeating GPT-5.6 Sol, I ran a newer model, GPT-6.1 Sol, on all 180 two-stage queries. 

**What changed.** In the proposal, the traveller pasted a guide link and the agent planned from that guide. Now the traveller types a request, and blogs and guides are used only to pick a city's spots when its fact store is built.

## Conclusion and future work

A cheap open-weight model can plan as well as a frontier model when code checks its plans. On TravelPlanner it matched or beat GPT-5.6 Sol at a fraction of the cost. The same checks carry over to real trips, as long as each fact comes from a store that records its source. 

The lesson is that a small open-weight model behaves well only when code constrains it. Code asks for structured output, checks every value, and decides what the model sees next. 

For future work, I want to handle regions as well as single cities, and to make the first lookup of a new city faster. I also hope to make the app shareable, so that people can share their guides and combine them into one trip.

## Code and demo

The code and the demo are in a private repository shared with the course staff.

## How I used AI

- **Delegated.** Claude Code and Codex wrote most of the code and ran the experiments. AI also helped me search
  papers to design the check loop. For each design change, I let it run an automated loop: write a plan, have a
  critic agent review it, then implement it.
- **By hand.** Every decision on the claim, the scope and the money, the by-hand baseline, and the Part 2 requests.
- **Where it helped.** Critic agents reviewed each plan and caught errors before money was spent.
- **Where it misled me, and how I caught it.** It sometimes wrote numbers from memory instead of from the records. For example, GPT-5.6 Sol's two-stage cost as about $1.6 a query when the record says <span>$</span>1.18. Codex once changed tests to fit its own code, and a code review caught it before the change was merged.
- **Cost.** API calls cost $308.88.
  
## References

1. J. Xie et al. TravelPlanner: A Benchmark for Real-World Planning with Language Agents. ICML 2024. arXiv 2402.01622.
2. L. A. Agrawal et al. GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning. ICLR 2026. arXiv 2507.19457.
3. K. Valmeekam et al. Planning in Strawberry Fields: Evaluating and Improving the Planning and Scheduling Capabilities of LRM o1. arXiv 2410.02162.
4. K.-H. Lee et al. Evolving Deeper LLM Thinking (Mind Evolution). arXiv 2501.09891.
5. A. Gundawar et al. Robust Planning with LLM-Modulo Framework: Case Study in Travel Planning. arXiv 2405.20625.
6. Mindtrip. https://mindtrip.ai/
