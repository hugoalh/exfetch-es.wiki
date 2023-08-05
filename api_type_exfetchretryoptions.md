# `ExFetchRetryOptions`

- **Type:** Interface / Type
- **In Version:** All

```ts
interface ExFetchRetryOptions {
  /**
   * Maximum amount of attempts until failure.
   * @default 4
   */
  attempts?: number;
  /**
   * How much to backoff after each retry. This only apply when the endpoint have not provide any retry information in the response.
   * @default 2
   */
  backoffMultiplier?: number;
  /**
   * Custom retry condition.
   * @param {number} responseStatusCode Response status code.
   * @param {boolean} retryable Whether the response status code is retryable according to the standard HTTP status code.
   * @returns {boolean} Result.
   * @default undefined
   */
  condition?: (responseStatusCode: number, retryable: boolean) => boolean;
  /**
   * Maximum delay between attempts, by milliseconds. This only apply when the endpoint have not provide any retry information in the response.
   * @default 60000
   */
  delayMaximum?: number;
  /**
   * Initial and minimum delay between attempts, by milliseconds. This only apply when the endpoint have not provide any retry information in the response.
   * @default 1000
   */
  delayMinimum?: number;
  /**
   * Amount of jitter to introduce to the time between attempts. This only apply when the endpoint have not provide any retry information in the response.
   * @default 1 // (Full jitter)
   */
  jitter?: number;
}
```
