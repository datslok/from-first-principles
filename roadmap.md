# The roadmap

An agent that starts a new session doesn't know where you left off. It doesn't know what is finished, what comes next, or what you decided last week and haven't built yet.

The roadmap answers all three, in one file. It's where work begins, and where it ends with a tick.

## What it looks like

This is from [Caracal's](https://github.com/datslok/caracal/blob/main/ROADMAP.md), shortened:

```
**Status:** phases 0 to 3 done; phase 4, ownership and structs, is current.

## Phase 4: Ownership and structs ← current

Milestone: a thousand particles bouncing in a box, the leak report empty.

- [ ] Slices, `part := u[1 .. 3]`, a window into a list (intervals.md)
    - [x] Decided: an empty slice checks its ends (intervals.md): `decide-empty-slices`
    - [ ] Decide when built: a function value given a window, with no body to read
    - [x] Reading a window: `u[1 .. 3]`, `u[2 ..]`; its ends checked: `read-windows`
        - [x] Tests: read, empty, outside its list, the list kept its size meanwhile
        - [x] The parser's open ends; the checker's window, a look at its list
    - [x] Bug: `f(xs, grow(xs))` accepted, read freed memory: `function-value-overlap`
    - [ ] A window written beside other changes on one line

## Phase 5: Errors, modules and tests

Milestone: a project of several files whose tests pass with `caracal test`.
```

You can read it without knowing the language. You can see what is done, what is next, and what is waiting for a decision.

## How it works

- **A phase ends with a milestone,** and a milestone is something you can run and see. "Ownership is finished" is an opinion. A thousand particles bouncing in a box is either on the screen or it isn't.
- **The order of the file is the order of the work.** One phase is marked as current, and its first open step is next. To change the plan, you change the file first.
- **Only the near future is detailed.** A phase gets its steps when it begins, and a step is split when it turns out to be bigger than it looked. Detailed plans for the distant future are mostly fiction.
- **A step is one short line,** at most 120 characters. It says what will be built, which branch it was built on, and which document has the plan. From that line you can find the code, the reasons and the history. The line itself explains none of them.
- **The tick is in the same commit as the work.** So the roadmap can't say that something is finished when it isn't in the code, and the other way round.
- **A decision is a step as well.** It stands beside the work that needs it: *Decide* when the question is open, *Decided* when it has an answer.
- **Deciding and building are two different lines.** Three times in Caracal, something had been decided, and the building of it wasn't on the roadmap. So it was never built. A decision feels so much like progress that it's easy to take it for the thing itself.
- **What turns up along the way gets a line too,** such as a bug, or something a new test found. Otherwise it lives in the conversation, and the conversation is thrown away.

## What keeps it true

Two scripts. One refuses a line that is too long. The other refuses a commit that changes code and leaves the roadmap untouched.

The second was also added in Mewton, after a count: of the last 102 commits with code in them, 16 had left the roadmap out, and some of those were whole stages of work. Several were only small fixes, though. So in Mewton a commit can give a reason for leaving it out, and the reason has to be in the commit message.

## Where it goes wrong

It grows. Caracal's roadmap is 88 KB, with almost 700 ticked steps and about 100 open ones.

There is a cure, and it works: when a phase ends, its small steps are cut away, and one line remains for each step with its branch. The four finished phases take up about 10 KB together. But the cure comes only at the end of a phase, and phase 4 has been going on since 8 December. It has 71 KB to itself.

So this is the one file I work from every day without a limit on its total size. It's bearable because agents search it instead of reading it all. But "it's bearable" is also how an instruction file gets to 100 KB. If you copy the idea, trim after every large step and don't wait for the phase to end.
