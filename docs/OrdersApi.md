# Zippendo::OrdersApi

All URIs are relative to *https://api.zippendo.com*

| Method | HTTP request | Description |
| ------ | ------------ | ----------- |
| [**create_order**](OrdersApi.md#create_order) | **POST** /orgs/{orgId}/orders | Create order |
| [**delete_order**](OrdersApi.md#delete_order) | **DELETE** /orgs/{orgId}/orders/{orderId} | Delete order |
| [**get_order**](OrdersApi.md#get_order) | **GET** /orgs/{orgId}/orders/{orderId} | Get order |
| [**list_orders**](OrdersApi.md#list_orders) | **GET** /orgs/{orgId}/orders | List orders |
| [**update_order**](OrdersApi.md#update_order) | **PATCH** /orgs/{orgId}/orders/{orderId} | Update order |


## create_order

> <CreateOrder201Response> create_order(org_id, create_order_request)

Create order

Creates a new order under an existing order channel for the organization.

### Examples

```ruby
require 'time'
require 'zippendo'
# setup authorization
Zippendo.configure do |config|
  # Configure Bearer authorization (JWT): bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Zippendo::OrdersApi.new
org_id = 'org_8f3kd92ld0' # String | Organization ID
create_order_request = Zippendo::CreateOrderRequest.new({order_number: '#1042', order_channel_id: 'clz9k2f0a0001abcd1234efgh', order_lines: [Zippendo::CreateOrderRequestOrderLinesInner.new({name: 'Wool Sweater', quantity: 2})]}) # CreateOrderRequest | 

begin
  # Create order
  result = api_instance.create_order(org_id, create_order_request)
  p result
rescue Zippendo::ApiError => e
  puts "Error when calling OrdersApi->create_order: #{e}"
end
```

#### Using the create_order_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateOrder201Response>, Integer, Hash)> create_order_with_http_info(org_id, create_order_request)

```ruby
begin
  # Create order
  data, status_code, headers = api_instance.create_order_with_http_info(org_id, create_order_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateOrder201Response>
rescue Zippendo::ApiError => e
  puts "Error when calling OrdersApi->create_order_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **org_id** | **String** | Organization ID |  |
| **create_order_request** | [**CreateOrderRequest**](CreateOrderRequest.md) |  |  |

### Return type

[**CreateOrder201Response**](CreateOrder201Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json


## delete_order

> <RevokeApiToken200Response> delete_order(org_id, order_id)

Delete order

Deletes an order. Fails if the order has associated shipments.

### Examples

```ruby
require 'time'
require 'zippendo'
# setup authorization
Zippendo.configure do |config|
  # Configure Bearer authorization (JWT): bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Zippendo::OrdersApi.new
org_id = 'clz9k2f0a0000abcd0000zzzz' # String | Organization ID.
order_id = 'clz9k2f0a0003abcd9012mnop' # String | Order ID.

begin
  # Delete order
  result = api_instance.delete_order(org_id, order_id)
  p result
rescue Zippendo::ApiError => e
  puts "Error when calling OrdersApi->delete_order: #{e}"
end
```

#### Using the delete_order_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<RevokeApiToken200Response>, Integer, Hash)> delete_order_with_http_info(org_id, order_id)

```ruby
begin
  # Delete order
  data, status_code, headers = api_instance.delete_order_with_http_info(org_id, order_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <RevokeApiToken200Response>
rescue Zippendo::ApiError => e
  puts "Error when calling OrdersApi->delete_order_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **org_id** | **String** | Organization ID. |  |
| **order_id** | **String** | Order ID. |  |

### Return type

[**RevokeApiToken200Response**](RevokeApiToken200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## get_order

> <GetOrder200Response> get_order(org_id, order_id)

Get order

Returns a single order with its channel, shipping rule, shipments, and documents.

### Examples

```ruby
require 'time'
require 'zippendo'
# setup authorization
Zippendo.configure do |config|
  # Configure Bearer authorization (JWT): bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Zippendo::OrdersApi.new
org_id = 'clz9k2f0a0000abcd0000zzzz' # String | Organization ID.
order_id = 'clz9k2f0a0003abcd9012mnop' # String | Order ID.

begin
  # Get order
  result = api_instance.get_order(org_id, order_id)
  p result
rescue Zippendo::ApiError => e
  puts "Error when calling OrdersApi->get_order: #{e}"
end
```

#### Using the get_order_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<GetOrder200Response>, Integer, Hash)> get_order_with_http_info(org_id, order_id)

```ruby
begin
  # Get order
  data, status_code, headers = api_instance.get_order_with_http_info(org_id, order_id)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <GetOrder200Response>
rescue Zippendo::ApiError => e
  puts "Error when calling OrdersApi->get_order_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **org_id** | **String** | Organization ID. |  |
| **order_id** | **String** | Order ID. |  |

### Return type

[**GetOrder200Response**](GetOrder200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## list_orders

> <ListOrders200Response> list_orders(org_id, opts)

List orders

Returns a paginated list of orders for an organization, filterable by status, channel, search term and an advanced filter definition.

### Examples

```ruby
require 'time'
require 'zippendo'
# setup authorization
Zippendo.configure do |config|
  # Configure Bearer authorization (JWT): bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Zippendo::OrdersApi.new
org_id = 'org_8f3kd92ld0' # String | Organization ID
opts = {
  page: 1, # Integer | Page number (1-based)
  limit: 20, # Integer | Items per page (max 100)
  brand_id: 'brnd_8f3kd92ld0', # String | Filter by brand. Pass a brand ID, or \"none\" for records not assigned to any brand.
  brand_scope: 'own', # String | How the brand context narrows this list: \"own\" returns only rows assigned to the current brand (requires a brand session, a brand-bound token, or the X-Zippendo-Brand header), \"shared\" returns only unassigned organization-wide rows, \"both\" (default) returns both. The X-Zippendo-Brand-Scope header supplies a default when the parameter is omitted. For strictly brand-owned records (orders, shipments), a brand-scoped request combined with \"shared\" returns no rows, since those records are never visible organization-wide from within a brand context.
  status: 'pending', # String | Order fulfillment status derived from its shipments.
  type: 'sale', # String | List sales or returns; sales when omitted.
  order_channel_id: 'clz9k2f0a0001abcd1234efgh', # String | Filter by order channel ID.
  search: 'Anna', # String | Search by order number or customer name/email.
  filter: '{"conjunction":"and","conditions":[{"id":"c_1","field":"status","operator":"in","value":["pending","processing"]}]}' # String | Advanced filter as a JSON-encoded definition: a `conjunction` (`and`/`or`) over `conditions`, each `{ id, field, operator, value }` or a nested group. Fields and operators per list are documented under Filtering lists in the API overview. An invalid filter returns 400 `FILTER_INVALID`.
}

begin
  # List orders
  result = api_instance.list_orders(org_id, opts)
  p result
rescue Zippendo::ApiError => e
  puts "Error when calling OrdersApi->list_orders: #{e}"
end
```

#### Using the list_orders_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<ListOrders200Response>, Integer, Hash)> list_orders_with_http_info(org_id, opts)

```ruby
begin
  # List orders
  data, status_code, headers = api_instance.list_orders_with_http_info(org_id, opts)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <ListOrders200Response>
rescue Zippendo::ApiError => e
  puts "Error when calling OrdersApi->list_orders_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **org_id** | **String** | Organization ID |  |
| **page** | **Integer** | Page number (1-based) | [optional][default to 1] |
| **limit** | **Integer** | Items per page (max 100) | [optional][default to 20] |
| **brand_id** | **String** | Filter by brand. Pass a brand ID, or \&quot;none\&quot; for records not assigned to any brand. | [optional] |
| **brand_scope** | **String** | How the brand context narrows this list: \&quot;own\&quot; returns only rows assigned to the current brand (requires a brand session, a brand-bound token, or the X-Zippendo-Brand header), \&quot;shared\&quot; returns only unassigned organization-wide rows, \&quot;both\&quot; (default) returns both. The X-Zippendo-Brand-Scope header supplies a default when the parameter is omitted. For strictly brand-owned records (orders, shipments), a brand-scoped request combined with \&quot;shared\&quot; returns no rows, since those records are never visible organization-wide from within a brand context. | [optional] |
| **status** | **String** | Order fulfillment status derived from its shipments. | [optional] |
| **type** | **String** | List sales or returns; sales when omitted. | [optional] |
| **order_channel_id** | **String** | Filter by order channel ID. | [optional] |
| **search** | **String** | Search by order number or customer name/email. | [optional] |
| **filter** | **String** | Advanced filter as a JSON-encoded definition: a &#x60;conjunction&#x60; (&#x60;and&#x60;/&#x60;or&#x60;) over &#x60;conditions&#x60;, each &#x60;{ id, field, operator, value }&#x60; or a nested group. Fields and operators per list are documented under Filtering lists in the API overview. An invalid filter returns 400 &#x60;FILTER_INVALID&#x60;. | [optional] |

### Return type

[**ListOrders200Response**](ListOrders200Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: application/json


## update_order

> <CreateOrder201Response> update_order(org_id, order_id, update_order_request)

Update order

Updates an order that is not yet fulfilled or cancelled.

### Examples

```ruby
require 'time'
require 'zippendo'
# setup authorization
Zippendo.configure do |config|
  # Configure Bearer authorization (JWT): bearerAuth
  config.access_token = 'YOUR_BEARER_TOKEN'
end

api_instance = Zippendo::OrdersApi.new
org_id = 'clz9k2f0a0000abcd0000zzzz' # String | Organization ID.
order_id = 'clz9k2f0a0003abcd9012mnop' # String | Order ID.
update_order_request = Zippendo::UpdateOrderRequest.new # UpdateOrderRequest | 

begin
  # Update order
  result = api_instance.update_order(org_id, order_id, update_order_request)
  p result
rescue Zippendo::ApiError => e
  puts "Error when calling OrdersApi->update_order: #{e}"
end
```

#### Using the update_order_with_http_info variant

This returns an Array which contains the response data, status code and headers.

> <Array(<CreateOrder201Response>, Integer, Hash)> update_order_with_http_info(org_id, order_id, update_order_request)

```ruby
begin
  # Update order
  data, status_code, headers = api_instance.update_order_with_http_info(org_id, order_id, update_order_request)
  p status_code # => 2xx
  p headers # => { ... }
  p data # => <CreateOrder201Response>
rescue Zippendo::ApiError => e
  puts "Error when calling OrdersApi->update_order_with_http_info: #{e}"
end
```

### Parameters

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **org_id** | **String** | Organization ID. |  |
| **order_id** | **String** | Order ID. |  |
| **update_order_request** | [**UpdateOrderRequest**](UpdateOrderRequest.md) |  |  |

### Return type

[**CreateOrder201Response**](CreateOrder201Response.md)

### Authorization

[bearerAuth](../README.md#bearerAuth)

### HTTP request headers

- **Content-Type**: application/json
- **Accept**: application/json

