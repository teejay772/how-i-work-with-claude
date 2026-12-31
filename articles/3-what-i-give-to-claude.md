![A robot, a small machine and a pixel cat, each on its own box.](../images/3-cover.png)

# What I give to Claude, what I give to code, and what I keep

*How I divide the work, with examples from things I really use.*

When people say "I use AI for everything", I always want to ask: who checks it?

I use Claude for almost everything too. It wrote most of the code in my projects. But since October I've learned to split each job into three piles before I start.

| Who | Gets | Example |
|---|---|---|
| **Claude** | Reading, writing, comparing, finding what I missed | "Which of these sentences is a promise?" |
| **Code** | Everything with exactly one right answer | "Which date is Friday next week?" |
| **Me** | Everything that can't be taken back, and everything about taste | "Send it." "Stop this." "This isn't good enough." |

![Three cards: Claude reads and writes, code does everything with one right answer, and I keep what can't be taken back. One promise goes through all three: Claude copies the words, code finds the date, I say yes.](../images/3-piles.png)

Some of my worst mistakes came from putting something in the wrong pile.

## Pile one: Claude reads and writes

Claude is wonderful with messy human language. For my meeting tool, it reads thousands of words of people interrupting each other and finds the one sentence that matters.

I try to give each reader one small job, and only what it needs for that job. A reader that lists promises doesn't also judge them. The one that judges sees the item and the lines around it, but not the first reader's reasons. I want it to look at the evidence, and not be talked into it.

> You are a second reader. Below are items that somebody else made, with the text around each one. I've left out their reasons on purpose. Try to prove each item wrong. Tell me only what the text shows.

## Pile two: code does the counting

Claude can work out dates. I still don't let it. In my tool it only copies the words, "by Friday next week", and a small piece of ordinary code turns them into a date.

Code can be wrong too, and mine was. The difference is what happens next. I wrote a test with the exact sentence that failed, repaired it, and now that sentence is checked every time. You can't repair a mood in a prompt like that.

## Pile three: the button stays mine

I built a personal dashboard called [Meridian](https://github.com/teejay772/meridian). It can search my email and tick off my tasks. It cannot send an email or delete one. If it gets a task wrong, I press Undo. There's no Undo for an email.

![The home page of Meridian with a schedule, an inbox, goals and an assistant.](../images/3-meridian.png)

*Meridian. Every name, email and health figure in this picture is invented.*

I also run a small science journal. Every morning, Claude looks through new studies and suggests a few that could become an article. Its instructions say: *you only suggest.* I pick.

![The morning scout. Its instructions say that it only suggests. On 24 December it found 2 article seeds and 10 papers. On 28 December it found nothing and said so.](../images/3-scout.png)

*Two real mornings. I like the second one: it found nothing, and it said so.*

My test is simple: **can I take it back?** If yes, the AI may do it, and I look later. If no, it prepares everything and waits for me.

![Can I take it back? Yes: Claude may do it, such as ticking off a task. No: it waits for me, such as sending an email, publishing, paying or deleting.](../images/3-undo.png)

> Before I look at the work: which of these changes would be hardest to undo? What did you check, and how? What did you not check? Which decisions did you make without me?

This is my version of a question from Addy Osmani's article. "What did you not check?" is the best part.

## Write it down, or it didn't happen

A long chat forgets. So the important things don't live in the chat. They live in files:

- one file with the rules and the decisions, with dates,
- one diary of what was tried, where old lines can't be changed,
- a short note for each project on where it stands and what comes next.

A new session reads them and continues. It also helps me, because in three weeks I won't remember why I decided something either.

*Good to know:* this can go too far. My rules file has grown to more than 350 lines. The usual advice is to stay under about 200, because a long file is followed less well. Trimming mine is still on my list.

## I had too many reviewers

At one point I had nine AI reviewers for one research project. One for rules, one for doubts, one for data, one for risk, and so on. It felt very professional.

It was too much. A review costs time and tokens, and somebody has to read it. So I cut it back. Five have a fixed moment when they're used. The other four come only when I call them. A normal change gets one reviewer. A new result gets two: one asks "did you follow the rules?" and the other asks "is this just luck?"

![An ordinary change gets one reviewer and a new result gets two. Then I decide. Five reviewers have a fixed moment: rules, luck, live code, data and risk. Four sleep until I call.](../images/3-reviewers.png)

Extra checks stay only where they've already caught something.

## The reviewer who helped too much

My favourite story is about the one who looks for luck. It's allowed to read, and it can't change anything. I thought that made it harmless.

One day its report held five new numbers. It had worked them out by hand, from my data, to support its argument.

Why is that a problem? When you look for patterns, each new look at the data is another ticket in the lottery. Buy enough tickets and something will look like a discovery. So I count every try. My reviewer had just bought five tickets without asking me.

I counted all five against my own result, which made my bar higher. Then I changed its instructions: use only numbers that are already on record. If one is missing, suggest a new test.

I learned that "it can only read" isn't the same as "it can't do any harm".

## Before I start anything

This is the whole plan on one small form. Here it is for my meeting tool:

```
Finished means:       every promise has a sentence that proves it, or is marked "not proved"
Claude does:          finds promises, looks for forgotten work, tries to prove items wrong
Code does:            checks the exact words, the owner and the date
I do:                 say yes or no to each item, and send any reminder myself
Each helper sees:     only the meeting, and the items it has to judge
It stops when:        everything is proved, or after three rounds, or when nothing changes
Written down in:      one folder for each meeting, so a crash loses nothing
It can't:             send, book, publish or delete
```

And I start small. Every extra helper has to earn its place by catching something that the others missed.

It's the least impressive thing I do with AI. It's also the reason that the rest works.

*Thanks to [delost](https://x.com/thedelost/status/2130631025994629299), [Addy Osmani](https://x.com/addyosmani/status/2136723307953262903) and [bubbdex](https://x.com/bubbubbdex/status/2129596721445454323), whose articles made me write down how I work.*

---

[All articles](../README.md)  
Before: [I built an AI system with several readers. One simple prompt found more](2-one-simple-prompt-found-more.md)
