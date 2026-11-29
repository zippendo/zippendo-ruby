# Zippendo::CreateShippingRuleRequestAvailabilityInner

## Class instance methods

### `openapi_one_of`

Returns the list of classes defined in oneOf.

#### Example

```ruby
require 'zippendo'

Zippendo::CreateShippingRuleRequestAvailabilityInner.openapi_one_of
# =>
# [
#   :'CreateShippingRuleRequestAvailabilityInnerOneOf',
#   :'CreateShippingRuleRequestAvailabilityInnerOneOf1'
# ]
```

### build

Find the appropriate object from the `openapi_one_of` list and casts the data into it.

#### Example

```ruby
require 'zippendo'

Zippendo::CreateShippingRuleRequestAvailabilityInner.build(data)
# => #<CreateShippingRuleRequestAvailabilityInnerOneOf:0x00007fdd4aab02a0>

Zippendo::CreateShippingRuleRequestAvailabilityInner.build(data_that_doesnt_match)
# => nil
```

#### Parameters

| Name | Type | Description |
| ---- | ---- | ----------- |
| **data** | **Mixed** | data to be matched against the list of oneOf items |

#### Return type

- `CreateShippingRuleRequestAvailabilityInnerOneOf`
- `CreateShippingRuleRequestAvailabilityInnerOneOf1`
- `nil` (if no type matches)

