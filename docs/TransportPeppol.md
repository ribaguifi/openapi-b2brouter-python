# TransportPeppol

Represents a configuration for transport Peppol

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | [optional] 
**enabled** | **bool** | Enable or disable the transport configuration. | [optional] [default to True]
**reception** | **bool** |  | [optional] [default to False]
**pin_scheme** | **float** | pin_scheme | [optional] 
**pin_value** | **str** | pin_value | [optional] 
**created_at** | **datetime** |  | [optional] [readonly] 
**updated_at** | **datetime** |  | [optional] [readonly] 

## Example

```python
from openapi_client.models.transport_peppol import TransportPeppol

# TODO update the JSON string below
json = "{}"
# create an instance of TransportPeppol from a JSON string
transport_peppol_instance = TransportPeppol.from_json(json)
# print the JSON string representation of the object
print(TransportPeppol.to_json())

# convert the object into a dict
transport_peppol_dict = transport_peppol_instance.to_dict()
# create an instance of TransportPeppol from a dict
transport_peppol_from_dict = TransportPeppol.from_dict(transport_peppol_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


