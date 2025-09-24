# TransportUserPassword

Represents a configuration for transport UserPassword

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | [optional] 
**enabled** | **bool** | Enable or disable the transport configuration. | [optional] [default to True]
**username** | **str** | Username | [optional] 
**password** | **str** | Password | [optional] 
**created_at** | **datetime** |  | [optional] [readonly] 
**updated_at** | **datetime** |  | [optional] [readonly] 

## Example

```python
from openapi_client.models.transport_user_password import TransportUserPassword

# TODO update the JSON string below
json = "{}"
# create an instance of TransportUserPassword from a JSON string
transport_user_password_instance = TransportUserPassword.from_json(json)
# print the JSON string representation of the object
print(TransportUserPassword.to_json())

# convert the object into a dict
transport_user_password_dict = transport_user_password_instance.to_dict()
# create an instance of TransportUserPassword from a dict
transport_user_password_from_dict = TransportUserPassword.from_dict(transport_user_password_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


