# Day 03 — Python Comprehensions, Sets, Tuples & Generators

**AI Automation Engineer learning journey | Session closed: 16 December 2026 (IST)**  
**Result: 89/100 — PASS (threshold: 80)**  
**Status:** Completed; eligible for Day 4. Planned duration: 120 minutes; actual duration not recorded. Learning involved additional guided revision. This is a self-contained revision and interview guide, not a production deployment guide.

## Contents
- [Assessment and learning history](#assessment-and-learning-history)
- [Concepts and syntax](#concepts-and-syntax)
- [Practical 1 — Comprehensions](#practical-1--comprehensions)
- [Practical 2 — Queue reconciliation](#practical-2--queue-reconciliation)
- [Practical 3 — Composite-key aggregation](#practical-3--composite-key-aggregation)
- [Practical 4 — Generators](#practical-4--generators)
- [Interview revision](#interview-revision)
- [Final debugging assessment](#final-debugging-assessment)
- [Testing and revision checklist](#testing-and-revision-checklist)
- [Continuation handoff](#continuation-handoff)

## Assessment and learning history

| Formal component | Score | Notes |
|---|---:|---|
| Practical 1 | 25/25 | Correct comprehensions |
| Practical 2 | 21/25 | Set logic correct; incorrect percentage and validation |
| Practical 3 | 25/25 | Correct final code after guided preparation |
| Practical 4 | 7/10 | Initially yielded status, not queueid |
| Technical interview | 8/10 | Hashability, difference vs subset, composite key precision |
| Final code quality / edge cases | 3/5 | Partial answers; one fully correct |
| **Total** | **89/100** | **Pass** |

Original formal scores are preserved after corrections. Supplementary results do not add to the 100-mark total. Practical 3 is graded for functional correctness after guidance, not a claim of unaided mastery.

| Supplementary checkpoint | Result |
|---|---:|
| Interview targeted revision | 5/5 |
| Composite keys knowledge | 8/8 |
| Single-value aggregation | 10/10 |
| Nested dictionaries knowledge | 8/8 |
| Nested dictionary aggregation (Stage 2) | 10/10 |
| Dictionary-to-list transformation (Stage 3) | 10/10 |
| Generator knowledge | 6/6 |
| **Subtotal** | **57/57** |
| Percentage correction attempt 1 | 6/8 |
| Percentage correction attempt 2 | 7/8 |
| Percentage correction attempt 3 | 8/8 after mentor fixes indentation; assisted |
| Generator coding correction | 10/10 |

Prior formal history (as recorded in the mentorship conversation): initial 56%, Day 1 65%, Day 1.1 97%, Day 2 79%, Day 2.1 86%, Day 3 89%. These are training scores, not external certifications.

## Concepts and syntax

### Comprehensions

```python
numbers = [1, 2, 3, 4]
squares = [n * n for n in numbers]               # [1, 4, 9, 16]
evens = [n for n in numbers if n % 2 == 0]        # [2, 4]
labels = ['even' if n % 2 == 0 else 'odd' for n in numbers]
lookup = {n: n * n for n in numbers}             # dict comprehension
unique = {n % 2 for n in numbers}                # set comprehension
lazy = (n * n for n in numbers)                  # generator expression
```

The filter `if` after the loop excludes items; the conditional expression before the loop chooses a value for every item. A dictionary comprehension overwrites an earlier value if the same key appears again. Set comprehensions eliminate duplicates. Avoid complex nested comprehensions when a normal loop is easier to debug. Empty list/dictionary/set comprehensions return `[]`, `{}`, and `set()` respectively.

### Sets

Sets hold unique hashable elements. They are unordered; use `sorted()` for deterministic report lists.

| Operation | Method | Operator | Meaning |
|---|---|---|---|
| Intersection | `A.intersection(B)` | `A & B` | common elements |
| Difference | `A.difference(B)` | `A - B` | in A, not B |
| Union | `A.union(B)` | `A \| B` | all unique elements |
| Symmetric difference | `A.symmetric_difference(B)` | `A ^ B` | exclusive to either |
| Subset | `A.issubset(B)` | `A <= B` | Boolean membership test |
| Superset | `A.issuperset(B)` | `A >= B` | Boolean membership test |

```python
A = {1, 2, 3, 4}
B = {2, 4, 5}
assert A - B == {1, 3}
assert A & B == {2, 4}
assert not A.issubset(B)
A.discard(99)  # no error if absent
# A.remove(99)  # KeyError if absent
```

`set()` creates an empty set; `{}` creates an empty dictionary. Set method forms can accept other iterables in many cases; operators generally require sets. Difference is directional. Set membership is O(1) average under normal hash-table behavior.

### Tuples, hashability and composite keys

A tuple is an ordered, immutable sequence. A one-element tuple requires a trailing comma: `(1001,)`. A tuple can serve as a dictionary key if every element is hashable. A tuple containing a list is not hashable. A hash is a value used by hash tables to locate entries efficiently; equality is also checked, so matching hashes alone do not prove equality.

```python
key = (1001, 306)
queueid, websitecode = key
assert (1001, 306) != (1001, 311)
assert (1001, 306) != (306, 1001)
assert (1001, 306) != ('1001', 306)
# hash((1001, [306]))  # TypeError
```

A composite key combines multiple fields to identify a logical group. Using just queueid can overwrite or mix different websites. `(queueid, websitecode)` preserves both dimensions. For more dimensions use e.g. `(hotel_id, checkin_date, source)` if those fields are the business group. Validate types and normalize consistently before grouping. The same key can identify several raw records; it identifies the group, not necessarily a unique raw row.

```python
groups = {(1001, 306): 500, (1001, 311): 700}
assert groups[(1001, 306)] == 500
```

For PostgreSQL, a composite primary key can enforce uniqueness on a combination of columns; MongoDB can use a compound unique index. Unlike the Python aggregation dictionary, those enforce stored-record uniqueness. Tuple dictionary keys are not valid JSON object keys; transform to rows before serializing.

### Nested dictionaries and unpacking

```python
result = {}
key = (1001, 306)
if key not in result:
    result[key] = {'total_count': 0, 'occurrences': 0}
result[key]['total_count'] += 500
result[key]['occurrences'] += 1
for key, value in result.items():
    queueid, websitecode = key
    print(queueid, websitecode, value['total_count'])
# Equivalent nested unpacking:
for (queueid, websitecode), value in result.items():
    print(queueid, websitecode, value['occurrences'])
```

`.keys()` yields keys through a view, `.values()` values, `.items()` key-value pairs. Initialize a nested dictionary only when a group is new. Update each metric for every record. Do not reset counters each iteration or put `occurrences` at the outer dictionary level.

### Generators

```python
def numbers():
    yield 10
    yield 20

g = numbers()
assert next(g) == 10
assert list(g) == [20]
assert next(g, None) is None
```

A generator function contains `yield`; calling it returns a generator without immediately executing its body. `next()` resumes execution until another yield or termination. Exhaustion raises `StopIteration` (or returns a supplied default). A generator is single-pass. `yield from` delegates iteration to an iterable. `return` terminates a function; inside a generator it ends iteration. `yield` produces an object and suspends execution, preserving local state.

| Syntax | Behavior |
|---|---|
| `return [x for x in data]` | Eager list |
| `yield x` in a loop | Individual values, lazy |
| `yield [x for x in data]` | One entire list object, built when execution reaches yield |
| `yield from (x for x in data)` | Individual values, lazy |
| `return (x for x in data)` | Returns generator expression from an ordinary function |

Generators avoid building an additional result list, but the original input may still be fully in memory. Stream database cursors, file lines or API pages for end-to-end memory improvements. `list(g)` materializes remaining items.

## Practical 1 — Comprehensions

### Input and requirements

```python
records = [
    {'queueid': 1001, 'status': 200, 'delay': 1},
    {'queueid': 1002, 'status': 429, 'delay': 4},
    {'queueid': 1003, 'status': 500, 'delay': 6},
    {'queueid': 1004, 'status': 200, 'delay': 2},
    {'queueid': 1005, 'status': 429, 'delay': 5},
    {'queueid': 1006, 'status': 202, 'delay': 7},
]
```

Return successful queueids (status 200), delayed queueids (strictly greater than threshold), unique statuses and a queueid-to-status lookup. Use comprehensions, no append. Learner submission, with formatting normalized only:

```python
def analyze_records(records, threshold=3):
    successful = [queue['queueid'] for queue in records if queue['status'] == 200]
    delayed = [queue['queueid'] for queue in records if queue['delay'] > threshold]
    unique_statuses = {status['status'] for status in records}
    status_lookup = {queue['queueid']: queue['status'] for queue in records}
    return {
        'successful': successful,
        'delayed': delayed,
        'unique_statuses': unique_statuses,
        'status_lookup': status_lookup
    }
```

Expected default result:

```python
{
    'successful': [1001, 1004],
    'delayed': [1002, 1003, 1005, 1006],
    'unique_statuses': {200, 429, 500, 202},
    'status_lookup': {1001: 200, 1002: 429, 1003: 500, 1004: 200, 1005: 429, 1006: 202}
}
```

At threshold 5, delayed = `[1003, 1006]`; threshold 7 yields none. Empty input yields empty collections. Duplicate queueid in lookup keeps the last status. O(n) average time and O(n) result space. Four passes still O(n). No functional mistakes; use `queue` rather than `status` as the iteration variable for the set comprehension if desired.

## Practical 2 — Queue reconciliation

Input:

```python
scheduled = [1001, 1002, 1003, 1004, 1005, 1006, 1006]
processed = [1002, 1003, 1005, 1007, 1003]
```

Original learner submission:

```python
def calculate_percentage(part, total):
    if part <= 0 or total <= 0:
        return 0.0
    result = ((total - part) / total) * 100
    return result


def reconcile_queues(scheduled, processed):
    total_scheduled = set(scheduled)
    total_processed = set(processed)
    completed = sorted(total_scheduled.intersection(total_processed))
    pending = sorted(total_scheduled - total_processed)
    unexpected = sorted(total_processed - total_scheduled)
    completion_rate = calculate_percentage(len(completed), len(total_scheduled))
    return {
        'total_scheduled': len(total_scheduled),
        'total_processed': len(total_processed),
        'completed': completed,
        'pending': pending,
        'unexpected': unexpected,
        'completion_rate': completion_rate
    }
```

Set operations and return structure were correct. The formula calculates remaining percentage rather than completed percentage for positive inputs. The sample 3/6 coincidentally gives 50% either way. For 8/10 it incorrectly produces 20%. The initial validation also silently treats negative values as zero and doesn't reject part > total.

### Correction history

1. First revision used correct `part / total`, but `part <= 0 or total <= 0 or part > total` rejected valid zero cases; 6/8 tests.
2. Second revision used `< 0` but forgot a zero-denominator guard; `(0, 0)` raised `ZeroDivisionError`; 7/8 tests.
3. Third revision added `if total == 0: return 0.0`, but had inconsistent indentation (`if` indented three spaces). The mentor corrected indentation. All logical requirements satisfied after assisted fix. Independent retention still needs verification.

Corrected reference implementation:

```python
def calculate_percentage(part, total):
    if part < 0 or total < 0 or part > total:
        raise ValueError('Invalid input')
    if total == 0:
        return 0.0
    return (part / total) * 100


def reconcile_queues(scheduled, processed):
    scheduled_set = set(scheduled)
    processed_set = set(processed)
    completed = sorted(scheduled_set & processed_set)
    return {
        'total_scheduled': len(scheduled_set),
        'total_processed': len(processed_set),
        'completed': completed,
        'pending': sorted(scheduled_set - processed_set),
        'unexpected': sorted(processed_set - scheduled_set),
        'completion_rate': calculate_percentage(len(completed), len(scheduled_set))
    }
```

Expected result:

```python
{
    'total_scheduled': 6, 'total_processed': 4,
    'completed': [1002, 1003, 1005],
    'pending': [1001, 1004, 1006], 'unexpected': [1007],
    'completion_rate': 50.0
}
```

Zero denominator returning 0.0 for `(0, 0)` is a reporting convention, not a mathematical definition. Reject invalid inputs before checking zero. Unexpected queues must not increase completion rate. Complexity: set creation and operations O(n+m) average; sorting adds O(k log k) for each result size k. Space O(n+m).

| Percentage inputs | Expected |
|---|---|
| (8, 10) | 80.0 |
| (10, 10) | 100.0 |
| (0, 10) | 0.0 |
| (0, 0) | 0.0 |
| (12, 10), (-2, 10), (2, -10), (2, 0) | ValueError |

## Practical 3 — Composite-key aggregation

### Input

```python
queue_records = [
    {'queueid': 1001, 'websitecode': 306, 'count': 500},
    {'queueid': 1001, 'websitecode': 306, 'count': 700},
    {'queueid': 1002, 'websitecode': 306, 'count': 300},
    {'queueid': 1001, 'websitecode': 311, 'count': 200},
    {'queueid': 1003, 'websitecode': 306, 'count': 400},
    {'queueid': 1003, 'websitecode': 306, 'count': 600},
]
```

### Initial learning attempt (not graded as final)

```python
def aggregate_queues(records):
    result = {}
    for record in records:
        key = (record['queueid'], record['websitecode'])
        if key not in result:
            result[key] = record['count']
            result['occurrences'] = 1
        else:
            result[key] += record['count']
            result['occurrences'] += 1
    return result
```

The outer `occurrences` key is shared between groups and reset for new groups. It must be a nested field for each key. Return type also needs to be a list of dictionaries.

### Mini-practical: single-value accumulation (10/10)

```python
def aggregate_errors(records):
    result = {}
    if not records:
        return result
    for record in records:
        server = record['server']
        status = record['status']
        key = (server, status)
        if key not in result:
            result[key] = 0
        result[key] += record['count']
    return result
```

Input server/status/count: server1/429/10, server1/429/20, server1/202/5, server2/429/15, server2/202/8. Expected `{('server1', 429): 30, ('server1', 202): 5, ('server2', 429): 15, ('server2', 202): 8}`. Empty input naturally returns `{}` even without explicit guard. Alternative update: `result[key] = result.get(key, 0) + record['count']`.

### Stage 2: nested dictionaries (10/10, guided)

```python
def aggregate_stage2(records):
    result = {}
    for record in records:
        key = (record['queueid'], record['websitecode'])
        if key not in result:
            result[key] = {'total_count': 0, 'occurrences': 0}
        result[key]['total_count'] += record['count']
        result[key]['occurrences'] += 1
    return result
```

The original Stage 2 function was named `aggregate_queues`; renamed here only to avoid collisions in runnable examples. First record initializes `(1001, 306)` with zeros then updates to 500/1. Second record skips initialization and updates to 1200/2. Different websitecodes remain separate. Occurrences count records, even records with count zero.

### Stage 3: transformation (10/10, guided)

```python
def transform_results(aggregated):
    output = []
    for key, value in aggregated.items():
        queueid, websitecode = key
        row = {
            'queueid': queueid,
            'websitecode': websitecode,
            'total_count': value['total_count'],
            'occurrences': value['occurrences']
        }
        output.append(row)
    return output
```

Each item in `.items()` is a pair `((queueid, websitecode), nested_dict)`. Unpack the first tuple into two names and extract the other metrics from the nested dictionary. The final list is appropriate for CSV/JSON/reporting. Empty dict naturally returns `[]`.

### Final learner submission (25/25 after guided preparation)

```python
def aggregate_queues(records):
    result = {}
    for record in records:
        key = (record['queueid'], record['websitecode'])
        if key not in result:
            result[key] = {
                'total_count': 0,
                'occurrences': 0
            }
        result[key]['total_count'] += record['count']
        result[key]['occurrences'] += 1
    return [
        {
            'queueid': queueid,
            'websitecode': websitecode,
            'total_count': value['total_count'],
            'occurrences': value['occurrences']
        }
        for (queueid, websitecode), value in result.items()
    ]
```

Expected output:

| queueid | websitecode | total_count | occurrences |
|---:|---:|---:|---:|
| 1001 | 306 | 1200 | 2 |
| 1002 | 306 | 300 | 1 |
| 1001 | 311 | 200 | 1 |
| 1003 | 306 | 1000 | 2 |
| | Total | 2700 | 6 |

The output is a list of dictionaries with the four named fields, in first-seen group order. The learner reported difficulty with the return comprehension. Write the normal Stage 3 loop first, then convert to `[expression for item in iterable]`. Nested unpacking `for (queueid, websitecode), value in result.items()` is equivalent to `for key, value in result.items(): queueid, websitecode = key`. Complexity: O(n+k) average time, O(k) space, k unique groups. Production input validation for missing fields, inconsistent ID types, negative counts or huge datasets was outside the assignment.

## Practical 4 — Generators

Using the Practical 1 input, produce queueids whose HTTP status is at least 400, preserving order without creating an intermediate list.

Original learner submission (7/10):

```python
def generate_failed_queues_original(records):
    for record in records:
        if record['status'] >= 400:
            yield record['status']
```

It yields `[429, 500, 429]`, not `[1002, 1003, 1005]`. The filter and generator are correct but the selected field is wrong. The original function name is suffixed here to preserve both versions.

Corrected learner versions (10/10 supplementary):

```python
def generate_failed_queues(records):
    for record in records:
        if record['status'] >= 400:
            yield record['queueid']


def generate_failed_queues_v2(records):
    yield from (
        record['queueid']
        for record in records
        if record['status'] >= 400
    )
```

Version 2 formatting normalized; original extra indentation was syntactically valid. Both produce:

```python
failed = generate_failed_queues(records)
print(next(failed))  # 1002
print(next(failed))  # 1003
print(list(failed))  # [1005]
```

Why not `yield [record['queueid'] for record in records if record['status'] >= 400]`? That yields one complete list, and `list(generator)` returns a nested list. Use parentheses with `yield from` for lazy individual values. Filtering is O(n) total time, O(1) additional result storage when consumed one by one (input and consumer storage excluded).

## Interview revision

| Question | Learner answer (condensed) | Marks | Interview-ready answer |
|---|---|---:|---|
| List comprehension and when avoid? | Concise creation with loop/condition; avoid complex logic | 1.25 | Creates a list by evaluating an expression over an iterable, optionally filtering; avoid if readability suffers. |
| List vs generator expression? | All data vs one at a time | 1.25 | Eager list vs lazy iterator; generator avoids building result list. |
| List key? Every tuple hashable? | List mutable/unhashable; tuple immutable/hashable | 0.75 | Lists unhashable; a tuple is hashable only if every element is hashable. |
| remove vs discard? | remove raises if absent; discard safe | 1.25 | `remove` raises `KeyError` if missing; `discard` leaves set unchanged. |
| Identify missing queues? | `issubset()` | 0 | Convert IDs to sets and take directional difference; subset returns Boolean. |
| Exhausted generator? | StopIteration | 1.25 | `next(g)` raises `StopIteration`; default can be supplied. |
| Return vs yield? | return terminates; yield suspends | 1.25 | yield produces object and preserves state until resumed; return ends function. |
| Composite key use? | Same queueid has multiple data | 1 | Combine fields when one identifier cannot identify a group, e.g. queueid and websitecode. |
| **Total** | | **8/10** | |

Supplementary quiz revision: invalid key `(1001, [306, 311])`; difference `A-B`; subset test true when all A members exist in B; absent discard no error; composite `(queueid, websitecode)` (5/5). Composite keys quiz (8/8): multiple fields, unequal differing fields, valid integer tuple, update existing value, unpacking, 500+700=1200, tuple order matters, more than two fields permitted. Nested dictionaries quiz (8/8): integer initialization, inner occurrence field, update inner count, initialize only absent key, increment every record, `.items()`, unpack tuple, transform after aggregation. Generator quiz (6/6): yield list as one object, nested list from `list()`, parentheses generator expression, `yield from` individual values, StopIteration, input memory remains.

## Final debugging assessment

| Question | Learner answer (condensed) | Score | Full answer |
|---|---|---:|---|
| Identify division-by-zero input and exception | Add `if total == 0: return 0.0` | 0.5 | `(0,0)` passes validation, then raises `ZeroDivisionError`; handle zero denominator after invalid-input checks. |
| Explain unconditional initialization bug | Add `if key not in result:` | 0.5 | Resetting on every iteration loses previous counts and occurrences. Initialize only new keys. |
| Predict `list()` of generator yielding `[10,20,30]` | `[[10, 20, 30]]` | 1 | Correct; a single list object is yielded. |
| Boundary current/expected/correction | `status >= 400` | 0.5 | Current `[3]`, expected `[2,3]`, replace `>` with `>=`. |
| Why one test insufficient + three cases | Need edge cases | 0.5 | One sample can mask a bug. (8,10)=80.0, (0,0)=0.0, (12,10) raises ValueError. |
| **Total** | | **3/5** | |

Partial-credit rubric selected by mentor: half for correct repair/general principle without requested explanation/output/test cases; full for complete answer. Main gap: answering all parts of requirements, not simply supplying a patch.

## Testing and revision checklist

- [ ] Read every requirement and write down expected fields, types, boundaries and return shape.
- [ ] Manually calculate an example that is not symmetric (e.g. 8/10, not just 3/6).
- [ ] Test empty, zero, normal, boundary and invalid inputs as appropriate.
- [ ] Check duplicate groups, distinct group dimensions, count conservation and occurrence conservation.
- [ ] Confirm generator output is the queueid, not status, and test exhaustion.
- [ ] Execute code, compare actual output to expected, and confirm formatting/indentation.
- [ ] Explain root cause, observed behavior and correction before submitting.

### Independent retention exercises (not yet assessed)

1. Write a percentage calculator from scratch, then create tests for all eight inputs listed above. Explain why validation must precede zero handling.
2. Group API results by `(server, websitecode, status)` and calculate count and occurrences. Return a list of dictionaries, include zero-count rows, assert conservation. Use a fresh dataset so the exercise tests retention rather than copying.
3. Write a generator filtering by a caller-supplied threshold, yield identifiers, and test first two values, remainder and exhaustion.
4. Explain set difference vs subset without notes. Give an example in both directions.
5. Turn the aggregation loop into a list comprehension only after the explicit loop works. Explain nested unpacking aloud.

### Compact cheat sheet

```python
[x for x in data if condition]                 # list
{x for x in data}                              # set
{k: v for k, v in pairs}                        # dict
(x for x in data)                              # generator expression
A & B; A - B; A | B; A ^ B                      # sets
key = (field1, field2)                          # composite key
if key not in groups:
    groups[key] = {'total_count': 0, 'occurrences': 0}
groups[key]['total_count'] += count
groups[key]['occurrences'] += 1
for (field1, field2), metrics in groups.items():
    pass
```

The snippets in the cheat sheet are syntax patterns; variables must be defined before use.

## Continuation handoff

Day 3 is complete. Continue with Day 4 in the established AI Automation roadmap; the exact Day 4 topic was not independently recovered in this session, so retrieve the master roadmap instead of inventing a topic. Maintain the 80% threshold and preserve original assessment scores separately from corrections. Prioritize independent testing, requirement comprehension, and retesting the percentage calculator and aggregation on fresh datasets. Time taken was not recorded for submitted practicals. The dedicated journey repository sync is an existing workflow; this file is ready for GitHub, but creation of this local report alone does not prove a remote commit.

## Verification performed when preparing this report

Executed extracted Python reference/submission code blocks locally and checked assertions. Counts below refer to this report-generation run, not a claim that earlier chat assessments executed code.

| Check group | Passed |
|---|---:|
| Practical 1 | 5 |
| Corrected percentage | 8 |
| Corrected reconciliation | 7 |
| Practical 3 | 8 |
| Stage 2 + 3 | 8 |
| Corrected generators | 10 |
| Generator consumption | 2 |
| Original generator bug reproduced | 1 |
| **Total** | **49** |

All assertions passed. The original generator bug was reproduced intentionally. This verifies the documented scenarios, not arbitrary malformed inputs or production readiness.
