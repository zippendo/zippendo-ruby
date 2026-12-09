# Zippendo::ListOrders200ResponseDataInner

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Unique order ID. |  |
| **order_number** | **String** | Human-readable order number. |  |
| **customer_name** | **String** | Customer full name. | [optional] |
| **customer_email** | **String** | Customer email address. | [optional] |
| **status** | **String** | Order fulfillment status derived from its shipments. |  |
| **type** | **String** | Whether the order is a sale or a return of one. | [optional] |
| **brand_id** | **String** | Brand this record belongs to, or null when it is organization-wide |  |
| **subtotal_amount** | **Float** | Order subtotal before shipping and tax. | [optional] |
| **total_amount** | **Float** | Order grand total. | [optional] |
| **currency** | **String** | ISO 4217 currency code. | [optional] |
| **destination** | [**ListOrders200ResponseDataInnerDestination**](ListOrders200ResponseDataInnerDestination.md) |  |  |
| **shipping_rule** | [**ListOrders200ResponseDataInnerShippingRule**](ListOrders200ResponseDataInnerShippingRule.md) |  |  |
| **shipment_count** | **Integer** | Number of shipments created for the order. |  |
| **tracking_status** | **String** | Where the order&#39;s parcels are, from the tracking of its outbound shipments. With several shipments, an exception or a return shows first, then the shipment furthest behind. Left out while part of the order is not sent yet or has no tracking status. | [optional] |
| **order_channel** | [**ListOrders200ResponseDataInnerOrderChannel**](ListOrders200ResponseDataInnerOrderChannel.md) |  |  |
| **created_at** | **String** | Creation timestamp (ISO 8601). |  |
| **updated_at** | **String** | Last update timestamp (ISO 8601). |  |

## Example

```ruby
require 'zippendo'

instance = Zippendo::ListOrders200ResponseDataInner.new(
  id: clz9k2f0a0003abcd9012mnop,
  order_number: #1042,
  customer_name: Anna Jensen,
  customer_email: anna@example.dk,
  status: processing,
  type: sale,
  brand_id: brnd_8f3kd92ld0,
  subtotal_amount: 998,
  total_amount: 1047,
  currency: DKK,
  destination: null,
  shipping_rule: null,
  shipment_count: 1,
  tracking_status: in_transit,
  order_channel: null,
  created_at: 2026-06-22T14:30:00.000Z,
  updated_at: 2026-06-22T14:30:00.000Z
)
```

