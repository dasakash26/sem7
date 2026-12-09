# Data Mining Semester Materials Preparation Plan

Prepare the full-semester materials for IT/PE/B/T/412A in the existing seven-chapter structure. The deliverables are revised chapter notes with checked visuals and worked examples, an updated syllabus and source map, an exam question bank built from the current index, and a compact revision sheet. Do the checks below before handing over the materials as a set.

Use [Assignment 26](../Assignment_26/Assignment_26.pdf) as the primary guide to likely question topics and styles, based on the student's expectation that the exam will lean heavily on it. The syllabus defines full coverage. Use the two past papers to check format and see where their questions overlap with the assignment.

## 1. Reconcile the sources and map coverage

- Map every Assignment 26 prompt and named topic to the relevant chapter section and question-bank entry. Note overlaps with the past papers and prioritize assignment items that still need a worked solution or a clearer explanation. Check any available DM teacher material for clarifications. Record what was actually reviewed and any unresolved source conflict in the [syllabus map](../SYLLABUS_MAP.md).
- Extend the existing six-deck coverage record to include the [text-mining lecture](../07_Application_Oriented_Mining/sources/07_Text_Mining.pdf), [Chapter 8 reader](../07_Application_Oriented_Mining/sources/08_Stream_Time_Series_and_Sequence_Data.pdf), and [Assignment 26](../Assignment_26/Assignment_26.pdf). Map each syllabus topic to a chapter section and flag missing, thin, or already adequate coverage. Use the textbook selectively for syllabus gaps. Treat earlier CT guidance as specific to those tests. The full-semester scope includes PAM, advanced clustering and outliers, and application mining.
- Set canonical source paths using the existing `sources/`, past questions, and references folders. Use short numbered lecture filenames where updates are needed. Preserve distinct material and update links when paths change. Ten incoming files were verified byte for byte against the organized copies before removal. The remaining lecture, reader and assignment are in their course folders.

## 2. Revise the seven chapters for first-time learning

Use the same standard throughout. Start with the problem and a small concrete case. Explain how the method works and why its key step is valid before introducing the equation or its variants. Define unfamiliar symbols at first use, and retain assumptions, limitations and useful distinctions. Apply any teaching fix across comparable sections. Preserve existing correct coverage and useful examples.

| Chapter | What to inspect and produce |
|---|---|
| 1. Foundations | Make the KDD sequence and mining-task choices clear through a single concrete application. Check that characterization, discrimination and evolution analysis each have a usable explanation. |
| 2. Preprocessing | Trace cleaning, integration, scaling and reduction decisions. Check normalization, bin depth and a partial final bin, entropy split selection and quartile conventions. Use Assignment 3.3, 3.6–3.7 and 3.9 for practice where they fill a gap. Review mean-absolute-deviation scaling and the conceptual ChiMerge exercise. |
| 3. Warehousing | Verify the three-tier diagram, ETL flow and the difference between a fact table's grain and a cube aggregation. Work an Assignment 4.3 or 4.4 schema and OLAP problem through to the requested result. |
| 4. Association rules | Show why support enables pruning and trace Apriori and FP-growth all the way to the requested output. Verify candidate tables, conditional pattern bases, support thresholds and the distinction between frequent, closed and maximal itemsets. Check syllabus extensions against the map. |
| 5. Classification and prediction | Use the ML treatment of Naive Bayes as a model for building intuition from one prediction. Show where every count, split score and prediction comes from. Apply the same approach to KNN, the two paper trees, model evaluation and ROC. Retain Bayesian belief networks and the remaining syllabus classifiers and variants. |
| 6. Clustering and outliers | Show the intermediate state after each meaningful assignment, swap, merge or neighborhood step. Keep the books and ice-cream questions and verify their conventions. Check explanations of advanced methods and outlier detection for mechanism, use and limitations. |
| 7. Application-oriented mining | Integrate the text lecture's preprocessing, feature generation, feature selection, evaluation and document-clustering example where they add coverage. Use the reader for time series, sequential patterns and biological mining at syllabus depth. Add a compact stream-mining explanation because the assignment names it. Update the chapter's source list. |

Follow DC's slide-first approach for figures. Inspect the original slides visually and place readable crops beside warehouse architectures, tree or FP-tree steps, dendrogram merges and DBSCAN neighborhoods where they help. Reuse existing figures. Draw a new figure only where it explains a step the supplied figures leave unclear. Keep attribution already present on a figure and keep source details in chapter source lists.

Follow ML's worked-example format. Give the full data and target in **Question**, make the steps reproducible in **Solution**, and finish with an identifiable **Result**. Preserve actual class examples and leave them untagged. Use `#class-like` for supported variants only. Give original past-paper problems their year and question number, and label any added assumptions explicitly.

## 3. Build the exam materials from the checked chapters

- Expand the [past-question index](../Past_Questions/PYQ_TOPIC_INDEX.md) into a topic-based question bank with a paper-by-paper view. Check both PDFs against the entries for question number, marks, choice rules, embedded tables and data. Link each question to its method or worked answer. Keep a single full solution for each major numerical, with links from the bank.
- Lead the question bank with Assignment 26. Give every prompt a worked answer, an answer outline, or a direct link to a chapter solution that covers it. For implementation exercises, identify the steps or reasoning that could be tested in writing. Add grounded variants for a second attempt, and label whether each prompt is from the assignment, a semester paper, or a supported variation.
- Build an ML-style compact Markdown revision sheet from the verified chapters. Lead with the formulas, methods and diagrams that Assignment 26 calls for, then cover the remaining core syllabus. Include the conditions for applying each formula and common mistakes such as support-count rounding, impurity weighting, and the distinction between a centroid and a medoid. Link it from the DM README alongside the chapters, original papers and question bank.

## 4. Verify the package before delivery

- **Coverage.** Reconcile every syllabus topic with a chapter section, and every assignment prompt and paper subquestion with its bank entry. Audit all seven chapters for compressed explanations, undefined notation, missing intermediate steps and lost material.
- **Calculations.** Independently recompute the major worked examples from their original givens. Check quartiles and binning, association counts and rules, tree scores, confusion metrics, k-means assignments, PAM costs, merge distances and DBSCAN labels. State where a convention affects the result, especially Manhattan assignment with mean updates in the books question and the distance, scaling and linkage choices for the ice-cream data.
- **Readability and navigation.** Check question–answer consistency, Markdown tables and math rendering, local file and heading links, image embeds and figure legibility. Review the course guide and revision sheet against the final chapter wording.
- **Handoff.** List the finished materials and any source or calculation still unresolved. Keep evidence for the checks in the syllabus map or question bank near the relevant entry.

## Prior work to carry forward

- **DC.** Teach from supplied slides, use diagrams to explain what changes step by step, and keep exam prompts linked to the relevant method. [DC course guide](../../DC/README.md)
- **ML.** Audit the sources, recompute the examples, show how each intermediate value was obtained, and link the exam materials to one canonical explanation. [ML processing audit](../../ML/References/Classroom%20Processing%20Audit.md) · [ML question bank](../../ML/PY%20Question%20Bank.md) · [ML cheat sheet](../../ML/ML%20Cheat%20Sheet.md)
