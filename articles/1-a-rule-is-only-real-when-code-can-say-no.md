![A robot with a letter stands at a barrier. A pixel cat in a guard's cap says no.](../images/1-cover.png)

# A rule is only real when code can say no

*Five things that went wrong while I worked with Claude, and what I built after each one.*

I'm a computational chemist, not a software engineer. Since October I've been building a research project with Claude Code. It downloads prices, tests ideas on them, and for seven weeks it ran by itself every day, with simulated orders. No real money was involved.

Claude wrote most of the code. My job was to decide what it was allowed to do, and how I'd know when it was wrong.

At first I did what most people do and wrote rules in a text file. "Never send an order." "Never print a password." "Never change old results." Claude reads that file at the start of every session, and it follows it well.

But a text file is a request. I wanted something that still works on a bad day, so I started turning the important rules into code. These are the five moments that taught me how.

## 1. I locked the front door and left the back door open

My first safety block was a small script that reads every command before Claude runs it. If a command would send an order, the script refuses.

```bash
block() {
  echo "Blocked: $1" >&2
  exit 2
}
```

`exit 2` tells Claude Code: stop, and here is why. Claude reads the reason and chooses another way to do its work.

![Flowchart: Claude wants to run a command, a guard script reads it first, and the command either runs or is blocked with a reason. Four checks always run: order tools, commands, code changes and the diary.](../images/1-guard.png)

Ten days later I noticed something obvious. Claude also had a direct connection to the trading account, with its own buttons for placing and cancelling orders. Those buttons never passed through my script. I'd been guarding commands, and this wasn't a command.

I blocked those tools by name in the settings. Reading prices and positions still works.

**What I do now:** before I write a rule, I list every way the thing could happen. You can ask Claude for that list:

> I never want this to happen here: [sending an order]. Before we write any rule, list every way it could happen in this project: commands, connected tools, scripts, scheduled jobs. For each one, tell me what would stop it today.

*Good to know:* the answer "nothing would stop it" is the useful part.

## 2. The failure that left no trace

One morning in November, the program tried to sell everything it held. It asked for an amount in dollars. The broker turned that into about 2% more than we owned, and refused.

A refusal is fine. What wasn't fine is that the program wrote nothing down. My log showed no order and no error, just a missing line.

Now a failed order always gets its own line, with one of three labels:

- **NOT_SENT**: it stopped before anything left the computer.
- **REJECTED**: the broker said no.
- **UNKNOWN**: the connection broke, so the order may exist. Check before you try again.

The third label is my favourite. Most programs know only "worked" and "failed", and real life has a third answer.

![Three cards. NOT_SENT: it never left, no order exists. REJECTED: the broker said no, no order exists. UNKNOWN: the line went quiet, the order may exist, so check before you try again.](../images/1-three-answers.png)

**What I do now:** I ask for every automatic job, "If this fails at 4:30 in the morning, what will I see at breakfast?" If the answer is "nothing", it isn't finished.

> Go through this job step by step. For each step: if it fails here, what will I see tomorrow, and where? Show me every place where the answer is "nothing". Don't fix anything yet.

## 3. The helpful retry

The same code used a ready-made library to talk to the broker. When the server is too busy or answers too slowly, the library kindly sends the order again.

If the first order had already gone through, I would have bought twice.

My log shows no sign that it ever happened, but it could have. So for orders, and only for orders, I turned the automatic retry off. Each order also gets its own ID, which is written down *before* it's sent. After an unclear answer, the program doesn't send another one. On its next run it asks, "Do you have an order with this ID?"

![Two flows. Before: send the order, no answer, the library sends it again, maybe two orders. Now: write down the ID, send once, write UNKNOWN if there is no answer, ask for that ID on the next run.](../images/1-retry.png)

**What I do now:** reading something twice is harmless. Sending, paying or booking twice is not. I never let the two share the same retry.

> List every action in this project that changes something outside this computer. For each one: what happens if it runs twice? What happens if the answer never arrives?

## 4. My guard had a hole, and we found it before it mattered

The script ignores harmless commands, such as those that only show a file. In December we found out that this could be fooled. If a command had several lines, a later line could *look* harmless and still do something.

We wrote twelve commands that should be blocked and ran them against the old script. It stopped three. Nine got through.

After the repair, all twelve were blocked.

![Twelve test commands. The old guard stopped 3 and let 9 through. The repaired guard stopped all 12.](../images/1-twelve.png)

The new version is also a little too strict, and sometimes refuses something harmless. It even stopped Claude from drawing the pictures for this article:

![A Claude Code session. I ask for a nicer article with cute characters. The guard blocks the drawing command. Claude says it is a false alarm, leaves the check alone and saves the file with the normal editor.](../images/1-session.png)

*From a real session on 31 December 2026, shortened.*

I can live with that. A false "no" costs me a minute.

**What I do now:** I test the guard like any other code, with a list of things it must stop *and* a list of things it must let through.

> Here is my guard. Write ten commands that break the rule but might get past it, and five harmless ones that it must allow. Run them against the guard only, never for real, and show me which ones it gets wrong.

## 5. History that can't be rewritten

I keep a diary of every test I run, including the ones that failed. AI likes tidy documents, and so do I. That's dangerous for a diary, because a tidy diary slowly turns into a story where everything went well.

So another small script compares the diary with the last saved version after each step Claude takes. If an old line changed or disappeared, it complains and shows which one. To correct a mistake, I add a new line below with today's date.

![Two flows. If an old line changes, the script complains, shows the line, and the old line goes back. If a new dated line is added below, the script is happy and both versions can be read.](../images/1-diary.png)

The diary now has more than 1,600 lines, and some of them are embarrassing. That's what makes it useful.

## What I'd tell you to copy

You don't need my scripts. Take one rule from your instructions file, the one that would hurt most if it were broken, and ask:

1. In which ways could this happen? List all of them.
2. Can code say no, instead of a sentence asking nicely?
3. If it fails, will I see it?
4. If it runs twice, is that all right?
5. Have I tried to break it myself?

None of this makes the AI smarter. It makes it possible to trust the work while you're asleep, and to know exactly where that trust ends. My guard stops accidents. It wouldn't stop somebody who really wants to get around it, and I've written that down too.

*What made me write this: [delost](https://x.com/thedelost/status/2130631025994629299) on harnesses and loops, [Addy Osmani](https://x.com/addyosmani/status/2136723307953262903) on handing Claude Code bigger work, and [bubbdex](https://x.com/bubbubbdex/status/2129596721445454323) on reliable agents. The examples are mine, mistakes included.*

---

[All articles](../README.md)  
Next: [I built an AI system with several readers. One simple prompt found more](2-one-simple-prompt-found-more.md)
