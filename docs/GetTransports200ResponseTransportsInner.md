# GetTransports200ResponseTransportsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**code** | **str** |  | [optional] 
**enabled** | **bool** | Enable or disable the transport configuration. | [optional] [default to True]
**reception** | **bool** |  | [optional] [default to False]
**created_at** | **datetime** |  | [optional] [readonly] 
**updated_at** | **datetime** |  | [optional] [readonly] 
**email_for_reception** | **str** |  | [optional] [readonly] 
**pin_scheme** | **float** | pin_scheme | [optional] 
**pin_value** | **str** | pin_value | [optional] 
**username** | **str** | Username | [optional] 
**password** | **str** | Password | [optional] 
**edi_identifier** | **str** | PO EDI legal | [optional] 

## Example

```python
from openapi_client.models.get_transports200_response_transports_inner import GetTransports200ResponseTransportsInner

# TODO update the JSON string below
json = "{}"
# create an instance of GetTransports200ResponseTransportsInner from a JSON string
get_transports200_response_transports_inner_instance = GetTransports200ResponseTransportsInner.from_json(json)
# print the JSON string representation of the object
print(GetTransports200ResponseTransportsInner.to_json())

# convert the object into a dict
get_transports200_response_transports_inner_dict = get_transports200_response_transports_inner_instance.to_dict()
# create an instance of GetTransports200ResponseTransportsInner from a dict
get_transports200_response_transports_inner_from_dict = GetTransports200ResponseTransportsInner.from_dict(get_transports200_response_transports_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


