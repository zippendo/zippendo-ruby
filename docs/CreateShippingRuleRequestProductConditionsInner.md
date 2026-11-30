# Zippendo::CreateShippingRuleRequestProductConditionsInner

## Class instance methods

### `openapi_one_of`

Returns the list of classes defined in oneOf.

#### Example

```ruby
require 'zippendo'

Zippendo::CreateShippingRuleRequestProductConditionsInner.openapi_one_of
# =>
# [
#   :'CreateShippingRuleRequestProductConditionsInnerOneOf',
#   :'CreateShippingRuleRequestProductConditionsInnerOneOf1'
# ]
```

### build

Find the appropriate object from the `openapi_one_of` list and casts the data into it.

#### Example

```ruby
require 'zippendo'

Zippendo::CreateShippingRuleRequestProductConditionsInner.build(data)
# => #<CreateShippingRuleRequestProductConditionsInnerOneOf:0x00007fdd4aab02a0>

Zippendo::CreateShippingRuleRequestProductConditionsInner.build(data_that_doesnt_match)
# => nil
```

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| **data** | **Mixed** | data to be matched against the list of oneOf items |

#### Return type

- `CreateShippingRuleRequestProductConditionsInnerOneOf`
- `CreateShippingRuleRequestProductConditionsInnerOneOf1`
- `nil` (if no type matches)

