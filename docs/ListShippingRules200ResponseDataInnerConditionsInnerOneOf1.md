# Zippendo::ListShippingRules200ResponseDataInnerConditionsInnerOneOf1

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **type** | **String** | Condition type discriminator |  |
| **price_type** | **String** | Which cart value the condition compares. &#x60;subtotal&#x60; is the sum of item price × quantity; &#x60;total&#x60; is the &#x60;totalPriceCents&#x60; sent to the shipping quote endpoint, or the subtotal when it is not sent. Checkout rates compare both against the order value the webshop sends. | [default to &#39;total&#39;] |
| **operator** | **String** | Comparison operator |  |
| **value** | **Float** | Price value to compare against |  |
| **shipping_price** | **Float** | Shipping price when condition matches |  |
| **currency** | **String** | ISO 4217 currency code |  |

## Example

```ruby
require 'zippendo'

instance = Zippendo::ListShippingRules200ResponseDataInnerConditionsInnerOneOf1.new(
  type: price,
  price_type: total,
  operator: gte,
  value: 500,
  shipping_price: 0,
  currency: DKK
)
```

