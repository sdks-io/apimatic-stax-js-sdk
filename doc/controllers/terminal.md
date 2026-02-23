# Terminal

Terminal signature operations

```ts
const terminalApi = new TerminalApi(client);
```

## Class Name

`TerminalApi`

## Methods

* [Post Terminal Signature](../../doc/controllers/terminal.md#post-terminal-signature)
* [Get Terminal Signature](../../doc/controllers/terminal.md#get-terminal-signature)
* [Put Terminal Signature](../../doc/controllers/terminal.md#put-terminal-signature)


# Post Terminal Signature

```ts
async postTerminalSignature(
  body: PostTerminalSignatureRequestBodyJson,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`PostTerminalSignatureRequestBodyJson`](../../doc/models/post-terminal-signature-request-body-json.md) | Body, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const body: PostTerminalSignatureRequestBodyJson = {
  signature: 'string',
  transactionId: '2b27b12d-62c9-4de8-837c-b2d3152f887b',
};

try {
  const response = await terminalApi.postTerminalSignature(body);

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Get Terminal Signature

```ts
async getTerminalSignature(
  id: string,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const id = 'fb540612-06e6-42d6-ad42-ace30430040e';

try {
  const response = await terminalApi.getTerminalSignature(id);

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```


# Put Terminal Signature

```ts
async putTerminalSignature(
  id: string,
  body?: PutTerminalSignatureRequestBodyJson,
  requestOptions?: RequestOptions
): Promise<ApiResponse<void>>
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `id` | `string` | Template, Required | - |
| `body` | [`PutTerminalSignatureRequestBodyJson \| undefined`](../../doc/models/put-terminal-signature-request-body-json.md) | Body, Optional | - |
| `requestOptions` | `RequestOptions \| undefined` | Optional | Pass additional request options. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance.

## Example Usage

```ts
const id = 'e185fda8-bda6-444c-8345-b9916317daed';

const body: PutTerminalSignatureRequestBodyJson = {
  signature: 'string',
};

try {
  const response = await terminalApi.putTerminalSignature(
    id,
    body
  );

  // Extracting fully parsed response body.
  console.log(response.result);

  // Extracting response status code.
  console.log(response.statusCode);
  // Extracting response headers.
  console.log(response.headers);
  // Extracting response body of type `string | Stream`
  console.log(response.body);
} catch (error) {
  if (error instanceof ApiError) {
    // Extracting response error status code.
    console.log(error.statusCode);
    // Extracting response error headers.
    console.log(error.headers);
    // Extracting response error body of type `string | Stream`.
    console.log(error.body);
  }
}
```

