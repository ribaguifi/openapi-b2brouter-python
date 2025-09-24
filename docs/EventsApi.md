# openapi_client.EventsApi

All URIs are relative to *https://app-staging.b2brouter.net*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_events**](EventsApi.md#get_events) | **GET** /projects/{account}/events.{format} | List of events


# **get_events**
> GetEvents200Response get_events(account, format, offset=offset, limit=limit, invoice_id=invoice_id, tax_report_id=tax_report_id, date_from=date_from, date_to=date_to)

List of events

Returns a paginated list of the events of a project.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_events200_response import GetEvents200Response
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
    api_instance = openapi_client.EventsApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 
    offset = 0 # int | Jump to the first object. (optional) (default to 0)
    limit = 25 # int | Number of items in the response (500 maximum) (optional) (default to 25)
    invoice_id = 123 # int | Filtered per invoice. (optional)
    tax_report_id = 123 # int | Filtered per tax_report. (optional)
    date_from = '2024-09-12' # date | Filter from submission date. (optional)
    date_to = '2024-09-12' # date | Filter to submission date (optional)

    try:
        # List of events
        api_response = api_instance.get_events(account, format, offset=offset, limit=limit, invoice_id=invoice_id, tax_report_id=tax_report_id, date_from=date_from, date_to=date_to)
        print("The response of EventsApi->get_events:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EventsApi->get_events: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 
 **offset** | **int**| Jump to the first object. | [optional] [default to 0]
 **limit** | **int**| Number of items in the response (500 maximum) | [optional] [default to 25]
 **invoice_id** | **int**| Filtered per invoice. | [optional] 
 **tax_report_id** | **int**| Filtered per tax_report. | [optional] 
 **date_from** | **date**| Filter from submission date. | [optional] 
 **date_to** | **date**| Filter to submission date | [optional] 

### Return type

[**GetEvents200Response**](GetEvents200Response.md)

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

