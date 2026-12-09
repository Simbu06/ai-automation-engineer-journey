# Day 01 — Python for Automation Engineers

> AI Automation Engineer learning journal | 8–9 December 2026

**Session outcome:** Initial assessment: 65/100. Tasks 1 and 2 passed; Task 3 partially correct. Additional revision was required before progressing to Day 2. See [Day 01.1 — Revision](day-01-1-python-revision.md) for the follow-up assessment.

## Contents

1. [Learning objectives](#learning-objectives)
2. [Python collections](#python-collections)
3. [Dictionary access and counting](#dictionary-access-and-counting)
4. [Nested dictionaries and aggregation](#nested-dictionaries-and-aggregation)
5. [Practical assignments and solutions](#practical-assignments-and-solutions)
6. [Mistakes and debugging](#mistakes-and-debugging)
7. [Interview preparation](#interview-preparation)
8. [Quick reference](#quick-reference)
9. [Revision practice](#revision-practice)
10. [Progress and next steps](#progress-and-next-steps)

## Learning objectives

- Choose the appropriate Python collection for an automation problem.
- Remove duplicate identifiers while preserving their original order.
- Count status codes from a stream of records.
- Aggregate multiple rows into one summary per queue ID.
- Understand dictionary key behavior, hashability and average-case time complexity.
- Explain the logic independently in an interview, not merely reproduce working code.

These skills are foundations for parsing API responses, summarizing operational logs, detecting failed jobs and preparing reports from database records.

## Python collections

| Type | Ordered? | Mutable? | Duplicates? | Typical automation use |
| --- | --- | --- | --- | --- |
| `list` | Yes | Yes | Yes | API records, job lists, log entries |
| `tuple` | Yes | No (its slots cannot be reassigned) | Yes | Fixed coordinates, compound keys when hashable |
| `set` | No guaranteed iteration order | Yes | No | Membership checks, duplicate detection |
| `dict` | Yes, insertion order in Python 3.7+ | Yes | Unique keys; values may repeat | Grouping, configuration, JSON objects |

### Lists

A list stores a sequence of objects. Indexing starts at zero.

```python
queueids = [1001, 1002, 1001]
queueids.append(1003)
print(queueids[0])    # 1001
print(queueids[-1])   # 1003
print(queueids[:2])   # [1001, 1002]
```

`append()` adds one object; `extend()` appends the elements of an iterable. `remove()` deletes the first matching value (raises `ValueError` if absent); `pop()` removes and returns an item by index (last by default). Use `len()` for the number of elements. A list is useful when order matters or repeated entries must be retained.

### Tuples

```python
endpoint = ("server1", 200)
server, status = endpoint
```

Tuples are immutable sequences: `endpoint[0] = "server2"` would raise `TypeError`. A tuple is hashable only if all its elements are hashable. A tuple can still contain a mutable object, such as a list, so tuple immutability is not deep immutability.

### Sets

```python
seen = set()         # {} would create an empty dictionary
seen.add(1001)
seen.add(1001)
seen.add(1002)
assert len(seen) == 2
assert 1001 in seen
```

A set stores distinct hashable elements. It supports average O(1) membership checks because it uses hashing. It is not faster merely because it removes duplicates. `list(set(values))` is suitable if the output order is irrelevant, but it does not guarantee preservation of the original order.

Useful operations: `a | b` (union), `a & b` (intersection), `a - b` (difference), `a.discard(value)` (remove without an error if absent).

### Dictionaries

```python
record = {"queueid": 1001, "status": 200, "count": 500}
print(record["queueid"])  # 1001
record["status"] = 429   # update existing key
record["server"] = "server1"  # add new key

for key, value in record.items():
    print(key, value)
```

Dictionaries map unique, hashable keys to values. Reassigning an existing key replaces its old value; it does not raise `KeyError`.

```python
counts = {200: 1}
counts[200] = 4
assert counts == {200: 4}
```

A list cannot be a dictionary key because it is mutable and unhashable. Integers, strings and tuples of hashable values can be keys. A compound grouping key such as `(server, queueid)` is useful when queue IDs may overlap across servers.

## Dictionary access and counting

### `dict[key]` versus `dict.get(key, default)`

```python
record = {"queueid": 1001, "count": 500}
print(record["count"])                 # 500
print(record.get("count", 0))          # 500
print(record.get("status"))            # None
print(record.get("status", "Unknown")) # Unknown
# record["status"] would raise KeyError
```

Use direct indexing when a field is required and a missing value is a data error. Use `.get()` for genuinely optional fields or when initializing a counter. `.get()` does not insert the default into the dictionary, nor does it replace an existing `None` value.

### Frequency counting pattern

```python
counts = {}
for status in [200, 429, 200]:
    counts[status] = counts.get(status, 0) + 1
assert counts == {200: 2, 429: 1}
```

| Step | Incoming status | Counter after update |
| --- | --- | --- |
| 1 | 200 | `{200: 1}` |
| 2 | 429 | `{200: 1, 429: 1}` |
| 3 | 200 | `{200: 2, 429: 1}` |

The expression first reads the current value (or zero), adds one, then stores the result under the status key.

## Nested dictionaries and aggregation

A nested dictionary contains dictionaries as values. It is useful when each unique key needs multiple metrics.

```python
result = {
    1001: {"total_count": 500, "occurrences": 1},
    1002: {"total_count": 300, "occurrences": 1},
}
print(result[1001]["total_count"])  # 500
result[1001]["total_count"] += 700
result[1001]["occurrences"] += 1
```

The outer key identifies the group. The inner key identifies the metric. In the example, `result[1001]` returns the inner dictionary. `result[1001]["total_count"]` returns its numeric value.

**General grouping algorithm:**

1. Start with an empty dictionary.
2. Iterate through the records once.
3. Read the grouping key and the relevant values.
4. If the key is new, initialize the group's metrics.
5. Otherwise update the metrics of that exact group.
6. Return the complete summary, including groups that occurred only once.

## Practical assignments and solutions

### Task 1 — Remove duplicate queue IDs

**Original input:**

```python
queueids = [1001, 1002, 1001, 1003, 1004, 1002, 1005, 1001]
```

**Expected result:** `[1001, 1002, 1003, 1004, 1005]`

**Beginner solution:**

```python
def unique_queueids(queueids):
    result = []
    for queueid in queueids:
        if queueid not in result:
            result.append(queueid)
    return result
```

The loop is correct and preserves order. However, each membership test may scan the list, so this approach is O(n²) in the worst case when most values are distinct.

**More scalable solution:**

```python
def unique_queueids_fast(queueids):
    seen = set()
    result = []
    for queueid in queueids:
        if queueid not in seen:
            seen.add(queueid)
            result.append(queueid)
    return result
```

The set is used only for membership; the list preserves output order. Expected time O(n), auxiliary space O(k), where k is the number of distinct identifiers. An idiomatic alternative for hashable values is `list(dict.fromkeys(queueids))`.

**Assessment feedback:** The submitted loop was correct. The additional `list(set(a))` approach removes duplicates but does not guarantee original order. Prefer the set-plus-list solution when both speed and ordering are important.

### Task 2 — Count HTTP status codes

The original expected output was `{200: 4, 429: 3, 500: 2, 202: 1}`. The following practice input is reconstructed to match those totals; the exact original sequence was not recovered.

```python
statuses = [200, 429, 500, 200, 202, 429, 200, 500, 429, 200]


def count_statuses(statuses):
    result = {}
    for status in statuses:
        result[status] = result.get(status, 0) + 1
    return result


assert count_statuses(statuses) == {200: 4, 429: 3, 500: 2, 202: 1}
```

**Assessment feedback:** The submitted `.get()` counting solution was correct.

Alternative from the standard library:

```python
from collections import Counter

counts = dict(Counter(statuses))
```

Automation context: HTTP 200 means OK, 202 means Accepted (processing may not be complete), 429 means Too Many Requests and 500 means Internal Server Error. Status interpretation depends on the API contract; do not treat every non-200 response as an application failure outside an exercise that explicitly defines it that way.

### Task 3 — Aggregate queue counts and occurrences

The original expected totals are preserved below. These practice rows reconstruct the original result; the precise original row values and ordering were not recovered.

```python
records = [
    {"queueid": 1001, "count": 500},
    {"queueid": 1002, "count": 300},
    {"queueid": 1001, "count": 700},
    {"queueid": 1003, "count": 200},
    {"queueid": 1002, "count": 400},
    {"queueid": 1004, "count": 100},
]


def aggregate_queues(records):
    result = {}
    for record in records:
        queueid = record["queueid"]
        count = record["count"]
        if queueid not in result:
            result[queueid] = {
                "total_count": count,
                "occurrences": 1,
            }
        else:
            result[queueid]["total_count"] += count
            result[queueid]["occurrences"] += 1
    return result


expected = {
    1001: {"total_count": 1200, "occurrences": 2},
    1002: {"total_count": 700, "occurrences": 2},
    1003: {"total_count": 200, "occurrences": 1},
    1004: {"total_count": 100, "occurrences": 1},
}
assert aggregate_queues(records) == expected
```

**Dry run for queue 1001:** First row creates `{"total_count": 500, "occurrences": 1}`. The next row for 1001 updates its own metrics to `{"total_count": 1200, "occurrences": 2}`. No other queue is modified.

| Queue ID | Total count | Occurrences | Additional duplicate occurrences |
| --- | ---: | ---: | ---: |
| 1001 | 1200 | 2 | 1 |
| 1002 | 700 | 2 | 1 |
| 1003 | 200 | 1 | 0 |
| 1004 | 100 | 1 | 0 |

Here, occurrences counts all rows; additional duplicate occurrences means `occurrences - 1`. Always define which convention a report uses. Expected time O(n), space O(k) for k distinct queue IDs.

## Mistakes and debugging

### Main mistake from the assessment: updating the wrong dictionary level

The submitted Task 3 used an outer dictionary lookup resembling `result.get("total_count", ...)`. This is a scope-of-data error, not a failure of `.get()` itself.

```python
result = {1001: {"total_count": 500, "occurrences": 1}}
print(result.get("total_count", 0))        # 0: wrong level
print(result[1001].get("total_count", 0))  # 500: correct level
result[1001]["total_count"] += 700        # correct update
```

When the outer dictionary contains numeric queue IDs, it has no outer `"total_count"` key. Reading that key returns the default, which can silently discard earlier totals. Access the group first, then the metric.

### Other traps

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Duplicates disappear but ordering changes | `list(set(values))` | Set for membership plus list for order |
| `KeyError` on a new group | Access before initialization | Initialize when key is absent |
| Incorrect occurrence count | Resetting to 1 on every row | Initialize once, increment thereafter |
| `TypeError: unhashable type: 'list'` | List used as a dictionary key | Use a hashable identifier or tuple |
| Only first group appears | `return` indented inside loop | Return after processing all rows |
| Counts grow across separate function calls | Shared mutable state | Initialize the result inside each function |

When stuck, inspect `print(record)`, `print(queueid)`, `print(result)` at each iteration. Check the expected output manually with two rows belonging to the same group. Avoid logging credentials or sensitive production records.

### Edge-case tests

```python
assert unique_queueids_fast([]) == []
assert unique_queueids_fast([1001, 1001]) == [1001]
assert count_statuses([]) == {}
assert aggregate_queues([]) == {}
assert aggregate_queues([{"queueid": 1, "count": 0}]) == {
    1: {"total_count": 0, "occurrences": 1}
}
assert aggregate_queues([
    {"queueid": 1, "count": 3}, {"queueid": 1, "count": 4}
]) == {1: {"total_count": 7, "occurrences": 2}}
```

These functions assume valid records. For real input, explicitly decide how to handle missing keys, nulls, strings instead of numbers, invalid identifiers and negative counts. Do not silently assume a missing count is zero unless the business contract allows that.

## Interview preparation

The first five questions reflect the original assessment topics; answers below are corrected explanations. The remaining questions are additional practice.

### 1. What happens when the same dictionary key is assigned twice?

The last value replaces the previous value. There is no `KeyError` from reassignment. A `KeyError` occurs when directly reading a key that does not exist (or performing certain operations such as deleting a missing key).

### 2. What is the difference between `d[key]` and `d.get(key)`?

`d[key]` raises `KeyError` for a missing key. `d.get(key)` returns `None` or an explicitly supplied default. Neither changes the dictionary merely by reading it.

### 3. Why is membership in a set usually faster than membership in a list?

A set uses a hash table, giving average O(1) membership. A list may need to compare every element, giving O(n) worst-case membership.

### 4. Can a list be a dictionary key?

No. Lists are unhashable. A dictionary key must be hashable and satisfy the hashing/equality contract. A tuple of integers or strings can be used as a compound key.

### 5. What is the time complexity of dictionary lookup?

Average O(1) for lookup, insertion and update, assuming ordinary hashing behavior; worst-case lookup can be O(n). The original assessment answer of O(log n) was incorrect.

### 6. How do you remove duplicates without losing order?

Use a set to track previously seen elements and append only unseen elements to a list. Expected O(n) time and O(k) space. `dict.fromkeys` is an alternative for hashable items.

### 7. How do you group records by queue ID and sum a count?

Use a dictionary keyed by queue ID. Each value holds the running total and number of occurrences. Initialize each group once and update the corresponding inner dictionary on every later occurrence.

### 8. What is the difference between `Counter` and a nested dictionary?

`Counter` is designed for frequency counts of hashable objects. A nested dictionary lets each group hold multiple independent metrics, such as total records, successes, failures and elapsed time.

### 9. What does O(n) mean in this exercise?

If there are n records, the loop visits each once and uses expected constant-time dictionary operations. Runtime therefore grows approximately linearly with the number of records. The dictionary grows with the number of unique groups, not necessarily the total number of input rows.

### 10. How would you apply this to an automation project?

“I can process queue records from an API or database, group them by queue ID, sum each queue's workload and count repeated occurrences. I can then use the summary for operational reporting, while validating missing fields and keeping the grouping logic separate from external database operations.”

## Quick reference

| Operation | Syntax | Average / typical complexity |
| --- | --- | --- |
| Read list item | `values[i]` | O(1) |
| Search list | `x in values` | O(n) |
| Append list item | `values.append(x)` | Amortized O(1) |
| Check set membership | `x in seen` | Average O(1) |
| Add to set | `seen.add(x)` | Average O(1) |
| Read dictionary key | `d[key]` or `d.get(key)` | Average O(1) |
| Update dictionary | `d[key] = value` | Average O(1) |
| Count occurrences | `d[key] = d.get(key, 0) + 1` | Average O(1) per item |
| Update nested count | `d[group][metric] += amount` | Average O(1) per item |

## Revision practice

Redo these without looking at the solutions. Then verify against assertions.

- **Easy:** Deduplicate `[9, 41, 9, 34, 41]` in order. Expected `[9, 41, 34]`.
- **Easy:** Count `[200, 200, 429, 500, 429]`. Expected `{200: 2, 429: 2, 500: 1}`.
- **Medium:** Aggregate records `[{"queueid": 7, "count": 10}, {"queueid": 8, "count": 5}, {"queueid": 7, "count": 20}]`. Expected group 7: total 30, occurrences 2; group 8: total 5, occurrences 1.
- **Medium:** Extend Task 3 with a `duplicate_occurrences` metric defined as occurrences minus one.
- **Challenge:** Group by `(server, queueid)` so identical queue IDs on different servers do not merge. Test both overlapping and distinct identifiers.

Suggested revision: review the cheat sheet, solve one grouping task from scratch, then verbally explain dictionary complexity and missing-key behavior. Repeat after 1, 3 and 7 days as a suggested study routine, not as a recorded activity.

## Progress and next steps

| Area | Initial assessment |
| --- | --- |
| Ordered duplicate removal | Passed; improve membership efficiency |
| Status-code counting | Passed |
| Nested aggregation | Partially correct; wrong dictionary level |
| Dictionary key and lookup theory | Needed revision |
| Overall score | 65/100 |

The initial assessment was completed, but mastery had not yet been demonstrated. Day 01.1 was assigned to strengthen nested dictionaries, hashing concepts and API extraction. The follow-up score is recorded separately rather than replacing the original score.

**Record provenance:** Session topics, assessment score, expected outputs and reported mistakes were recovered from the prior learning conversation. Some input sequences and all full reference implementations were reconstructed or newly written for revision, not represented as verbatim original submissions. Interview extensions and edge-case tests are supplementary study material.
