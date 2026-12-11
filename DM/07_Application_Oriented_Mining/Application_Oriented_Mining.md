# Chapter 7. Application-Oriented Mining

The data tells you what to preserve. A document can become a term vector. A series of readings needs its timestamps. A customer's sequence needs the order of events.

## At a glance

| Topic | What to remember | Worked example |
|---|---|---|
| [Text mining](#2-text-mining) | Clean the documents, build features, mine patterns and evaluate. | [Text mining short answer](#worked-2025-text-mining-question) |
| [Text features](#attribute-generation-and-selection) | Generate columns from terms or phrases, then decide which columns to keep. | [Bag of words](#bag-of-words-representation) · [TF-IDF](#tf-idf-and-cosine-similarity) |
| [Time series](#4-time-series-mining) | Preserve time order and test on future observations. | [Moving-average forecast](#a-complete-moving-average-forecast) |
| [Sequence mining](#5-sequential-patterns-and-association-rules) | Count histories with the events in the right order. | [Sequence support](#worked-2025-sequential-pattern-question) |
| [Stream mining](#6-stream-mining) | Update a small amount of state as records arrive. | [Sliding window update](#sliding-window-example) |

## 1. A Common Framework for Specialized Data

| Task | What you look for |
|---|---|
| Classification or clustering | Known labels to predict, or unknown groups to discover |
| Association or sequence mining | Items in the same basket, or events recurring in the same order |
| Forecasting or outlier detection | Future values, or departures from expected behavior |

Choose a representation that keeps the information your task needs. DNA alignment uses ordered symbols. A document classifier can often start with term counts.

## 2. Text Mining

**Text mining** extracts useful patterns and knowledge from unstructured or partly structured text. Information retrieval finds documents relevant to a query; text classification assigns predefined categories; text clustering groups similar documents without predefined labels.

Information extraction identifies entities, attributes, or relationships, such as a product name and a reported defect.

![Text-mining pipeline from text through preprocessing, attribute generation, selection, pattern discovery and evaluation](assets/text-mining-pipeline.png)

*Follow the arrows from the lower left. Evaluation can send you back to an earlier stage when the representation or result needs improvement.*

### Preparing Documents

1. **Clean.** Choose the document unit and remove irrelevant markup or duplicate records.
2. **Tokenize.** Split text into terms. Decide whether numbers, punctuation or multiword phrases matter.
3. **Normalize.** Lowercase when case adds little. A stemmer cuts words toward a root. A lemmatizer uses a dictionary form, such as *running* → *run*.
4. **Keep meaningful words.** Common words can be dropped, but keep *not* if it changes sentiment. Learn the vocabulary on training documents and reuse it at prediction time.

When counts miss context, **part-of-speech tagging** labels grammatical roles, **parsing** identifies relationships, and **word-sense disambiguation** distinguishes meanings such as *river bank* and *bank loan*.

### Attribute generation and selection

| Stage | What you do | Example in review mining |
|---|---|---|
| **Generate** | Turn tokens, phrases or other measurements into columns. | Create a feature for *late delivery* and fill it with presence, counts or TF-IDF weights. |
| **Select** | Choose which columns to keep. | Keep features with useful class information and remove ones that add noise. |

A **filter** ranks features before training. A **wrapper** fits a model on candidate subsets and compares validation scores. A rare term can still be useful, so check its value on held-out data.

### Bag-of-Words Representation

**Question.** The 2026 paper asks for a short note on bag of words. Explain the idea with three short documents and show one limitation.

**Solution.** Pick a fixed vocabulary. Make one row per document and one column per term. Count how many times each term appears.

| Document | Text | Bread | Butter | Milk |
|---|---|---:|---:|---:|
| D1 | milk bread bread | 2 | 0 | 1 |
| D2 | milk butter | 0 | 1 | 1 |
| D3 | bread butter | 1 | 1 | 0 |

**Result.** D1 becomes $(2,0,1)$ in the column order Bread, Butter, Milk. The matrix is simple and usually sparse. It keeps counts and loses word order, so *dog bites man* and *man bites dog* give identical unigram vectors. Bigrams preserve some local order.

### TF-IDF and Cosine Similarity

**Term frequency (TF)** measures how strongly a term occurs within a document. **Inverse document frequency (IDF)** reduces the weight of terms occurring in many documents. One explicit convention is

$$
TF(t,d)=\operatorname{count}(t,d),\qquad
IDF(t)=\ln\frac{N}{df(t)},\qquad
w_{t,d}=TF(t,d)IDF(t),
$$

where $N$ is the number of training documents and $df(t)$ counts training documents containing term $t$. Other implementations smooth IDF or normalize TF; numerical answers must state their convention.

**Question.** Using the three documents above, find their TF-IDF vectors with raw term counts and $IDF=\ln(N/df)$.

**Solution.** Bread occurs twice in D1, so its TF there is 2. It appears in two documents, D1 and D3, so its IDF is $\ln(3/2)\approx0.4055$. Its weight in D1 is $2\ln(3/2)\approx0.811$. Butter and milk also appear in two documents, so they get the same IDF.

**Result.** In Bread, Butter, Milk order, the vectors are $(0.811,0,0.4055)$, $(0,0.4055,0.4055)$ and $(0.4055,0.4055,0)$. A term that appears in every document would have IDF $\ln(3/3)=0$ under this convention.

For nonzero vectors $x,y$, cosine similarity is

$$
\operatorname{cos}(x,y)=\frac{x\cdot y}{\|x\|_2\|y\|_2}.
$$

Using the count vectors gives $\operatorname{cos}(D1,D2)=1/\sqrt{10}=0.316228$ and $\operatorname{cos}(D1,D3)=2/\sqrt{10}=0.632456$. D1 shares its dominant term with D3. Here TF-IDF gives the same cosines because every coordinate receives the same IDF multiplier. In general, IDF changes the direction of vectors and therefore their similarities.

Zero vectors require a declared policy because their cosine is undefined. They may arise when a document contains no vocabulary terms after preprocessing.

### Applying the Earlier Algorithms

| Goal | Method | How to check it |
|---|---|---|
| Label new messages | Train a classifier on labeled documents. Multinomial Naive Bayes counts repeated terms as repeated evidence. | Test on held-out labels. |
| Group similar documents | Cluster term vectors, for example by cosine similarity. | Check whether groups have a coherent topic. |
| Retrieve relevant documents | Rank by similarity to the query. | Use relevance judgments to measure precision or recall at a cutoff. |
| Find co-occurring terms | Mine frequent term sets. | Check whether a pattern reflects a meaningful relation or common boilerplate. |

Fit vocabulary and term weights on training data. Keep near-duplicate documents in the same split to avoid an overly easy test.

### Grouping documents by cosine similarity

**Question.** The documents D1, D2 and D3 have count vectors $(2,0,1)$, $(0,1,1)$ and $(1,1,0)$ in the vocabulary order bread, butter, milk. Initialize two centers with D1 and D2. Assign documents by cosine similarity and find the new center directions.

**Solution.** Normalize nonzero document vectors to unit length. D1 and D2 each match their own starting center with cosine 1. D3 has cosine $2/\sqrt{10}\approx0.632$ with D1 and $1/2=0.5$ with D2, so D3 joins D1. Add the two unit vectors in the first group and normalize their sum. The second center stays in the direction of D2.

**Result.** After one pass the groups are $\{D1,D3\}$ and $\{D2\}$. Their center directions are approximately $(0.886,0.391,0.248)$ and $(0,0.707,0.707)$. This normalized cosine variant is called **spherical k-means**. It groups by term proportions, so two documents with the same proportions can be close even if their lengths differ.

### Worked 2025 text-mining question

**Question.** Write a short note on text mining.

**Solution.** Text mining turns documents into features so a method can extract patterns or make predictions. For customer reviews, clean and tokenize the text, generate term or phrase features, keep informative columns, and train a classifier. As a final check, test it on reviews it has never seen.

**Result.** The same pipeline can label reviews by sentiment, group them by topic, or extract recurring complaints. The task determines what features to keep and how to check the result.

## 3. Biological Data Mining

Biological databases can record sequences, expression measurements, structures, interactions and annotations. The representation determines what the analysis can compare.

| Representation | What it records | What you can compare |
|---|---|---|
| DNA or protein sequence | An ordered string of bases (A, C, G, T for DNA) or amino acids | Positions, conserved regions and sequence similarity |
| Gene-expression matrix | Specimens as rows and measured genes as columns | Expression profiles across specimens |

Typical tasks include finding conserved sequences, recognizing sequence families, discovering expression-based groups, identifying interaction patterns, and detecting unusual profiles. Sequence similarity can suggest a relationship, but interpreting biological function requires supporting domain evidence.

### Preparing Biological Measurements

- **Check the measurements.** Inspect missing values and measurement quality. Match identifiers and record where samples came from.
- **Choose a scale.** Expression measurements may need transformation or normalization before comparing distances.
- **Check batch effects.** A batch effect is a systematic difference associated with how measurements were made, such as which laboratory or run produced them.

Feature selection is important when there are far more measured genes than samples. Fit selection, scaling, and learned corrections within the training process.

Related specimens or repeated measurements should not be split in a way that leaks specimen-specific information into evaluation. Preserve annotations so that a statistical pattern can be interpreted after discovery.

### Sequence Alignment

**Sequence alignment** inserts gaps to compare ordered symbols. A global alignment compares complete sequences; a local alignment seeks a well-matching region. An alignment score depends on the declared match, mismatch, and gap costs.

For a basic global alignment, let sequences be $X=x_1\ldots x_m$ and $Y=y_1\ldots y_n$. Let $D(i,j)$ be the best score for aligning their first $i$ and $j$ symbols. Use match score +1, mismatch score -1, and gap score -1.

**Inputs:** two sequences and scoring rules. **Output:** an optimal score and an alignment under those rules. Maintain a score table and traceback choices.

1. Initialize $D(0,0)=0$, $D(i,0)=-i$, and $D(0,j)=-j$.
2. Fill the table row by row using

$$
D(i,j)=\max\left\{
D(i-1,j-1)+s(x_i,y_j),\quad
D(i-1,j)-1,\quad D(i,j-1)-1
\right\}.
$$

3. Start traceback at $D(m,n)$. A diagonal step aligns two symbols; an upward or leftward step aligns a symbol with a gap.
4. Stop at $D(0,0)$ and reverse the traceback output. Ties can produce multiple optimal alignments.

For $X=AC$ and $Y=AGC$:

| Prefix of X / prefix of Y | Empty | A | AG | AGC |
|---|---:|---:|---:|---:|
| Empty | 0 | -1 | -2 | -3 |
| A | -1 | 1 | 0 | -1 |
| AC | -2 | 0 | 0 | 1 |

The final score is 1. Traceback gives

```text
A - C
A G C
```

There are two matches and one gap: $1-1+1=1$. The algorithm considers competing alignments instead of greedily aligning each symbol to the next identical symbol. A full table takes $O(mn)$ time and space.

Score-only memory can be reduced; complete traceback then needs additional care. Local alignment changes the recurrence to permit a restart at zero and traces back from a maximum-scoring cell.

### Motifs, Classification, and Clustering

A **motif** is a recurring sequence pattern that may be biologically meaningful. For the exact motif `AC`, sequences `ACGT`, `TACG`, and `TTTT` give sequence support $2/3$. Count whether a sequence contains the motif; multiple occurrences inside one sequence do not increase sequence-level support.

Exact substring mining is only a starting point. Real motifs can allow substitutions or variable spacing, so their scoring and significance must reflect the biological question. An amino-acid pattern cannot be treated as an unordered itemset when position matters.

Expression vectors can support classification of known sample categories or clustering of unknown groups. Gene clustering groups genes with similar profiles across specimens, whereas sample clustering groups specimens across selected genes.

The orientation of the matrix therefore determines the meaning of a cluster. A cluster is a statistical grouping, not automatically a validated biological category.

## 4. Time-Series Mining

A **time series** is an ordered sequence of values associated with times. Examples include daily sales, hourly temperatures, and sensor readings. Its observations may depend on earlier observations; shuffling the sequence can erase the pattern or leak future information.

Core tasks include forecasting future values, finding similar subsequences, identifying recurring shapes or motifs, discovering change points, and detecting anomalous events. Distinguish these tasks before choosing features and evaluation.

### Components and Preparation

| Component | Meaning | Example |
|---|---|---|
| Trend | Long-term movement | Sales rise over several years |
| Seasonality | Repetition with a known calendar or sampling period | A weekly shopping pattern |
| Cycle | Fluctuation without a fixed seasonal period | A business expansion and contraction |
| Irregular component | Remaining variation | An isolated disruption or measurement noise |

An additive representation is $y_t=T_t+S_t+R_t$, with trend $T_t$, seasonality $S_t$, and residual $R_t$. A multiplicative representation is useful for positive data when the seasonal amplitude grows with the level. These are modeling assumptions, not mandatory properties of every series.

Check timestamp order, sampling frequency, missing intervals, duplicates, units, and changes in measurement. Distinguish an absent observation from a true zero.

Smoothing can reveal broad structure but can also hide short anomalies. Differencing, $\Delta y_t=y_t-y_{t-1}$, removes a level and can reduce some trends; it changes the meaning of the variable being modeled.

Window features can include recent values, moving averages, and calendar indicators. A feature used to predict time $t+1$ must be available at prediction time. A centered moving average uses future observations and is unsuitable as an online forecasting feature unless those observations are actually available.

### A Complete Moving-Average Forecast

For a window of length $w$, forecast the next value by the mean of the last $w$ observed values:

$$
\hat y_{t+1}=\frac1w\sum_{j=0}^{w-1}y_{t-j}.
$$

**Inputs:** ordered observations, window length, and forecast horizon. **Output:** successive forecasts. Maintain the most recent window; produce a forecast, reveal the next actual observation, update the window, and continue until the test interval ends.

**Question.** The starting observations are 100, 120 and 110. Use a moving average of width 3 to forecast the next two observations one at a time. Their actual values are 130 and 125, revealed only after their respective forecasts. Compute the forecast errors, MAE and RMSE.

**Solution.** Average the three values known at each step. Once 130 is revealed, remove the oldest observation and include 130.

| Forecast step | Available window | Forecast | Actual | Actual minus forecast |
|---|---|---:|---:|---:|
| First | 100, 120, 110 | 110 | 130 | 20 |
| Second, after observing 130 | 120, 110, 130 | 120 | 125 | 5 |

**Result.** The forecasts are **110** and **120**. The errors give $MAE=(20+5)/2=12.5$ and $RMSE=\sqrt{(400+25)/2}\approx14.5774$.

- **Rolling one-step evaluation.** Reveal the first actual observation (130) before forecasting the second.
- **Two-step forecast at a fixed cutoff.** Make both forecasts using only information available at the original cutoff. The actual 130 is still unknown.

A running sum permits $O(1)$ update work per observation with a fixed window. A moving average is interpretable but lags changing levels and does not automatically model seasonality. Compare forecasts against an appropriate baseline, such as predicting the most recent observation or the same seasonal position.

### Similarity and Temporal Anomalies

Euclidean distance compares aligned time positions and is sensitive to scale and timing shifts.

Normalize only when amplitude is irrelevant to the question. **Dynamic time warping (DTW)** permits constrained nonlinear alignment between positions; it can match similar shapes occurring at different speeds. Excessive warping can align unrelated events, so the permitted path and window matter.

A point unusual relative to the whole series is a global anomaly. A value normal in one season but unusual in another is contextual. A sustained unusual run may be a collective anomaly. This connects temporal mining to the outlier distinctions in Chapter 6.

Use chronological holdouts or rolling-origin evaluation. Fit transformations and select parameters using the available past, and keep the final future interval untouched until evaluation. Random row splits generally overstate performance when adjacent or future-dependent observations cross the split.

### Worked 2026 time-series question

**Question.** Write a short note on mining time-series data.

**Solution.** Time-series mining analyzes values in time order, such as daily sales. Check timestamps and missing intervals, then look for trend, seasonal patterns, or unusual changes. Use a method that suits the question, such as a moving average for a forecast or a seasonal baseline to spot anomalies.

**Result.** A useful forecast uses observations available at prediction time and is tested on a later period. The same sales value can be ordinary during a festival and unusual on another day.

## 5. Sequential Patterns and Association Rules

**Sequence mining finds repeated events in order.** An association rule can describe bread and milk in the same basket. A sequence pattern can describe a phone purchase followed later by a case purchase.

### Worked 2025 sequential-pattern question

**Question.** Write a short note on sequential pattern mining. Illustrate with the four histories below using minimum support count 2.

| History | Events in order |
|---|---|
| S1 | Phone → Case → Charger |
| S2 | Phone → Charger |
| S3 | Case → Charger |
| S4 | Phone → Case |

**Solution.**

1. **Count single events.** Phone, Case and Charger each occur in three histories.
2. **Count longer patterns.** Preserve order and count each history once. Phone → Charger appears in S1 and S2. The Case in S1 can be skipped because this example permits gaps.
3. **Prune and repeat.** A longer pattern can survive only if its shorter subsequences are frequent. Phone → Case → Charger passes that test, but occurs only in S1.

**Result.** The frequent pairs are **Phone → Case**, **Phone → Charger** and **Case → Charger**, each with count 2. No triple meets the threshold. Reversing a pair changes the pattern.

Ordinary subsequence support permits gaps. A maximum-gap rule may change the answer and the pruning rule. Some algorithms allow an event to contain several simultaneous items or mine projected suffixes to avoid generating every candidate.

## 6. Stream Mining

**A stream keeps arriving.** Process each new record as it comes and retain a summary or a window. A sensor dashboard might need a fresh average after every reading.

| Need | What you keep |
|---|---|
| Summary since a fixed start | **Landmark window.** Update a count and sum from that start onward. |
| Most recent behavior | **Sliding window.** Drop the oldest records as new ones arrive. |
| Recent records with some history | **Damped window.** Gradually reduce the weight of older records. |

### Sliding window example

**Question.** A sensor window holds 10, 12 and 14. The next reading is 20. Find the new mean for a window of three readings.

**Solution.**

~~~text
[10, 12, 14]  →  drop 10, add 20  →  [12, 14, 20]
  sum = 36                            sum = 46
~~~

Keep a running sum. The update is $36-10+20=46$.

**Result.** The new mean is $46/3\approx15.33$. The update uses one subtraction and one addition, regardless of the fixed window size.

Short windows react quickly but fluctuate more. Long windows smooth fluctuations but respond slowly. **Concept drift** means the usual pattern changes over time, such as a sensor baseline shifting after equipment replacement.

## 7. Sources

- [Text Mining lecture](sources/07_Text_Mining.pdf)
- [Mining Stream, Time-Series, and Sequence Data](sources/08_Stream_Time_Series_and_Sequence_Data.pdf), supplemented by the shared textbook for background
- [Assignment 26](../Assignment_26/Assignment_26.pdf) for the application topics
- The shared textbook's Chapter 10 extends the text-mining overview.
