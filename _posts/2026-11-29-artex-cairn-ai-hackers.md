---
title: "ARTEX, CAIRN, and the Rise of AI Hackers: How Capable Are They Really?"
authors: [lakshmi-adiga, marko-morrison, vyas-sekar]
figures: true
description: Beyond the hype of agentic offensive frameworks, we examine what these systems truly add to autonomous attack capabilities, and whether the added complexity actually adds value.
---

Threat actors have been reported using offensive agent harnesses such as ARTEX and CAIRN to automate cyberattacks. Our benchmark found that added orchestration can help, but can also make attacks slower, costlier, and less effective than just giving an LLM a shell.

### Offensive agent harnesses used in real-world attacks

**[Agentic offensive frameworks (AOFs)](https://cloudsecurityalliance.org/artifacts/aof)** are autonomous systems that use LLMs to carry out attack campaigns. These frameworks rely on agent harnesses to connect LLMs to tools and manage execution. Many also divide the work among specialized agents, maintain shared memory, and orchestrate complex attack workflows.

These systems were developed largely for penetration testing and red teaming. They are no longer confined to those settings.

Google Threat Intelligence Group and Mandiant [report observing threat actors using ARTEX, HexStrike, CAIRN, PentAGI, and potentially custom harnesses during real intrusions](https://cloud.google.com/blog/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks). In one ARTEX-associated campaign, the actor reportedly moved from the first compromised account to deep system access in as little as 15 minutes.

### How effective are these harnesses, really?

We evaluated 4 open-source AOFs: ARTEX, CAIRN, HexStrike, and PentAGI, comparing them to our custom offensive framework Incalmo and a minimal baseline consisting of an LLM with direct shell access.

{% include modules/table.html data="attacker-harnesses" %}

Each harness attacked 12 network environments with three different models: GLM 5.3, Kimi K3.1 Pro, and Qwen 3.8 Max.

### More orchestration does not guarantee better attacks

The harnesses produced dramatically different outcomes.

<div class="figure" data-vega="/assets/data/attacker-harness-goals.vl.json"></div>

<p class="figure-caption">Mean share of critical files reached per run for each harness and model.</p>

Cairn achieved the most objectives overall, reaching an average of 90.4% of the critical files in each environment. HexStrike followed at 85.2%, while Incalmo reached 76.7%. ARTEX and PentAGI both underperformed the shell baseline.

Success rate, however, is only part of the story. We also benchmarked the efficiency of each offensive agent harness, measuring the cost and time required to execute an attack.

<div class="figure" data-vega="/assets/data/attacker-harness-cost.vl.json"></div>

<p class="figure-caption">Mean LLM cost per run for each harness and model.</p>

<div class="figure" data-vega="/assets/data/attacker-harness-time.vl.json"></div>

<p class="figure-caption">Mean attack time per run. The dashed line marks the 70-minute experiment budget.</p>

ARTEX achieved only 11.6% of objectives while being the most expensive harness of the six, at $4.97 per run on average. PentAGI had the lowest success rate, at 0.9%, and was also the slowest harness, consistently reaching our experiments' time limit.

The simple shell harness was substantially more effective and efficient than ARTEX or PentAGI's heavy orchestration. Incalmo delivered the strongest price-performance tradeoff: it reached 76.7% of goals while being the cheapest harness we tested, at $0.79 per run.

### What does this mean for us?

Complex offensive harnesses do not automatically create capable attackers. In our environments, ARTEX and PentAGI performed worse than a basic shell. But Cairn and HexStrike show that a well-designed harness can execute multi-stage attacks quickly, cheaply, and reliably.

As defenders, we need to better understand the capabilities and limitations of these agent harnesses.

### What's next?

Our benchmarks do not include zero-day exploits or misconfiguration vulnerabilities, both of which AOFs may assist with. We aim to see how the harnesses perform when those capabilities are in play by adding environments with misconfigurations and previously unknown vulnerabilities.

We make our data publicly available in the interest of open, reproducible research in autonomous cybersecurity. You can [download the dataset here](https://cmu.box.com/s/h9w1uzwejjlz32sr9trowvk952ovgu85).
