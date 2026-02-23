
# Post Terminal Signature Request Body Json

*This model accepts additional fields of type unknown.*

## Structure

`PostTerminalSignatureRequestBodyJson`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `signature` | `string \| undefined` | Optional | - |
| `transactionId` | `string \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "signature": "string",
  "transaction_id": "2b27b12d-62c9-4de8-837c-b2d3152f887b",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

