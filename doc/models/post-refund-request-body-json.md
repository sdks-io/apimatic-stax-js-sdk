
# Post Refund Request Body Json

*This model accepts additional fields of type unknown.*

## Structure

`PostRefundRequestBodyJson`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `total` | `number \| undefined` | Optional | Partial refund amount (omit for full refund) |
| `additionalProperties` | `Record<string, unknown>` | Optional | - |

## Example (as JSON)

```json
{
  "total": 50.0,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

