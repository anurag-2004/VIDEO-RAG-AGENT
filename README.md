# 🎬 AI Video RAG Agent

**AI Video RAG Agent** (also known as the AI Meeting Assistant) is a powerful, local-first application designed to extract intelligence from video and audio files. Whether it's a YouTube video, a recorded meeting, or a local audio file, this agent can transcribe the content, summarize it, extract actionable insights, and even let you **chat directly with the video's content** using Retrieval-Augmented Generation (RAG).

---

## ✨ Features
- **YouTube & Local File Support**: Directly process YouTube URLs or upload your local audio/video files.
- **Local Speech-to-Text**: Uses OpenAI's **Whisper** model to transcribe audio accurately on your local machine.
- **Intelligent Extraction**: Powered by **Mistral LLM** (via LangChain), it automatically generates:
  - 📝 A concise **Summary**
  - ✅ **Action Items**
  - 🔑 **Key Decisions**
  - ❓ **Open Questions**
- **Chat with your Video (RAG)**: Ask specific questions about the video content. The system uses **ChromaDB** and **HuggingFace Embeddings** to find exactly what was said and generate accurate answers.
- **Dual Interfaces**: Choose between a clean **Streamlit Web UI** (`app.py`) or a fast **Command Line Interface** (`main.py`).

---

## 🛠️ Tech Stack
- **Transcription**: `openai-whisper`, `torchaudio`
- **LLM Orchestration**: `LangChain`, `MistralAI`
- **Vector Database (RAG)**: `ChromaDB`
- **Embeddings**: `HuggingFace Sentence Transformers`
- **Audio Processing**: `pydub`, `yt-dlp`, `ffmpeg`
- **User Interface**: `Streamlit`

---

## 🚀 Getting Started

### 1. Prerequisites
- **Python 3.10+**
- **FFmpeg**: You must have FFmpeg installed on your system for audio processing.
  - *Windows*: Download from [gyan.dev](https://www.gyan.dev/ffmpeg/builds/) or install via winget: `winget install ffmpeg`
  - *Mac*: `brew install ffmpeg`
  - *Linux*: `sudo apt install ffmpeg`

### 2. Installation
Clone the repository and install the required Python packages:

```bash
git clone https://github.com/anurag-2004/VIDEO-RAG-AGENT.git
cd VIDEO-RAG-AGENT

# It is recommended to use a virtual environment
python -m venv .venv
# Activate on Windows:
.venv\Scripts\activate
# Activate on Mac/Linux:
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 3. Environment Variables
Create a `.env` file in the root directory and add your necessary API keys. For this project, you will need a Mistral API key:

```ini
MISTRAL_API_KEY=your_mistral_api_key_here
```

---

## 💻 Usage

You can run the application in two different modes:

### Streamlit Web UI (Recommended)
Enjoy a fully interactive web interface where you can upload files, view summaries, and chat with the video.
```bash
streamlit run app.py
```

### Command Line Interface (CLI)
For a quick, terminal-based experience:
```bash
python main.py
```
You will be prompted to:
1. Enter a YouTube URL or a local file path.
2. Select the language (English/Hinglish).
3. Wait for the extraction and transcription.
4. Enter the interactive chat mode to ask questions about the video!

---

## 📁 Project Structure
- `app.py`: Streamlit Web Interface.
- `main.py`: Command Line Interface entry point.
- `core/`: Contains the core logic for the agent.
  - `extractor.py`: Logic for extracting action items, decisions, etc.
  - `rag_engine.py`: ChromaDB setup and QA retrieval logic.
  - `summarize.py`: Summarization prompts and execution.
  - `transcriber.py`: Whisper audio-to-text logic.
  - `vector_store.py`: Vector database management.
- `utils/`: Helper functions like `audio_processor.py` for downloading/chunking audio.
- `vector_db/`: Local storage directory for ChromaDB SQLite files.

---

*Built with ❤️ utilizing Local AI, LangChain, and Streamlit.*
