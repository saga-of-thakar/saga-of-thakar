# Sagar Thakar

I own product and P&L for ClearTax AI, which builds AI agents for enterprise finance teams. I am an operator, not a career developer. I build with AI, test on real use, and write down what broke.

**At work:** took ClearTax AI from zero to its first 5 customers, built the first products hands-on as a forward deployed engineer, then built the 5-member FDE team. The finance agents line went from 0 to $2M in India. Before that, founded ClearTax's vendor onboarding and KYC API business and scaled it to profitability. That code is private. What is here is my own work.

**A work story:** [From the supplier's dispatch to the paid invoice](https://github.com/saga-of-thakar/saga-of-thakar/blob/main/case-studies/inward-goods-to-payables.md). How we joined e-way bills, e-invoices, SAP and FASTag toll data for a manufacturer, what we got wrong, and what stayed a prototype.

**Award:** [IFTA Fintech Scaleup of the Year](https://youtu.be/ywL3gpLtTvk?t=2236), for the API and supply chain work at Clear.

**Speaking:** co-presented [The Leaders' Guide to Agentic AI](https://www.linkedin.com/posts/sagarthakar_agenticai-cfo-financedataplatform-ugcPost-7459675348297908224-fLON/) at AWS Summit Bengaluru, April 2026, and closed with a live demo of an accounts payable app.

## What I have built

### [Claude agent skills](https://github.com/saga-of-thakar/claude-agent-skills): eight agents I run in daily life
They file meeting notes to the CRM, chase open tasks, draft follow-ups and track my family's meals over WhatsApp. Each one is a skill file you can adapt, with the story behind it.

- **In use:** my agent history showed [roughly 3,900 runs](https://sagaofthakar.substack.com/p/four-agents-3900-runs) by June 2026. Four boring scheduled agents did most of them.
- **What went wrong:** an autonomous agent I was trying out [approved a colleague's leave as me](https://sagaofthakar.substack.com/p/agent-approved-leave). I disconnected it that day.
- **What I changed:** agents now start by proposing. They get caps per run, append-only writes and a small blast radius, and a person sends every outreach message.

### [CountOut](https://github.com/saga-of-thakar/countout): a workout coach that grades every rep
Point a phone or laptop camera at yourself and train. It counts out loud, measures the depth of every squat, push-up and lunge, and shows you the reps to fix. The video never leaves your device.

- **The hard part:** a front camera on a table under-reads squat depth. The fix was to combine hip drop with the 3D knee angle.
- **Proof:** the rep engine is tested on synthetic sets and on four real workout clips with hand-counted reps. I also used those clips for tuning, so it still needs testing on new people.
- **[Try it in your browser](https://saga-of-thakar.github.io/countout/)**, no install and no account.

### [calltape](https://github.com/saga-of-thakar/calltape): record a call on a Mac, then get the transcript
Audio or video, with a transcript that keeps Hindi and English as they were spoken. No driver, no admin rights, no bot in the meeting and no cloud. I built it for my own calls.

- **The hard part:** three videos recorded only my wallpaper while the tool said all was well. It now checks that the picture is really in the file.
- **[Why I built it, and the business case](https://github.com/saga-of-thakar/calltape/blob/main/docs/WHY.md)**

### Smaller tools

| Project | What it does |
|---|---|
| [YouTube context-aware transcripts](https://github.com/saga-of-thakar/youtube-context-transcripts) | Notes that include what was on the screen, and use it to correct the captions |
| [GitHub reviewer](https://github.com/saga-of-thakar/github-reviewer) | Reads a profile the way a hiring leader does, and ranks what to fix. Includes my hiring rubric and the [vibe coding round](https://github.com/saga-of-thakar/github-reviewer/blob/main/VIBE_ROUND.md) I designed. |
| [make-video](https://github.com/saga-of-thakar/make-video) | Turns a short JSON file into an animated MP4 with music, drawn entirely by code |
| [Desk hardware for Claude Code](https://github.com/saga-of-thakar/claude-desk-hardware) | A desk light that shows when an agent needs me, and an approve console still to be tested on real boards |
| [Old Mac tune-up](https://github.com/saga-of-thakar/old-mac-tuneup) | A guide to making an older Intel Mac usable again |

## How I work

- **Start from a real annoyance**, usually my own.
- **Let AI write the code, and own the decisions:** what to build, what counts as correct, and what to cut.
- **Test on the real thing.** My push-up counter passed every synthetic test, then counted 0 of 7 real ones.
- **State the limits** in every README.

## Writing

I write [Building Cool Agents with AI](https://sagaofthakar.substack.com) on Substack. Start with these:

- [The day my agent approved a colleague's leave](https://sagaofthakar.substack.com/p/agent-approved-leave): the seven guardrails I use now
- [4 agents, 3,900 runs: the boring ones win](https://sagaofthakar.substack.com/p/four-agents-3900-runs): what keeps a scheduled agent alive
- [The agent that never lets a lead go cold](https://sagaofthakar.substack.com/p/followup-monitor-agent): why it drafts and a person sends
- [A nutritionist in the family WhatsApp group](https://sagaofthakar.substack.com/p/family-food-tracker-whatsapp): the silent bug that only real users caught
- [How I made AI actually use the web](https://sagaofthakar.substack.com/p/why-clicking-fails): lessons from months of browser automation

Find me on [LinkedIn](https://www.linkedin.com/in/sagarthakar/).
