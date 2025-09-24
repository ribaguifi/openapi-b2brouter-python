# ExternalCompanyDespatchAdviceResponse

Defines the transport type and document type for sending despatch advice responses to the Company

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transport_type_code** | **str** | An internal identifier that is unique to each **Transport Type** within B2Brouter.&lt;br&gt; You can get all valid transport type codes using the **Transport Types** endpoint in Code lists section (&#x60;/users/transport_types.{format}&#x60;).  | [optional] 
**document_type_code** | **str** | An internal identifier that is unique to each **Document Type** within B2Brouter.&lt;br&gt; You can get all valid document type codes using the **Document Types** endpoint in Code lists section (&#x60;/users/document_types.{format}&#x60;).  | [optional] 
**other_document_type_codes** | **List[str]** | Other document types that the Company can receive | [optional] 

## Example

```python
from openapi_client.models.external_company_despatch_advice_response import ExternalCompanyDespatchAdviceResponse

# TODO update the JSON string below
json = "{}"
# create an instance of ExternalCompanyDespatchAdviceResponse from a JSON string
external_company_despatch_advice_response_instance = ExternalCompanyDespatchAdviceResponse.from_json(json)
# print the JSON string representation of the object
print(ExternalCompanyDespatchAdviceResponse.to_json())

# convert the object into a dict
external_company_despatch_advice_response_dict = external_company_despatch_advice_response_instance.to_dict()
# create an instance of ExternalCompanyDespatchAdviceResponse from a dict
external_company_despatch_advice_response_from_dict = ExternalCompanyDespatchAdviceResponse.from_dict(external_company_despatch_advice_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


