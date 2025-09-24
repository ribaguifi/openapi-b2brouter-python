# TransportEdi

Represents a configuration for transport EDI

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | [optional] 
**enabled** | **bool** | Enable or disable the transport configuration. | [optional] [default to True]
**username** | **str** | Username | [optional] 
**password** | **str** | Password | [optional] 
**edi_identifier** | **str** | PO EDI legal | [optional] 
**created_at** | **datetime** |  | [optional] [readonly] 
**updated_at** | **datetime** |  | [optional] [readonly] 

## Example

```python
from openapi_client.models.transport_edi import TransportEdi

# TODO update the JSON string below
json = "{}"
# create an instance of TransportEdi from a JSON string
transport_edi_instance = TransportEdi.from_json(json)
# print the JSON string representation of the object
print(TransportEdi.to_json())

# convert the object into a dict
transport_edi_dict = transport_edi_instance.to_dict()
# create an instance of TransportEdi from a dict
transport_edi_from_dict = TransportEdi.from_dict(transport_edi_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


