# ExternalCompanyInformationNotes

Information notes, can be shown in different languages

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**language** | **str** | The content of the information note on the where language is the key | [optional] 

## Example

```python
from openapi_client.models.external_company_information_notes import ExternalCompanyInformationNotes

# TODO update the JSON string below
json = "{}"
# create an instance of ExternalCompanyInformationNotes from a JSON string
external_company_information_notes_instance = ExternalCompanyInformationNotes.from_json(json)
# print the JSON string representation of the object
print(ExternalCompanyInformationNotes.to_json())

# convert the object into a dict
external_company_information_notes_dict = external_company_information_notes_instance.to_dict()
# create an instance of ExternalCompanyInformationNotes from a dict
external_company_information_notes_from_dict = ExternalCompanyInformationNotes.from_dict(external_company_information_notes_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


