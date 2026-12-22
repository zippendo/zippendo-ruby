# Zippendo::ListShippingRules200ResponseDataInnerConditionsInnerOneOf2

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **type** | **String** | Condition type discriminator |  |
| **price_type** | **String** | Which cart value the condition compares. &#x60;subtotal&#x60; is the sum of item price × quantity; &#x60;total&#x60; is the &#x60;totalPriceCents&#x60; sent to the shipping quote endpoint, or the subtotal when it is not sent. Checkout rates compare both against the order value the webshop sends. | [default to &#39;total&#39;] |
| **min** | **Float** | Minimum cart value (inclusive) |  |
| **max** | **Float** | Maximum cart value (inclusive) |  |
| **shipping_price** | **Float** | Shipping price when condition matches |  |
| **currency** | **String** | ISO 4217 currency code |  |

## Example

```ruby
require 'zippendo'

instance = Zippendo::ListShippingRules200ResponseDataInnerConditionsInnerOneOf2.new(
  type: priceRange,
  price_type: total,
  min: 0,
  max: 499,
  shipping_price: 49,
  currency: DKK
)
```

