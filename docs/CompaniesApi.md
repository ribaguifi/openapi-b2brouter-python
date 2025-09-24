# openapi_client.CompaniesApi

All URIs are relative to *https://app-staging.b2brouter.net*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_companies**](CompaniesApi.md#get_companies) | **GET** /projects.{format} | List companies
[**get_company**](CompaniesApi.md#get_company) | **GET** /projects/{account}/my_company.{format} | Show company


# **get_companies**
> GetCompanies200Response get_companies(format, offset=offset, limit=limit)

List companies

Returns all the projects/companies to which the user has access to.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_companies200_response import GetCompanies200Response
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
    api_instance = openapi_client.CompaniesApi(api_client)
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 
    offset = 0 # int | Jump to the first object. (optional) (default to 0)
    limit = 25 # int | Number of items in the response (500 maximum) (optional) (default to 25)

    try:
        # List companies
        api_response = api_instance.get_companies(format, offset=offset, limit=limit)
        print("The response of CompaniesApi->get_companies:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CompaniesApi->get_companies: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 
 **offset** | **int**| Jump to the first object. | [optional] [default to 0]
 **limit** | **int**| Number of items in the response (500 maximum) | [optional] [default to 25]

### Return type

[**GetCompanies200Response**](GetCompanies200Response.md)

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
**406** | Not Acceptable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_company**
> GetCompany200Response get_company(format, account)

Show company

Return the information about your company.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_company200_response import GetCompany200Response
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
    api_instance = openapi_client.CompaniesApi(api_client)
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 
    account = 'my-account' # str | Account identifier (ID)

    try:
        # Show company
        api_response = api_instance.get_company(format, account)
        print("The response of CompaniesApi->get_company:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CompaniesApi->get_company: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 
 **account** | **str**| Account identifier (ID) | 

### Return type

[**GetCompany200Response**](GetCompany200Response.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/xml

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returns your company |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Project not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

