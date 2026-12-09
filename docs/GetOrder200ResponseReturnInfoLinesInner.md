# Zippendo::GetOrder200ResponseReturnInfoLinesInner

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **order_line_id** | **String** | Line on the return order. |  |
| **return_of_order_line_id** | **String** | The sale&#39;s line it returns. |  |
| **reason_id** | **String** | Return reason. |  |
| **comment** | **String** | What the customer wrote. |  |
| **condition** | **String** | Condition the returned item arrived in. |  |
| **photo_ids** | **Array&lt;String&gt;** | IDs of the photos the customer attached to this line, oldest first. | [optional] |

## Example

```ruby
require 'zippendo'

instance = Zippendo::GetOrder200ResponseReturnInfoLinesInner.new(
  order_line_id: clz9k2f0a0031abcdretline1,
  return_of_order_line_id: clz9k2f0a0020abcdline0001,
  reason_id: clz9k2f0a0011abcdreason1,
  comment: Too small.,
  condition: restock,
  photo_ids: [&quot;clz9k2f0a0040abcdphoto001&quot;]
)
```

