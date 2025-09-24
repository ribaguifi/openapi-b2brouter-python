# openapi_client.TransportsApi

All URIs are relative to *https://app-staging.b2brouter.net*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_transport**](TransportsApi.md#create_transport) | **POST** /accounts/{account}/transports | Create a transport configuration
[**delete_transport**](TransportsApi.md#delete_transport) | **DELETE** /accounts/{account}/transports/{code} | Delete a transport configuration
[**get_transport**](TransportsApi.md#get_transport) | **GET** /accounts/{account}/transports/{code} | Retrieve a transport configuration
[**get_transports**](TransportsApi.md#get_transports) | **GET** /accounts/{account}/transports | List configured transports
[**put_transport**](TransportsApi.md#put_transport) | **PUT** /accounts/{account}/transports/{code} | Update a transport configuration


# **create_transport**
> CreateTransport200Response create_transport(account, create_transport_request=create_transport_request)

Create a transport configuration

Some transport types needs configuration. Configurable transport types are: b2brouter, email, peppol, es.pecam, es.eusko_jaurlaritza, edicom, ediversa.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.create_transport200_response import CreateTransport200Response
from openapi_client.models.create_transport_request import CreateTransportRequest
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
    api_instance = openapi_client.TransportsApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    create_transport_request = openapi_client.CreateTransportRequest() # CreateTransportRequest | The transport configuration to create (optional)

    try:
        # Create a transport configuration
        api_response = api_instance.create_transport(account, create_transport_request=create_transport_request)
        print("The response of TransportsApi->create_transport:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TransportsApi->create_transport: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **create_transport_request** | [**CreateTransportRequest**](CreateTransportRequest.md)| The transport configuration to create | [optional] 

### Return type

[**CreateTransport200Response**](CreateTransport200Response.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: application/json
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

# **delete_transport**
> DeleteTransport200Response delete_transport(account, code)

Delete a transport configuration

This endpoint deletes a transport configuration associated with an account.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.delete_transport200_response import DeleteTransport200Response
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
    api_instance = openapi_client.TransportsApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    code = 'peppol' # str | Code of the transport

    try:
        # Delete a transport configuration
        api_response = api_instance.delete_transport(account, code)
        print("The response of TransportsApi->delete_transport:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TransportsApi->delete_transport: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **code** | **str**| Code of the transport | 

### Return type

[**DeleteTransport200Response**](DeleteTransport200Response.md)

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

# **get_transport**
> GetTransport200Response get_transport(account, code)

Retrieve a transport configuration

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_transport200_response import GetTransport200Response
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
    api_instance = openapi_client.TransportsApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    code = 'peppol' # str | Code of the transport

    try:
        # Retrieve a transport configuration
        api_response = api_instance.get_transport(account, code)
        print("The response of TransportsApi->get_transport:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TransportsApi->get_transport: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **code** | **str**| Code of the transport | 

### Return type

[**GetTransport200Response**](GetTransport200Response.md)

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

# **get_transports**
> GetTransports200Response get_transports(account, offset=offset, limit=limit)

List configured transports

This endpoint list all transports this account has configured.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_transports200_response import GetTransports200Response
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
    api_instance = openapi_client.TransportsApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    offset = 0 # int | Jump to the first object. (optional) (default to 0)
    limit = 25 # int | Number of items in the response (500 maximum) (optional) (default to 25)

    try:
        # List configured transports
        api_response = api_instance.get_transports(account, offset=offset, limit=limit)
        print("The response of TransportsApi->get_transports:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TransportsApi->get_transports: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **offset** | **int**| Jump to the first object. | [optional] [default to 0]
 **limit** | **int**| Number of items in the response (500 maximum) | [optional] [default to 25]

### Return type

[**GetTransports200Response**](GetTransports200Response.md)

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

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **put_transport**
> CreateTransport200Response put_transport(account, code, get_transport200_response=get_transport200_response)

Update a transport configuration

This endpoint updates a transport configuration associated with an account.


### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.create_transport200_response import CreateTransport200Response
from openapi_client.models.get_transport200_response import GetTransport200Response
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
    api_instance = openapi_client.TransportsApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    code = 'peppol' # str | Code of the transport
    get_transport200_response = openapi_client.GetTransport200Response() # GetTransport200Response | The transport configuration to update (optional)

    try:
        # Update a transport configuration
        api_response = api_instance.put_transport(account, code, get_transport200_response=get_transport200_response)
        print("The response of TransportsApi->put_transport:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TransportsApi->put_transport: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **code** | **str**| Code of the transport | 
 **get_transport200_response** | [**GetTransport200Response**](GetTransport200Response.md)| The transport configuration to update | [optional] 

### Return type

[**CreateTransport200Response**](CreateTransport200Response.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: application/json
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

