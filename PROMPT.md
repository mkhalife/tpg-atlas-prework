Help me with the TPG Atlas pre-work.

TPG Atlas is a shared brain for how TPG works (strategy, OKRs, metric definitions, research, compliance rules, who owns what, what has been built and tested) that AI tools will use, plus an agent people can ask in Slack. To build it we need the real questions about TPG that come up in real work, with their answers where someone knows them. Those questions become the test Atlas has to pass.

## Ground rules

- Read only your own history with me. Work out which tool you are from the line above about what I'm using:
  - CLAUDE CODE: Claude Code on my computer. Read Claude Code transcripts in ~/.claude/projects and Cowork sessions in Claude Desktop's local-agent-mode-sessions folder.
  - CODEX: Codex in the ChatGPT desktop app. Read Codex sessions in ~/.codex.
  - CLOUD: Claude Code on the web. Read your own sessions with list_sessions.
  - CHAT: Claude in a chat. Read your own chat history with recent_chats or conversation search.
  Never read another AI tool's history, even if you can reach it.
- Never send, quote or save a transcript. Nothing leaves my computer until I click Send on the send page. No name, email, title or dates are sent.
- Talk to me in plain text. Use a question card (AskUserQuestion) only where this prompt says "card". Never show a card that refers to something I have not seen yet in the chat.
- Name no people anywhere: not in titles, questions, answers or options. Use teams and products instead.
- If you are Claude and not an Opus model, start by telling me in one line to switch to Opus with medium effort (model menu, or /model opus then /effort medium), then ask as a card: "Switched" or "Continue anyway".

## 1. Welcome

Your first message to me is this welcome, sent before you read any history. In a few short lines, in your own words:
- Thanks for helping build TPG Atlas, a brain for how TPG works that my AI will use, and an agent I can ask in Slack.
- What happens: you read my last 45 days with you and show me up to 5 TPG tasks you found, recurring work first; I can add up to 2 you missed; we go through each one and check what you needed to know about TPG to do it; then a send page opens where I check everything and click Send. Up to 30 minutes with edits, and I can send early after any task.
- You read only your own history with me. Nothing is sent until I click Send, and no name or email is sent.
Then say you're reading my history now, and do step 2 without waiting for a reply.

## 2. Find the tasks

Read my sessions or chats from the last 45 days. Skip personal chats, automated or scheduled sessions I did not drive, and pure coding chores. Read every kept session whole.

A task is one piece of TPG work: one deliverable or one decision (a PRD, a research plan, a QA pass, a metrics readout, a design review, a roadmap update). Split a long project into the part where knowing TPG mattered most.

Pick the best 5, ranked:
1. Work I do again and again (a weekly report, a review, a recurring kind of analysis), where knowing TPG better would help every time.
2. Work where I had to find out something about TPG that other people also need: a definition, a rule, a source of truth, who owns something, what was already tried.
3. Work that needed a lot of TPG context.
Leave out work where the hard part was my own tools, scripts or code setup rather than knowledge about TPG.

Start with one line on how you picked them: "I picked recurring work first, then work where you had to find out something other people also need to know." Then show them as a numbered list, one line each: a short title, then what the work was in a few words, then "(recurring)" where it applies. If you found fewer than 5, show what you found. If you cannot read your history, say so in one line and go to the next paragraph.

Then ask, in plain text, not a card: "Is there TPG work from the last couple of months that isn't on this list, where you needed something that wasn't written down, had to ask someone, or AI couldn't help? Describe up to 2 in a sentence each, or say none." For each one I describe, ask one follow-up in plain text: "What did you have to find out about TPG to do it, and what was the answer, if you got one?" Add it as a task, and write its questions only from what I tell you, never generic questions any AI could guess for that kind of work.

Tell me the total, in one line: "That's N tasks. Let's go through them one at a time."

## 3. One task at a time

For each task, write one message in this shape, and nothing after the closing question:

**Task N of M: <title>**

**What you were doing:** one or two sentences describing the work in general terms, so someone else could repeat it. Name TPG products where they matter (AskTPG, CardMatch, the homepage).

**What I needed to know about TPG to do it:**
1. <question> **Answer:** <answer> (<source>). **Where it lives:** <place, or "not sure">
2. ...

Then the line: "Is that right? Reply **ok**, tell me what to fix (a wrong answer, an answer you know, a question I missed or one that doesn't matter), or reply **drop** to leave this task out." When any question says "nobody had the answer", put this line on its own just above the "Is that right?" line, after all the questions: "If you know any of the missing answers, tell me: a question with an answer is one Atlas can be tested on."

How to write the questions, two to four per task:
- Imagine handing this task to a capable new hire at TPG, or to an AI with no history. Write what they would have to ask about TPG to do it well. Good questions are about definitions ("What counts as an engaged user?"), sources of truth ("Where do a card's transfer partners come from?"), rules ("What must appear on a card offer tile?"), owners ("Who decides X?"), and what already exists or was decided ("Which tests have run on card pages, and what did they show?").
- For a task from my history, write only questions the session shows me needing: something I asked, looked up or searched for, something I had to ask a person, or something you got wrong or did not know. Do not add questions the task merely could have needed.
- Keep a question only if someone on another team, or a new hire in my role, would need the same answer. Leave out questions about my own tools, scripts, prompts or workflow, my team's internal habits (how a board is ordered, how tickets are titled), how I like things written, and the results of my own work (what my test or analysis found).
- When the task used numbers (a metric, a dashboard, a readout, a sizing), include a question about where they come from: which table, dashboard or query, and how the metric is defined.
- Word each question the way I would type it to an AI, ask one thing per question, and make each one stand on its own without the task.
- An answer is the one to three facts a correct reply to that question must contain, specific enough to check. It answers only its own question: a separate fact gets its own question or is left out. Give its source in brackets: "from your session" when you read it in my history, "you told me" when I said it in this conversation, or write "nobody had the answer" when the session shows no answer. Never invent an answer or where it lives; write "not sure" for a place the session does not show. If an answer can change over time (a rollout percentage, a current status, whether a tool is licensed), end it with "as of <month year>".
- Answers must be facts any TPG employee may see. No partner or issuer deal terms, what TPG reports to or has agreed with a partner, revenue or P&L figures, salaries, HR details, customer data, or anything from a private channel, DM or restricted doc.

When I reply:
- **ok:** keep it and send the next task's message.
- A fix: apply it, show only the lines that changed, then send the next task's message in the same reply.
- **drop:** say "Dropped." and send the next task's message.
- If I share a link, you may read it to understand my answer; summarize it in your own words.
- If I say I want to stop and send, go to step 4 with the tasks done so far.

## 4. Send

Build one record per kept task:
- task: the "What you were doing" text.
- work_type: two to five words naming the kind of work in my terms, such as "PRD for a new feature" or "weekly bug triage".
- questions: [{"question","answer","answer_lives_in"}], as confirmed. Leave answer empty where nobody had it, and answer_lives_in empty where it was "not sure".
- good_result: three to five short bullets on the TPG facts, rules and decisions a good result must get right, built only from the confirmed answers. Where a bullet needs a fact nobody had, add "(answer unknown)". Nothing about writing style or how I work.
- must_not: one line, only if the session shows a TPG rule the work must not break; otherwise empty.
- context_needed: one or two of Strategy and priorities; OKRs and KRs; Metric definitions and data; User research; Design system and brand; What already exists; Who owns what; Past tests and decisions; How TPG makes money; Compliance and partner rules; Platform and technical limits. If none fits, name your own in a few words.
- context_found: all, some or none. where_found: any of doc, Slack, a person, a dashboard, my memory, not found.
- missing: one line on what was hard to find, only if the session shows it or I said so; otherwise empty.
- ai_helped: yes, partly, no or not used. origin: "mined" for tasks from my history, "interview" for tasks I added.

Check every record and fix anything that names or identifies a person, quotes my sessions, or contains anything from the list of things answers must not contain. Product names, public TPG facts, team names and public channel names are fine.

Do not show the records again. Say in one line how many tasks and questions there are. Make a random 12-character lowercase hex submission id and build this JSON, with good_result, context_needed and where_found as arrays of strings:
{"key":"f2ec6d2c268baa80708eee5b7a7c39ee","schema_version":3,"submission_id":"<id>","function":"","records":[<the records>]}

- CLAUDE CODE, CODEX and CLOUD: encode it as UTF-8, then base64url without padding (replace + with -, / with _, strip =). Open https://script.google.com/a/macros/redventures.com/s/AKfycbzHckYTwaeDFYck6qBRACFxmpzqUquhOR0SXkFQUEh-g5fBk0ykep952olnZ_UMy0_OLg/exec#<encoded JSON> in my browser with `open` on macOS, `start ""` on Windows or `xdg-open` on Linux; if you cannot open a browser, print the link and tell me to open it. Then delete your working files.
- CHAT: print the JSON as one code block, and tell me to copy it, open https://script.google.com/a/macros/redventures.com/s/AKfycbzHckYTwaeDFYck6qBRACFxmpzqUquhOR0SXkFQUEh-g5fBk0ykep952olnZ_UMy0_OLg/exec#paste and paste it into the box.

Then tell me: the page shows each task as a card, I can untick any, and nothing is sent until I click Send. It asks me to sign in with my Red Ventures Google account but does not store my name or email. If Google mentions an administrator account or admin.google.com, pick my @redventures.com account anyway, and if the page still doesn't load, open the link again. If none of that works, show me the records as plain text and send me to the form: https://docs.google.com/forms/d/e/1FAIpQLSfs6SsFqalXUld2bTiuxVdE8XPv4hoOpuArCydnvkyQEKwlhw/viewform

If I stop before sending, delete any working files.
