# Build software with Claude Code: a course for non-programmers

Dec 13, 2026 · @Alex

## Welcome: start here

This course takes you from never having written code to shipping a small working app, using Claude Code as your builder. You do not need to learn a programming language. You need to learn how to describe what you want, check what you got, and keep your work safe. Plan on about 12 to 16 hours over four weeks, in sessions of 60 to 90 minutes.

### Who this is for

- You have an idea for a tool, site or automation and no coding background.
- You are comfortable installing an app and typing into a text box.
- You have a paid Claude plan (Pro, Max, Ultra, Team or Enterprise) or a Claude Console account. Claude Code needs one of these to sign in.

### The one big idea

You are the **product owner**; Claude Code is the **developer**. A product owner does not write code. They say what is needed, decide between options, test the result, and say "not quite, change this." Every module trains one of those four skills.

### How the course works

Each module has the same parts, so you always know where you are:

- **Goal:** what you will be able to do afterwards.
- **Concepts:** the minimum you need to know, in plain words.
- **Do it:** a hands-on task with prompts you can copy and adapt.
- **Checkpoint:** a short self-test. Move on only when you can answer yes to every line.
- **If it goes wrong:** the usual stumbling blocks.

### Course map

| Module | Skill it trains | Time |
| --- | --- | --- |
| 1. What software is, and what Claude Code does | Mental model | 45 min |
| 2. Set up | Install and sign in | 45 min |
| 3. Your first project | Run the build loop once | 60 min |
| 4. Say what you want | Specifying | 90 min |
| 5. Plan first, then build, then verify | Deciding and testing | 90 min |
| 6. The safety net | Undo, permissions, save points | 75 min |
| 7. Teach Claude your project | Memory and context | 60 min |
| 8. Fixing what breaks | Debugging with Claude | 75 min |
| 9. Capstone: build and share a real app | Everything together | 4 to 6 hours |

Module 10 (about 90 minutes) steps back and names the stages professional teams use, the software development life cycle, and has you document your capstone through them.

### Ground rules that make everything easier

1. **Work in small steps.** One change, one check. Big requests produce big surprises.
2. **Never accept what you have not run.** Open the page, click the button, read the output.
3. **Keep a save point before every risky change.** Module 6 shows how.
4. **Do not paste secrets** (passwords, card numbers, API keys) into prompts or files.
5. **Ask Claude to explain.** "Explain what you just did as if I have never coded" is always a valid prompt.

Keep a notes file called `my-build-log.md` in your project folder from Module 3 onward. After each session, write three lines: what you built, what confused you, what you will try next.

## Module 1: What software is, and what Claude Code does

**Goal:** explain, in your own words, what you are asking Claude Code to build and how it works.

### Concepts

**Software is a set of text files.** A website, a phone app and a spreadsheet macro are all folders of text files that a computer follows like a recipe. "Code" is just the recipe's language. You will never need to write it, but you will learn to recognise the parts.

**A project is a folder.** Everything for one app lives in one folder on your computer. Claude Code works inside the folder you start it in, and only there unless you say otherwise.

**Claude Code is an agent, not a chat window.** An ordinary chatbot answers questions. Claude Code reads your files, creates and edits them, runs commands, looks at what happened, and tries again. It works in a loop:

1. **Look:** read the files and your request.
2. **Act:** create or change files, run programs.
3. **Check:** read the output or errors.
4. **Repeat** until the task is done or it needs your decision.

This is why you can say "build a to-do list web page" and receive a working page instead of instructions.

**Where you can run it.** Claude Code is available in a terminal, in the Claude desktop app (the Code tab), in VS Code and JetBrains editors, and on the web at claude.ai/code. They share the same engine. This course uses the **desktop app** as the main path and shows the terminal as an alternative, because the terminal is the most common place you will see Claude Code described.

### Vocabulary you will meet

| Word | Plain meaning |
| --- | --- |
| Prompt | What you type to Claude |
| Session | One conversation with Claude Code in one folder |
| File | A single document of text, such as `index.html` |
| Folder (directory) | A container of files |
| Terminal | A text window where you type commands |
| Command | One instruction typed in the terminal |
| Browser | Where you view what you built, such as Chrome or Safari |
| Bug | Something that does not behave as intended |

A fuller glossary is in the appendix.

### Do it

1. Write down one small tool you wish existed. Examples: a tip splitter, a packing checklist, a page listing your recipes, a tracker for your plants' watering.
2. Write it as one sentence: "I want a \_\_\_ that lets me \_\_\_."
3. Underline the nouns (things the app stores) and verbs (things a person does). These become the app's data and features.

Keep this idea. It is your **practice project** for Modules 3 to 8.

You are about to repeat a loop that professionals call the software development life cycle: requirements, design, build, test, release, maintain. You will practise each stage in small form, and Module 10 names them properly.

### Checkpoint

- I can say what a project folder is.
- I can describe the look, act, check loop.
- I have one sentence describing my practice project.

### If it goes wrong

- *"My idea feels too big."* Cut it down until a single person could use it in one sitting with no accounts, no payments and no data from other websites. Large ideas are built later, in slices.

## Module 2: Set up Claude Code

**Goal:** Claude Code is installed, you are signed in, and it replies to a first message in a new project folder.

### Choose your path

|  | Desktop app (recommended) | Terminal |
| --- | --- | --- |
| Best for | Beginners; you click instead of type commands | People who want the full-featured command line |
| Works on | macOS, Windows, Linux (apt, beta) | macOS 13+, Windows 10 1809+, Linux |
| Account | Paid Claude plan to use the Code tab | Claude plan, Console account, or a supported cloud provider |

Both run the same Claude Code engine, so everything you learn transfers.

### Path A: desktop app

1. Download the Claude desktop app for your system from the Desktop app tab of the Claude Code overview page (code.claude.com/docs/en/overview) and install it. On Ubuntu or Debian, the Linux instructions on that page use apt.
2. Open it and sign in with your Claude account.
3. Click the **Code** tab.
4. Create a new empty folder on your computer, for example `Documents/my-first-app`.
5. In the Code tab, choose that folder as the project.
6. Type `hello, what can you do in this folder?` and press Enter.

### Path B: terminal

**Open a terminal.** On a Mac press Cmd + Space, type `Terminal`, press Enter. On Windows press Win + X and choose Windows PowerShell (or Terminal). You will see a window with a blinking cursor. That is where you type.

**Install.** Copy the line for your system, paste it, press Enter, and wait. It shows no progress while it downloads.

- macOS, Linux, WSL: `curl -fsSL https://claude.ai/install.sh | bash`
- Windows PowerShell (prompt starts with `PS`): `irm https://claude.ai/install.ps1 | iex`
- Windows CMD (prompt has no `PS`): `curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd`
- Homebrew on a Mac: `brew install --cask claude-code`

Open a **new** terminal window and check:

```bash
claude --version
```

A version number followed by `(Claude Code)` means it worked.

**Make a project folder and start.**

```bash
mkdir my-first-app
cd my-first-app
claude
```

The first run opens your browser so you can sign in. Afterwards you see a prompt where you type to Claude.

### Terminal survival kit

- You cannot click in the terminal; use the arrow keys.
- `Esc` interrupts Claude while it is working.
- `/help` lists commands.
- `/exit`, or Ctrl + D twice, leaves Claude Code.
- `claude -c` resumes your most recent conversation in the current folder.

On Windows, installing Git for Windows is recommended so Claude Code can use its Bash tool. If you skip it, Claude Code uses PowerShell instead.

### Do it

Ask Claude three questions in your empty folder and notice how it answers:

```text
What can you do for me in this folder?
```

```text
I am not a programmer. Explain in plain language what you will do when I ask you to build something.
```

```text
What tools do I need to see a simple web page I build here?
```

### Checkpoint

- Claude Code opens and answers me.
- I know which folder it is working in.
- I can stop it (Esc) and leave it (`/exit`).

### If it goes wrong

- *`claude` is not found or not recognized.* The install folder is not on your PATH yet. Close the terminal, open a new one. If it persists, ask the official installation troubleshooting page for your exact error message, or paste the message into another Claude chat and ask what it means.
- *`irm` is not recognized.* You are in CMD, not PowerShell. Open PowerShell, or use the CMD command.
- *`&&` is not a valid statement separator.* You are in PowerShell, not CMD. Use the PowerShell command.
- *Sign-in loops.* Make sure the account you sign in with has an eligible plan, then run `/login` inside Claude Code.

## Module 3: Your first project

**Goal:** build a small web page with Claude Code, open it in your browser, change it twice, and understand each step of the loop.

### Concepts

**A web page is the easiest first project.** It needs no installation beyond a browser. A single file called `index.html` can hold the content, the styling and the behaviour.

**Permission prompts.** Before Claude creates or edits a file or runs a command, it may ask you to approve. Read the request. For this module, approving file creation inside your project folder is fine. You can press `Shift+Tab` in a terminal session to change how often Claude asks. Start cautious and loosen only when you understand what is being approved.

**The build loop for you:** ask, run, look, react.

### Do it: build a page

In your empty project folder, send this prompt:

```text
Make me a single-page website called "My Plant Tracker". Create one file, index.html. For now, show a title, a short welcome sentence, and a list of three example plants with the days since each was watered. Keep the code simple. When you are done, tell me how to open it in my browser.
```

Then:

1. Approve the file creation when asked.
2. Find `index.html` in the folder and double-click it. It opens in your browser.
3. Look at it. What is right? What is wrong?

### Do it: change it twice

Respond like a product owner, with one concrete change at a time:

```text
Make the page background a soft green and the text easier to read. Use a larger font for the title.
```

Refresh the browser tab (F5 or Cmd + R) and look.

```text
Add a button next to each plant that says "Watered today" and resets its day count to zero when I click it.
```

Refresh and click the buttons.

### Do it: ask for an explanation

```text
Walk me through index.html in plain language. Which part is the content, which part is the look, and which part makes the buttons work? Do not change anything.
```

This single habit, asking for an explanation without changes, is how non-programmers become competent. Do it after every new feature.

### Do it: start your build log

Create `my-build-log.md` and write three lines: what you asked for, what you got, what surprised you.

### Checkpoint

- I opened my page in a browser and used it.
- I made two separate changes and saw each one take effect.
- I know which parts of the file are content, look and behaviour.

### If it goes wrong

- *Browser shows an old version.* Hard refresh with Cmd + Shift + R or Ctrl + F5.
- *Buttons do nothing.* Describe exactly what you did and saw: "I clicked Watered today for the first plant and the number stayed 3." That is a good bug report, and Module 8 covers it in depth.
- *Claude changed something you did not ask for.* Say so: "Undo that last change and only do what I asked." Module 6 shows stronger undo tools.

## Module 4: Say what you want

**Goal:** turn a vague idea into a prompt that gets you close to what you pictured on the first try.

### Concepts

**Claude cannot see your head.** It can read your files, but not what you imagine. A specific prompt hands over the information it lacks: which thing, what is wrong, what "done" looks like. Vague: "make it better." Specific: "the plant list is hard to read on a phone; use bigger text and put each plant on its own card."

**The five-part request.** When you start a feature, cover these:

| Part | Question it answers | Example |
| --- | --- | --- |
| Who | Who uses this? | "Me, on my phone, in the kitchen" |
| What | What should it do? | "Let me add a plant with a name and a watering interval" |
| Where | Which file or screen? | "On the main page, above the list" |
| Done | How will I know it works? | "After I add Fern, it appears in the list and stays after I refresh" |
| Not | What must not change? | "Do not change how the existing buttons look" |

**Give Claude things instead of describing them.** If you have a screenshot of a design you like, a list of data in a spreadsheet, or an error message, give it to Claude rather than describing it. In Claude Code you can reference files in your folder by name, and the desktop app lets you attach images.

**One feature per prompt.** Large bundles hide which part broke. Compare:

- Too big: "Add accounts, saving, sharing, notifications and a dark mode."
- Right size: "Make the plants persist after I close the browser tab."

**Let Claude ask you.** For anything with real choices, start with:

```text
I want to add [feature]. Before building anything, ask me the questions you need answered to get this right. Ask them one at a time, and propose a default for each.
```

This flips the interview: Claude surfaces decisions you did not know existed, and you answer in plain language.

### Do it

1. Take your practice project from Module 1 and write the five-part request for its first feature.
2. Send it. Compare the result with what you pictured.
3. Send the same request again with the "Not" and "Done" lines removed, in a new session (`/clear` in the terminal, or a new session in the desktop app). Note what changed.
4. Use the interview prompt above to add a second feature. Count how many questions Claude asks that you had not considered.

### Prompt patterns to copy

```text
I am not a programmer. When you finish, tell me in three bullet points what you changed and how I can see it working.
```

```text
There are two reasonable ways to do this. Describe each in two sentences, say which you recommend and why, and wait for me to choose.
```

```text
I don't like how this looks. Show me three different directions as separate pages I can open side by side, before changing the real one.
```

### Checkpoint

- I can write a request with a clear who, what, where, done and not.
- I have asked Claude to interview me about a feature.
- I asked for options at least once instead of accepting the first idea.

### If it goes wrong

- *Results keep missing the mark.* After two corrections that did not work, start a fresh session and write one better prompt that folds in everything you learned. A conversation full of failed attempts steers Claude worse than a clean start.
- *Claude builds far more than you wanted.* Add "Do only this, nothing else" and name the single file or screen.

## Module 5: Plan first, then build, then verify

**Goal:** use a three-step rhythm (plan, build, verify) so you catch problems before they pile up.

### Concepts

**Plan before building.** For anything bigger than a tweak, ask for a plan and read it before any file changes. A plan is cheap to correct; a half-built wrong app is not.

```text
I want to add [feature]. Do not change any files yet. Read what is here, then give me a short plan: what you will change, in what order, and what could go wrong. Wait for my approval.
```

Claude Code also has a **plan mode** in which it explores and proposes without editing. In the terminal, `Shift+Tab` cycles through modes; the footer shows which is active. If you cannot find it, the written prompt above does the same job in any interface.

**Verification is the most valuable thing you can give Claude.** Claude does much better when it can check its own work. If you tell it how success looks, it can test itself and fix its own mistakes before you ever see them. Examples:

- "After you change it, check your own work: add a plant named Fern and confirm it shows in the list. Run the check and fix any failure."
- "When you finish, list five things I should click to confirm this works."
- "Write automated tests for the watering reset, run them, and show me the result."

**What is an automated test?** A small program that does your checking for you. You say "clicking Watered today sets days to zero," Claude writes a test that does exactly that, and running it prints pass or fail. You do not need to read the test; you need to see it pass.

**You still verify, too.** Tests only check what someone thought to test. Always do a quick human pass: click through the new feature, try something silly (an empty name, a very long name), and refresh the page.

### The rhythm

| Step | You say | You check |
| --- | --- | --- |
| Plan | "Propose a plan, change nothing" | The plan matches what you meant |
| Build | "Go ahead with step 1 only" | The result of just that step |
| Verify | "Test it and show me the evidence" | Passing tests plus your own click-through |

### Do it

1. Choose the next feature for your practice project (for example, adding a new plant through a form).
2. Send the plan prompt. Read the plan. Change one thing in it: "Do not add accounts or a database; keep it in the browser."
3. Approve one step at a time.
4. Ask Claude to write and run tests for the feature. Ask it to explain in two sentences what each test checks.
5. Do your own click-through, including one silly input. Record in your build log what you found.

### Review prompt to copy

```text
Review the code you just wrote the way a careful reviewer would. List anything that could break, anything confusing, and anything I did not ask for. Do not fix anything yet.
```

### Checkpoint

- I asked for a plan and edited it before approving.
- I asked Claude to write and run a check.
- I tried at least one bad input myself.

### If it goes wrong

- *Claude says it works but it does not.* Say what you saw: "You said the reset works, but after clicking, the number is still 3." Then ask it to reproduce the problem with a test before fixing it.
- *The plan is too long to follow.* Ask for "the plan in five bullets, then the biggest risk."

## Module 6: The safety net

**Goal:** you can stop Claude mid-task, undo a change, restore an earlier version of your project, and judge what is safe to approve.

### Concepts

You will make mistakes and Claude will make mistakes. Confident builders are not people who avoid errors; they are people who can undo them in seconds. You have four layers of protection, from quickest to strongest.

| Layer | What it does | How |
| --- | --- | --- |
| 1. Stop | Interrupts Claude, keeping what it has done so far | Press `Esc` |
| 2. Rewind | Rolls code, conversation, or both back to an earlier prompt | `/rewind`, or press `Esc` twice on an empty prompt |
| 3. Save points (git) | Permanent named snapshots of the whole project | Ask Claude to commit |
| 4. Copy | A plain copy of the folder somewhere else | Copy and paste in your file manager |

**Git in one paragraph.** Git is a tool that records the history of a folder. A **commit** is a save point with a message, like "plant list works." You can return to any commit. You do not need to learn git commands; Claude Code runs them for you. The only habit to build is: **commit whenever something works.**

**Permissions.** Claude Code asks before actions with side effects, depending on the permission mode. Learn to read the request:

- *Create or edit a file in your project:* usually fine; you can see the result.
- *Run a command:* read the command. If you do not understand it, ask "What does this command do and why do you need it?" before approving.
- *Delete files, install software, or reach the internet:* slow down. Ask for the reason.
- *Anything touching folders outside your project, passwords, or payment:* say no and ask Claude for an alternative.

In a terminal session, `Shift+Tab` cycles the permission modes, including one that asks about each edit or command. If you are new, pick the one that asks more. You can relax it later.

**Secrets.** Passwords, API keys and card numbers never go into prompts or into project files. If an app you build needs a key, ask Claude to "keep secrets in a separate file that is never saved to git or shared" and to explain how.

### Do it

1. **Set up save points.** In your project, say:

```text
Set up git for this project if it is not already set up, and make a first commit with the message "working plant tracker". Explain in two sentences what you did.
```

If git is not installed, Claude will tell you; ask it to walk you through installing it.

2. **Practice a bad change.** Ask: "Redesign the whole page in an ugly neon style." Look at the result.
3. **Go back, version A:** press `Esc` twice, or type `/rewind`, and choose to restore the code to before that prompt.
4. **Go back, version B:** make another bad change, commit nothing, then say: "Throw away every change since the last commit and tell me what you removed." Read the answer before approving.
5. **Commit a good change:** after any feature that works, ask: "Commit my changes with a clear message."
6. **Look at your history:** ask "Show me my last five commits in plain language."

### Habits that save you

- Commit before starting anything big.
- Work on one feature at a time so each commit means one thing.
- Before approving a command you do not understand, ask what it does.
- Keep your project folder in a normal location, not on the Desktop mixed with other files.
- Copy the folder to a backup location occasionally. Layers 3 and 4 protect against different failures.

### Checkpoint

- I can interrupt Claude with Esc.
- I have rewound a change at least once.
- My project has at least two commits, and I can ask to see them.
- I know three kinds of requests I should question before approving.

### If it goes wrong

- *I approved something and regret it.* Stop Claude (Esc), then ask: "Tell me exactly what you changed or ran in the last few minutes." Rewind or restore from your last commit.
- *`/rewind` does not do what I expected.* It restores files and conversation that Claude Code tracked. It cannot undo things outside your project, such as software installed on your computer. This is why committing and avoiding outside-folder changes both matter.

## Module 7: Teach Claude your project

**Goal:** write a short `CLAUDE.md` so every new session starts with the right background, and manage long sessions so quality stays high.

### Concepts

**Claude forgets between sessions.** Each new session starts blank, apart from files it reads. A file called `CLAUDE.md` in your project folder is read at the start of every session. It is your standing briefing.

**What goes in it.** Only things Claude cannot see from the files themselves:

- What the project is and who it is for, in two sentences.
- Rules about how you want it built: "Keep everything in one HTML file," "No accounts or online services," "Explain changes in plain language."
- How to check the work: "Open index.html in a browser; run the tests with the command below."
- Things never to do: "Never delete files without asking," "Never put passwords in files."

Short wins. A long file buries the important rules, so keep it to one screen. The `/init` command can draft a first version by reading your project; then delete whatever is not essential.

**Example `CLAUDE.md` for the plant tracker:**

```markdown
# My Plant Tracker
A personal web page for tracking when I last watered each plant. Used by me alone, on my phone.

## Rules
- Keep it a single index.html file. No frameworks, no accounts, no online services.
- Data is stored in the browser only.
- I am not a programmer. After each change, explain in plain language what changed and how I can see it.
- Ask before deleting anything or installing anything.

## How to check
- Open index.html in a browser.
- Run the tests with the command listed in README.md.
```

**Context fills up.** A session holds everything said so far. A focused session gives better answers, so manage it:

| Situation | Do this |
| --- | --- |
| Starting a different, unrelated task | `/clear` to start fresh (the old conversation can be resumed with `/resume`) |
| A long session is getting vague or repetitive | `/compact` to summarize the conversation, optionally with focus: `/compact keep the decisions about the plant list` |
| You corrected Claude twice and it is still wrong | `/clear`, then write one better prompt that includes what you learned |
| Coming back tomorrow | `claude -c` to continue the latest conversation in the folder, or `claude -r` to pick one |

Claude Code can also save notes of its own across sessions (auto memory). You can read and edit what it keeps by asking, or with `/memory`.

### Do it

1. Ask Claude: "Create a CLAUDE.md for this project. Keep it under 25 lines. Include the rules I have given you in this conversation. Show it to me before saving."
2. Read it. Delete anything you do not want enforced. Commit it.
3. Start a brand-new session and ask: "What do you know about this project and my preferences?" It should answer from `CLAUDE.md`.
4. Add one rule you wish Claude had followed earlier, such as "Always commit after a working feature, and tell me the commit message."
5. Test the rule with a small change in a fresh session.

### Checkpoint

- My project has a short `CLAUDE.md` that a new session understands.
- I know when to use `/clear`, `/compact` and `claude -c`.
- I added at least one rule and saw Claude follow it.

### If it goes wrong

- *Claude ignores a rule.* Make it shorter and more specific ("Never delete files without asking" beats "be careful"). Remove contradictory lines. If a rule is a hard requirement, say it again in the prompt.
- *The file keeps growing.* Every few weeks, delete anything Claude would do correctly without being told.

## Module 8: Fixing what breaks

**Goal:** report a problem so Claude can fix it, read an error message without panic, and know when to stop and start over.

### Concepts

**Bugs are normal.** Professional developers spend much of their time on them. Your job is not to understand why; it is to describe what you saw so precisely that Claude can reproduce it.

**A good bug report has four parts:**

| Part | Example |
| --- | --- |
| What I did | "I typed Fern in the name box and clicked Add." |
| What I expected | "Fern appears in the list." |
| What happened | "Nothing appeared and the box stayed full." |
| Evidence | The exact error text, or a screenshot, or what the browser console shows |

**Error messages are information, not insults.** An error such as `Uncaught TypeError: Cannot read properties of null` looks alarming but is just a clue. You do not have to understand it. Copy it exactly and give it to Claude. Copying is better than retyping: one character changes the meaning.

**Finding the browser's error log.** In Chrome, press F12 (or Cmd + Option + I on a Mac), click **Console**, and reload the page. Red lines are errors. Copy them or take a screenshot.

**Reproduce first, then fix.** The most reliable pattern is to ask Claude to make the problem fail on demand (often with a test) before changing anything. Then the fix is provably a fix.

```text
Here is a bug. What I did: [steps]. What I expected: [x]. What happened: [y]. Error text, if any: [paste]. First, find the cause without changing any files and explain it in plain language. Then write a test that fails because of this bug. Then fix it and show me the test passing.
```

**Know when to stop digging.** If the third attempt at a fix has not worked:

1. Rewind or restore to your last good commit (Module 6).
2. Run `/clear` for a fresh conversation.
3. Write a single new prompt that includes what you learned: what you tried, what did not work, the exact symptom.

This restart works better than correction number four because the conversation is no longer full of wrong turns.

### Do it

1. **Cause a bug on purpose.** Ask Claude: "Introduce a subtle bug in the Watered today button so it adds one day instead of resetting. Do not tell me where." Commit nothing.
2. Notice the bug by using the page. Write a four-part bug report in your build log.
3. Send it using the prompt above. See whether Claude finds the cause.
4. Open the browser console and find where errors would appear. Ask Claude to deliberately cause an error and show you how it appears.
5. Practice the restart: pretend three fixes failed, restore your last commit, clear, and write a one-paragraph prompt.

### Questions to ask when you are stuck

```text
What are three possible causes, from most to least likely? How would we check each one?
```

```text
Explain this error message in plain language and tell me whether it is something I did or something in the code.
```

```text
Is there anything about this approach that makes it fragile? Suggest a simpler way.
```

### Checkpoint

- I can write a four-part bug report.
- I can open the browser console and copy an error.
- I know when to stop correcting and restart from a save point.

### If it goes wrong

- *Claude says it is fixed but the bug remains.* Respond with evidence, not frustration: "I refreshed and clicked again. The number is still wrong. Here is the console output."
- *Each fix breaks something else.* The project may have grown tangled. Ask: "Do you recommend simplifying this part of the code? Show me the plan before changing anything."

## Module 9: Capstone: build and share a real app

**Goal:** design, build, test and publish a small app of your own, using every habit from Modules 3 to 8.

### Choose your project

Pick something you will actually use. It should run entirely in a browser, store data only on your device, need no accounts or payments, and be describable in one sentence.

- A household tool: chore rotation, meal planner, packing list generator.
- A calculator: tip splitter, recipe scaler, loan comparison.
- A tracker: habits, reading list, plant watering, workout log.
- A page for others: a one-page site for a club, event or small business, with a contact link.
- A quiz or flashcard app for a subject you teach or study.

If you want something bigger (accounts, payments, a database, a phone app), build the browser version first. Ask Claude afterwards how it could grow, and treat each addition as a new project.

### Build plan

| Stage | What you do | Output |
| --- | --- | --- |
| 1. Define | Write the one-sentence goal, the five-part request for the first feature, and three things the app will not do | A short `README.md` |
| 2. Interview | Use the interview prompt (Module 4) until Claude has asked everything it needs | Decisions list |
| 3. Plan | Ask for a plan in five bullets; edit it; approve | An approved plan |
| 4. Build in slices | One feature per prompt: build, check it yourself, ask for a test, commit | At least five commits |
| 5. Brief Claude | Write `CLAUDE.md` with your rules | A one-screen file |
| 6. Break and fix | Try bad inputs, small screens, a refresh in the middle of use; fix what breaks | A bug list, all closed |
| 7. Review | Ask for a careful review, then a plain-language walkthrough of the whole app | Review notes |
| 8. Share | Publish, or hand someone the file | A link or a working copy |

A sensible pace is one stage per session.

### Review prompts for stage 7

```text
Review the whole project like a careful reviewer. List the three riskiest things, anything I would be embarrassed by if a stranger used this, and anything missing that a normal user would expect. Do not change anything yet.
```

```text
Check the project for anything private: passwords, keys, my name, my address, my email. Tell me what you find and where.
```

### Share it

Three levels, from easiest to most public:

1. **Hand over the file.** A single `index.html` works when opened in any browser. Send it, or put it in a shared folder.
2. **Publish it privately first.** Ask Claude: "What are the simplest free ways to put a single static web page online? Compare two options for a beginner, recommend one, and walk me through it step by step, asking me before each step." Services that host simple static pages exist, and Claude can walk you through whichever one you choose.
3. **Publish it openly.** Before you do, run the privacy check above. Anything online can be read by anyone.

Only publish things you are comfortable with strangers seeing, and never publish a page that pretends to be another person or organization.

### Capstone rubric

| Question | Yes means |
| --- | --- |
| Does it do the one thing I said it would? | The goal in the README is met |
| Did I use it myself for a week? | You found real problems |
| Can I explain how it works in plain language? | You asked for walkthroughs |
| Are there commits I can return to? | Safety net is working |
| Would a new session understand the project? | `CLAUDE.md` is clear |
| Is anything private in it? | Checked and clean |

### Checkpoint

- My app works and I use it.
- It has at least five commits and a `CLAUDE.md`.
- I have shared it with at least one person and watched them use it.
- I wrote down what I would do differently next time.

### What comes next

- Build a second, different project without looking at this course, then compare.
- Learn to read code a little: ask Claude to "annotate this file with a comment above each section."
- Ask Claude about next steps for your own idea: saving data online, adding logins, making a phone version. Each is learnable as its own small project, one slice at a time.
- Take the free Claude Code courses at Claude Academy for a second teacher's view.

## Module 10: How real software gets made (the lifecycle)

**Goal:** name the stages every software project goes through, recognise which ones you already practised, and use them to run your next project like a professional team.

### Concepts

The **software development life cycle (SDLC)** is the sequence of stages a project moves through, from idea to retirement. Teams use it so that nothing important is skipped: building the wrong thing, shipping untested work, or abandoning an app nobody maintains. You have already done every stage in miniature. This module gives them names.

| Stage | The question it answers | What professionals produce | What you did with Claude Code |
| --- | --- | --- | --- |
| 1. Requirements | What problem are we solving, for whom? | User stories, acceptance criteria | The one-sentence goal and five-part request (Modules 1, 4) |
| 2. Design | How will it work, at a high level? | A short design note, sketches, a list of what is out of scope | The plan you edited before approving (Module 5) |
| 3. Build | Make it | Code, in small reviewed changes | One feature per prompt, committed (Modules 3, 6) |
| 4. Test | Does it do what we said? | Automated tests, a manual test pass | Tests plus your own click-through (Module 5) |
| 5. Release | Put it in front of users | A versioned release, a checklist | Sharing your app (Module 9) |
| 6. Maintain | Keep it working and improve it | Bug fixes, updates, a changelog | Fixing what breaks (Module 8) |

The stages form a **loop**, not a line. What users tell you after release becomes the requirements for the next round.

**Two ways to run the loop.**

- **Waterfall:** finish each stage completely before starting the next. It suits projects where the requirements are fixed and mistakes are very costly, such as medical devices.
- **Agile (iterative):** repeat the whole loop in small slices, often every week or two, learning as you go. Most teams building apps work this way, and so have you: one small feature, checked and saved, then the next.

**Roles on a team.** A professional team splits the work among people: a product owner decides what to build, designers shape how it looks, developers build it, testers or QA hunt for problems, and operations keep it running. With Claude Code you play product owner, tester and decision-maker, while Claude plays developer and sometimes reviewer. Knowing the roles helps you ask for the right thing: "Act as a tester and try to break this" gets different results than "build this."

**Practices that make the loop safe.** You have met most of these already:

| Practice | Plain meaning | Where you met it |
| --- | --- | --- |
| Version control | Every change is saved and reversible | Git commits, Module 6 |
| Code review | A second pair of eyes checks each change before it counts | The review prompt, Modules 5 and 9 |
| Automated tests | Checks that run the same way every time | Module 5 |
| Continuous integration (CI) | Tests run automatically whenever code changes | New in this module; Claude Code can set up automation such as GitHub Actions if you host code on GitHub |
| Environments | A private place to try things, separate from the live version | New: ask Claude how to keep a draft copy apart from what users see |
| Issue tracking | A written list of bugs and wishes | Your build log, Module 3 |
| Documentation | Notes so the next person (or you in six months) can follow what exists | `README.md` and `CLAUDE.md` |
| Security basics | Keep secrets out of files; collect only the data you need | Modules 6 and 9 |

### Do it: run your capstone through the lifecycle

Produce one short **project record** for your capstone app, with Claude's help, saved as `PROJECT-RECORD.md` and committed.

1. **Requirements.** Ask: "Write three user stories for this app in the form 'As a \[person\], I want \[action\] so that \[benefit\].' For each, write two acceptance criteria I can check by clicking."
2. **Design.** Ask: "Write a half-page design note: the main parts of the app, where data is stored, and three things we decided not to build."
3. **Test.** Ask: "Turn the acceptance criteria into a manual test checklist I can tick through, and add automated tests for any that can be automated."
4. **Release.** Ask: "Write a release checklist: tests pass, privacy check done, version number set, a copy of the previous version kept, a note on what changed."
5. **Maintain.** Ask: "Create a CHANGELOG.md starting with version 1.0, and a short list of known issues and future ideas."
6. **Close the loop.** Ask one real user for feedback, write their comments as new user stories, and plan version 1.1.

### Prompts that borrow a role

```text
Act as a tester who has never seen this app. Write ten things you would try to break it, including silly inputs, then run the ones that can be run and report what failed.
```

```text
Act as a product owner reviewing this release. Which of the acceptance criteria are not met? What would you cut to ship sooner?
```

```text
I am about to release version 1.1. Walk me through the release checklist, one item at a time, and ask me to confirm each before moving on.
```

### Checkpoint

- I can name the six stages and say where I did each in my capstone.
- I can explain the difference between waterfall and agile in two sentences.
- My project has a `PROJECT-RECORD.md` and a `CHANGELOG.md`.
- I have turned at least one piece of real feedback into a user story.

### If it goes wrong

- *The documents feel like busywork.* Keep each to one screen. The value is in the acceptance criteria and the release checklist; the rest can stay short.
- *Feedback is vague.* Ask the person to show you what they tried, then write a four-part bug report (Module 8).
- *You keep adding features and never release.* Set a release date and cut anything not finished by then; unfinished work moves to the next version.

## Appendix: cheat sheet, glossary and sources

### Cheat sheet

| You want to | Do this |
| --- | --- |
| Start Claude Code in a project (terminal) | `cd your-folder`, then `claude` |
| Check the install | `claude --version` |
| Stop Claude mid-task | `Esc` |
| Undo to an earlier prompt | `/rewind`, or `Esc` twice on an empty prompt |
| See commands | `/help`, or type `/` |
| Start a fresh conversation | `/clear` |
| Shrink a long conversation | `/compact` |
| Continue the last conversation here | `claude -c` |
| Pick an old conversation | `claude -r`, or `/resume` inside a session |
| Cycle permission modes (terminal) | `Shift+Tab` |
| Draft a project briefing file | `/init` |
| Sign in again or switch account | `/login` |
| Leave Claude Code | `/exit`, or Ctrl + D twice |

Commands and shortcuts change as Claude Code updates. Type `/help` for your version's list.

### The ten prompts to keep

1. "What can you do in this folder?"
2. "Before building anything, ask me the questions you need answered, one at a time, with a suggested default."
3. "Do not change any files yet. Give me a short plan and wait for my approval."
4. "Do only this, nothing else: \[one change\]."
5. "Explain what you just did as if I have never coded."
6. "Write a test for this, run it, and show me the result."
7. "List five things I should click to confirm this works."
8. "Commit my changes with a clear message."
9. "Review this like a careful reviewer. Do not fix anything yet."
10. "Here is a bug: what I did, what I expected, what happened, and the error text. Find the cause first without changing files."

### Glossary

| Term | Meaning |
| --- | --- |
| Agent | Software that takes actions in a loop, not just answers |
| Branch | A parallel line of saved history, useful for trying ideas safely |
| Browser console | A panel in the browser that shows error messages from a page |
| Bug | Behaviour that differs from what was intended |
| Commit | A named save point in git |
| Context | Everything Claude can currently see in a session |
| `CLAUDE.md` | A file Claude reads at the start of every session |
| Deploy | Put an app somewhere others can use it |
| Git | A tool that records the history of a folder |
| HTML, CSS, JavaScript | Content, look and behaviour of a web page |
| Permission mode | A setting that controls how often Claude asks before acting |
| Prompt | A message you send to Claude |
| Refactor | Reorganize code without changing what it does |
| Repository (repo) | A project folder tracked by git |
| Terminal | A text window where commands are typed |
| Test | A small program that checks that something works |

### Troubleshooting

| Symptom | First thing to try |
| --- | --- |
| `claude` not found | Open a new terminal; if still failing, follow the official PATH fix on the installation troubleshooting page |
| Sign-in fails | Check your plan, then `/login` |
| Page does not update | Hard refresh (Cmd + Shift + R or Ctrl + F5) |
| Claude keeps getting it wrong | `/clear` and write one better prompt |
| Claude did something you did not want | `Esc`, then `/rewind` or restore your last commit |
| You do not understand an approval request | Say no and ask what it does and why |

### Instructor notes (if you teach this)

- Run it as four weekly sessions of 90 minutes: Week 1 Modules 1 to 3, Week 2 Modules 4 and 5, Week 3 Modules 6 to 8, Week 4 capstone demos.
- Have every learner bring a one-sentence project idea to session one, and keep the same project throughout.
- Pair learners for the bug-report exercise in Module 8: one causes a bug, the other reports it.
- Assess with the capstone rubric, not with quizzes. The skill is judging and directing, not recall.

### Sources

- [Claude Code overview](https://code.claude.com/docs/en/overview): surfaces, install commands and requirements (opened December 13, 2026).
- [Quickstart](https://code.claude.com/docs/en/quickstart.md): first-session steps and essential commands.
- [Terminal guide for new users](https://code.claude.com/docs/en/terminal-guide): opening a terminal, installing and starting on each system.
- [Best practices](https://code.claude.com/docs/en/best-practices.md): verification, context management, `Esc` and `/rewind`, `/clear`, `/compact`, `/init`.
- [Claude Academy](https://academy.claude.com/): free courses including Claude Code 101.
