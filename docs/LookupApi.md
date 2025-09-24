# openapi_client.LookupApi

All URIs are relative to *https://app-staging.b2brouter.net*

Method | HTTP request | Description
------------- | ------------- | -------------
[**lookup_directory_by_country**](LookupApi.md#lookup_directory_by_country) | **GET** /api/v1/directory/{country}/{id}.json | Show company from Directory (by country code)
[**lookup_directory_by_country_and_scheme**](LookupApi.md#lookup_directory_by_country_and_scheme) | **GET** /api/v1/directory/{country}/{scheme}/{id}.json | Show company from Directory (by country and scheme codes)
[**lookup_directory_by_scheme**](LookupApi.md#lookup_directory_by_scheme) | **GET** /api/v1/directory/{scheme}/{id}.json | Show company from Directory (by scheme code)


# **lookup_directory_by_country**
> ExternalCompany lookup_directory_by_country(country, id)

Show company from Directory (by country code)

Return the information about specified company that lists in our Directory

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.external_company import ExternalCompany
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
    api_instance = openapi_client.LookupApi(api_client)
    country = 'es' # str | Country identifier of the company.
    id = 'ES123456789, 123456789' # str | Value of the company identifier. You can introduce id without the prefix

    try:
        # Show company from Directory (by country code)
        api_response = api_instance.lookup_directory_by_country(country, id)
        print("The response of LookupApi->lookup_directory_by_country:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LookupApi->lookup_directory_by_country: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **country** | **str**| Country identifier of the company. | 
 **id** | **str**| Value of the company identifier. You can introduce id without the prefix | 

### Return type

[**ExternalCompany**](ExternalCompany.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returns specified company from directory |  -  |
**401** | Unauthorized |  -  |
**404** | Company not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **lookup_directory_by_country_and_scheme**
> ExternalCompany lookup_directory_by_country_and_scheme(country, scheme, id)

Show company from Directory (by country and scheme codes)

Return the information about specified company that lists in our Directory

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.external_company import ExternalCompany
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
    api_instance = openapi_client.LookupApi(api_client)
    country = 'es' # str | Country identifier of the company.
    scheme = 9920 # int | Scheme number of the company identifier
    id = 'ES123456789, 123456789' # str | Value of the company identifier. You can introduce id without the prefix

    try:
        # Show company from Directory (by country and scheme codes)
        api_response = api_instance.lookup_directory_by_country_and_scheme(country, scheme, id)
        print("The response of LookupApi->lookup_directory_by_country_and_scheme:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LookupApi->lookup_directory_by_country_and_scheme: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **country** | **str**| Country identifier of the company. | 
 **scheme** | **int**| Scheme number of the company identifier | 
 **id** | **str**| Value of the company identifier. You can introduce id without the prefix | 

### Return type

[**ExternalCompany**](ExternalCompany.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returns specified company from directory |  -  |
**401** | Unauthorized |  -  |
**404** | Company not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **lookup_directory_by_scheme**
> ExternalCompany lookup_directory_by_scheme(scheme, id)

Show company from Directory (by scheme code)

Return the information about specified company that lists in our Directory

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.external_company import ExternalCompany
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
    api_instance = openapi_client.LookupApi(api_client)
    scheme = 9920 # int | Scheme number of the company identifier
    id = 'ES123456789, 123456789' # str | Value of the company identifier. You can introduce id without the prefix

    try:
        # Show company from Directory (by scheme code)
        api_response = api_instance.lookup_directory_by_scheme(scheme, id)
        print("The response of LookupApi->lookup_directory_by_scheme:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling LookupApi->lookup_directory_by_scheme: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scheme** | **int**| Scheme number of the company identifier | 
 **id** | **str**| Value of the company identifier. You can introduce id without the prefix | 

### Return type

[**ExternalCompany**](ExternalCompany.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returns specified company from directory |  -  |
**401** | Unauthorized |  -  |
**404** | Company not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

