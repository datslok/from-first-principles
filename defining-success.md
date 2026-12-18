# Defining success

The first step of every change is to say what you want to be true afterwards. That sounds easy, until you try it with something like "make the shadows better". Better than what? And who decides?

An agent may not stop to ask. It can just make something, and tell you that the shadows are better.

So say what must be true, and leave open how it's done. The agent can then look for solutions you hadn't thought of, and you can still tell whether it found one.

## From a wish to something you can check

Ask what you would look at to find out whether it worked. Keep asking until the answer is something you can point to.

| The wish | What can be checked |
|---|---|
| Memory is handled properly | A thousand particles bounce in a box, and the report of memory never given back is empty |
| The simulation is correct | The ball lands where the formula says it should |
| Reflections are cheaper | They cost at most a few percent of the frame, and still show the valley |

The first and the last are milestones from the roadmaps of [Caracal](https://github.com/datslok/caracal/blob/main/ROADMAP.md) and [Mewton](https://github.com/datslok/GameEngine/blob/main/ROADMAP.md), and neither is reached yet. The second is [a small program in Caracal](https://github.com/datslok/caracal/blob/main/examples/projectile.car). It follows a ball in steps of a millisecond, and prints where it landed beside the answer from the formula. Both say 40.77 metres.

Look at the last row again. The cheapest reflection is no reflection at all, so a goal that only said "cheaper" could be met by removing them. **Say what must not get worse, too.**

## Who can judge it?

- **A test,** when there is a right answer. Find one that doesn't come from the code you are testing: a formula, a known result, another program.
- **A measurement,** when the question is how much. Write down the number you hope for before you measure, and where you will measure it. Afterwards, almost any number looks reasonable.
- **A person,** when the question is how it looks or feels. Then say what to look at, and under what conditions.

The conditions matter more than you'd think. In Mewton, I had approved how calm the light looked in a dark room, at 240 frames per second. With only as much work as 60 frames allow, there was clearly more noise. Nothing had broken. I had only judged it at 240.

## When the check passes and it's still wrong

Mewton has a room for testing cloth, and in it a sheet hung by its four corners wouldn't lie still. The agent tried several things, and one of them calmed it down. If success was "the sheet stops shaking", we were done.

I said no, because nobody could say why it had been shaking. The cause turned out to be a step in the calculation that should lower the energy, and raised it every time it was measured. So the goal changed, from "it looks calm" to "this step never raises the energy". That can be tested, and now it is. It took more than one rebuild, but the sheets came to rest.

The first goal described the symptom. If a fix works and nobody can explain it, ask whether your goal did the same. ([The build log](https://github.com/datslok/GameEngine/blob/main/docs/buildlog/phase-07-2.md) has the whole story, under `hierarchical-cloth`.)

## When you can't say it yet

Sometimes you only know what you want when you see something else.

Mewton's picture adapts to the dark, as your eyes do. The first version did it, but when I switched off a lamp, it looked as if the light faded out slowly. The picture had begun to brighten at once, while a real eye is nearly blind at first. I couldn't have told the agent that in advance. I had to see it be wrong.

So make the smallest version you can look at, and then put what you learned into words. Here it became "wait one second before adapting to the dark". The next agent can read that. It can't read my face.

## What stays with you

The agent can suggest what success means, and it's often good at it. It can also test and measure far more than you'd have the patience for. But some of the work is still yours:

- **Finding the problem.** I found the noise, the sheet and the lamp by using the thing and looking at it.
- **Deciding what matters.** Whether a little noise is worth a faster picture isn't a fact that can be looked up.
- **Seeing that you asked for the wrong thing.** The agent measures against the goal you agreed on. If the goal is wrong, every check can pass.

## When not to bother

If a change is small and you would see at once that it failed, one sentence is enough. "The button says Save" needs no milestone. Spend the effort where something could go wrong without anybody noticing.
