# `exFetch`

- **Type:** Function
- **In Version:** All

•

- ```ts
  function exFetch(input: Exclude<Parameters<typeof fetch>[0], Request>, init?: Parameters<typeof fetch>[1], options: ExFetchOptions = {}): Promise<Response>;
  ```

  Fetch a resource from the network with retry attempts.

  - **Parameter `input`:** URL of the resource.
  - **Parameter `init`:** Custom setting that apply to the request.
  - **Parameter `options`:** Options.
  - **Return:** Response.

> **↗️ Reference:**
>
> - [`ExFetchOptions`](./api_type_exfetchoptions)
