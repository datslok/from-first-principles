# Rules, skills and hooks

An agent has a limited amount of attention. Everything it reads takes up some of it, whether it turns out to be useful or not. This is called its *context*, and it's the most valuable thing you have to spend.

So how do you give an agent everything it needs to know, without making it read everything? You sort what you want to say by **when it's needed**, and by **what should happen if it's forgotten**.

| | What it is | When it's read | If it's forgotten |
|---|---|---|---|
| **Root instructions** | What holds for almost every task | Every session | It can be, so keep them few |
| **Rule** | What holds for one kind of file | When such a file is touched | It shows up with the file, so there is little to remember |
| **Skill** | How to do one kind of job, step by step | When that job begins | The job gets done some other way |
| **Hook** | A script that checks what the agent is about to do | Never | Nothing. The script doesn't forget |
| **Document** | How something works, and why | When it's looked up | It's still there |

The names are Claude Code's. Other agents have other names for them, or lack some of them, but the sorting works anyway.

The numbers below are from [Caracal](https://github.com/datslok/caracal) between 1 and 18 December 2026, counted in Git and in the recordings of my sessions.

## What does it cost to start?

About 10 KB. Caracal has 1,770 KB of documentation, and this is what is there before the agent has done anything:

| | Size |
|---|---|
| Root instructions | 7.9 KB |
| One line about each of the six skills, so the agent knows they exist | 1.1 KB |
| Local paths, and an index of private notes | 0.8 KB |

That is about half a percent. The rest waits until it's needed. Touch a Markdown file, and 3 KB about writing documentation arrives. Write a program in Caracal, and you get a short list of where the language differs from Python, pointing to one sheet a topic. The whole `merge-branch` procedure is 3 KB, and a session that merges nothing never has to read it.

**A long session fills up, too.** So I end them often, and start again with an empty one. That works only if nothing important lives in the conversation. The `new-session` skill sees to that: commit the work, stop what is running, write down each decision where it belongs, and leave one short note that says where to pick up.

## Where does a new rule go?

Say that something went wrong, and you want it never to happen again. The tempting thing is to add a line to the root instructions. That is how you get a 100 KB file.

Start from the bottom of this list instead, and stop at the first one that fits:

- **Can a script check it?** Make it a hook, or a test. It costs no context until it has something to say.
- **Is it a job with steps?** Make it a skill.
- **Does it belong to one kind of file?** Make it a rule for those files.
- **Does it hold for almost every task?** Only then does it go in the root instructions, and something else may have to leave.

An agent may also have a memory of its own. I keep rules out of it. A rule in the project can be read, checked and changed by anyone. A rule in a private memory is a habit that nobody can explain.

## Does it make the agent predictable?

That depends on which part you ask.

**Hooks, yes.** Nothing may be committed straight to Caracal's main branch. Since a hook took over that rule, 575 branches have been merged and not one commit has gone in directly. It's not because the agent stopped trying: the hook has turned it away 42 times.

**Skills, mostly by luck.** Since 5 December, when the one for merging was a day old, 62 sessions have merged something. The agent loaded the procedure in 37 of them. The others may have gone just as well, but nothing made sure of it. So where it matters, a hook stands guard over the skill. A question to me is held back until `plan-change` has been loaded, because that is where it says how to ask one.

**And a hook stops a mistake without teaching anything.** One of them refuses a certain way of writing files that can silently change their contents. It has refused it 369 times. Every new session walks into the same door, because every new session is new.

That one hook stands for 40% of the 926 refusals, out of 16,387 commands. Each is a small detour, and 369 small detours are a long walk. So count what your hooks refuse. When one keeps catching the same thing, it's doing its job, and it's also telling you that the agent never heard about it in time.

So this doesn't make an agent predictable in what it *thinks*. Ask twice, and you may get two different solutions. It makes some things certain about what gets *through*: there was a branch, a test came first or there is a stated reason why not, the documents fit their limits. Inside those walls, the agent is free to be clever.

## Does it always find what it needs?

No. But it did find the right answer in all four of [the tests I ran](examples/can-an-agent-find-its-way.md), though not always by the road I had built for it.

What the structure gives is that there is something to find, in one place, under a name that says what it is. Rules that arrive by themselves go one step further, since the agent doesn't have to know that it should look.

## When it becomes too much

- **Every skill costs a line in every session,** even when nobody uses it. Six are fine. Sixty would be a new instruction file in disguise.
- **Hooks run on every command.** A slow one slows down everything, and a wrong one stops good work.
- **A hook is a program, and has bugs like one.** Caracal's have 120 tests of their own.
- **A small project needs none of this.** Begin with one page of instructions. The rest can wait for the first mistake that comes back.
