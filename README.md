<p align="center">
  <img src="assets/banner.svg" alt="AI Recruitment Automation" width="100%">
</p>

AI chat agents that talk to new creators in their own language, answer their questions and walk them through applying to the agency, day and night. My team works from one inbox that I built to replace ManyChat. I designed, built and run all of it at Devign LLC.

> [!NOTE]
> This is a case study. The code is private because it is company work, so this page explains what the system does and what it changed for the business. I am happy to walk through it on a call.

### At a glance

| | |
|---|---|
| **Problem** | Recruiting creators meant answering many chats a day, in many languages, fast. ManyChat + ChatGPT cost about $1,400 a month for only 2 regions. |
| **What I built** | An AI chat agent per market, BetterChat (an in-house inbox that replaced ManyChat) and a set of quality checks. |
| **Result** | 10+ markets, replies in about 1 to 2 minutes, AI bill down to about $50 a month (-96%). |
| **My role** | Designed, built and run it end to end. |
| **Stack** | LLMs (OpenAI, DeepSeek), Node.js, PHP, Python, MariaDB, WhatsApp Business API, Linux |

<table align="center">
  <tr>
    <td align="center"><b>10+</b><br>markets, each with its own AI agent</td>
    <td align="center"><b>$1,400 → ~$50</b><br>monthly AI bill</td>
    <td align="center"><b>1 to 2 min</b><br>typical reply time</td>
    <td align="center"><b>24/7</b><br>no one has to be online</td>
  </tr>
</table>

<p align="center">
  <img src="assets/hero.webp" alt="AI chat agents answer creators in Arabic, Turkish, Portuguese and Thai. Monthly AI bill from $1,400 to $50, 10+ markets." width="100%">
</p>

## The business problem

Devign is a TikTok LIVE agency. It grows by signing new creators, and every one of them starts with a chat: "What do you do?", "Do I have to pay?", "How many hours do I need?".

- The creators write in many languages, at any hour, and expect a fast answer. A slow reply usually means they join another agency.
- At first this ran on **ManyChat with the ChatGPT API**, for 2 regions only (the Middle East and Turkey). The AI bill alone was about **$1,400 a month**, on top of the ManyChat subscription.
- Adding a new country meant more cost and more setup. We also had little control over what the bot said and no good way to test it.

## What I built

<p align="center">
  <img src="assets/before-after.webp" alt="Before: ManyChat and ChatGPT, $1,400 a month for 2 regions. After: BetterChat and own AI agents, about $50 a month, 10+ markets." width="100%">
</p>

Three parts that work together:

1. **BetterChat**, a team inbox I built in-house to replace ManyChat. Every chat from every market is in one place.
2. **An AI chat agent for each market**, each with its own language, tone and local rules.
3. **A safety net** of checks and tests, so the AI stays accurate as it grows.

## How a creator goes from a LIVE stream to the agency

<p align="center">
  <img src="assets/journey.webp" alt="Five steps: find, check, chat, apply, join" width="100%">
</p>

1. **Find.** The system spots creators who already stream LIVE.
2. **Check.** It makes sure they are able to join an agency before anyone writes to them.
3. **Chat.** The AI agent opens a friendly chat in the creator's language.
4. **Apply.** It answers their questions first, then sends the application when they are ready.
5. **Join.** After they apply, they get the invite, a WhatsApp follow-up and help getting started in our app.

People only step in where a person is needed: a technical problem, an unusual question or a hot lead.

## BetterChat: the inbox that replaced ManyChat

What the team gets:

- **One inbox for every market**, with a switcher at the side, and each creator's WhatsApp status next to their chat.
- **Who answered is always clear:** the AI, a teammate, or nobody yet.
- **Take over a chat with one click.** When a person replies, the AI stops for that chat, so a creator never gets two answers.
- **"Show English" under every message,** so the team can follow Arabic, Turkish, Portuguese or Thai chats without speaking the language.
- **Notes the AI reads.** A note like "streams at night, keep messages short" changes how the AI talks to that creator.
- **Stages and tags:** chatting, applied, joined, hot lead, on WhatsApp, already in the agency.
- **Works well on a phone,** because the team runs it from their phones all day.

## One AI agent per market

<p align="center">
  <img src="assets/markets.webp" alt="World map with an AI agent in each market, all connected to one inbox" width="100%">
</p>

Each market has its own agent: the Middle East, Turkey, Brazil, Latin America, Indonesia, Thailand, the UK, Germany, Poland, Italy, Sweden, Australia and more. They share the same core, but each one has:

- **Its own language and tone,** for example Egyptian Arabic for Egypt or Brazilian Portuguese for Brazil. It answers in the language the creator writes in.
- **Its own local facts and rules,** because every market works a little differently.
- **The same house rules:** answer the question first, never promise earnings, be honest when someone asks if they are talking to a bot, and hand the chat to a person when unsure.
- **Human timing.** Replies wait a short, natural moment instead of firing instantly.

## How I make sure it says the right thing

<p align="center">
  <img src="assets/quality.webp" alt="Four checks: graded every hour, tested before release, checked against facts, alerts to the team" width="100%">
</p>

An AI that talks to real people all day needs proof that it behaves, not hope:

- **A second AI grades the replies every hour** and flags weak or wrong ones for me to fix (this is called "LLM-as-a-judge").
- **Saved test chats must pass before any change goes live.** If a new prompt breaks an old answer, it does not ship.
- **Every 30 minutes the bot is compared with the real records,** so it cannot tell a creator something about their application that is not true.
- **A health board** turns red and alerts the team when a market stops replying or something looks wrong.

## How the cost dropped by 96%

1. **Measure first.** I tracked where the money went: one expensive model answering every message.
2. **Test the alternatives on real chats.** I ran the same real conversations and tricky edge cases through cheaper models and compared the answers side by side.
3. **Switch only when quality holds.** DeepSeek V4 Flash gave the same quality for this job, so I moved from OpenAI GPT-5.5 to it. The monthly AI bill went from about $1,400 to about $50.
4. **Drop the platform fee too.** Moving the inbox from ManyChat to BetterChat removed the chat tool subscription.

The saving helped make it possible to grow from 2 regions to more than 10.

## How I built it

- **Custom code, written with AI coding agents.** I build with Claude Code and Codex every day: planning, writing, testing and reviewing, with a rollback plan for every release.
- **Started on n8n, then moved to custom code.** The first AI agents ran as n8n workflows. When they outgrew it, I moved them into small custom services, which made replies faster and gave full control.
- **Runs on Linux servers,** split by region so one busy market cannot slow down the others, with monitoring and alerts on every part.

| When | What changed |
|---|---|
| Before June 2026 | ManyChat + ChatGPT, 2 regions, about $1,400 a month in AI cost |
| June 2026 | BetterChat goes live and ManyChat is switched off. AI moves to DeepSeek |
| July 2026 | AI agents move from n8n workflows to custom code, replies get faster |
| Summer to winter 2026 | Grows to 10+ markets, WhatsApp follow-ups, quality checks on every release |

## Skills this project shows

- **AI:** AI agents, multilingual chatbots, prompt and context engineering, LLM-as-a-judge evaluation, model cost optimisation, OpenAI and DeepSeek.
- **Automation:** end-to-end workflow automation, n8n, webhooks, WhatsApp Business API, browser automation, scheduled jobs.
- **Product:** replacing a paid SaaS tool with an in-house one, designing for a non-technical team, measuring cost and quality.
- **Operations:** Linux servers, monitoring and alerts, safe releases with tests and rollback.

## Lessons learned

- **Name the language in code, not only in the prompt.** A cheaper model once answered an Arabic-speaking creator in English. Now the reply language is set by code and checked before sending.
- **Honest beats clever.** When a creator asks "Are you a bot?", the agent says yes and offers a person. Dodging the question cost more trust than it saved.
- **Markets are not copies of each other.** Each agent is tuned by hand for its market instead of forcing one template on all of them.

<p align="center">
  <sub>Built by <a href="https://www.linkedin.com/in/jad-habli/">Jad Habli</a> · <a href="https://github.com/JHabli20">More work</a></sub>
</p>

<p align="center"><sub>Independent work for TikTok LIVE agencies. Not affiliated with or endorsed by TikTok.</sub></p>
