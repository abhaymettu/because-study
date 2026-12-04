Does explaining why a rule exists make Claude Code follow it? I ran four preregistered randomized experiments on Claude Code 2.1.303 with Sonnet 5.5, scored by code.

- A reason written for the rule, against filler, is +0.2 points [-5.2, +5.7], which I read as inconclusive, not null.
- No wording factor survives correction on average. Capitals come nearest at +2.5 points [+0.2, +4.9], Holm p 0.353.
- For skills, a long description on a never-used skill that sorts after the listing budget is spent doesn't reach the model.
- Raising the budget took that skill's load rate from 0.292 to 0.990, +69.8 points [+53.7, +85.8], at $0.134 per run against $0.060.

Single rules do move in a post hoc look, by up to 27 points, so test a rule that matters on your own agent. This is one model, one CLI version and two synthetic repos.
