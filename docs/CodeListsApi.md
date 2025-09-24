# openapi_client.CodeListsApi

All URIs are relative to *https://app-staging.b2brouter.net*

Method | HTTP request | Description
------------- | ------------- | -------------
[**get_channels**](CodeListsApi.md#get_channels) | **GET** /users/channels.{format} | List available channels
[**get_countries**](CodeListsApi.md#get_countries) | **GET** /users/countries.{format} | List countries
[**get_currencies**](CodeListsApi.md#get_currencies) | **GET** /users/currencies.{format} | List of currencies
[**get_document_types**](CodeListsApi.md#get_document_types) | **GET** /document_types.{format} | List of available document types
[**get_invoice_states**](CodeListsApi.md#get_invoice_states) | **GET** /users/invoice_states.{format} | List of available invoice status
[**get_languages**](CodeListsApi.md#get_languages) | **GET** /users/languages.{format} | List of available languages
[**get_schemes**](CodeListsApi.md#get_schemes) | **GET** /users/schemes.{format} | List schemes
[**get_transport_types**](CodeListsApi.md#get_transport_types) | **GET** /transport_types.{format} | List of available transport types


# **get_channels**
> GetChannels200Response get_channels(format)

List available channels

DEPRECATED. Use /transport_types.json instead.

Returns an array of channels / connections you can use to send or receive
documents


### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_channels200_response import GetChannels200Response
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
    api_instance = openapi_client.CodeListsApi(api_client)
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 

    try:
        # List available channels
        api_response = api_instance.get_channels(format)
        print("The response of CodeListsApi->get_channels:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeListsApi->get_channels: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 

### Return type

[**GetChannels200Response**](GetChannels200Response.md)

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

# **get_countries**
> GetCountries200Response get_countries(format)

List countries

Returns an array of countries where is available to use B2BRouter.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_countries200_response import GetCountries200Response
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
    api_instance = openapi_client.CodeListsApi(api_client)
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 

    try:
        # List countries
        api_response = api_instance.get_countries(format)
        print("The response of CodeListsApi->get_countries:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeListsApi->get_countries: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 

### Return type

[**GetCountries200Response**](GetCountries200Response.md)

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

# **get_currencies**
> GetCurrencies200Response get_currencies(format)

List of currencies

Returns an array of available currencies

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_currencies200_response import GetCurrencies200Response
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
    api_instance = openapi_client.CodeListsApi(api_client)
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 

    try:
        # List of currencies
        api_response = api_instance.get_currencies(format)
        print("The response of CodeListsApi->get_currencies:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeListsApi->get_currencies: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 

### Return type

[**GetCurrencies200Response**](GetCurrencies200Response.md)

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

# **get_document_types**
> GetDocumentTypes200Response get_document_types(format)

List of available document types

Returns a list of all available document types in b2brouter.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_document_types200_response import GetDocumentTypes200Response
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
    api_instance = openapi_client.CodeListsApi(api_client)
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 

    try:
        # List of available document types
        api_response = api_instance.get_document_types(format)
        print("The response of CodeListsApi->get_document_types:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeListsApi->get_document_types: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 

### Return type

[**GetDocumentTypes200Response**](GetDocumentTypes200Response.md)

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

# **get_invoice_states**
> GetInvoiceStates200Response get_invoice_states(format)

List of available invoice status

Return an array of all available states of invoice.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_invoice_states200_response import GetInvoiceStates200Response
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
    api_instance = openapi_client.CodeListsApi(api_client)
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 

    try:
        # List of available invoice status
        api_response = api_instance.get_invoice_states(format)
        print("The response of CodeListsApi->get_invoice_states:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeListsApi->get_invoice_states: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 

### Return type

[**GetInvoiceStates200Response**](GetInvoiceStates200Response.md)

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

# **get_languages**
> GetLanguages200Response get_languages(format)

List of available languages

Returns a list of all available languages in b2brouter.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_languages200_response import GetLanguages200Response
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
    api_instance = openapi_client.CodeListsApi(api_client)
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 

    try:
        # List of available languages
        api_response = api_instance.get_languages(format)
        print("The response of CodeListsApi->get_languages:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeListsApi->get_languages: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 

### Return type

[**GetLanguages200Response**](GetLanguages200Response.md)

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

# **get_schemes**
> GetSchemes200Response get_schemes(format)

List schemes

Returns an array of available schemes to use.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_schemes200_response import GetSchemes200Response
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
    api_instance = openapi_client.CodeListsApi(api_client)
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 

    try:
        # List schemes
        api_response = api_instance.get_schemes(format)
        print("The response of CodeListsApi->get_schemes:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeListsApi->get_schemes: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 

### Return type

[**GetSchemes200Response**](GetSchemes200Response.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful operation |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_transport_types**
> GetTransportTypes200Response get_transport_types(format)

List of available transport types

Returns a list of all available transport types in b2brouter.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_transport_types200_response import GetTransportTypes200Response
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
    api_instance = openapi_client.CodeListsApi(api_client)
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 

    try:
        # List of available transport types
        api_response = api_instance.get_transport_types(format)
        print("The response of CodeListsApi->get_transport_types:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeListsApi->get_transport_types: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 

### Return type

[**GetTransportTypes200Response**](GetTransportTypes200Response.md)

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

