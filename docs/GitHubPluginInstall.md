# GitHubPluginInstall


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**options** | [**PluginOptions**](PluginOptions.md) |  | [optional] 
**ref** | **str** | Branch, tag or commit to fetch. | [optional] [default to 'HEAD']
**repository** | **str** | HTTPS GitHub repository URL. | 
**subdirectory** | **str** |  | [optional] [default to '']

## Example

```python
from mmgateway.models.git_hub_plugin_install import GitHubPluginInstall

# TODO update the JSON string below
json = "{}"
# create an instance of GitHubPluginInstall from a JSON string
git_hub_plugin_install_instance = GitHubPluginInstall.from_json(json)
# print the JSON string representation of the object
print(GitHubPluginInstall.to_json())

# convert the object into a dict
git_hub_plugin_install_dict = git_hub_plugin_install_instance.to_dict()
# create an instance of GitHubPluginInstall from a dict
git_hub_plugin_install_from_dict = GitHubPluginInstall.from_dict(git_hub_plugin_install_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


