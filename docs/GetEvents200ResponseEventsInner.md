# GetEvents200ResponseEventsInner


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** |  | [optional] 
**text** | **str** |  | [optional] 
**notes** | **str** | Field that provides descriptive information about the event | [optional] 
**description** | **str** |  | [optional] 
**created_at** | **datetime** |  | [optional] 
**updated_at** | **datetime** |  | [optional] 
**invoice** | [**InvoiceEventAllOfInvoice**](InvoiceEventAllOfInvoice.md) |  | [optional] 
**client** | [**ClientEventAllOfClient**](ClientEventAllOfClient.md) |  | [optional] 

## Example

```python
from openapi_client.models.get_events200_response_events_inner import GetEvents200ResponseEventsInner

# TODO update the JSON string below
json = "{}"
# create an instance of GetEvents200ResponseEventsInner from a JSON string
get_events200_response_events_inner_instance = GetEvents200ResponseEventsInner.from_json(json)
# print the JSON string representation of the object
print(GetEvents200ResponseEventsInner.to_json())

# convert the object into a dict
get_events200_response_events_inner_dict = get_events200_response_events_inner_instance.to_dict()
# create an instance of GetEvents200ResponseEventsInner from a dict
get_events200_response_events_inner_from_dict = GetEvents200ResponseEventsInner.from_dict(get_events200_response_events_inner_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


