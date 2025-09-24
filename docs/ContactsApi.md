# openapi_client.ContactsApi

All URIs are relative to *https://app-staging.b2brouter.net*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_contact**](ContactsApi.md#create_contact) | **POST** /projects/{account}/clients.{format} | Create a contact
[**delete_contact**](ContactsApi.md#delete_contact) | **DELETE** /clients/{id}.{format} | Delete a contact
[**get_contact**](ContactsApi.md#get_contact) | **GET** /clients/{id}.{format} | Get a contact (client/provider)
[**get_contacts**](ContactsApi.md#get_contacts) | **GET** /projects/{account}/clients.{format} | List contacts
[**put_contact**](ContactsApi.md#put_contact) | **PUT** /clients/{id}.{format} | Update a contact


# **create_contact**
> ClientWithRequiredAttributes create_contact(account, format, get_contact200_response=get_contact200_response)

Create a contact

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.client_with_required_attributes import ClientWithRequiredAttributes
from openapi_client.models.get_contact200_response import GetContact200Response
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
    api_instance = openapi_client.ContactsApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 
    get_contact200_response = openapi_client.GetContact200Response() # GetContact200Response | The Contact object in format JSON to create (optional)

    try:
        # Create a contact
        api_response = api_instance.create_contact(account, format, get_contact200_response=get_contact200_response)
        print("The response of ContactsApi->create_contact:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ContactsApi->create_contact: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 
 **get_contact200_response** | [**GetContact200Response**](GetContact200Response.md)| The Contact object in format JSON to create | [optional] 

### Return type

[**ClientWithRequiredAttributes**](ClientWithRequiredAttributes.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: application/json, application/xml
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Contact has been created |  -  |
**422** | The customer has not been created due to validation errors (the payload of the response contains the error message) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_contact**
> delete_contact(id, format)

Delete a contact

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
    api_instance = openapi_client.ContactsApi(api_client)
    id = 123 # int | A unique internal identifier of the client/provider in B2Brouter. 
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 

    try:
        # Delete a contact
        api_instance.delete_contact(id, format)
    except Exception as e:
        print("Exception when calling ContactsApi->delete_contact: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique internal identifier of the client/provider in B2Brouter.  | 
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 

### Return type

void (empty response body)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Contact has been deleted |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Contact not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_contact**
> GetContact200Response get_contact(id, format)

Get a contact (client/provider)

Returns a client entity

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_contact200_response import GetContact200Response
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
    api_instance = openapi_client.ContactsApi(api_client)
    id = 123 # int | A unique internal identifier of the client/provider in B2Brouter. 
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 

    try:
        # Get a contact (client/provider)
        api_response = api_instance.get_contact(id, format)
        print("The response of ContactsApi->get_contact:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ContactsApi->get_contact: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique internal identifier of the client/provider in B2Brouter.  | 
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 

### Return type

[**GetContact200Response**](GetContact200Response.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/xml

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Returns a client |  -  |
**404** | Client not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_contacts**
> GetContacts200Response get_contacts(account, format, offset=offset, limit=limit, name=name, is_client=is_client, is_provider=is_provider, integration_code=integration_code)

List contacts

Returns an array of the contacts of the specify project.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_contacts200_response import GetContacts200Response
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
    api_instance = openapi_client.ContactsApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 
    offset = 0 # int | Jump to the first object. (optional) (default to 0)
    limit = 25 # int | Number of items in the response (500 maximum) (optional) (default to 25)
    name = 'John Doe' # str | Search field. Searches on the customer name, address and VAT code. (optional)
    is_client = true # bool | Filter on contact type, if it is client. (optional)
    is_provider = true # bool | Filter on contact type, if it is provider. (optional)
    integration_code = '123' # str | Filter on integration_code. Performs an exact match search. (optional)

    try:
        # List contacts
        api_response = api_instance.get_contacts(account, format, offset=offset, limit=limit, name=name, is_client=is_client, is_provider=is_provider, integration_code=integration_code)
        print("The response of ContactsApi->get_contacts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ContactsApi->get_contacts: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 
 **offset** | **int**| Jump to the first object. | [optional] [default to 0]
 **limit** | **int**| Number of items in the response (500 maximum) | [optional] [default to 25]
 **name** | **str**| Search field. Searches on the customer name, address and VAT code. | [optional] 
 **is_client** | **bool**| Filter on contact type, if it is client. | [optional] 
 **is_provider** | **bool**| Filter on contact type, if it is provider. | [optional] 
 **integration_code** | **str**| Filter on integration_code. Performs an exact match search. | [optional] 

### Return type

[**GetContacts200Response**](GetContacts200Response.md)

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
**404** | Not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **put_contact**
> put_contact(id, format, put_contact_request=put_contact_request)

Update a contact

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.put_contact_request import PutContactRequest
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
    api_instance = openapi_client.ContactsApi(api_client)
    id = 123 # int | A unique internal identifier of the client/provider in B2Brouter. 
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 
    put_contact_request = openapi_client.PutContactRequest() # PutContactRequest | The Contact object in format JSON to update (optional)

    try:
        # Update a contact
        api_instance.put_contact(id, format, put_contact_request=put_contact_request)
    except Exception as e:
        print("Exception when calling ContactsApi->put_contact: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique internal identifier of the client/provider in B2Brouter.  | 
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 
 **put_contact_request** | [**PutContactRequest**](PutContactRequest.md)| The Contact object in format JSON to update | [optional] 

### Return type

void (empty response body)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/xml

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Contact updated input |  -  |
**422** | The customer has not been updated due to validation errors (the payload of the response contains the error message) |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

