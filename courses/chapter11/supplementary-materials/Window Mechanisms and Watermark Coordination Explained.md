# Window Mechanisms and Watermark Coordination Explained in Detail

## 1. Overview

In streaming computing, a **window** defines a finite slice of an unbounded data stream, while a **watermark** is a logical clock measuring the progress of time. Their coordination is central to ensuring the correctness and timeliness (latency) of computation results.

This document provides an intuitive explanation of how **Tumbling Windows**, **Sliding Windows**, and **Session Windows** progress through their lifecycles (creation, triggering, merging, and cleanup) under the control of watermarks.

## 2. Window Lifecycle and Watermark Control

A watermark serves as the "starting signal" for window state transitions. A standard window lifecycle comprises the following stages:

1. **Creation**: When the first event belonging to a window arrives, the system automatically creates the window state.
2. **Triggering**: When `Watermark ≥ Window End Time`, the computation logic (such as summation or counting) is triggered.
3. **Allowed Lateness**: While `Window End Time < Watermark < Window End Time + AL`, late-arriving data can trigger corrective updates.
4. **Purging**: When `Watermark ≥ Window End Time + AL`, the window state is completely destroyed.

---

## 3. Tumbling Windows and Watermarks

### 3.1 Mechanism

Tumbling windows divide time into fixed-size, non-overlapping intervals (such as `[10:00, 10:05)`, `[10:05, 10:10)`).

- **Event membership**: Each event belongs to only one window.
- **Role of the watermark**: The watermark resembles a cutting line that advances in one direction. Whenever it passes a division point (such as 10:05:00), it declares the interval complete.

### 3.2 Intuitive Example

**Settings**: Window size of 5 minutes and watermark delay of 0 minutes (ideal case).

```text
Timeline: | 10:00 --- 10:01 --- 10:02 --- 10:03 --- 10:04 --- 10:05 --- 10:06 |
          [           Window 1 (10:00-10:05)                      ]
                                                                  ^
                                                                  |
                                                        Watermark reaches 10:05:00
                                                        --------------------------
                                                        Trigger W1 computation and output
```

**Behavior walkthrough**:

1. **10:01 Event** arrives -> W1 is created and its state is updated.
2. **10:04 Event** arrives -> W1 updates its state.
3. **Watermark advances to 10:04:59** -> W1 remains open and waits.
4. **Watermark advances to 10:05:00** -> **Trigger point**! W1 emits its result. If there is no `Allowed Lateness`, W1 is immediately destroyed.

---

## 4. Sliding Windows and Watermarks

### 4.1 Mechanism

A sliding window is defined by its **window size (Size)** and **slide interval (Slide)** (e.g., Size=10m, Slide=5m).

- **Event membership**: An event may simultaneously belong to several overlapping windows (for example, an event at 10:03 belongs to both `[09:55, 10:05)` and `[10:00, 10:10)`).
- **Role of the watermark**: A single advancement of the watermark may trigger the completion of multiple windows in succession.

### 4.2 Intuitive Example

**Settings**: Window size of 10 minutes and slide interval of 5 minutes.

```text
Timeline: | 09:55 --- 10:00 --- 10:05 --- 10:10 |
          [    W1 (09:55-10:05)    ]
                     [    W2 (10:00-10:10)   ]
                                   ^
                                   |
                         Watermark reaches 10:05:00
                         --------------------------
                               Trigger W1 completion
                               W2 continues waiting
```

**Key points**:

- When `Watermark = 10:05:00`:
  - **W1** (`09:55-10:05`) satisfies `Watermark ≥ EndTime` -> **trigger output**.
  - **W2** (`10:00-10:10`) has not ended -> **remains open**.
- **State reuse**: In the underlying implementation, the system generally does not store two complete copies of the data. Instead, it reuses slices (panes) or independently maintains aggregation results for each window, depending on the specific engine optimization (such as Flink's bucket mechanism).

---

## 5. Session Windows and Watermarks

### 5.1 Mechanism

Session windows have no fixed start or end times; instead, they are defined by a **Session Gap**. If the interval between two events reaches or exceeds the gap, they belong to different sessions.

- **Dynamic merging**: Session windows are **dynamic**. Initially, each event creates an independent session window (`[EventTime, EventTime + Gap)`).
- **Lifecycle mechanism**:
  1. **Data-driven merging**: When a new event arrives, if its time range overlaps an existing window (i.e., `New Event Time < Existing Window End Time`), window merging (Merge) is triggered and the window end time is extended.
  2. **Watermark-driven finalization**: The watermark determines when to stop waiting for merges. Only when `Watermark ≥ Window End Time` does the system consider the session completely finished and stop accepting new mergeable data (unless it is late).

### 5.2 Intuitive Example

**Settings**: Session Gap = 5 minutes.

**Step 1: E1 (10:01) arrives**
The system creates window **W1** `[10:01, 10:06)`.

```text
Event:  E1(10:01)
Window: [------- W1 (10:01 ~ 10:06) -------]
```

**Step 2: E2 (10:03) arrives**
The initial window for E2 is `[10:03, 10:08)`. The system detects that it overlaps W1 and **merges** them into a new window **W_New** `[10:01, 10:08)`.

```text
Event:  E1(10:01)   E2(10:03)
Window: [----------- W_New (10:01 ~ 10:08) -----------]
```

**Step 3: The watermark advances to 10:07**
(Note: Watermark advancement is driven by subsequently arriving new data. Assume data from other users or later events has arrived, causing the system watermark to advance to 10:07.)
`Watermark (10:07) < W_New.End (10:08)`. The window continues waiting and emits no output.

**Step 4: The watermark advances to 10:08**
(Subsequent events continue arriving, and the watermark eventually reaches 10:08.)
`Watermark (10:08) ≥ W_New.End (10:08)`.
**Trigger point**! The system assumes that no more data arriving before 10:08 will fill the gap (without considering Allowed Lateness), and emits the W_New result.

### 5.3 Key Characteristic: "Indefinite" Extension Due to Continuous Activity

**Question**: If this user remains continuously active and sends an event every minute, what happens to the window?

**Answer**: The window **keeps growing** until the user stops being active for longer than the gap.

1. **Mechanism**: As long as the new event's `EventTime` falls within `[Current Window Start, Current Window End)` (in effect, `EventTime < Current Window End`), it overlaps and merges with the existing window, updating the window end time to `NewEventTime + Gap`.
2. **Observed behavior**: If Gap = 5 minutes and the user performs an action every minute, the window end time is continually postponed (`+1m`). Although the watermark advances, it never catches up with the continually receding window end time.
3. **Result**: Only when the user actually stops performing actions for more than 5 minutes does the window end time stop changing, allowing the watermark eventually to catch up and trigger closure.
   - _Engineering tip_: For exceptionally long sessions (such as continuous viewing), production systems typically use a **PurgingTrigger** or custom Trigger to emit intermediate results periodically, preventing excessive state size or data latency.

### 5.4 Key Question: Why Can Other Users' Events Advance the Current User's Watermark?

**Question**: I am processing User A's window. Why does the arrival of an event from User B advance User A's watermark?

**Answer**: Because a watermark is generally a **stream-level** or **partition-level** global clock, rather than a clock for an individual key.

1. **Shared clock mechanism**:

   - Imagine a classroom (the stream), with User A and User B as students sitting inside.
   - The watermark is a **clock** hanging on the blackboard.
   - Whenever someone (User B) enters and says "It is now 10:07", the teacher moves the clock to 10:07.
   - When User A looks up at the clock, they also see that it is now 10:07.

2. **Why this design is necessary** (preventing starvation):
   - If watermarks were isolated by key, once User A stopped sending data (went offline), User A's watermark would stagnate indefinitely.
   - **Consequence**: User A's window could never close, and its state would remain in memory indefinitely, causing a memory leak.
   - **Using global progress**: By reusing the progress of the entire stream (advanced by active users B, C, D...), the system can determine that time has indeed elapsed and safely close windows belonging to inactive users.

---

## 6. Summary Comparison of Mechanisms

| Characteristic | Tumbling Window | Sliding Window | Session Window |
| :--------------------- | :------------------ | :------------------ | :---------------------- |
| **Window boundaries** | Fixed, non-overlapping | Fixed, potentially overlapping | **Dynamic**, data-driven |
| **Event membership** | 1 window | N windows | Initially 1, subsequently merged |
| **Watermark trigger condition** | `WM ≥ Fixed End Time` | `WM ≥ Fixed End Time` | `WM ≥ Dynamic End Time` |
| **Interaction complexity** | Low | Medium | **High** (involves merging and recomputation) |

## 7. References

[1] Apache Flink. "Windows." Flink Documentation. [Online]. Available: https://nightlies.apache.org/flink/flink-docs-stable/docs/dev/datastream/operators/windows/

[2] Akidau, T., et al. "The Dataflow Model: A Practical Approach to Balancing Correctness, Latency, and Cost in Massive-Scale, Unbounded, Out-of-Order Data Processing." _Proceedings of the VLDB Endowment_, vol. 8, no. 12, pp. 1792-1803, 2015.
