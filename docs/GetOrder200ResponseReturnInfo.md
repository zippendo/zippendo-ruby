# Zippendo::GetOrder200ResponseReturnInfo

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **original_order** | [**GetOrder200ResponseReturnInfoOriginalOrder**](GetOrder200ResponseReturnInfoOriginalOrder.md) |  |  |
| **approval_status** | **String** | Whether the return waits for the merchant&#39;s approval. |  |
| **refund_status** | **String** | Where the refund for the return stands. |  |
| **fee** | [**GetOrder200ResponseReturnInfoFee**](GetOrder200ResponseReturnInfoFee.md) |  | [optional] |
| **refund** | [**GetOrder200ResponseReturnInfoRefund**](GetOrder200ResponseReturnInfoRefund.md) |  | [optional] |
| **send_yourself** | **Boolean** | The customer sends it themselves, so no return label is created for it. |  |
| **customer_tracking_number** | **String** | The tracking number the customer added to a return they send themselves. |  |
| **decided_at** | **String** | When it was approved or rejected (ISO 8601). |  |
| **rejection_reason** | **String** | Why it was rejected: used_or_worn, not_original_condition, missing_parts, outside_return_window, not_returnable or other. A return rejected before these existed may hold free text. |  |
| **rejection_note** | **String** | The note sent to the customer with a rejection. |  |
| **received_at** | **String** | When it was marked as received (ISO 8601). |  |
| **lines** | [**Array&lt;GetOrder200ResponseReturnInfoLinesInner&gt;**](GetOrder200ResponseReturnInfoLinesInner.md) | Why each line came back, and the condition it arrived in. |  |

## Example

```ruby
require 'zippendo'

instance = Zippendo::GetOrder200ResponseReturnInfo.new(
  original_order: null,
  approval_status: not_required,
  refund_status: not_refunded,
  fee: null,
  refund: null,
  send_yourself: false,
  customer_tracking_number: 00370712345678901234,
  decided_at: 2026-06-22T14:30:00.000Z,
  rejection_reason: used_or_worn,
  rejection_note: The item has been worn.,
  received_at: 2026-06-25T09:12:00.000Z,
  lines: null
)
```

