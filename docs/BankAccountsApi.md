# openapi_client.BankAccountsApi

All URIs are relative to *https://app-staging.b2brouter.net*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_bank_account**](BankAccountsApi.md#create_bank_account) | **POST** /accounts/{account}/bank_accounts | Create a bank account
[**delete_bank_account**](BankAccountsApi.md#delete_bank_account) | **DELETE** /accounts/{account}/bank_accounts/{id} | Delete a bank account
[**get_bank_account**](BankAccountsApi.md#get_bank_account) | **GET** /accounts/{account}/bank_accounts/{id} | Get a bank account
[**get_bank_accounts**](BankAccountsApi.md#get_bank_accounts) | **GET** /accounts/{account}/bank_accounts | List bank accounts
[**put_bank_account**](BankAccountsApi.md#put_bank_account) | **PUT** /accounts/{account}/bank_accounts/{id} | Update a bank account


# **create_bank_account**
> CreateBankAccount200Response create_bank_account(account, create_bank_account_request=create_bank_account_request)

Create a bank account

Creates a new bank account.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.create_bank_account200_response import CreateBankAccount200Response
from openapi_client.models.create_bank_account_request import CreateBankAccountRequest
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
    api_instance = openapi_client.BankAccountsApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    create_bank_account_request = openapi_client.CreateBankAccountRequest() # CreateBankAccountRequest | Bank account object in format JSON to create (optional)

    try:
        # Create a bank account
        api_response = api_instance.create_bank_account(account, create_bank_account_request=create_bank_account_request)
        print("The response of BankAccountsApi->create_bank_account:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BankAccountsApi->create_bank_account: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **create_bank_account_request** | [**CreateBankAccountRequest**](CreateBankAccountRequest.md)| Bank account object in format JSON to create | [optional] 

### Return type

[**CreateBankAccount200Response**](CreateBankAccount200Response.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful operation |  -  |
**401** | Unauthorized |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_bank_account**
> DeleteBankAccount200Response delete_bank_account(account, id)

Delete a bank account

Deletes an existing bank account associated with an account.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.delete_bank_account200_response import DeleteBankAccount200Response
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
    api_instance = openapi_client.BankAccountsApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    id = 123 # int | A unique internal identifier of the bank account in B2Brouter.

    try:
        # Delete a bank account
        api_response = api_instance.delete_bank_account(account, id)
        print("The response of BankAccountsApi->delete_bank_account:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BankAccountsApi->delete_bank_account: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **id** | **int**| A unique internal identifier of the bank account in B2Brouter. | 

### Return type

[**DeleteBankAccount200Response**](DeleteBankAccount200Response.md)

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

# **get_bank_account**
> CreateBankAccount200Response get_bank_account(account, id)

Get a bank account

Returns a bank account associated with an account

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.create_bank_account200_response import CreateBankAccount200Response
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
    api_instance = openapi_client.BankAccountsApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    id = 123 # int | A unique internal identifier of the bank account in B2Brouter.

    try:
        # Get a bank account
        api_response = api_instance.get_bank_account(account, id)
        print("The response of BankAccountsApi->get_bank_account:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BankAccountsApi->get_bank_account: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **id** | **int**| A unique internal identifier of the bank account in B2Brouter. | 

### Return type

[**CreateBankAccount200Response**](CreateBankAccount200Response.md)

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

# **get_bank_accounts**
> GetBankAccounts200Response get_bank_accounts(account, offset=offset, limit=limit)

List bank accounts

Returns an array of the bank accounts of the account.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_bank_accounts200_response import GetBankAccounts200Response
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
    api_instance = openapi_client.BankAccountsApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    offset = 0 # int | Jump to the first object. (optional) (default to 0)
    limit = 25 # int | Number of items in the response (500 maximum) (optional) (default to 25)

    try:
        # List bank accounts
        api_response = api_instance.get_bank_accounts(account, offset=offset, limit=limit)
        print("The response of BankAccountsApi->get_bank_accounts:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BankAccountsApi->get_bank_accounts: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **offset** | **int**| Jump to the first object. | [optional] [default to 0]
 **limit** | **int**| Number of items in the response (500 maximum) | [optional] [default to 25]

### Return type

[**GetBankAccounts200Response**](GetBankAccounts200Response.md)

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

# **put_bank_account**
> CreateBankAccount200Response put_bank_account(account, id, create_bank_account_request=create_bank_account_request)

Update a bank account

Updates a bank account associated with an account.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.create_bank_account200_response import CreateBankAccount200Response
from openapi_client.models.create_bank_account_request import CreateBankAccountRequest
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
    api_instance = openapi_client.BankAccountsApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    id = 123 # int | A unique internal identifier of the bank account in B2Brouter.
    create_bank_account_request = openapi_client.CreateBankAccountRequest() # CreateBankAccountRequest | The bank account object in format JSON to update (optional)

    try:
        # Update a bank account
        api_response = api_instance.put_bank_account(account, id, create_bank_account_request=create_bank_account_request)
        print("The response of BankAccountsApi->put_bank_account:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling BankAccountsApi->put_bank_account: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **id** | **int**| A unique internal identifier of the bank account in B2Brouter. | 
 **create_bank_account_request** | [**CreateBankAccountRequest**](CreateBankAccountRequest.md)| The bank account object in format JSON to update | [optional] 

### Return type

[**CreateBankAccount200Response**](CreateBankAccount200Response.md)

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

