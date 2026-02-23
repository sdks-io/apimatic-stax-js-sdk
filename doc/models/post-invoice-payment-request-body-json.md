
# Post Invoice Payment Request Body Json

*This model accepts additional fields of type unknown.*

## Structure

`PostInvoicePaymentRequestBodyJson`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `paymentMethodId` | `string \| undefined` | Optional | - |
| `applyBalance` | `boolean \| undefined` | Optional | - |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "payment_method_id": "00aa237f-4511-4727-b657-6f13f8497a82",
  "apply_balance": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

