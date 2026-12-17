# VoiceDesignParameters


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**language** | **str** | ISO 639 language code, optionally with a region (&#x60;en&#x60;, &#x60;en-GB&#x60;). | [optional] 
**name** | **str** |  | 
**preview_text** | **str** | What the designed voice reads in its preview. MiniMax (up to 500 characters) and DashScope (15-200) require it, ElevenLabs takes 100-1,000 and Fish Audio up to 150 or writes its own, and Gemini writes its own and accepts none. | [optional] 

## Example

```python
from mmgateway.models.voice_design_parameters import VoiceDesignParameters

# TODO update the JSON string below
json = "{}"
# create an instance of VoiceDesignParameters from a JSON string
voice_design_parameters_instance = VoiceDesignParameters.from_json(json)
# print the JSON string representation of the object
print(VoiceDesignParameters.to_json())

# convert the object into a dict
voice_design_parameters_dict = voice_design_parameters_instance.to_dict()
# create an instance of VoiceDesignParameters from a dict
voice_design_parameters_from_dict = VoiceDesignParameters.from_dict(voice_design_parameters_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


