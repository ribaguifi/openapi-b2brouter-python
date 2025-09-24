# ExternalCompanyTransportProperties


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**transport_type_code** | **str** | An internal identifier that is unique to each **Transport Type** within B2Brouter.&lt;br&gt; You can get all valid transport type codes using the **Transport Types** endpoint in Code lists section (&#x60;/users/transport_types.{format}&#x60;).  | [optional] 
**document_type_code** | **str** | An internal identifier that is unique to each **Document Type** within B2Brouter.&lt;br&gt; You can get all valid document type codes using the **Document Types** endpoint in Code lists section (&#x60;/users/document_types.{format}&#x60;).  | [optional] 
**other_document_type_codes** | **List[str]** | Other document types that the Company can receive | [optional] 

## Example

```python
from openapi_client.models.external_company_transport_properties import ExternalCompanyTransportProperties

# TODO update the JSON string below
json = "{}"
# create an instance of ExternalCompanyTransportProperties from a JSON string
external_company_transport_properties_instance = ExternalCompanyTransportProperties.from_json(json)
# print the JSON string representation of the object
print(ExternalCompanyTransportProperties.to_json())

# convert the object into a dict
external_company_transport_properties_dict = external_company_transport_properties_instance.to_dict()
# create an instance of ExternalCompanyTransportProperties from a dict
external_company_transport_properties_from_dict = ExternalCompanyTransportProperties.from_dict(external_company_transport_properties_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


