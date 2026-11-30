# Zippendo::CreateShippingRuleRequest

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** | Shipping rule name |  |
| **internal_name** | **String** | Your own label for the rule in lists and pickers; blank clears it. Checkout shows &#x60;name&#x60;, never this. | [optional] |
| **description** | **String** | Optional description | [optional] |
| **translations** | [**Hash&lt;String, CreateShippingRuleRequestTranslationsValue&gt;**](CreateShippingRuleRequestTranslationsValue.md) | Checkout name and description per language; a blank field falls back to the rule&#39;s own text | [optional] |
| **direction** | **String** | Whether this rule is for outbound or inbound (return) shipments | [optional][default to &#39;outbound&#39;] |
| **carrier_id** | **String** | Carrier ID |  |
| **product_id** | **String** | Product ID from carrier |  |
| **services** | **Array&lt;String&gt;** | List of selected services |  |
| **additional_parameters** | [**Hash&lt;String, CreateShippingRuleRequestAdditionalParametersValue&gt;**](CreateShippingRuleRequestAdditionalParametersValue.md) | Carrier-specific extra parameters, keyed by the carrier parameter &#x60;key&#x60; from the product&#39;s &#x60;additionalParameters[].key&#x60; (e.g. &#x60;returnFunctionality&#x60;). | [optional] |
| **address_id** | **String** | Sender address ID |  |
| **receiving_countries** | **Array&lt;String&gt;** | List of supported country codes |  |
| **email_notification** | **Boolean** | Send an email notification to the receiver | [optional][default to false] |
| **phone_notification** | **Boolean** | Send an SMS notification to the receiver | [optional][default to false] |
| **min_weight** | **Float** | Minimum required weight in kg | [optional] |
| **max_weight** | **Float** | Maximum allowed weight in kg | [optional] |
| **min_order_value** | **Float** | Minimum required order value in currency units | [optional] |
| **max_order_value** | **Float** | Maximum allowed order value in currency units | [optional] |
| **conditions** | [**Array&lt;CreateShippingRuleRequestConditionsInner&gt;**](CreateShippingRuleRequestConditionsInner.md) | Price tiers; when no &#x60;productConditions&#x60; entry matches, the cheapest tier the cart meets prices the rate |  |
| **availability** | [**Array&lt;CreateShippingRuleRequestAvailabilityInner&gt;**](CreateShippingRuleRequestAvailabilityInner.md) | Conditions the cart must all meet for the rate to be offered, in addition to the weight and order value limits. | [optional] |
| **product_conditions** | [**Array&lt;CreateShippingRuleRequestProductConditionsInner&gt;**](CreateShippingRuleRequestProductConditionsInner.md) | Price tiers on the products in the cart: SKUs and item sizes. The first one the cart matches prices the rate, ahead of the &#x60;conditions&#x60; tiers; the rate is offered when a tier in either list matches. | [optional] |
| **generate_proforma_invoice** | **Boolean** | Generate proforma invoice for shipments | [optional][default to false] |
| **generate_commercial_invoice** | **Boolean** | Generate commercial invoice for international shipments | [optional][default to false] |
| **generate_packing_list** | **Boolean** | Generate a packing slip with parcel and item details | [optional][default to false] |
| **auto_print_labels** | **Boolean** | Automatically print labels when shipment is sent | [optional][default to false] |
| **auto_print_documents** | **Boolean** | Automatically print documents when shipment is sent | [optional][default to false] |
| **auto_print_trigger** | **String** | When automatic printing starts: &#x60;ON_BOOKING&#x60; prints as soon as the shipment is sent, &#x60;ON_SCAN&#x60; waits until the packing slip is scanned. | [optional][default to &#39;ON_BOOKING&#39;] |
| **label_printer_id** | **String** | ID of the label printer | [optional] |
| **document_printer_id** | **String** | ID of the document printer | [optional] |
| **return_shipping_rule_id** | **String** | ID of the return shipping rule | [optional] |
| **auto_create_return_shipment** | **Boolean** | Automatically create and send a return shipment on dispatch | [optional][default to false] |
| **brand_id** | **String** | Brand this record is assigned to; null (or omitted outside a brand session) keeps it organization-wide | [optional] |

## Example

```ruby
require 'zippendo'

instance = Zippendo::CreateShippingRuleRequest.new(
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
  brand_id: brnd_8f3kd92ld0
)
```

