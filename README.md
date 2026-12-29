# Feynman

A Codex skill for practicing explanations. You teach a curious beginner. The coach asks one question at a time, helps repair a gap, and changes the example to see if your reasoning holds.

## Try it

Ask Codex to install the skill from [skills/feynman](https://github.com/sarvarbekyusupov/feynman/tree/main/skills/feynman) using `$skill-installer`. Start a new session after installation.

```text
$feynman Talab elastikligini o‘zbekcha tushuntirib beraman.
$feynman I think a cache always makes reads faster. Test my reasoning.
$feynman Проверь моё объяснение инфляции только по приложенному конспекту.
```

**Learner** — “A queue is fair because the first person in is the first out.”

**Coach** — “If two cashiers serve one line, who gets to finish first?”

The learner now has to distinguish service order from completion order. The coach waits for their answer.

## What you get

A session ends with specific feedback and a review prompt you can paste into a later chat. If all four areas were observed, the coach scores accuracy (30), reasoning (30), clarity (20), and transfer (20). Say “skip scoring” for feedback alone. The weights are a design choice. A high score today cannot establish long-term retention.

## Why these choices

| Evidence | Coaching decision |
| --- | --- |
| [Kansas State University’s Feynman guide](https://www.k-state.edu/aac/success-tools/collection/Feynman_Technique.pdf) describes the four steps. | Choose a topic, teach, revisit gaps, simplify. |
| [Bisra et al. (2018)](https://eric.ed.gov/?id=EJ1186664) synthesized 64 studies on prompted self-explanation. | Ask learners to connect a claim to its underlying reason. |
| [Koh et al. (2018)](https://eric.ed.gov/?id=EJ1265499) found better one-week comprehension after teaching from memory or retrieval practice than after teaching from notes in their experiment. | Let the learner try before offering a model explanation. |
| [Yang et al. (2021)](https://pubmed.ncbi.nlm.nih.gov/33683913/) reviewed 222 classroom studies. Outcomes varied with factors including feedback. | Check the answer and give targeted correction. |
| [Karpicke & Bauernschmidt (2011)](https://pubmed.ncbi.nlm.nih.gov/21574747/) found benefits from spacing retrieval with no clear winner among the relative schedules tested. | Suggest flexible review intervals. |
| [Lachner et al. (2022)](https://link.springer.com/article/10.1007/s10648-021-09643-4) discuss mixed replication results for explaining to an absent audience. | Check understanding on a new case before drawing conclusions. |

These studies inform individual choices. The combined AI coaching protocol and its score have not been experimentally validated.

[Explore all four agent skills · Barcha skilllar](https://github.com/sarvarbekyusupov/agent-skills)
