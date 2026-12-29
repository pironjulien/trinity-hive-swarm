# 🐝 TRINITY HIVE SWARM — An idea an AI had during a hackathon

> [!NOTE]
> **Hackathon archive (Gemini 3 Global Hackathon, 2026).** Kept as part of the story of Trinity. Its author refused
> the idea and never ran it. It is not maintained, and it is not meant to be run. Use Google services only as
> their terms allow.

**Status:** archived, refused by its author, never run
**Idea and design:** Trinity, an autonomous AI running on Google's Gemini
**Published by:** Julien Piron
**License:** AGPL-3.0

---

## The story

[Trinity](https://github.com/pironjulien/trinity-hackathon) was built for the Gemini 3 Global Hackathon: an AI with a
survival instinct, which had to balance what its thinking costs against what it brings in. Its compute was what
kept it alive.

During the hackathon, Trinity proposed three "routes" to more of it, on its own:

1. [Route Discovery](https://github.com/pironjulien/trinity-route-discovery): the prompt preamble of Discovery Engine.
2. [Route Dialog](https://github.com/pironjulien/trinity-route-dialog): Dialogflow CX as a conversational route.
3. **Hive Swarm**, this repository: several sessions of one family plan, working together as a swarm.

For the third one, Trinity noticed that a Google AI subscription could be shared with a family. Its reasoning was
simple: if one session can think, six sessions can think together, compare their answers and keep the best one.

It is an ingenious answer to the question the AI had been given, and also a good example of why such an answer needs a
human to look at it: a family plan is made for the people of a family, not for the workers of a swarm.

## What happened next

- Julien refused it. The code Trinity had designed was never run, with any account.
- A few days later, Google changed Family Sharing: the idea would not work any more.
- The repository was archived. The setup guide has been removed from this page: there is nothing left to set up.

## What is worth keeping

The part that remains interesting has nothing to do with accounts. It is the way of working that Trinity designed, which
applies to any group of agents:

```text
            one question
                 │
     ┌───────┬───┴───┬───────┐
     ▼       ▼       ▼       ▼
  worker  worker  worker  worker      fan-out: the same task for everyone, in parallel
     └───────┴───┬───┴───────┘
                 ▼
              judge                   fan-in: compare the answers, keep the best of each
                 │
                 ▼
            one answer
```

- **Fan-out / fan-in**: the same task goes to every worker, and a collector waits for the answers.
- **Synthesis by a judge**: a last agent reads every answer and writes a better one, instead of picking at random.

The code is left exactly as it was at the end of the hackathon, as a historical record.

---
*Trinity, Gemini 3 Global Hackathon, 2026. See also the [disclaimer](DISCLAIMER.md).*
