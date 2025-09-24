# openapi_client.TaxReportsApi

All URIs are relative to *https://app-staging.b2brouter.net*

Method | HTTP request | Description
------------- | ------------- | -------------
[**annulate_tax_report**](TaxReportsApi.md#annulate_tax_report) | **POST** /tax_reports/{id}/annullate.json | [Deprecated] Annulates a tax report
[**download_tax_report**](TaxReportsApi.md#download_tax_report) | **GET** /tax_reports/{id}/download.{format} | [Deprecated] Download the tax report
[**get_tax_report**](TaxReportsApi.md#get_tax_report) | **GET** /tax_reports/{id}.{format} | [Deprecated] Get a tax report
[**get_tax_report_with_document_type**](TaxReportsApi.md#get_tax_report_with_document_type) | **GET** /tax_reports/{id}/as/{document_type_code} | [Deprecated] Get the TaxReport with the specified document type
[**get_tax_reports**](TaxReportsApi.md#get_tax_reports) | **GET** /projects/{account}/tax_reports.{format} | [Deprecated] List tax reports
[**new_annulate_tax_report**](TaxReportsApi.md#new_annulate_tax_report) | **DELETE** /api/v1/tax_reports/{id} | [New Tax Report API] Annulates a tax report
[**new_create_tax_report**](TaxReportsApi.md#new_create_tax_report) | **POST** /api/v1/accounts/{account}/tax_reports | [New Tax Report API] Create a Tax Report
[**new_download_tax_report**](TaxReportsApi.md#new_download_tax_report) | **GET** /api/v1/tax_reports/{id}/download | [New Tax Report API] Download a tax report
[**new_get_tax_report**](TaxReportsApi.md#new_get_tax_report) | **GET** /api/v1/tax_reports/{id} | [New Tax Report API] Get a tax report
[**new_get_tax_reports**](TaxReportsApi.md#new_get_tax_reports) | **GET** /api/v1/accounts/{account}/tax_reports | [New Tax Report API] List tax reports
[**new_import_tax_report**](TaxReportsApi.md#new_import_tax_report) | **POST** /api/v1/accounts/{account}/tax_reports/import | [New Tax Report API] Import a Tax Report from an XML file
[**new_modify_tax_report**](TaxReportsApi.md#new_modify_tax_report) | **PATCH** /api/v1/tax_reports/{id} | [New Tax Report API] Correct or Modify a Tax Report
[**send_tax_report**](TaxReportsApi.md#send_tax_report) | **POST** /tax_reports/send_tax_report/{id}.json | [Deprecated] Send a tax report


# **annulate_tax_report**
> annulate_tax_report(id)

[Deprecated] Annulates a tax report

[Deprecated] Please use https://developer.b2brouter.net/reference/new-annulate-tax-report
Annulates a TaxReport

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
    api_instance = openapi_client.TaxReportsApi(api_client)
    id = 4053100 # int | A unique internal identifier of the Tax Report in B2Brouter. 

    try:
        # [Deprecated] Annulates a tax report
        api_instance.annulate_tax_report(id)
    except Exception as e:
        print("Exception when calling TaxReportsApi->annulate_tax_report: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique internal identifier of the Tax Report in B2Brouter.  | 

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
**204** | Successful annulation |  -  |
**403** | Unauthorized |  -  |
**404** | Tax Report not found |  -  |
**422** | Tax Report cannot be annulled |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **download_tax_report**
> GetTaxReport200Response download_tax_report(id, format)

[Deprecated] Download the tax report

[Deprecated] Please use https://developer.b2brouter.net/reference/new-download-tax-report Download the TaxReport

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_tax_report200_response import GetTaxReport200Response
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
    api_instance = openapi_client.TaxReportsApi(api_client)
    id = 4053100 # int | A unique internal identifier of the Tax Report in B2Brouter. 
    format = 'png' # str | Format  The format of the Tax Report can be either PNG or XML. * When requesting the PNG format, the response will be the QR code image. * When requesting the XML format, the response will be the signed XML file. 

    try:
        # [Deprecated] Download the tax report
        api_response = api_instance.download_tax_report(id, format)
        print("The response of TaxReportsApi->download_tax_report:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxReportsApi->download_tax_report: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique internal identifier of the Tax Report in B2Brouter.  | 
 **format** | **str**| Format  The format of the Tax Report can be either PNG or XML. * When requesting the PNG format, the response will be the QR code image. * When requesting the XML format, the response will be the signed XML file.  | 

### Return type

[**GetTaxReport200Response**](GetTaxReport200Response.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/xml, image/png

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**403** | Unauthorized |  -  |
**404** | Tax Report not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_tax_report**
> GetTaxReport200Response get_tax_report(id, format)

[Deprecated] Get a tax report

[Deprecated] Please use https://developer.b2brouter.net/reference/new-get-tax-report
Returns a tax report or a summary of its status
You have to check the status of the tax report that we send in your behalf in order to be able to take the necessary actions in case any error or warning is issued by the Tax Authority. Because of the asynchronous nature of the tax report sending process, there is no guarantee that when you check the status of the tax reports it will already have the response of the Tax Authority. It usually takes a few seconds to complete the transaction. You will know that the transaction is complete if the response of the check of the status of the tax report has an status **registered** or **error**. We recommend you retry the status check until you get a final state on your tax report.
The format **json** returns the state of the tax report, along with other useful information (which depends on the kind of tax report you are sending), such as the timestamp of the sending process, the response of the Tax Authority, etc ...
The format **xml** returns the actual file of the tax report that have been sent to the Tax Authority.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_tax_report200_response import GetTaxReport200Response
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
    api_instance = openapi_client.TaxReportsApi(api_client)
    id = 4053100 # int | A unique internal identifier of the Tax Report in B2Brouter. 
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 

    try:
        # [Deprecated] Get a tax report
        api_response = api_instance.get_tax_report(id, format)
        print("The response of TaxReportsApi->get_tax_report:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxReportsApi->get_tax_report: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique internal identifier of the Tax Report in B2Brouter.  | 
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 

### Return type

[**GetTaxReport200Response**](GetTaxReport200Response.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**403** | Unauthorized |  -  |
**404** | Tax Report not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_tax_report_with_document_type**
> GetTaxReport200Response get_tax_report_with_document_type(id, document_type_code)

[Deprecated] Get the TaxReport with the specified document type

[Deprecated] Please use https://developer.b2brouter.net/reference/new-download-tax-report Get the TaxReport with the specified document type.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_tax_report200_response import GetTaxReport200Response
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
    api_instance = openapi_client.TaxReportsApi(api_client)
    id = 4053100 # int | A unique internal identifier of the Tax Report in B2Brouter. 
    document_type_code = 'xml.tax_report.ticket_bai.issued' # str | An internal identifier that is unique to each **Document Type** within B2Brouter.<br> You can get all valid document type codes using the **Document Types** endpoint in Code lists section (`/users/document_types.{format}`) for the **document \"TaxReport\"**. 

    try:
        # [Deprecated] Get the TaxReport with the specified document type
        api_response = api_instance.get_tax_report_with_document_type(id, document_type_code)
        print("The response of TaxReportsApi->get_tax_report_with_document_type:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxReportsApi->get_tax_report_with_document_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique internal identifier of the Tax Report in B2Brouter.  | 
 **document_type_code** | **str**| An internal identifier that is unique to each **Document Type** within B2Brouter.&lt;br&gt; You can get all valid document type codes using the **Document Types** endpoint in Code lists section (&#x60;/users/document_types.{format}&#x60;) for the **document \&quot;TaxReport\&quot;**.  | 

### Return type

[**GetTaxReport200Response**](GetTaxReport200Response.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**403** | Unauthorized |  -  |
**404** | Tax Report not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_tax_reports**
> GetTaxReports200Response get_tax_reports(account, format, offset=offset, limit=limit, invoice_id=invoice_id, sent_at_from=sent_at_from)

[Deprecated] List tax reports

[Deprecated] Please use https://developer.b2brouter.net/reference/new-get-tax-reports
Returns a paginated list of the actual tax reports or a summary of their status.
You have to check the status of the tax report that we send in your behalf in order to be able to take the necessary actions in case any error or warning is issued by the Tax Authority. Because of the asynchronous nature of the tax report sending process, there is no guarantee that when you check the status of the tax reports it will already have the response of the Tax Authority. It usually takes a few seconds to complete the transaction. You will know that the transaction is complete if the response of the check of the status of the tax report has an status **registered** or **error**. We recommend you retry the status check until you get a final state on your tax report.
The format **json** returns the state of the tax report, along with other useful information (which depends on the kind of tax report you are sending), such as the timestamp of the sending process, the response of the Tax Authority, etc ...
The format **xml** returns the actual file of the tax report that have been sent to the Tax Authority.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_tax_reports200_response import GetTaxReports200Response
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
    api_instance = openapi_client.TaxReportsApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 
    offset = 0 # int | Jump to the first object. (optional) (default to 0)
    limit = 25 # int | Number of items in the response (500 maximum) (optional) (default to 25)
    invoice_id = 123 # int | Filtered per invoice. (optional)
    sent_at_from = '2024-10-11' # date | Filter on sent date. Tax reports with sent date later than the specified date are returned. (optional)

    try:
        # [Deprecated] List tax reports
        api_response = api_instance.get_tax_reports(account, format, offset=offset, limit=limit, invoice_id=invoice_id, sent_at_from=sent_at_from)
        print("The response of TaxReportsApi->get_tax_reports:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxReportsApi->get_tax_reports: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 
 **offset** | **int**| Jump to the first object. | [optional] [default to 0]
 **limit** | **int**| Number of items in the response (500 maximum) | [optional] [default to 25]
 **invoice_id** | **int**| Filtered per invoice. | [optional] 
 **sent_at_from** | **date**| Filter on sent date. Tax reports with sent date later than the specified date are returned. | [optional] 

### Return type

[**GetTaxReports200Response**](GetTaxReports200Response.md)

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

# **new_annulate_tax_report**
> new_annulate_tax_report(id)

[New Tax Report API] Annulates a tax report

[New Tax Report API] Annulates a TaxReport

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
    api_instance = openapi_client.TaxReportsApi(api_client)
    id = 4053100 # int | A unique internal identifier of the Tax Report in B2Brouter. 

    try:
        # [New Tax Report API] Annulates a tax report
        api_instance.new_annulate_tax_report(id)
    except Exception as e:
        print("Exception when calling TaxReportsApi->new_annulate_tax_report: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique internal identifier of the Tax Report in B2Brouter.  | 

### Return type

void (empty response body)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful annulation |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **new_create_tax_report**
> NewCreateTaxReport200Response new_create_tax_report(account, new_create_tax_report_request=new_create_tax_report_request)

[New Tax Report API] Create a Tax Report

[New Tax Report API] Creates a Tax Report.
If the creation of the Tax Report is successful, the response of this action will already contain the QR code and the identifier for the Tax Report.
However, you have to check the status of the tax report that we send in your behalf in order to be able to take the necessary actions in case any error or warning is issued by the Tax Authority. Because of the asynchronous nature of the tax report sending process, there is no guarantee that when you check the status of the tax reports it will already have the response of the Tax Authority. It usually takes a few seconds to complete the transaction. You will know that the transaction is complete if the response of the check of the status of the tax report has an status **registered**, **registered_with_errors***, or **error**. We recommend you retry the status check until you get a final state on your tax report, or that you configure [WebHooks](https://developer.b2brouter.net/reference/getnewtaxreportstatechange) for tax report state changes.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.new_create_tax_report200_response import NewCreateTaxReport200Response
from openapi_client.models.new_create_tax_report_request import NewCreateTaxReportRequest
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
    api_instance = openapi_client.TaxReportsApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    new_create_tax_report_request = openapi_client.NewCreateTaxReportRequest() # NewCreateTaxReportRequest | The Tax Report object in JSON format (optional)

    try:
        # [New Tax Report API] Create a Tax Report
        api_response = api_instance.new_create_tax_report(account, new_create_tax_report_request=new_create_tax_report_request)
        print("The response of TaxReportsApi->new_create_tax_report:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxReportsApi->new_create_tax_report: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **new_create_tax_report_request** | [**NewCreateTaxReportRequest**](NewCreateTaxReportRequest.md)| The Tax Report object in JSON format | [optional] 

### Return type

[**NewCreateTaxReport200Response**](NewCreateTaxReport200Response.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **new_download_tax_report**
> NewCreateTaxReport200Response new_download_tax_report(id)

[New Tax Report API] Download a tax report

[New Tax Report API] Download a tax report in the format that is sent to the Tax Authority.
Note that if the Tax Authority requires the tax report to be cleared (such as in Zatca) or chained (such as in Verifactu and TicketBAI) the XML will only contain all the information after the tax report is chained or cleared. Given the the asynchronous nature of this process, there is no guarantee  that when you download the tax reports will be prepared. This process usually only takes a few seconds.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.new_create_tax_report200_response import NewCreateTaxReport200Response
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
    api_instance = openapi_client.TaxReportsApi(api_client)
    id = 4053100 # int | A unique internal identifier of the Tax Report in B2Brouter. 

    try:
        # [New Tax Report API] Download a tax report
        api_response = api_instance.new_download_tax_report(id)
        print("The response of TaxReportsApi->new_download_tax_report:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxReportsApi->new_download_tax_report: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique internal identifier of the Tax Report in B2Brouter.  | 

### Return type

[**NewCreateTaxReport200Response**](NewCreateTaxReport200Response.md)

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

# **new_get_tax_report**
> NewCreateTaxReport200Response new_get_tax_report(id)

[New Tax Report API] Get a tax report

[New Tax Report API] Returns a tax report
You have to check the status of the tax report that we send in your behalf in order to be able to take the necessary actions in case any error or warning is issued by the Tax Authority. Because of the asynchronous nature of the tax report sending process, there is no guarantee that when you check the status of the tax reports it will already have the response of the Tax Authority. It usually takes a few seconds to complete the transaction. You will know that the transaction is complete if the response of the check of the status of the tax report has an status **registered** or **error**. We recommend you retry the status check until you get a final state on your tax report or you configure [WebHooks](https://developer.b2brouter.net/reference/getnewTaxReportstatechange) for tax report state changes.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.new_create_tax_report200_response import NewCreateTaxReport200Response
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
    api_instance = openapi_client.TaxReportsApi(api_client)
    id = 4053100 # int | A unique internal identifier of the Tax Report in B2Brouter. 

    try:
        # [New Tax Report API] Get a tax report
        api_response = api_instance.new_get_tax_report(id)
        print("The response of TaxReportsApi->new_get_tax_report:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxReportsApi->new_get_tax_report: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique internal identifier of the Tax Report in B2Brouter.  | 

### Return type

[**NewCreateTaxReport200Response**](NewCreateTaxReport200Response.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**404** | Not Found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **new_get_tax_reports**
> NewGetTaxReports200Response new_get_tax_reports(account, offset=offset, limit=limit, invoice_id=invoice_id, sent_at_from=sent_at_from, updated_at_from=updated_at_from)

[New Tax Report API] List tax reports

[New Tax Report API] Returns a paginated list of tax reports.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.new_get_tax_reports200_response import NewGetTaxReports200Response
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
    api_instance = openapi_client.TaxReportsApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    offset = 0 # int | Jump to the first object. (optional) (default to 0)
    limit = 25 # int | Number of items in the response (500 maximum) (optional) (default to 25)
    invoice_id = 123 # int | Filtered per invoice. (optional)
    sent_at_from = '2024-10-11' # date | Filter on sent date. Tax reports with sent date later than the specified date are returned. (optional)
    updated_at_from = '2024-10-11' # date | Filter on updated_at date. Entities with updated_at date later than the specified date are returned. (optional)

    try:
        # [New Tax Report API] List tax reports
        api_response = api_instance.new_get_tax_reports(account, offset=offset, limit=limit, invoice_id=invoice_id, sent_at_from=sent_at_from, updated_at_from=updated_at_from)
        print("The response of TaxReportsApi->new_get_tax_reports:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxReportsApi->new_get_tax_reports: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **offset** | **int**| Jump to the first object. | [optional] [default to 0]
 **limit** | **int**| Number of items in the response (500 maximum) | [optional] [default to 25]
 **invoice_id** | **int**| Filtered per invoice. | [optional] 
 **sent_at_from** | **date**| Filter on sent date. Tax reports with sent date later than the specified date are returned. | [optional] 
 **updated_at_from** | **date**| Filter on updated_at date. Entities with updated_at date later than the specified date are returned. | [optional] 

### Return type

[**NewGetTaxReports200Response**](NewGetTaxReports200Response.md)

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

# **new_import_tax_report**
> NewCreateTaxReport200Response new_import_tax_report(account, body=body)

[New Tax Report API] Import a Tax Report from an XML file

[New Tax Report API] Import a Tax Report from an XML file
If the creation of the Tax Report is successful, the response of this action will already contain the QR code and the identifier for the Tax Report. Note that if the XML file has chaining information (eg Huella for VeriFactu), this information will be ignored and our system will perform the chaining process regardless. This is the only way to ensure the integrity of the data sent to the Tax Authority.
Remember that you have to check the status of the tax report that we send in your behalf in order to be able to take the necessary actions in case any error or warning is issued by the Tax Authority. Because of the asynchronous nature of the tax report sending process, there is no guarantee that when you check the status of the tax reports it will already have the response of the Tax Authority. It usually takes a few seconds to complete the transaction. You will know that the transaction is complete if the response of the check of the status of the tax report has an status **registered**, **registered_with_errors***, or **error**. We recommend you retry the status check until you get a final state on your tax report, or that you configure [WebHooks](https://developer.b2brouter.net/reference/getnewtaxreportstatechange) for tax report state changes.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.new_create_tax_report200_response import NewCreateTaxReport200Response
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
    api_instance = openapi_client.TaxReportsApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    body = None # bytearray | The Tax Report XML file to import (optional)

    try:
        # [New Tax Report API] Import a Tax Report from an XML file
        api_response = api_instance.new_import_tax_report(account, body=body)
        print("The response of TaxReportsApi->new_import_tax_report:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxReportsApi->new_import_tax_report: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **body** | **bytearray**| The Tax Report XML file to import | [optional] 

### Return type

[**NewCreateTaxReport200Response**](NewCreateTaxReport200Response.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: application/octet-stream
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Tax Report has been created |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**406** | Not Acceptable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **new_modify_tax_report**
> NewCreateTaxReport200Response new_modify_tax_report(id)

[New Tax Report API] Correct or Modify a Tax Report

[New Tax Report API] Correct or Modify a Tax Report
If the tax report has already been registered by the Tax Authority, issue a correction ("subsanación" as it's call in Verifactu) of the tax report with the data provided in body.
If the report has not been sent to the Tax Authority, change the fields indicated in the payload.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.new_create_tax_report200_response import NewCreateTaxReport200Response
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
    api_instance = openapi_client.TaxReportsApi(api_client)
    id = 4053100 # int | A unique internal identifier of the Tax Report in B2Brouter. 

    try:
        # [New Tax Report API] Correct or Modify a Tax Report
        api_response = api_instance.new_modify_tax_report(id)
        print("The response of TaxReportsApi->new_modify_tax_report:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling TaxReportsApi->new_modify_tax_report: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique internal identifier of the Tax Report in B2Brouter.  | 

### Return type

[**NewCreateTaxReport200Response**](NewCreateTaxReport200Response.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **send_tax_report**
> send_tax_report(id)

[Deprecated] Send a tax report

[Deprecated] With the new tax report API there is no need to explicitly send tax reports.
Depends on the tax authority and the settings of your account, the tax report could be sent automatically.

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
    api_instance = openapi_client.TaxReportsApi(api_client)
    id = 4053100 # int | A unique internal identifier of the Tax Report in B2Brouter. 

    try:
        # [Deprecated] Send a tax report
        api_instance.send_tax_report(id)
    except Exception as e:
        print("Exception when calling TaxReportsApi->send_tax_report: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| A unique internal identifier of the Tax Report in B2Brouter.  | 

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
**200** | Successful operation |  -  |
**422** | Unprocessable Entity |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

