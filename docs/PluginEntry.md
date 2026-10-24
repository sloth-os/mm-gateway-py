# PluginEntry


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**active** | **bool** |  | [optional] [default to False]
**calls** | **int** |  | [optional] [default to 0]
**error** | **str** |  | [optional] 
**failures** | **int** |  | [optional] [default to 0]
**generation** | **str** |  | [optional] 
**id** | **str** |  | 
**installed** | **bool** |  | [optional] [default to False]
**loaded_at** | **float** |  | [optional] 
**manifest** | [**PluginManifest**](PluginManifest.md) |  | [optional] 
**options** | [**PluginOptions**](PluginOptions.md) |  | [optional] 
**source** | [**PluginSource**](PluginSource.md) |  | 

## Example

```python
from mmgateway.models.plugin_entry import PluginEntry

# TODO update the JSON string below
json = "{}"
# create an instance of PluginEntry from a JSON string
plugin_entry_instance = PluginEntry.from_json(json)
# print the JSON string representation of the object
print(PluginEntry.to_json())

# convert the object into a dict
plugin_entry_dict = plugin_entry_instance.to_dict()
# create an instance of PluginEntry from a dict
plugin_entry_from_dict = PluginEntry.from_dict(plugin_entry_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


