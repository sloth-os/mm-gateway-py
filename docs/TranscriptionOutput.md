# TranscriptionOutput


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**duration_seconds** | **float** | The recording&#39;s length. | [optional] 
**language** | **str** | The language spoken, as the provider detected or was told. | [optional] 
**segments** | [**List[TranscriptSegment]**](TranscriptSegment.md) | With &#x60;timestamps&#x60; or &#x60;diarization&#x60;: the transcript in timed segments. | [optional] 
**text** | **str** | The whole transcript. | 
**words** | [**List[TranscriptWord]**](TranscriptWord.md) | With &#x60;timestamps: word&#x60;: each word, timed. | [optional] 

## Example

```python
from mmgateway.models.transcription_output import TranscriptionOutput

# TODO update the JSON string below
json = "{}"
# create an instance of TranscriptionOutput from a JSON string
transcription_output_instance = TranscriptionOutput.from_json(json)
# print the JSON string representation of the object
print(TranscriptionOutput.to_json())

# convert the object into a dict
transcription_output_dict = transcription_output_instance.to_dict()
# create an instance of TranscriptionOutput from a dict
transcription_output_from_dict = TranscriptionOutput.from_dict(transcription_output_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


