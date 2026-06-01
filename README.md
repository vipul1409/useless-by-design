# Useless by Design

**A 6-week challenge for building real systems that don't need to exist.**

Most of what I build for a living has to be correct, scale, and justify itself. This is the opposite of that — on purpose. It's a structured progression for building things that are technically clever and gloriously impractical, where the only success metric is *did this surprise or delight someone*.

It's a single self-contained HTML file. No build step, no framework, no dependencies you have to trust. View source and the whole thing is right there.

---

## Why

I'm good at the serious version of systems work — consensus, write-ahead logs, backpressure, storage internals. What I'm *not* practiced at is pointing those same skills at something with no point. The instinct to ask "does this scale?" and "what's the business case?" is so deep that it quietly kills anything playful before it starts.

So this challenge takes those words away. For six weeks, three phrases are forbidden: **production-grade**, **scalable**, **business case**. Every build still has to be real and working — the cleverness is genuine, only the purpose is silly. The constraint is the whole point. Constraints are where creativity actually comes from; remove the option to optimize for utility and you're forced to optimize for something else.

The tracker is just the vehicle. The idea is the thing.

## How it works

Six weeks, each training a different creative muscle, escalating in ambition:

1. **The Useless Machine** — decouple effort from utility. Take a serious pattern you'd use at work and apply it to something that absolutely doesn't need it.
2. **Rules, Not Outcomes** — emergent design. Write only local rules, then surrender the result.
3. **The Tarpit** — radical constraint. Invent a tiny esoteric language or an absurdly limited system of your own.
4. **Make the Machine Sing** — cross-modal translation. Turn something invisible inside a system into sound or visuals you'd actually want to watch.
5. **A System with a Soul** — real internals (FSM, actors, CRDTs) built to charm an actual human.
6. **The Demo** — synthesis. One self-running, demoscene-style artifact whose only job is to make people ask "how?!"

Each week gives you the build, a **constraint twist** (the absurd limitation that does the creative work), "done when" criteria graded on delight rather than throughput, an optional stretch dare, and a reflection box. Progress and reflections save to `localStorage`, so it doubles as a six-week journal.

## The rules

- For six weeks, those three words are off the table.
- Every build is real and working — silly purpose, genuine mechanism.
- The grade is novelty and delight, not correctness or scale.
- Honour the constraint twist. It's a feature, not a handicap.
- Write one honest line in the reflection box each week. That's the only mandatory deliverable.

## Run it

Open `index.html` in any browser. That's it.

To host it: rename the file to `index.html` and drop it on any static host — GitHub Pages, Cloudflare Pages, Netlify. There's no backend; state lives entirely in the visitor's browser.

## A note on the build

It's one HTML file: inline CSS, inline JS, fonts from Google's CDN. The aesthetic is deliberately a CRT terminal — phosphor green, scanlines, a blinking cursor — because the whole project is in the demoscene spirit and it felt wrong to ship it looking like a SaaS dashboard.

If you do a week, I'd love to see what you built. That's the actual reward here — the artifacts other people make when you tell them the only rule is that it can't be useful.

---

*Build · break · delight · repeat. Nothing here needs to exist.*
