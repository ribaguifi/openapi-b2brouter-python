# GetCurrencies200Response1


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[Currency]**](Currency.md) |  | [optional] 

## Example

```python
from openapi_client.models.get_currencies200_response1 import GetCurrencies200Response1

# TODO update the JSON string below
json = "{}"
# create an instance of GetCurrencies200Response1 from a JSON string
get_currencies200_response1_instance = GetCurrencies200Response1.from_json(json)
# print the JSON string representation of the object
print(GetCurrencies200Response1.to_json())

# convert the object into a dict
get_currencies200_response1_dict = get_currencies200_response1_instance.to_dict()
# create an instance of GetCurrencies200Response1 from a dict
get_currencies200_response1_from_dict = GetCurrencies200Response1.from_dict(get_currencies200_response1_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


