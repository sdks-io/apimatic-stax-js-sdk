
# Put Send Invoice Bulk Request Body Json

*This model accepts additional fields of type unknown.*

## Structure

`PutSendInvoiceBulkRequestBodyJson`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `invoiceIds` | `string[] \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "invoice_ids": [
    "b2306869-442a-421c-8b1e-87e1077724fe"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

