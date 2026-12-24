---
name: card-sort-analysis
description: Analyzes card sort and tree test results exported from Optimal Workshop (OptimalSort, Treejack), Maze, UXtweak or a spreadsheet, building similarity matrices, dendrograms from hierarchical clustering, category agreement for open, closed and hybrid sorts, and tree test success, directness, first click, time and path analysis, then turns them into information architecture recommendations. Use when a user asks to analyze a card sort, read a similarity matrix, cluster cards, analyze tree test results, find where users got lost in navigation, or propose a new site menu from research data.
---

# Card Sort Analysis

Turn card sort and tree test exports into clear findings about how people group and find content.

## When to use
- Open, closed or hybrid card sort results need analysis.
- Tree test results need task-by-task diagnosis.
- Proposing or validating a navigation structure.

## When not to use
- Fewer than a handful of participants. Report observations, not statistics.
- Usability issues unrelated to structure (visual design, content quality). Use usability testing.

## Before you start
1. Study type, number of participants, how they were recruited, and whether all completed.
2. The raw export (CSV or Excel) with one row per participant-card-category placement, or per tree test task attempt with paths.
3. The research questions and the current navigation.
4. Exports may include participant emails or IDs. Remove or pseudonymize before analysis and keep files local.

## Workflow: card sort
1. Clean: drop abandoned and low-effort sessions (for example, all cards in one group or finished in seconds). State the rule and count removed.
2. For open sorts, standardize category names: map synonyms ("Billing", "Payments & billing") to one label, and keep the mapping table.
3. Similarity matrix: for each card pair, the percent of participants who placed them in the same group.

```python
import pandas as pd, itertools, numpy as np
df = pd.read_csv("sorts.csv")        # participant, card, category
cards = sorted(df.card.unique())
idx = {c: i for i, c in enumerate(cards)}
m = np.zeros((len(cards), len(cards)))
n = df.participant.nunique()
for _, g in df.groupby("participant"):
    for _, grp in g.groupby("category"):
        for a, b in itertools.combinations(grp.card, 2):
            m[idx[a], idx[b]] += 1; m[idx[b], idx[a]] += 1
sim = pd.DataFrame(m / n * 100, index=cards, columns=cards)
```
4. Cluster: hierarchical clustering on distance = 100 - similarity, average linkage, and a dendrogram (`scipy.cluster.hierarchy.linkage` and `dendrogram` on a condensed distance matrix from `scipy.spatial.distance.squareform`). Read clusters at a few cut heights; there is no single right cut.
5. Closed or hybrid sorts: a card-by-category placement table with percent agreement. Flag cards with no category above about half, which suggests unclear labels or content that fits in several places.
6. Note cards that split evenly between groups; they often need cross-links or relabeling.

## Workflow: tree test
1. Per task: success rate (direct and indirect), directness (no backtracking), time on task, and the share who chose each final destination.
2. First click: where participants clicked first. A wrong first click predicts failure; look at it before path detail.
3. Paths: aggregate the most common paths. Find where people turned wrong and which label drew them.
4. Report confidence intervals for success rates when the sample is small, for example Wilson or adjusted-Wald intervals.
5. Compare to a baseline tree if one was tested.

## Checks / Common mistakes
- Similarity is not a navigation. Clusters show mental models; labels and depth still need design judgment.
- Open sort category names are participants' words; quote them, but do not copy them blindly as menu labels.
- Do not over-read small differences in percent between card pairs.
- Tree tests show findability in text only; visual design and search are not tested.
- Report sample size next to every percentage.

## Output
- Similarity matrix (CSV) and dendrogram image.
- Card placement or agreement table, with ambiguous cards flagged.
- Tree test task table: success, directness, time, first-click accuracy, top wrong destinations.
- Findings and an IA recommendation with the evidence for each change.
