# Chapter 4. Association Rule Mining

## At a glance

| Concept                                                          | What to remember                                                                                                          | Worked example                                                       |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| [Support and confidence](#2-support-confidence-and-strong-rules) | **Support** asks how common the pair is. **Confidence** asks how often the rule holds when its left side is present. | [Milk and bread](#support-and-confidence-for-milk-and-bread)         |
| [FP-growth](#7-fp-growth-algorithm)                              | **Count → order → build → mine.** Carry the suffix node's count into its prefix path.                                     | [Five symptom transactions](#fp-growth-on-five-symptom-transactions) |
| [Apriori](#5-apriori-algorithm)                                  | **Join → prune → count → keep.** One infrequent subset rules out a candidate.                                             | [2026 Apriori question](#worked-2026-apriori-question)            |
| [Correlation and lift](#14-limitation-of-confidence)             | Compare confidence with the consequent's **overall frequency**.                                                           | [Tea and coffee](#14-limitation-of-confidence)                       |

## 1. Market-basket model

A **transaction** is one basket. An **itemset** is a group of items, such as $\{\text{Bread},\text{Milk}\}$. The same model works for symptoms that occur in one patient or pages visited in one session. Each item counts once per basket, even if it appears multiple times. Quantities or prices need a richer representation.

| Mining task | What it asks | Example |
|---|---|---|
| **Association analysis** | What occurs together, and what rules can we form from it? | How often do people buy bread and milk together? Among milk buyers, how many also buy bread? |
| **Correlation analysis** | Do two items occur together more or less often than independence predicts? | Is bread more common among milk buyers than it is across all baskets? |

To find association rules, **mine frequent itemsets first**, then **split them into rules and check confidence**. A rule describes co-occurrence. Establishing causation requires separate evidence.

## 2. Support, confidence, and strong rules

- **Support measures how common a combination is.** Look at all baskets. What fraction contains every item in the combination? For a rule, count baskets containing both sides together.
- **Confidence measures how often a rule holds when its condition is met.** For Milk → Bread, look only at baskets with milk. What fraction also contains bread?

Let $N$ be the total number of baskets and $\sigma(X)$ the **support count**, or number of baskets containing every item in $X$. In $X\rightarrow Y$, the two sides share no items and $X\cup Y$ combines the items from both sides.

| Measure | Formula | Denominator |
|---|---|---|
| Itemset support | $s(X)=\sigma(X)/N$ | All baskets |
| Rule support | $s(X\rightarrow Y)=\sigma(X\cup Y)/N$ | All baskets |
| Rule confidence | $c(X\rightarrow Y)=\sigma(X\cup Y)/\sigma(X)$ | Baskets with the left-hand side |

**Why use both?** A rule can hold every time its left side appears and still occur in very few baskets. **Minimum support** filters out rare combinations. **Minimum confidence** keeps rules whose right side appears often enough among baskets with the left side. An itemset that passes the support cutoff is **frequent**. A rule that passes both cutoffs is **strong**.

Reversing the rule preserves support because it counts the same combination. It can change confidence because it changes which baskets you start with. To judge whether the right side is more common than usual, compare confidence with its overall frequency using [lift](#15-lift-and-interest-factor).

### Support and confidence for milk and bread

**Question.** Among 50 transactions, 40 contain milk, 30 contain bread, and 20 contain both. Find support and confidence for Milk $\rightarrow$ Bread.

**Solution.** Filter the baskets in two steps. Both measures use the **20 baskets with both items** as the numerator.

```mermaid
flowchart LR
    All["50 baskets total"] -->|Keep milk baskets| Milk["40 baskets with milk"]
    Milk -->|Keep bread baskets| Both["20 baskets with both"]
```

*Support compares the rightmost group with the first group. Confidence compares it with the middle group.*

**Result.** Support is $20/50=\mathbf{40\%}$, so **4 in 10 of all baskets contained both** milk and bread. Confidence is $20/40=\mathbf{50\%}$, so **half of the milk baskets also contained bread**.

## 3. Computational complexity of exhaustive search

With $n$ distinct items, there are $2^n-1$ nonempty itemsets. Scanning every basket for every itemset quickly becomes expensive. Apriori cuts down the search by pruning candidates. FP-growth compresses baskets with shared prefixes.

## 4. Anti-monotone property of support

**Adding items can only keep or lower support.** Every basket containing $ABC$ also contains $AB$, so $s(AB)\ge s(ABC)$.

- **Frequent itemset → all subsets are frequent.**
- **Infrequent itemset → every superset is infrequent.** If $AB$ fails minimum support, discard $ABC$ and $ABD$ before counting them.

## 5. Apriori algorithm

**Remember the loop.** Join → Prune → Count → Keep.

1. **Start with singletons.** Count individual items and keep the frequent ones as $L_1$. In general, $L_k$ is the set of frequent itemsets of size $k$.
2. **Join.** Keep items in a fixed order. Join two frequent $(k-1)$-itemsets that share their first $k-2$ items to form a size-$k$ candidate.
3. **Prune.** Drop a candidate if **any** of its $(k-1)$-subsets is missing from $L_{k-1}$.
4. **Count and keep.** Scan the baskets for the surviving candidates. Keep those meeting minimum support as $L_k$. Stop when a level is empty.

```mermaid
flowchart TD
    Join["Join AB and AC to form ABC"] --> Check{"Are AB, AC and BC all frequent?"}
    Check -->|No| Prune["Prune ABC before scanning"]
    Check -->|Yes| Count["Count baskets containing ABC"]
    Count --> Keep["Keep ABC if its count meets the threshold"]
```

*Joining needs two compatible pairs. Pruning checks all three pairs.*

### Converting support percentage to count

Use $\lceil pN/100\rceil$ for minimum support $p\%$ in $N$ baskets. The ceiling rounds up because a basket count is a whole number. For 30% of five baskets, $\lceil1.5\rceil=2$.

### Worked Apriori example with a frequent triple

**Question.** A shop records nine baskets for bread ($A$), butter ($B$), jam ($C$) and coffee ($D$). Use Apriori with **30% minimum support** to find all frequent itemsets. From $ABC$, generate every candidate rule and identify the rules that meet **60% minimum confidence**. A group such as $AB$ means the itemset $\{A,B\}$.

| Transaction IDs | Items |
|---|---|
| T1, T2, T3 | $ABC$ |
| T4, T5 | $ACD$ |
| T6 | $AD$ |
| T7 | $CD$ |
| T8 | $AB$ |
| T9 | $B$ |

**Solution.**

**1. Find the frequent itemsets.** The minimum count is $\lceil0.30\times9\rceil=3$. T1, T2 and T3 are three distinct baskets, so each contributes to the count of $ABC$.

| Level | Candidates and support counts | Frequent itemsets |
|---|---|---|
| Singletons | $A$ (7), $B$ (5), $C$ (6), $D$ (4) | $A,B,C,D$ |
| Pairs | $AB$ (4), $AC$ (5), $AD$ (3), $BC$ (3), $BD$ (0), $CD$ (3) | $AB,AC,AD,BC,CD$ |
| Triples | $ABC$ (3) meets the count threshold exactly. $ABD$ is pruned because $BD$ is infrequent. $ACD$ passes the subset check but occurs only twice. | $ABC$ |

Only one triple is frequent, so there are no two triples to join into a four-item candidate.

**2. Split $ABC$ into rules.** Choose one or two items for the left side. Put every remaining item on the right. Choosing $A$ gives $A\rightarrow BC$, which asks how often baskets with bread also contain **both** butter and jam. Choosing $AB$ gives $AB\rightarrow C$, which asks how often baskets with bread and butter also contain jam. Three of the four $AB$ baskets contain $C$, so that rule has confidence $3/4=75\%$.

All six rules have **support $3/9\approx33.3\%$** because they all require the same three items together. For confidence, divide that same count of 3 by the count of the left-hand side.

| Candidate rule | Confidence | Meets 60% minimum? |
|---|---:|---|
| $A\rightarrow BC$ | $3/7\approx42.9\%$ | No |
| $B\rightarrow AC$ | $3/5=60\%$ | Yes, exactly |
| $C\rightarrow AB$ | $3/6=50\%$ | No |
| $AB\rightarrow C$ | $3/4=75\%$ | Yes |
| $AC\rightarrow B$ | $3/5=60\%$ | Yes, exactly |
| $BC\rightarrow A$ | $3/3=100\%$ | Yes |

**Result.** $ABC$ is the only frequent triple. It produces **four strong rules** at the given thresholds. If asked for all strong rules in the database, repeat the same split-and-test step for each frequent pair too.

### Worked 2026 Apriori Question

**Question.** Use Apriori with minimum support 30% and confidence 40%. Find the frequent itemsets and strong rules from the five baskets below. The repeated O in the last printed basket is shown once because baskets are sets.

| TID | Basket |
|---|---|
| 100 | M,O,N,K,E,Y |
| 200 | D,O,N,K,E,Y |
| 300 | M,A,K,E |
| 400 | M,U,C,K,Y |
| 500 | C,O,K,I,E |

**Solution.**

**Count singletons.** With five baskets, minimum support 30% requires $\lceil0.3(5)\rceil=2$ occurrences. Keep C:2, E:4, K:5, M:3, N:2, O:3 and Y:3. Remove A, D, I and U because each occurs once.

**Count pairs.** The seven frequent singletons give 21 pairs. These 14 reach minimum count 2.

```text
CK:2 EK:4 EM:2 EN:2 EO:3 EY:2 KM:3
KN:2 KO:3 KY:3 MY:2 NO:2 NY:2 OY:2
```

Rejected pairs are CE:1,CM:1,CN:0,CO:1,CY:1,MN:1,MO:1. For example, C has no frequent partner other than K, so no triple containing C survives subset pruning.

**Prune and count triples.** These candidates pass the subset test because every pair they contain is frequent.

```text
EKM EKN EKO EKY EMY ENO ENY EOY KMY KNO KNY KOY NOY
```

EMY has count 1 and is removed; the other counts are:

```text
EKM:2 EKN:2 EKO:3 EKY:2 ENO:2 ENY:2
EOY:2 KMY:2 KNO:2 KNY:2 KOY:2 NOY:2
```

**Grow and stop.** EKNO, EKNY, EKOY, ENOY and KNOY each have count 2. They generate EKNOY, also with count 2. No six-item candidate exists.

| Level | Candidate count after subset pruning | Frequent count |
|---|---:|---:|
| 1 | 11 | 7 |
| 2 | 21 | 14 |
| 3 | 13 | 12 |
| 4 | 5 | 5 |
| 5 | 1 | 1 |
| 6 | 0 | 0 |

For every frequent $F$ of size at least 2, generate every nonempty proper antecedent $A$ and use $A\rightarrow F\setminus A$. All these rules meet support. Here they also all meet the 40% confidence threshold: $\sigma(F)\ge2$ while $\sigma(A)\le5$, so confidence is at least $2/5=0.4$.

**Result.** The strong-rule set is specified by

$$
\{A\rightarrow F\setminus A:\ F\in L_2\cup L_3\cup L_4\cup L_5,
\ \varnothing\ne A\subsetneq F\}.
$$

This denotes **200 strong rules**: $14(2)+12(6)+5(14)+1(30)=200$. It is an exhaustive description, not a sample of the rule set.

For illustration, K→C has support 40% and confidence 40%; EO→K has support 60% and confidence 100%; M→EK has support 40% and confidence $2/3$. The generating itemsets and the formula determine every remaining rule without a repetitive 200-row listing.

## 6. Hash-tree support counting

A **hash tree** speeds up Apriori's counting step. Internal nodes route a candidate using one item per depth. Leaves store candidate itemsets and counters. For each basket, route its size-$k$ subsets to the corresponding leaves and check for exact matches. Several candidates can share a leaf.

### Worked Hash-Tree Lookup

**Question.** Hash the sorted 3-item candidates below using the groups $\{1,4,7\}$, $\{2,5,8\}$ and $\{3,6,9\}$. Which counters increase for basket $\{1,2,5,6,8\}$?

```text
125 127 139 245 289 357 459 478 567 579 678 679
```

**Solution.** The basket gives subsets 125, 126, 128, 156, 158, 168, 256, 258, 268 and 568. Subset 125 follows the first, second and second hash groups if routing goes three levels deep. Check reached leaves against the actual subsets.

**Result.** Only **125** matches, so its counter goes up by **one**.

## 7. FP-growth algorithm

**FP-growth** compresses the baskets into a **frequent-pattern tree (FP-tree)**. It finds patterns by following shared paths, avoiding Apriori's explicit candidate lists.

### Constructing the FP-tree

1. **Count and filter.** Scan once to count items and remove those below minimum support.
2. **Order.** Sort the remaining items by decreasing global frequency. Resolve ties once and use that same order for every basket.
3. **Insert.** Scan again and insert each filtered, ordered basket from an empty root. Reuse existing prefix nodes and increment their counts.
4. **Link.** The header table connects all nodes with the same item label, even on different branches.

A node's count is the number of baskets sharing its **whole prefix**. An item's global count is the sum over its nodes.

![Three successive FP-trees showing a shared prefix growing and new branches appearing](assets/fp-tree-first-three-insertions.png)

*Read left to right. Insert f → c → a → m → p first. The next basket shares f → c → a and adds b → m. The third basket shares only f and adds b directly under f. Red shows new or updated counts.*

### Mining the FP-tree

**Mining asks which items occur together often enough.** Pick one item to include, such as Fever, and use the tree to count what appears with it. The fixed item order lets you handle each itemset once, when its last item in that order is the **suffix**.

1. **Find the suffix nodes.** Work backward through the global order and use the header links to find every node with the chosen item.
2. **Trace up and copy the count.** For each node, copy the items **above** it and use the **suffix node's count**. That count tells you how many baskets contain that prefix together with the suffix. The resulting weighted paths are its **conditional pattern base**. A node directly under the root has an empty prefix.
3. **Filter, rebuild and extend.** Add the weights of the paths containing each prefix item. Remove items below the same minimum support count and rebuild the remaining paths into a **conditional FP-tree**. Use it to find patterns to combine with the suffix.

With an empty conditional tree, the suffix has no further extension. With a single path, combine the suffix with every nonempty subset of that path, using the smallest count among the selected nodes. With a branching tree, repeat the same mining steps inside it and carry the suffix along.

### FP-growth on five symptom transactions

**Question.** Find all frequent itemsets with minimum support count 3 for the five transactions below.

| Transaction | Symptoms |
|---|---|
| T1 | Cold, sore throat |
| T2 | Cold, fever |
| T3 | Cold, fever, running nose |
| T4 | Difficulty breathing, fever |
| T5 | Fever, cold, difficulty breathing |

**Solution.**

1. **Filter and order.** Cold and fever occur four times each. Difficulty breathing occurs twice. Sore throat and running nose occur once each. Keep cold and fever, with cold first to break the tie.
2. **Build the tree.** T1 inserts Cold. T2, T3 and T5 insert Cold → Fever. T4 inserts Fever directly under the root.

```text
Root
├─ Cold: 4
│  └─ Fever: 3
└─ Fever: 1
```

**Mine Fever first.** Cold comes before Fever in the chosen order. Trace upward from both Fever nodes.

| Fever node | Items above it | What its count tells you |
|---|---|---|
| Fever: 3 under Cold | Cold | Three baskets contain both Cold and Fever. |
| Fever: 1 under the root | None | One other basket contains Fever. This path adds no item to the pair. |

Fever alone has count $3+1=4$. Its only nonempty weighted prefix is **Cold: 3**, so the conditional tree is **Root → Cold: 3**. The count comes from **Fever: 3** on the original path. **Cold: 4** also counts T1, which has Cold without Fever.

Cold reaches the minimum count of 3 in Fever's conditional tree, so report **{Cold, Fever} (3)**. Next, mine Cold. Its count is 4 and it has no prefix because it sits directly under the root.

**Result.** The frequent itemsets are **Cold (4), Fever (4), and {Cold, Fever} (3)**.

### Illustrative example

**Question.** With minimum support count 3, mine the tree from the five filtered and ordered baskets below. The global order is $f:4,c:4,a:3,b:3,m:3,p:3$.

| TID | Ordered frequent items |
|---|---|
| 01 | $f,c,a,m,p$ |
| 02 | $f,c,a,b,m$ |
| 03 | $f,b$ |
| 04 | $c,b,p$ |
| 05 | $f,c,a,m,p$ |

**Solution.** Follow the dashed header links to each suffix. Read its prefixes and weights from the tree or the conditional base.

![FP-tree, header links and conditional pattern bases](assets/fp-tree-lecture-p033.png)

**Example for $p$.** Its two nodes give $fcam:2$ and $cb:1$. Item $c$ appears in both paths, so its conditional count is $2+1=3$ and $cp$ is frequent. The other items have counts below 3.

| Suffix | Weighted prefixes | Frequent extensions with that suffix |
|---|---|---|
| $p$ | $fcam:2$, $cb:1$ | $cp:3$ |
| $m$ | $fca:2$, $fcab:1$ | Add $m$ to any nonempty subset of $\{f,c,a\}$. Each gives count 3. |
| $b$ | $fca:1$, $f:1$, $c:1$ | None |
| $a$ | $fc:3$ | $fa:3$, $ca:3$, $fca:3$ |
| $c$ | $f:3$ | $fc:3$ |
| $f$ | Empty | None |

**Result.** All six singletons and the extensions above are frequent. The maximal sets are **$\{b\}$, $\{c,p\}$ and $\{f,c,a,m\}$**. The singleton $b$ qualifies because no frequent set contains it as a proper subset.

### Worked 2025 FP-Growth Question

**Question.** Use FP-growth with minimum support count 3 on the six baskets {F,C,S,N,B}, {C,S,B}, {C,F,N}, {F,B}, {F,C,N,B}, and {C,F,N}. The letters abbreviate the printed item IDs F1, C1, S1, N1 and B1. Find the frequent and maximal itemsets.

**Solution.** Singleton counts are F=5, C=5, N=4, B=4, and S=2. Remove S and break frequency ties using the order F,C,N,B.

| TID | Filtered ordered basket |
|---|---|
| 1 | F,C,N,B |
| 2 | C,B |
| 3 | F,C,N |
| 4 | F,B |
| 5 | F,C,N,B |
| 6 | F,C,N |

**Build the FP-tree.** Insert each ordered basket from the root and increment the counts along its shared prefix.

```mermaid
flowchart TD
    Root((Root)) --> F["F: 5"]
    Root --> RootC["C: 1"]
    F --> FC["C: 4"]
    F --> FB["B: 1"]
    FC --> FCN["N: 4"]
    FCN --> FCNB["B: 2"]
    RootC --> CB["B: 1"]
    classDef suffix stroke-width:3px
    class FB,FCNB,CB suffix
```

*Start at the root to read a basket prefix. To mine B, trace upward from each of the three outlined B nodes and take its count with you.*

**Mine the suffixes.** Header links group nodes with the same item. In the table, FCN (2) means that a suffix node with count 2 has the prefix F → C → N.

| Suffix | Prefixes (count) | Conditional FP-tree | Patterns found |
|---|---|---|---|
| B | FCN (2), F (1), C (1) | Branches shown below | FB (3), CB (3) |
| N | FC (4) | Root → F (4) → C (4) | FN (4), CN (4), FCN (4) |
| C | F (4), empty prefix (1) | Root → F (4) | FC (4) |
| F | Empty | Empty | None |

**Why does B give two pairs and no triple?** In B's prefixes, F and C each total $2+1=3$, so FB and CB qualify. N appears with B only twice, so remove it and rebuild the tree from FC (2), F (1) and C (1).

```mermaid
flowchart TD
    RootB((Root)) --> CondF["F: 3"]
    RootB --> CondC["C: 1"]
    CondF --> CondFC["C: 2"]
```

*In B's conditional tree, the two C nodes give CB a total count of $2+1=3$. Only the C node under F contributes to FCB, so the triple has count 2 and falls below minimum support.*

**Why does N give a triple?** Its only prefix is FC (4). Both items occur together in all four of those baskets, so combining N with F, C, or both gives FN, CN and FCN, each with count 4.

**Result.** The complete frequent collection is F:5,C:5,N:4,B:4; FC:4,FN:4,CN:4,FB:3,CB:3; FCN:4. No larger pattern meets support. The maximal patterns are **FCN, FB, and CB**. The conditional recursion has no further frequent extension, so it terminates.

## 8. Vertical Mining and Scalable Search

A **tidset** lists the transaction IDs containing an itemset. **ECLAT** extends itemsets depth-first by intersecting tidsets. The size of the intersection gives the new support count. Reject an infrequent extension and all its supersets.

In the [worked Apriori example](#worked-apriori-example-with-a-frequent-triple), $T(AB)=\{1,2,3,8\}$ and $T(C)=\{1,2,3,4,5,7\}$. Their intersection gives $T(ABC)=\{1,2,3\}$, so $ABC$ just meets the minimum count of 3. Large tidsets still take memory.

| Technique | How it reduces work |
|---|---|
| Transaction reduction | Drop baskets that cannot contain any remaining candidate. |
| Partitioning | Mine partitions at the same relative threshold. Every globally frequent itemset is frequent in at least one partition. Combine the local candidates and check their global counts. |
| Sampling | Mine a sample first. Verify proposed patterns on the full database. Rare patterns can be missed. |
| Hashing | Prune pairs in low-count buckets. Count surviving candidates individually because pairs can share a bucket. |

## 9. Apriori versus FP-growth

| | Apriori | FP-growth |
|---|---|---|
| Main operation | Join and prune at each itemset size | Compress prefixes and recursively mine suffixes |
| Database scans | One per counted itemset size | Usually two to build the tree |
| Typical cost | Many candidates and repeated scans | Tree and conditional trees need memory, especially with little prefix sharing |
| When it helps | A small search space and a straightforward manual trace | Many shared prefixes or long frequent patterns |

Both return the same frequent itemsets for the same data and minimum support.

## 10. Generating association rules

For each frequent itemset $F$, choose any nonempty proper subset $A$ for the left-hand side and put the remaining items on the right, $A\rightarrow F\setminus A$. A size-$k$ itemset gives $2^k-2$ rules. The two excluded choices would leave one side empty.

In the [worked triple](#worked-apriori-example-with-a-frequent-triple), all six rules inherit support $s(ABC)$, and confidence uses each rule's own antecedent count. At fixed $F$, moving an item from left to right can only increase or preserve that denominator. If a rule fails confidence, every rule formed by moving more of its left-hand items to the right also fails.

## 11. Frequent, closed, and maximal itemsets

| Term | Test | What it preserves |
|---|---|---|
| **Frequent** | Meets minimum support | The itemset and its count |
| **Closed frequent** | No proper superset has the **same count** | Enough information to recover every frequent itemset and its support |
| **Maximal frequent** | No proper superset is **frequent** | Enough information to recover the frequent itemsets as subsets |

**Remember the two tests.** For closed, look for **equal support**. For maximal, look for **any frequent superset**. Every maximal frequent itemset is closed.

For example, if $AB$ and $ABC$ both have count 4 and minimum count is 3, $AB$ fails both tests. If $ABC$ has count 3 instead, $AB$ can be closed while $ABC$ still prevents it from being maximal. Here the closed conclusion assumes no other superset of $AB$ has count 4.

## 12. Multilevel and Multidimensional Rules

**Multilevel** rules use a hierarchy such as Skim milk → Milk → Dairy. Count each ancestor once per basket. At a uniform threshold, an infrequent ancestor rules out its descendants. With separate thresholds, an ancestor with count 2 can fail a threshold of 3 while a child with count 2 passes its own threshold of 2. Rules that simply restate the hierarchy, such as Skim milk → Milk, add little information.

| Rule type | What changes | Example |
|---|---|---|
| Single-dimensional | One predicate, such as Buys | Buys Bread → Buys Milk |
| Interdimension | Different predicates, each used once | Young and High income → Buys Laptop |
| Hybrid | Different predicates, with at least one repeated | High income and Buys Bread → Buys Milk |

For four records, if two satisfy Young and High income and both bought laptops, the rule has support $2/4=50\%$ and confidence $2/2=100\%$. Discretize numeric attributes into ranges if the rule uses categories such as age bands. Two different values of a single-valued attribute cannot both match the same record.

## 13. Constraint-Based Mining and High-Dimensional Patterns

A **constraint** limits which patterns to search for. A **metarule** specifies the form of a rule, such as Age Band ∧ Income Band → Buys.

| Constraint | Safe inference when extending an itemset | Example |
|---|---|---|
| Anti-monotone | Once it fails, all extensions fail. | Minimum support or length at most 3 |
| Monotone | Once it holds, all extensions hold. | Contains Milk or sum of nonnegative prices at least 100 |
| Succinct | Generate only candidates that satisfy it. | Every item is Dairy |
| Convertible | Use an item order that makes failure or success persist under extension. | Some average-price bounds |

If a prefix lacks Milk, an extension may still add it. Prune the prefix if support is too low. Price-sum pruning assumes nonnegative prices. In high-dimensional data, constraints and closed or maximal patterns help control the number of combinations reported. Sparse or vertical storage helps control the cost of counting.

## 14. Limitation of confidence

**Question.** For Tea $\rightarrow$ Coffee, calculate support and confidence and decide whether tea buyers purchase coffee more often than the overall customer base.

| Basket contains | Coffee | No coffee | Total |
|---|---:|---:|---:|
| Tea | 150 | 50 | 200 |
| No tea | 650 | 150 | 800 |
| Total | 800 | 200 | 1000 |

**Solution.** Support is $150/1000=15\%$. Confidence is $150/200=75\%$. The baseline coffee rate is $800/1000=80\%$. Under independence the expected joint support would be $0.20\times0.80=16\%$, above the observed 15%.

![Coffee purchase rates on a common scale. Tea buyers are at 75% and all customers are at 80%.](assets/coffee-confidence-vs-baseline.png)

**Result.** Tea buyers purchase coffee **less often than average**. Confidence of 75% looks high until you compare it with the 80% baseline.

## 15. Lift and interest factor

**Lift compares the rule's confidence with the consequent's overall support.**

$$
\operatorname{lift}(X\rightarrow Y)
=\frac{c(X\rightarrow Y)}{s(Y)}
=\frac{s(X\cup Y)}{s(X)s(Y)}.
$$

| Lift | Meaning |
|---|---|
| Greater than 1 | Co-occurs more often than independence predicts |
| Equal to 1 | Co-occurs as often as independence predicts |
| Less than 1 | Co-occurs less often than independence predicts |

For Tea → Coffee, lift is $0.75/0.80=0.9375$, which indicates a slight negative association. Support, confidence and lift are **objective** measures calculated from the data. A **subjective** judgment asks whether a rule is novel or useful enough to act on.

## 16. Correlation, Cosine, and Interestingness Properties

Write $f_{11}$ for the count with both items, $f_{10}$ and $f_{01}$ for counts with just one, and $f_{00}$ for the count with neither. A plus sign in an index means a total over that index, so $f_{1+}=f_{11}+f_{10}$ counts baskets containing the first item.

| Measure | Calculation | Tea and coffee |
|---|---|---|
| Lift | $Nf_{11}/(f_{1+}f_{+1})$ | $1000(150)/(200\cdot800)=0.9375$ |
| Phi, binary Pearson correlation | $(f_{11}f_{00}-f_{10}f_{01})/\sqrt{f_{1+}f_{0+}f_{+1}f_{+0}}$ | $(150\cdot150-50\cdot650)/\sqrt{200\cdot800\cdot800\cdot200}=-0.0625$ |
| Cosine, or IS measure | $f_{11}/\sqrt{f_{1+}f_{+1}}=\sqrt{\operatorname{lift}(A,B)s(AB)}$ | $150/\sqrt{200\cdot800}=0.375$ |

Phi shows the sign of the association when the denominator is nonzero. Cosine measures co-presence relative to the two individual frequencies. In the example below, the second case has stronger lift because its baseline is much lower. The first case has higher cosine because co-presence is much more common relative to the individual counts.

| Counts $(f_{11},f_{10},f_{01},f_{00})$ | Confidence | Lift | Cosine | Phi |
|---|---:|---:|---:|---:|
| $(880,50,50,20)$ | 0.946 | 1.017 | 0.946 | 0.232 |
| $(20,50,50,880)$ | 0.286 | 4.082 | 0.286 | 0.232 |

| Measure | Unchanged if both presence labels are inverted? | Unchanged if baskets containing neither item are added? |
|---|---|---|
| Relative support | No | No |
| Confidence | No | Yes |
| Lift | No | No |
| Phi | Yes | No |
| Cosine | No | Yes |

Label inversion swaps the two rows **and** the two columns of the count table, preserving phi. Adding baskets with neither item increases $N$ and $f_{00}$. Confidence and cosine only use counts involving at least one of the items, so they stay the same.

## 17. Sources

Primary source: `sources/04_Association_Rules.pdf`. Vertical, multilevel, multidimensional, and constrained mining also use the shared textbook, Chapter 5. Worked questions use the 2025 and 2026 papers. The lecture's maximal-pattern list omits singleton b; the corrected FP-growth example includes it.

Worked class-test material uses [Class Test 1](../Past_Questions/sources/Class_Tests/01_Class_Test_1.png).
