<div align="center">

# Google Docs Translator

**Translate a Google Doc from English to Amharic and write the translation back into the same doc.**

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Google_Docs_API-4285F4?style=flat-square&logo=googledocs&logoColor=white" alt="Google Docs API">

</div>

<br>

<p align="center"><img src="docs/banner.png" alt="Banner with a code excerpt from translate.py" width="900"></p>

## About

A Python script that reads a Google Doc through the Google Docs API using a service account. It sends each paragraph to a translation API (Google Translate through RapidAPI) and adds the translated text at the end of the document with a `batchUpdate` request.

## Features

- Reads the document paragraph by paragraph
- Translates English to Amharic (`en` to `am`); change `target` for other languages
- Writes the translation back into the same Google Doc

## Run it locally

1. Create a Google Cloud service account, download its JSON key, and share your Google Doc with the service account's e-mail.
2. Get a RapidAPI key for the Google Translate API.

```bash
pip install google-api-python-client google-auth python-dotenv requests
```

Create a `.env` file:

```bash
SERVICE_ACCOUNT_FILE=path/to/key.json
DOCUMENT_ID=your_google_doc_id
RAPIDAPI_KEY=your_rapidapi_key
```

```bash
python translate.py
```

## Tech stack

| Layer | Tools |
| --- | --- |
| Language | Python |
| Google | google-api-python-client, google-auth (service account) |
| Translation | Google Translate API via RapidAPI |
| Config | python-dotenv |

---

<sub>Built by <a href="https://github.com/Zalbo-GJ">Zalbo</a>.</sub>
