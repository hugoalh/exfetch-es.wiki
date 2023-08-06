# `ExFetchOptions`

- **Type:** Interface / Type
- **In Version:** All

```ts
interface ExFetchOptions {
  /**
   * Catch up events.
   * @default undefined
   */
  event?: EventEmitter;
  /**
   * Paginate options.
   * @default {}
   */
  paginate?: ExFetchPaginateOptions;
  /**
   * Retry options.
   * @default {}
   */
  retry?: ExFetchRetryOptions;
  /**
   * Timeout of the request (include retries), by milliseconds. This only apply when have not provide `AbortSignal` in the request.
   * @default Infinity // (Disable)
   */
  timeout?: number;
}
```

> **↗️ Reference:**
>
> - [`EventEmitter`](https://nodejs.org/dist/latest/docs/api/events.html#class-eventemitter)
> - [`ExFetchEventName`](./api_type_exfetcheventname)
> - [`ExFetchPaginateOptions`](./api_type_exfetchpaginateoptions)
> - [`ExFetchRetryOptions`](./api_type_exfetchretryoptions)
