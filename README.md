# 🌿 Vision – Your Personal Voice Assistant in Python

Vision is an intelligent voice assistant built using Python.  
Inspired by **JARVIS** from the Marvel universe, it can help with everyday tasks like telling the weather, opening websites, answering questions, telling jokes, fetching Wikipedia summaries, and much more – all through your **voice** 🎤.

---

## 🔧 Features

<p align="left">
  <img src="https://img.shields.io/badge/🎙️%20Speech%20Recognition-yellow?style=flat-square" />
  <img src="https://img.shields.io/badge/🌐%20Open%20Websites-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/🕒%20Tell%20Time-informational?style=flat-square" />
  <img src="https://img.shields.io/badge/📚%20Wikipedia%20Search-brightgreen?style=flat-square" />
  <img src="https://img.shields.io/badge/😂%20Jokes-orange?style=flat-square" />
  <img src="https://img.shields.io/badge/🔍%20AI%20QnA-lightgrey?style=flat-square" />
  <img src="https://img.shields.io/badge/🧩%20Modular%20Code-success?style=flat-square" />
</p>

---

## 📦 Requirements

Use a desktop with a working microphone and audio output. Speech recognition uses Google's online service with the English (India) setting. Use non-sensitive phrases when testing.

The entry point imports `OPENAI_API_KEY` from `config.py` at startup. Keep credentials out of version control. The Q&A path uses the legacy `openai.Completion.create` interface and may fail with newer SDKs. Try the time command first.

Install the dependencies using `pip`:

```bash
pip install pyttsx3 SpeechRecognition pyaudio requests wikipedia pywhatkit pyjokes openai
```

---

## 🧠 How It Works

1. **Listens** to your voice command using `SpeechRecognition`
2. **Processes** it using custom logic (or OpenAI for advanced Q&A)
3. **Responds** via `pyttsx3` text-to-speech
4. Executes commands like:
   - Opening websites
   - Telling the time
   - Searching Wikipedia
   - Telling jokes
   - And more...

---

## 🚀 Usage

1. Run the Python file:
   ```bash
   python Vision.py
   ```

2. Speak a command:
   - “Open Google”
   - “Tell me a joke”
   - “What time is it?”

---

## 🛠 Tools Used

| Tool           | Purpose                        |
|----------------|--------------------------------|
| `pyttsx3`       | Text-to-speech output          |
| `SpeechRecognition` | Convert voice to text      |
| `wikipedia`     | Fetch summaries                |
| `pyjokes`       | Tell random jokes              |
| `pywhatkit`     | Open websites, play music etc. |
| `openai` | GPT-based question answering |
| `requests`      | HTTP requests                  |

---

## 💡 Ideas for Future Improvements

- 🧠 Add user authentication and personalization
- 🗓 Integrate calendar and to-do reminders
- 🎵 Play music using Spotify API
- 🌦 Weather updates with OpenWeatherMap
- 🧾 GUI using Tkinter or PyQt

---

## 🙌 Contributing

Pull requests are welcome! For major changes, please open an issue first to discuss what you'd like to add.  
If you liked the project, feel free to ⭐ star this repo!

---


