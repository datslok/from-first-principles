# From First Principles (FFP)

FFP is a way of building software with an AI coding agent, with one rule above all the others:

> Every rule, abstraction and safeguard must justify its existence through the problem it solves. The workflow itself is subject to the same requirement.

I worked it out while building [Mewton](https://github.com/datslok/GameEngine), a game engine, and [Caracal](https://github.com/datslok/caracal), a programming language. Caracal has the current version, and Mewton is catching up. I use Claude Code, but all you need is a repository, an agent that can read files, and someone who makes the decisions.

## Why does an agent need a workflow at all?

Because it remembers nothing. Every session starts with a capable colleague who has never seen your project before, and who will be just as new tomorrow.

So you write things down. That works so well that you write down more, and then the notes become the problem.

Mewton's instruction file was read in full at the start of every session. Every change added a little to it, and in under six weeks it had passed 100 KB. The same thing happened in [ChatApp](https://github.com/datslok/ChatApp), another project of mine. Nobody decides to write a 100 KB instruction file. It happens one sensible line at a time.

I split both files up. Mewton's is 7 KB now, and a script refuses any commit that takes it past 8.

This leaves two questions, and FFP is my attempt at answering them. How does an agent find what it needs for the task at hand? And how do you keep the answer to that from growing forever?

## Branching documentation

A game engine doesn't draw every leaf on a distant tree. It draws a rough shape, and adds the leaves as you walk closer. This is called *level of detail*, and it works for knowledge too: a rough picture of the whole project, and the details only where you are working.

| Level | What it holds | When it's read |
|---|---|---|
| Root instructions | Rules for almost every task | Every session |
| Index and roadmap | What exists, what comes next, where to look | At the start of a task |
| Local rules | Rules for one folder or one kind of file | When those files are touched |
| Architecture | How one system works now | Before changing that system |
| Research and build log | Why it's that way, what was tried and measured | When a decision is in question |

Three rules hold it together:

- **Every fact has one home.** Everywhere else links to it. A fact written in two places will sooner or later be two different facts.
- **A link says when to follow it.** You should be able to stop reading as soon as you know enough.
- **Every file has a size limit, and a script enforces it.** A file that is too long gets split, or its facts move to where they belong. Cutting until the meaning is gone doesn't count as tidying.

Does it work? Partly. I [tested it](examples/can-an-agent-find-its-way.md) on four fresh agents, and all of them got the right answer. None of them read the index properly. They searched for words instead, and the quickest one seems to have found its page because the file was named after the thing it was about. So name a file with the word someone would search for. The index is the second way in, not the first.

## Rules, skills and hooks

A document waits to be found. Some things can't wait, so they are sorted by when they're needed:

- **A rule** arrives when a certain kind of file is touched.
- **A skill** is a procedure, read when that kind of job begins: planning a change, adding a test, merging a branch.
- **A hook** is a script that checks what the agent is about to do, and can refuse it. It takes no room until it has something to say.

In Caracal, an agent starts with about 10 KB, out of 1,770 KB of documentation. Since a hook began guarding the main branch, 575 branches have been merged and nothing has been committed past them. The skills are less dependable, because the agent has to remember to use them.

[Rules, skills and hooks](rules-skills-and-hooks.md) explains how to choose between them, and what each one costs.

## How a change is made

Here is a real one, from Caracal ([the tests](https://github.com/datslok/caracal/commit/605a055), then [the fix](https://github.com/datslok/caracal/commit/fb52fc7)).

1. **Say what you want to be true afterwards.** Seven times, a new rule in the language had worked on its own and failed beside an older one. I already had a test that tried every pair of uses of a list on one line. Now it had to cover changing a *window* too, which is a view of part of a list.
2. **Find the right branch.** The mistake record had the earlier cases. The design notes said what a window may do: change its elements, but never its size.
3. **Decide.** The agent lays out the options, what each one costs and which it recommends. The choice is mine. Here I chose to extend the test.
4. **Write the test before the fix.** On its first run, the wider test found an eighth case, and the program crashed. It had looked up a window, and then the list grew later on the same line and moved in memory. The window was left pointing at where the list used to be.
5. **Fix it, then break it on purpose.** The compiler was changed to refuse such a line. But how do you know a test works, if all you have ever seen it do is pass? You plant a bug and see if the test notices. Four were planted here. One got through at first, so the test gained a case that catches it.
6. **Write it down where it belongs.** How it works now went in the architecture guide, why in the build log, and the new count in the mistake record.

This doesn't make the code perfect. Later the same day, an agent found [a related bug](examples/can-an-agent-find-its-way.md#the-bug-nobody-was-looking-for) that the test hadn't covered. That one is fixed now, too.

## Who checks the checks?

A safeguard costs time and attention, every time it runs. So it has to earn its place like everything else.

In Caracal, every mistake the agent made used to be written down and counted. Over two weeks, 190 of 849 commits touched the mistake files, and 33 of the 52 mistakes on the list had happened exactly once. Keeping track of mistakes had become a project of its own.

It was too strict, so I narrowed it. A mistake now counts only if it got past the step where it was made. When one has happened three times, the agent suggests a way to prevent it, and I decide. Once something automatic stops it, it moves to a separate list and is no longer counted.

[Two safeguards on trial](examples/safeguards-on-trial.md) tells that story in full, along with one about a check in Mewton that, as far as the logs show, has never caught a real mistake.

The workflow also travels. It started in Mewton, was copied into each new project and grew there, most of all in Caracal. Now Mewton is learning it back.

## What is enforced, and what is only hoped for

If a script can check a rule, a script should. Everything else relies on the agent doing as it's told, which is not the same thing.

| Status | Practice |
|---|---|
| **Automated** in both projects | Size limits, broken paths and unlisted documents, checked before every commit |
| | Code is refused if no test came first, unless there is a stated reason |
| | A question to me is held back until the agent has loaded the planning procedure |
| **Agreed, not enforced** | Research before building, and choosing the right documents to read |
| | Planting bugs to test the tests (Caracal has a tool for it, but the agent has to use it) |
| | Stopping to ask me after two failed attempts |
| **Tried once** | [Seeing whether a fresh agent can find its way](examples/can-an-agent-find-its-way.md) with only the project's files |
| **Not done yet** | Going through the safeguards regularly, and removing those that never catch anything |

## Try it

Start small. Add a part when you have the problem it solves, and not before.

- Write one page of instructions: what the project is, how to build and test it, and the few rules that always hold.
- Name each document with the word someone would search for.
- Add a short index, one line per document, saying when to read it. Point to it from the instructions.
- Before your next change, write down how you'll know that it worked.
- When the tests pass, break the code on purpose and see if they notice.
- When the same mistake has got past you three times, consider a safeguard. There is nothing special about three, so pick your own number.

## When not to use it

- **For a script you'll run once.** The workflow has a fixed cost, and you would spend longer on the rules than on the script.
- **When nobody wants to decide.** Options and recommendations are wasted if no one weighs them.
- **As proof of anything.** These are one person's projects, and I haven't compared them with working without FFP.

And don't trust the documentation more than the code. When they disagree, at least one of them is wrong, so find out which before you build on either.

Reasoning from first principles is at least as old as Aristotle, and others use both the phrase and the letters FFP. Here it's only the name of this particular collection of habits.

## Further reading

- [Harness engineering](https://openai.com/index/harness-engineering/) (OpenAI) and [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) (Anthropic), on setting up a repository for agents.
- [Diátaxis](https://diataxis.fr/start-here/), on organising documentation around what the reader needs.

## License

© 2026 Axel Kolstad. You may share and adapt this guide, also commercially, as long as you credit me, link to the license and say what you changed: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The full text is in [LICENSE](LICENSE).
