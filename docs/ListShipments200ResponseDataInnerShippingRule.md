# Zippendo::ListShipments200ResponseDataInnerShippingRule

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Unique shipping rule identifier. |  |
| **name** | **String** | Display name of the shipping rule. |  |
| **internal_name** | **String** | The rule&#39;s internal name, shown to your team instead of its checkout name. | [optional] |

## Example

```ruby
require 'zippendo'

instance = Zippendo::ListShipments200ResponseDataInnerShippingRule.new(
  id: rule_3c4d5e6f,
  name: Domestic standard,
  internal_name: GLS DK under 100
)
```

