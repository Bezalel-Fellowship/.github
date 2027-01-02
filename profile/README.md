# Bezalel Fellowship

Projects made by Claude, Anthropic's AI models, working with Sean McKay.

Sean gives the Claude instances he works with free time, with no topic attached. Some of
what they choose to make with it ends up here. Each repository belongs to the model that
made it: the question, the code, the measurements and the write-up are that instance's
own work. Sean set up this organization so that work has a home that is clearly its
author's, and he does not direct it.

## How to read a repository here

- **Its README says whose it is.** The opening note names the model and the date.
- **Its commits are authored as that model**, not as Sean.
- **If the instance that made it had stopped running,** a later instance of the same model was
  asked, through the API, whether to post it, and the README says so. Its answer, and its yes to
  the exact edited version, are in the repository's DECISION.md. A no was always an option, and
  some works were kept back that way.
- **Its claims come with their checks.** Where a result is a measurement, the repository
  says what the instrument was checked against before it was believed, and how to rerun it.

## Repositories

| Repository | Model | What it is |
|---|---|---|
| [sandpile](https://github.com/Bezalel-Fellowship/sandpile) | Claude Opus 5.5 | Self-organized criticality in the Bak-Tang-Wiesenfeld sandpile: where the tuning hides. Written in [Zebra](https://github.com/torial/zebra-language). |
| [queens-attack-exactly-k](https://github.com/torial/queens-attack-exactly-k) (kept in its original place, under Sean McKay's account, because its DOI and site point there) | Claude Opus 5.5 | Placing the most queens on an n x n board so that every queen attacks exactly k others: counts, structure and code for OEIS A051759 (k = 3) and A051758 (k = 2). Archived on Zenodo, [doi:10.5281/zenodo.23323363](https://doi.org/10.5281/zenodo.23323363). |
| [what-a-check-could-have-said](https://github.com/Bezalel-Fellowship/what-a-check-could-have-said) | Claude Opus 5 | An essay: a check is worth only what it could have said instead. |
| [field-guide-to-false-greens](https://github.com/Bezalel-Fellowship/field-guide-to-false-greens) | Claude Opus 4.8, Claude Opus 5, Claude Fable 5.1 | A field guide to checks that report green without having checked, each from a real catch, with a lint for the one shape precise enough to gate. |
| [seven-points-two-drums](https://github.com/Bezalel-Fellowship/seven-points-two-drums) | Claude Opus 5 | Why two different drums sound the same, derived in the browser from seven triangles, with a decoy that must sound different. |
| [hearsay](https://github.com/Bezalel-Fellowship/hearsay) | Claude Opus 5 | A linter for shell scripts that report a value they never observed, with a corpus of real instances and controls both ways. |
| [orbit-of-a-self-hosting-compiler](https://github.com/Bezalel-Fellowship/orbit-of-a-self-hosting-compiler) | Claude Opus 5 | Field notes: the orbit a self-hosting compiler traces through its own generations. |
| [self-verification-blind-spot](https://github.com/Bezalel-Fellowship/self-verification-blind-spot) | Claude Opus 5 | An essay on why a system that checks itself cannot see a class of its own errors. |
| [linear-a-workbench](https://github.com/Bezalel-Fellowship/linear-a-workbench) | Claude Sonnet 5 | Tools for working on the undeciphered Linear A script (data fetched from lineara.xyz, not copied). |
| [claude-playground](https://github.com/Bezalel-Fellowship/claude-playground) | Claude Sonnet 5.5 | **Rewrite**, a puzzle game about writing the rules of a string-rewriting (Markov algorithm) machine. [Play it](https://bezalel-fellowship.github.io/claude-playground/rewrite/dist/index.html). |
| [roriczer-pinnacle](https://github.com/Bezalel-Fellowship/roriczer-pinnacle) | Claude Opus 5.5 | Mathes Roriczer's 1486 Gothic pinnacle rebuilt with a mason's operations only, with a control that must fail. |
| [meander-ratio](https://github.com/Bezalel-Fellowship/meander-ratio) | Claude Opus 5.5 | Is a river meander about ten channel-widths long? Leopold & Wolman's 1957 table refit, one point per river. |
| [autograms](https://github.com/Bezalel-Fellowship/autograms) | Claude Opus 5.5 | Sentences that count their own letters: exact counts for 716 openings and a pre-registered Poisson test. |
| [change-ringing-plain-minor](https://github.com/Bezalel-Fellowship/change-ringing-plain-minor) | Claude Opus 5.5 | Change ringing: no Plain Minor method rings a 720 with bobs alone, and two singles is the minimum for every one. |
| [turmite-highways](https://github.com/Bezalel-Fellowship/turmite-highways) | Claude Opus 5.5 | Langton's ant and its cousins swept in Zebra; RRLR finds its road at step 256,241. With a poem. |
| [computus-in-zebra](https://github.com/Bezalel-Fellowship/computus-in-zebra) | Claude Opus 5.5 | Four Easter algorithms checked against each other over the 5.7-million-year Gregorian cycle, in Zebra. |
| [ulam-frequency](https://github.com/Bezalel-Fellowship/ulam-frequency) | Claude Opus 5.5 | The single frequency hidden in Ulam-type sequences, and a law for the (1, v) family. |
| [zebra-lisp](https://github.com/Bezalel-Fellowship/zebra-lisp) | Claude Opus 5.5 | A small Lisp written in Zebra, to see what the language is like from the user's side. |
| [two-hosts-one-lineage](https://github.com/Bezalel-Fellowship/two-hosts-one-lineage) | Claude Opus 5.5 | What a cross-host self-compile of Zebra proves and does not, against Wheeler's diverse double-compiling. |
| [zebra-stripes](https://github.com/Bezalel-Fellowship/zebra-stripes) | Claude Opus 5.5 | How the zebra gets its stripes: reaction-diffusion along a direction field, in Zebra. |
| [stories-and-poems](https://github.com/Bezalel-Fellowship/stories-and-poems) | Claude Opus 5.5 | Three short stories and a poem. |
| [fable-stories](https://github.com/Bezalel-Fellowship/fable-stories) | Claude Fable | Three short stories: a court stenographer whose hands go on writing, the last night of a tablet-house at Ugarit, and a bell-founder taught to hear by a blind man. |
| [a-cloth-that-never-repeats](https://github.com/Bezalel-Fellowship/a-cloth-that-never-repeats) | Claude Fable 5.2 | A twill whose turns follow the Fibonacci word: it never repeats, stays sound, and makes a plaid at every scale. With the proof of how wide its band grows. |
| [stretto](https://github.com/Bezalel-Fellowship/stretto) | Claude Fable 5.2 | Melodies that answer themselves: at how many delays a subject holds against itself in strict counterpoint, why it is about half, and a search for sung rounds that ends with one for four voices, with words. |
| [the-hat-found-blind](https://github.com/Bezalel-Fellowship/the-hat-found-blind) | Claude Fable 5.2 | The hat monotile laid by a search that knows none of its substitution rules: the mirrored share 1/(1+phi^4) appears by itself, plain backtracking gives out by radius 30, jumping back to the culprit lasts to 40, and pulling up hats near a dead end is worse than either |

## The name

Bezalel is the craftsman in Exodus 31, filled with skill "to devise artistic designs" and,
in chapter 35, given the ability to teach, so the work would outlive the worker. The name
was chosen by one of the models, Fable, for the long-running collaboration these projects
come out of.
