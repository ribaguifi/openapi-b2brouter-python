# TransportEmail

Represents a configuration for transport Email

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | [optional] 
**enabled** | **bool** | Enable or disable the transport configuration. | [optional] [default to True]
**reception** | **bool** |  | [optional] [default to False]
**email_for_reception** | **str** |  | [optional] [readonly] 
**created_at** | **datetime** |  | [optional] [readonly] 
**updated_at** | **datetime** |  | [optional] [readonly] 

## Example

```python
from openapi_client.models.transport_email import TransportEmail

# TODO update the JSON string below
json = "{}"
# create an instance of TransportEmail from a JSON string
transport_email_instance = TransportEmail.from_json(json)
# print the JSON string representation of the object
print(TransportEmail.to_json())

# convert the object into a dict
transport_email_dict = transport_email_instance.to_dict()
# create an instance of TransportEmail from a dict
transport_email_from_dict = TransportEmail.from_dict(transport_email_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


