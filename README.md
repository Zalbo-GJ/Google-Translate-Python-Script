<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/hero-dark.svg">
  <img src="docs/hero-light.svg" alt="Google Docs Translator: Translate a Google Doc from English to Amharic and write the translation back into the same doc." width="100%">
</picture>

<p align="center">
  <a href="#-quick-start"><img src="https://img.shields.io/badge/Quick_start-30363d?style=for-the-badge" alt="Quick start"></a>
  <br>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"> <img src="https://img.shields.io/badge/Google_Docs_API-4285F4?style=flat-square&logo=googledocs&logoColor=white" alt="Google Docs API">
</p>

<table>
  <tr>
    <td width="50%" valign="top">📄&nbsp; Reads the document paragraph by paragraph</td>
    <td width="50%" valign="top">🌐&nbsp; Translates English to Amharic (<code>en</code> to <code>am</code>); change <code>target</code> for other languages</td>
  </tr>
</table>

<details>
<summary><b>🧭 How it works</b></summary>

```mermaid
flowchart LR
  S[translate.py] -->|service account| D[Google Docs API]
  D -->|paragraphs| S
  S -->|en → am| T[Translate API<br/>RapidAPI]
  S -->|batchUpdate| D
```

</details>

<a id="-quick-start"></a>

<details>
<summary><b>🚀 Quick start</b></summary>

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

</details>

<details>
<summary><b>🧰 Tech stack</b></summary>

| Layer | Tools |
| --- | --- |
| Language | Python |
| Google | google-api-python-client, google-auth (service account) |
| Translation | Google Translate API via RapidAPI |
| Config | python-dotenv |

</details>

<p align="right"><sub>Made by <a href="https://github.com/Zalbo-GJ">Zalbo</a> · more projects on my profile</sub></p>
