# Zippendo::ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **type** | **String** | Condition type discriminator |  |
| **match** | **String** | &#x60;containsAny&#x60;: at least one cart item matches a listed SKU. &#x60;containsAll&#x60;: every listed SKU is in the cart. &#x60;containsNone&#x60;: no cart item matches a listed SKU. &#x60;containsOnly&#x60;: every cart item matches a listed SKU. |  |
| **skus** | **Array&lt;String&gt;** | The SKUs the condition looks for |  |
| **shipping_price** | **Float** | Shipping price when the condition matches |  |
| **currency** | **String** | ISO 4217 currency code |  |

## Example

```ruby
require 'zippendo'

instance = Zippendo::ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf.new(
  type: products,
  match: containsNone,
  skus: [&quot;SOFA-*&quot;,&quot;TABLE-140&quot;],
  shipping_price: 300,
  currency: DKK
)
```

