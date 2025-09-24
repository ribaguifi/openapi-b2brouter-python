# Currency

Represents a currency as an object

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The id of the entity. | [optional] 
**priority** | **float** |  | [optional] 
**iso_code** | **str** |  | [optional] 
**name** | **str** |  | [optional] 
**symbol** | **str** |  | [optional] 
**subunit** | **str** |  | [optional] 
**subunit_to_unit** | **str** |  | [optional] 
**symbol_first** | **bool** |  | [optional] 
**html_entity** | **str** |  | [optional] 
**decimal_mark** | **str** |  | [optional] 
**thousands_separator** | **str** |  | [optional] 
**iso_numeric** | **str** |  | [optional] 

## Example

```python
from openapi_client.models.currency import Currency

# TODO update the JSON string below
json = "{}"
# create an instance of Currency from a JSON string
currency_instance = Currency.from_json(json)
# print the JSON string representation of the object
print(Currency.to_json())

# convert the object into a dict
currency_dict = currency_instance.to_dict()
# create an instance of Currency from a dict
currency_from_dict = Currency.from_dict(currency_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


