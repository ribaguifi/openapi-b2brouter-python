# CreateTransportRequestTransport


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
from openapi_client.models.create_transport_request_transport import CreateTransportRequestTransport

# TODO update the JSON string below
json = "{}"
# create an instance of CreateTransportRequestTransport from a JSON string
create_transport_request_transport_instance = CreateTransportRequestTransport.from_json(json)
# print the JSON string representation of the object
print(CreateTransportRequestTransport.to_json())

# convert the object into a dict
create_transport_request_transport_dict = create_transport_request_transport_instance.to_dict()
# create an instance of CreateTransportRequestTransport from a dict
create_transport_request_transport_from_dict = CreateTransportRequestTransport.from_dict(create_transport_request_transport_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


