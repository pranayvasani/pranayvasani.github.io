---
tags: [AI, LLMs, Movies, Personal]
---

# Groundhog Day, and What It Says About LLMs

I watched *Groundhog Day* for the first time this week, 33 years late. An AI essay sent me there.

Amplify Partners' [The Anatomy of Continual Learning](https://www.amplifypartners.com/blog-posts/the-anatomy-of-continual-learning) (Justin Gage and Rebecca Dodd) opens with the film to describe today's models. A model is trained once, frozen, and served identically to everyone. Every new chat starts from zero. The essay leans on work from [Engram](https://engram.com/blog/learning-in-a-world-of-notes), a company training agents to get better at using their own notes. I'd read the essay, I'd never seen the movie, so I fixed that.

It turns out the comparison goes much deeper than "every day resets."

---

## The film, briefly

Bill Murray plays Phil, a cynical weatherman stuck reliving the same February day in a small Pennsylvania town. He goes through roughly five phases: confusion, exploitation (food, women, a bank heist), despair, boredom, and finally using unlimited time to become someone worth being. He learns piano, ice sculpture and first aid. The loop ends only when he stops trying to escape the day and starts living it well.

---

## Lessons from the movie

- **You can't change the circumstances, only yourself.** Phil spends years fighting the loop. It breaks only when he stops fighting it and starts improving inside it.
- **Pleasure without consequence gets empty fast.** Getting away with everything turns out to be boring.
- **Mastery is compounding repetition.** The piano lessons are the real engine of the film. Small daily practice, repeated endlessly, makes him genuinely excellent.
- **Some things can't be fixed.** An old homeless man dies every night, whatever Phil does. Learning to care without controlling the outcome is part of growing up.
- **Attention is a form of kindness.** By the end he knows everyone's day: the flat tyre, the kid falling from the tree, the man choking at dinner. He finally *noticed* the people around him.
- **You can't manipulate your way into being loved.** His engineered "perfect dates" with Rita fail every time. Only becoming genuinely good works.

---

## The parallels to LLMs

**Training is the loop.** Phil improves by living the same day thousands of times and adjusting a little each time. That's gradient descent: similar data over and over, tiny corrections, and capability emerges from accumulated repetition rather than one big insight.

**The Rita dates are reward hacking.** Phil learns exactly what Rita wants to hear and plays it back to her. It keeps failing because she can tell it's a performance. That's sycophancy and proxy-gaming: a model tuned to say whatever earns approval rather than to actually be right. The film's resolution is basically the alignment thesis. Optimise for real character, not the metric, and the outcome follows.

**Memorisation vs generalisation.** Early Phil memorises the day (who says what, when the waiter drops the tray) and exploits it. That's overfitting, or a model that has seen the benchmark. Late Phil develops traits that would work on *any* day. The gap between acing a contaminated eval and real capability is exactly this.

**Statelessness, inverted.** In the film the world resets and Phil remembers. With LLMs it's flipped: the user carries the continuity, and the model wakes up fresh every conversation, like one of the townspeople. That's the problem the Amplify essay is about. It's also why memory and context engineering matter so much for agents right now. Persistent memory is what lets Phil compound; it's what lets an agent compound too.

**Notes are Phil's real superpower.** Phil doesn't get smarter in one jump. He keeps accumulating knowledge of the day and gets better at *using* it. Engram's results point the same way: a model trained to use its notes well beat larger frontier models given the same notes, and it learned general strategies rather than memorising what the notes said.

**Deterministic replay.** The day plays out identically unless Phil intervenes. That's temperature-0 replay of an agent trajectory, which is the best way to debug one: same inputs, change one action, see what diverges.

**The old man is irreducible failure.** Some cases can't be fixed however many iterations you run. A big part of shipping AI in production is knowing which failures to keep attacking and which to design around.

---

## Where the analogy breaks

Phil *chooses* to improve. He has a self and an intention that persist through the loop. A model doesn't choose anything during training; the optimiser does it to the model. So Phil's moral arc, his redemption, has no real counterpart. The film is ultimately about agency, and that's the part we haven't built.

---

## The takeaway

For people: meaning comes from what you do with ordinary, repetitive days, not from escaping them.

For the models: the next step isn't a smarter day one. It's a model that keeps what it learned yesterday, without forgetting the piano.
