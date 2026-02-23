
# Post Payment Method Token Request Body Json

*This model accepts additional fields of type unknown.*

## Structure

`PostPaymentMethodTokenRequestBodyJson`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `token` | `string \| undefined` | Optional | - |
| `customerId` | `string \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "token": "string",
  "customer_id": "4d607326-71f7-4c23-b1ef-9856a6d63d5e",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

