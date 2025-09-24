# openapi_client.LedgersApi

All URIs are relative to *https://app-staging.b2brouter.net*

Method | HTTP request | Description
------------- | ------------- | -------------
[**download_ledger**](LedgersApi.md#download_ledger) | **GET** /api/v1/ledgers/{id}/download | [New Tax Report API] Download a Ledger
[**download_response_ledger**](LedgersApi.md#download_response_ledger) | **GET** /api/v1/ledgers/{id}/download_response | [New Tax Report API] Download the response for a Ledger
[**import_ledger**](LedgersApi.md#import_ledger) | **POST** /api/v1/accounts/{account}/ledgers/import | [BETA][New Tax Report API] Import a ledger


# **download_ledger**
> object download_ledger(id)

[New Tax Report API] Download a Ledger

[New Tax Report API] Download a Ledger, the XML document sent to the Tax Authority.
Note that sending the ledger to the Tax Authority is an asynchronous  process. No ledger can be downloaded until all tax reports in the ledger have been chained,

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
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
    api_instance = openapi_client.LedgersApi(api_client)
    id = 405 # int | A unique internal identifier of the Ledger in B2Brouter. 

    try:
        # [New Tax Report API] Download a Ledger
        api_response = api_instance.download_ledger(id)
        print("The response of LedgersApi->download_ledger:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LedgersApi->download_ledger: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique internal identifier of the Ledger in B2Brouter.  | 

### Return type

**object**

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/xml

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**403** | Unauthorized |  -  |
**404** | Tax Report not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **download_response_ledger**
> object download_response_ledger(id)

[New Tax Report API] Download the response for a Ledger

[New Tax Report API] Download the response from the Tax Authority for a Ledger.
Note that sending the ledger to the Tax Authority is an asynchronous process. No response can be downloaded until B2Brouter receives it from the Tax Authority.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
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
    api_instance = openapi_client.LedgersApi(api_client)
    id = 405 # int | A unique internal identifier of the Ledger in B2Brouter. 

    try:
        # [New Tax Report API] Download the response for a Ledger
        api_response = api_instance.download_response_ledger(id)
        print("The response of LedgersApi->download_response_ledger:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LedgersApi->download_response_ledger: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique internal identifier of the Ledger in B2Brouter.  | 

### Return type

**object**

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/xml

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**403** | Unauthorized |  -  |
**404** | Tax Report not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **import_ledger**
> ImportLedger201Response import_ledger(account, body)

[BETA][New Tax Report API] Import a ledger

[BETA][New Tax Report API] Import a ledger by providing a raw XML payload.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.import_ledger201_response import ImportLedger201Response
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
    api_instance = openapi_client.LedgersApi(api_client)
    account = 56 # int | The ID of the account.
    body = None # bytearray | The raw XML payload of the ledger.

    try:
        # [BETA][New Tax Report API] Import a ledger
        api_response = api_instance.import_ledger(account, body)
        print("The response of LedgersApi->import_ledger:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LedgersApi->import_ledger: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **int**| The ID of the account. | 
 **body** | **bytearray**| The raw XML payload of the ledger. | 

### Return type

[**ImportLedger201Response**](ImportLedger201Response.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: application/octet-stream
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | The ledger was successfully imported. |  -  |
**406** | The request&#39;s \&quot;Content-Type\&quot; header is not \&quot;application/octet-stream\&quot;. |  -  |
**422** | The provided XML is invalid. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

