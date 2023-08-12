# `ExFetchPaginateOptions`

- **Type:** Interface / Type
- **In Version:** All

```ts
interface ExFetchPaginateOptions {
  /**
   * Maximum amount of pages to paginate.
   * @default Infinity
   */
  count?: number;
  /**
   * Custom link up to the next page, useful for the endpoints which not correctly return an absolute or relative URL.
   * @param {URL} currentURL URL of the current page.
   * @param {HTTPHeaderLink} currentHeaderLink Header link of the current page.
   * @returns {URL} URL of the next page.
   */
  linkUpNextPage?: (currentURL: URL, currentHeaderLink: HTTPHeaderLink) => URL;
  /**
   * Amount of time to pause between pages resource request, by milliseconds.
   * @default 0 // (Disable)
   */
  pause?: number;
  /**
   * Whether to throw an error when the latest page response provide an invalid HTTP header link.
   * @default true
   */
  throwOnInvalidHeaderLink?: boolean;
}
```
