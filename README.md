# How I work with Claude

I'm Nimasha Thejani Ganegoda Gei, a computational chemist in Dubai. I use Claude and Claude Code for almost everything I
build. Claude writes most of the code. I decide what it may do, how the work is divided, and how we find out that
something is wrong.

These three articles are about that second part. Every example happened in my own projects, mistakes included.

| | Article | What it's about |
|---|---|---|
| 1 | [A rule is only real when code can say no](articles/1-a-rule-is-only-real-when-code-can-say-no.md) | Five things that went wrong, or could have, and the safety checks I built after each one |
| 2 | [I built an AI system with several readers. One simple prompt found more](articles/2-one-simple-prompt-found-more.md) | A fair test of my own system, and what I learned when it didn't win |
| 3 | [What I give to Claude, what I give to code, and what I keep](articles/3-what-i-give-to-claude.md) | How I divide a job, with a small form to copy |

If you read only one, read the second.

## The short version

- **Limits belong in code.** An instruction can be forgotten. A check that runs every time is harder to miss.
- **Give each helper one small job.** Whoever checks the work shouldn't be whoever made it.
- **Use ordinary code for everything with one right answer,** such as dates, sums and exact quotes.
- **Test against the simple way,** by rules written before the test.
- **Keep what can't be taken back for a person.** Sending, paying, publishing and deleting stay with me.

Each article has prompts you can copy and change for your own work.

Claude helped me write these articles too, and we checked the examples against the records of my projects.
