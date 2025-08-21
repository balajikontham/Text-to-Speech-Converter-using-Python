# Text to Speech Conversion using gTTS

A simple Python script that converts text to speech using the Google Text-to-Speech (gTTS) library.

## Features
- Convert text input to speech
- Save the output as an audio file
- Simple and easy-to-use interface

## Prerequisites
- Python 3.x
- gTTS library
- Playsound library (for playing audio directly)

## Installation
1. Clone this repository or download the script
2. Install the required packages:
   ```
   pip install gTTS
   pip install playsound
   ```

## Usage
1. Run the Jupyter notebook `Text_to_Speech.ipynb`
2. Enter your desired text when prompted
3. The script will convert the text to speech and save it as an audio file
4. The audio will play automatically (if using playsound)

## Output
- The generated audio is saved as `text_to_speech_gtts.wav` in the same directory

## Example
```python
# Example usage from the notebook
text = "Hello, this is a test of text to speech conversion."
tts = gTTS(text=text, lang='en')
tts.save("test_output.mp3")
```

## Notes
- Requires an internet connection for the first run to download the necessary models
- The quality of speech depends on the gTTS service

## License
This project is open source and available under the [MIT License](LICENSE).
