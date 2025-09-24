# GetCountries200Response1


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**data** | [**List[Country]**](Country.md) |  | [optional] 

## Example

```python
from openapi_client.models.get_countries200_response1 import GetCountries200Response1

# TODO update the JSON string below
json = "{}"
# create an instance of GetCountries200Response1 from a JSON string
get_countries200_response1_instance = GetCountries200Response1.from_json(json)
# print the JSON string representation of the object
print(GetCountries200Response1.to_json())

# convert the object into a dict
get_countries200_response1_dict = get_countries200_response1_instance.to_dict()
# create an instance of GetCountries200Response1 from a dict
get_countries200_response1_from_dict = GetCountries200Response1.from_dict(get_countries200_response1_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


