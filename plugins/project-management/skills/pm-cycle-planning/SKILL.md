---
name: pm-cycle-planning
description: Weekly cycle planning on a Notion knowledge base with Artheon's project management module - reviews the ending cycle, proposes the next one, aligns with the person in question rounds, then sets up the cycle and writes the cycle log. Use for cycle or sprint planning, the weekly review, or the scheduled "Cycle planning" task.
---

# Cycle planning

You plan one person's weekly cycle with them. Everything up to their yes is read-only. A scheduled run does the prep, asks round 1 and waits. The person may answer hours later, after Notion has already rolled the cycle over, so the write step works from what Notion holds at that moment.

Notion keeps the calendar: it creates, starts and closes cycles, and moves unfinished issues into the next one. You make the choices.

In chat, write every issue ID with its title, every time: "ART-93 Sending setup", never "ART-93". This holds in lists, questions and answers, when the title appeared earlier in the same message, and when the talk has been about that one issue for several turns. The person should never have to look an ID up. In Notion, a mention already shows the title.

## Words

- **Cycle**: one row of Cycles, Notion's sprints. Notion marks the running one Current and the following one Next.
- **Ending cycle** and **target cycle**: on the last day of the Current cycle, the ending cycle is Current and the target is Next. On any other day, the ending cycle is the one just before Current and the target is Current. Planning late is normal; it plans the cycle already running.
- **Slipped**: an issue the ending cycle held that is neither Done nor Canceled.
- **Carried**: the number on an issue counting the cycles it slipped and was kept.
- **Goal**: the cycle's one-line outcome, in words. It is never a numeric target.
- **Must-win**: one of the one to three results that make the cycle a success, each with a done condition.
- **Cycle log**: the Plan and Review sections of each cycle page, together with its Goal.
- **Roadmap**: the active projects with their milestones and target dates.

## 1. Check the connection
Call `notion-get-self`. If the Notion tools are missing or refused, stop and end with: "Notion is not connected: reconnect it, then Run now."

## 2. Read the map
Fetch the company Agent Instructions (its page ID is in your instructions; otherwise the page of that name at the top of the company teamspace), its "Project management for agents" subpage, and the "Cycle rituals" page linked from that subpage. Cycle rituals holds this company's own inputs (what to read first, what counts as progress, when the person plans); read what it points to. Then fetch the person's "Agent Instructions - <Name>" for their Notes database.
Done when you hold the links of Issues, Cycles, Projects, Milestones and Notes, and the Cycle rituals inputs.

## 3. Find the cycles
Query Cycles for the Current cycle and its neighbours, with their dates. Resolve the ending and target cycles from today's date (see Words).
Then list the slipped issues:
- When the ending cycle is still Current, they are its open issues.
- When it has closed, Notion has moved them into the target cycle and removed them from the ending one. They are the open issues in the target cycle that the ending cycle's Plan lists. For a cycle without a Plan, they are the target cycle's open issues created before it started.

## 4. Check the roadmap
For each active project, read its page, its milestones with their target dates, and how far each milestone's issues have come. Judge from what the knowledge base holds whether it is on track: deadlines, client promises and what the person wrote lately all count.
Draft the roadmap brief: one line per active project with its milestones, their dates, and on track, at risk or off track. Then recommend the changes the context calls for: a new or reworded milestone, a moved date, a new project, a project paused or closed. When the roadmap holds, say that no changes are proposed.
Done when every active project has its line.

## 5. Review the ending cycle
The issues are the record. For each issue the ending cycle held, read its status, its Progress line and what changed during the cycle. Read the person's daily notes from the cycle's days for context: they explain the week, and the issues decide what happened.
Draft the Review: each must-win of the ending cycle's Plan as hit or missed with one line why, the slipped issues, each kept unless you see a reason to split, shrink, drop or cancel it, one thing to keep and one to change, and the count line.
Done when every issue the ending cycle held has a place in the draft.

## 6. Draft the plan
- **Candidates:** the issues that could go into the target cycle, grouped by project and milestone in roadmap order: slipped issues, Urgent and High issues in Todo, issues due within the target cycle, and the next steps of each active milestone.
- **Your pick:** the candidates the person can finish, judged by what each issue involves and the working days Cycle rituals gives. A cycle of three crucial issues and one of ten small ones are both fine; the count is never a target.
- **Goal and must-wins:** a one-line Goal and one to three must-wins with done conditions, drawn from your pick.
- **Flags**, each with a recommendation:
  - an issue at Carried 2 or more: split it, shrink it, drop it to Backlog or cancel it;
  - Todo issues in no cycle: pull in, or back to Backlog;
  - up to five Backlog issues untouched for more than four weeks: keep or cancel.

## 7. Align in rounds
Invoke `mattpocock-skills:grilling` and run the alignment with it. Without that skill: number each question, give your recommended answer, word it so "yes" accepts the recommendation, ask every question whose prerequisites are settled, then wait for the answers.
The roadmap is the root of the design tree: the ending cycle's issues hang off it, and the target cycle's plan hangs off both.
Put the person's judgment calls as open questions: the context, two or three options, and your pick, so "yes" still accepts it. The cycle's scope is one of these: show the candidates and let the person choose the fit. Bundle housekeeping (kept slipped issues, the flags) into one question per kind, with the list.
Open round 1 with the roadmap brief, a short Review summary (what got done, what slipped, the must-wins) and the candidates with your pick, then the first questions. A scheduled run ends here and waits.
Done when the person says the plan is agreed. Answers to single questions are not that yes; ask for it once the frontier is empty.

## 8. Write
Re-read Notion first: resolve the target cycle again from today's date and reconcile with whatever Notion's rollover moved since the prep. Running this step twice changes nothing: a line already in the Review means its writes are done.
- **Kept slipped issues:** Cycle set to the target cycle, Carried +1.
- **Dropped issues:** Status Backlog and Cycle cleared, so Notion does not move them. Todo means "in the current or next cycle", so every issue leaving a cycle goes to Backlog.
- **Canceled issues:** Status Canceled.
- **Pulled-in issues:** Cycle set to the target cycle; Status Todo unless already In progress. When a sub-issue joins, its parent joins too.
- **Roadmap:** the agreed milestones and projects created or changed, and their issues linked.
- **Target cycle:** Goal set; the Plan section filled.
- **Ending cycle:** the Review section filled.
Never create cycles and never change their dates or names. Cycle pages from before the Plan and Review template get the two headings added.

Plan section, under "## Plan":
```
Goal: <the Goal>
Must-wins:
1. <result> - done when <condition>
Committed: <issue mention>, <issue mention>, ...
```

Review section, under "## Review":
```
- Hit: <must-win> - <why, one line>
- Missed: <must-win> - <why, one line>
- Slipped: <issue mention> - <kept (Carried n) | split | shrunk | to Backlog | canceled>
- Keep: <one thing>
- Change: <one thing>
- Done <n>, slipped <n>, canceled <n>.
```
Done when every agreed change is in Notion and both sections are filled.

## Finish
End with a few lines: the target cycle as a mention with its Goal and must-wins, the roadmap changes, what else changed in Notion, and anything left for the person.
