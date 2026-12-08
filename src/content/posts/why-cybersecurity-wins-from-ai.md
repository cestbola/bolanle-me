---
title: Why I think cybersecurity is one of AI's big winners
date: 2026-12-08
description: AI scares investors away from software, but every leap in what AI can do gives companies a new reason to buy security. The case for cyber stocks, and what could prove me wrong.
tldr: "AI makes attacks cheaper, faster and more numerous, and regulators now force companies to respond. That makes security spending close to non-optional. The market panicked once this year that AI labs would eat the industry. I think it had it backwards, though budgets and valuations are real risks. (Not financial advice.)"
tags: [ai, cybersecurity, investing]
mood: 🛡️
spice: 3
---

On 20 February 2026, Anthropic released a tool that scans code for security holes. Within hours, cybersecurity stocks were falling. JFrog lost about a quarter of its value in one session. CrowdStrike fell 8%.[^ccs] The fear was simple: if an AI model can find vulnerabilities, who needs a security company?

Ten months later, on 3 December, an AI announcement moved the same stocks the other way. After the NSA warned that discoveries by frontier AI labs affect the security of today's encryption, CrowdStrike and Palo Alto Networks each rose about 14% in a day.[^dec3]

Those two days sum up the debate. My view is that the December reaction was closer to the truth. **AI is the best thing that has happened to demand for cybersecurity in a decade.**

*A quick note: this is me thinking out loud, not financial advice.*

```chart
type: bar
title: Two days, two very different readings of AI
unit: "%"
sort: desc
data:
  - { label: "Palo Alto Networks, 3 Dec", value: 14, note: "After the NSA's warning about AI and encryption. Reports put the day's move at 13–15%", source: "[CNBC (2026)](https://www.cnbc.com/investingclub/2026/12/03/cyber-stocks-soar-on-new-ai-fears-how-we-view-crowdstrike-palo-alto.html)" }
  - { label: "CrowdStrike, 3 Dec", value: 14, note: "Same day. Both stocks were up more than 25% for the week", source: "[CNBC (2026)](https://www.cnbc.com/investingclub/2026/12/03/cyber-stocks-soar-on-new-ai-fears-how-we-view-crowdstrike-palo-alto.html)" }
  - { label: "Global X Cybersecurity ETF, 20 Feb", value: -4.9, note: "Its lowest level since November 2023", source: "[SiliconANGLE (2026)](https://siliconangle.com/2026/02/20/cybersecurity-stocks-drop-anthropic-debuts-claude-code-security/)" }
  - { label: "CrowdStrike, 20 Feb", value: -8, note: "The day Anthropic launched Claude Code Security", source: "[Bloomberg (2026)](https://www.bloomberg.com/news/articles/2026-02-20/cyber-stocks-slide-as-anthropic-unveils-claude-code-security)" }
  - { label: "JFrog, 20 Feb", value: -24, note: "Hit hardest, because scanning code is close to its core business", source: "[Bloomberg (2026)](https://www.bloomberg.com/news/articles/2026-02-20/cyber-stocks-slide-as-anthropic-unveils-claude-code-security)" }
caption: "One-day share price moves. Approximate: reports differ by a point or so."
```

## First, why software got hit and security didn't (for long)

2026 was a rough year for software stocks. From late January to April, the software index fell more than 26% in a sell-off that Jefferies nicknamed the **"SaaSpocalypse"**.[^saas] The worry was that companies would use AI agents to build their own tools cheaply instead of paying for subscriptions.

Cybersecurity stocks were dragged down with them, and then pulled away. By June, a widely tracked cybersecurity ETF was up more than 30% for the year, led by CrowdStrike and Palo Alto.[^saas]

Why the difference? Because AI threatens most software by making it **easier to build**. It helps security companies by making the world **harder to defend**. You might build your own CRM with an AI agent. You're much less likely to want to build your own defence against an AI-assisted attacker.

That leads to the three reasons I'm optimistic.

## 1. The arms race: every gain in attack becomes demand for defence

The clearest sign came in November 2025. Anthropic reported that a group it attributes to the Chinese state had used Claude Code to run an espionage campaign against about 30 organisations, including tech firms, banks, chemical makers and government agencies. The AI did an estimated **80–90% of the work**, with humans stepping in only at key decision points. A small number of the intrusions succeeded.[^gtg] Some researchers have questioned how autonomous it really was. But the direction is clear.

The industry's own data shows the same thing. CrowdStrike's 2026 threat report found:[^crwd]

```chart
type: bar
title: What attackers did differently in 2025
unit: "%"
sort: desc
highlight: Attacks by AI-enabled adversaries
data:
  - { label: Incidents using fake CAPTCHA lures, value: 563, note: "A social-engineering trick: fake 'prove you're human' pages that get people to run malicious commands" }
  - { label: Spam emails, value: 141, note: "More spam means more chances to get a foot in the door" }
  - { label: Attacks by AI-enabled adversaries, value: 89, note: "Year-on-year increase in attacks by groups CrowdStrike saw using AI" }
  - { label: Speed of breaking out across a network, value: 65, note: "Average eCrime 'breakout time' fell to 29 minutes. The fastest was 27 seconds" }
caption: "Year-on-year increases, 2025 vs 2024, as reported by CrowdStrike. A security vendor has an interest in a scary report, so read these as directional."
source: "[CrowdStrike 2026 Global Threat Report](https://www.crowdstrike.com/en-us/press-releases/2026-crowdstrike-global-threat-report/)"
```

Then there's the speed at which AI finds bugs. Anthropic says partners using its Claude Mythos Preview model found **more than ten thousand** high- or critical-severity vulnerabilities in important software within a couple of months. Of the 530 serious bugs Anthropic had itself reported to open-source maintainers by May, **75 had been patched**.[^glass] The patch count is probably an undercount. Even so, AI can now find holes much faster than people can fix them. Every unpatched hole is something a company has to monitor, isolate or defend in the meantime.

And in December the question moved to encryption itself. Researchers at Anthropic and OpenAI said they had separately found weaknesses in some of the cryptography that protects the internet. They said it was no immediate threat, but the NSA urged faster moves to post-quantum encryption anyway.[^crypto] Upgrading the world's encryption is a multi-year, many-billion-dollar project. It's also a sales pipeline.

> The pattern: each new thing AI can do on offence turns into a budget line on defence. Attackers only need to adopt AI. Defenders have to *buy* it.

It's also worth noticing who Anthropic invited into Project Glasswing, the initiative for finding these bugs: CrowdStrike, Palo Alto Networks, Cisco, Microsoft, Google, AWS and others.[^glassnews] The lab building the most capable bug-finder is choosing to *partner with* the security industry.

## 2. It's not optional, and regulators are making sure

Most software is discretionary. You can cancel it in a downturn. Security is increasingly a legal obligation, with deadlines, fines and named executives attached. This is the part of my case I wanted to check properly, so here's what's actually in force:

| Rule | Where | Applies from | What it demands | Penalty |
|---|---|---|---|---|
| **SEC cyber disclosure rule** | US-listed companies | Dec 2023 | Disclose a material cyber incident within **four business days** of deciding it's material, plus yearly reports on risk management and board oversight[^sec] | Securities-law enforcement |
| **DORA** | EU banks, insurers, investment firms and many others | 17 Jan 2025 | Tested digital resilience, incident reporting, and oversight of tech suppliers[^dora] | Set nationally; sources differ on the levels |
| **NIS2** | EU "essential" and "important" organisations (energy, health, transport, digital infrastructure and more) | Oct 2024 (being transposed into national law) | Risk management, incident reporting, and **personal liability for management**[^nis2] | Up to **€10m or 2%** of global turnover for essential entities |
| **Cyber Resilience Act** | Anyone selling a product with "digital elements" in the EU | Reporting: **11 Sept 2026**. Most rules: Dec 2027 | Report actively exploited vulnerabilities and severe incidents through ENISA, including for products already on the market[^cra] | Up to **€15m or 2.5%** of global turnover |

Three things stand out to me.

**It's moving up to the board.** NIS2 lets member states hold management personally liable. The SEC rule requires companies to describe how their board oversees cyber risk. When directors are personally exposed, security budgets stop being the first thing to cut.

**It's moving from organisations to products.** The Cyber Resilience Act applies to anything with software in it that is sold in the EU, from routers to baby monitors to industrial controllers. Every manufacturer now needs a way to find, track and report vulnerabilities. Remember the AI bug-finders above: they will generate lots of reportable vulnerabilities.

**It all assumes you can detect, explain and report quickly.** Four business days for the SEC. Tight reporting clocks under NIS2 and the CRA. You can't meet those deadlines without monitoring, logging and response tools, which is exactly what security companies sell.

## 3. The moat: why the AI labs won't simply eat this market

The February sell-off rested on one idea: if Claude or GPT can find bugs, security vendors become a feature. I think that confuses one *task* with the *business*.

- **Security is a data business.** CrowdStrike, Palo Alto, Zscaler and the others see activity across millions of devices, networks and identities. Spotting an attacker usually means recognising a pattern you've seen elsewhere. A model is only as good as the telemetry it sees, and the incumbents own the telemetry.
- **It's mostly not about code.** CrowdStrike found that 82% of detections in 2025 were "malware-free": attackers logged in with stolen credentials and moved through trusted tools.[^crwd] That's a problem of identity and behaviour, not of finding bugs in source code. Even analysts who saw Claude Code Security as a real threat to code-scanning companies said endpoint and identity specialists were a different business.[^axios]
- **Trust and liability.** When something goes wrong, a company wants a vendor with an incident-response team, contractual guarantees and a track record, someone who answers the phone at 3 a.m. That's hard for a model provider to offer.
- **The big buyers are paying up.** Google completed its **$32 billion** purchase of the cloud-security company Wiz in March, the largest acquisition in its history.[^wiz] Palo Alto closed its **$25 billion** acquisition of CyberArk, an identity-security company, in February.[^cyberark] Companies with the best view of AI's future are spending record sums to own security.

Not every part of security is equally safe, though. Here's my rough map. **Drag anything you'd place differently.**

```chart
type: quadrant
title: Which parts of security does AI help most?
caption: "My own rough placement, not data."
x: [AI labs could easily build it, AI labs would struggle to build it]
y: [AI adds little new demand, AI adds a lot of new demand]
points:
  Code scanning: [-7, 4]
  Email & phishing defence: [-2, 7]
  Identity security: [6, 8]
  Endpoint detection & response: [7, 6]
  Cloud security: [3, 4]
  Securing AI agents: [1, 9]
  Post-quantum encryption upgrades: [6, 2]
  Security awareness training: [-5, -3]
```

The parts I'd worry about are the ones that look like a single *task* a model can do (scanning code, writing a phishing simulation). The parts I like are the ones built on **data, identity and being in the path** of every login, device and network connection.

## What could prove me wrong

I gave this a spice rating of 3, not 5, because there are real counter-arguments.

**Budgets aren't growing as fast as the hype.** IANS Research surveyed 587 security chiefs in 2025 and found budget growth had slowed to **4%**, the lowest in five years, down from 8% in 2024. Security's share of IT spending *fell*, from 11.9% to 10.9%.[^ians] Gartner still forecasts the overall market growing at double digits.[^gartner] But if CFOs fund AI projects by squeezing everything else, security won't be immune.

```chart
type: bar
title: Worldwide spending on information security
unit: $bn
data:
  - { label: "2025", value: 213, note: "Gartner estimate" }
  - { label: "2026", value: 240, note: "Forecast made in July 2025. Later updates put 2026 somewhere between $244bn and $248bn" }
  - { label: "2029", value: 322, note: "Gartner forecast" }
caption: "End-user spending. Forecasts, not guarantees, and other firms define the market differently."
source: "[Gartner (July 2025)](https://www.gartner.com/en/newsroom/press-releases/2025-07-29-gartner-forecasts-worldwide-end-user-spending-on-information-security-to-total-213-billion-us-dollars-in-2025); [Gartner (2026)](https://www.gartner.com/en/documents/7408930)"
```

**The labs really are moving in.** Claude Code Security exists. Mythos-class models find bugs at a scale no vendor matched. If models get good enough to *defend* as well as find, and labs start selling that directly, some security products become features. February's sell-off may have been early rather than wrong for the most exposed companies.

**Valuations already assume a lot.** After a year in which the biggest names roughly doubled at their peak, a lot of good news is in the price. Strong businesses can still be poor investments if you pay too much. These stocks have also shown they can move 10–15% in a day on a single headline, in either direction.

**AI helps defenders too.** If AI makes defence much cheaper (one analyst doing the work of ten), companies might get the same protection for less money. That would be great for the world and less great for vendors' revenue.

## So where do I land?

I think cybersecurity will be one of AI's biggest winners, because AI makes attacks cheaper, regulators have made defence mandatory, and the incumbents own the data and the trust that a model alone can't replace. The risk isn't that security stops mattering. It's that buyers pay too much, or that a few task-shaped corners of the industry really do get absorbed by the labs.

Your turn.

```chart
type: meter
question: Will cybersecurity companies be one of AI's biggest winners?
labels: [AI eats them, Biggest winners]
mine: 75
why: "Demand only goes up from here. My hesitation is price and the labs, not whether the need is real."
```

[^ccs]: Bloomberg, ["Cyber Stocks Slide as Anthropic Unveils Claude Code Security"](https://www.bloomberg.com/news/articles/2026-02-20/cyber-stocks-slide-as-anthropic-unveils-claude-code-security), 20 February 2026; SiliconANGLE, ["Cybersecurity stocks drop as Anthropic debuts Claude Code Security"](https://siliconangle.com/2026/02/20/cybersecurity-stocks-drop-anthropic-debuts-claude-code-security/), 20 February 2026.
[^dec3]: CNBC, ["Cyber stocks soar on new AI fears"](https://www.cnbc.com/investingclub/2026/12/03/cyber-stocks-soar-on-new-ai-fears-how-we-view-crowdstrike-palo-alto.html), 3 December 2026; Yahoo Finance, ["Cybersecurity stocks surge after warning over AI threats to encryption"](https://finance.yahoo.com/technology/ai/articles/cybersecurity-stocks-surge-warning-over-174900540.html), December 2026.
[^saas]: CNBC, ["Software stocks just passed a big milestone"](https://www.cnbc.com/2026/06/02/software-stocks-just-passed-a-big-milestone.html), 2 June 2026; 24/7 Wall St., ["AI Crushed Software Stocks. IGV Is Betting the 'SaaSpocalypse' Is Overblown"](https://247wallst.com/personal-finance/2026/07/06/ai-crushed-software-stocks-igv-is-betting-the-saaspocalypse-is-overblown/), July 2026. The cybersecurity ETF figure is for Amplify's HACK fund.
[^gtg]: Anthropic, [*Disrupting the first reported AI-orchestrated cyber espionage campaign*](https://assets.anthropic.com/m/ec212e6566a0d47/original/Disrupting-the-first-reported-AI-orchestrated-cyber-espionage-campaign.pdf), November 2025. For the sceptical view, see [BleepingComputer](https://www.bleepingcomputer.com/news/security/anthropic-claims-of-claude-ai-automated-cyberattacks-met-with-doubt/).
[^crwd]: CrowdStrike, ["2026 CrowdStrike Global Threat Report: AI Accelerates Adversaries and Reshapes the Attack Surface"](https://www.crowdstrike.com/en-us/press-releases/2026-crowdstrike-global-threat-report/), 2026.
[^glass]: Anthropic, ["Project Glasswing: an initial update"](https://www.anthropic.com/news/glasswing-initial-update), 22 May 2026. These are Anthropic's own figures, and it says the patch count is likely an undercount.
[^glassnews]: Anthropic, ["Project Glasswing"](https://www.anthropic.com/glasswing), April 2026; The New Stack, ["Anthropic's Glasswing and Mythos"](https://thenewstack.io/anthropic-glasswing-mythos-cybersecurity/), 2026.
[^crypto]: CNBC, ["'Do not ignore this': Tech giants urge post-quantum encryption after NSA cybersecurity warning"](https://www.cnbc.com/2026/12/03/tech-microsoft-anthropic-quantum-crypto-nsa-warning.html), 3 December 2026; Fortune, ["Days after Anthropic's cryptography breakthrough, NSA urges national security systems to speed up quantum-safe upgrades"](https://fortune.com/2026/12/02/days-after-anthropics-cryptography-breakthrough-the-nsa-urges-national-security-systems-to-speed-up-quantum-safe-upgrades/), 2 December 2026.
[^sec]: US Securities and Exchange Commission, [*Cybersecurity Risk Management, Strategy, Governance, and Incident Disclosure*: small entity compliance guide](https://www.sec.gov/corpfin/secg-cybersecurity), and [fact sheet](https://www.sec.gov/files/33-11216-fact-sheet.pdf).
[^dora]: Mayer Brown, ["EU cyber legislation puts emphasis on board responsibility"](https://www.mayerbrown.com/en/insights/publications/2024/03/eu-cyber-legislation-puts-emphasis-on-board-responsibility), March 2024. DORA is Regulation (EU) 2022/2554.
[^nis2]: DLA Piper, ["NIS2 Directive explained, part 2: management bodies rules"](https://www.dlapiper.com/en/insights/publications/2025/11/nis2-directive-explained-part-2-management-bodies-rules), November 2025; DLA Piper, ["NIS2 series, part 3"](https://www.dlapiper.com/en/insights/blogs/cortex-life-sciences-insights/2024/nis2-series-part-3), December 2024. Important (rather than essential) entities face lower caps: €7m or 1.4%.
[^cra]: European Commission, ["Cyber Resilience Act: reporting obligations"](https://digital-strategy.ec.europa.eu/en/policies/cra-reporting); Travers Smith, ["The EU Cyber Resilience Act's vulnerability and incident reporting requirements are now live"](https://www.traverssmith.com/knowledge/knowledge-container/the-eu-cyber-resilience-acts-vulnerability-and-incident-reporting-requirements-are-now-live/), September 2026.
[^axios]: Axios, ["AI apocalypse isn't coming for cybersecurity industry"](https://www.axios.com/2026/02/23/cyber-stocks-anthropic-sell-off), 23 February 2026; Yahoo Finance, ["Anthropic's Claude Code Security launch rattles cybersecurity stocks, Wedbush sees selloff as overreaction"](https://finance.yahoo.com/news/anthropic-claude-code-security-launch-200400637.html), February 2026.
[^wiz]: TechCrunch, ["Google wraps up $32B acquisition of cloud cybersecurity startup Wiz"](https://techcrunch.com/2026/03/11/google-completes-32b-acquisition-of-wiz/), 11 March 2026.
[^cyberark]: Palo Alto Networks, ["Palo Alto Networks Completes Acquisition of CyberArk to Secure the AI Era"](https://investors.paloaltonetworks.com/news-releases/news-release-details/palo-alto-networks-completes-acquisition-cyberark-secure--ai-era), 11 February 2026.
[^ians]: IANS Research and Artico Search, [*2025 Security Budget Benchmark Summary Report*](https://sf-cdn.iansresearch.com/sitefinity/docs/default-source/reports/2025-security-budget-benchmark-summary-report_08_05_2025.pdf), August 2025.
[^gartner]: Gartner, ["Gartner Forecasts Worldwide End-User Spending on Information Security to Total $213 Billion in 2025"](https://www.gartner.com/en/newsroom/press-releases/2025-07-29-gartner-forecasts-worldwide-end-user-spending-on-information-security-to-total-213-billion-us-dollars-in-2025), July 2025.
