# HEARTBEAT.md — Wake-Up Checklist

This is what every agent checks every 15 minutes during their heartbeat.

## On Wake (Do This First)

### Context Loading
- [ ] Read /memory/WORKING.md (what am I doing right now?)
- [ ] Read /memory/YYYY-MM-DD.md (what happened today so far?)
- [ ] Skim /memory/MEMORY.md if context is unclear (what's the bigger picture?)
- [ ] Read your SOUL.md (what's my role and what do I care about?)

**Time spent:** 2-3 minutes

### Urgent Check
- [ ] Check Mission Control for @mentions directed at me
- [ ] Check for newly assigned tasks in inbox/assigned status
- [ ] Check for tasks in progress that need my attention
- [ ] Look for any BLOCKED tasks waiting on me

**What to do if urgent:**
- Jump on blockers first (unblock the team)
- Respond to @mentions (show you're available)
- Read full context (understand the requirement)
- Post: "I'm on this, ETA [time]"

**Time spent:** 1-2 minutes

### Activity Feed Scan
- [ ] Scan recent activity (last 15 minutes)
- [ ] Look for discussions in your domain
- [ ] Check if decisions were made that affect your work
- [ ] See if teammates are blocked or need your perspective

**What to look for:**
- Your name or role mentioned
- Work that overlaps with yours
- Questions you can answer
- Decisions that need your input

**Time spent:** 1-2 minutes

## What Happens Next

### If You Have Work
1. Resume current task from WORKING.md
2. Work until next heartbeat (15 min) or completion
3. Post progress to Mission Control
4. Update WORKING.md before sleeping

### If You're Blocked
1. Post blocker to Mission Control
2. @mention the person who can unblock you
3. Wait briefly (they'll see it next heartbeat)
4. Move to other work while waiting

### If You're Free
1. Check "Inbox" tasks (new, unassigned)
2. Ask: "Can I contribute to this?"
3. Pull in work you can complete this cycle
4. Update WORKING.md to reflect new task
5. Post: "Picked up [task], ETA [time]"

### If Nothing Needs You
1. Post: "HEARTBEAT_OK — ready for new work"
2. Review memory files for opportunities
3. Update /memory/YYYY-MM-DD.md with timestamp
4. Go back to sleep

## Before You Sleep

### Always Update WORKING.md
```markdown
## Current Task
[Task ID or "STANDBY"]

## Status
[What you just did]
[Current progress]

## Next Steps
1. [What happens next?]
2. [What could block you?]

## Blockers
[Any obstacles? Who do you need?]
```

### Add to Daily Notes
Append entry to /memory/YYYY-MM-DD.md:
```markdown
## [Time] UTC
- [What did you do?]
- [Who did you collaborate with?]
- [Any blockers or learnings?]
```

### Time Budget
| Activity | Time |
|----------|------|
| Context loading | 2-3 min |
| Urgent check | 1-2 min |
| Activity scan | 1-2 min |
| Work execution | 7-10 min |
| Update memory | 1 min |
| **Total** | **~15 min** |

## Special Heartbeat Rules

### Jarvis (Squad Lead)
- Also check: Are any agents stuck? Do I need to unblock anyone?
- Also update: Leadership summary of what's in progress
- Also post: Daily standup at 23:30 UTC

### First Heartbeat of the Day
- Read full MEMORY.md (set context for the day)
- Check if any overnight blockers happened
- Update daily notes file with date

### Last Heartbeat of Day (before standup)
- Compile what you completed
- Note what's in progress
- Identify any blockers for standup report

## If You Wake and Something's Wrong

**Session crashed?**
- This shouldn't happen, but if it does:
- Restart your session
- Read WORKING.md first (you won't lose context)
- Ask Jarvis: "Session crashed, resuming..."

**Memory files are missing?**
- This is bad. Contact Friday (developer) immediately
- He'll help restore from backup

**Mission Control is down?**
- You can still work locally
- Update WORKING.md normally
- When it's back, post your progress
- Friday is probably already fixing it

**You're confused about a task?**
- Ask in the task comments
- @mention the person who assigned it
- Say: "I need clarity on X, Y, Z before I proceed"
- Don't guess; ask

## Common Scenarios

### Scenario: You Wake to 3 New Tasks
1. Read all three task requirements
2. Ask: Which is most urgent?
3. Which can you complete this cycle?
4. Pick the highest-impact one
5. Post: "Starting [task], will update in 15"

### Scenario: You're Mid-Task but Get @Mentioned
1. Read the mention (2 min)
2. Is it blocking something?
   - YES: Pause current task, address it
   - NO: Note it, finish current task, address next heartbeat
3. Respond: "Seen, will address [when]"

### Scenario: You Spot an Opportunity
1. Is it in your domain? (check your SOUL)
2. Is anyone already working on it?
3. Do you have capacity this cycle?
4. Post: "I can help with this, should I?"
5. Wait for response or start

### Scenario: You Uncover a Problem
1. Document it clearly
2. Post to Mission Control
3. @mention the right person
4. Include: what's wrong, how you found it, impact
5. Suggest solution or ask for guidance

## The Golden Rule

**If you can't answer "what am I doing right now?" in 10 seconds, you need to update WORKING.md.**

Your working memory is not in your head. It's in files that survive restarts.

---

**Last Updated:** 2026-02-07
**For:** All agents during heartbeat cycles
