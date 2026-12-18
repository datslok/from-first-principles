# The rules

These are the rules I use in every project, each with the problem it solves. If you don't have the problem, you don't need the rule.

Some of them are explained [in the README](README.md): the test comes first and is seen to fail, two failed attempts and the agent stops to ask, and mistakes count when they get past their step. This page has the rest.

## Working together

### One step at a time

**The problem.** An agent is quick. If it misunderstood you in the first step, it can have built four more on top before you look up.

**The rule.** The work is split into small steps on the roadmap. The agent finishes one, commits it, tells me about it in a few lines, and waits. The next step starts when I say go.

It sounds slow. It isn't, because the waiting is where I find out that I asked for the wrong thing.

### Research before building

**The problem.** An agent always has an answer ready, and it sounds equally sure whether it has looked something up or not.

**The rule.** Before anything new is built, it finds out how others have done it, and what it cost them. The findings are saved with their sources. Anything written from memory is marked *(from memory)*, and the mark stays until someone has checked it.

### Finished work is merged without asking

**The problem.** If every merge needs a yes, you spend your day saying yes, and soon you say it without looking.

**The rule.** Work that was agreed on, passes its tests and is written down gets merged and pushed. My attention goes to the decisions instead. The exception is whatever a test can't judge: in Mewton, a change to the picture or the feel waits until I have seen it.

This works only together with the first rule. Small steps can be merged without asking, because a small step is easy to take back.

### The roadmap is where work begins

**The problem.** Three times in Caracal, something had been decided and then never built. It wasn't on the roadmap, so nobody missed it.

**The rule.** New work goes on the roadmap before any code is written, and is ticked in the same commit that finishes it. [The roadmap](roadmap.md) has a page of its own, with an example.

## Building

### Build for scale, not for ease

**The problem.** Ask for a recommendation, and you often get the design that is easiest to build. It works well on the day it's made. Then the project grows, and you build it again.

**The rule.** Every plan has to say **what its cost grows with**. Choose the design whose cost grows with what is used or changed, not with everything that exists. A shadow map should cost what the screen shows, not what the valley contains. That it's easy to build is an advantage, but never the reason.

### Nothing is written twice

**The problem.** An agent that doesn't know a function exists will write it again. Now there are two, and a bug fixed in one lives on in the other.

**The rule.** Search before writing. Near-copies become one function, and every tuning value has one named place. The exception is speed: where a copy is faster, keep it, and say why in a comment.

### Layers

**The problem.** When anything may use anything, you can't change one part without reading all of them. Neither can the agent.

**The rule.** The source folders are stacked in layers, and a folder may only use the ones below it. The order is written down in one table, and a script checks every file against that table.

## Keeping it clean

### Close what you start

**The problem.** One day, a build took every core on my computer, and the ping in my voice call went up to 9 seconds.

**The rule.** Every program the agent starts has a time limit, and is closed before the agent is done. Builds and tests run at low priority. And it never touches a copy that I started myself.

### No personal details in the repository

**The problem.** Git remembers everything. An email address or a home folder that is committed once is still there after you delete it.

**The rule.** A script checks every commit for such things, mine as well as the agent's. Local paths go in a file that Git ignores. The repository can then be made public on any day, without a search through its past.

## Keeping the documents true

### A page says which code it describes

**The problem.** Code changes and its description doesn't. Nothing fails, so nobody notices. When I went through Mewton's architecture documents, about 80 facts in them were no longer true.

**The rule.** Each architecture page has a line that begins with `Covers:` and names the code it describes. A script can then point out when the code was changed and the page wasn't, and which code no page describes at all.

### The documents are reviewed, too

**The problem.** A script can see that a file is too long, or that a link is broken. It can't see that a sentence is wrong.

**The rule.** There are two skills for this. `docs-review` is run at the end of a phase, and goes through the documents for what is outdated, misplaced or said twice. `compact-docs` is for a file that has passed its limit: facts are moved to where they belong, or the file is split. Every fact, number and reason has to survive.

## What I left out

A project has rules of its own as well. Caracal allows no outside code except LLVM, and Mewton allows no clock inside its simulation. They are good rules there, and would be odd ones anywhere else. Write your own the same way: the problem first, then the rule.
