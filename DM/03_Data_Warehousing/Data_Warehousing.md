# Chapter 3. Data Warehousing

A business records individual events to operate: a purchase, a payment, a shipment, or a change in stock. Management needs a different view: how sales changed over five years, which regions are growing, and which products contribute most to revenue. A data warehouse prepares integrated historical data for these questions.

## At a glance

| Focus | Core idea | Check before solving |
|---|---|---|
| [**Purpose**](#1-data-warehouse-concepts) | Integrated historical data support analytical decisions. | Warehouses and transaction systems optimize different workloads. |
| [**Architecture**](#3-three-tier-warehouse-architecture) | Sources → preparation/storage → OLAP → user tools. | Operational sources feed the bottom tier. |
| [**Schemas**](#5-multidimensional-data-models) | Facts record measurements at a declared grain. | Choose grain before dimensions, keys and measures. |
| [**OLAP**](#7-olap-operations) | Navigate aggregation levels and selected cube regions. | Roll-up changes detail; slice fixes a dimension value. |

## 1. Data Warehouse Concepts

A **data warehouse** is a subject-oriented, integrated, time-variant, nonvolatile collection of data used to support management decisions. **Data warehousing** is the process of constructing, maintaining, and using this collection.

Consider a retailer with separate billing databases in Kolkata, Delhi, and Mumbai. The warehouse combines their records into a common sales model. An analyst can compare annual sales across cities without repeatedly collecting and reconciling data from each billing system.

| Characteristic | Meaning | Retail example |
|---|---|---|
| Subject-oriented | Organizes information around subjects relevant to decisions rather than individual operational applications | Sales, customers, products, and suppliers form analytical subjects |
| Integrated | Reconciles heterogeneous sources into consistent names, codes, units, and meanings | Different product codes and currencies are mapped to common representations |
| Time-variant | Retains information over a substantial historical period and associates observations with time | Sales from several years support trend and seasonal analysis |
| Nonvolatile | Primarily supports loading and reading; ordinary operational transactions do not continually overwrite historical records | New sales batches are loaded while earlier periods remain available |

Time-variant does not mean the warehouse changes every second. It means time is part of the analytical meaning of the data. Nonvolatile does not mean a warehouse can never be corrected, refreshed, or maintained.

A warehouse may hold both detailed and summarized data. A daily city-level total supports quick reporting, while detailed sales records allow investigation of the total. The **granularity**, or grain, specifies the level of detail represented by one stored record.

## 2. Why Maintain a Separate Warehouse?

Operational and analytical workloads differ in their data needs and access patterns.

**Online transaction processing (OLTP)** handles the short transactions required for daily operations. **Online analytical processing (OLAP)** supports interactive analysis of data from several perspectives and at several levels of detail.

A billing system must quickly insert a sale and update stock. A sales analysis might scan millions of rows, join several subjects, and aggregate years of activity. Running both on the same operational system can create resource contention and reduce transaction throughput.

A separate warehouse provides:

- **Workload isolation:** long analytical queries do not compete directly with operational transactions.
- **Historical information:** analysis can use previous states and periods that operational databases may not retain.
- **Consolidation:** records from several branches or organizations are integrated before analysis.
- **Consistent quality:** codes, names, units, duplicates, and other inconsistencies are resolved in a common preparation process.
- **Analytical organization:** dimensions, summaries, and indexes are designed for complex queries.

A DBMS is software for managing a database; a warehouse is a particular kind of database and analytical environment. A warehouse itself can be implemented using a relational DBMS. Thus an exam comparison of “warehouse versus DBMS” normally means warehouse data and workloads versus an operational database managed by a DBMS.

### OLTP and OLAP Compared

| Aspect | OLTP | OLAP and warehousing |
|---|---|---|
| Main purpose | Execute daily business operations | Support analysis and strategic decisions |
| Orientation | Application and transaction oriented | Subject and analysis oriented |
| Users | Clerks, customers, operational staff, database professionals | Analysts, managers, executives |
| Data | Mainly current, detailed records | Integrated historical data, detail, and summaries |
| Typical request | Insert an order or retrieve one account | Compare annual sales across product categories and regions |
| Access | Frequent reads and writes through short transactions | Mostly reads through complex, ad hoc queries |
| Design | Often ER modeling and normalized relations | Often multidimensional star or snowflake modeling |
| Rows accessed per request | Usually a relatively small set | Potentially very large sets |
| Usage | Relatively repetitive and predictable | Exploratory and less predictable |
| Performance emphasis | Transaction throughput, availability, response time | Query response time, query throughput, analytical flexibility |

OLAP queries do not normally require the same fine-grained transaction updates as OLTP. However, the underlying warehouse still needs reliable loading, consistent reads, backup, and recovery. The traditional read-mostly model should not be interpreted as an absence of all concurrency or recovery mechanisms.

### Concurrency and recovery in OLAP

OLAP users mainly read a common warehouse snapshot to run long scans and summaries. Two read-only queries can examine the same data without conflicting updates. This is why the OLAP query workload has less need for the fine-grained locking and transaction rollback used by OLTP applications.

A real warehouse still needs consistency and recovery. For example, a refresh can build a new partition and publish it only after the load succeeds. Queries can continue reading the old snapshot meanwhile. If a load fails, the warehouse can discard or retry it. Backups and recovery also protect stored data from failures.

### Query-Driven and Update-Driven Integration

In **query-driven integration**, a mediator uses metadata to translate a global query into queries for individual sources. Wrappers communicate with the heterogeneous systems; returned results are combined into a global answer. Integration occurs when a query is issued.

This can provide access to source data, but repeated distributed aggregation is expensive and depends on the availability and performance of the sources.

In **update-driven integration**, data are extracted, cleaned, transformed, and integrated in advance. Queries run against the warehouse. Repeated analysis is faster and independent of the immediate source workload, but freshness depends on the refresh process.

## 3. Three-Tier Warehouse Architecture

The three tiers separate data preparation and storage, analytical processing, and user interaction.

![Three-tier warehouse architecture: sources feed ETL and warehouse storage; OLAP servers serve reporting, analysis, and mining tools.](assets/three-tier-architecture.png)

| Tier | Main components | Responsibility |
|---|---|---|
| Bottom | Warehouse database server, preparation utilities, metadata repository, detailed and summary storage | Extract, clean, transform, load, refresh, and store integrated data |
| Middle | OLAP server | Present multidimensional views and execute analytical operations |
| Top | Query, reporting, visualization, analysis, and mining tools | Let users request, explore, and interpret information |

Operational databases and external files are **sources feeding the bottom tier**, not the top tier. Gateways such as ODBC, OLE DB, and JDBC enable applications to communicate with database systems and execute queries.

The bottom-tier environment includes several functional managers:

- The **load manager** extracts and prepares incoming data and loads them into warehouse storage.
- The **warehouse manager** maintains stored data, summaries, indexes, partitions, and refresh operations.
- The **query manager** directs and schedules analytical queries and selects appropriate stored data or summaries.
- **Background processes** perform loading, refresh, monitoring, maintenance, and related housekeeping.

Detailed data preserve fine-grained information. Summarized data accelerate common analyses. Archive and backup data support long-term retention and recovery. Metadata describe what each dataset means and how it was produced.

## 4. Building and Maintaining the Warehouse

### Extraction, Transformation, and Loading

**ETL** stands for extraction, transformation, and loading. Cleaning and refresh are closely related parts of the warehouse preparation lifecycle.

1. **Extract:** collect required data from databases, files, and external systems.
2. **Clean:** detect invalid values, inconsistent identifiers, duplicates, and other quality problems; correct or flag them.
3. **Transform:** convert records into the warehouse's representation, including common units, codes, date formats, and derived values.
4. **Load:** insert prepared records, check integrity, construct indexes and partitions, and compute required summaries or views.
5. **Refresh:** propagate subsequent source changes according to the warehouse refresh policy.

For the retailer, extraction collects branch sales. Cleaning resolves duplicate receipts. Transformation converts local product codes to a common product key and standardizes currency. Loading stores the common records and computes daily totals. Refresh brings in later sales.

### Extraction Strategies

Extraction may read the complete dataset or retrieve only changes since the previous load.

| Strategy | Procedure | Main tradeoff |
|---|---|---|
| Full extraction | Read the complete selected source dataset each time | Simple to reason about; expensive for large datasets |
| Incremental extraction | Read changes since a previous extraction using a watermark, timestamp, or change indicator | Transfers less data; requires reliable identification of changes |
| Change data capture | Identify inserts, updates, and deletes through database logs or change records | Can capture detailed changes; requires source support and correct change processing |

Incremental extraction must account for deletions and late updates; selecting only recently inserted rows may miss them. Change data capture is one way of implementing change-oriented incremental extraction, rather than a mutually exclusive alternative.

### Warehouse Models and Development

An **enterprise warehouse** integrates subjects across the organization. A **data mart** serves the analytical needs of a department or business function. A **virtual warehouse** provides views over operational databases, possibly materializing selected summaries.

| Model | Scope and construction | Example |
|---|---|---|
| Enterprise warehouse | Organization-wide integration, detailed data, and summaries | Common sales, supply, and customer analysis across the retailer |
| Dependent data mart | Departmental subset obtained from the enterprise warehouse | Marketing mart derived from common customer and sales data |
| Independent data mart | Departmental store built directly from operational or external sources | A local finance team builds its own revenue analysis store |
| Virtual warehouse | Views expose an integrated analytical interface; selected summaries may be stored | A shared query layer over branch systems |

A mart has narrower scope and is usually easier to navigate than an enterprise warehouse. It can contain detailed data when departmental analysis requires them; being a mart does not prohibit detail.

An incremental development approach starts with a high-level corporate data model, implements useful marts or warehouse subjects, refines the model, and expands integration. Shared definitions prevent independently developed departmental systems from becoming incompatible islands.

### Metadata Repository

**Metadata** are descriptions of the warehouse's data, structure, meaning, and operation.

| Category | Contents | Example |
|---|---|---|
| Structural and technical | Schemas, dimensions, hierarchies, views, derived definitions, mart locations | Sales grain is one product at one branch on one day |
| Operational | Data lineage, refresh status, archived/purged state, errors, usage statistics, audit trails | A batch came from branch A and used a particular currency conversion |
| Transformation and aggregation | Source-to-warehouse mappings and summarization rules | Revenue is quantity multiplied by selling price, then summed |
| Business | Business terms, ownership, policies, interpretation | Definition and responsible owner of “net sales” |

**Data lineage** records the origin of a value and the transformations applied to it. Without lineage, an analyst may see a number without being able to explain why it differs from a source report.

## 5. Multidimensional Data Models

![Star schema: one fact grain, several dimensions](assets/star-schema-grain.svg)

*Read the diagram:* Declare the fact-table grain first, for example one product line of one sale. Dimension keys attach the descriptive context.


A **dimension** is a perspective along which facts are analyzed, such as product, location, or time. A **measure** is a value to be analyzed, such as sales amount or units sold. A **fact table** stores measures and the keys linking each fact to dimension members.

For a daily sales warehouse, define the grain before defining tables:

> One fact row represents one product's sales at one branch on one day.

A possible fact relation is:

```text
Sales(day_key, product_key, branch_key, units_sold, sales_amount)
```

The dimension tables describe the keys:

```text
Time(day_key, date, month, quarter, year)
Product(product_key, product_name, brand, category)
Branch(branch_key, branch_name, city, state, country)
```

The word “cube” does not restrict the data to three dimensions. A data cube can have any number of analytical dimensions. Each cell contains measures for a combination of dimension values.

### Concept Hierarchies and Granularity

![Lecture figure showing office, city, country, region and all levels](assets/location-hierarchy-lecture-p038.png)

*Read the diagram:* Move upward to aggregate detail and downward to inspect finer levels. Each branch describes a hierarchy, not a sequence of processing steps.


A **concept hierarchy** connects detailed dimension values to more general values:

```text
Location: office -> city -> country -> region -> all
Product:  product -> category -> industry -> all
Time:     day -> month -> quarter -> year -> all
```

Time can also have multiple paths, such as day-to-week and day-to-month. These paths form a partial order rather than one compulsory linear chain. Calendar weeks can cross months; aggregation paths must respect the actual calendar definitions.

Moving from city to country increases summarization and decreases detail. Moving from year to quarter increases detail. The choice of grain determines which drill-down requests can be answered from the stored data.

### From Business Question to Fact Table

Suppose the retailer asks, “Which products sold the most units in each branch last month?” Work backward from the answer you need.

1. **Choose the process.** Track completed retail sales.
2. **Declare the grain.** Use one row per receipt line. One receipt line can record several units of the same product.
3. **Choose the dimensions.** Date gives the month, Product tells you what sold, and Branch tells you where. Include Customer when you need customer-level analysis.
4. **Choose the measures.** Store quantity, line revenue and line cost at that same grain. To answer the question, sum quantity by Product and Branch after filtering to last month.

The daily fact table above illustrates a coarser grain. It can answer the monthly product-and-branch question too. Retain receipt-line detail when users need to inspect individual purchases.

### Star, Snowflake, and Fact Constellation Schemas

A **star schema** connects one central fact table directly to dimension tables. Dimension descriptions are typically stored together.

```mermaid
flowchart LR
    P[Product dimension] --- S[Sales fact]
    T[Time dimension] --- S
    B[Branch dimension] --- S
```

A **snowflake schema** normalizes one or more dimension hierarchies into related tables. For example:

```text
Sales -> Product -> Category
Sales -> Branch -> City -> Country
Sales -> Time
```

This reduces repeated dimension descriptions but requires more joins to traverse the hierarchy.

A **fact constellation**, also called a galaxy schema, contains several fact tables sharing dimensions:

```text
Sales(day_key, product_key, branch_key, units_sold, sales_amount)
Shipment(day_key, product_key, supplier_key, units_shipped, shipping_cost)
```

Sales and Shipment share Time and Product, but each fact table retains its own grain and measures. Combining them requires aggregation to compatible grains to avoid multiplying records through a many-to-many join.

| Schema | Organization | Strength | Limitation |
|---|---|---|---|
| Star | Central fact with directly connected dimensions | Simple queries and relatively few joins | Repeated descriptions in dimensions |
| Snowflake | Fact with normalized dimension hierarchies | Reduced hierarchy redundancy | More joins and a more complex structure |
| Fact constellation | Multiple facts with shared dimensions | Supports related business processes consistently | More complex grain and relationship management |

The schema supplies the dimensions and measures. The cube uses them to answer the same question at different levels, such as sales per city or across every city.

## 6. Data Cubes and Cuboids

A retailer can ask for sales by product, by month, or by city. A **data cube** organizes the same sales facts so you can switch between those views. The labels you group by are **dimensions**, and the numeric quantity you summarize is a **measure**.

A **cell** is one value, such as units of tea sold in Kolkata in January. A **cuboid** is an entire view at one grouping level, such as units sold by product and month, summed over every city.

### A three-dimensional sales cube

![Sales cube with product, date and country axes, with subtotals on the outer faces and a grand total at their intersection](assets/data-cube-lecture.png)

*Each axis gives a way to group sales. A face marked “sum” combines the values along one axis. “All, All, All” is the grand total.*

**Question.** The retailer tracks units sold for two products in two cities over two months. The two tables below are the month layers of its base cuboid. Find January tea sales in one city, January tea sales across both cities, all tea sales, and the grand total.

| January | Kolkata | Delhi |
|---|---:|---:|
| Tea | 30 | 20 |
| Coffee | 12 | 8 |

| February | Kolkata | Delhi |
|---|---:|---:|
| Tea | 24 | 16 |
| Coffee | 18 | 14 |

**Solution.** In the base cuboid, each number is identified by a product, a month and a city. Read Tea–January–Kolkata directly as 30. To remove City, add the two city values for each product and month.

| Product | January across cities | February across cities | Across cities and months |
|---|---:|---:|---:|
| Tea | $30+20=50$ | $24+16=40$ | $50+40=90$ |
| Coffee | $12+8=20$ | $18+14=32$ | $20+32=52$ |

Read only the January layer to **slice** at January. Add the January and February totals to **roll up** over Month. A slice chooses one value. A roll-up combines values.

**Result.** The requested totals are **30** units of tea in Kolkata in January, **50** across both cities in January, **90** units of tea overall, and **142** units across all products, months and cities.

### From the base cuboid to the apex

![Lattice showing the 3-D base cuboid at the bottom, three 2-D cuboids, three 1-D cuboids and the 0-D apex at the top](assets/cuboid-lattice-lecture.png)

*Each upward edge rolls up one dimension. Follow Product–Date–Country → Product–Date → Product → All to see the route used in the example.*

- **Base.** All three dimensions stay separate. **(Tea, January, Kolkata)** is one base cell.
- **Partial roll-up.** **(Tea, All, All)** combines months and cities while keeping Tea separate.
- **Apex.** **(All, All, All)** combines products too, giving one grand total.

The crossing lines show different orders of aggregation. Follow them from one oval to the next.

| Level | Dimensions retained | What one cell answers |
|---|---|---|
| 3-D **base** | Product, Month, City | How many units of tea sold in Kolkata in January? |
| 2-D | Product–Month, Product–City, or Month–City | In Product–Month, how many units of tea sold in January across all cities? |
| 1-D | Product, Month, or City | In Product, how many units of tea sold across all cities and months? |
| 0-D **apex** | All dimensions aggregated | How many units sold in total? |

There are several routes from the base to the apex because the dimensions can be removed in different orders. The diagram of all these routes is the **lattice of cuboids**. For an additive measure such as units sold, the grand total is the same along every route.

With $d$ dimensions and two choices per dimension, keep its base level or aggregate to **All**, there are $2^d$ cuboids. Here $2^3=8$ groupings, including the base and apex. The base also happens to contain eight **cells** because this example has two values per dimension. Changing the number of cities changes the cell count. It leaves the eight groupings intact.

If the dimension hierarchies allow intermediate levels, count those choices too. For example, Month → Year → All gives three time levels. With two levels each for Product and Location, there are $2\times3\times2=12$ cuboids, assuming the level choices are independent.

### Categories of Cube Measures

When branch totals arrive separately, ask **what must each branch send so the warehouse can combine them correctly?** The answer determines the category of the measure.

| Category | What you keep from each branch | Examples |
|---|---|---|
| **Distributive** | One partial result of the same kind. Add partial sums or counts, or take the minimum or maximum of the partial values. | SUM, COUNT, MIN, MAX |
| **Algebraic** | A fixed set of summaries. An average needs sum and count. Standard deviation also needs information about squared values. | AVG, standard deviation, fixed top-$N$ summaries |
| **Holistic** | The information required for an exact result can grow with the data. One median per branch loses the order information needed to find the overall median. | Exact median, exact mode in general |

**Question.** Branch A sells 2 units at an average price of 100. Branch B sells 8 units at an average price of 200. What is the average price per unit across both branches?

**Solution.** Recover each branch’s total price by multiplying its count by its average. Then divide the combined total by the combined count.

$$
\operatorname{AVG}=\frac{2(100)+8(200)}{2+8}=\frac{1800}{10}=180.
$$

**Result.** The average is **180**. Averaging 100 and 200 would give both branches equal weight even though they sold different quantities.

## 7. OLAP Operations

Return to the tea-and-coffee cube. OLAP operations let you change which values you see and how much detail you keep.

| Operation                | What changes                                                                      | Example                                                                      |
| ------------------------ | --------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Roll-up, or drill-up     | Aggregates to a higher hierarchy level or removes a dimension through aggregation | Sum city sales into country sales, or sum over Location entirely             |
| Drill-down, or roll-down | Moves toward finer hierarchy levels or introduces a dimension                     | Expand yearly sales into quarters, or show each product's regional breakdown |
| Slice                    | Fixes one dimension value to obtain a lower-dimensional view                      | Set Month = January and view Product by City                                 |
| Dice                     | Selects a subcube using sets or ranges on several dimensions                      | Select Tea and January–February for Kolkata                          |
| Pivot, or rotate         | Reorients dimensions in the display                                               | Exchange product rows and location columns                                   |
| Drill-across             | Analyzes compatible measures across related fact tables                           | Compare sales and shipments by product and month                             |
| Drill-through            | Retrieves underlying detailed records behind an aggregate                         | Open the sales rows contributing to Kolkata's monthly total                  |

A pivot changes presentation; it does not change the aggregate's value. A roll-up changes granularity. A slice selects a fixed coordinate. A dice retains a selected multidimensional region.

- **Slice.** Fix January to see its Product × City table. Fix Kolkata as well to get Tea = 30 and Coffee = 12.
- **Roll up.** Sum across City in the January table to get Tea = 50 and Coffee = 20. Summing those gives **70 for January**. Include February to get the whole-cube apex of **142**.
- **Pivot.** Exchange the product rows and city columns in the January table.

Drill-down is possible only if the system retains or can access the detail. An annual total alone does not reveal the original monthly distribution.

### Reading and exploring a cube

A **starnet** makes the available OLAP navigation choices visible. Other cube features help choose where to look or which measures to report.

| Term | What it does | Example |
|---|---|---|
| Starnet query model | Draws dimension hierarchies as spokes, with finer detail farther from the center. | Follow the time spoke inward from day to month to year. |
| Discovery-driven cube | Highlights values that differ from an expected baseline. | Flag a branch with unusually high returns, then drill down to see which products contributed. |
| Multifeature cube | Computes related measures using different conditions or aggregations at several levels. | Report total revenue and the best-selling product for each region. |
| Virtual warehouse | Supplies the underlying analytical views over operational data. | Query a shared view over branch systems. Some common summaries can be stored for speed. |

A [virtual warehouse](#warehouse-models-and-development) is a way to supply the underlying data. Its views can support the three analytical techniques above.

The next two examples combine schema design with OLAP. Decide what each fact row represents, then identify which dimensions to keep, filter or roll up.

### Worked warehouse design: doctor fees

**Question.** A visit has a day, doctor and patient, with measures visit count and charge. Draw one of the three common schemas and show how to obtain the total fee for each doctor in 2010 from the base cuboid $[\text{day},\text{doctor},\text{patient}]$.

Write the equivalent query for the relation fee with columns day, month, year, doctor, hospital, patient, count and charge. Assume each row's charge is one visit fee.

**Solution.** The three common schemas are star, snowflake and fact constellation. A star schema places each dimension directly around the visit fact table.

    Date(day_key, month, year) ──┐
    Doctor(doctor_key) ──────────┼── Visit(day_key, doctor_key, patient_key, count, charge)
    Patient(patient_key) ────────┘

1. Roll day up to year and select 2010.
2. Roll patient up to All Patients, summing the fees over patients.
3. Keep doctor at doctor level so each doctor has a separate total.

~~~sql
SELECT doctor, SUM(charge) AS total_fee
FROM fee
WHERE year = 2010
GROUP BY doctor;
~~~

**Result.** The output is one total fee per doctor for 2010. If a stored row summarizes several visits and its charge is a per-visit rate, calculate the row total as count times charge before summing. The table grain tells you which expression is appropriate.

### Worked snowflake design: university grades

**Question.** The base cuboid has student, course, semester and instructor dimensions. Measures are count and average grade. At base level the average is the actual course grade. Draw a snowflake, then show how to obtain the average grade in CS courses for each student. Count all cuboids if each dimension has five independently selectable levels including All.

**Solution.** Connect grade facts to four dimension tables. Move shared hierarchy information into linked tables. The arrows below point from the fact or finer table to the referenced dimension or coarser table.

    Grade Fact ──→ Student ──→ Major
               ├─→ Course ──→ Department
               ├─→ Semester ──→ Academic Year
               └─→ Instructor

Select courses in the CS department. Keep student at the individual level and roll course, semester and instructor up to their All levels. Carry both grade total and count. If reading a stored average, recover its subtotal by multiplying the average by its count. For example, one grade of 90 and three grades averaging 70 give $(90+3(70))/4=75$.

**Result.** The output is one weighted average per student with CS grades. There are $5\times5\times5\times5=625$ cuboids, including the finest base cuboid and the All-level apex.

## 8. OLAP Server Types and Tool Requirements

The OLAP server can provide the same operations over different storage arrangements. The choice affects how it reads detailed rows and how quickly it returns summaries.

| Server type | Storage and operation | Strength | Tradeoff |
|---|---|---|---|
| ROLAP | Uses relational tables; maps multidimensional analysis to relational operations | Uses relational infrastructure and supports large detailed stores | Complex joins and aggregations may be expensive |
| MOLAP | Uses specialized multidimensional structures and stored cube aggregates | Efficient cube navigation and common aggregate queries | Cube construction, sparse storage, and refresh require care |
| HOLAP | Combines relational detail with multidimensional aggregate storage | Balances detailed access with fast summarized analysis | Must coordinate two representations |

The three-tier architecture describes **layers**. ROLAP, MOLAP, and HOLAP describe **ways to implement OLAP storage and processing**.

### What an OLAP tool should support

Codd’s twelve requirements describe what users should be able to do through the OLAP tool, such as compare products across months, drill into unusual values, and share reports.

| Requirement | Intended capability |
|---|---|
| Multidimensional conceptual view | Analyze measures by several dimensions and levels |
| Transparency | Hide unnecessary storage and implementation details |
| Accessibility | Access required sources through a consistent analytical interface |
| Consistent reporting performance | Maintain useful response times across reporting forms |
| Client/server architecture | Separate client interaction from server processing |
| Generic dimensionality | Treat dimensions uniformly where their semantics permit |
| Dynamic sparse matrix handling | Store and process largely empty multidimensional spaces efficiently |
| Multi-user support | Support concurrent analytical users consistently |
| Unrestricted cross-dimensional operations | Calculate across dimensions without arbitrary restrictions |
| Intuitive data manipulation | Support natural navigation and manipulation of the analytical view |
| Flexible reporting | Present different layouts and levels of detail |
| Unlimited dimensions and aggregation levels | Avoid arbitrary conceptual restrictions on the model |

The final requirement expresses a design goal; actual systems always have resource limits.

## 9. Warehouse Design and Efficient Implementation

Once the schema and queries are defined, the warehouse must keep the answers consistent over time and return them efficiently.

### Keeping facts and dimensions consistent

- **Validate sources before loading.** Reconcile identifiers, currencies, dates, missing values and duplicates. Compare loaded counts and totals against the source.
- **Share dimensions across facts.** A **conformed dimension** uses the same definitions in different fact tables. Sales and inventory can share Product and Date dimensions. Summarize each fact table to the same grain before comparing measures. Joining receipt lines directly to inventory snapshots can multiply totals.
- **Preserve history when it affects the answer.** A **surrogate key** is an internal identifier. If a customer moves to another region, separate dimension records and keys let older sales retain the region that applied when the sale occurred.

### Cube Materialization

**Materialization** stores a query result or cuboid so it can be reused rather than recomputed from base data.

| Strategy | Stored cuboids | Benefit | Cost |
|---|---|---|---|
| No additional materialization | Base facts only | Low summary-storage cost and simpler refresh | Repeated aggregation can be expensive |
| Full materialization | Every cuboid in the chosen lattice | Many aggregate queries can read an existing view | Potentially enormous storage and refresh work |
| Partial materialization | Selected useful cuboids | Balances query speed, storage, and maintenance | Requires workload-sensitive selection |

Suppose sales detail includes `(day, product, store, revenue)`. A stored `(month, product, store)` SUM view can answer a `(year, product)` SUM query by rolling up months and stores. It cannot recover a day-level receipt query. A view must retain enough detail, dimensions, and aggregation state to answer the requested query correctly.

For AVG, store SUM and COUNT and combine those states; averaging precomputed averages gives the wrong result when group sizes differ. This links materialization directly to distributive and algebraic measures.

Even with only $2^d$ cuboids for $d$ simple dimensions, the number of cells within those cuboids may be extremely large; hierarchies add further grouping choices.

### Preliminary Cube Computation

A straightforward computation scans base facts and accumulates aggregates keyed by dimension combinations. Shared sorting, hashing, and reusable intermediate summaries avoid independently rescanning all facts for every query. A computation may proceed from a detailed cuboid to more aggregated ones when the measure supports correct combination.

An **iceberg cube** retains only cells satisfying a condition, such as COUNT≥3. For transactions grouped by `(product, store)`, suppose counts are `(bread,A)=4`, `(bread,B)=1`, `(milk,A)=3`. The two cells with counts 4 and 3 survive. The `(bread,ALL)` aggregate has count 5 and also survives even though one detailed bread cell does not.

- **Prune from general to specific.** If a group has count below 3, each subgroup has count below 3 as well.
- **Keep eligible general groups.** One low-count subgroup gives no reason to prune its parent. For example, a single branch may sell one loaf while the combined bread count still meets the threshold.
- **Check the measure.** The same logic works for a SUM threshold with nonnegative contributions. Negative values can make a subgroup's sum larger than its parent's.

### Indexes, Partitioning, and Refresh

Materialization answers a query from a stored summary. When a query needs to read underlying rows, indexes and partitions can reduce how much data it scans.

A **bitmap index** records membership in a value using a bit vector over rows. For four facts with regions `[North, South, North, South]` and categories `[Food, Food, Books, Books]`, North is `1010` and Food is `1100`.

Their bitwise AND is `1000`, selecting only the first fact. Bitmaps are especially useful for suitable low-cardinality analytical attributes; their maintenance and compression behavior matter.

A **join index** records relationships between rows in fact and dimension tables to reduce repeated join work. It supports star-schema access; it is not itself an aggregate cube. A conventional B-tree can be useful for selective range or key access. Index choice follows workload rather than a universal warehouse rule.

Partitioning facts by date can avoid scanning irrelevant periods and simplify period-based loading. Incremental refresh updates affected facts and summaries rather than rebuilding everything.

Inserts, corrections, deletes, and late-arriving records must follow an explicit policy. Reconcile row counts and measures after refresh, and expose consistent snapshots to readers.

## 10. Usage, Benefits, and Difficulties

Warehouse applications fall into three groups. **Information processing** provides queries, basic statistics, tables, charts, and routine reports. **Analytical processing** supports multidimensional operations such as slicing and drilling. **Data mining** discovers patterns and builds models for association, classification, prediction, and clustering.

Integrated preparation reduces duplicated work across reporting systems. Common definitions support more consistent decisions. Historical detail and flexible aggregation help reveal trends, improve market analysis, and support business process redesign.

These benefits can improve productivity and competitive decisions; a high return on investment depends on useful requirements, quality, and execution.

Common difficulties include:

- **Complex integration:** matching identifiers and meanings across sources requires domain knowledge.
- **Hidden source problems:** missing, incorrect, or inconsistently collected data may appear only during integration.
- **Uncaptured information:** historical facts cannot always be reconstructed if they were never recorded.
- **Loading effort:** cleaning, transformation, and refresh may take longer than expected.
- **Storage growth:** historical detail, summaries, indexes, and backups consume space.
- **Maintenance:** schemas, source systems, business definitions, and mappings evolve.
- **Long projects:** enterprise-wide integration can delay useful results without incremental delivery.
- **Homogenization:** forcing unlike concepts into one representation can discard meaningful differences if mappings are poorly designed.

## 11. Sources

Primary source: `sources/03_Data_Warehousing.pdf`. Design, materialization, cube computation, and indexing also use the shared textbook, Chapters 3–4. The architecture figure is from lecture PDF page 23.

Extraction strategies are supported by [Oracle's extraction guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/dwhsg/extraction-data-warehouses.html); maintenance and recovery by its [warehouse concepts guide](https://docs.oracle.com/en/database/oracle/oracle-database/26/dwhsg/introduction-data-warehouse-concepts.html).

[Assignment 26](../Assignment_26/Assignment_26.pdf) includes the doctor-fee case and additional schema, OLAP and indexing practice.

Worked class-test material uses [Class Test 2](../Past_Questions/sources/Class_Tests/02_Class_Test_2.png).
