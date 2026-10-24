# PluginManifest


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_version** | **str** |  | [optional] [default to '1']
**author** | **str** |  | [optional] [default to '']
**backend_types** | **List[str]** | Backend types for automatic authentication hooks; * matches all. | [optional] 
**default_config** | **Dict[str, object]** |  | [optional] 
**description** | **str** |  | [optional] [default to '']
**homepage** | **str** |  | [optional] 
**hooks** | **List[str]** |  | [optional] 
**id** | **str** |  | 
**methods** | **List[str]** |  | [optional] 
**name** | **str** |  | 
**paths** | **List[str]** |  | [optional] 
**providers** | **List[str]** | New provider types exported by this plugin. | [optional] 
**response_body** | **str** |  | [optional] [default to 'none']
**version** | **str** |  | 

## Example

```python
from mmgateway.models.plugin_manifest import PluginManifest

# TODO update the JSON string below
json = "{}"
# create an instance of PluginManifest from a JSON string
plugin_manifest_instance = PluginManifest.from_json(json)
# print the JSON string representation of the object
print(PluginManifest.to_json())

# convert the object into a dict
plugin_manifest_dict = plugin_manifest_instance.to_dict()
# create an instance of PluginManifest from a dict
plugin_manifest_from_dict = PluginManifest.from_dict(plugin_manifest_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


