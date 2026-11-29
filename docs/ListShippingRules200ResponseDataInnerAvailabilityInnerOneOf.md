# Zippendo::ListShippingRules200ResponseDataInnerAvailabilityInnerOneOf

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **type** | **String** | Availability condition type |  |
| **match** | **String** | &#x60;containsAny&#x60;: at least one cart item matches a listed SKU. &#x60;containsAll&#x60;: every listed SKU is in the cart. &#x60;containsNone&#x60;: no cart item matches a listed SKU. &#x60;containsOnly&#x60;: every cart item matches a listed SKU. |  |
| **skus** | **Array&lt;String&gt;** | The SKUs the condition looks for |  |

## Example

```ruby
require 'zippendo'

instance = Zippendo::ListShippingRules200ResponseDataInnerAvailabilityInnerOneOf.new(
  type: products,
  match: containsNone,
  skus: [&quot;SOFA-*&quot;,&quot;TABLE-140&quot;]
)
```

