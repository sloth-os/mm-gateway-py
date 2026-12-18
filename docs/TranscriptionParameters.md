# TranscriptionParameters


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**diarization** | **bool** | Label each segment (and word) with its speaker (&#x60;speaker_0&#x60;, &#x60;speaker_1&#x60;, ...). | [optional] 
**keyterms** | **List[str]** | Words and phrases to recognize: names, products, jargon. | [optional] 
**language** | **str** | ISO 639 language code, optionally with a region (&#x60;en&#x60;, &#x60;en-GB&#x60;). | [optional] 
**max_speakers** | **int** | The most speakers to tell apart; needs &#x60;diarization&#x60;. | [optional] 
**prompt** | **str** | Context for the transcript: the topic, names and their spelling, or the style to follow. | [optional] 
**timestamps** | **str** | &#x60;segment&#x60;: the transcript in timed segments; &#x60;word&#x60;: timed segments and words. | [optional] 

## Example

```python
from mmgateway.models.transcription_parameters import TranscriptionParameters

# TODO update the JSON string below
json = "{}"
# create an instance of TranscriptionParameters from a JSON string
transcription_parameters_instance = TranscriptionParameters.from_json(json)
# print the JSON string representation of the object
print(TranscriptionParameters.to_json())

# convert the object into a dict
transcription_parameters_dict = transcription_parameters_instance.to_dict()
# create an instance of TranscriptionParameters from a dict
transcription_parameters_from_dict = TranscriptionParameters.from_dict(transcription_parameters_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


