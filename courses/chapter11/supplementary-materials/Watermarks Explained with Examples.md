# Watermarks: Intuitive Explanations and Examples

## 1. Background and Theoretical Connections

- As supplementary course material, this article explains intuitively how **watermarks (event-time watermarks)** **advance window progress and convergence** in the presence of **out-of-order data**, and how they work with **Allowed Lateness (AL)** and **Side Output** to **handle late and excessively late events**.
- **Theoretical reference**: See [Introduction to Streaming Computing from ETL](../Introduction%20to%20Streaming%20Computing%20from%20ETL.md#2312-%E6%97%B6%E9%97%B4%E8%AF%AD%E4%B9%89%E5%A4%84%E7%90%86%E6%97%B6%E9%97%B4-vs-%E4%BA%8B%E4%BB%B6%E6%97%B6%E9%97%B4), which covers formal modeling of event time and processing time and the theoretical foundations of watermark mechanisms.

Overview of motivation and risks

- **Background**: Real-world data pipelines experience network jitter, device clock errors, asynchronous data collection, and multi-source merging (such as joins across multiple Kafka topics). Event arrival order often differs from occurrence order. Unified batch and stream processing requires consistent definitions for offline reruns and near-real-time monitoring.
- **Requirements**:
  - Establish when a window can safely close and produce results (avoiding indefinite waiting or premature closure).
  - Maintain consistent and reproducible event-time definitions (consistent with offline batch-processing results).
  - Control state retention and cleanup costs to avoid excessive state growth.
  - Establish clear and controllable strategies for late and excessively late events (updates/side output).
- **Risks of not using watermarks**:
  - Indeterminate window closure (premature data loss or prolonged absence of results, resulting in SLA violations).
  - Inconsistent definitions (processing-time windows are affected by system load, are difficult to reproduce, and cannot align with event-time definitions).
  - Uncontrolled state growth (lack of cleanup boundaries causes state expansion, affecting stability and cost).
  - Multi-source merging problems (lack of unified progress leads to frequent recomputation or stalls, and fluctuating results).
  - Uncontrolled updates (without standardized late-update handling, downstream idempotency and transactional implementation become difficult).

## 2. Quick Overview of Core Concepts

- **Event Time**: The business time at which an event occurs in the source system.
- **Processing Time**: The system time at which the computation engine actually processes an event.
- **Ingestion Time**: The time at which an event is collected and enters the data system.
- **Watermark**: The computation engine's conservative estimate of event-time progress, commonly defined as `maxObservedEventTime - upper delay bound`.
- **Allowed Lateness (AL)**: The additional time during which a window can still accept late events for supplementary updates after the watermark has determined that it can close.
- **Side Output**: Late events exceeding the allowed lateness no longer enter the main window result channel; instead, they enter a separate output for auditing or compensatory processing.

## 3. Example of Out-of-Order Events and Window Convergence

**1. Scenario settings**:

- Window size of 5 minutes, window `W1 = [10:00:00, 10:05:00)`; upper bound on out-of-order delay `L = 2 minutes` (watermark strategy); allowed lateness `AL = 1 minute`.
- Event arrival sequence (event times are in parentheses):
  - E01 (event time 10:01:00) arrives at 10:01:10 (normal).
  - E03 (event time 10:03:00) arrives at 10:04:20 (out of order: arrival order differs from event-time order).
  - EX (event time 10:07:00) arrives at 10:07:10 (subsequent event: advances the watermark to trigger window closure).
  - E02 (event time 10:02:00) arrives at 10:07:20 (late: supplementary update within AL after window closure).
  - Labeling convention: `E01/E02/E03` are numbered in ascending event-time order; `EX` denotes a subsequent demonstration event (its event time is after the end of the current window, and it advances the watermark to trigger window closure).
  - Concise classification:
    **Out of order** means arrival order differs from event-time order;
    **Late** means `Watermark ≥ Window End Time` upon arrival, but the event remains within `AL`;
    **Excessively late** means beyond `AL`, entering `Side Output`.
- **`maxEvt`**: The maximum event time observed so far (compared by event time).
- **`Watermark`**: The system's conservative estimate of event-time progress, commonly calculated as `maxEvt - L`; it advances only and never moves backward.
- **`W1`**: Window interval `10:00:00-10:05:00`, with left-closed, right-open semantics (includes 10:00:00 but excludes 10:05:00).
- **`AL`**: Allowed lateness duration (the time after initial window closure during which late-event updates are still accepted).

**2. Watermark advancement and window behavior rules**:

- **Closure rule**: When `Watermark ≥ Window End Time`, trigger the initial window computation and closure.
- **Update rule**: Late events arriving within `AL` supplement and update the closed window (potentially producing update/retraction and recomputation outputs).
- **Cleanup rule**: When `Watermark > Window End Time + AL`, the window is finalized and its state is cleaned up; excessively late events enter `Side Output`.
- **Multi-source merging**: In multi-input scenarios, the system watermark is the minimum watermark across all input streams to ensure safe advancement.

**3. Maximum event-time advancement and watermarks (step-by-step demonstration)**:

1. Current ingestion time 10:01:10; observe E01 (event time 10:01:00).

   - `maxEvt = 10:01:00`, `Watermark = maxEvt - L = 10:01:00 - 2 minutes = 9:59:00`
   - W1 (10:00:00-10:05:00) has not yet closed (`Watermark < 10:05:00`).

2. Current ingestion time 10:04:20; observe E03 (event time 10:03:00).

   - `maxEvt = 10:03:00`, `Watermark = 10:03:00 - 2 minutes = 10:01:00`
   - W1 remains unclosed (`Watermark < 10:05:00`).

3. Current ingestion time 10:07:10; observe EX (event time 10:07:00).

   - `maxEvt = 10:07:00`, `Watermark = 10:07:00 - 2 minutes = 10:05:00`
   - Trigger the initial computation of W1 (`Watermark ≥ 10:05:00`); the window remains open and enters the allowed lateness period (AL = 1 minute).

4. Current ingestion time 10:07:20; observe E02 (event time 10:02:00).

   - `maxEvt remains 10:07:00`, `Watermark = 10:07:00 - 2 minutes = 10:05:00`, still within `AL`. W1 permits a supplementary update (update the aggregation/re-emit results with an update identifier; downstream systems must use idempotency or transactions to avoid duplicate effects).

5. Subsequently ingested events cause `Watermark > 10:05:00 + AL` (for example, `maxEvt` rises to 10:08:10 → `Watermark = 10:06:10 > 10:06:00 (= 10:05:00 + AL)`).
   - W1 is finalized and its state is cleaned up; later events arriving thereafter enter `Side Output` and no longer affect the definitions of the main results or reporting consistency.

**Tips**:

- **Difference between triggering and closure**:
  - **Initial triggering**: When `Watermark ≥ Window End Time`, trigger window computation and emit results, but **retain the state**.
  - **Complete closure**: When `Watermark ≥ Window End Time + AL`, **clean up the state** and close the window (subsequent data enters side output).
- **Risk of watermark stagnation**: Watermark advancement depends on the **event time of new data**, independently of **system time**.
  - **Observed behavior**: If a data source stops emitting data, the watermark stops advancing, and the window can remain open indefinitely (even if considerable system time has passed).
  - **Solution**: In production environments, configure an **Idle Source Policy** to force watermark advancement when no data is available.
- **Data consistency**: Update outputs during AL should carry version identifiers and be combined with downstream idempotent writes or transactional commits to avoid errors caused by duplicate computations.

## 4. Flink Example (Event Time + Watermarks + Allowed Lateness)

```scala
// Example environment: Flink DataStream API (Scala)
// Objective: Aggregate by user ID and 5-minute event-time windows, allow 1 minute of lateness, and route excessively late events to side output.

case class UserEvent(userId: String, eventTime: java.time.Instant, value: Long)

val watermarkStrategy =
  WatermarkStrategy
    .forBoundedOutOfOrderness(java.time.Duration.ofMinutes(2)) // Out-of-order delay bound L = 2m
    .withTimestampAssigner((e: UserEvent, _: Long) => e.eventTime.toEpochMilli)

val input: DataStream[UserEvent] = env
  .fromSource(kafkaSource, watermarkStrategy, "user-events") // Bind the watermark strategy

val lateTag = new OutputTag[UserEvent]("late-events") {}

val result = input
  .keyBy(_.userId)
  .window(TumblingEventTimeWindows.of(Time.minutes(5))) // 5-minute tumbling window
  .allowedLateness(Time.minutes(1))                      // Allowed lateness AL = 1m
  .sideOutputLateData(lateTag)                           // Route excessively late events to side output
  .reduce(
    (a, b) => UserEvent(a.userId, a.eventTime, a.value + b.value)
  )

val mainSink = result.addSink(/* Production database sink: idempotency or two-phase commit */)
val lateSink = result.getSideOutput(lateTag).addSink(/* Side output: auditing or compensation channel */)
```

Key points:

- `forBoundedOutOfOrderness` uses a bounded-out-of-orderness watermark strategy, setting the upper bound on out-of-order delay (typically estimated from historical latency distributions).
- `allowedLateness` and `sideOutputLateData` work together to ensure that window results can be updated within a reasonable lateness interval while excessively late events are isolated for compensatory processing.
- The sink layer must use two-phase commit or idempotent writes to achieve end-to-end exactly-once semantics.

## 5. Spark Example (Structured Streaming Watermarks)

```scala
// Objective: Calculate statistics using event-time windows in Spark Structured Streaming,
//            configure watermarks and windows, and handle late data.

val spark = SparkSession.builder().appName("WatermarkDemo").getOrCreate()
import spark.implicits._

val df = spark.readStream
  .format("kafka")
  .option("kafka.bootstrap.servers", "k1:9092,k2:9092")
  .option("subscribe", "user-events")
  .load()
  .selectExpr("CAST(value AS STRING)")
  .as[String]
  .map(parseToEvent) // Parse JSON into rows containing event_time

val withWatermark = df
  .withWatermark("event_time", "2 minutes") // Out-of-order delay bound L = 2m

val agg = withWatermark
  .groupBy(
    window($"event_time", "5 minutes"),
    $"user_id"
  )
  .agg(sum($"value").as("sum_value"))

val query = agg.writeStream
  .outputMode("update")
  .option("checkpointLocation", "/chk/watermark-demo")
  .format("console")
  .start()
```

Key points:

- `withWatermark` declares the upper bound on watermark delay for the event-time column. When the watermark exceeds the window end time, the window is cleaned up, reducing state usage.
- Spark's late-data handling differs from Flink's `allowedLateness` mechanism; window update and data retention strategies must be validated against the specific business scenario.

## 6. Engineering Recommendations

- Observation and modeling: Select the upper bound on watermark delay using latency distributions (P50/P95/P99). Different topics/business keys may use differentiated strategies, which must be dynamically adjusted according to latency distributions.
- Consistency of definitions: Define all windows and metrics using event-time semantics; standardize time zones and temporal precision (UTC, milliseconds).
- Latency and cost: The greater the `allowedLateness`, the longer the state retention period. Optimize this in conjunction with state backend capabilities and costs.
- Fault tolerance and consistency: Coordinate checkpoints with two-phase commit/idempotent writes to ensure end-to-end exactly-once semantics; incorporate side output into auditing and compensation workflows.
- Monitoring and alerts: Continuously monitor watermark advancement, state size, late-event rate, and recomputation rate, and dynamically adjust parameters.

## 7. Common Misconceptions and Remedies

- Misconception: The more conservative the watermark, the safer it is. Remedy: Excessively conservative watermarks significantly delay window convergence and result production; configure differentiated settings based on latency distributions.
- Misconception: Allowed lateness simply means waiting a little longer. Remedy: Clearly define the semantics and downstream visibility of supplementary updates, include update identifiers, and implement idempotent writes.
- Misconception: Event time matters only in real-time scenarios. Remedy: Offline reruns and near-real-time analysis should also use event time to ensure consistent definitions and reproducibility.

## 8. References

[1] Apache Flink. "Event Time and Watermarks." Flink Documentation. Accessed: Dec. 12, 2025. [Online]. Available: https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/event-time/watermarks/

[2] Apache Spark. "Handling late data and watermarking." Spark Structured Streaming Programming Guide. Accessed: Dec. 12, 2025. [Online]. Available: https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html#handling-late-data-and-watermarking

[3] Chandy, K. M., & Lamport, L. "Distributed Snapshots: Determining Global States of Distributed Systems." ACM Transactions on Computer Systems, vol. 3, no. 1, pp. 63–75, 1985.

> Note: The example data and time settings in this article are instructional examples intended to illustrate the engineering mechanisms of watermark advancement, window closure, and late-event handling. They are not actual production metrics.
