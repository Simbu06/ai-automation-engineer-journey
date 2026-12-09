# Day 01.1 — Python Revision: Nested Dictionaries and API Data

> AI Automation Engineer learning journal | 9 December 2026

**Outcome:** Passed — 97/100. Quiz: 6/6. Cleared to begin Day 2 (functions and modular programming).

**Prerequisite:** [Day 01 — Python for Automation Engineers](day-01-python-for-automation.md).

## Contents

1. [Why this revision was required](#why-this-revision-was-required)
2. [Core mental model](#core-mental-model)
3. [Practical 1: server response aggregation](#practical-1-server-response-aggregation)
4. [Practical 2: nested API extraction](#practical-2-nested-api-extraction)
5. [Debugging and safe data handling](#debugging-and-safe-data-handling)
6. [Interview preparation](#interview-preparation)
7. [Quick reference](#quick-reference)
8. [Independent revision exercises](#independent-revision-exercises)
9. [Progress and next steps](#progress-and-next-steps)

## Why this revision was required

Day 1 was assessed at 65/100. The main gap was nested dictionary aggregation: reading the metric from the outer dictionary instead of the dictionary belonging to the current queue ID. Day 1.1 tested the same skill with a new server-based grouping problem, plus extraction from a nested API response.

Learning objectives:

- Initialize a nested dictionary exactly once per group.
- Update the correct inner dictionary on repeated records.
- Calculate multiple metrics in a single loop.
- Navigate dictionaries and lists in nested API payloads.
- Handle optional fields without hiding required-field errors.
- Explain the solutions without relying on memorized code.

## Core mental model

The data path matters more than the number of brackets.

```python
result = {"server1": {"total": 3, "success": 2, "failed": 1}}

result["server1"]              # the entire group dictionary
result["server1"]["success"]   # the specific metric (2)
result.get("success", 0)       # 0, because success is not an outer key
```

Think in terms of **group → metric → value**. For API data, think in terms of **container type → next key or index**. A dictionary requires a key; a list requires an integer index or slice.

## Practical 1: server response aggregation

### Problem

Given records containing a server name and an HTTP status, create a summary containing total, success and failed counts for each server. Use a function, a nested dictionary, one loop and conditional logic. The exercise defines only status 200 as success; all other statuses count as failed.

The following practice input is reconstructed to reproduce the original expected output; exact non-200 codes and original order were not recovered.

```python
records = [
    {"server": "server1", "status": 200},
    {"server": "server2", "status": 429},
    {"server": "server1", "status": 500},
    {"server": "server3", "status": 200},
    {"server": "server2", "status": 200},
    {"server": "server1", "status": 200},
    {"server": "server3", "status": 429},
    {"server": "server2", "status": 500},
]
```

Expected output:

```python
expected = {
    "server1": {"total": 3, "success": 2, "failed": 1},
    "server2": {"total": 3, "success": 1, "failed": 2},
    "server3": {"total": 2, "success": 1, "failed": 1},
}
```

### Submitted approach and feedback

The user's function initialized metrics on the first occurrence, then incremented the appropriate server's counters for subsequent records. The grouping logic was correct. The minor issue identified was the initializer `"total": result.get('total', 1)`. The `total` key belongs to the inner dictionary, not the outer dictionary. Since a new server has exactly one current record, the initializer can simply be `"total": 1`.

This is a simplification and correctness-of-intent improvement, not a claim that the submitted solution failed the original sample. With ordinary server names, the outer lookup returned the default of 1.

### Corrected reference solution

```python
def aggregate_queues(records):
    result = {}
    for record in records:
        server = record["server"]
        status = record["status"]
        if server not in result:
            result[server] = {
                "total": 1,
                "success": 1 if status == 200 else 0,
                "failed": 1 if status != 200 else 0,
            }
        else:
            result[server]["total"] += 1
            result[server]["success"] += 1 if status == 200 else 0
            result[server]["failed"] += 1 if status != 200 else 0
    return result


assert aggregate_queues(records) == expected
```

### Cleaner initialization pattern

Initialize each group to zero, then use the same update logic for every record. This avoids duplicating the status calculation inside both branches.

```python
def aggregate_servers(records):
    result = {}
    for record in records:
        server = record["server"]
        status = record["status"]

        if server not in result:
            result[server] = {"total": 0, "success": 0, "failed": 0}

        group = result[server]
        group["total"] += 1
        if status == 200:
            group["success"] += 1
        else:
            group["failed"] += 1

    return result


assert aggregate_servers(records) == expected
```

`group = result[server]` binds another name to the same inner dictionary. Mutating `group` updates `result[server]` as well. It does not create a copy. The same idea works with `.setdefault()` when a group needs initialization.

```python
group = result.setdefault(server, {"total": 0, "success": 0, "failed": 0})
```

The line above is a drop-in alternative to the initialization and group assignment inside the loop. Do not reuse a single mutable metrics dictionary across all server keys.

### Conditional expressions

```python
increment = 1 if status == 200 else 0
```

This is equivalent to assigning 1 in an `if` block and 0 in an `else` block. It is good for short value expressions; longer decisions are often easier to read using ordinary `if/else`.

### Dry run

| Record | Server | Status | Current server metrics (total, success, failed) |
| ---: | --- | ---: | --- |
| 1 | server1 | 200 | (1, 1, 0) |
| 2 | server2 | 429 | (1, 0, 1) |
| 3 | server1 | 500 | (2, 1, 1) |
| 4 | server3 | 200 | (1, 1, 0) |
| 5 | server2 | 200 | (2, 1, 1) |
| 6 | server1 | 200 | (3, 2, 1) |
| 7 | server3 | 429 | (2, 1, 1) |
| 8 | server2 | 500 | (3, 1, 2) |

Expected O(n) time and O(k) space, where n is the number of records and k is the number of distinct servers. Every valid record must increment total and exactly one of the success/failure counters.

### Validate results with invariants

```python
summary = aggregate_servers(records)
assert sum(group["total"] for group in summary.values()) == len(records)
for group in summary.values():
    assert group["total"] == group["success"] + group["failed"]
assert aggregate_servers([]) == {}
assert aggregate_servers([{"server": "server1", "status": 429}]) == {
    "server1": {"total": 1, "success": 0, "failed": 1}
}
```

Invariants are conditions that should always hold for correct output. They can catch bugs even when the complete expected dictionary is unknown. Use assertions in tests; use explicit exceptions for essential production validation because Python can disable assertions with optimization flags.

## Practical 2: nested API extraction

### Problem and practice payload

Extract a user's name, email, second skill, account active status, plan and optional phone. The recovered values and extraction goals are preserved. The following JSON-like Python dictionary reconstructs the payload layout for practice.

```python
response = {
    "data": {
        "user": {
            "name": "Arun",
            "email": "arun@example.com",
            "skills": ["Python", "SQL", "MongoDB"],
        },
        "account": {
            "active": True,
            "plan": "premium",
        },
    },
}
```

Data tree:

```text
response (dict)
└── data (dict)
    ├── user (dict)
    │   ├── name: Arun
    │   ├── email: arun@example.com
    │   └── skills (list)
    │       ├── [0] Python
    │       ├── [1] SQL
    │       └── [2] MongoDB
    └── account (dict)
        ├── active: True
        └── plan: premium
```

### Direct extraction solution

```python
def extract_user(response):
    data = response["data"]
    user = data["user"]
    account = data["account"]

    return {
        "name": user["name"],
        "email": user["email"],
        "second_skill": user["skills"][1],
        "active": account["active"],
        "plan": account["plan"],
        "phone": user.get("phone", "Not Available"),
    }


assert extract_user(response) == {
    "name": "Arun",
    "email": "arun@example.com",
    "second_skill": "SQL",
    "active": True,
    "plan": "premium",
    "phone": "Not Available",
}
```

**Assessment feedback:** The submitted direct nested extraction approach was correct. This tested the ability to distinguish dictionary keys from list indices and to access a missing optional field using `.get()`.

### Why `[1]` returns SQL

Python lists use zero-based indexing. The first item is at index 0, the second at index 1. If the list has fewer than two elements, `skills[1]` raises `IndexError`. `.get(1)` is not a valid list method.

### Safer handling for optional fields

For an API contract where `skills` and phone are optional, explicitly handle absent, null and malformed data. Required fields should still fail visibly if the contract is broken.

```python
def extract_user_safe(response):
    data = response["data"]
    user = data["user"]
    account = data["account"]

    skills = user.get("skills")
    if skills is None:
        skills = []
    if not isinstance(skills, list):
        raise TypeError("skills must be a list")

    phone = user.get("phone")
    if phone is None:
        phone = "Not Available"

    return {
        "name": user["name"],
        "email": user["email"],
        "second_skill": skills[1] if len(skills) > 1 else "Not Available",
        "active": account["active"],
        "plan": account["plan"],
        "phone": phone,
    }
```

This is a supplementary example, not a requirement of the original exercise. In production, validate the full schema as needed (including element types and required fields). Do not assume every API uses the exact same nesting layout.

### JSON and Python objects

A JSON object is typically parsed into a Python dictionary; a JSON array becomes a list; `true`, `false`, `null` become `True`, `False`, `None`.

```python
import json

payload = json.loads('{"status": 200, "active": true}')
assert payload["active"] is True
print(json.dumps(payload, indent=2))
```

If using the third-party `requests` package, `response.json()` returns the parsed object, which could be a list, dictionary or another valid JSON value. HTTP status is accessed through `response.status_code`, not through the parsed JSON unless the payload itself contains that key. Real HTTP requests should have timeouts and explicit handling of transport, HTTP and JSON-decoding errors.

## Debugging and safe data handling

| Error or symptom | Likely explanation | What to do |
| --- | --- | --- |
| `KeyError: 'user'` | Missing required key or incorrect nesting | Inspect the parent dictionary's keys and verify the API contract |
| `IndexError: list index out of range` | List is shorter than expected | Check `len(skills)` before optional indexing |
| `TypeError: list indices must be integers or slices, not str` | Accessing a list as if it were a dictionary | Inspect type; iterate records or use a numeric index |
| `AttributeError: 'list' object has no attribute 'get'` | Calling a dictionary method on a list | Use list indexing or iteration |
| `TypeError: 'NoneType' object is not subscriptable` | Intermediate field is null | Handle null according to the schema before indexing |
| Server totals are unexpectedly reset | Reinitializing existing groups | Initialize only when the group is new |
| Missing field returns `None` despite a default | Existing value is explicitly null | Test `is None` separately |

Debugging checklist:

1. Identify the first failing expression in the traceback.
2. Print or inspect the type and structure of its immediate parent object; redact sensitive data.
3. Check dictionary keys or list length.
4. Reproduce with the smallest representative input.
5. Add a regression test before expanding the change.

**Operational caveat:** In this exercise `status != 200` means failure. In a real HTTP system, any 2xx may indicate HTTP success, 202 may mean a job is pending and domain-specific statuses may have completely different meanings. Define the classification policy before reporting server health. A 200 transport response also does not prove the business operation succeeded.

## Interview preparation

The original follow-up quiz was scored 6/6; the exact wording of its six questions was not recovered. The following questions cover the relevant concepts and are revision questions, not a verbatim transcript of the quiz.

### 1. How do you count multiple metrics for each server in a single pass?

Create a dictionary keyed by server name. Initialize the group's metrics if the server is new, then increment the total and the appropriate status metric. This gives expected O(n) runtime and O(k) memory.

### 2. Why use `result[server]["total"]` instead of `result.get("total", 0)`?

The outer dictionary contains server names, not metric names. The metric must be accessed inside the dictionary for the current server.

### 3. What does `1 if status == 200 else 0` mean?

It is a conditional expression that evaluates to 1 if the condition is true and 0 otherwise. It can be used for counter increments.

### 4. What is the difference between `KeyError` and `IndexError`?

`KeyError` means a dictionary key is missing; `IndexError` means a sequence index is out of range. Both can appear when navigating nested API data.

### 5. How do you safely extract an optional phone number from JSON?

After confirming that the parent is a dictionary, use `user.get("phone", "Not Available")`. If the API can return explicit nulls, handle `None` separately.

### 6. Can you call `.get()` on a Python list?

No. Use an index, iteration or another list operation. `.get()` is a dictionary method.

### 7. What is the difference between assigning an inner dictionary to a variable and copying it?

`group = result[server]` creates another reference to the same dictionary; modifying it changes the original. `group = result[server].copy()` creates a shallow copy, and nested mutable values may still be shared.

### 8. What happens if you call the aggregation function multiple times?

If `result = {}` is defined inside the function, every call starts with a fresh dictionary. This avoids accidentally carrying metrics from a previous run.

### 9. How would you handle missing or invalid input records?

Validate required fields and types according to the data contract. Decide whether malformed records should raise an exception, be quarantined or be counted separately. Log enough context to investigate without exposing sensitive data. Avoid silently ignoring errors.

### 10. How would you turn this into an operational report?

“I would read server response records, aggregate metrics by server in a single pass and validate that totals equal successes plus failures. I would then pass the structured summary to a separate reporting function and keep data extraction, transformation and delivery modular.”

### 11. How would you calculate success rate?

`success / total * 100` when total is positive. If total is zero, decide whether to represent the rate as unavailable rather than implying 0% success. A Python function could return `None` for an empty group.

### 12. Why use functions for extraction and aggregation?

Functions isolate transformations, make input and output explicit, and let us test the logic without calling real APIs or updating a database. This prepares for Day 2's modular programming topic.

## Quick reference

| Goal | Pattern |
| --- | --- |
| Initialize group | `if key not in result: result[key] = {...}` |
| Get group reference | `group = result[key]` |
| Increment metric | `group["total"] += 1` |
| Conditional value | `1 if condition else 0` |
| Required field | `data["key"]` |
| Optional field | `data.get("key", default)` |
| Second list element | `items[1]` |
| Optional second item | `items[1] if len(items) > 1 else None` |
| Check object type | `isinstance(value, dict)` or `isinstance(value, list)` |
| Parse JSON text | `json.loads(text)` |
| Format JSON | `json.dumps(data, indent=2)` |
| Validate a test result | `assert actual == expected` |

## Independent revision exercises

### Exercise A — Rebuild server aggregation

Without referencing earlier code, group this data and return total, success and failed counts:

```python
records_a = [
    {"server": "A", "status": 200},
    {"server": "B", "status": 429},
    {"server": "A", "status": 429},
    {"server": "B", "status": 200},
    {"server": "B", "status": 500},
]
```

Expected: A has total 2, success 1, failed 1; B has total 3, success 1, failed 2. Test the empty-input case too.

### Exercise B — API extraction with missing optional data

```python
response_b = {
    "data": {
        "user": {"name": "Maya", "email": "maya@example.com", "skills": ["Python"], "phone": None},
        "account": {"active": False, "plan": "free"},
    },
}
```

Expected: name Maya, email maya@example.com, second skill Not Available, active False, plan free and phone Not Available. Test that a missing required name raises an error, instead of returning silently corrupted output.

### Exercise C — Prepare an incident summary

Extend Exercise A with a separate `rate_limited` count for status 429 and a success-rate percentage. Keep `total == success + failed`; `rate_limited` is a subset of failed, not an extra mutually exclusive category. Expected A: 50% success and one rate-limited response; B: approximately 33.33% success and one rate-limited response.

### Exercise D — Explain the bug aloud

Given `result = {"A": {"total": 3}}`, explain why `result.get("total", 0)` is zero and how to correctly retrieve and update A's total. Then explain the average time and space complexity of your grouping solution.

## Progress and next steps

| Area | Revision outcome |
| --- | --- |
| Nested dictionary aggregation | Correct |
| Multiple metric updates | Correct |
| Nested API extraction | Correct |
| Optional field access | Correct |
| Quiz | 6/6 |
| Overall score | 97/100 |
| Readiness | Cleared for Day 2 |

Compared with Day 1, the score increased by 32 points across different assessments. This is evidence of progress on the tested concepts, not a standardized measure of mastery across all Python topics.

**Next session:** Day 2 — Functions and Modular Programming (in progress at the time of this report). Topics introduced include parameters, defaults, scope, mutable defaults, the `main` pattern and modular incident reporting. A separate report should be written after completion and assessment; no Day 2 score is assumed here.

**Record provenance:** Assessment scores, expected metrics, extracted values and the core feedback were recovered from the prior learning conversation. Exact original input order, complete submitted code and quiz wording were not fully recovered. Reference implementations, reconstructed inputs, safe-extraction examples, interview extensions and tests are provided as revision material rather than quoted as historical work.
