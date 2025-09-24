# openapi_client.OrdersApi

All URIs are relative to *https://app-staging.b2brouter.net*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_order**](OrdersApi.md#get_order) | **GET** /orders/{id}.{format} | Get an order
[**get_orders**](OrdersApi.md#get_orders) | **GET** /projects/{account}/orders.{format} | List of orders
[**mark_as_order**](OrdersApi.md#mark_as_order) | **POST** /orders/{id}/mark_as.{format} | Switch order state


# **get_order**
> Order get_order(id, format, include=include)

Get an order

Returns information about a specific order.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.order import Order
from openapi_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://app-staging.b2brouter.net
# See configuration.py for a list of all supported configuration parameters.
configuration = openapi_client.Configuration(
    host = "https://app-staging.b2brouter.net"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Enter a context with an instance of the API client
with openapi_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = openapi_client.OrdersApi(api_client)
    id = 4053100 # int | A unique internal identifier of the **Order** in B2Brouter.
    format = 'json' # str | Format of the order
    include = 'lines' # str | If you want to get the associations with the entities, this has to be explicitly specified. If you need more details about the lines, use \"detailed_lines\" (optional)

    try:
        # Get an order
        api_response = api_instance.get_order(id, format, include=include)
        print("The response of OrdersApi->get_order:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->get_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique internal identifier of the **Order** in B2Brouter. | 
 **format** | **str**| Format of the order | 
 **include** | **str**| If you want to get the associations with the entities, this has to be explicitly specified. If you need more details about the lines, use \&quot;detailed_lines\&quot; | [optional] 

### Return type

[**Order**](Order.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/xml

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful operation |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Order not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_orders**
> GetOrders200Response get_orders(account, format, offset=offset, limit=limit, number=number, filename=filename, delivery_location_id=delivery_location_id, client=client, sel_data=sel_data, date_from=date_from, date_to=date_to, country=country, delivery_confirmed=delivery_confirmed, closed=closed, accepted=accepted, refused=refused, received=received)

List of orders

Returns a paginated list of the submitted orders of the company

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_orders200_response import GetOrders200Response
from openapi_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://app-staging.b2brouter.net
# See configuration.py for a list of all supported configuration parameters.
configuration = openapi_client.Configuration(
    host = "https://app-staging.b2brouter.net"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Enter a context with an instance of the API client
with openapi_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = openapi_client.OrdersApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 
    offset = 0 # int | Jump to the first object. (optional) (default to 0)
    limit = 25 # int | Number of items in the response (500 maximum) (optional) (default to 25)
    number = '01' # str | Filter on order number. (optional)
    filename = 'test.pdf' # str | Name of the attachment.  (optional)
    delivery_location_id = 123 # int | Filtered by delivery_location_id. (optional)
    client = 'John Doe' # str | Search field. Searches on the customer name and VAT code. (optional)
    sel_data = 'issue_datetime' # str | Filter on submission date options. (optional)
    date_from = 'Sat Jan 01 01:00:00 CET 2022' # date | Filter from submission order date. (optional)
    date_to = 'Sat Jan 01 01:00:00 CET 2022' # date | Filter to submission order date. (optional)
    country = 'es' # str | Search field. Searches on the country code. (optional)
    delivery_confirmed = 1 # int | Filter on order status \"delivery confirmed\". (optional)
    closed = 1 # int | Filter on order status \"closed\". (optional)
    accepted = 1 # int | Filter on order status \"accepted\". (optional)
    refused = 1 # int | Filter on order status \"refused\". (optional)
    received = 1 # int | Filter on order status \"received\". (optional)

    try:
        # List of orders
        api_response = api_instance.get_orders(account, format, offset=offset, limit=limit, number=number, filename=filename, delivery_location_id=delivery_location_id, client=client, sel_data=sel_data, date_from=date_from, date_to=date_to, country=country, delivery_confirmed=delivery_confirmed, closed=closed, accepted=accepted, refused=refused, received=received)
        print("The response of OrdersApi->get_orders:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling OrdersApi->get_orders: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 
 **offset** | **int**| Jump to the first object. | [optional] [default to 0]
 **limit** | **int**| Number of items in the response (500 maximum) | [optional] [default to 25]
 **number** | **str**| Filter on order number. | [optional] 
 **filename** | **str**| Name of the attachment.  | [optional] 
 **delivery_location_id** | **int**| Filtered by delivery_location_id. | [optional] 
 **client** | **str**| Search field. Searches on the customer name and VAT code. | [optional] 
 **sel_data** | **str**| Filter on submission date options. | [optional] 
 **date_from** | **date**| Filter from submission order date. | [optional] 
 **date_to** | **date**| Filter to submission order date. | [optional] 
 **country** | **str**| Search field. Searches on the country code. | [optional] 
 **delivery_confirmed** | **int**| Filter on order status \&quot;delivery confirmed\&quot;. | [optional] 
 **closed** | **int**| Filter on order status \&quot;closed\&quot;. | [optional] 
 **accepted** | **int**| Filter on order status \&quot;accepted\&quot;. | [optional] 
 **refused** | **int**| Filter on order status \&quot;refused\&quot;. | [optional] 
 **received** | **int**| Filter on order status \&quot;received\&quot;. | [optional] 

### Return type

[**GetOrders200Response**](GetOrders200Response.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/xml

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful operation |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **mark_as_order**
> mark_as_order(format, id, mark_as_order_request=mark_as_order_request)

Switch order state

Switch the state of an existing order.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.mark_as_order_request import MarkAsOrderRequest
from openapi_client.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://app-staging.b2brouter.net
# See configuration.py for a list of all supported configuration parameters.
configuration = openapi_client.Configuration(
    host = "https://app-staging.b2brouter.net"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure API key authorization: api_key
configuration.api_key['api_key'] = os.environ["API_KEY"]

# Uncomment below to setup prefix (e.g. Bearer) for API key, if needed
# configuration.api_key_prefix['api_key'] = 'Bearer'

# Enter a context with an instance of the API client
with openapi_client.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = openapi_client.OrdersApi(api_client)
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 
    id = 4053100 # int | A unique internal identifier of the **Order** in B2Brouter.
    mark_as_order_request = openapi_client.MarkAsOrderRequest() # MarkAsOrderRequest | Attributes to update the state of the order (optional)

    try:
        # Switch order state
        api_instance.mark_as_order(format, id, mark_as_order_request=mark_as_order_request)
    except Exception as e:
        print("Exception when calling OrdersApi->mark_as_order: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 
 **id** | **int**| A unique internal identifier of the **Order** in B2Brouter. | 
 **mark_as_order_request** | [**MarkAsOrderRequest**](MarkAsOrderRequest.md)| Attributes to update the state of the order | [optional] 

### Return type

void (empty response body)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** |  State successfully switched |  -  |
**401** |  Unauthorized |  -  |
**404** |  Order not found |  -  |
**422** |  Unprocessable Entity |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

