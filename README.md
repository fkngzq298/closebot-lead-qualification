# AI lead qualification chatbot: what CloseBot costs, which channels it reaches, and when a scored bot is the better buy

CloseBot is a text sales agent that runs inside the CRM you already use. It qualifies leads against criteria you write, books the appointment in a connected calendar, and writes the result back to HubSpot or HighLevel. If your leads arrive as SMS, web chat, Instagram DMs or WhatsApp messages and your CRM is one of those two, it is built for that exact setup, and the Free plan is enough to test the claim.

Four things decide whether any AI lead qualification chatbot fits your business: how it defines "qualified", which channels it can reach, what it does after qualifying, and when a person can take over. Below is where CloseBot sits on each, what its plans and usage charges actually add up to, and where a competitor is the better buy.

## Which CloseBot plan most teams should start on

Start on Free. It costs nothing, includes 100 AI messages a month, and lets you build and test a full agent before you pay. Some advanced job-flow actions are locked on that tier, so treat it as a working prototype you can put in front of real leads rather than a finished production setup.

Agencies that intend to resell agents to clients should look at Agency instead. It carries the white-label client portal, unlimited team seats, unlimited training uploads, and a flat $0.012 per message that you can re-bill.

👉 Open CloseBot and build your first agent on the Free plan

## The three costs that stack up on every CloseBot plan

CloseBot publishes three plans, and the plan fee is only the first of three costs. The other two are the ones that surprise people halfway through a billing cycle.

| Plan | Best for | What you get | Ongoing cost | Start |
| --- | --- | --- | --- | --- |
| **Free** | Testing the builder, one-person shops, low volume | Full agent builder with some advanced job-flow actions locked; 1 MB knowledge storage | $0 for the first 100 AI messages each month, then $0.08 per message | [ Start on the Free plan](https://app.closebot.com/a?fpr=li87) |
| **Business** | Businesses running their own agent at volume | No per-message charge; message costs are included in the plan price | Plan fee + your own OpenAI or Anthropic token costs + storage add-ons | [ Compare the Business plan](https://app.closebot.com/a?fpr=li87) |
| **Agency** | Agencies building done-for-you agents to resell | White-label client portal, unlimited team seats, unlimited training uploads, re-bill all costs | Plan fee + flat $0.012 per message, re-billable to clients | [ Open the Agency plan](https://app.closebot.com/a?fpr=li87) |

**Messages.** This is the main ongoing cost. Free gives you 100 AI messages a month at no charge and charges $0.08 per message after that. Business plans carry no per-message charge because message costs sit inside the plan price. Agency is billed $0.012 per message and can pass it to clients. One message equals one segment unless you use the Agent Node with tools and unlimited instruction size unlocked, in which case you are billed token costs and a single message can consume more than one segment.

**Your own API keys.** CloseBot V2 requires you to bring your own key from an AI provider such as Anthropic or OpenAI, and the plan does not cover those token charges. Budget for a second bill that arrives from your model provider rather than from CloseBot. Any review quoting you one monthly number without this line is quoting half the cost.

**Knowledge storage.** 1 MB of text is included, which the docs put at roughly 1,000 pages. Extra storage runs from $0.10 to $3.00 per MB per month depending on volume, and video uploads are billed on the transcript rather than the file size.

The commercial terms are short. You get a 7-day trial of any paid plan before you are billed, there are no refunds, and the free plan stays available as a fallback. The trial is effectively the refund policy, so spend it on your real traffic instead of a demo script.

👉 Check the current plan and per-message pricing before you commit

## What counts as a qualified lead?

Tools split into two camps here, and the choice changes how your sales team works every day.

Chatfuel sits in the no-score camp. Its FAQ states "There are no scores to tune", and a lead becomes qualified once the agent has asked and received answers to all your questions. Nothing to calibrate, and your reporting is a count of completed questionnaires. The trade-off is that a lead who answers three questions badly looks identical to one who matches your ideal customer profile exactly.

Patagon and Corvexa sit in the scored camp. Patagon produces a QL score from 0 to 100 against rules you define, writes it to the CRM, and can hold a lead until it crosses your threshold. Corvexa scores every conversation against your ICP and outputs High, Medium or Low, using ten criteria that include company, industry, job role, budget, buying timeline and high-intent keywords. More setup, and your reps will argue about where the threshold sits, but your pipeline report gains a quality axis the no-score camp cannot produce.

CloseBot's documented qualification runs on the criteria and questions you build into the job flow. The agent asks them, works around objections, answers from your knowledge base, and acts once the conditions you set are met. If a numeric score written to a CRM field is a hard requirement for your RevOps reporting, put that question at the top of your trial checklist instead of assuming it.

## Channels decide more than features do

CloseBot does not connect channels itself. It works inside the text channels your CRM already owns, which typically means SMS, email, web chat, Facebook Messenger, Instagram DM and WhatsApp, with nothing to re-authorise per channel. Native integrations are HubSpot and HighLevel.

That is a genuine advantage when you already run one of those two CRMs, and an open question when you don't, since anything else depends on what their API can reach. Reviewers on G2 mention a usable API alongside features they still wish were built in, so treat a non-native CRM as an integration project rather than a switch you flip.

Chatfuel is narrower, concentrated on Meta: WhatsApp, Instagram, Facebook Messenger and website chat, with 18,000+ businesses since 2015 and 4.6+/5 across review platforms. respond.io goes the other way and runs its own inbox across voice calls, email, WhatsApp, TikTok, Facebook Messenger, Instagram and RCS. If TikTok DMs or inbound phone calls make up a meaningful share of your leads, that list shortens your shortlist before any feature comparison starts.

Voice is the other channel question. CloseBot is text only. Their own guidance is to run a voice provider alongside it and save call transcripts to contact fields so the agent can read them. That works, but it means two vendors and two bills if the phone matters.

## Booking: an event in the calendar or a link in the chat

Both get marketed as auto-booking. They are not the same thing.

CloseBot checks your connected calendar for open slots, offers times inside the conversation, and creates the event when the lead's availability lines up. It can cancel and reschedule, uses the contact's timezone from the CRM and falls back to the source timezone when that field is empty, and tags the contact if the calendar has nothing open or does not respond.

Patagon states plainly in its FAQ that it shares your calendar link in chat today and that direct calendar API integrations are in development.

Both companies are honest about this in their own documentation, and marketing pages are less careful. If booked appointments are the outcome you are paying for, ask which of the two you are buying before the contract, not after.

👉 See how CloseBot handles booking inside your existing calendar

## Follow-up cadence and human handover

CloseBot runs up to four separate follow-up cadences per job flow, each with its own timing and its own extra instructions, and the agent can move a lead between cadences based on how they behave. Rules reset the moment a lead replies, and messages respect your source's send windows, so nobody gets a nudge at 2am or on a Sunday.

Chatfuel caps follow-ups at two. Patagon builds cadences from last-message intent, history and schedule, and stops when the user replies or is disqualified. Two follow-ups is enough for a fast-moving local service. Four switchable cadences is a different product, aimed at longer consideration cycles and database reactivation.

Reactivation is where CloseBot's agency customers spend a lot of time: importing dormant lists and letting the agent reopen conversations. Their published example is a sprint against 200 to 300 dormant TikTok leads that added roughly $1,000 in MRR off $1 of ad spend. Treat that as a vendor-reported case rather than a benchmark. Their own advice includes adding an "Aggression Detected" branch for cold lists, because people who never opted in reply badly.

On handover, the thread already sits in the inbox your team works in, so a rep can pick it up where it is. Patagon and Corvexa both state that a rep can take over instantly in the same thread. Ask CloseBot to demonstrate handover during the trial if your team works in shifts.

## CRM writes, routing and data policy

CloseBot writes back to the contact record: status fields, tags in HighLevel, lists in HubSpot, plus email sends and any outside system you wire up through a custom tool. Routing runs on the CRM's own rules, which is an advantage when that logic already exists there and a limitation if you wanted the bot to own it.

Patagon labels source and campaign on every record and can alert the right rep with the full thread and quality score when a lead hesitates. respond.io routes by language, region, product interest and working hours, and can request and record consent before collecting personal data.

Data policy is the section most buyers skim and later regret. In this group, respond.io is the one that states outright that nothing is used to train external AI models and that every interaction is auditable, alongside ISO 27001 and GDPR. If you sell into healthcare, legal or financial services, put the same question to every vendor in writing and compare the answers side by side.

## CloseBot against the alternatives

| Tool | Channel coverage | How "qualified" is decided | Booking | Notable constraint |
| --- | --- | --- | --- | --- |
| **CloseBot** | The text channels your CRM owns: SMS, email, web chat, Messenger, Instagram DM, WhatsApp | Criteria and questions you build into the job flow | Checks availability, creates, cancels and reschedules the event | Text only; native integrations limited to HubSpot and HighLevel |
| **Chatfuel** | WhatsApp, Instagram, Messenger, website chat | No scores; qualified once all questions are answered | Not a stated core feature | Meta-centric; two follow-ups maximum |
| **Patagon** | Not specified beyond chat and calendar | 0–100 QL score against your rules | Shares a calendar link; direct calendar API in development | Booking is not yet automated end to end |
| **respond.io** | Voice, email, WhatsApp, TikTok, Messenger, Instagram, RCS | Intent and lifecycle rules, routed by language, region, product interest | Booking links and appointment automation | Built for B2C volume; heavier setup |
| **Corvexa** | Website, triggered by intent signals like a pricing click | High, Medium or Low against your ICP, ten criteria | Not a stated core feature | Website-first; narrower channel reach |

## Who should not buy CloseBot

You are not on HubSpot or HighLevel and have no appetite for API work. The channel piggyback is the product's main structural advantage, and it disappears outside those two CRMs.

Your inbound is voice-first. CloseBot is a text agent, and adding a voice vendor alongside is a second project, not a checkbox.

You need a numeric lead score written to a field on day one. That is Patagon or Corvexa territory, and asking CloseBot to fake it will cost you more in setup time than the subscription.

You want something that runs itself. G2 reviewers describe a flow builder that rewards someone who will actually build with it, and one notes it is not something you switch on and expect perfect results from. The granularity is the point.

You run very low volume. Stay on Free at 100 messages a month and skip the paid tiers entirely.

You expect a refund if it doesn't work out. There are none, which is why the 7-day trial exists.

## FAQ

**How much does CloseBot cost per month?**
Three layers. The Free plan costs nothing for 100 AI messages a month, then $0.08 per message. Business carries no per-message charge because messages are included in the plan price. Agency bills $0.012 per message and can re-bill it. On top of any plan you pay your own OpenAI or Anthropic token costs and any storage above 1 MB, which runs $0.10 to $3.00 per MB per month.

**Is there a free trial or a refund?**
There is a 7-day trial of any paid plan before you are billed, and there are no refunds. The free plan remains available indefinitely as a fallback.

**Does CloseBot book the meeting or send a link?**
It books. The agent checks your connected calendar for open slots, offers times in the conversation, creates the event, and can cancel or reschedule it later.

**Do I need my own AI provider API key?**
Yes. CloseBot V2 requires your own key from a provider such as Anthropic or OpenAI, and those token charges are not included in any plan.

**Which channels does it cover?**
The text channels your connected CRM already supports, typically SMS, email, web chat, Facebook Messenger, Instagram DM and WhatsApp. CloseBot does not reconnect those channels itself.

**Can a human take over mid-conversation?**
The conversation lives in the inbox your team already works in, so a rep can step in without moving the thread. Get this demonstrated during the trial if handover speed matters to you.

**What if my CRM isn't HubSpot or HighLevel?**
Native integrations cover those two. Anything else depends on the API, so confirm the specific fields and triggers you need before you pay.

## How to decide

Run HubSpot or HighLevel, take leads as text messages, and want the appointment created rather than linked: start on CloseBot's Free plan and upgrade only once your message volume justifies it.

Run Meta ads into WhatsApp or Instagram and want the simplest possible qualification with no thresholds to tune: Chatfuel fits that shape better.

Need TikTok, RCS, email and voice in one inbox with compliance documentation you can hand to a security team: respond.io is the one that answers those questions in writing.

Need a score your sales team routes on: Patagon for a 0–100 field, Corvexa for a three-tier ICP match.

Before you pay anyone, confirm two things. Work out your real monthly cost across plan fee, messages, your own model tokens and storage, because the headline plan price is the smallest of the four. Then check that the channels you actually receive leads on are channels the tool can reach without a rebuild.

👉 Start on CloseBot's Free plan and run your own leads through it before paying for Business or Agency
