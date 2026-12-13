# Day 02.1 — Functions Revision

Assessment: **86/100 — Passed** (12 December 2026). Quiz: **8/8**. Cleared to start Day 03.

[Previous session](day-02-functions-and-modularity.md) · [Progress](../PROGRESS.md)

## Objectives

Validate inputs before arithmetic, distinguish logical and bitwise operators, return consistent types, filter nested dictionaries, and build readable alert reports without premature returns.

## 1. Safe percentage calculator

The recovered learner submission:

```python
def calculate_percentage(part, total):
    if part < 0 or total < 0 or total < part:
        return {'error': 'Invalid input'}
    if part == 0 & total == 0:
        return 0
    percentage = (part / total) * 100
    return percentage
```

The range validation is useful. The mistake is using bitwise AND (`&`) instead of logical AND (`and`). Python parses the second condition as a chained comparison involving `0 & total`; for these integer inputs it can coincidentally give the desired result, but it is not a reliable expression of the intended condition. Logical AND short-circuits, whereas bitwise AND operates on integer bits and evaluates both operands.

Reference solution (newly written; preserves the submitted error-dictionary convention and zero/zero policy):

```python
def calculate_percentage(part, total):
    if part < 0 or total < 0 or part > total:
        return {'error': 'Invalid input'}
    if part == 0 and total == 0:
        return 0
    return part / total * 100
```

| Input | Result | Reason |
| --- | --- | --- |
| 25, 100 | 25.0 | Normal percentage |
| 0, 100 | 0.0 | No successes |
| 0, 0 | 0 | Explicit business convention |
| 1, 0 | Error dictionary | Part exceeds total |
| -1, 100 | Error dictionary | Negative input |
| 101, 100 | Error dictionary | Invalid range |

Dry run: for (25, 100), all three validation predicates are false; the zero case is false; division yields 0.25, then multiplication yields 25.0. Time and auxiliary space: O(1).

For production APIs, consider raising ValueError instead of mixing numeric and dictionary return types. Validate numeric types and finite values when accepting untrusted input; the reference above assumes finite numeric counts. Zero divided by zero is mathematically undefined; returning zero is a deliberate exercise convention.

## 2. Identify overloaded servers

Recovered learner submission:

```python
def identify_overloaded(servers, threshold=80):
    results = []
    for key, value in servers.items():
        if value['cpu'] > threshold or value['memory'] > threshold:
            results.append(key)
    return results
```

This uses a default parameter, dictionary iteration, logical OR and a consistent list return. It does not mutate the input. Strict greater-than means exactly 80 is not overloaded; use greater-than-or-equal only if the requirement changes.

Illustrative example:

```python
servers = {
    'alpha': {'cpu': 91, 'memory': 50},
    'beta': {'cpu': 80, 'memory': 80},
    'gamma': {'cpu': 30, 'memory': 95},
}
assert identify_overloaded(servers) == ['alpha', 'gamma']
assert identify_overloaded({}) == []
assert identify_overloaded(servers, 95) == []
```

Dry run: alpha passes the CPU condition; beta fails both conditions; gamma passes the memory condition. The resulting list preserves dictionary iteration order. Time O(n), output space O(k) for k overloaded servers. Missing metrics raise KeyError; validate required fields at the boundary rather than silently treating missing telemetry as healthy.

## 3. Alert generation

The mentor identified empty-case handling, spacing and loop issues. Exact original submission and exercise wording were not recovered. The following is a supplementary reference pattern, not a transcript or a claim about the original expected output.

```python
def generate_alerts(servers, threshold=80):
    overloaded = identify_overloaded(servers, threshold)
    if not overloaded:
        return 'No alerts'
    lines = [f'ALERT: {name} is overloaded' for name in overloaded]
    return '\n'.join(lines)
```

Collect all alerts before returning. Returning inside a loop can skip later records. Joining lines with a newline gives predictable spacing without a trailing separator. For the illustrative servers above the output is two lines, alpha then gamma. An empty dictionary returns 'No alerts'. Time O(n + L), where L is the total output length; auxiliary space O(k + L).

## Troubleshooting checklist

- Validate invalid ranges before special-case arithmetic.
- Use and/or for boolean conditions; do not substitute bitwise operators.
- Confirm strict versus inclusive threshold semantics.
- Return an empty list for a filter with no matches.
- Keep report formatting separate from detection logic.
- Check indentation: return after the loop when aggregating all records.
- Test empty, boundary, multiple-match and invalid-input cases.
- Avoid mutating input dictionaries or logging confidential telemetry.

## Interview preparation (supplementary)

| Question | Answer |
| --- | --- |
| What is short-circuit evaluation? | and skips its right operand when the left is false; or skips it when the left is true. |
| Why validate before division? | It prevents invalid ranges and division by zero from reaching arithmetic. |
| Why use a default threshold? | It provides a standard policy while allowing callers to override it. |
| Why return an empty list? | Callers can iterate safely without special handling for None. |
| What is the complexity of server filtering? | O(n) time and O(k) output space. |
| Why separate detection and formatting? | Each function has one responsibility and can be independently tested and reused. |
| Why use join? | It inserts separators consistently and avoids repeated string concatenation. |
| What is a side effect? | An observable change beyond the return value, such as mutating input or writing a file. |

## Quick reference

```python
if invalid:
    raise ValueError('Invalid input')
if a and b:
    pass
if a or b:
    pass
for key, value in mapping.items():
    pass
report = '\n'.join(lines)
```

## Independent revision exercises

1. Rewrite the percentage calculator to raise ValueError consistently; test zero and negative inputs.
2. Extend server filtering to return the names and reasons for overload, without changing input.
3. Add a separate formatter that produces one alert per overloaded metric; test empty and multiple alerts.
4. Explain the difference between and and & using a truth table and a short-circuit example.
5. Dry-run a three-server example and explain time and space complexity.

## Assessment and next steps

The mentor assessment on December 12 recorded 86/100 and a perfect 8/8 quiz. The revision passed and Day 03 was introduced. The prior Day 02 score of 79/100 remains unchanged. Improvement: 7 points. Day 03 has not yet been verified as assessed.

## Record provenance

The score, quiz result, readiness verdict and correction themes were recovered from the mentor conversation. The first two learner submissions were recovered from the available conversation excerpt. Full alert submission, exact quiz questions, original input datasets and detailed scoring breakdown were unavailable. Reference implementations, illustrative inputs, dry runs, interview questions and exercises are supplementary. Code was reviewed but not execution-tested during this sync.
