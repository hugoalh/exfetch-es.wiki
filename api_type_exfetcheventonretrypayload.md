# `ExFetchEventOnRetryPayload`

- **Type:** Interface / Type
- **In Version:** All

```ts
interface ExFetchEventOnRetryPayload {
  /**
   * Current attempt, begin from `1`.
   */
  attemptCurrent: number;
  /**
   * Maximum amount of attempts.
   */
  attempts: number;
  /**
   * Will retry again after this amount of time, by milliseconds.
   */
  retryAfter: number;
  /**
   * Current response status code.
   */
  statusCode: number;
  /**
   * Current response status text.
   */
  statusText: string;
}
```
