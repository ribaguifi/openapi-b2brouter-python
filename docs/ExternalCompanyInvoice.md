# ExternalCompanyInvoice

Defines the transport type and document type for sending invoices to the Company

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transport_type_code** | **str** | Transport type code defined for the Company | [optional] 
**document_type_code** | **str** | Document type code defined for the Company | [optional] 
**other_document_type_codes** | **List[str]** |  | [optional] 

## Example

```python
from openapi_client.models.external_company_invoice import ExternalCompanyInvoice

# TODO update the JSON string below
json = "{}"
# create an instance of ExternalCompanyInvoice from a JSON string
external_company_invoice_instance = ExternalCompanyInvoice.from_json(json)
# print the JSON string representation of the object
print(ExternalCompanyInvoice.to_json())

# convert the object into a dict
external_company_invoice_dict = external_company_invoice_instance.to_dict()
# create an instance of ExternalCompanyInvoice from a dict
external_company_invoice_from_dict = ExternalCompanyInvoice.from_dict(external_company_invoice_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


