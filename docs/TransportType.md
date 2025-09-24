# TransportType

Specifies the transport method of a specific document.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** | An internal identifier that is unique to each **Transport Type** within B2Brouter.&lt;br&gt; You can get all valid transport type codes using the **Transport Types** endpoint in Code lists section (&#x60;/users/transport_types.{format}&#x60;).  | [optional] 
**name** | **str** | Name | [optional] 
**exportable_document_types** | **List[str]** | The transport is capable of sending these document types. | [optional] 
**importable_document_types** | **List[str]** | The transport is capable of receiving these document types. | [optional] 
**default_document_type** | **str** | Default document type. | [optional] 
**category** | **str** | Category | [optional] 
**country** | **str** | Country | [optional] 
**test_available** | **bool** | Indicates if there is test environment available | [optional] 

## Example

```python
from openapi_client.models.transport_type import TransportType

# TODO update the JSON string below
json = "{}"
# create an instance of TransportType from a JSON string
transport_type_instance = TransportType.from_json(json)
# print the JSON string representation of the object
print(TransportType.to_json())

# convert the object into a dict
transport_type_dict = transport_type_instance.to_dict()
# create an instance of TransportType from a dict
transport_type_from_dict = TransportType.from_dict(transport_type_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


