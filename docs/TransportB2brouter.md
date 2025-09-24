# TransportB2brouter

Represents a configuration for transport B2Brouter

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | [optional] 
**enabled** | **bool** | Enable or disable the transport configuration. | [optional] [default to True]
**reception** | **bool** |  | [optional] [default to False]
**created_at** | **datetime** |  | [optional] [readonly] 
**updated_at** | **datetime** |  | [optional] [readonly] 

## Example

```python
from openapi_client.models.transport_b2brouter import TransportB2brouter

# TODO update the JSON string below
json = "{}"
# create an instance of TransportB2brouter from a JSON string
transport_b2brouter_instance = TransportB2brouter.from_json(json)
# print the JSON string representation of the object
print(TransportB2brouter.to_json())

# convert the object into a dict
transport_b2brouter_dict = transport_b2brouter_instance.to_dict()
# create an instance of TransportB2brouter from a dict
transport_b2brouter_from_dict = TransportB2brouter.from_dict(transport_b2brouter_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


