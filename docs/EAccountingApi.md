# openapi_client.EAccountingApi

All URIs are relative to *https://app-staging.b2brouter.net*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_connected_accounts**](EAccountingApi.md#get_connected_accounts) | **GET** /accounts/{account}/eaccounting/connected_accounts | List connected accounts


# **get_connected_accounts**
> GetConnectedAccounts200Response get_connected_accounts(account, offset=offset, limit=limit)

List connected accounts

This endpoint list all connected client accounts associated through eAccounting connection with your account.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_connected_accounts200_response import GetConnectedAccounts200Response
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
    api_instance = openapi_client.EAccountingApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    offset = 0 # int | Jump to the first object. (optional) (default to 0)
    limit = 25 # int | Number of items in the response (500 maximum) (optional) (default to 25)

    try:
        # List connected accounts
        api_response = api_instance.get_connected_accounts(account, offset=offset, limit=limit)
        print("The response of EAccountingApi->get_connected_accounts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling EAccountingApi->get_connected_accounts: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **offset** | **int**| Jump to the first object. | [optional] [default to 0]
 **limit** | **int**| Number of items in the response (500 maximum) | [optional] [default to 25]

### Return type

[**GetConnectedAccounts200Response**](GetConnectedAccounts200Response.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful operation |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

