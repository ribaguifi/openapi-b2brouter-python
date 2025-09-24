# Company

Represents a company as an object

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**taxcode** | **str** |  | [optional] 
**name** | **str** | The name of the company. | [optional] 
**email** | **str** | The email of the company. | [optional] 
**phone** | **str** | Phone number. | [optional] 
**address** | **str** | Company address. | [optional] 
**city** | **str** | City name. | [optional] 
**postalcode** | **str** | Postal code. Zip code for USA and Canada | [optional] 
**province** | **str** |  | [optional] 
**country** | **str** | Country name to which the company belongs. | [optional] 
**website** | **str** | Website address | [optional] 
**invoice_format** | **str** |  | [optional] 
**transport_type_code** | **str** | An internal identifier that is unique to each **Transport Type** within B2Brouter.&lt;br&gt; You can get all valid transport type codes using the **Transport Types** endpoint in Code lists section (&#x60;/users/transport_types.{format}&#x60;).  | [optional] 
**document_type_code** | **str** | An internal identifier that is unique to each **Document Type** within B2Brouter.&lt;br&gt; You can get all valid document type codes using the **Document Types** endpoint in Code lists section (&#x60;/users/document_types.{format}&#x60;).  | [optional] 
**currency** | **str** |  | [optional] 
**company_identifier** | **str** |  | [optional] 
**project_identifier** | **str** |  | [optional] 
**edi_code** | **str** |  | [optional] 
**logo** | **str** |  | [optional] 
**issued_invoice_notifications** | **str** |  | [optional] 
**refused_invoice_notifications** | **str** |  | [optional] 
**invoice_error_sending_notifications** | **str** |  | [optional] 
**received_invoice_notifications** | **str** |  | [optional] 
**received_order_notifications** | **str** |  | [optional] 
**sii_imported_notifications** | **str** |  | [optional] 
**sii_sent_notifications** | **str** |  | [optional] 
**sii_state_changes_notifications** | **str** |  | [optional] 
**sii_duplicates_notifications** | **str** |  | [optional] 
**connector** | **str** |  | [optional] 
**plan** | **str** |  | [optional] 

## Example

```python
from openapi_client.models.company import Company

# TODO update the JSON string below
json = "{}"
# create an instance of Company from a JSON string
company_instance = Company.from_json(json)
# print the JSON string representation of the object
print(Company.to_json())

# convert the object into a dict
company_dict = company_instance.to_dict()
# create an instance of Company from a dict
company_from_dict = Company.from_dict(company_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


