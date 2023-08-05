# `exFetch`

- **Type:** Function
- **In Version:** All

## Description

```ts
function exFetch(input: Exclude<Parameters<typeof fetch>[0], Request>, init?: Parameters<typeof fetch>[1], options: ExFetchOptions): Promise<Response>;
```

Fetch a resource from the network with retry attempts.

## Argument

### `input`

`<Exclude<Parameters<typeof fetch>[0], Request>>` URL of the resource.

### `init`

**\[Optional\]** `<Parameters<typeof fetch>[1]>` Custom setting that apply to the request.

### `options`

**\[Optional\]** `<ExFetchOptions = {}>` Options.

## Return

`<Promise<Response>>` Response.
