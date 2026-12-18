# One change, from start to finish

This is a real change in [Caracal](https://github.com/datslok/caracal), from 18 December 2026 ([the tests](https://github.com/datslok/caracal/commit/605a055), then [the fix](https://github.com/datslok/caracal/commit/fb52fc7)). It follows the six steps in [the README](../README.md), to show what they look like when the problem isn't made up for the occasion.

1. **Say what you want to be true afterwards.** Seven times, a new rule in the language had worked on its own and failed beside an older one. I already had a test that tried every pair of uses of a list on one line. Now it had to cover changing a *window* too, which is a view of part of a list.
2. **Find the right branch.** The mistake record had the earlier cases. The design notes said what a window may do: change its elements, but never its size.
3. **Decide.** The agent lays out the options, what each one costs and which it recommends. The choice is mine. Here I chose to extend the test.
4. **Write the test before the fix.** On its first run, the wider test found an eighth case, and the program crashed. It had looked up a window, and then the list grew later on the same line and moved in memory. The window was left pointing at where the list used to be.
5. **Fix it, then break it on purpose.** The compiler was changed to refuse such a line. But how do you know a test works, if all you have ever seen it do is pass? You plant a bug and see if the test notices. Four were planted here. One got through at first, so the test gained a case that catches it.
6. **Write it down where it belongs.** How it works now went in the architecture guide, why in the build log, and the new count in the mistake record.

This doesn't make the code perfect. Later the same day, an agent found [a related bug](can-an-agent-find-its-way.md#the-bug-nobody-was-looking-for) that the test hadn't covered. That one is fixed now, too.
