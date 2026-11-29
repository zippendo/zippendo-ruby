# Zippendo::CreateShippingQuoteRequestItemsInner

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | Item name |  |
| **sku** | **String** | SKU identifier | [optional] |
| **quantity** | **Integer** | Quantity |  |
| **grams** | **Float** | Weight in grams |  |
| **price** | **Float** | Price in cents |  |
| **product_id** | **String** | Product ID | [optional] |
| **variant_id** | **String** | Variant ID | [optional] |
| **length_cm** | **Float** | Per-unit length in centimetres. 0 means unknown. | [optional] |
| **width_cm** | **Float** | Per-unit width in centimetres. 0 means unknown. | [optional] |
| **height_cm** | **Float** | Per-unit height in centimetres. 0 means unknown. | [optional] |

## Example

```ruby
require 'zippendo'

instance = Zippendo::CreateShippingQuoteRequestItemsInner.new(
  name: Uld trøje,
  sku: SKU-1001,
  quantity: 2,
  grams: 500,
  price: 29900,
  product_id: prod_01HZX9K2QF,
  variant_id: var_01HZX9K2QF,
  length_cm: 40,
  width_cm: 30,
  height_cm: 10
)
```

