# openapi_client.InvoicesApi

All URIs are relative to *https://app-staging.b2brouter.net*

Method | HTTP request | Description
------------- | ------------- | -------------
[**ack_invoice**](InvoicesApi.md#ack_invoice) | **POST** /invoices/{id}/ack.{format} | Mark an invoice as acknowledged
[**add_attachment_invoice**](InvoicesApi.md#add_attachment_invoice) | **POST** /invoices/{id}/add_attachment.{format} | Add attachment
[**add_attachments_invoice**](InvoicesApi.md#add_attachments_invoice) | **POST** /invoices/{id}/add_attachments.{format} | Add attachments
[**create_invoice**](InvoicesApi.md#create_invoice) | **POST** /projects/{account}/invoices.{format} | Create an invoice
[**delete_invoice**](InvoicesApi.md#delete_invoice) | **DELETE** /invoices/{id}.{format} | Delete an invoice
[**generate_tax_report_from_invoice**](InvoicesApi.md#generate_tax_report_from_invoice) | **POST** /invoices/{id}/generate_tax_report.{format} | Generate a tax report from an Invoice
[**get_invoice**](InvoicesApi.md#get_invoice) | **GET** /invoices/{id}.{format} | Get an invoice
[**get_invoice_with_document_type**](InvoicesApi.md#get_invoice_with_document_type) | **GET** /invoices/{id}/as/{document_type_code} | Get an invoice with a specific document type
[**get_invoices**](InvoicesApi.md#get_invoices) | **GET** /projects/{account}/invoices.{format} | List of issued invoices
[**get_issued_self_invoices**](InvoicesApi.md#get_issued_self_invoices) | **GET** /projects/{account}/issued_self_invoices.{format} | List of issued self-invoices
[**get_issued_simplified_invoices**](InvoicesApi.md#get_issued_simplified_invoices) | **GET** /projects/{account}/issued_simplified_invoices.{format} | List of issued simplified invoices
[**get_received_invoice**](InvoicesApi.md#get_received_invoice) | **GET** /projects/{account}/received.{format} | List of received invoices
[**import_invoice**](InvoicesApi.md#import_invoice) | **POST** /projects/{account}/invoices/import.{format} | Import an invoice from a file
[**mark_as_invoice**](InvoicesApi.md#mark_as_invoice) | **POST** /invoices/{id}/mark_as.{format} | Switch invoice state
[**put_invoice**](InvoicesApi.md#put_invoice) | **PUT** /invoices/{id}.{format} | Update an invoice
[**send_invoice**](InvoicesApi.md#send_invoice) | **POST** /invoices/send_invoice/{id}.{format} | Send invoice
[**validate**](InvoicesApi.md#validate) | **GET** /invoices/{id}/validate | Validates an invoice to send


# **ack_invoice**
> ack_invoice(id, format)

Mark an invoice as acknowledged

Mark an invoice as acknowledged. This will prevent the invoice from being listed when  getting the list of issued or received invoices, unless when param ack=true is given.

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
    api_instance = openapi_client.InvoicesApi(api_client)
    id = 4053100 # int | An internal identifier that is unique to each **Invoice** within B2Brouter. 
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 

    try:
        # Mark an invoice as acknowledged
        api_instance.ack_invoice(id, format)
    except Exception as e:
        print("Exception when calling InvoicesApi->ack_invoice: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| An internal identifier that is unique to each **Invoice** within B2Brouter.  | 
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
**204** | Successful operation |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **add_attachment_invoice**
> add_attachment_invoice(id, format, filename, use_as_pdf_view=use_as_pdf_view, body=body)

Add attachment

Adds an attachment to an existing invoice. Do not confuse with add_attachments method (note plural)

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
    api_instance = openapi_client.InvoicesApi(api_client)
    id = 4053100 # int | An internal identifier that is unique to each **Invoice** within B2Brouter. 
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 
    filename = 'test.pdf' # str | Name of the attachment. 
    use_as_pdf_view = true # bool | Boolean to indicate that the uploaded PDF attachment should be used as the visual component  when generating a hybrid PDF (such as a ZUGFeRD document) or any legal PDF representation. When set to true, this attachment will be considered the legal PDF to display or embed,  instead of regenerating one from the invoice data. It can be used both for PDF deliveries  and for embedding XML (e.g., ZUGFeRD) into the provided PDF.  NOTICE: If the invoice is modified after this PDF has been uploaded, the attachment will still be used as-is, unless explicitly replaced.  B2Brouter treats it as the legal representation provided by the account.  (optional)
    body = None # bytearray | The attachment to add to the invoice (optional)

    try:
        # Add attachment
        api_instance.add_attachment_invoice(id, format, filename, use_as_pdf_view=use_as_pdf_view, body=body)
    except Exception as e:
        print("Exception when calling InvoicesApi->add_attachment_invoice: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| An internal identifier that is unique to each **Invoice** within B2Brouter.  | 
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 
 **filename** | **str**| Name of the attachment.  | 
 **use_as_pdf_view** | **bool**| Boolean to indicate that the uploaded PDF attachment should be used as the visual component  when generating a hybrid PDF (such as a ZUGFeRD document) or any legal PDF representation. When set to true, this attachment will be considered the legal PDF to display or embed,  instead of regenerating one from the invoice data. It can be used both for PDF deliveries  and for embedding XML (e.g., ZUGFeRD) into the provided PDF.  NOTICE: If the invoice is modified after this PDF has been uploaded, the attachment will still be used as-is, unless explicitly replaced.  B2Brouter treats it as the legal representation provided by the account.  | [optional] 
 **body** | **bytearray**| The attachment to add to the invoice | [optional] 

### Return type

void (empty response body)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: application/octet-stream
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Attachment successfully added |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **add_attachments_invoice**
> AddAttachmentsInvoice201Response add_attachments_invoice(id, format, attachments=attachments)

Add attachments

Adds attachments to an existing invoice. Expects a multipart POST request, attachments must be compressed in a zip file.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.add_attachments_invoice201_response import AddAttachmentsInvoice201Response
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
    api_instance = openapi_client.InvoicesApi(api_client)
    id = 4053100 # int | An internal identifier that is unique to each **Invoice** within B2Brouter. 
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 
    attachments = None # bytearray | A zip file containing the attachments to add to the invoice. (optional)

    try:
        # Add attachments
        api_response = api_instance.add_attachments_invoice(id, format, attachments=attachments)
        print("The response of InvoicesApi->add_attachments_invoice:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvoicesApi->add_attachments_invoice: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| An internal identifier that is unique to each **Invoice** within B2Brouter.  | 
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 
 **attachments** | **bytearray**| A zip file containing the attachments to add to the invoice. | [optional] 

### Return type

[**AddAttachmentsInvoice201Response**](AddAttachmentsInvoice201Response.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: multipart/form-data
 - **Accept**: application/json, application/xml

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Attachments successfully added |  -  |
**422** | Errors adding attachments |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_invoice**
> create_invoice(account, format, create_invoice_request=create_invoice_request)

Create an invoice

Create an invoice

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.create_invoice_request import CreateInvoiceRequest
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
    api_instance = openapi_client.InvoicesApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 
    create_invoice_request = openapi_client.CreateInvoiceRequest() # CreateInvoiceRequest | The Invoice object in format JSON to create (optional)

    try:
        # Create an invoice
        api_instance.create_invoice(account, format, create_invoice_request=create_invoice_request)
    except Exception as e:
        print("Exception when calling InvoicesApi->create_invoice: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 
 **create_invoice_request** | [**CreateInvoiceRequest**](CreateInvoiceRequest.md)| The Invoice object in format JSON to create | [optional] 

### Return type

void (empty response body)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Successful operation |  -  |
**400** | Invalid status value |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**422** | Unprocessable Entity |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_invoice**
> delete_invoice(format, id)

Delete an invoice

Delete a specific invoice.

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
    api_instance = openapi_client.InvoicesApi(api_client)
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 
    id = 4053100 # int | An internal identifier that is unique to each **Invoice** within B2Brouter. 

    try:
        # Delete an invoice
        api_instance.delete_invoice(format, id)
    except Exception as e:
        print("Exception when calling InvoicesApi->delete_invoice: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 
 **id** | **int**| An internal identifier that is unique to each **Invoice** within B2Brouter.  | 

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
**204** | Invoice deleted |  -  |
**404** | Invoice not found |  -  |
**422** | Unprocessable Entity |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **generate_tax_report_from_invoice**
> GenerateTaxReportFromInvoice201Response generate_tax_report_from_invoice(id, format)

Generate a tax report from an Invoice

Generates the tax report for an existing invoice. Depending on the Tax Authority and the settings of your account, the tax report might be automatically send after issuing an invoice. Thus, it might not be necessary to explicitly call this method if you issue your invoices via B2Brouter.
Note that you will have to check the status of the tax report we send in your behalf in order to be able to take the necessary actions in case any error or warning is issued by the Tax Authority. Because of the asynchronous nature of the tax report sending process, there is no guarantee that when you check the status of the tax reports it will already have the response of the Tax Authority. It usually takes a few seconds to complete the transaction. You will know that the transaction is complete if the response of the check of the status of the tax report has an status **registered** or **error**. We recommend you retry the status check until you get a final state on your tax report.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.generate_tax_report_from_invoice201_response import GenerateTaxReportFromInvoice201Response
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
    api_instance = openapi_client.InvoicesApi(api_client)
    id = 4053100 # int | An internal identifier that is unique to each **Invoice** within B2Brouter. 
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 

    try:
        # Generate a tax report from an Invoice
        api_response = api_instance.generate_tax_report_from_invoice(id, format)
        print("The response of InvoicesApi->generate_tax_report_from_invoice:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvoicesApi->generate_tax_report_from_invoice: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| An internal identifier that is unique to each **Invoice** within B2Brouter.  | 
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 

### Return type

[**GenerateTaxReportFromInvoice201Response**](GenerateTaxReportFromInvoice201Response.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Tax report successfully created |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_invoice**
> GetInvoice200Response get_invoice(id, format, include=include, disposition=disposition, ack=ack)

Get an invoice

Returns information about a specific invoice, it can be an **issued invoice** or a **received invoice**.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_invoice200_response import GetInvoice200Response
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
    api_instance = openapi_client.InvoicesApi(api_client)
    id = 4053100 # int | An internal identifier that is unique to each **Invoice** within B2Brouter. 
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 
    include = 'lines' # str | If you want to get the associations with the entities, this has to be explicitly specified. If you need more details about the lines, use \"detailed_lines\" (optional)
    disposition = 'inline' # str | In PDF, view the PDF file instead of downloading (optional)
    ack = true # bool | Mark the invoice as acknowledged. (optional)

    try:
        # Get an invoice
        api_response = api_instance.get_invoice(id, format, include=include, disposition=disposition, ack=ack)
        print("The response of InvoicesApi->get_invoice:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvoicesApi->get_invoice: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| An internal identifier that is unique to each **Invoice** within B2Brouter.  | 
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 
 **include** | **str**| If you want to get the associations with the entities, this has to be explicitly specified. If you need more details about the lines, use \&quot;detailed_lines\&quot; | [optional] 
 **disposition** | **str**| In PDF, view the PDF file instead of downloading | [optional] 
 **ack** | **bool**| Mark the invoice as acknowledged. | [optional] 

### Return type

[**GetInvoice200Response**](GetInvoice200Response.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/xml

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful operation |  -  |
**302** | Found. This response indicates that the requested invoice is a **received invoice**.      The response includes a &#x60;Location&#x60; header with the URL where the full invoice details can be obtained. |  * Location - URL of the resource to which the request is redirected <br>  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Invoice not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_invoice_with_document_type**
> get_invoice_with_document_type(id, document_type_code)

Get an invoice with a specific document type

Returns the specified invoice with the indicated document type.<br> It can be an **issued invoice** or a **received invoice**.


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
    api_instance = openapi_client.InvoicesApi(api_client)
    id = 4053100 # int | An internal identifier that is unique to each **Invoice** within B2Brouter. 
    document_type_code = 'xml.facturae.3.2' # str | An internal identifier that is unique to each **Document Type** within B2Brouter.<br> You can get all valid document type codes using the **Document Types** endpoint in Code lists section (`/users/document_types.{format}`). If you want to obtain the submitted format, use `original`. 

    try:
        # Get an invoice with a specific document type
        api_instance.get_invoice_with_document_type(id, document_type_code)
    except Exception as e:
        print("Exception when calling InvoicesApi->get_invoice_with_document_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| An internal identifier that is unique to each **Invoice** within B2Brouter.  | 
 **document_type_code** | **str**| An internal identifier that is unique to each **Document Type** within B2Brouter.&lt;br&gt; You can get all valid document type codes using the **Document Types** endpoint in Code lists section (&#x60;/users/document_types.{format}&#x60;). If you want to obtain the submitted format, use &#x60;original&#x60;.  | 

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
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**404** | Invoice not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_invoices**
> GetInvoices200Response get_invoices(account, format, offset=offset, limit=limit, ack=ack, date_from=date_from, date_to=date_to, due_date_from=due_date_from, due_date_to=due_date_to, number=number, state_updated_at_from=state_updated_at_from, updated_at_from=updated_at_from, taxcode=taxcode, new=new, sending=sending, error=error, discarded=discarded, sent=sent, refused=refused, closed=closed, registered=registered, accepted=accepted, allegedly_paid=allegedly_paid)

List of issued invoices

Returns a paginated list of the submitted invoices of the company

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_invoices200_response import GetInvoices200Response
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
    api_instance = openapi_client.InvoicesApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 
    offset = 0 # int | Jump to the first object. (optional) (default to 0)
    limit = 25 # int | Number of items in the response (500 maximum) (optional) (default to 25)
    ack = true # bool | Filter documents with ACK. (optional)
    date_from = '2024-09-12' # date | Filter from submission date. (optional)
    date_to = '2024-09-12' # date | Filter to submission date (optional)
    due_date_from = '2024-09-12' # date | Filter from due date (optional)
    due_date_to = '2024-09-12' # date | Filter to due date (optional)
    number = '10' # str | Filter on invoice number. Performs an exact match search; only invoices with an invoice number exactly equal to the specified value will be returned (optional)
    state_updated_at_from = '2024-09-12' # date | Filter on change status date. Invoices with change status date later than the specified date are returned (optional)
    updated_at_from = '2024-10-11' # date | Filter on updated_at date. Entities with updated_at date later than the specified date are returned. (optional)
    taxcode = 'ESP2807900B' # str | Filter on customer VAT code (optional)
    new = 1 # int | Filter on invoice status \"new\". Created and ready to be sent (optional)
    sending = 1 # int | Filter on invoice status \"sending\". Invoice is being sent (optional)
    error = 1 # int | Filter on invoice status \"error\". An error has been raised when sending the invoice to its recipient (optional)
    discarded = 1 # int | Filter on invoice status \"discarded\". Maximum number of submission retries reached (optional)
    sent = 1 # int | Filter on invoice status \"sent\". Successfully sent to its recipient (optional)
    refused = 1 # int | Filter on invoice status \"refused\". The recipient has refused the invoice. Usually, the reason for the rejection is provided (optional)
    closed = 1 # int | Filter on invoice status \"closed\". The sender considers that the invoice is closed and does not want to perform further operations (optional)
    registered = 1 # int | Filter on invoice status \"registered\". The receiver has registered the invoice. Some receivers may indicate a registration number (optional)
    accepted = 1 # int | Filter on invoice status \"accepted\". The receiver has accepted the invoice (optional)
    allegedly_paid = 1 # int | Filter on invoice status \"allegedly_paid\". The receiver has indicated that he has ordered the payment of the invoice (optional)

    try:
        # List of issued invoices
        api_response = api_instance.get_invoices(account, format, offset=offset, limit=limit, ack=ack, date_from=date_from, date_to=date_to, due_date_from=due_date_from, due_date_to=due_date_to, number=number, state_updated_at_from=state_updated_at_from, updated_at_from=updated_at_from, taxcode=taxcode, new=new, sending=sending, error=error, discarded=discarded, sent=sent, refused=refused, closed=closed, registered=registered, accepted=accepted, allegedly_paid=allegedly_paid)
        print("The response of InvoicesApi->get_invoices:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvoicesApi->get_invoices: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 
 **offset** | **int**| Jump to the first object. | [optional] [default to 0]
 **limit** | **int**| Number of items in the response (500 maximum) | [optional] [default to 25]
 **ack** | **bool**| Filter documents with ACK. | [optional] 
 **date_from** | **date**| Filter from submission date. | [optional] 
 **date_to** | **date**| Filter to submission date | [optional] 
 **due_date_from** | **date**| Filter from due date | [optional] 
 **due_date_to** | **date**| Filter to due date | [optional] 
 **number** | **str**| Filter on invoice number. Performs an exact match search; only invoices with an invoice number exactly equal to the specified value will be returned | [optional] 
 **state_updated_at_from** | **date**| Filter on change status date. Invoices with change status date later than the specified date are returned | [optional] 
 **updated_at_from** | **date**| Filter on updated_at date. Entities with updated_at date later than the specified date are returned. | [optional] 
 **taxcode** | **str**| Filter on customer VAT code | [optional] 
 **new** | **int**| Filter on invoice status \&quot;new\&quot;. Created and ready to be sent | [optional] 
 **sending** | **int**| Filter on invoice status \&quot;sending\&quot;. Invoice is being sent | [optional] 
 **error** | **int**| Filter on invoice status \&quot;error\&quot;. An error has been raised when sending the invoice to its recipient | [optional] 
 **discarded** | **int**| Filter on invoice status \&quot;discarded\&quot;. Maximum number of submission retries reached | [optional] 
 **sent** | **int**| Filter on invoice status \&quot;sent\&quot;. Successfully sent to its recipient | [optional] 
 **refused** | **int**| Filter on invoice status \&quot;refused\&quot;. The recipient has refused the invoice. Usually, the reason for the rejection is provided | [optional] 
 **closed** | **int**| Filter on invoice status \&quot;closed\&quot;. The sender considers that the invoice is closed and does not want to perform further operations | [optional] 
 **registered** | **int**| Filter on invoice status \&quot;registered\&quot;. The receiver has registered the invoice. Some receivers may indicate a registration number | [optional] 
 **accepted** | **int**| Filter on invoice status \&quot;accepted\&quot;. The receiver has accepted the invoice | [optional] 
 **allegedly_paid** | **int**| Filter on invoice status \&quot;allegedly_paid\&quot;. The receiver has indicated that he has ordered the payment of the invoice | [optional] 

### Return type

[**GetInvoices200Response**](GetInvoices200Response.md)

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

# **get_issued_self_invoices**
> GetInvoices200Response get_issued_self_invoices(account, format, offset=offset, limit=limit, ack=ack, date_from=date_from, date_to=date_to, due_date_from=due_date_from, due_date_to=due_date_to, number=number, state_updated_at_from=state_updated_at_from, taxcode=taxcode, new=new, error=error, refused=refused, registered=registered, accepted=accepted)

List of issued self-invoices

Returns a paginated list of the submitted self-invoices of the company

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_invoices200_response import GetInvoices200Response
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
    api_instance = openapi_client.InvoicesApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 
    offset = 0 # int | Jump to the first object. (optional) (default to 0)
    limit = 25 # int | Number of items in the response (500 maximum) (optional) (default to 25)
    ack = true # bool | Filter documents with ACK. (optional)
    date_from = '2024-09-12' # date | Filter from submission date. (optional)
    date_to = '2024-09-12' # date | Filter to submission date (optional)
    due_date_from = '2024-09-12' # date | Filter from due date (optional)
    due_date_to = '2024-09-12' # date | Filter to due date (optional)
    number = '10' # str | Filter on invoice number. Performs an exact match search; only invoices with an invoice number exactly equal to the specified value will be returned (optional)
    state_updated_at_from = '2024-09-12' # date | Filter on change status date. Invoices with change status date later than the specified date are returned (optional)
    taxcode = 'ESP2807900B' # str | Filter on customer VAT code (optional)
    new = 1 # int | Filter on invoice status \"new\". Created and ready to be sent (optional)
    error = 1 # int | Filter on invoice status \"error\". An error has been raised when sending the invoice to its recipient (optional)
    refused = 1 # int | Filter on invoice status \"refused\". The recipient has refused the invoice. Usually, the reason for the rejection is provided (optional)
    registered = 1 # int | Filter on invoice status \"registered\". The receiver has registered the invoice. Some receivers may indicate a registration number (optional)
    accepted = 1 # int | Filter on invoice status \"accepted\". The receiver has accepted the invoice (optional)

    try:
        # List of issued self-invoices
        api_response = api_instance.get_issued_self_invoices(account, format, offset=offset, limit=limit, ack=ack, date_from=date_from, date_to=date_to, due_date_from=due_date_from, due_date_to=due_date_to, number=number, state_updated_at_from=state_updated_at_from, taxcode=taxcode, new=new, error=error, refused=refused, registered=registered, accepted=accepted)
        print("The response of InvoicesApi->get_issued_self_invoices:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvoicesApi->get_issued_self_invoices: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 
 **offset** | **int**| Jump to the first object. | [optional] [default to 0]
 **limit** | **int**| Number of items in the response (500 maximum) | [optional] [default to 25]
 **ack** | **bool**| Filter documents with ACK. | [optional] 
 **date_from** | **date**| Filter from submission date. | [optional] 
 **date_to** | **date**| Filter to submission date | [optional] 
 **due_date_from** | **date**| Filter from due date | [optional] 
 **due_date_to** | **date**| Filter to due date | [optional] 
 **number** | **str**| Filter on invoice number. Performs an exact match search; only invoices with an invoice number exactly equal to the specified value will be returned | [optional] 
 **state_updated_at_from** | **date**| Filter on change status date. Invoices with change status date later than the specified date are returned | [optional] 
 **taxcode** | **str**| Filter on customer VAT code | [optional] 
 **new** | **int**| Filter on invoice status \&quot;new\&quot;. Created and ready to be sent | [optional] 
 **error** | **int**| Filter on invoice status \&quot;error\&quot;. An error has been raised when sending the invoice to its recipient | [optional] 
 **refused** | **int**| Filter on invoice status \&quot;refused\&quot;. The recipient has refused the invoice. Usually, the reason for the rejection is provided | [optional] 
 **registered** | **int**| Filter on invoice status \&quot;registered\&quot;. The receiver has registered the invoice. Some receivers may indicate a registration number | [optional] 
 **accepted** | **int**| Filter on invoice status \&quot;accepted\&quot;. The receiver has accepted the invoice | [optional] 

### Return type

[**GetInvoices200Response**](GetInvoices200Response.md)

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

# **get_issued_simplified_invoices**
> GetInvoices200Response get_issued_simplified_invoices(account, format, offset=offset, limit=limit, date_from=date_from, date_to=date_to, number=number, new=new, error=error, sent=sent, closed=closed)

List of issued simplified invoices

Returns a paginated list of the submitted simplified invoices of the company

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_invoices200_response import GetInvoices200Response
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
    api_instance = openapi_client.InvoicesApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 
    offset = 0 # int | Jump to the first object. (optional) (default to 0)
    limit = 25 # int | Number of items in the response (500 maximum) (optional) (default to 25)
    date_from = '2024-09-12' # date | Filter from submission date. (optional)
    date_to = '2024-09-12' # date | Filter to submission date (optional)
    number = '10' # str | Filter on invoice number. Performs an exact match search; only invoices with an invoice number exactly equal to the specified value will be returned (optional)
    new = 1 # int | Filter on invoice status \"new\". Created and ready to be sent (optional)
    error = 1 # int | Filter on invoice status \"error\". An error has been raised when sending the invoice to its recipient (optional)
    sent = 1 # int | Filter on invoice status \"sent\". Successfully sent to its recipient (optional)
    closed = 1 # int | Filter on invoice status \"closed\". The sender considers that the invoice is closed and does not want to perform further operations (optional)

    try:
        # List of issued simplified invoices
        api_response = api_instance.get_issued_simplified_invoices(account, format, offset=offset, limit=limit, date_from=date_from, date_to=date_to, number=number, new=new, error=error, sent=sent, closed=closed)
        print("The response of InvoicesApi->get_issued_simplified_invoices:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvoicesApi->get_issued_simplified_invoices: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 
 **offset** | **int**| Jump to the first object. | [optional] [default to 0]
 **limit** | **int**| Number of items in the response (500 maximum) | [optional] [default to 25]
 **date_from** | **date**| Filter from submission date. | [optional] 
 **date_to** | **date**| Filter to submission date | [optional] 
 **number** | **str**| Filter on invoice number. Performs an exact match search; only invoices with an invoice number exactly equal to the specified value will be returned | [optional] 
 **new** | **int**| Filter on invoice status \&quot;new\&quot;. Created and ready to be sent | [optional] 
 **error** | **int**| Filter on invoice status \&quot;error\&quot;. An error has been raised when sending the invoice to its recipient | [optional] 
 **sent** | **int**| Filter on invoice status \&quot;sent\&quot;. Successfully sent to its recipient | [optional] 
 **closed** | **int**| Filter on invoice status \&quot;closed\&quot;. The sender considers that the invoice is closed and does not want to perform further operations | [optional] 

### Return type

[**GetInvoices200Response**](GetInvoices200Response.md)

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

# **get_received_invoice**
> GetInvoices200Response get_received_invoice(account, format, offset=offset, limit=limit, ack=ack, date_from=date_from, date_to=date_to, due_date_from=due_date_from, due_date_to=due_date_to, number=number, state_updated_at_from=state_updated_at_from, updated_at_from=updated_at_from, taxcode=taxcode, new=new, received=received, error=error, discarded=discarded, paid=paid, refused=refused, annotated=annotated, closed=closed, ocr_failed=ocr_failed, accepted=accepted, exclude_offices=exclude_offices, from_net=from_net)

List of received invoices

Returns a paginated list of your received invoices.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.get_invoices200_response import GetInvoices200Response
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
    api_instance = openapi_client.InvoicesApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 
    offset = 0 # int | Jump to the first object. (optional) (default to 0)
    limit = 25 # int | Number of items in the response (500 maximum) (optional) (default to 25)
    ack = true # bool | Filter documents with ACK. (optional)
    date_from = '2024-09-12' # date | Filter from submission date. (optional)
    date_to = '2024-09-12' # date | Filter to submission date (optional)
    due_date_from = '2024-09-12' # date | Filter from due date (optional)
    due_date_to = '2024-09-12' # date | Filter to due date (optional)
    number = '10' # str | Filter on invoice number. Performs an exact match search; only invoices with an invoice number exactly equal to the specified value will be returned (optional)
    state_updated_at_from = '2024-09-12' # date | Filter on change status date. Invoices with change status date later than the specified date are returned (optional)
    updated_at_from = '2024-10-11' # date | Filter on updated_at date. Entities with updated_at date later than the specified date are returned. (optional)
    taxcode = 'ESP2807900B' # str | Filter on customer VAT code (optional)
    new = 1 # int | Filter on received invoices with status \"new\". (optional)
    received = 1 # int | Filter on received invoices with status \"received\". (optional)
    error = 1 # int | Filter on received invoices with status \"error\". (optional)
    discarded = 1 # int | Filter on received invoices with status \"discarded\". (optional)
    paid = 1 # int | Filter on received invoices with status \"paid\". (optional)
    refused = 1 # int | Filter on received invoices with status \"refused\". (optional)
    annotated = 1 # int | Filter on received invoices with status \"annotated\". (optional)
    closed = 1 # int | Filter on received invoices with status \"invalid\". (optional)
    ocr_failed = 1 # int | Filter on received invoices with status \"ocr_failed\". (optional)
    accepted = 1 # int | Filter on received invoices with status \"accepted\". (optional)
    exclude_offices = 1 # int | Do not show the invoices of the Organizational Units. (optional)
    from_net = 'api' # str | Filter on received invoice from net value. Use as a string search, for example, searching \"api\" lists all the received invoices that are received via API. (optional)

    try:
        # List of received invoices
        api_response = api_instance.get_received_invoice(account, format, offset=offset, limit=limit, ack=ack, date_from=date_from, date_to=date_to, due_date_from=due_date_from, due_date_to=due_date_to, number=number, state_updated_at_from=state_updated_at_from, updated_at_from=updated_at_from, taxcode=taxcode, new=new, received=received, error=error, discarded=discarded, paid=paid, refused=refused, annotated=annotated, closed=closed, ocr_failed=ocr_failed, accepted=accepted, exclude_offices=exclude_offices, from_net=from_net)
        print("The response of InvoicesApi->get_received_invoice:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvoicesApi->get_received_invoice: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 
 **offset** | **int**| Jump to the first object. | [optional] [default to 0]
 **limit** | **int**| Number of items in the response (500 maximum) | [optional] [default to 25]
 **ack** | **bool**| Filter documents with ACK. | [optional] 
 **date_from** | **date**| Filter from submission date. | [optional] 
 **date_to** | **date**| Filter to submission date | [optional] 
 **due_date_from** | **date**| Filter from due date | [optional] 
 **due_date_to** | **date**| Filter to due date | [optional] 
 **number** | **str**| Filter on invoice number. Performs an exact match search; only invoices with an invoice number exactly equal to the specified value will be returned | [optional] 
 **state_updated_at_from** | **date**| Filter on change status date. Invoices with change status date later than the specified date are returned | [optional] 
 **updated_at_from** | **date**| Filter on updated_at date. Entities with updated_at date later than the specified date are returned. | [optional] 
 **taxcode** | **str**| Filter on customer VAT code | [optional] 
 **new** | **int**| Filter on received invoices with status \&quot;new\&quot;. | [optional] 
 **received** | **int**| Filter on received invoices with status \&quot;received\&quot;. | [optional] 
 **error** | **int**| Filter on received invoices with status \&quot;error\&quot;. | [optional] 
 **discarded** | **int**| Filter on received invoices with status \&quot;discarded\&quot;. | [optional] 
 **paid** | **int**| Filter on received invoices with status \&quot;paid\&quot;. | [optional] 
 **refused** | **int**| Filter on received invoices with status \&quot;refused\&quot;. | [optional] 
 **annotated** | **int**| Filter on received invoices with status \&quot;annotated\&quot;. | [optional] 
 **closed** | **int**| Filter on received invoices with status \&quot;invalid\&quot;. | [optional] 
 **ocr_failed** | **int**| Filter on received invoices with status \&quot;ocr_failed\&quot;. | [optional] 
 **accepted** | **int**| Filter on received invoices with status \&quot;accepted\&quot;. | [optional] 
 **exclude_offices** | **int**| Do not show the invoices of the Organizational Units. | [optional] 
 **from_net** | **str**| Filter on received invoice from net value. Use as a string search, for example, searching \&quot;api\&quot; lists all the received invoices that are received via API. | [optional] 

### Return type

[**GetInvoices200Response**](GetInvoices200Response.md)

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

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **import_invoice**
> import_invoice(account, format, send_after_import=send_after_import, transport_type_code_for_contact=transport_type_code_for_contact, document_type_code_for_contact=document_type_code_for_contact, issued=issued, ack=ack, body=body)

Import an invoice from a file

Import an invoice from a supported file.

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
    api_instance = openapi_client.InvoicesApi(api_client)
    account = 'my-account' # str | Account identifier (ID)
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 
    send_after_import = False # bool | A flag to indicate if the invoice should be sent after import. It will only send the invoice if it passes all the validations. **Note:** This option is incompatible with the custom signature configuration.  (optional) (default to False)
    transport_type_code_for_contact = 'transport_type_code_for_contact_example' # str | Internal identifier that specifies the **Transport type** used for the **contact party** of the invoice within B2Brouter. This code determines the transport in which the document is exchanged with the contact entity.  - If the contact already exists, this value will **overwrite** the existing `transport_type_code`. - If the parameter is **not provided**, the system assigns the `transport_type_code` based on the following priority:  1. If the contact already exists, its current `transport_type_code` is used. 2. If the contact does not exist:    - If the contact is found in the **B2Brouter directory**, the code defined there is used.    - Otherwise, the **default transport type** defined in the account settings is applied.  Valid transport type codes can be retrieved from the **Transport Types** endpoint in the **Code Lists** section:   `/transport_types.{format}`  If the specified `transport_type_code` is **invalid** or **incompatible**, the system will apply the **default** `transport_type_code` and `document_type_code`.  (optional)
    document_type_code_for_contact = 'xml.ubl.invoice.bis3' # str | Internal identifier that specifies the **Document Type** used for the **contact party** of the invoice within B2Brouter. This code determines the format in which the document is exchanged with the contact entity.  - If the contact already exists, this value will **overwrite** the existing `document_type_code`. - If the parameter is **not provided**, the system assigns the `document_type_code` based on the following priority:    1. If the contact already exists, its current `document_type_code` is used.   2. If the contact does not exist:      - If the contact is found in the **B2Brouter directory**, the code defined there is used.      - Otherwise, the **default document type** defined in the account settings is applied.  Valid document type codes can be retrieved from the **Document Types** endpoint in the **Code Lists** section:   `/document_types.{format}`  If the specified `document_type_code` is **invalid** or **incompatible** with the selected `transport_type_code`, the system will apply the **default** `transport_type_code` and `document_type_code`.  (optional)
    issued = True # bool | A flag that specifies whether the invoice to be imported is issued or received.  (optional)
    ack = true # bool | Mark the invoice as acknowledged. (optional)
    body = None # bytearray | The invoice file to import (optional)

    try:
        # Import an invoice from a file
        api_instance.import_invoice(account, format, send_after_import=send_after_import, transport_type_code_for_contact=transport_type_code_for_contact, document_type_code_for_contact=document_type_code_for_contact, issued=issued, ack=ack, body=body)
    except Exception as e:
        print("Exception when calling InvoicesApi->import_invoice: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account** | **str**| Account identifier (ID) | 
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 
 **send_after_import** | **bool**| A flag to indicate if the invoice should be sent after import. It will only send the invoice if it passes all the validations. **Note:** This option is incompatible with the custom signature configuration.  | [optional] [default to False]
 **transport_type_code_for_contact** | **str**| Internal identifier that specifies the **Transport type** used for the **contact party** of the invoice within B2Brouter. This code determines the transport in which the document is exchanged with the contact entity.  - If the contact already exists, this value will **overwrite** the existing &#x60;transport_type_code&#x60;. - If the parameter is **not provided**, the system assigns the &#x60;transport_type_code&#x60; based on the following priority:  1. If the contact already exists, its current &#x60;transport_type_code&#x60; is used. 2. If the contact does not exist:    - If the contact is found in the **B2Brouter directory**, the code defined there is used.    - Otherwise, the **default transport type** defined in the account settings is applied.  Valid transport type codes can be retrieved from the **Transport Types** endpoint in the **Code Lists** section:   &#x60;/transport_types.{format}&#x60;  If the specified &#x60;transport_type_code&#x60; is **invalid** or **incompatible**, the system will apply the **default** &#x60;transport_type_code&#x60; and &#x60;document_type_code&#x60;.  | [optional] 
 **document_type_code_for_contact** | **str**| Internal identifier that specifies the **Document Type** used for the **contact party** of the invoice within B2Brouter. This code determines the format in which the document is exchanged with the contact entity.  - If the contact already exists, this value will **overwrite** the existing &#x60;document_type_code&#x60;. - If the parameter is **not provided**, the system assigns the &#x60;document_type_code&#x60; based on the following priority:    1. If the contact already exists, its current &#x60;document_type_code&#x60; is used.   2. If the contact does not exist:      - If the contact is found in the **B2Brouter directory**, the code defined there is used.      - Otherwise, the **default document type** defined in the account settings is applied.  Valid document type codes can be retrieved from the **Document Types** endpoint in the **Code Lists** section:   &#x60;/document_types.{format}&#x60;  If the specified &#x60;document_type_code&#x60; is **invalid** or **incompatible** with the selected &#x60;transport_type_code&#x60;, the system will apply the **default** &#x60;transport_type_code&#x60; and &#x60;document_type_code&#x60;.  | [optional] 
 **issued** | **bool**| A flag that specifies whether the invoice to be imported is issued or received.  | [optional] 
 **ack** | **bool**| Mark the invoice as acknowledged. | [optional] 
 **body** | **bytearray**| The invoice file to import | [optional] 

### Return type

void (empty response body)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: application/octet-stream
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Invoice has been created |  -  |
**401** | Unauthorized |  -  |
**403** | Forbidden |  -  |
**406** | Not Acceptable |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **mark_as_invoice**
> mark_as_invoice(format, id, mark_as_invoice_request=mark_as_invoice_request)

Switch invoice state

Switch the state of an existing invoice.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.mark_as_invoice_request import MarkAsInvoiceRequest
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
    api_instance = openapi_client.InvoicesApi(api_client)
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 
    id = 4053100 # int | An internal identifier that is unique to each **Invoice** within B2Brouter. 
    mark_as_invoice_request = openapi_client.MarkAsInvoiceRequest() # MarkAsInvoiceRequest | Attributes to update the state of the invoice (optional)

    try:
        # Switch invoice state
        api_instance.mark_as_invoice(format, id, mark_as_invoice_request=mark_as_invoice_request)
    except Exception as e:
        print("Exception when calling InvoicesApi->mark_as_invoice: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 
 **id** | **int**| An internal identifier that is unique to each **Invoice** within B2Brouter.  | 
 **mark_as_invoice_request** | [**MarkAsInvoiceRequest**](MarkAsInvoiceRequest.md)| Attributes to update the state of the invoice | [optional] 

### Return type

void (empty response body)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** |  State successfully switched |  -  |
**401** |  Unauthorized |  -  |
**404** |  Invoice not found |  -  |
**422** |  Unprocessable Entity |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **put_invoice**
> put_invoice(format, id, put_invoice_request=put_invoice_request)

Update an invoice

Update a specific invoice.

### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.put_invoice_request import PutInvoiceRequest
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
    api_instance = openapi_client.InvoicesApi(api_client)
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 
    id = 4053100 # int | An internal identifier that is unique to each **Invoice** within B2Brouter. 
    put_invoice_request = openapi_client.PutInvoiceRequest() # PutInvoiceRequest | The Invoice object in format JSON to update (optional)

    try:
        # Update an invoice
        api_instance.put_invoice(format, id, put_invoice_request=put_invoice_request)
    except Exception as e:
        print("Exception when calling InvoicesApi->put_invoice: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 
 **id** | **int**| An internal identifier that is unique to each **Invoice** within B2Brouter.  | 
 **put_invoice_request** | [**PutInvoiceRequest**](PutInvoiceRequest.md)| The Invoice object in format JSON to update | [optional] 

### Return type

void (empty response body)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: Not defined

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Successful update |  -  |
**400** | Invalid status value |  -  |
**422** | Unprocessable Entity |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **send_invoice**
> send_invoice(id, format)

Send invoice

Send the invoice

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
    api_instance = openapi_client.InvoicesApi(api_client)
    id = 4053100 # int | An internal identifier that is unique to each **Invoice** within B2Brouter. 
    format = 'json' # str | Format  The format of the API response can be either JSON or XML. 

    try:
        # Send invoice
        api_instance.send_invoice(id, format)
    except Exception as e:
        print("Exception when calling InvoicesApi->send_invoice: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| An internal identifier that is unique to each **Invoice** within B2Brouter.  | 
 **format** | **str**| Format  The format of the API response can be either JSON or XML.  | 

### Return type

void (empty response body)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/xml

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | Invoice successfully sent |  -  |
**422** | Unprocessable Entity |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **validate**
> Validate200Response validate(id)

Validates an invoice to send

This endpoint validates the electronic invoice identified by the ID specified in the request parameters.

The validation of the e-document is performed through:

  - Checking the use of a correct syntax schema (XSD).
  - Checking the business rules depending on the document type (Schematron).
  - Checking the B2Brouter rules.


### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.validate200_response import Validate200Response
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
    api_instance = openapi_client.InvoicesApi(api_client)
    id = 4053100 # int | An internal identifier that is unique to each **Invoice** within B2Brouter. 

    try:
        # Validates an invoice to send
        api_response = api_instance.validate(id)
        print("The response of InvoicesApi->validate:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling InvoicesApi->validate: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **int**| An internal identifier that is unique to each **Invoice** within B2Brouter.  | 

### Return type

[**Validate200Response**](Validate200Response.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Validation returned correctly |  -  |
**404** | Invoice not found |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

