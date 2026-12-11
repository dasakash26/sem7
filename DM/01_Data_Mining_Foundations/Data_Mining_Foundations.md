# Chapter 1. Data Mining Foundations

## 1. What Data Mining Does

**Data mining** discovers useful patterns or learns models from data. A retailer can query its database to count last month's stockouts. It can use mining to learn which products are likely to run out next week. A useful result adds something the retailer did not already know, holds up on new data, and can be understood and acted on.

### How Other Fields Contribute

| Field | What it contributes |
|---|---|
| Databases and warehouses | Store, integrate and retrieve the relevant records. |
| Statistics | Summarizes the data and checks variability, uncertainty and strength of evidence. |
| Machine learning | Learns models that can generalize to new records, such as a model that predicts future demand. |
| Pattern recognition | Helps represent and recognize recurring structure, such as similar customer profiles. |

These tools solve different parts of the problem. A mining project combines them by choosing what to discover, preparing the data, running a method and checking whether the result is useful. **Machine learning** focuses on learning a model from examples. **Data mining** can use that model, or it can produce groups, summaries and association rules.

## 2. Knowledge Discovery in Databases

**Knowledge Discovery in Databases (KDD)** covers the full process from raw records to usable knowledge. **Data mining** produces the patterns or models at step 5. First identify the business question, such as which items to stock together.

![KDD process showing records becoming target data, prepared data, patterns and knowledge, with arrows looping back](assets/kdd-process-lecture.png)

*Read from the raw data at the lower left. The red arrows show that reviewing a result can send you back to change the selected data or preparation.*

| Stage                     | Purpose                           | Supermarket example                             |
| ------------------------- | --------------------------------- | ----------------------------------------------- |
| 1. Cleaning               | Correct errors and inconsistencies | Remove duplicate bills and invalid product codes |
| 2. Integration            | Combine sources                   | Join billing and product records                |
| 3. Selection              | Retain relevant data              | Select recent completed purchases               |
| 4. Transformation         | Prepare the representation        | Convert each bill into a set of items           |
| 5. Data mining            | Discover patterns or fit models   | Find items that customers buy together          |
| 6. Pattern evaluation     | Check reliability and usefulness  | See whether the pattern holds on later purchases |
| 7. Knowledge presentation | Communicate the result            | Show stock planners the useful product pairs    |

Evaluation can send you back to revise the data or method. For instance, a product pair seen only during one sale campaign may give poor stocking advice for ordinary weeks.

## 3. Mining Tasks and How They Differ

| Task | What it produces | Example |
|---|---|---|
| Characterization | A summary of one known group | Describe how often premium customers shop. |
| Discrimination | A comparison of a known target group with another known group | Compare shopping frequency for premium and occasional customers. |
| Association analysis | Items or events that occur together regularly | Find products often bought in the same basket. |
| Correlation analysis | Evidence of how attributes are related | Check whether discount size and units sold tend to increase together. |
| Classification | A predicted category | Label a new card payment as usual or suspicious. |
| Regression | A predicted numerical value | Estimate next week's demand in units. |
| Clustering | Groups discovered from similarity | Group customers by purchase behavior when segment labels are unavailable. |
| Outlier analysis | Observations that depart from expected behavior | Flag a purchase unusually large for that cardholder. |

### Compare the Three Pairs

| Pair | Shared idea | How to tell them apart |
|---|---|---|
| Discrimination and classification | Both use predefined classes. | Discrimination compares existing classes. Classification assigns a class to a new record. |
| Characterization and clustering | Both can produce descriptions of groups. | Characterization starts with a group you specify. Clustering finds the groups first. |
| Classification and regression | Both learn from examples with known targets. | Classification predicts a category. Regression predicts a number. |

## 4. From a Query to a Business Decision

A shop may record every sale and still struggle to decide how much stock to order. Use the kind of question to choose the method.

- **Query a known fact.** Count the stockouts by branch last month using recorded inventory events.
- **Summarize a known measure.** Calculate average weekly demand. This gives a baseline for ordering.
- **Mine an unknown pattern.** Search baskets for products frequently bought together, predict demand from sales history, or flag unusual returns.

Queries and statistics supply the counts, estimates and checks used in mining. The mining step searches for patterns or learns a rule for new cases. In the stock example, each step produces something different.

~~~text
Past receipts
    ↓ query and summarize
Weekly sales per product
    ↓ learn from the sales history
Next-week demand forecast
    ↓ check against later actual sales
Stock order decision
~~~

**Outlier example.** A customer usually makes small card payments. A sudden unusually large one may be worth checking for fraud. The unusual amount is a signal for review, and the investigation determines whether it is legitimate.

## 5. Mining at Scale

**Read → Hold → Search → Share.** Think of a supermarket looking for products frequently bought together in a billion receipts.

| Remember | What gets harder | What helps |
|---|---|---|
| **Read — disk I/O** | Every extra scan means reading the receipts again. | Count several things in one pass, or update counts as new receipts arrive. |
| **Hold — memory** | The receipts and the counts you keep while processing them may exceed RAM. | Process batches and merge their counts. |
| **Search — candidate growth** | A larger catalog creates many possible item combinations to test. | Prune combinations that cannot meet the minimum frequency. |
| **Share — parallel coordination** | Machines must exchange partial counts. The busiest machine can delay the whole run. | Split the work evenly and send summaries. |

A sample is faster to read, but it can miss rare patterns. Verify important findings against more data.

## Sources

- [Data Mining Introduction lecture](sources/01_Data_Mining_Introduction.pdf)
- [Assignment 26](../Assignment_26/Assignment_26.pdf)
