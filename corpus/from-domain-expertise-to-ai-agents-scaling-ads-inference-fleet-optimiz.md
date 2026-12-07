---
title: 'From Domain Expertise to AI Agents: Scaling Ads Inference Fleet Optimization
  at Meta'
source_url: https://engineering.fb.com/2026/12/07/ml-applications/from-domain-expertise-to-ai-agents-scaling-ads-inference-fleet-optimization-at-meta
company: meta
date: '2026-12-07'
evidence_tier: 2
language: en
track: modeling
full_text: complete
---

- We’re introducing the Ads Serving Efficiency Agent (ASEA), a top-level orchestration agent that coordinates capacity optimization in Meta’s ads inference fleet.

- ASEA empowers engineers to scale inference optimization faster and more efficiently. In its first four months, ASEA contributed to about two-thirds of the capacity efficiency target for our ads inference service and helped one team launch a model with twice the compute per request on roughly the same footprint as its predecessor.

- Our biggest lesson: Agents find efficiencies faster than we can prove them safe. Validation, not discovery, is now the bottleneck, and it’s where we’re focusing next.

At the scale of Meta’s ads recommendation system, provisioning even slightly more capacity than needed can significantly increase resource use and power consumption. Closing that gap for one deployment is a familiar engineering task: run load tests, identify the limiting resource, tune the serving configuration, validate the result, and deploy it safely. The challenge is repeating this work continuously and safely across a large, heterogeneous fleet. The right configuration differs by model and hardware, and it changes as traffic, workloads, and systems evolve. Conservative defaults keep models reliable but quietly strand capacity across the fleet.

To scale this work, we built the Ads Serving Efficiency Agent (ASEA), a top-level orchestration agent that coordinates specialized subagents for inference fleet optimization. These subagents use a shared data layer and domain skills that encode engineers’ decision rules, exclusions, and safety guardrails. Together, they identify opportunities and propose control-plane optimizations across autoscaling, load balancing, unused-deployment retirement, traffic routing, container sizing, capacity estimation, and deployment topology.

The impact came quickly. In its first four months, ASEA contributed to about two-thirds of the capacity efficiency target for our ads inference service. Agents surface opportunities continuously, assemble the evidence, and draft changes; engineers review every proposal and monitor every rollout.

The following sections explain why inference efficiency needs continuous attention, how ASEA scales optimization across the fleet, and how engineers validate the resulting changes.

## Why Inference Fleet Efficiency Drifts Over Time

Inference fleets need spare capacity to absorb traffic spikes and protect latency and reliability. The goal isn’t to eliminate all unused capacity, but to distinguish necessary headroom from capacity that is no longer needed.

That boundary changes as models, hardware, and traffic evolve. Model iterations can change the limiting resource. For example, changes in model architecture can turn an accelerator-bound deployment into a CPU-bound one. If its scaling policy still tracks accelerator utilization, the policy may fail to detect when the deployment approaches its real limit, so the policy must be recalibrated. Similar drift occurs when long scale-down windows preserve capacity after a traffic peak, uneven routing leaves some servers overloaded while others remain underused, or inactive deployments continue reserving resources without serving traffic.

These inefficiencies accumulate gradually, making inference fleet efficiency a continuous optimization problem rather than a one-time configuration setting.

## Why Inference Optimization Suits AI Agents

Keeping an inference fleet efficient requires more than tuning a deployment once. Engineers must repeatedly identify which deployments need attention, determine their current bottleneck, and validate configuration changes as models, hardware, and traffic evolve. The investigation follows a repeatable process, but the evidence and the right next step differ by deployment. This makes the work a strong fit for AI-assisted optimization: Agents coordinate existing checks, interpret their results using encoded engineering expertise, and propose targeted changes for human review.

Default configurations are a major cause of persistent inefficiency. Settings designed for models that need the most headroom can leave excess capacity allocated to other models. Manual tuning cannot keep pace either because optimal values go stale soon after they are set.

Three characteristics make this problem well suited to agentic automation:

- Read-intensive : Each investigation requires aggregating data from multiple systems.

- Pattern-driven and parallel: Recurring investigation patterns can be encoded in domain skills, while recommendations are tailored to each model and hardware combination. Agents can run these investigations in parallel across the fleet.

- Verifiable : Every action can be objectively assessed against deployment size, system health, and reclaimed capacity.

Verifiability matters most: If a result can’t be checked, the task can’t be safely delegated.

### Why Agents Complement Conventional Automation

ASEA works alongside existing automation. Scripts and tools run telemetry queries, load tests, and health checks. Agents bring those results together and use domain skills to interpret what they mean for each deployment before recommending a change. For example, low compute utilization might suggest that a deployment has more capacity than it needs. But if memory bandwidth is limiting throughput, reducing capacity may be the wrong choice. Domain skills capture these distinctions and help agents assess each model and hardware combination. ASEA makes this investigation easier to repeat across the fleet. Existing checks still validate the recommendations, and engineers decide whether a change should reach production.

## ASEA’s Agentic Harness Architecture

ASEA turns a manual engineering investigation into a repeatable and scalable workflow. A shared data layer provides consistent evidence, domain skills encode how engineers interpret that evidence, and specialized agents apply those skills across the fleet. Agents may recommend a change or conclude that no action is warranted; engineers retain authority over production changes.

### Layer 1: Unified Data Substrate

The shared data layer gives ASEA’s subagents a consistent view of capacity allocations, latency, routing, load-test results, autoscaling behavior, resource utilization, and serving-system configurations. Before ASEA, engineers assembled this evidence from multiple monitoring systems. The shared data layer makes the same data available to every investigation.

### Layer 2: Encoded Domain Skills

Data alone doesn’t determine whether a change is safe or useful. Each domain skill specifies which signals to query, how to evaluate them, what output to produce, and when not to recommend a change. For example, low compute utilization alone doesn’t justify reducing capacity when memory bandwidth limits throughput. Recording these exclusions prevents agents from repeatedly pursuing plausible but invalid optimizations.

### Layer 3: Agent Orchestration Under Bounded Authority

As the top-level orchestrator, ASEA prioritizes deployments by potential impact and invokes specialized subagents for autoscaling, load balancing, deployment retirement, and regression detection. These subagents gather evidence and draft configuration proposals, but none can change production on its own. An engineer must approve each proposed change before it can reach production. Approved changes roll out through production canaries that engineers monitor and can roll back.

Combined, these layers form ASEA’s agentic harness by structuring its data retrieval, operational guidelines, and execution mechanics. Decoupling data access, specialized domain logic, and agent execution allows each component to be updated independently.

## How ASEA Improves Inference Fleet Efficiency

The following four workflows illustrate how ASEA improves inference fleet efficiency.

### Optimizing Autoscaling Policies

An autoscaling policy determines when capacity is added and when it is released. ASEA uses production load tests and historical traffic patterns to tune three aspects of the policy: the load metric that drives scaling, the scale-up and scale-down utilization thresholds, and the scale-down window that controls how long recent demand keeps capacity in place.

The appropriate load metric depends on the model and hardware. Throughput may be limited by CPU compute, memory bandwidth, accelerator compute, power, network bandwidth, or a latency target. A policy tied to the wrong metric may fail to detect the actual bottleneck or retain more capacity than necessary.

Automated load tests saturate hosts, identify the limiting resource, and provide evidence for setting thresholds with sufficient reliability headroom. Historical traffic patterns help size the scale-down window: long enough to ignore short-lived fluctuations, but short enough that capacity doesn’t stay elevated after a traffic peak.

ASEA first traces a deployment through its scaling policy and container-sizing settings to find the configuration that actually controls its capacity. Those settings can span several configuration layers and shared variables, so the investigation starts with more than reading a single threshold.

ASEA then compares peak resource utilization measured during load tests with the configured scaling threshold. Domain skills guide whether to propose a change or leave the configuration alone. If the evidence supports raising the threshold and the safety checks pass, ASEA drafts a proposal. If the model risks saturation or its bottleneck cannot be addressed by changing the threshold, ASEA declines to recommend that change.

An engineer reviews the proposal and supporting measurements. Approved changes proceed through monitored production canaries, with rollback available if deployment health deteriorates.

### Balancing Load Distribution Across Replicas

A model deployment must reserve enough capacity for its most heavily loaded replicas. When routing concentrates work on a subset of replicas, the entire deployment requires additional capacity even if its average utilization appears safe.

The best signal for balancing requests also depends on the workload. For example, average CPU utilization can hide short-lived pressure and doesn’t capture requests waiting on I/O, as discussed in our earlier work on tail utilization in ads inference . For some workloads, outstanding work normalized by each machine’s capacity provides a more accurate measure of instantaneous load.

ASEA evaluates load counters, health signals, and routing behavior to determine the appropriate balancing signal for each model deployment. This analysis must be repeated across many deployments and revisited as models, hardware, and traffic patterns change. ASEA turns this one-off investigation into a fleet-wide routine.

### Retiring Unused Deployments Safely

Model deployments often outlive the experiments or model architectures they were created for. An idle deployment may remain unnoticed while its capacity stays allocated. While identifying inactive deployments is relatively straightforward, establishing that a deployment is safe to retire requires corroborating evidence and rigorous verification.

ASEA treats missing production traffic as a signal, not proof, because traffic logging may be sampled or may not cover every request path. The retirement workflow therefore requires traffic and utilization telemetry to agree; neither alone is enough.

To qualify for retirement, a deployment must meet three conditions: its utilization must stay near zero across nearly all metric samples over a multi-week observation window, two independent telemetry streams must show zero traffic, and it must still hold allocated replicas. Recently created deployments are excluded because a new deployment may show no traffic simply because traffic has not yet been routed to it.

ASEA assembles this evidence for the deployment owner, who must approve the removal. This workflow has helped reclaim otherwise stranded accelerator and CPU capacity while keeping production safety and authority with the responsible engineers.

### Detecting Efficiency Regressions

Efficiency improvements can erode after deployment. Configuration changes, such as lowering a scale-up threshold during an incident or trying a new load-balancing counter, accumulate over time. Each change may be reasonable on its own, but together they quietly drain fleet efficiency.

ASEA automatically reviews inference fleet configuration changes once they reach production. It maps each change to the affected model deployment, compares production demand before and after the change, and accounts for ordinary traffic variation. When the evidence indicates a likely efficiency regression, it provides a summary to the responsible engineers for investigation. This turns regression detection from a manual audit into a scalable process across the inference fleet.

## Case Study: Twice the Compute, the Same Serving Footprint

A modeling team developed a higher-quality ranking model that required approximately twice the compute per request. A naive deployment would have needed roughly twice as many serving replicas, more than the capacity budget allowed.

Optimizing such a deployment traditionally required infrastructure expertise to analyze latency headroom, load-test results, traffic patterns, and autoscaling behavior. With ASEA, the modeling engineers ran the same investigation themselves, using encoded domain skills and a unified view of the relevant telemetry.

ASEA’s analysis showed that inference used less than 25% of its latency budget. The team used two coordinated optimizations to reduce the required serving capacity:

Coalescing requests into larger batches: Features from concurrent requests were combined into larger contiguous batches. This improved vectorization and cache efficiency at the cost of a small latency increase that stayed well within budget.

Applying a model-specific autoscaling policy: Load tests identified the resource limiting the model’s throughput and provided evidence for selecting its load metric and thresholds. Historical traffic data also showed that the existing six-hour scale-down window kept capacity elevated after the daily peak. Shortening it to one hour allowed capacity to follow declining demand more closely.

Combined, these optimizations reduced the new model’s required serving capacity by approximately 50% relative to an unoptimized, naive deployment. The result: a model with twice the compute per request launched on roughly its predecessor’s footprint, with no additional inference capacity.

## Lessons Learned

- Validation, not discovery, is the bottleneck: ASEA finds opportunities faster than they can be safely validated, and validation must stay independent of the proposing agent.

- Encode when not to act: Recording exclusions, including tests that showed no change was needed, keeps agents from repeating invalid hypotheses.

- Encode how to derive values, not just the values: Hand-tuned settings go stale as models and traffic change; domain skills specify how to derive them from current evidence.

- Never act on missing data alone: Absent traffic may reflect sampling, so retirement requires corroborating signals.

- Domain skills broaden who can optimize serving: Modeling engineers can now make serving changes that once required infrastructure specialists.

## What Comes Next

ASEA now surfaces opportunities faster than we can safely validate them. Our next phase aims to close that gap so we can expand coverage and responsibly increase automation.

### Automate Production Validation at Scale

Today, much of the testing required for proposed changes is still performed manually. Engineers are responsible for identifying which deployments to canary changes to, triggering those canaries, monitoring them, and rolling back if necessary. Multiple engineers could run conflicting tests against the same model deployment without realizing it. The need to manually test proposed changes has become the biggest bottleneck to system optimization.

Many control-plane changes reveal their full effects only under live traffic, true concurrency, and ongoing model refresh cycles. Reproducing those conditions offline would require an environment approaching production scale.

We’re therefore building a deterministic, staged validation system that automates controlled production validation before broader rollout. An agent or engineer submits a narrowly scoped configuration patch and its expected outcome. Independent systems validate the patch, estimate its potential exposure, and construct a sequence of configurations for staged production tests. Each stage begins with limited production exposure and expands only after predefined health and performance criteria pass. A failure at any stage stops the experiment and triggers rollback.

The validation system, not the proposing agent, acts as a sentinel: it controls exposure limits, scheduling, health checks, and rollback. It prevents conflicting tests, limits aggregate fleet exposure, and gives operators a global stop. Engineers retain final approval and monitor the rollout. This separation is intended to increase the rate of controlled validation without allowing agents to define their own safeguards or determine whether their recommendations succeeded.

### Close the Feedback Loop

Today, engineers encode selected findings in ASEA’s domain skills, including cases where testing shows that no change should be made. Next, we plan to feed production-validation and post-deployment outcomes back into the domain skills, so successful and unsuccessful changes can improve future recommendations.

### Expand Coverage

We plan to apply ASEA across more model deployments, hardware types, and serving configurations. As the validation and feedback systems mature, we expect to safely automate a larger share of changes.

## Acknowledgements

We thank Atul Goyal, William Hanwei Liang, Rohith Menon, and Shen Yu for their contributions to this work.

We also thank Neeraj Agrawal, Sean Cannella, Prabhakar Goyal, Jeremy Hintz, Shri Karandikar, Mark Konetchy, Uladzimir Pashkevich, Matt Steiner, and Dimitar Tcholakov for their leadership support.

The post From Domain Expertise to AI Agents: Scaling Ads Inference Fleet Optimization at Meta appeared first on Engineering at Meta .
