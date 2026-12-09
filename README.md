# AgriTech Portfolio

Personal product portfolio for AgriTech / AgTech roles — case studies spanning satellite crop monitoring, computer vision for plant disease, an AI farm assistant, and an agricultural knowledge podcast.

**Live site:** [kystkysto.github.io/agritech-portfolio](https://kystkysto.github.io/agritech-portfolio/)

## Case studies

| Case | Focus | Code |
|------|--------|------|
| [Satellite Crop Monitoring](cases/satellite-ndvi.html) | NDVI from Sentinel-2 | [agro](https://github.com/kystkysto/agro) |
| [Plant Disease Detection](cases/disease-detection.html) | CV / CNN classifiers | [agro](https://github.com/kystkysto/agro) |
| [Agri Assistant](cases/agri-assistant.html) | Multi-agent RAG Telegram bot | [agri-assistant](https://github.com/kystkysto/agri-assistant) *(coming)* |
| [Return to Earth Podcast](cases/return-to-earth.html) | PDF → script → TTS pipeline | [audiofarm](https://github.com/kystkysto/audiofarm) *(coming)* |

## Stack snapshot

Python · TensorFlow / Keras · PyTorch · Sentinel Hub · rasterio · Streamlit · Docker · LangChain · ChromaDB · Google ADK · Gemini / Vertex AI · Telegram Bot API · OpenRouter TTS

## Local preview

```bash
# Python
python3 -m http.server 8080

# or Node
npx serve .
```

Open `http://localhost:8080`.

## Deploy (GitHub Pages)

1. Create public repo `agritech-portfolio` under `kystkysto`
2. Push `main`
3. Settings → Pages → Deploy from branch `main` / root (or `/docs` if preferred)

Site will be at `https://kystkysto.github.io/agritech-portfolio/`.

## License

MIT — portfolio content © Efim Solovev. Project code licensed per each repository.
