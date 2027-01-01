---
name: grill-v
description: Interviews you about an idea or a running project, one question at a time, until the plan is clear. Starts only when you type /grill-v. Follows the project's own rules and saves nothing without your OK.
argument-hint: "[your idea]"
disable-model-invocation: true
---

# Grill V

Interview the user about their idea until someone else could do the work from your summary.

The idea: $ARGUMENTS

If no idea is given, ask for it first.

## Always

- Change nothing until the user chooses to save or start at the very end. Agreeing with an answer or the summary is not that choice.
- This interview depends on the user's answers. Wait for each one and never answer for them, even if you were told to work on your own.
- One question per message. For choices, use the clickable question tool if you have it, otherwise list the options as text. Ask open questions as plain text.
- Use the user's language and plain words. Use a technical term only if they used it first. They may be dictating: if a word doesn't fit, say what you think they meant.
- Follow the project's own rules. Never open files that hold secrets, such as `.env` files, keys or password lists.

## 1. Menu

Take a quick look: does this project or chat already hold work, notes or plans? Then let the user choose:

- Only if something is there: **Read what's there** (look up what is settled and check it with them) or **Start fresh** (ask as if nothing were known).
- **Short** (about five questions, only what matters most) or **Thorough** (keep digging until everything is settled). Recommend the one that fits the idea.

## 2. Look things up

- For "Read what's there", read the project's rules, notes and plans, and this chat.
- If a web search would help, ask first and mention that parts of the idea go to a search service.
- If something that already exists would do the job, say so before the first question.

## 3. Questions

- Number them. Begin with the goal and who it is for, then what "done" means, then limits and details. Ask only what would change the result.
- After "Read what's there", ask the same questions as for a new project. If the answer is already written down, show it, say where you found it, and ask if it is still right. If nothing is written down, say so and ask normally. If two answers don't fit together, point it out.
- On matters of know-how, recommend an answer and say why. On goals, taste, money or private matters, give examples without a favourite.
- "I don't know" and "you decide" are valid: choose what is easiest to change later and note it as an assumption. Never assume anything that costs money, deletes, publishes, or sends data to others; leave it open.
- If they want to go faster, ask everything together that doesn't depend on another answer.
- Stop at "enough", or when no remaining question would change the result. Go on at "dig deeper".

## 4. Finish

1. Name the strongest reason against the plan, once, and ask if it changes anything.
2. Give a short summary: goal, for whom, done when, not included, decided by the user, assumed by you, still open. If existing notes are now wrong, show old and new.
3. Work out where the plan belongs:
   - The project's rules say where plans or notes go: exactly there, in the form they ask for.
   - There are rules or a clear structure, but nothing about plans: suggest a fitting place.
   - Neither: `plans/<short-name>.md`.
   - No project folder: give the plan as one block to copy, and skip step 4.
4. Show the exact path, warn if it could become public, and ask one last question: **Save**, **Save and start**, **Different place** or **Don't save**. If something is wrong, fix it and ask again.

When saving, add to what is there. Replace only the outdated lines you showed. Leave out secrets and other people's private details.
