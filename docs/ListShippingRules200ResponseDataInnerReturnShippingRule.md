# Zippendo::ListShippingRules200ResponseDataInnerReturnShippingRule

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Return shipping rule ID |  |
| **name** | **String** | Return shipping rule name |  |
| **internal_name** | **String** | Return shipping rule&#39;s internal name |  |

## Example

```ruby
require 'zippendo'

instance = Zippendo::ListShippingRules200ResponseDataInnerReturnShippingRule.new(
  id: rule_01HZX9K2QF,
  name: Retur DK,
  internal_name: GLS retur DK
)
```

