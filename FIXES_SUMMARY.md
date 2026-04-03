# Fixes Summary

This document captures the highest-value bugs identified in the exercise and the changes made to fix them.

## 1) Search/filter correctness bug (SQL operator precedence)

- **Where:** `backend/src/main/java/com/internal/tasktracker/TaskRepository.java`  
  (also mirrored in `db/queries/search_tasks.sql` and `db/oracle/task_search_package.sql`)
- **Issue:** The original `WHERE` clause mixed `AND` and `OR` without proper grouping.  
  This caused `archived` and `status` filters to be applied inconsistently, producing incorrect results.
- **How it was found:** Code review of the query logic and comparison with expected behavior for combined search + status filtering.
- **Fix applied:** Wrapped title/description search conditions in parentheses:
  - From: `archived = FALSE AND LOWER(title) LIKE :term OR LOWER(description) LIKE :term AND ...`
  - To: `archived = FALSE AND (LOWER(title) LIKE :term OR LOWER(description) LIKE :term) AND ...`
- **Why this fix:** Ensures filters are logically correct and consistent for both title and description matches.

## 2) Artificial backend latency in search endpoint

- **Where:** `backend/src/main/java/com/internal/tasktracker/TaskController.java`
- **Issue:** Endpoint intentionally delayed each request (`Thread.sleep`) based on query length.
- **How it was found:** Review of controller request flow.
- **Fix applied:** Removed artificial delay block.
- **Why this fix:** Improves responsiveness and removes unnecessary latency affecting UX and perceived performance.

## 3) Invalid status parameter caused server errors

- **Where:** `backend/src/main/java/com/internal/tasktracker/TaskController.java`
- **Issue:** Invalid `status` values could trigger `IllegalArgumentException` when parsing enum, resulting in a server error path.
- **How it was found:** Static review and API validation.
- **Fix applied:** Added guarded parsing with `try/catch` and return `400 Bad Request` with allowed status values.
- **Why this fix:** Converts avoidable server failures into clear client-facing validation errors.

## 4) Unsafe pagination inputs

- **Where:** `backend/src/main/java/com/internal/tasktracker/TaskController.java`
- **Issue:** `page` and `pageSize` were accepted as-is; invalid values could cause odd paging behavior.
- **How it was found:** Review of pagination math.
- **Fix applied:** Normalized values:
  - `page >= 1`
  - `pageSize` clamped to `1..100`
- **Why this fix:** Prevents invalid input from producing unstable behavior and keeps API predictable.

## 5) Frontend loading/error state handling bugs

- **Where:** `frontend/src/hooks/useTasks.js`
- **Issue:**  
  - Loading state could remain stuck after failed requests.  
  - Previous errors were not reset before a new request.  
  - Rapid input changes could allow stale responses to overwrite latest UI state.
- **How it was found:** Review of async lifecycle in the hook.
- **Fix applied:**  
  - Added `AbortController` to cancel in-flight request on dependency change/unmount.  
  - Reset error before starting a fetch.  
  - Finalized loading state in `.finally()` with abort guard.
- **Why this fix:** Makes data fetching robust under rapid user interactions and prevents stale/racey updates.

## 6) API client missing cancellation support

- **Where:** `frontend/src/api.js`
- **Issue:** API helper could not receive a cancellation signal.
- **How it was found:** Needed by hook-level request cancellation.
- **Fix applied:** Extended `fetchTasks` to accept `signal` and pass it to `fetch`.
- **Why this fix:** Enables clean cancellation and prevents stale request side effects.

## 7) Pagination did not reset when filters changed

- **Where:** `frontend/src/App.jsx`
- **Issue:** If user was on a later page and changed search/status filters, page index stayed the same, often showing empty results.
- **How it was found:** State-flow review of `query`, `status`, and `page`.
- **Fix applied:** Added `handleQueryChange` and `handleStatusChange` to set page back to `1` whenever filters change.
- **Why this fix:** Aligns pagination with filter changes and improves UX consistency.

---

## Validation performed

- Backend tests: `cd backend && ./mvnw test` (pass)
- Frontend build: `cd frontend && npm run build` (pass)
- Manual API checks:
  - Invalid status returns `400` with allowed values
  - Combined query + status filtering respects correct logic
