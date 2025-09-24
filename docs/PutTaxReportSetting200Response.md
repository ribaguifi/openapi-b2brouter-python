# PutTaxReportSetting200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tax_report_setting** | [**PutTaxReportSetting200ResponseTaxReportSetting**](PutTaxReportSetting200ResponseTaxReportSetting.md) |  | [optional] 

## Example

```python
from openapi_client.models.put_tax_report_setting200_response import PutTaxReportSetting200Response

# TODO update the JSON string below
json = "{}"
# create an instance of PutTaxReportSetting200Response from a JSON string
put_tax_report_setting200_response_instance = PutTaxReportSetting200Response.from_json(json)
# print the JSON string representation of the object
print(PutTaxReportSetting200Response.to_json())

# convert the object into a dict
put_tax_report_setting200_response_dict = put_tax_report_setting200_response_instance.to_dict()
# create an instance of PutTaxReportSetting200Response from a dict
put_tax_report_setting200_response_from_dict = PutTaxReportSetting200Response.from_dict(put_tax_report_setting200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


