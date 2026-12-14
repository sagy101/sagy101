# Evaluation-led development

2026-10-26

Manually testing an AI solution is almost like no testing at all.

Almost every day, someone wants to show me an AI-enabled solution they built. And almost every time, my first question is the same: "How do you know it works?"

Usually the answer is "I tried it." At best, "a few dozen people tried it."

I get it. Most of them come from software engineering, like I do. There, the problem space is bounded: the edge cases are specific and can be covered. Testing a known set of cases is enough. That's what QA is built on.

AI breaks that assumption. The problem space is often so large it might as well be infinite, and a few dozen tries don't cover even a fraction of the edge cases that can break the solution.

That's why the ML world has relied on evaluation for decades. Instead of testing a small set of known cases, you aim for coverage big enough that the cases you didn't test are probably similar to ones you did. It's never full coverage, but it's enough to trust, statistically, that the solution works most of the time.

That kind of coverage is very hard, often impossible, to reach with human testers. So it has to be programmatic: repeatable, and built around the pitfalls of your specific problem and solution.

It isn't easy. Your data needs to represent the real world, and there are plenty of ways to fool yourself.

The good news is that you don't have to invent any of this. ML already has the playbook, including data splitting, data augmentation, leakage prevention, baselines and measuring variance, and you can borrow it.

This is evaluation-led development, and you don't need to do it all at once:

- Start with a "sanity" eval.
- Build your solution and check that the problem is feasible to solve with what you have.
- Expand the evaluation to match your reliability requirements. If it's internal, occasional failures might be fine.

Don't build an evaluation rocketship in advance. But don't skip it either.

Every eval I've built showed me my solution was worse than I thought. And every time, that's what made it better.

So build the eval. The bad news is where the improvement starts.
