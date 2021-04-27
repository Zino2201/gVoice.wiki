# Table of Contents
- [General](#general)
  - [gvoice.GetVersion](#gvoicegetversion)
- [Speech Recognition API](#speech-recognition-api)
  - [gvoice.InitRecognition](#gvoiceinitrecognitionculture-choices)
  - [gvoice.StartRecognition](#gvoicestartrecognition)
  - [gvoice.StopRecognition](#gvoicestoprecognition)
  - [gvoice.FlushRecognitionQueue](#gvoiceflushrecognitionqueue-internal)
- [Text to Speech API](#text-to-speech-api)
   - [gvoice.Speak](#gvoicespeaktext)

# General
## gvoice.GetVersion()
- Get the gVoice version in the format `MAJOR.MINOR.PATCH`

### Returns
The gVoice current version

# Speech Recognition API
## gvoice.InitRecognition(culture, choices)
Initialize the speech recognition engine. *Can be called multiple times (this will stop all recognitions).*

### Arguments
- culture (optional): The culture to use. Use the format "fr-FR".
- choices (optional): Specific grammar to analyse.

### Returns
- culture: The culture to use. Defaults to argument `culture`. May change if the specified culture is not supported, in that case it will fallback to the default computer culture.

### Example
`gvoice.InitRecognition("fr-FR", { "Bonjour", "ça va ?" })`

## gvoice.StartRecognition()
Start recognition

`gvoice.StartRecognition()`

## gvoice.StopRecognition()
Stop recognition

`gvoice.StopRecognition()`

## gvoice.FlushRecognitionQueue() **[INTERNAL]**
Flush the speech recognition queue, this will trigger all pending OnSpeechRecognized hooks.
**This is already managed by the Lua layer.**

# Text to Speech API
## gvoice.Speak(text, volume, rate, gender, age)
Speak the specified text. The specified gender and ages are hints and may not reflect the voice that will be used!

### Arguments
- text: Text to speak
- volume (optional, defaults to 100): Volume
- rate (optional, defauls to 1): Speed
- gender (optional, defaults to Undefined): Voice gender to use
- age (optional, defaults to Undefined): Age of the voice to use