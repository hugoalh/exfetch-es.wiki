# `ExFetch`

- **Type:** Class
- **In Version:** All

Extend `fetch`.

## Constructor

- ```ts
  new ExFetch(options: ExFetchOptions = {}): ExFetch;
  ```
  
  Create a new `fetch` instance.
  
  - **Parameter `options`:** Options.

> **🔗 Link:**
>
> - [`ExFetchOptions`](./api_type_exfetchoptions)

## Instance Method

### `fetch`

- ```ts
  fetch(input: Exclude<Parameters<typeof fetch>[0], Request>, init?: Parameters<typeof fetch>[1]): Promise<Response>;
  ```
  
  Fetch a resource from the network with retry attempts.
  
  - **Parameter `input`:** URL of the resource.
  - **Parameter `init`:** Custom setting that apply to the request.
  - **Return:** Response.

### `fetchPaginate`

- ```ts
  fetchPaginate(input: Exclude<Parameters<typeof fetch>[0], Request>, init?: Parameters<typeof fetch>[1], optionsOverride: ExFetchPaginateOptions = {}): Promise<Response[]>;
  ```
  
  Fetch paginate resources from the network with retry attempts; Not support GraphQL.
  
  - **Parameter `input`:** URL of the first page of the resources.
  - **Parameter `init`:** Custom setting that apply to each request.
  - **Parameter `optionsOverride`:** Options.
  - **Return:** Responses.

> **🔗 Link:**
>
> - [`ExFetchPaginateOptions`](./api_type_exfetchpaginateoptions)

## Static Method

### `fetch`

- ```ts
  static fetch(input: Exclude<Parameters<typeof fetch>[0], Request>, init?: Parameters<typeof fetch>[1], options: ExFetchOptions = {}): Promise<Response>;
  ```
  
  Fetch a resource from the network with retry attempts.
  
  - **Parameter `input`:** URL of the resource.
  - **Parameter `init`:** Custom setting that apply to the request.
  - **Parameter `options`:** Options.
  - **Return:** Response.

> **🔗 Link:**
>
> - [`ExFetchOptions`](./api_type_exfetchoptions)

### `fetchPaginate`

- ```ts
  static fetchPaginate(input: Exclude<Parameters<typeof fetch>[0], Request>, init?: Parameters<typeof fetch>[1], options: ExFetchOptions = {}): Promise<Response[]>;
  ```
  
  Fetch paginate resources from the network with retry attempts; Not support GraphQL.
  
  - **Parameter `input`:** URL of the first page of the resources.
  - **Parameter `init`:** Custom setting that apply to each request.
  - **Parameter `options`:** Options.
  - **Return:** Responses.

> **🔗 Link:**
>
> - [`ExFetchOptions`](./api_type_exfetchoptions)
