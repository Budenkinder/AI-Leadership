# AI Leadership

<p align="center"><img src="docs/images/ai-leadership-cover.png" alt="AI Leadership cover: an engraved compass with a blue needle pointing the direction" width="420"></p>

## Leadership skills and attitudes for the AI transition

Author: Resul Kocyigit · Current version: [PDF](AI-Leadership.pdf) · Last updated: 2026-11-30

> [!NOTE]
> **This is a living document.** AI is changing how work is done, and with it what leaders need to focus on. Tools, practices and research move fast, so this document will keep changing as we learn. Changes are proposed and reviewed through pull requests.

> [!IMPORTANT]
> **Core assumption: accountability stays human.** AI takes over more and more of the doing, but it cannot be held accountable. Leaders stay accountable for direction, decisions and results, and for how people and AI agents work together.

The main outcome of the document is a list of the skills and attitudes leaders need in the AI transition, mapped to three parts of leadership: people management, domain management and strategic leadership. See [Skills and attitudes for the AI transition](#skills-and-attitudes-for-the-ai-transition).

## How this document was created

This document started from a summary of public sources on leadership in the age of AI (see [Sources](#sources)). I challenged every point through comments, based on my own experience in cloud engineering leadership and agile roles, and decided on every change; Claude (Anthropic) drafted the agreed text. Statements taken from a source name that source.

## Contents

- [How this document was created](#how-this-document-was-created)
- [Introduction](#introduction)
- [1. People management](#1-people-management)
- [2. Domain management](#2-domain-management)
- [3. Strategic leadership](#3-strategic-leadership)
- [Skills and attitudes for the AI transition](#skills-and-attitudes-for-the-ai-transition)
- [Sources](#sources)
- [Glossary](#glossary)
- [Create a PDF](#create-a-pdf)
- [License](#license)

## Introduction

As AI takes over more of the doing, leadership moves away from doing the work yourself and towards judging and governing the output, not the task: whether results are correct, safe and compliant. This maps the skills from the sources onto three parts of leadership: people management, domain management and strategic leadership. Examples come from cloud engineering.

## 1. People management

The main shift is from coordinating work to developing people and keeping them confident while their roles change.

- **Coaching and planned development:** AI moves too fast for a yearly development check. Everyone, not only juniors, needs ongoing coaching with clear learning goals reviewed quarter by quarter, aimed at what matters both to the company and to the person. Juniors also lose the routine tickets they used to learn on, so add pair-architecture sessions, game days and incident simulations for them.
- **Psychological safety:** The teams need the right environment to experiment and use AI. And fail without fear, even in production. That includes blameless post-mortems when an AI-generated change breaks something. It also means a safe space for people who don't work with these technologies day to day.
- **Emotional intelligence and change empathy:** Changing roles, responsibilities and accountability trigger reactions in both directions: fear about roles and being still relevant, but also excitement for new tools and platforms. Address both openly. With people who are worried, show each person where their value lies in the new setup and give them a concrete learning path. With the enthusiasts, offer a fast, transparent approval route and a sandbox for new tools, and make them champions who help others instead of going around the rules. For everyone, make explicit who is accountable for AI-generated results, so nobody hides behind the tool or carries unclear blame.
- **Delegation and trust:** give people more autonomy, with clear intent instead of detailed instructions. With agents, intent becomes the critical skill. Whoever hands work to an agent, must state the goal, the context and what good looks like, because the agent delivers immediately and the result is judged against that intent. Vague intent leads to round after round of rework, so delivery gets slower instead of faster. Leaders have to be much clearer when they delegate and trust their teams to feed the model as expected.
- **Protecting energy and focus:** don't let reviews use up all of a person's energy. Automate checks first, review by risk and keep changes small. Take the time for creative problem-solving and better architectures. Use experiments and learning to full up your energy and reserve at least 20% of your calendar for it.
- **New career paths:** As AI changes roles, rewrite job roles and descriptions, not only for new hires but above all for current employees, because they feel the change most. Updated roles also show recognition: they make visible that people's new contribution is valued.
- **Performance Measurement:** the evaluation model stays (individual and role-based performance, plus potential), but the way of working has changed. This must be considered. Leaders need to spell out what an employee's real output is now: the quality and impact of results, good judgment in briefing and reviewing AI, solving problems, and helping others grow.

## 2. Domain management

As a leader it was never about being the best expert in the room. Nowadays it's about knowing enough to judge what AI produces and to set up the system around it. In a domain area it is still important to have domain experts. In enterprise its call subject matter experts.

- **AI literacy:** understand what models and agents can and can't do, ask good questions like about context, tests, review and critically check outputs (Ünal, Egon Zehnder). A leader must master the AI, when demands this from his team-members.
- **Guardrails before trust:** defined rules for AI output must meet (quality, security, compliance, cost), and make sure they are checked automatically before anyone relies on the result. The leader sets the guardrails and their priority; the team decides how to build them.
- **Setting the framework for AI autonomy:** the leader provides the strategy and goals. The teams perform context first, and staying within their constitution for working with AI: the rules, risks and approval points, what agents may do alone and how results are delivered, so that they meet expectations as autonomously as possible.
- **Governance and compliance:** the EU AI Act; The leader's task is to ensure data security and compliance are followed and where models and agents can act: Audit logs on behaviour, output and transactions for traceability. For team members, it means using only approved tools and avoid unapproved AI services. The leader's job is to make the compliant way the easy way, so people don't turn to unofficial "shadow AI" tools.
- **Quality definitions:** be explicit about what "good" means. AI produces plenty of plausible but wrong output (McKinsey). Because agents multiply the amount of output, testing becomes more important, not less. One explicit goal must therefore be "Quality, Resilience and Security First". Leaders make this goal visible, give testing the same priority as delivering features, and eventually use KPIs for governance.

## 3. Strategic leadership

Here the skills shift from long-term plans to bold direction, a trustworthy decision basis and proven value.

The leadership style still adapts to the situation, but the default shifts. Coaching stays at the core. But moves towards context-setting and empowering leadership. Teams first need to be leveled up with new skills, tools, focus and goals, while servant leadership suits a setup that already runs smoothly. Empowering extends to orchestration, shaping how people and agents work together. The standard style moves from "coach" to "coach and orchestrator".

- **Vision and the "why":** setting the aspiration and getting people behind it. McKinsey says outright that this can't be delegated. Why-what-how stays valid, but the weight shifts. The how moves more and more to teams and agents. The what must be stated far more explicitly, because agents work from it directly. The why matters more, because people question their own role. Why and what become the leader's main levers.
- **Trustworthy decision basis:** judgment itself doesn't change; what it rests on and how often it's needed does. Leaders get prepared output, more and more of it AI-supported, and can't check every detail. They need a reliable process behind it: clear sources and assumptions, transparency on what AI produced, and who validated it to what standard. Strategy cycles also get shorter, because AI changes markets, costs and capabilities fast, so an area's direction is reviewed more often, with scenarios instead of fixed multi-year plans. And leaders make the strategic bets on AI itself: where to invest, what to build or buy, which capabilities the area needs, and how much risk it accepts. Accountability stays human.
- **Designing for breakthroughs:** AI learns from historical data and extends existing patterns. It excels at optimising current workflows, but on its own it defaults to incremental improvements and industry best practice. If every company relies on similar models, they all reach the same conventional answers ("strategic convergence") and lose their differentiation. Leaders must therefore frame the bold goal: the contrarian bet, the unarticulated customer need or the 10x ambition with no precedent in past data. They ask better questions, setting a bold constraint instead of asking for improvements: "If we had to deliver this in 10 minutes instead of 10 days, how would we rebuild it from scratch?" Once the direction is set, AI becomes the engine: it stress-tests assumptions, simulates scenarios and speeds up execution (McKinsey).
- **Value-driven AI strategy:** a real business case covering benefit, cost, feasibility and risk, instead of AI for its own sake (Egon Zehnder). In the AI transition, value is often promised but not yet proven, and not every use case delivers it. The leader's job is to turn promises into evidence. Every AI use case needs a measurable proof of value before it scales: what it costs and delivers. Stop when it does not have any value and usage.
- **Stakeholder orchestration and translation:** like a conductor, the leader doesn't play every instrument, but makes sure many players with different parts play in time and in harmony. With AI, more parties have to move together, and faster: Security, Legal, data protection, the Betriebsrat, the business, engineering and vendors, each with its own interests and pace. The leader brings them together at the right moment towards one goal, and translates between the language of technology and what people experience day to day.
- **Communication and humility:** AI transformation doesn't end, so one kickoff message isn't enough. Leaders keep explaining what is changing, why, and what it means for each person; otherwise people fill the gaps with rumours and fear. They listen more than they broadcast, through skip-levels, open forums and regular pulse checks, to learn where people struggle or are excited and what is really happening on the ground (McKinsey). And they use AI visibly themselves, share what works and admit what they don't know. That makes it safe for others to learn, because nobody has all the answers yet.
- **Process harmonisation:** align goals, planning and delivery in one connected flow of tools and data. If the team works in Jira but the OKRs live in Excel, the link between strategy and daily work breaks. This is a strategic issue for four reasons. Agents can only act on what they can reach through connected, agent-readable systems, so fragmented tools are the main blocker for scaling agentic work. Proving AI's value needs traceability from objective to epic, change and deployment, which breaks at every manual hand-over (not human-in-the-loop). And because harmonisation crosses team boundaries, no single team can decide it: but the leader can set the area can set the environment.

## Skills and attitudes for the AI transition

Coaching and empowering stay at the core. What gains weight is clear intent, a trustworthy decision basis and proven value.

| Type | Area | Skill or attitude | What it means in the AI transition |
| --- | --- | --- | --- |
| Attitude | People management | Psychological safety | A safe space to experiment and fail, also for people who feel left behind |
| Attitude | People management | Protecting energy and focus | Automate checks, review by risk, and reserve time for creativity and learning |
| Attitude | People management | Recognition through new roles | Rewrite roles, above all for current employees, to show their new contribution is valued |
| Attitude | Domain management | Respect for subject matter experts | Domain experts stay essential; the leader judges, the experts go deep |
| Attitude | Domain management | Framework for AI autonomy | The leader sets strategy and goals; teams own their constitution for working with AI |
| Attitude | Domain management | Quality, Resilience and Security First | Testing gets the same priority as features, with KPIs for governance |
| Attitude | Strategic leadership | Empowering leadership | Coach and orchestrator: level teams up with skills, tools, focus and goals |
| Attitude | Strategic leadership | Designing for breakthroughs | Frame the bold goal and avoid strategic convergence; AI is the engine afterwards |
| Attitude | Strategic leadership | Value-driven AI strategy | Proof of value before scaling; stop what doesn't deliver |
| Attitude | Strategic leadership | Communication and humility | Ongoing sense-making, listening, and visible use of AI |
| Skill | People management | Continuous development | Quarterly learning goals for everyone, aimed at what matters to the company and the person |
| Skill | People management | Emotional intelligence | Address fear and excitement openly; make accountability for AI results clear |
| Skill | People management | Clear intent in delegation | State goal, context and what good looks like, for people and for agents |
| Skill | People management | Redefining output | Define an employee's real output within the existing performance and potential model |
| Skill | Domain management | AI literacy | Know what AI can and can't do, ask good questions, and master what you expect from the team |
| Skill | Domain management | Guardrails before trust | Define the rules AI output must meet and have them checked automatically |
| Skill | Domain management | Compliant framework | Data security, compliance and audit logs; make the compliant way the easy way |
| Skill | Strategic leadership | Vision and the why | Why and what become the main levers; the how moves to teams and agents |
| Skill | Strategic leadership | Trustworthy decision basis | A reliable process behind decision input, shorter strategy cycles, strategic AI bets |
| Skill | Strategic leadership | Stakeholder orchestration | Bring Security, Legal, the Betriebsrat, business and vendors together, and translate |
| Skill | Strategic leadership | Process harmonisation | Connected tools and data, so people and agents work from one flow |

## Sources

This document summarises the sources below in its own words and links to them. No source material is copied into this repository; the copyright of each source stays with its publisher.

- [Konageski, W. – Leadership in the age of AI: How AI is Changing Leadership? (Management 3.0, June 2025)](https://management30.com/blog/leadership-in-the-age-of-ai-how-ai-is-changing-leadership/)
- [Ünal, A. (2025) – Leadership in the age of artificial intelligence. bmij 13(4): 2406–2418](https://doi.org/10.15295/bmij.v13i4.2660)
- [HPI d-school – Leadership in the Age of AI: Precision and Paradox (March 2025)](https://hpi.de/en/d-school/article/leadership-in-the-age-of-ai-precision-and-paradox/)
- [McKinsey – Building leaders in the age of AI (January 2026)](https://www.mckinsey.com/capabilities/strategy-and-corporate-finance/our-insights/building-leaders-in-the-age-of-ai)
- [Egon Zehnder & Kearney – Leadership in the Age of AI (January 2024)](https://www.egonzehnder.com/leadership-in-the-age-of-ai)

This is a personal view and working document. It does not represent the position of any employer.

## Glossary

| Term                  | Meaning                                                                                                                            |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Agent (AI agent)      | An AI system that carries out tasks on its own, such as writing code, triaging logs or preparing analyses, within set boundaries.   |
| AI literacy           | A solid working understanding of AI: what it can and can't do, how to ask good questions and how to judge its output.               |
| Betriebsrat           | The works council in German companies, with co-determination rights, for example on technical systems that can monitor employees.   |
| Coaching style        | A leadership style that develops people by asking and supporting rather than instructing.                                           |
| Empowering leadership | A leadership approach that equips teams with skills, tools, focus and goals so they can work autonomously.                           |
| Guardrails            | Rules that AI output must meet (quality, security, compliance, cost), checked automatically before anyone relies on the result.      |
| Human-in-the-loop     | A named person reviews or approves a step before it takes effect.                                                                   |
| Intent                | The goal, the context and what good looks like, as opposed to step-by-step instructions.                                             |
| Orchestration         | Bringing many parties, people and agents, together in time and towards one goal, like a conductor.                                   |
| Servant leadership    | A leadership approach in which the leader serves the team, removes obstacles and puts the team's success first.                      |
| Shadow AI             | Unofficial, unapproved AI tools used outside the company's rules.                                                                   |
| Strategic convergence | Many companies using similar AI models reach the same conventional answers and lose their differentiation.                           |
| Subject matter expert | A person with deep expertise in a specific domain.                                                                                  |

## Create a PDF

The PDF in this repository is generated from this README. To create a new version after a change:

```bash
./scripts/build-pdf.sh            # writes AI-Leadership.pdf
```

Requirements: [pandoc](https://pandoc.org) and Google Chrome or Chromium (used headless to print the HTML to PDF). The layout is defined in `scripts/pdf.css` (A4, page numbers, tables that do not split rows across pages).

## License

This document is licensed under [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/). You may share and adapt it for non-commercial purposes, as long as you give appropriate credit to the author, Resul Kocyigit, link to the license and indicate if changes were made. See [LICENSE](LICENSE). The license covers the content of this repository only, not the linked sources.
