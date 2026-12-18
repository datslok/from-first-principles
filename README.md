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
- **Almost every file has a size limit, and a script enforces it.** A file that is too long gets split, or its facts move to where they belong. Cutting until the meaning is gone doesn't count as tidying. The exception I work from every day is the roadmap, and [it shows](roadmap.md#where-it-goes-wrong).

Does it work? Partly. I [tested it](examples/can-an-agent-find-its-way.md) on four fresh agents, and all of them got the right answer. None of them read the index properly. They searched for words instead, and the quickest one seems to have found its page because the file was named after the thing it was about. So name a file with the word someone would search for. The index is the second way in, not the first.

## Rules, skills and hooks

A document waits to be found. Some things can't wait, so they are sorted by when they're needed:

- **A rule** arrives when a certain kind of file is touched.
- **A skill** is a procedure, read when that kind of job begins: planning a change, adding a test, merging a branch.
- **A hook** is a script that checks what the agent is about to do, and can refuse it. It takes no room until it has something to say.

So in Caracal, an agent starts with about 10 KB out of 1,770 KB of documentation. [Rules, skills and hooks](rules-skills-and-hooks.md) explains how to choose between them, what each one costs, and which of them you can depend on.

## How a change is made

1. **Say what you want to be true afterwards.** Then you can tell whether it worked. [Defining success](defining-success.md) shows how, also when you can't say it yet.
2. **Find the right branch** of the documentation, and what has been decided or gone wrong there before.
3. **Decide.** The agent lays out the options, what each one costs and which it recommends. The choice is mine.
4. **Write the test before the code,** and see it fail.
5. **Make the change, then break it on purpose.** How do you know a test works, if all you have ever seen it do is pass? You plant a bug and see if the test notices. If it doesn't, the test is what needs fixing.
6. **Write it down where it belongs:** how it works now, why it's that way, and a tick on the roadmap.

[One change, from start to finish](examples/one-change-from-start-to-finish.md) shows the six steps in a real case, where the new test crashed the program on its first run.

Where does the next change come from? [The roadmap](roadmap.md) says what is finished, what comes next and what is waiting for a decision.

## The three rules I'd keep

- **One step at a time.** The agent finishes a small step, commits it, tells me in a few lines, and waits for my go.
- **Research before building.** It finds out how others have done it, and saves the sources.
- **Build for scale, not for ease.** Every plan says what its cost grows with.

[The rules](rules.md) has the others, each with the problem it solves.

## Who checks the checks?

A safeguard costs time and attention, every time it runs. So it has to earn its place like everything else.

In Caracal, every mistake the agent made used to be written down and counted. Over two weeks, 190 of 849 commits touched the mistake files, and 33 of the 52 mistakes on the list had happened exactly once. Keeping track of mistakes had become a project of its own.

So I narrowed it. A mistake now counts only if it got past the step where it was made. At three, the agent suggests a way to prevent it, and I decide. Once something automatic stops it, it moves to a separate list.

[Two safeguards on trial](examples/safeguards-on-trial.md) tells that story in full, along with one about a check in Mewton that, as far as the logs show, has never caught a real mistake.

The workflow also travels. It started in Mewton, was copied into each new project and grew there, most of all in Caracal. Now Mewton is learning it back.

## What is enforced, and what is only hoped for

If a script can check a rule, a script should. Everything else relies on the agent doing as it's told, which is not the same thing.

| Status | Practice |
|---|---|
| **Automated** in both projects | Size limits, broken paths and unlisted documents, checked before every commit |
| —"— | Code is refused if no test came first, unless there is a stated reason |
| —"— | A question to me is held back until the agent has loaded the planning procedure |
| **Agreed, not enforced** | Research before building, and choosing the right documents to read |
| —"— | Planting bugs to test the tests (Caracal has a tool for it, but the agent has to use it) |
| —"— | Stopping to ask me after two failed attempts |
| **Tried once** | [Seeing whether a fresh agent can find its way](examples/can-an-agent-find-its-way.md) with only the project's files |
| **Not done yet** | Going through the safeguards regularly, and removing those that never catch anything |

## Try it

What do you set up on the first day? That depends on whether you have had these problems before.

- **If you have,** set it all up at once. You already know what each part is for, and adding it later is more work.
- **If you haven't,** begin with one page of instructions and a roadmap. Add the rest when you have the problem it solves, and not before.

Copy the structure, not the details. Which checks, limits and skills you need depends on what you're building.

To begin small:

- Write one page of instructions: what the project is, how to build and test it, and the few rules that always hold.
- Make [a roadmap](roadmap.md): the first milestone, and the next few steps towards it.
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
