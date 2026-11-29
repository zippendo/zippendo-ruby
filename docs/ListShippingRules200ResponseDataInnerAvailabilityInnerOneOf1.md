# Zippendo::ListShippingRules200ResponseDataInnerAvailabilityInnerOneOf1

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **type** | **String** | Availability condition type |  |
| **match** | **String** | &#x60;allItemsFit&#x60;: every cart item fits within the size, in any orientation. &#x60;anyItemExceeds&#x60;: at least one item does not. Items without dimensions count as fitting. |  |
| **length_cm** | **Float** | Length in cm |  |
| **width_cm** | **Float** | Width in cm |  |
| **height_cm** | **Float** | Height in cm |  |

## Example

```ruby
require 'zippendo'

instance = Zippendo::ListShippingRules200ResponseDataInnerAvailabilityInnerOneOf1.new(
  type: dimensions,
  match: allItemsFit,
  length_cm: 100,
  width_cm: 50,
  height_cm: 50
)
```

