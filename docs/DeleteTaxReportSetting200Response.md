# DeleteTaxReportSetting200Response


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**tax_report_setting** | [**DeleteTaxReportSetting200ResponseTaxReportSetting**](DeleteTaxReportSetting200ResponseTaxReportSetting.md) |  | [optional] 

## Example

```python
from openapi_client.models.delete_tax_report_setting200_response import DeleteTaxReportSetting200Response

# TODO update the JSON string below
json = "{}"
# create an instance of DeleteTaxReportSetting200Response from a JSON string
delete_tax_report_setting200_response_instance = DeleteTaxReportSetting200Response.from_json(json)
# print the JSON string representation of the object
print(DeleteTaxReportSetting200Response.to_json())

# convert the object into a dict
delete_tax_report_setting200_response_dict = delete_tax_report_setting200_response_instance.to_dict()
# create an instance of DeleteTaxReportSetting200Response from a dict
delete_tax_report_setting200_response_from_dict = DeleteTaxReportSetting200Response.from_dict(delete_tax_report_setting200_response_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


