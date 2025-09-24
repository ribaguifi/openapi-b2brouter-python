# openapi_client.ValidationApi

All URIs are relative to *https://app-staging.b2brouter.net*

Method | HTTP request | Description
------------- | ------------- | -------------
[**validate_document**](ValidationApi.md#validate_document) | **POST** /documents/validate | Validates an electronic document


# **validate_document**
> DocumentValidation validate_document(body)

Validates an electronic document

This endpoint validates a single electronic document provided in the request body. 

The validation of the e-document is performed through:

- Checking the use of a correct syntax schema (XSD).
- Checking the business rules depending on the document type (Schematron).

The following formats can be validated:
- UBL (Universal Business Language)
- CII (Cross Industry Invoice)
- Peppol BIS
- PINT (JP, SG, MY, AUNZ)
- ZUGFeRD
- XRechnung
- Factur-X
- FacturaE
- Svefaktura
- Fattura PA
- eSPap
- Any EN16931 CIUS-compliant format


### Example

* Api Key Authentication (api_key):

```python
import openapi_client
from openapi_client.models.document_validation import DocumentValidation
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
    api_instance = openapi_client.ValidationApi(api_client)
    body = None # bytearray | The document file to validate.

    try:
        # Validates an electronic document
        api_response = api_instance.validate_document(body)
        print("The response of ValidationApi->validate_document:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling ValidationApi->validate_document: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **body** | **bytearray**| The document file to validate. | 

### Return type

[**DocumentValidation**](DocumentValidation.md)

### Authorization

[api_key](../README.md#api_key)

### HTTP request headers

 - **Content-Type**: application/octet-stream, text/plain
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Successful operation |  -  |
**400** | Bad Request |  -  |
**401** | Unauthorized |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

