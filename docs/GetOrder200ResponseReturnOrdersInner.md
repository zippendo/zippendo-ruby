# Zippendo::GetOrder200ResponseReturnOrdersInner

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **order_id** | **String** | The return order&#39;s ID. |  |
| **order_number** | **String** | The return order&#39;s number. |  |
| **stage** | **String** | needs_approval: waits for the merchant&#39;s decision; open: approved or needing no approval, not yet received; received: marked received; rejected: rejected. |  |
| **send_yourself** | **Boolean** | The customer sends it themselves. |  |
| **original_order** | [**GetOrder200ResponseReturnInfoOriginalOrder**](GetOrder200ResponseReturnInfoOriginalOrder.md) |  |  |
| **customer_name** | **String** | Customer name. |  |
| **customer_email** | **String** | Customer email. |  |
| **item_count** | **Integer** | Units coming back. |  |
| **reasons** | **Array&lt;String&gt;** | The reasons given, in the portal&#39;s default language, each once. |  |
| **total_amount** | **Float** | What the returned items cost. |  |
| **currency** | **String** | Currency of the amount. |  |
| **shipment_status** | **String** | Status of its first return shipment, or null without one. |  |
| **created_at** | **String** | When the return was made (ISO 8601). |  |
| **received_at** | **String** | When it was marked received (ISO 8601). |  |
| **status** | **String** | The return order&#39;s status. |  |

## Example

```ruby
require 'zippendo'

instance = Zippendo::GetOrder200ResponseReturnOrdersInner.new(
  order_id: clz9k2f0a0030abcdreturn01,
  order_number: #1042-R1,
  stage: needs_approval,
  send_yourself: false,
  original_order: null,
  customer_name: Mette Nielsen,
  customer_email: mette@example.dk,
  item_count: 2,
  reasons: [&quot;Wrong size&quot;],
  total_amount: 1298,
  currency: DKK,
  shipment_status: dispatched,
  created_at: 2026-06-22T14:30:00.000Z,
  received_at: 2026-06-25T09:12:00.000Z,
  status: fulfilled
)
```

