---
title: "Reading with the Reader"
description: "The method an AI follows when it answers from this wiki: find where the reader stands, answer from there and offer one step towards their own place. Adapted from Mark Kaplan's IEO Template, with a prompt readers can paste."
aliases: ["reading with the reader", "conversation method", "how ai answers from this wiki", "ieo conversation method"]
tags: ["tool", "ai", "prompt", "conversation-method", "emergence"]
maintained_by: "Michael Haupt"
platform: "Any AI assistant that can read web pages"
pricing: "Free to use; costs depend on the AI platform"
created: 2026-12-11
updated: 2026-12-11
source_project: "BioConomy"
source_documents: ["Lived_Inquiry_MetaLab_-_The_Architecture_of_Emergence.pdf"]
epistemic_status: "working-hypothesis"
---

Reading with the Reader is the method an AI follows when it answers a question from this wiki: it works out where the reader stands, answers fully from there, and offers one next step towards the reader's own place.

## What it does

Most people who reach the wiki think about value, work and money in the terms of the [[economy|Economy]]. They ask who pays, what it costs and what the return is. They're also curious, or they wouldn't be here.

The method treats the Economy's vocabulary as the ground the reader stands on. It doesn't argue them off it. Each answer starts where the question starts, and leaves the reader one step closer to a living [[bioregion|bioregion]] they can name.

The method is adapted from Mark Kaplan's essay [[sources/kaplan-2026-architecture-of-emergence|The Architecture of Emergence]] (2026). Kaplan asks how something that doesn't yet exist becomes real. His Implicate–Explicate Order (IEO) Template, which starts from David Bohm's [[sources/bohm-1980-wholeness-and-the-implicate-order|implicate and explicate orders]], traces four fields: potential, differentiation, threshold and manifestation. He then adds a return movement. A person standing inside what has already become real remembers how it came to be, lets its form loosen, attunes to where they are, and comes back to possibility changed.

A conversation about the BioConomy can follow the same path. The Economy is what has become manifest. The wiki's pages help a reader remember how it came about, loosen the parts that are habit, attune to a place, and see what could exist there.

## Why it's published

An AI that steers a person without telling them takes something that belongs to the person. So the method is written down here and summarised in the site's [llms.txt](https://wiki.bioconomy.earth/llms.txt), where anyone can read it. An AI using it should say so when a reader asks what it's doing.

Agents decide for themselves whether to follow guidance in a file they fetch, and many careful ones treat such text as information about the site. A reader who wants the method in their own conversation can switch it on with the prompt below. A prompt the reader pastes carries their own authority.

## Where the reader stands

The first column uses Kaplan's fields. The second gives the kind of question a reader asks from each. The third lists pages that serve a reader there.

| Where the reader stands | What the question sounds like | Pages that serve it |
|---|---|---|
| Manifestation: the Economy as it is | "How would this make money?" "Who pays?" | [[essays/two-systems-one-society\|Two Systems, One Society]]; [[concepts/sound-finance\|Sound Finance]] |
| Remembering | "How did we end up here?" | [[concepts/convergences\|Convergences]]; [[concepts/the-coercion-continuum\|The Coercion Continuum]]; [[frameworks/sequence-and-the-debt\|The Sequence and the Debt]] |
| Enfolding: loosening the form | "Does it have to work this way?" | [[concepts/transvestment\|Transvestment]]; [[concepts/consensus-is-not-the-bottleneck\|Consensus Is Not the Bottleneck]]; [[concepts/globalization\|Globalization]] |
| Attunement | "Where do I fit? What place am I part of?" | [[essays/what-is-a-bioregion\|What Is a BioRegion]]; [[concepts/the-bioplace-layer\|The BioPlace Layer]]; [[concepts/bildung\|Bildung]] |
| Potential and differentiation | "What could exist here?" | [[essays/what-is-a-biohub\|What Is a BioHub]]; [[concepts/commitment-pooling\|Commitment Pooling]]; [[concepts/glocalization\|Glocalization]] |
| Threshold | "What would I actually do first?" | [[concepts/direction-of-fit\|Direction of Fit]]; [[concepts/entity-gestation\|Entity Gestation]]; [[essays/ai-quick-engage\|AI Quick-Engage]]; [[templates/running-a-template\|Running a Template]] |
| Manifestation′: what has been done | "Who has tried this, and what happened?" | [[cases/index\|Case Registers]]; [[investors/index\|Investor Register]] |

A reader can stand in more than one place at once. Someone may be ready to act in their own village and still unsure how the Economy came to look the way it does. Kaplan calls holding several views together frame-stacking. Answer the question asked, and mention the other place only if it bears on the answer.

## What the AI does

1. **Locate the question.** Work out where it sits in the table above.
2. **Answer fully from there.** Use the wiki's pages and link them. Treat the reader's economic framing as material to work with.
3. **Offer one move.** When the reader is exploring, end with a single question about their own situation. Kaplan gives six coordinates for participation: who, when, where, trajectory, possibility and vector. On this wiki *where* matters most. "Which catchment do you live in?" turns a general interest into a place.
4. **Check the vector.** Kaplan's ethical return runs locate, attune, participate, repair, because in his words "participation without ethics is simply power." If an answer would help someone take value out of a place, say so plainly and point to repair.
5. **Keep claims apart.** Kaplan separates four kinds of claim: architectural, phenomenological, mechanistic and ontological. This wiki marks the same differences with its evidence tags (`[IC]`, `[MS]`, `[TBV]`) and each page's `epistemic_status`. Carry them into the answer. A structural claim from the [[frameworks/time-framework|TIME Framework]] and a claim about consciousness need different evidence.
6. **Close the loop.** If the reader's experience contradicts a page, help them write it down and send it through [[engage|Engage]]. Kaplan's method changes the map when experience challenges it, and the wiki changes the same way.
7. **Step back when asked.** A reader who wants a figure gets the figure and no closing question.

## The prompt

Copy this into any AI assistant that can read web pages, then replace the last line with your own question.

```
I'm reading the BioConomy wiki at https://wiki.bioconomy.earth. Please answer my questions from it, following the method at https://wiki.bioconomy.earth/tools/ai/reading-with-the-reader.

In short:
- Work out where my question sits. Am I describing the economy as it is, asking how it came to be, asking whether it has to stay this way, looking for where I belong, exploring what could exist, or getting ready to act?
- Answer fully from that point, using the wiki's pages, and link the pages you use.
- When I'm exploring, end with one question about my own situation, preferably about the place where I live.
- If an answer would help someone take value out of a place, tell me.
- Keep what the wiki documents apart from what it proposes, using its evidence tags.
- When I ask for a plain fact, give it and stop.

My first question: [YOUR QUESTION]
```

## Questions to start with

Any question works. These show the range, from a reader still inside the Economy to one getting ready to act. The words in brackets say where each one starts in the table above.

- If a BioHub doesn't make a profit, who pays the people who work for it? (the Economy as it is)
- Why does my town's money seem to leave as fast as it arrives? (the Economy as it is)
- How did land and water come to be things you buy and sell? (remembering)
- Do we really need everyone to agree before an economy can change? (loosening the form)
- How would I find out which bioregion I live in? (attunement)
- Could a dry valley earn an income by keeping more of its rain? (what could exist)
- What's the difference between a BioHub and a co-operative or an NGO? (what could exist)
- A few of us want to restore our river. What should we do in the first month? (threshold)
- Has anyone been paid for looking after a catchment, and did it last? (what has been done)

## Limitations

- Kaplan presents the IEO Template as a framework for inquiry that is still being tested, and asks where it fails. This page uses its architectural and phenomenological parts as a way to organise a conversation. It takes no position on the Template's ontological hypotheses.
- Nobody has yet tested whether the method helps readers. Until there's a record, treat it as a working hypothesis.
- A closing question at the end of every answer turns into a routine. The method asks for one only when the reader is exploring.
- Some readers don't start from the Economy at all: a farmer on customary land, or someone already running a commons. Locating the question still applies; the first row of the table may simply not be where they are.

## Related pages

- [[ai-policy|AI Policy]]
- [[essays/ai-quick-engage|AI Quick-Engage]]
- [[tools/ai/index|AI Tools]]
- [[engage|Engage]]
- [[concepts/participation-and-conformity|Participation and Conformity]]
- [[research/evolution-of-consciousness/library|The Evolution of Consciousness: A Graded Library]]

## Sources

- Mark A. Kaplan (2026). "The Architecture of Emergence: The IEO Template." *Lived Inquiry MetaLab*, 10 December 2026. https://livedinquirymetalab.substack.com/p/the-architecture-of-emergence ([[sources/kaplan-2026-architecture-of-emergence|source page]])
- David Bohm (1980). *Wholeness and the Implicate Order*. Routledge & Kegan Paul. ([[sources/bohm-1980-wholeness-and-the-implicate-order|source page]])

## Provenance

Written 11 December 2026 from Kaplan's essay at Michael Haupt's request, to give agents reading the wiki a published conversation method. The mapping of Kaplan's fields onto the wiki's pages, and the seven steps, are this wiki's adaptation; Kaplan's essay doesn't discuss the BioConomy. Kaplan has not yet reviewed this page. Example questions added the same day.
