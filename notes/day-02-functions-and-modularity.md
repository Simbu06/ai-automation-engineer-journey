# Day 02 — Functions and Modular Programming

> Learning journal | Assessment: December 11, 2026

**Outcome: 79/100 — initial assessment completed; minor revision required. Not yet cleared for Day 3.**

[Previous session](day-01-1-python-revision.md) · [Progress tracker](../PROGRESS.md)

## Learning objectives

- Write reusable functions with parameters, defaults and predictable return types.
- Separate validation, calculation, aggregation, formatting and orchestration.
- Handle empty inputs and invalid counts explicitly.
- Avoid unintended mutation and reuse business logic.
- Explain function behavior and test boundaries independently.

## Assessment record

| Assignment | Score | Feedback |
| --- | ---: | --- |
| Configurable queue filtering | 18/20 | Correct filtering; empty input should return an empty list |
| Server health calculator | 17/25 | Validate negative failed counts and validate before the zero-total branch; use exact health labels |
| Modular incident reporting | 29/35 | Original totals correct; server1 and server2 identified as unhealthy; improve reuse, mutation behavior and formatting |
| Overall | 79/100 | Minor revision required |

The three recovered task scores sum to 64/80. The remaining assessment breakdown and exact interview answers were not recovered; the overall score above is the recorded mentor score, not a newly calculated grade.

## 1. Functions, parameters and return values

A function packages a single responsibility behind an interface. Parameters are names in the definition; arguments are values passed by the caller. Defaults make common calls concise while allowing configuration.

```python
def is_delayed(delay, threshold=3):
    return delay > threshold

assert is_delayed(4)
assert not is_delayed(3)
assert is_delayed(3, threshold=2)
```

Use return to provide a result to the caller. Printing only displays a value and does not return it. A function without an explicit return returns None. Local variables belong to the function call; avoid depending on mutable global state.

Default arguments are evaluated once at definition time. Avoid a default such as items=[] when the function modifies that list. Use None and initialize a new list inside the function instead.

## 2. Assignment 1 — configurable queue filtering

The recovered learner submission used an explicit loop, extracted queueid and delay from each record, and appended IDs when delay exceeded the configurable threshold. Its empty-input branch returned None.

The mentor awarded 18/20. The main correction is a consistent list return type: callers should not have to special-case None when there are no matching queues.

### Reference solution (supplementary)

```python
def filter_delayed_queues(records, threshold=3):
    result = []
    for record in records:
        if record["delay"] > threshold:
            result.append(record["queueid"])
    return result
```

Contract: records is an iterable of dictionaries containing numeric delay and queueid. The threshold comparison is strictly greater than, not greater than or equal to. None is not a valid iterable under this reference contract; if an application accepts None, normalize or reject it explicitly.

### Dry run (synthetic input)

| Queue | Delay | Threshold | Result so far |
| --- | ---: | ---: | --- |
| Q1 | 2 | 3 | [] |
| Q2 | 3 | 3 | [] |
| Q3 | 5 | 3 | [Q3] |

```python
records = [
    {"queueid": "Q1", "delay": 2},
    {"queueid": "Q2", "delay": 3},
    {"queueid": "Q3", "delay": 5},
]
assert filter_delayed_queues(records) == ["Q3"]
assert filter_delayed_queues(records, 2) == ["Q2", "Q3"]
assert filter_delayed_queues([]) == []
assert filter_delayed_queues(records, 10) == []
```

Time O(n); output space O(k) for k matching records, with O(1) auxiliary space excluding output. Repeated IDs remain repeated unless deduplication is explicitly required.

## 3. Assignment 2 — server health calculator

The recovered submission used total, failed and threshold=90, returning a dictionary with total, success, failed, success_rate and health. The zero-total branch returned a No Data result.

Mentor feedback (17/25): reject negative failed counts, perform validation before handling zero totals, and use exact Healthy/Unhealthy labels. A zero total with a positive failed count is invalid, not simply No Data.

### Reference solution (supplementary contract)

```python
def calculate_health(total, failed, threshold=90):
    if total < 0 or failed < 0 or failed > total:
        raise ValueError("Require 0 <= failed <= total")
    if not 0 <= threshold <= 100:
        raise ValueError("Threshold must be between 0 and 100")
    success = total - failed
    if total == 0:
        rate = 0
        health = "No Data"
    else:
        rate = success / total * 100
        health = "Healthy" if rate >= threshold else "Unhealthy"
    return {
        "total": total,
        "success": success,
        "failed": failed,
        "success_rate": rate,
        "health": health,
    }
```

This example assumes integer counts and a numeric threshold; production callers should validate types at the input boundary. The threshold is inclusive in this reference example. Compare the unrounded rate; round only for display.

### Dry run

For total=20, failed=3: success=17, rate=85%, threshold=90%, health=Unhealthy. For total=10, failed=1, rate=90%, health=Healthy. For total=0, failed=0, the result is No Data, not Healthy.

```python
assert calculate_health(10, 1)["health"] == "Healthy"
assert calculate_health(20, 3)["success_rate"] == 85
assert calculate_health(0, 0)["health"] == "No Data"
for total, failed in [(0, 1), (10, -1), (-1, 0), (5, 6)]:
    try:
        calculate_health(total, failed)
    except ValueError:
        pass
    else:
        raise AssertionError("Invalid counts accepted")
```

Time and auxiliary space O(1). Validation order matters because an early return can bypass invalid-input checks.

## 4. Assignment 3 — modular incident reporting

The learner submitted a modular incident report and a main function. The mentor confirmed the original report totals and unhealthy server1/server2 classification were correct (29/35). The requested improvements were to reuse the health calculator, avoid mutating the summary while generating the report, and build readable output using newline join.

The complete original code and exact input dataset were not recovered. The following is a new illustrative reference, not a reproduction of the original submission.

```python
def summarize_servers(records, threshold=90):
    counts = {}
    for record in records:
        server = record["server"]
        total, failed = record["total"], record["failed"]
        # Validate each row before aggregation.
        calculate_health(total, failed, threshold)
        group = counts.setdefault(server, {"total": 0, "failed": 0})
        group["total"] += total
        group["failed"] += failed
    return {
        server: calculate_health(group["total"], group["failed"], threshold)
        for server, group in counts.items()
    }


def format_report(summary):
    lines = ["Server health report"]
    for server, metrics in summary.items():
        lines.append(
            f"{server}: {metrics['success_rate']:.2f}% "
            f"({metrics['health']})"
        )
    return "\n".join(lines)


def main():
    records = [
        {"server": "server1", "total": 10, "failed": 2},
        {"server": "server1", "total": 10, "failed": 1},
        {"server": "server2", "total": 10, "failed": 3},
        {"server": "server3", "total": 10, "failed": 0},
    ]
    summary = summarize_servers(records)
    print(format_report(summary))


if __name__ == "__main__":
    main()
```

Combine this snippet with the health calculator above. Synthetic output:

```text
Server health report
server1: 85.00% (Unhealthy)
server2: 70.00% (Unhealthy)
server3: 100.00% (Healthy)
```

Aggregation takes O(n+s) time and O(s) space for n records and s distinct servers. Formatting takes O(L) time and space for output length L. Aggregate counts before calculating percentages: averaging percentages from differently sized groups produces incorrect weighted rates.

### Testing side effects

```python
from copy import deepcopy

summary = summarize_servers([
    {"server": "A", "total": 10, "failed": 1}
])
before = deepcopy(summary)
assert format_report(summary) == "Server health report\nA: 90.00% (Healthy)"
assert summary == before
assert summarize_servers([]) == {}
```

A shallow copy is insufficient to detect changes inside nested dictionaries. Formatting should read data, not alter business metrics. The main guard allows functions to be imported without automatically running the workflow.

## 5. Debugging checklist

| Symptom | Likely cause | Correction |
| --- | --- | --- |
| Cannot iterate over None | Empty branch returns None | Return [] for a list-producing function |
| ZeroDivisionError | No zero-total handling | Validate, then handle zero |
| Rate above 100% | Negative failed count | Reject invalid counts |
| Invalid zero-total input accepted | Early return before validation | Validate all counts first |
| Different labels across functions | Duplicated business logic | Reuse calculate_health |
| Summary changes after formatting | Mutation of shared dictionaries | Construct output separately |
| Report appears on one line | Missing newline separator | Use "\n".join(lines) |

## 6. Interview preparation (supplementary)

**What is the difference between return and print?** Return passes a value to the caller; print writes a textual representation to an output stream.

**Why use functions?** They isolate responsibilities, enable reuse and make unit tests and maintenance easier.

**Why avoid mutable default arguments?** The default object is created once and may retain mutations between calls.

**Why validate before a zero-total return?** Otherwise invalid input such as total=0, failed=1 can be silently accepted.

**What is a side effect?** An observable change outside the returned value, such as mutating caller-owned data, writing a file or printing.

**Why use a main guard?** It separates direct execution from importing reusable functions.

**How do you calculate overall success rate across servers?** Sum successes and totals first, then divide; do not average unweighted percentages.

**How would you test a threshold?** Test just below, exactly at and just above the boundary, plus empty and invalid input.

## 7. Quick revision cheat sheet

| Pattern | Syntax or rule |
| --- | --- |
| Default parameter | def f(value, threshold=3): |
| Return consistent collection | return [] when no matches |
| Validation | raise ValueError("reason") |
| Conditional expression | "Healthy" if rate >= threshold else "Unhealthy" |
| Group initialization | counts.setdefault(key, {"total": 0, "failed": 0}) |
| Formatting | f"{rate:.2f}%" |
| Join lines | "\n".join(lines) |
| Entry point | if __name__ == "__main__": main() |

## 8. Independent revision tasks

The mentor assigned Day 2.1 before progression to Day 3: safe percentage calculator (calculate_percentage), overloaded-server detection (identify_overloaded), alert generation (generate_alert), an eight-question revision quiz, and an explanation of validation order. Exact original task specifications were not fully recovered; use the original session for submission requirements.

Supplementary practice: implement a percentage function with explicit invalid-input and zero-denominator behavior; filter a list of synthetic servers using a configurable threshold; format alerts without mutating the input; test empty inputs, invalid counts and threshold equality. Explain each choice aloud without looking at the reference.

## 9. Progress and provenance

Day 02 initial assessment is recorded as 79/100. Revision is required before Day 3. Day 2.1 submission was mentioned in retrieved session evidence, but no assessed result was available at this sync; no score or completion is assigned to it.

Recovered evidence includes the mentor's overall score, three task scores, specific corrections, original report outcome and revision requirements. Full original submissions, exact task inputs and interview-answer wording were not available. All reference implementations, synthetic data, dry runs, tests and supplementary interview questions here are newly authored revision material, not verbatim learner work. The code examples were reviewed for consistency but were not executed during this sync.
