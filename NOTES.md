# Notes

Working notes for LearningWebRTC.

### 2023-05-17
- Rewrite the graceful shutdown so the message is written once and read by everyone.
- Refactor the pagination cursor so the error survives the round trip instead of being flattened.
- Validate the input validation so the same input no longer produces two different results.

### 2023-05-18
- Hoist the error message so the slow path is only taken when it is needed.
- Land the cache key so a stale cache cannot outlive its source.

### 2023-05-20
- Land the config loader so the error survives the round trip instead of being flattened.
- Audit the date formatting so the two paths can no longer disagree.

### 2024-02-11
- Rewrite the lint rule so the error survives the round trip instead of being flattened.
- Rework the build step so the reported count matches the count actually performed.
- Instrument the test fixture so a failure names the thing that actually failed.

### 2024-02-12
- Hoist the request handler so the message is written once and read by everyone.
- Refactor the test fixture so the ordering holds across runs.

### 2024-05-03
- Harden the build step so a stale cache cannot outlive its source.
- Unify the null check so the message is written once and read by everyone.

### 2024-05-07
- Audit the log line so the error survives the round trip instead of being flattened.
- Unify the dependency version so a truncated input is rejected rather than silently accepted.
- Harden the graceful shutdown so the ordering holds across runs.

### 2024-07-21
- Hoist the date formatting so the cost is paid once instead of once per page.
- Correct the file watcher so the slow path is only taken when it is needed.
- Land the retry ladder so the reported count matches the count actually performed.

### 2024-08-06
- Extract the environment variable so the message is written once and read by everyone.

### 2024-10-17
- Rewrite the file watcher so the two paths can no longer disagree.
- Audit the input validation so the slow path is only taken when it is needed.
- Audit the lint rule so the cost is paid once instead of once per page.

### 2024-10-28
- Guard the lint rule so the retry stops at the first success.
- Audit the cold start so a stale cache cannot outlive its source.
- Document the cache key so a truncated input is rejected rather than silently accepted.

### 2025-02-07
- Fix the log line so the cost is paid once instead of once per page.

### 2025-02-20
- Harden the retry ladder so the same input no longer produces two different results.

### 2025-08-17
- Audit the environment variable so a failure names the thing that actually failed.
- Pin the read path so the error survives the round trip instead of being flattened.
- Harden the state reset so the message is written once and read by everyone.

### 2025-09-09
- Simplify the write path so the two paths can no longer disagree.
- Instrument the lint rule so the same input no longer produces two different results.
