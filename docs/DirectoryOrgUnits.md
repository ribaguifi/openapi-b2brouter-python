# DirectoryOrgUnits

Organizational unit or Office that belongs to Company

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of the office. | [optional] 
**address** | **str** | Office address. | [optional] 
**address2** | **str** | Office additional address. | [optional] 
**city** | **str** | City name. | [optional] 
**postalcode** | **str** | Postal code. Zip code for USA and Canada | [optional] 
**province** | **str** |  | [optional] 
**country** | **str** | Country name to which the office belongs. | [optional] 
**routing_codes** | [**DirectoryOrgUnitsRoutingCodes**](DirectoryOrgUnitsRoutingCodes.md) |  | [optional] 
**required_fields** | **List[str]** | Fields that are required for the invoice to send to the Company | [optional] 

## Example

```python
from openapi_client.models.directory_org_units import DirectoryOrgUnits

# TODO update the JSON string below
json = "{}"
# create an instance of DirectoryOrgUnits from a JSON string
directory_org_units_instance = DirectoryOrgUnits.from_json(json)
# print the JSON string representation of the object
print(DirectoryOrgUnits.to_json())

# convert the object into a dict
directory_org_units_dict = directory_org_units_instance.to_dict()
# create an instance of DirectoryOrgUnits from a dict
directory_org_units_from_dict = DirectoryOrgUnits.from_dict(directory_org_units_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


