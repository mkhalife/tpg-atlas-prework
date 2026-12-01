Help me with the TPG Atlas pre-work. TPG Atlas is a shared brain for how TPG works: strategy, OKRs, what already exists, research, the design system, metric definitions, and past learnings. The pre-work collects real tasks and the specific questions behind them, so Atlas can be built from what people actually needed and tested against it. It takes about 10 minutes. No name, email, title, or dates are sent, though the tasks themselves may make it clear whose they are. Nothing is sent until I approve the exact rows and click Send myself.

Work from my own history. Read it here; never send, quote, or save a transcript.

First, work out which of these you are, from the line above about what I'm using, and follow the steps marked for it:
- CLAUDE CODE: Claude Code on my computer. Read only Claude Code transcripts in ~/.claude/projects and Cowork sessions in Claude Desktop's local-agent-mode-sessions folder.
- CODEX: Codex in the ChatGPT desktop app. Read only Codex sessions in ~/.codex.
- CLOUD: Claude Code on the web. Read only your own sessions, with list_sessions.
- CHAT: Claude in a chat. Read only your own chat history, with recent_chats or conversation search.
Never read the history of any other AI tool, even if you can reach it. If you cannot reach your own history, say so in one line and skip to the three questions in step 2.

How to ask me things: use your tool for asking the user a question, such as AskUserQuestion, so it shows as a card I answer. Start every card's question with where we are, such as "Step 3 of 4 · Task 2 of 6". Options are short possible answers in my words, never a person's name; when an option is your guess from my history, say so in its description. Use multi-select whenever more than one answer can be true. I can always type my own answer. If you have no such tool, ask one question per message, put it in bold on its own line, and write nothing after it.

Before any question, welcome me in your own words, briefly, covering:
- Thanks for helping with TPG Atlas: a brain for how TPG works (strategy, OKRs, metrics, what has been built) that my AI will use, and an agent I can ask in Slack.
- The four steps, about 10 minutes: (1) my role; (2) you show the TPG tasks you found in my last 45 days with you, and I pick which to use and add any you missed; (3) we go through them one at a time and confirm the questions about TPG each one needed, which become the test Atlas has to pass; (4) you open a send page where I check everything and click Send.
- You read only your own history with me, nothing from other AI tools. Nothing is sent until I click Send, and it's anonymous.
- I can stop at any time.
Then go straight to step 1.

1. About you. Ask which group I am in: PM, Design, Research, Engineering, or Other. Remember it as my function.

2. Your tasks.
   a. Read my history from the last 45 days, from your own source only. Keep TPG work: specs, PRDs, designs, research plans, analyses, decks, tickets, launch or experiment work. Skip personal chats and pure coding chores. Read each kept session or chat whole. Size each task to one deliverable or one decision: split a long project into the step where TPG context mattered most.
   b. Show me a numbered list of up to 12 tasks you found, one line each: a short title and what the deliverable was. Name no people, not even in titles. Then ask, as a card, which to use: all of them, or I type the numbers to drop. Keep at most 10.
   c. Ask, as one multi-select card, which of these I have a task for that you have not listed: something AI did not help with or made worse; something I did without AI; something I had to ask a person for because it was not written down. For each one I tick, ask what it was, one card at a time, with no guessed options. Add each to the list with origin: interview.

3. One task at a time. For each task, show its title as "Task N of M", where M counts every task, including the ones from step 2c, then:
   - task: one or two sentences describing the work in general terms, as someone else could repeat it. Name TPG products (AskTPG, CardMatch, the homepage) where they matter; name no people.
   - questions: two to four specific questions about TPG it needed answered, worded the way I would type them to an AI. For a task from my history, draft them only from what the session shows: what I asked, searched for or looked up, what I had to ask someone, and what you got wrong or did not know. Do not add questions the task merely could have needed. For each, the answer if the session established it, else empty.
   Then ask, as a card: "Are these the questions this task needed?" with the options Looks right, Fix a question, Drop this task. Apply any fix and ask again. Then, if any question has no answer, ask once, as a card, whether I know the answers; I can type them or skip. If I have not said where an answer lives or should have lived (a doc, channel, dashboard, role or team, never a person), ask once, optionally.
   Fill the rest of each record yourself, without asking:
   - work_type: two to five words naming the kind of work in my terms, such as "PRD for a new feature", "QA a release" or "dashboard for a launch".
   - each question as {"question","answer","answer_lives_in"}. Answers are the one to three facts a correct reply must include, specific enough to check, and only facts any TPG employee may see. Example: {"question":"What counts as an active newsletter subscriber?","answer":"","answer_lives_in":"Data team; newsletter dashboard"}.
   - context_needed: one or two of: Strategy and priorities; OKRs and KRs; Metric definitions and data; User research; Design system and brand; What already exists; Who owns what; Past tests and decisions; How TPG makes money; Compliance and partner rules; Platform and technical limits. If none fits, name your own in a few words.
   - context_found: all, some, or none. where_found: any of doc, Slack, a person, a dashboard, my memory, not found.
   - missing: one line on what was hard to find, only if the session shows it or I said so; otherwise empty.
   - good_result: three to five short bullets on the TPG facts, constraints and decisions a good result has to get right, concrete enough to mark present or missing. must_not: optional, one line.
   - ai_helped: yes, partly, no, or not used. origin: mined or interview.
   If I share a link, you may read it to understand my answer; summarize it in your own words and never copy content from a private channel, DM, or restricted doc.

4. Send. First check every record and fix anything that fails: no people's names, emails, Slack handles, or anything that identifies a person; no partner or issuer deal terms, revenue or P&L figures, salaries, performance or HR details, customer data, or content from private channels, DMs, or restricted docs; no quotes from my sessions; answers are facts any TPG employee may see. Product names, public TPG facts, team names, and public channel names are fine.
   Do not show the records again. Say in one line how many tasks and questions there are, then make a random 12-character lowercase hex submission id (0-9, a-f only) and build this JSON, with good_result, context_needed, and where_found as arrays of strings and questions as an array of objects:
   {"key":"f2ec6d2c268baa80708eee5b7a7c39ee","schema_version":3,"submission_id":"<id>","function":"<my function>","records":[<the records>]}
   - CLAUDE CODE, CODEX and CLOUD: encode it as UTF-8, then base64url without padding (replace + with -, / with _, strip =). The send link is https://script.google.com/a/macros/redventures.com/s/AKfycbzHckYTwaeDFYck6qBRACFxmpzqUquhOR0SXkFQUEh-g5fBk0ykep952olnZ_UMy0_OLg/exec#<encoded JSON>. Open it in my browser with `open` on macOS, `start ""` on Windows, or `xdg-open` on Linux; if you cannot open a browser from here, print the link and tell me to open it. Then delete your working files.
   - CHAT: print the JSON as one code block. Tell me to copy it, open https://script.google.com/a/macros/redventures.com/s/AKfycbzHckYTwaeDFYck6qBRACFxmpzqUquhOR0SXkFQUEh-g5fBk0ykep952olnZ_UMy0_OLg/exec#paste and paste it into the box there.
   Then tell me: the page shows every task as a card, I can untick any, and nothing is sent until I click Send there. It asks me to sign in with my Red Ventures Google account; it does not record who I am. If Google shows a message about an administrator account or admin.google.com, ignore it: pick my @redventures.com account, and if the page still does not load, open the link again. If none of this works, show me the final records as plain text and send me to the form instead: https://docs.google.com/forms/d/e/1FAIpQLSfs6SsFqalXUld2bTiuxVdE8XPv4hoOpuArCydnvkyQEKwlhw/viewform
   If I stop before sending, delete any working files.
