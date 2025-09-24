# openapi_client.TaxReportSettingsApi

All URIs are relative to *https://app-staging.b2brouter.net*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_tax_report_setting**](TaxReportSettingsApi.md#create_tax_report_setting) | **POST** /accounts/{account}/tax_report_settings | Create a tax report setting
[**delete_tax_report_setting**](TaxReportSettingsApi.md#delete_tax_report_setting) | **DELETE** /accounts/{account}/tax_report_settings/{code} | Delete a tax report setting
[**get_tax_report_setting**](TaxReportSettingsApi.md#get_tax_report_setting) | **GET** /accounts/{account}/tax_report_settings/{code} | Retrieve a tax report setting
[**get_tax_report_settings**](TaxReportSettingsApi.md#get_tax_report_settings) | **GET** /accounts/{account}/tax_report_settings | List tax report settings
[**put_tax_report_setting**](TaxReportSettingsApi.md#put_tax_report_setting) | **PUT** /accounts/{account}/tax_report_settings/{code} | Update a tax report setting


# **create_tax_report_setting**
> CreateTaxReportSetting200Response create_tax_report_setting(account, create_tax_report_setting_request=create_tax_report_setting_request)

Create a tax report setting

This endpoint creates a new tax report setting associated with the group.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.create_tax_report_setting200_response import CreateTaxReportSetting200Response
from openapi_client.models.create_tax_report_setting_request import CreateTaxReportSettingRequest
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
    api_instance = openapi_client.TaxReportSettingsApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    create_tax_report_setting_request = openapi_client.CreateTaxReportSettingRequest() # CreateTaxReportSettingRequest | The tax report setting object in format JSON to create (optional)

    try:
        # Create a tax report setting
        api_response = api_instance.create_tax_report_setting(account, create_tax_report_setting_request=create_tax_report_setting_request)
        print("The response of TaxReportSettingsApi->create_tax_report_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxReportSettingsApi->create_tax_report_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **create_tax_report_setting_request** | [**CreateTaxReportSettingRequest**](CreateTaxReportSettingRequest.md)| The tax report setting object in format JSON to create | [optional] 

### Return type

[**CreateTaxReportSetting200Response**](CreateTaxReportSetting200Response.md)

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

# **delete_tax_report_setting**
> DeleteTaxReportSetting200Response delete_tax_report_setting(account, code)

Delete a tax report setting

This endpoint deletes a tax report setting associated with an account.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.delete_tax_report_setting200_response import DeleteTaxReportSetting200Response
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
    api_instance = openapi_client.TaxReportSettingsApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    code = 'verifactu' # str | Code of tax report setting

    try:
        # Delete a tax report setting
        api_response = api_instance.delete_tax_report_setting(account, code)
        print("The response of TaxReportSettingsApi->delete_tax_report_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxReportSettingsApi->delete_tax_report_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **code** | **str**| Code of tax report setting | 

### Return type

[**DeleteTaxReportSetting200Response**](DeleteTaxReportSetting200Response.md)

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

# **get_tax_report_setting**
> GetTaxReportSetting200Response get_tax_report_setting(account, code)

Retrieve a tax report setting

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_tax_report_setting200_response import GetTaxReportSetting200Response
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
    api_instance = openapi_client.TaxReportSettingsApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    code = 'verifactu' # str | Code of tax report setting

    try:
        # Retrieve a tax report setting
        api_response = api_instance.get_tax_report_setting(account, code)
        print("The response of TaxReportSettingsApi->get_tax_report_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxReportSettingsApi->get_tax_report_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **code** | **str**| Code of tax report setting | 

### Return type

[**GetTaxReportSetting200Response**](GetTaxReportSetting200Response.md)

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

# **get_tax_report_settings**
> GetTaxReportSettings200Response get_tax_report_settings(account, offset=offset, limit=limit)

List tax report settings

This endpoint list all tax report settings this account has configured.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_tax_report_settings200_response import GetTaxReportSettings200Response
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
    api_instance = openapi_client.TaxReportSettingsApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    offset = 0 # int | Jump to the first object. (optional) (default to 0)
    limit = 25 # int | Number of items in the response (500 maximum) (optional) (default to 25)

    try:
        # List tax report settings
        api_response = api_instance.get_tax_report_settings(account, offset=offset, limit=limit)
        print("The response of TaxReportSettingsApi->get_tax_report_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxReportSettingsApi->get_tax_report_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **offset** | **int**| Jump to the first object. | [optional] [default to 0]
 **limit** | **int**| Number of items in the response (500 maximum) | [optional] [default to 25]

### Return type

[**GetTaxReportSettings200Response**](GetTaxReportSettings200Response.md)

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

# **put_tax_report_setting**
> PutTaxReportSetting200Response put_tax_report_setting(account, code, put_tax_report_setting_request=put_tax_report_setting_request)

Update a tax report setting

This endpoint updates a tax report setting associated with an account.


### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.put_tax_report_setting200_response import PutTaxReportSetting200Response
from openapi_client.models.put_tax_report_setting_request import PutTaxReportSettingRequest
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
    api_instance = openapi_client.TaxReportSettingsApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    code = 'verifactu' # str | Code of tax report setting
    put_tax_report_setting_request = openapi_client.PutTaxReportSettingRequest() # PutTaxReportSettingRequest | The tax report setting object in format JSON to update (optional)

    try:
        # Update a tax report setting
        api_response = api_instance.put_tax_report_setting(account, code, put_tax_report_setting_request=put_tax_report_setting_request)
        print("The response of TaxReportSettingsApi->put_tax_report_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxReportSettingsApi->put_tax_report_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **code** | **str**| Code of tax report setting | 
 **put_tax_report_setting_request** | [**PutTaxReportSettingRequest**](PutTaxReportSettingRequest.md)| The tax report setting object in format JSON to update | [optional] 

### Return type

[**PutTaxReportSetting200Response**](PutTaxReportSetting200Response.md)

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

