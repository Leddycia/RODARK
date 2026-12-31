# Rodark 🤖

**English** · [Français](README.fr.md)

**Rodark** is a smart virtual assistant written in Python. It talks with you, gives real-time information and controls hardware such as APA102 LEDs.

Whether you want to play music, check the weather, look something up on Wikipedia or simply chat, Rodark is there to help.

---

## 🌟 Features

- 🎙️ **Speech recognition**: uses Google Speech Recognition to understand your commands.
- 🗣️ **Text-to-speech (TTS)**: answers out loud through `pyttsx3` or `gTTS`.
- 🎵 **Entertainment**:
  - Plays any song directly on YouTube.
  - Tells jokes to lighten the mood.
- ℹ️ **Information and search**:
  - Wikipedia summaries on any topic or person.
  - Built-in Google search with automatic translation.
  - Detailed weather reports (temperature, humidity, current conditions).
- 🕒 **Utilities**: gives the current time and date.
- 💡 **Visual feedback**: supports APA102 (DotStar) LEDs to show what the assistant is doing (listening, thinking, speaking).
- ⚙️ **System commands**: can restart the system by voice.

---

## 🏗️ Project structure

The project is split into a few key modules:

- **`main.py`**: the main entry point. It handles the listening loop and the basic command logic.
- **`action.py`**: the more complex logic for Google and Wikipedia searches, the weather and time.
- **`pixels.py`**: the light effects of the APA102 LEDs, for visual interaction.
- **`valib.py`**: an alternative module that uses `gTTS` for a more natural voice (especially in French).
- **`apa102.py`**: low-level interface for the LED hardware.

---

## 🛠️ Installation

### Requirements

- Python 3.x
- A working microphone
- (Optional) APA102 LED hardware, for the visual feedback

### Steps

1. **Clone the project**:
   ```bash
   git clone https://github.com/Leddycia/RODARK.git
   cd RODARK
   ```

2. **Create a virtual environment** (recommended):
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install the dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Extra setup**:
   Some libraries such as `PyAudio` may need additional system dependencies (for example `portaudio`).

---

## 🚀 Usage

To start the assistant, simply run:

```bash
python main.py
```

### Example commands

- *"Play Bohemian Rhapsody"* -> Plays the song on YouTube.
- *"Tell me the time"* -> Rodark gives you the current time.
- *"Who is Albert Einstein"* -> Gives a Wikipedia summary.
- *"Tell me a joke"* -> Rodark tells you a joke.
- *"How is the weather in Paris"* -> (Being integrated into the main loop.)

---

## 📝 Notes

The project is still under construction. You may run into occasional errors or partly implemented features (such as full weather support in `main.py`).
