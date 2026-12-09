# Zippendo::GetOrder200ResponseReturnInfoFee

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **amount** | **Float** | Return fee taken off the refund. |  |
| **currency** | **String** | Currency of the fee. |  |

## Example

```ruby
require 'zippendo'

instance = Zippendo::GetOrder200ResponseReturnInfoFee.new(
  amount: 39,
  currency: DKK
)
```

