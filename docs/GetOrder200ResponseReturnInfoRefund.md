# Zippendo::GetOrder200ResponseReturnInfoRefund

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **amount** | **Float** | Amount refunded. |  |
| **currency** | **String** | Currency of the refund. |  |
| **external_id** | **String** | The shop&#39;s refund id; null when recorded only. |  |
| **refunded_at** | **String** | When it was refunded (ISO 8601). |  |
| **error** | **String** | Why the last refund attempt failed, as a code. |  |

## Example

```ruby
require 'zippendo'

instance = Zippendo::GetOrder200ResponseReturnInfoRefund.new(
  amount: 759,
  currency: DKK,
  external_id: 952271012,
  refunded_at: 2026-06-26T10:00:00.000Z,
  error: shop_unreachable
)
```

