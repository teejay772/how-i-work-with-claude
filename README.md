# How I work with Claude

I'm TJ. I use Claude and Claude Code for almost everything I
build. Claude writes most of the code. I decide what it may do, how the work is divided, and how we find out that
something is wrong.

These three articles are about that second part. Every example happened in my own projects, mistakes included.

![Flowchart: I set the limits, Claude does the work, code checks it, I decide. When something goes wrong, we write it down, turn it into a test and try to break it.](images/0-how-i-work.png)

In the pictures, the cat is me, the robots are Claude and the little machine is ordinary code. The cat also lives in [Touch Bar Cat](https://github.com/teejay772/TouchBarCat).

## The articles

### 1. [A rule is only real when code can say no](articles/1-a-rule-is-only-real-when-code-can-say-no.md)

[![Cover of article 1](images/1-cover.png)](articles/1-a-rule-is-only-real-when-code-can-say-no.md)

Five things that went wrong, or could have, and the safety checks I built after each one.

### 2. [I built an AI system with several readers. One simple prompt found more](articles/2-one-simple-prompt-found-more.md)

[![Cover of article 2](images/2-cover.png)](articles/2-one-simple-prompt-found-more.md)

A test of my own system, and what I learned when it didn't win. If you read only one, read this one.

### 3. [What I give to Claude, what I give to code, and what I keep](articles/3-what-i-give-to-claude.md)

[![Cover of article 3](images/3-cover.png)](articles/3-what-i-give-to-claude.md)

How I divide a job, with a small form to copy.

## Try it yourself

**[Give Claude bigger jobs](https://teejay772.github.io/how-i-work-with-claude/bigger-jobs/)** is an interactive page about three articles by [Addy Osmani](https://x.com/addyosmani), who works on Claude Code. You can play 36 races to find a cheat, break a shop with 500 random baskets, and build a bigger request for your own work. You don't need to know how to code.

The ideas are his, and some examples are adapted from his. The words and games are ours, and he hasn't checked or approved the page.

## The short version

- **Limits belong in code.** An instruction can be forgotten. A check that runs every time is harder to miss.
- **Give each helper one small job.** Whoever checks the work shouldn't be whoever made it.
- **Use ordinary code for everything with one right answer,** such as dates, sums and exact quotes.
- **Test against the simple way,** by rules written before the test.
- **Keep what can't be taken back for a person.** Sending, paying, publishing and deleting stay with me.

Each article has prompts you can copy and change for your own work.

Claude helped me write these articles too, and we checked the examples against the records of my projects.
