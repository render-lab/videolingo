# VideoLingo on Render

Deploy VideoLingo as a one-click Render template.

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy-template/api/github/start?template_repo=render-lab/videolingo)

## What gets deployed

This Render Blueprint provisions:

- A `starter` Docker web service that runs the VideoLingo Streamlit app.
- A `free` Render Postgres database, exposed to the app as `DATABASE_URL`.
- A `free` Render Key Value instance, exposed to the app as `REDIS_URL`.

VideoLingo stores its app settings in `config.yaml` and lets you edit API settings in the Streamlit sidebar. The database and Key Value connection strings are injected for template compatibility and future extensions.

This repository is a GitHub template repository. You can click the Deploy to Render button above, or use GitHub's "Use this template" button to create your own copy before deploying.

## About VideoLingo

This template is based on the upstream [VideoLingo project](https://github.com/Huanshere/VideoLingo) by [Huanshere](https://github.com/Huanshere). VideoLingo is an all-in-one video translation, localization, and dubbing tool aimed at generating Netflix-quality subtitles. It reduces stiff machine translations and multi-line subtitles, adds high-quality dubbing, and helps share knowledge across language barriers.

Project links:

- Upstream repository: [Huanshere/VideoLingo](https://github.com/Huanshere/VideoLingo)
- Hosted VideoLingo site: [videolingo.io](https://videolingo.io)
- Documentation: [English docs](/docs/pages/docs/start.en-US.md) and [Chinese docs](/docs/pages/docs/start.zh-CN.md)
- Translations: [简体中文](/translations/README.zh.md), [繁體中文](/translations/README.zh-TW.md), [日本語](/translations/README.ja.md), [Español](/translations/README.es.md), [Русский](/translations/README.ru.md), and [Français](/translations/README.fr.md)

## Features

VideoLingo includes:

- YouTube video downloads with `yt-dlp`.
- Word-level subtitle recognition with WhisperX.
- NLP and AI-powered subtitle segmentation.
- Custom and AI-generated terminology for coherent translation.
- A three-step translate, reflect, and adapt workflow for cinematic translation quality.
- Netflix-style single-line subtitles.
- Dubbing with GPT-SoVITS, Azure, OpenAI, FishTTS, Edge TTS, custom TTS, and other backends.
- Streamlit-based one-click processing.
- Multi-language UI support.
- Detailed logging with progress resumption.
- A model search box with API auto-fetch for supported providers.
- Task controls to pause, resume, or stop processing at each step.

VideoLingo's main differences from similar projects are single-line subtitles, stronger translation quality, and an integrated dubbing workflow.

## Language support

Input language support includes English, Russian, French, German, Italian, Spanish, Japanese, and Chinese. Chinese currently uses a separate punctuation-enhanced Whisper model.

Translation supports all languages. Dubbing language support depends on the selected TTS method.

## Using the Render deployment

After the service is live, open the Render service URL and configure VideoLingo from the Streamlit sidebar. The main settings include:

- LLM API key, base URL, and model.
- Whisper runtime, model, and transcription language.
- Target translation language.
- Subtitle length settings.
- TTS backend and provider credentials.

VideoLingo supports OpenAI-compatible API providers. The upstream project also supports [302.ai](https://gpt302.saaslink.net/C2oHR9), which can provide one API key for LLM, WhisperX, and TTS workflows. You can also run selected local or free options, such as Ollama and Edge TTS, depending on your deployment resources.

Render `starter` instances do not include a GPU. For heavy local WhisperX transcription, voice separation, or model inference, use cloud API options from the VideoLingo settings or run VideoLingo on GPU-backed infrastructure outside this template.

## Running locally

FFmpeg is required for local use. Install it with your system package manager:

- Windows: `choco install ffmpeg` with [Chocolatey](https://chocolatey.org/)
- macOS: `brew install ffmpeg` with [Homebrew](https://brew.sh/)
- Debian or Ubuntu: `sudo apt install ffmpeg`

### Using `uv`

[`uv`](https://docs.astral.sh/uv/) downloads Python 3.10 and creates an isolated environment.

1. Clone the upstream repository:

   ```bash
   git clone https://github.com/Huanshere/VideoLingo.git
   cd VideoLingo
   ```

2. Run the setup script:

   ```bash
   python setup_env.py
   ```

3. Start the application:

   ```bash
   .venv/bin/streamlit run st.py
   ```

   On Windows, run:

   ```bash
   .venv\Scripts\streamlit run st.py
   ```

You can also double-click `OneKeyStart.bat` on Windows.

### Using Conda

The upstream project recommends `uv`, but Conda remains available:

```bash
git clone https://github.com/Huanshere/VideoLingo.git
cd VideoLingo
conda create -n videolingo python=3.10.0 -y
conda activate videolingo
python install.py
streamlit run st.py
```

### Using Docker locally

This template Dockerfile is configured for Render and CPU-based startup:

```bash
docker build -t videolingo .
docker run -p 8501:8501 -e PORT=8501 videolingo
```

The upstream Docker documentation includes GPU-oriented instructions for CUDA systems: [Docker docs](/docs/pages/docs/docker.en-US.md).

## Current limitations

1. WhisperX transcription performance can be affected by video background noise because it uses a wav2vec model for alignment. For videos with loud background music, enable Voice Separation Enhancement.
2. Subtitles ending with numbers or special characters can be truncated early because wav2vec might not map numeric characters, such as `1`, to their spoken forms.
3. Weaker LLMs can return invalid JSON during strict response-format steps. If this happens, delete the `output` folder and retry with a different LLM.
4. Dubbing results vary because speech rates and intonation differ between languages.
5. Multilingual video transcription keeps only the main language because WhisperX uses a specialized model for a single language during word-level alignment.
6. VideoLingo does not currently dub multiple characters separately because WhisperX speaker distinction is not reliable enough for that workflow.

## License and credits

VideoLingo is licensed under the Apache 2.0 License. This template preserves attribution to the upstream project and its open source dependencies.

Special thanks from the upstream project go to:

- [whisperX](https://github.com/m-bain/whisperX)
- [yt-dlp](https://github.com/yt-dlp/yt-dlp)
- [json_repair](https://github.com/mangiucugna/json_repair)
- [BELLE](https://github.com/LianjiaTech/BELLE)

## Contact

- Submit upstream [issues](https://github.com/Huanshere/VideoLingo/issues) or [pull requests](https://github.com/Huanshere/VideoLingo/pulls) on GitHub.
- DM the upstream author on Twitter: [@Huanshere](https://twitter.com/Huanshere).
- Email the upstream project: team@videolingo.io.

If you find VideoLingo helpful, star the [upstream repository](https://github.com/Huanshere/VideoLingo).
