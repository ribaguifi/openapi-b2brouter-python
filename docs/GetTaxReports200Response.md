# GetTaxReports200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tax_reports** | [**List[TaxReport]**](TaxReport.md) |  | [optional] 
**total_count** | **int** |  | [optional] 
**offset** | **int** |  | [optional] 
**limit** | **int** |  | [optional] 

## Example

```python
from openapi_client.models.get_tax_reports200_response import GetTaxReports200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetTaxReports200Response from a JSON string
get_tax_reports200_response_instance = GetTaxReports200Response.from_json(json)
# print the JSON string representation of the object
print(GetTaxReports200Response.to_json())

# convert the object into a dict
get_tax_reports200_response_dict = get_tax_reports200_response_instance.to_dict()
# create an instance of GetTaxReports200Response from a dict
get_tax_reports200_response_from_dict = GetTaxReports200Response.from_dict(get_tax_reports200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


