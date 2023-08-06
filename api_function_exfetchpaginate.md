# `exFetchPaginate`

- **Type:** Function
- **In Version:** All

•

- ```ts
  function exFetchPaginate(input: Exclude<Parameters<typeof fetch>[0], Request>, init?: Parameters<typeof fetch>[1], options: ExFetchOptions = {}): Promise<Response[]>;
  ```
  
  Fetch paginate resources from the network with retry attempts; Not support GraphQL.
  
  - **Parameter `input`:** URL of the first page of the resources.
  - **Parameter `init`:** Custom setting that apply to each request.
  - **Parameter `options`:** Options.
  - **Return:** Responses.

> **↗️ Reference:**
>
> - [`ExFetchOptions`](./api_type_exfetchoptions)
