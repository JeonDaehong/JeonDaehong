<img width="1500" height="600" alt="Image" src="https://github.com/user-attachments/assets/093baa11-0c84-42de-8189-f279bb553d1d" />

<br>
<br>
<br>

<p align="center" style="font-size: 28px; font-weight: bold;">
  <strong>Hello! My name is Daehong Jeon</strong> <br>
    <strong> I'm Software Engineer / Data Engineer.</strong>
</p>

<br> 

<table align="center" border="0" cellpadding="0" cellspacing="0" style="border-collapse: collapse; border: none;">
  <tr>
    <td align="center" style="padding: 0 40px;">
      <a href="https://daehong770.me.kr/">
        <img width="50" height="50" src="https://github.com/user-attachments/assets/f3e01811-c3dd-42fd-8927-92bcf59cbc03" alt="My Blog" />
      </a>
      <div style="margin-top: 8px; font-weight: bold;">Blog</div>
    </td>
    <td align="center" style="padding: 0 40px;">
      <a href="mailto:daehong770@gmail.com">
        <img width="50" height="50" src="https://github.com/user-attachments/assets/a1b40ffb-7ead-43f5-848b-2ec3a7f75cde" alt="My Email" />
      </a>
      <div style="margin-top: 8px; font-weight: bold;">Email</div>
    </td>
    <td align="center" style="padding: 0 40px;">
      <a href="https://www.linkedin.com/in/daehong-jeon">
        <img width="50" height="50" src="https://github.com/user-attachments/assets/18a2e315-2214-491b-b84b-2cc174327a7d" alt="My Linkedin" />
      </a>
      <div style="margin-top: 8px; font-weight: bold;">Linkedin</div>
    </td>
  </tr>
</table>

<br>

## 🧑‍💻 About Me

**💻 Data Platform & Lakehouse Engineer**
- Extensive experience in the finance and e-commerce domains, covering everything from Hadoop-based ecosystems to modern cloud-native data platforms.
- Skilled in processing **tens to hundreds of terabytes** of data, developing Spark-based distributed ETL pipelines, optimizing Hadoop legacy systems, and designing highly available, failover-ready, and concurrency-controlled data infrastructures.
- Experienced in designing and building **Data Lakehouse architectures**, operating large-scale **Amazon Redshift-based Data Warehouses**, and developing production-grade ETL orchestration with **Apache Airflow**.
- Hands-on experience in metadata management, data governance, workflow automation, platform reliability, and large-scale data platform operations.
- Built an analysis-focused ontology and semantic layer, raising LLM analytics accuracy from 17% to 98%.
- Successfully migrated a large-scale Amazon Redshift Data Warehouse to a Databricks Lakehouse platform, with extensive experience operating it in production.

**👥 Leadership & Management**
- Experience leading data platform projects from architecture design to production operation, while coordinating stakeholders and driving technical decision-making.
- Actively involved in mentoring, knowledge sharing, technical leadership, and improving engineering productivity through automation and operational excellence.

**🌐 I love contributing to open source**
- Active contributor to **Apache Iceberg** and **Apache Paimon**, in both the Java and Rust implementations (iceberg-rust, paimon-rust), and to **Apache XTable**, through bug fixes, performance work, PR reviews, and documentation.
- Organizer & mentor of a large open source contribution program (2025.05~) — supported 700+ contributors and helped 500+ upstream PRs get merged.

**🎯 My Goals**
- To grow as a **technology leader** who continuously adopts and disseminates emerging technologies while building strong engineering cultures.
- To design and operate **scalable, reliable, and maintainable data platforms** that support high-volume, mission-critical workloads.
- To contribute to both business success and the open source ecosystem through technical excellence, leadership, and knowledge sharing.

<br>

## 🛠️ Open Source Contributions

**68 merged PRs** · Apache Iceberg, Paimon (Java & Rust), XTable, Gravitino · Spring Kafka → Full list: https://daehong770.me.kr/oss

### Contribution Library

<p align="left">
  <a href="https://github.com/apache/iceberg" target="_blank">
    <img src="https://img.shields.io/badge/Apache%20Iceberg-00BFFF?style=for-the-badge&logo=apache&logoColor=white" alt="Apache Iceberg" height="40" style="margin-right:10px;" />
  </a>
  <a href="https://github.com/apache/iceberg-rust" target="_blank">
    <img src="https://img.shields.io/badge/Iceberg--Rust-00BFFF?style=for-the-badge&logo=rust&logoColor=white" alt="Apache Iceberg Rust" height="40" style="margin-right:10px;" />
  </a>
  <a href="https://github.com/apache/paimon" target="_blank">
    <img src="https://img.shields.io/badge/Apache%20Paimon-FFD700?style=for-the-badge&logo=apache&logoColor=black" alt="Apache Paimon" height="40" style="margin-right:10px;" />
  </a>
  <a href="https://github.com/apache/paimon-rust" target="_blank">
    <img src="https://img.shields.io/badge/Paimon--Rust-FFD700?style=for-the-badge&logo=rust&logoColor=black" alt="Apache Paimon Rust" height="40" style="margin-right:10px;" />
  </a>
  <a href="https://github.com/apache/incubator-xtable" target="_blank">
    <img src="https://img.shields.io/badge/Apache%20XTable-9370DB?style=for-the-badge&logo=apache&logoColor=white" alt="Apache XTable" height="40" style="margin-right:10px;" />
  </a>
  <a href="https://github.com/apache/gravitino" target="_blank">
    <img src="https://img.shields.io/badge/Apache%20Gravitino-FF4500?style=for-the-badge&logo=apache&logoColor=white" alt="Apache Gravitino" height="40" />
  </a>
</p>

### ⭐ Highlights

| Contribution | Impact |
|---|---|
| Paimon (Rust): kept rbm32/rbm64 bitmap unions decoded between rows in the aggregation merge engine ([#1568](https://github.com/apache/paimon-rust/pull/1568)) | ~99.9% faster aggregation |
| Paimon (Rust): kept lone keys of the aggregation/partial-update write buffer without building one-row batches ([#1395](https://github.com/apache/paimon-rust/pull/1395)) | ~3.4x faster writes |
| Paimon (Rust): reused the decoded data block across sorted Lookup File lookups ([#1456](https://github.com/apache/paimon-rust/pull/1456)) | ~71.5% faster compaction |
| Iceberg (Java): added `PositionDeleteIndex.forEachInRange` and used it in vectorized Spark delete checks ([#18027](https://github.com/apache/iceberg/pull/18027)) | Delete-check CPU down 2.6–9.3x; narrow-projection scans 13–19% faster |
| Paimon (Java): started a new partial-update row after a removing DELETE, so stale values are no longer inherited ([#11711](https://github.com/apache/paimon/pull/11711)) | Data correctness |

### By project

| Project | PRs | Focus |
|---|---|---|
| Paimon (Rust) | 31 | Merge-engine read/write paths, lookup compaction, deletion vectors (mostly performance) |
| Paimon (Java) | 10 | Merge-engine correctness: partial-update, aggregation, incremental diff, PyPaimon; deletion-vector reads |
| Iceberg (Rust) | 10 | Equality/position delete files, partition spec parity with Java |
| Iceberg (Java) | 6 | Vectorized position-delete reads in Spark, Flink tests and docs |
| XTable | 4 | Paimon source conversion, Delta target properties |
| Gravitino | 6 | Null-safety and request validation fixes |
| Spring Kafka | 1 | Retry topic configuration |

<details>
<summary><b>Apache Paimon (Rust) · 31 PRs</b></summary>

| Summary | Type | Date |
|---|---|---|
| Read the BSI file indexes that Java writes with a non-zero min instead of skipping them, so files are pruned again ([#1989](https://github.com/apache/paimon-rust/pull/1989)) | Fix | 2026.12 |
| Read only the dictionary blocks that can hold the prefix in Bitmap global index prefix lookups; 1M keys with 100 matches, 44.6 ms → 0.07 ms ([#1991](https://github.com/apache/paimon-rust/pull/1991)) | Perf | 2026.12 |
| Decoded each lookup key once and file key ranges up front instead of on every comparison; 1M keys, 8 rounds of 10% updates on a deletion-vector table at trigger 5, writes with compaction ~7.7 s → ~6.8 s ([#1952](https://github.com/apache/paimon-rust/pull/1952)) | Perf | 2026.12 |
| Made DECIMAL sum and product fail on overflow like Java when fail-on-overflow is set, instead of silently returning NULL ([#1954](https://github.com/apache/paimon-rust/pull/1954)) | Fix | 2026.12 |
| Kept the decoded index, data block and IPC batch of recently used Lookup Files instead of decoding them on every file switch; 1M keys, 8 rounds of 10% updates and deletion-vector compaction at trigger 5, ~34 s → ~8 s ([#1907](https://github.com/apache/paimon-rust/pull/1907)) | Perf | 2026.12 |
| Started a new partial-update row after a removing DELETE, so columns a later insert leaves null no longer keep the deleted values ([#1937](https://github.com/apache/paimon-rust/pull/1937)) | Fix | 2026.12 |
| Read the deletion vectors of a split with one range read per index file instead of one per data file; 50 vectors at a simulated 20 ms round trip, ~1.2 s → 41 ms ([#1841](https://github.com/apache/paimon-rust/pull/1841)) | Perf | 2026.12 |
| Kept the theta_sketch union decoded between rows instead of parsing and serializing it for every input; with 1,000 one-entry sketches per key, ~10.4 s → 56 ms ([#1840](https://github.com/apache/paimon-rust/pull/1840)) | Perf | 2026.12 |
| Restarted the aggregation on the first row after a removing DELETE, so a key deleted and inserted again no longer keeps its old sum ([#1801](https://github.com/apache/paimon-rust/pull/1801)) | Fix | 2026.12 |
| Read only the deleted positions inside each Data Evolution file instead of walking the whole deletion vector per file; building the vectors for 10M rows, 1M deletes, 100 files took ~740 ms → 16–19 ms ([#1798](https://github.com/apache/paimon-rust/pull/1798)) | Perf | 2026.12 |
| Appended listagg inputs in place instead of copying the accumulator; with 1,000 distinct inputs per key, ~4 s → 22 ms ([#1768](https://github.com/apache/paimon-rust/pull/1768)) | Perf | 2026.12 |
| Looked up merge_map keys by hash instead of comparing every entry; 100 inputs × 10 new keys per key, ~9.4 s → 34 ms ([#1769](https://github.com/apache/paimon-rust/pull/1769)) | Perf | 2026.12 |
| Cached recent deletion vectors in the Lookup File Cache, reducing compaction time by up to ~51% ([#1594](https://github.com/apache/paimon-rust/pull/1594)) | Perf | 2026.12 |
| Kept bitmap unions decoded across rows, reducing aggregation time by up to ~99.9% ([#1568](https://github.com/apache/paimon-rust/pull/1568)) | Perf | 2026.12 |
| Sliced Lookup changelog rows instead of copying them, reducing first compaction time by ~34% ([#1480](https://github.com/apache/paimon-rust/pull/1480)) | Perf | 2026.11 |
| Gathered merged aggregation rows from their inputs instead of one-row batches, reducing read time by ~19% ([#1440](https://github.com/apache/paimon-rust/pull/1440)) | Perf | 2026.11 |
| Fixed Lookup memory accounting to prevent wide-table compaction failures ([#1483](https://github.com/apache/paimon-rust/pull/1483)) | Fix | 2026.11 |
| Batched Lookup changelog records, reducing first compaction time by ~47.5% ([#1474](https://github.com/apache/paimon-rust/pull/1474)) | Perf | 2026.11 |
| Reused decoded blocks in sorted Lookup File reads, reducing compaction time by ~71.5% ([#1456](https://github.com/apache/paimon-rust/pull/1456)) | Perf | 2026.11 |
| Found key stats bounds per column instead of per row, improving write performance by ~11–13% ([#1419](https://github.com/apache/paimon-rust/pull/1419)) | Perf | 2026.11 |
| Gathered merged partial-update rows from their inputs, reducing read time by ~52% ([#1420](https://github.com/apache/paimon-rust/pull/1420)) | Perf | 2026.11 |
| Read single-run sections of partial-update tables without sort merge, reducing read time by ~54% ([#1377](https://github.com/apache/paimon-rust/pull/1377)) | Perf | 2026.11 |
| Fixed NULL handling in negated predicates to match Java semantics ([#1145](https://github.com/apache/paimon-rust/pull/1145)) | Fix | 2026.11 |
| Kept lone write-buffer keys without one-row batches, improving write performance by ~3.4x ([#1395](https://github.com/apache/paimon-rust/pull/1395)) | Perf | 2026.11 |
| Read single-run sections of aggregation tables without sort merge, reducing read time by ~52% ([#1370](https://github.com/apache/paimon-rust/pull/1370)) | Perf | 2026.11 |
| Kept winning cells by reference, reducing allocations by ~19.6% and read time by ~13% ([#1338](https://github.com/apache/paimon-rust/pull/1338)) | Perf | 2026.11 |
| Read single-run primary-key sections without sort merge, reducing execution time by ~62% ([#1164](https://github.com/apache/paimon-rust/pull/1164)) | Perf | 2026.11 |
| Fixed FLOAT/DOUBLE partition value comparison to match Java ([#1190](https://github.com/apache/paimon-rust/pull/1190)) | Fix | 2026.10 |
| Downcast sequence and kind columns once per merge batch ([#1193](https://github.com/apache/paimon-rust/pull/1193)) | Perf | 2026.10 |
| Reused the key buffer and row list across sort-merge keys to reduce allocations ([#1162](https://github.com/apache/paimon-rust/pull/1162)) | Perf | 2026.10 |
| Built deletion-vector row ranges from Roaring Bitmap runs ([#1148](https://github.com/apache/paimon-rust/pull/1148)) | Perf | 2026.10 |

</details>

<details>
<summary><b>Apache Paimon (Java) · 10 PRs</b></summary>

| Summary | Type | Date |
|---|---|---|
| Fixed incremental diffs returning unchanged rows as changes on primary key tables with pk-clustering-override ([#12369](https://github.com/apache/paimon/pull/12369)) | Fix | 2026.12 |
| Fixed Flink lookup joins that failed or could miss rows on primary key tables with pk-clustering-override ([#12371](https://github.com/apache/paimon/pull/12371)) | Fix | 2026.12 |
| Read the 64-bit deletion vectors written by Java in PyPaimon's Python execution, and checked the CRC like Java ([#12311](https://github.com/apache/paimon/pull/12311)) | Feature | 2026.12 |
| Recorded Parquet min/max and null counts only when every row group has them, so filters no longer lose rows in files registered by import_files or migrate_table ([#12353](https://github.com/apache/paimon/pull/12353)) | Fix | 2026.12 |
| Skipped opening data files whose rows are all deleted by deletion vectors; with a third of the files fully deleted, a full read took ~1.24 s → ~0.82 s ([#12189](https://github.com/apache/paimon/pull/12189)) | Perf | 2026.12 |
| Skipped fully deleted files in merge reads and deletion-vector compaction as well ([#12190](https://github.com/apache/paimon/pull/12190)) | Perf | 2026.12 |
| Fixed wrong values from incremental queries between tags on aggregation and partial-update tables by also merging overlapping unchanged files ([#11851](https://github.com/apache/paimon/pull/11851)) | Fix | 2026.12 |
| Made PyPaimon's aggregation merge engine retract UPDATE_BEFORE and DELETE rows like Java instead of raising NotImplementedError, and supported ignore-retract ([#12116](https://github.com/apache/paimon/pull/12116)) | Fix | 2026.12 |
| Started a new partial-update row after a removing DELETE, so stale values are not inherited by later INSERT/UPDATE_AFTER records ([#11711](https://github.com/apache/paimon/pull/11711)) | Fix | 2026.12 |
| Retracted only one matching row in keyless nested_update, preserving duplicate entries ([#11714](https://github.com/apache/paimon/pull/11714)) | Fix | 2026.12 |

</details>

<details>
<summary><b>Apache Iceberg (Rust) · 10 PRs</b></summary>

| Summary | Type | Date |
|---|---|---|
| Formatted dates and timestamps outside chrono's range like Java instead of panicking in day partition values and JSON, and read those JSON values back ([#3916](https://github.com/apache/iceberg-rust/pull/3916)) | Fix | 2026.12 |
| Fixed commits failing after the source column of a void partition field is dropped, matching Java's compatibility check ([#3919](https://github.com/apache/iceberg-rust/pull/3919)) | Fix | 2026.12 |
| Wrote nested equality-delete fields under their parent struct, preserving parent nulls like Java ([#3835](https://github.com/apache/iceberg-rust/pull/3835)) | Fix | 2026.12 |
| Applied equality deletes from an all-void partition spec globally, matching Java ([#3449](https://github.com/apache/iceberg-rust/pull/3449)) | Fix | 2026.12 |
| Kept full file_path statistics in position delete files so single-file delete matching stays correct ([#3590](https://github.com/apache/iceberg-rust/pull/3590)) | Fix | 2026.12 |
| Fixed equality delete loading for fields nested in structs, including predicate binding and NULL handling ([#3453](https://github.com/apache/iceberg-rust/pull/3453)) | Fix | 2026.11 |
| Resolved unknown delete-file sizes lazily to avoid unnecessary metadata I/O ([#3433](https://github.com/apache/iceberg-rust/pull/3433)) | Feature | 2026.11 |
| Released a positional delete file whose load fails, fixing retries and hanging concurrent loads ([#3435](https://github.com/apache/iceberg-rust/pull/3435)) | Fix | 2026.11 |
| Built the delete row selection from deleted ranges, reducing read time by up to 48% ([#3454](https://github.com/apache/iceberg-rust/pull/3454)) | Perf | 2026.10 |
| Formatted FLOAT/DOUBLE partition values like iceberg-java ([#3358](https://github.com/apache/iceberg-rust/pull/3358)) | Fix | 2026.10 |

</details>

<details>
<summary><b>Apache Iceberg (Java) · 6 PRs</b></summary>

| Summary | Type | Date |
|---|---|---|
| Backported range-based vectorized delete checks to Spark 3.5, 4.0 and 4.1 ([#18207](https://github.com/apache/iceberg/pull/18207)) | Perf | 2026.09 |
| Added `PositionDeleteIndex.forEachInRange` for vectorized delete checks; delete-check CPU down 2.6–9.3x, narrow scans 13–19% faster ([#18027](https://github.com/apache/iceberg/pull/18027)) | Perf | 2026.09 |
| Fixed Markdown formatting in the row-level deletes spec ([#13851](https://github.com/apache/iceberg/pull/13851)) | Docs | 2025.09 |
| Documented Flink table maintenance operations ([#13853](https://github.com/apache/iceberg/pull/13853)) | Docs | 2025.08 |
| Removed the MiniClusterWithClientResource dependency from Flink 1.19 and 1.20 tests ([#13165](https://github.com/apache/iceberg/pull/13165)) | Test | 2025.05 |
| Removed the MiniClusterWithClientResource dependency from Flink tests (JUnit 5 migration) ([#13021](https://github.com/apache/iceberg/pull/13021#issuecomment-2903837698)) | Test | 2025.05 |

</details>

<details>
<summary><b>Apache XTable · 4 PRs</b></summary>

| Summary | Type | Date |
|---|---|---|
| Kept table properties set on a Delta target, such as delta.enableDeletionVectors, instead of dropping them on every sync ([#1078](https://github.com/apache/incubator-xtable/pull/1078)) | Fix | 2027.01 |
| Converted Paimon TIMESTAMP columns to timestamps without time zone, so filters on Iceberg and Delta targets stop missing rows ([#1079](https://github.com/apache/incubator-xtable/pull/1079)) | Fix | 2027.01 |
| Fixed a NullPointerException in Paimon stats extraction for columns without min/max bounds ([#1069](https://github.com/apache/incubator-xtable/pull/1069)) | Fix | 2026.12 |
| Reported the file format of Paimon data files so ORC and Avro files register correctly in Iceberg tables ([#1071](https://github.com/apache/incubator-xtable/pull/1071)) | Fix | 2026.12 |

</details>

<details>
<summary><b>Apache Gravitino · 6 PRs</b></summary>

| Summary | Type | Date |
|---|---|---|
| Added the missing super.validate() call in OAuth2 token response validation ([#8376](https://github.com/apache/gravitino/pull/8376)) | Fix | 2025.09 |
| Fixed incorrect name/comment assignments in TestModelMetaService ([#8296](https://github.com/apache/gravitino/pull/8296)) | Test | 2025.08 |
| Fixed group updates that skipped non-role changes ([#8255](https://github.com/apache/gravitino/pull/8255)) | Fix | 2025.08 |
| Fixed an NPE in `EntityCombinedFileset` by initializing hidden properties ([#8238](https://github.com/apache/gravitino/pull/8238)) | Fix | 2025.08 |
| Made handling of the `managed` property null-safe ([#8144](https://github.com/apache/gravitino/pull/8144)) | Fix | 2025.08 |
| Added request validation for partition operations ([#8098](https://github.com/apache/gravitino/pull/8098)) | Fix | 2025.08 |

</details>

<details>
<summary><b>Spring Kafka · 1 PR</b></summary>

| Summary | Type | Date |
|---|---|---|
| Corrected the default retry topic KafkaTemplate bean name in the `@RetryableTopic` docs and tests ([#3543](https://github.com/spring-projects/spring-kafka/pull/3543)) | Docs | 2024.10 |

</details>

<br>

## 💡 Tech Stack

**Languages**

<p>
  <img src="assets/tech/python.svg" alt="Python" height="36" />
  <img src="assets/tech/sql.svg" alt="SQL" height="36" />
  <img src="assets/tech/java.svg" alt="Java" height="36" />
  <img src="assets/tech/scala.svg" alt="Scala" height="36" />
  <img src="assets/tech/rust.svg" alt="Rust" height="36" />
</p>

**Lakehouse & Processing**

<p>
  <img src="assets/tech/databricks.svg" alt="Databricks" height="36" />
  <img src="assets/tech/apache-spark.svg" alt="Apache Spark" height="36" />
  <img src="assets/tech/apache-iceberg.svg" alt="Apache Iceberg" height="36" />
  <img src="assets/tech/apache-paimon.svg" alt="Apache Paimon" height="36" />
  <img src="assets/tech/delta-lake.svg" alt="Delta Lake" height="36" />
  <img src="assets/tech/duckdb.svg" alt="DuckDB" height="36" />
  <img src="assets/tech/hadoop.svg" alt="Hadoop" height="36" />
  <img src="assets/tech/hive.svg" alt="Hive" height="36" />
  <img src="assets/tech/impala.svg" alt="Impala" height="36" />
</p>

**Warehouses & Databases**

<p>
  <img src="assets/tech/amazon-redshift.svg" alt="Amazon Redshift" height="36" />
  <img src="assets/tech/amazon-aurora.svg" alt="Amazon Aurora" height="36" />
  <img src="assets/tech/mysql.svg" alt="MySQL" height="36" />
  <img src="assets/tech/oracle.svg" alt="Oracle" height="36" />
</p>

**Orchestration & Lineage**

<p>
  <img src="assets/tech/apache-airflow.svg" alt="Apache Airflow" height="36" />
  <img src="assets/tech/oozie.svg" alt="Oozie" height="36" />
  <img src="assets/tech/openlineage.svg" alt="OpenLineage" height="36" />
</p>

**Cloud & Infrastructure**

<p>
  <img src="assets/tech/aws.svg" alt="AWS" height="36" />
  <img src="assets/tech/amazon-s3.svg" alt="Amazon S3" height="36" />
  <img src="assets/tech/amazon-sqs.svg" alt="Amazon SQS" height="36" />
  <img src="assets/tech/aws-glue.svg" alt="AWS Glue" height="36" />
  <img src="assets/tech/kubernetes.svg" alt="Kubernetes" height="36" />
  <img src="assets/tech/docker.svg" alt="Docker" height="36" />
  <img src="assets/tech/terraform.svg" alt="Terraform" height="36" />
  <img src="assets/tech/argo-cd.svg" alt="Argo CD" height="36" />
  <img src="assets/tech/jenkins.svg" alt="Jenkins" height="36" />
  <img src="assets/tech/infracost.svg" alt="Infracost" height="36" />
</p>

**Monitoring**

<p>
  <img src="assets/tech/prometheus.svg" alt="Prometheus" height="36" />
  <img src="assets/tech/grafana.svg" alt="Grafana" height="36" />
  <img src="assets/tech/loki.svg" alt="Loki" height="36" />
</p>
