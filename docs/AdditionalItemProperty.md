# AdditionalItemProperty

A group of business terms providing information about properties of the goods and services invoiced.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | Additional Item Property (Name)   ID: &#x60;BT-160&#x60;  | [optional] 
**value** | **str** | Additional Item Property (Value)  ID: &#x60;BT-161&#x60;  | [optional] 

## Example

```python
from openapi_client.models.additional_item_property import AdditionalItemProperty

# TODO update the JSON string below
json = "{}"
# create an instance of AdditionalItemProperty from a JSON string
additional_item_property_instance = AdditionalItemProperty.from_json(json)
# print the JSON string representation of the object
print(AdditionalItemProperty.to_json())

# convert the object into a dict
additional_item_property_dict = additional_item_property_instance.to_dict()
# create an instance of AdditionalItemProperty from a dict
additional_item_property_from_dict = AdditionalItemProperty.from_dict(additional_item_property_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


