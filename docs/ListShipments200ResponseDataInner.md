# Zippendo::ListShipments200ResponseDataInner

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Unique shipment identifier. |  |
| **reference** | **String** | Customer-facing shipment reference. |  |
| **type** | **String** | Direction of the shipment relative to the organization. |  |
| **carrier_settings** | [**ListShipments200ResponseDataInnerCarrierSettings**](ListShipments200ResponseDataInnerCarrierSettings.md) |  |  |
| **status** | **String** | Lifecycle status of the shipment. |  |
| **tracking_status** | **String** | The latest tracking status the carrier reported. Left out until the carrier reports one. | [optional] |
| **brand_id** | **String** | Brand this record belongs to, or null when it is organization-wide |  |
| **address** | [**ListShipments200ResponseDataInnerAddress**](ListShipments200ResponseDataInnerAddress.md) |  | [optional] |
| **origin** | [**ListShipments200ResponseDataInnerOrigin**](ListShipments200ResponseDataInnerOrigin.md) |  |  |
| **destination** | [**ListShipments200ResponseDataInnerDestination**](ListShipments200ResponseDataInnerDestination.md) |  |  |
| **shipping_rule** | [**ListShipments200ResponseDataInnerShippingRule**](ListShipments200ResponseDataInnerShippingRule.md) |  |  |
| **created_at** | **String** | Timestamp when the shipment was created. |  |
| **updated_at** | **String** | Timestamp when the shipment was last updated. |  |

## Example

```ruby
require 'zippendo'

instance = Zippendo::ListShipments200ResponseDataInner.new(
  id: shp_4d9e7a2f,
  reference: ORDER-1042,
  type: outbound,
  carrier_settings: null,
  status: pending,
  tracking_status: in_transit,
  brand_id: brnd_8f3kd92ld0,
  address: null,
  origin: null,
  destination: null,
  shipping_rule: null,
  created_at: 2026-06-22T14:30:00.000Z,
  updated_at: 2026-06-22T14:30:00.000Z
)
```

