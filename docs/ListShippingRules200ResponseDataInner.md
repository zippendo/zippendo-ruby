# Zippendo::ListShippingRules200ResponseDataInner

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** | Unique shipping rule identifier |  |
| **name** | **String** | Shipping rule name |  |
| **internal_name** | **String** | Your own label for the rule in lists and pickers. Checkout shows &#x60;name&#x60;, never this. |  |
| **description** | **String** | Optional description |  |
| **translations** | [**Hash&lt;String, ListShippingRules200ResponseDataInnerTranslationsValue&gt;**](ListShippingRules200ResponseDataInnerTranslationsValue.md) | Checkout name and description per language, keyed by ISO 639-1 language code |  |
| **direction** | **String** | Whether this rule is for outbound or inbound (return) shipments | [default to &#39;outbound&#39;] |
| **carrier_id** | **String** | Carrier ID |  |
| **product_id** | **String** | Product ID from carrier |  |
| **services** | **Array&lt;String&gt;** | List of selected services |  |
| **additional_parameters** | [**Hash&lt;String, ListShippingRules200ResponseDataInnerAdditionalParametersValue&gt;**](ListShippingRules200ResponseDataInnerAdditionalParametersValue.md) | Carrier-specific extra parameters, keyed by the carrier parameter &#x60;key&#x60; from the product&#39;s &#x60;additionalParameters[].key&#x60;. |  |
| **address_id** | **String** | Sender address ID |  |
| **receiving_countries** | **Array&lt;String&gt;** | List of supported country codes |  |
| **email_notification** | **Boolean** | Send an email notification to the receiver | [default to false] |
| **phone_notification** | **Boolean** | Send an SMS notification to the receiver | [default to false] |
| **min_weight** | **Float** | Minimum required weight in kg. Orders below this are excluded from the rule. |  |
| **max_weight** | **Float** | Maximum allowed weight in kg. Orders exceeding this are excluded from the rule. |  |
| **min_order_value** | **Float** | Minimum required order value in currency units. Orders below this are excluded from the rule. |  |
| **max_order_value** | **Float** | Maximum allowed order value in currency units. Orders exceeding this are excluded from the rule. |  |
| **conditions** | [**Array&lt;ListShippingRules200ResponseDataInnerConditionsInner&gt;**](ListShippingRules200ResponseDataInnerConditionsInner.md) | Price tiers; when no &#x60;productConditions&#x60; entry matches, the cheapest tier the cart meets prices the rate |  |
| **availability** | [**Array&lt;ListShippingRules200ResponseDataInnerAvailabilityInner&gt;**](ListShippingRules200ResponseDataInnerAvailabilityInner.md) | Conditions the cart must all meet for the rate to be offered, in addition to the weight and order value limits. |  |
| **product_conditions** | [**Array&lt;ListShippingRules200ResponseDataInnerProductConditionsInner&gt;**](ListShippingRules200ResponseDataInnerProductConditionsInner.md) | Price tiers on the products in the cart: SKUs and item sizes. The first one the cart matches prices the rate, ahead of the &#x60;conditions&#x60; tiers; the rate is offered when a tier in either list matches. |  |
| **generate_proforma_invoice** | **Boolean** | Generate proforma invoice for shipments | [default to false] |
| **generate_commercial_invoice** | **Boolean** | Generate commercial invoice for international shipments | [default to false] |
| **generate_packing_list** | **Boolean** | Generate a packing slip with parcel and item details | [default to false] |
| **auto_print_labels** | **Boolean** | Automatically print labels when shipment is sent | [default to false] |
| **auto_print_documents** | **Boolean** | Automatically print documents when shipment is sent | [default to false] |
| **auto_print_trigger** | **String** | When automatic printing starts: &#x60;ON_BOOKING&#x60; prints as soon as the shipment is sent, &#x60;ON_SCAN&#x60; waits until the packing slip is scanned. |  |
| **label_printer_id** | **String** | ID of the label printer |  |
| **document_printer_id** | **String** | ID of the document printer |  |
| **return_shipping_rule_id** | **String** | ID of the return shipping rule |  |
| **auto_create_return_shipment** | **Boolean** | Automatically create and send a return shipment on dispatch | [default to false] |
| **org_id** | **String** | Owning organization ID |  |
| **brand_id** | **String** | Brand this record belongs to, or null when it is organization-wide |  |
| **created_at** | **String** | Creation timestamp (ISO 8601) |  |
| **updated_at** | **String** | Last update timestamp (ISO 8601) |  |
| **carrier** | [**ListShippingRules200ResponseDataInnerCarrier**](ListShippingRules200ResponseDataInnerCarrier.md) |  |  |
| **address** | [**ListAddresses200ResponseDataInner**](ListAddresses200ResponseDataInner.md) |  |  |
| **label_printer** | [**ListShippingRules200ResponseDataInnerLabelPrinter**](ListShippingRules200ResponseDataInnerLabelPrinter.md) |  | [optional] |
| **document_printer** | [**ListShippingRules200ResponseDataInnerLabelPrinter**](ListShippingRules200ResponseDataInnerLabelPrinter.md) |  | [optional] |
| **return_shipping_rule** | [**ListShippingRules200ResponseDataInnerReturnShippingRule**](ListShippingRules200ResponseDataInnerReturnShippingRule.md) |  | [optional] |

## Example

```ruby
require 'zippendo'

instance = Zippendo::ListShippingRules200ResponseDataInner.new(
  id: rule_01HZX9K2QF,
  name: Standard DK,
  internal_name: GLS DK under 100,
  description: Standard levering i Danmark,
  translations: {&quot;da&quot;:{&quot;name&quot;:&quot;Levering til døren&quot;,&quot;description&quot;:&quot;Leveres inden for 1-2 hverdage&quot;},&quot;de&quot;:{&quot;name&quot;:&quot;Lieferung bis zur Haustür&quot;},&quot;es&quot;:{&quot;name&quot;:&quot;Entrega a domicilio&quot;}},
  direction: outbound,
  carrier_id: carr_01HZX9K2QF,
  product_id: PNL13,
  services: [&quot;EMAIL_NOTIFICATION&quot;],
  additional_parameters: {&quot;returnFunctionality&quot;:&quot;LABELLESS&quot;,&quot;returnQrEmail&quot;:true},
  address_id: addr_01HZX9K2QF,
  receiving_countries: [&quot;DK&quot;,&quot;SE&quot;],
  email_notification: true,
  phone_notification: false,
  min_weight: 0,
  max_weight: 20,
  min_order_value: 0,
  max_order_value: 5000,
  conditions: [{&quot;type&quot;:&quot;flatRate&quot;,&quot;shippingPrice&quot;:39,&quot;currency&quot;:&quot;DKK&quot;}],
  availability: [{&quot;type&quot;:&quot;products&quot;,&quot;match&quot;:&quot;containsNone&quot;,&quot;skus&quot;:[&quot;SOFA-*&quot;]}],
  product_conditions: [{&quot;type&quot;:&quot;products&quot;,&quot;match&quot;:&quot;containsAny&quot;,&quot;skus&quot;:[&quot;SOFA-*&quot;],&quot;shippingPrice&quot;:300,&quot;currency&quot;:&quot;DKK&quot;}],
  generate_proforma_invoice: false,
  generate_commercial_invoice: false,
  generate_packing_list: false,
  auto_print_labels: false,
  auto_print_documents: false,
  auto_print_trigger: ON_BOOKING,
  label_printer_id: null,
  document_printer_id: null,
  return_shipping_rule_id: null,
  auto_create_return_shipment: false,
  org_id: org_01HZX9K2QF,
  brand_id: brnd_8f3kd92ld0,
  created_at: 2026-06-22T09:00:00.000Z,
  updated_at: 2026-06-22T09:00:00.000Z,
  carrier: null,
  address: null,
  label_printer: null,
  document_printer: null,
  return_shipping_rule: null
)
```

