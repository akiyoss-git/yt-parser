# 📺 YouTube Video Analyzer

Инструмент для автоматического анализа YouTube-каналов: скачивает видео, транскрибирует аудио, анализирует контент через LLM и сохраняет результаты в PostgreSQL.

## Что делает

1. **Собирает видео с канала** через YouTube Data API v3
2. **Скачивает аудиодорожки** через yt-dlp
3. **Транскрибирует** речь через Faster-Whisper (CUDA/CPU)
4. **Анализирует контент** через OpenRouter API (любая LLM)
5. **Извлекает фреймы** через OpenCV + librosa для аудиоанализа
6. **Сохраняет результаты** в PostgreSQL

## Стек

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Faster-Whisper](https://img.shields.io/badge/Faster--Whisper-412991?style=flat-square&logo=openai&logoColor=white)
![yt-dlp](https://img.shields.io/badge/yt--dlp-red?style=flat-square)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![OpenRouter](https://img.shields.io/badge/OpenRouter_API-grey?style=flat-square)

## Настройка

```bash
pip install -r requirements.txt
```

Заполнить конфиг в начале `yt-parser.py`:

```python
YOUTUBE_API_KEY = "..."       # YouTube Data API v3
OPENROUTER_API_KEY = "..."    # openrouter.ai
CHANNEL_HANDLES = ["@channel"]

PG_CONFIG = {
    "host": "localhost",
    "dbname": "videos_db",
    "user": "...",
    "password": "..."
}
```

Создать таблицы в PostgreSQL и запустить:

```bash
python yt-parser.py
```

## Требования

- Python 3.10+
- PostgreSQL
- YouTube Data API v3 ключ (бесплатно на [console.cloud.google.com](https://console.cloud.google.com))
- OpenRouter API ключ ([openrouter.ai](https://openrouter.ai))
- NVIDIA GPU рекомендуется для Faster-Whisper (fallback на CPU)

---

*author: akiyoss · 2024*
