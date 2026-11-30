# Zippendo::ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf1

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **type** | **String** | Condition type discriminator |  |
| **match** | **String** | &#x60;allItemsFit&#x60;: every cart item has all three sides and fits within the size, in any orientation. &#x60;anyItemExceeds&#x60;: at least one item&#39;s known sides do not fit. An item without dimensions counts as neither. |  |
| **length_cm** | **Float** | Length in cm |  |
| **width_cm** | **Float** | Width in cm |  |
| **height_cm** | **Float** | Height in cm |  |
| **shipping_price** | **Float** | Shipping price when the condition matches |  |
| **currency** | **String** | ISO 4217 currency code |  |

## Example

```ruby
require 'zippendo'

instance = Zippendo::ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf1.new(
  type: dimensions,
  match: allItemsFit,
  length_cm: 100,
  width_cm: 50,
  height_cm: 50,
  shipping_price: 300,
  currency: DKK
)
```

