# GetTaxReportSetting200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tax_report_setting** | [**GetTaxReportSetting200ResponseTaxReportSetting**](GetTaxReportSetting200ResponseTaxReportSetting.md) |  | [optional] 

## Example

```python
from openapi_client.models.get_tax_report_setting200_response import GetTaxReportSetting200Response

# TODO update the JSON string below
json = "{}"
# create an instance of GetTaxReportSetting200Response from a JSON string
get_tax_report_setting200_response_instance = GetTaxReportSetting200Response.from_json(json)
# print the JSON string representation of the object
print(GetTaxReportSetting200Response.to_json())

# convert the object into a dict
get_tax_report_setting200_response_dict = get_tax_report_setting200_response_instance.to_dict()
# create an instance of GetTaxReportSetting200Response from a dict
get_tax_report_setting200_response_from_dict = GetTaxReportSetting200Response.from_dict(get_tax_report_setting200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


