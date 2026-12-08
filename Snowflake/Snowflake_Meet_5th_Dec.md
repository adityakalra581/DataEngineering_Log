# Summary of the lab

**Data Ingestion, Transformation, and Delivery with Snowflake CoCo** is a hands-on quickstart. You play a data engineer at Tasty Bytes, a global food-truck company. Analysts noticed that Hamburg sales dropped to $0 for several days in February 2022. You build a pipeline to find out why, mostly by prompting an AI assistant (CoCo) to write the SQL.

**Setup:** You clone a GitHub repo into a Git-backed Snowsight Workspace and run one notebook (`data-eng-coco.ipynb`). The setup cell creates a `TASTY_BYTES` database with three schemas that map to the pipeline layers: `RAW_POS`, `HARMONIZED` and `ANALYTICS`.

**1. Ingestion**
- Install a live weather dataset (Pelmorex, `FROSTBYTE_WEATHERSOURCE`) from Snowflake Marketplace with SQL. It is zero-copy, and the provider keeps it fresh.
- Load about 1 GB of sales CSVs from a public S3 bucket. You create a file format (`CSV_FF`), then an external stage (`S3LOAD`), then run `COPY INTO` for one table (`COUNTRY`) and for the other six (`FRANCHISE`, `LOCATION`, `MENU`, `TRUCK`, `ORDER_HEADER`, `ORDER_DETAIL`). The last step uses a temporary LARGE warehouse that is dropped afterwards.

**2. Transformation**
- Two SQL UDFs, `FAHRENHEIT_TO_CELSIUS` and `INCH_TO_MILLIMETER`, convert the imperial weather units to metric.
- Four chained Dynamic Tables:
  - `DAILY_WEATHER_DT`: base weather per postal code per day.
  - `WINDSPEED_HAMBURG_DT`: Hamburg wind speed.
  - `WEATHER_HAMBURG_DT`: one row per day, in metric units.
  - `SALES_HAMBURG_DT`: Hamburg sales with a **date spine**, so zero-sales days appear as rows instead of missing ones.

**3. Delivery**
- Create a **Semantic View** (`HAMBURG_INSIGHTS_SV`) over the two Hamburg tables. It defines facts and descriptions, and a many-to-one relationship from `ORDER_DATE` to `DATE_VALID_STD`.
- Create a **Cortex Agent** (`HAMBURG_AGENT`) in Agent Studio, with Cortex Analyst over the semantic view as its tool.
- Open it in **Snowflake CoWork** and ask "What caused the Hamburg sales gap in February 2022?" The result is a roughly 6-day gap that correlates with a major wind event. The guide stresses that this is a lead, not proof of cause, and that you should test counterexamples.

**Teardown:** `DROP DATABASE TASTY_BYTES`, drop the weather share, and drop the API integration. The Dynamic Tables keep refreshing and using credits until dropped.

# Key terms

**I-T-D (Ingestion-Transformation-Delivery)**
A way to structure a pipeline in three layers, each with one job:
- Ingestion lands raw data unmodified.
- Transformation cleans, enriches and applies business logic.
- Delivery packages the data for analysts or apps.

In the lab the layers map to the `RAW_POS`, `HARMONIZED` and `ANALYTICS` schemas. This is similar to the bronze/silver/gold (medallion) idea.

**Dynamic Table**
A table defined by a `SELECT` query. You declare a freshness target (`TARGET_LAG`, as low as 1 minute, or `DOWNSTREAM`) and Snowflake handles the refresh schedule. It refreshes incrementally where it can. It reads like a view but performs like a table.
- *Refresh modes:* `INCREMENTAL` processes only changed rows. `FULL` recomputes everything.
- *Why `FULL` in this lab:* the weather source is a third-party share you don't own, so change tracking isn't possible. Tables built on top of a FULL table also fall back to FULL.
- *Dynamic Iceberg Table:* the same idea, but results are stored in open Apache Iceberg format so Spark or Trino can read them.

**Date spine**
A generated list of every calendar date. You join sales to it so days with no orders show up as explicit zero rows. This is what makes the gap detectable.

**SQL UDF**
A reusable function you define once and call anywhere, including inside Dynamic Table queries. It returns a value of a declared type.

**Stage / File Format / `COPY INTO`**
A stage is a pointer to storage, such as an S3 bucket. A file format tells Snowflake how to parse the files. `COPY INTO` is the bulk-load command that reads staged files into a table.

**Snowflake Marketplace share**
A live, provider-maintained dataset mounted as a read-only database in your account, with no copying or ETL.

**Semantic View**
A schema-level Snowflake object that describes tables in business terms:
- **Facts and metrics:** the numbers to analyze, such as sales, orders and temperature.
- **Dimensions:** the columns to group or filter by, such as dates.
- **Relationships and keys:** how tables join.
- **Descriptions:** plain-language meanings.

It acts as a shared business glossary and gives AI the context to write correct SQL.

**Cortex Analyst**
Snowflake's text-to-SQL engine. It reads a semantic view and turns natural-language questions into SQL.

**Cortex Agent**
The orchestration layer. It takes a question, decides which tool to use (here, Cortex Analyst over the semantic view), runs it, and can produce charts. It is configured with a description, example questions, instructions and tools.

**Snowflake CoWork**
The natural-language interface where analysts chat with agents and explore results conversationally.

**CoCo**
Snowflake's AI coding assistant inside Snowsight, which I understand to be Cortex Code. In the lab it generates SQL from prompts, and you compare its output to the expected answer before clicking Allow.

**Git-backed Workspace**
A Snowsight workspace linked to a Git repo. It needs an API integration that whitelists the GitHub org.

**Warehouse / Notebook**
A warehouse is Snowflake's compute that runs queries. The Snowsight notebook runs SQL cells on the query warehouse.

# How this differs from simple ETL/ELT

The guide doesn't compare them directly, so this part is my own framing.

- **They answer different questions.** ETL and ELT describe the order of operations. ETL transforms before loading. ELT loads raw data first, then transforms inside the warehouse. I-T-D is about structure: separate layers with clear responsibilities. The lab's pipeline is ELT-style, and I-T-D organizes it.
- **Delivery is a first-class stage.** Classic ETL/ELT ends when the data is in a table. Here the endpoint is a governed semantic layer plus an agent, so analysts can ask questions in plain language.
- **Declarative instead of orchestrated.** In traditional pipelines you write the transformation code, then schedule it with tasks, streams or Airflow, and handle incremental logic yourself. With Dynamic Tables you state the query and the lag, and Snowflake manages dependencies and refreshes.
- **Some ingestion needs no pipeline.** The Marketplace share means no load job at all.
- **AI-assisted authoring.** CoCo writes much of the SQL, and the semantic view and agent let natural-language questions replace hand-written SQL for each follow-up.

Since you're also studying for AWS exams, the closest AWS analogues are S3 plus Glue or Redshift for ingestion and ELT, and a semantic layer plus an agent resembling QuickSight Q or Bedrock agents. The mapping is loose, though.

Sources: [Data Ingestion, Transformation, and Delivery with Snowflake CoCo](https://www.snowflake.com/en/developers/guides/data-ingestion-transformation-delivery-coco/)
