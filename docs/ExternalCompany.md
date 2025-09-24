# ExternalCompany

Company from Directory

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of the company. | [optional] 
**email** | **str** | The email of the company. | [optional] 
**website** | **str** | Website address | [optional] 
**address** | **str** | Company address. | [optional] 
**address2** | **str** | Company additional address. | [optional] 
**city** | **str** | City name. | [optional] 
**postalcode** | **str** | Postal code. Zip code for USA and Canada | [optional] 
**province** | **str** |  | [optional] 
**country** | **str** | Country name to which the company belongs. | [optional] 
**language** | **str** | Contact language. | [optional] 
**currency** | **str** |  | [optional] 
**tin_scheme** | **str** | Scheme for the Tax Identification Number | [optional] 
**tin_value** | **str** | Tax Identification Number | [optional] 
**cin_scheme** | **str** | Scheme for the Company Identification Number | [optional] 
**cin_value** | **str** | Company Identification Number | [optional] 
**pin_scheme** | **str** | Scheme for the Peppol Identification Number | [optional] 
**pin_value** | **str** | Peppol Identification Number | [optional] 
**invoice** | [**ExternalCompanyInvoice**](ExternalCompanyInvoice.md) |  | [optional] 
**credit_note** | [**ExternalCompanyCreditNote**](ExternalCompanyCreditNote.md) |  | [optional] 
**application_response** | [**ExternalCompanyApplicationResponse**](ExternalCompanyApplicationResponse.md) |  | [optional] 
**order** | [**ExternalCompanyOrder**](ExternalCompanyOrder.md) |  | [optional] 
**order_response** | [**ExternalCompanyOrderResponse**](ExternalCompanyOrderResponse.md) |  | [optional] 
**despatch_advice** | [**ExternalCompanyDespatchAdvice**](ExternalCompanyDespatchAdvice.md) |  | [optional] 
**despatch_advice_response** | [**ExternalCompanyDespatchAdviceResponse**](ExternalCompanyDespatchAdviceResponse.md) |  | [optional] 
**information_notes** | [**ExternalCompanyInformationNotes**](ExternalCompanyInformationNotes.md) |  | [optional] 
**routing_codes** | [**ExternalCompanyRoutingCodes**](ExternalCompanyRoutingCodes.md) |  | [optional] 
**required_fields** | **List[str]** | Fields that are required for the invoice to send to the Company | [optional] 
**organizational_units** | [**List[DirectoryOrgUnits]**](DirectoryOrgUnits.md) | Organizational units or Offices that Company has. | [optional] 

## Example

```python
from openapi_client.models.external_company import ExternalCompany

# TODO update the JSON string below
json = "{}"
# create an instance of ExternalCompany from a JSON string
external_company_instance = ExternalCompany.from_json(json)
# print the JSON string representation of the object
print(ExternalCompany.to_json())

# convert the object into a dict
external_company_dict = external_company_instance.to_dict()
# create an instance of ExternalCompany from a dict
external_company_from_dict = ExternalCompany.from_dict(external_company_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


