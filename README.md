# LLM and RAG in Apple Health

Use Apple Health data together with a local artificial intelligence (AI) agent based on a large language model (LLM) to support health. The agent works with cardiovascular data – heart rate variability, respiratory rate, resting heart rate, wrist temperature, blood oxygen saturation and electrocardiogram (ECG) signals. All data is processed locally, and inference is run with the local language model `smollm2:135m-instruct-q2_K`. Privacy is built in – personal data never leaves the local machine, all computation happens locally, and no data is sent to external servers. The language model compares values against baselines that are defined manually in the `health.py`. To get started, download the code, export own health data using iPhone's Health app and Shortcuts app.

---

## Instructions

Install the dependencies:

```
ollama pull smollm2:135m-instruct-q2_K
pip install numpy pandas requests biosppy matplotlib
```

Place `health.py` in the `Apple Health` folder.

Open a terminal in the `Apple Health` folder and run either:

`python health.py ekg`

`python health.py cardio`

The ECG plots will open on screen, after which the AI report is printed in the terminal.


If the local language model `smollm2:135m-instruct-q2_K` is not powerful enough, download new one (for example, from HuggingFace: https://huggingface.co/models) and modify this part in the `health.py`:

`DEFAULT_MODEL = os.environ.get("OLLAMA_MODEL", "smollm2:135m-instruct-q2_K")`

## Data exports from iPhone and Apple Watch

Cardiovascular data from the Shortcuts app though these functions, output folder is watch_export/.

ls: https://www.icloud.com/shortcuts/317436ba008048af9739a60e1fd5ad7d

hrv: https://www.icloud.com/shortcuts/ab312e9a1a6f456399615530cf0cef7b

spo: https://www.icloud.com/shortcuts/b70ecb5566f04c3e92c783e10f4b1fcf

ht: https://www.icloud.com/shortcuts/a5ba727503c3492f8ef56f7246a53512

rl: https://www.icloud.com/shortcuts/3915d56e11d6460e8313dd3d698860c6

run: https://www.icloud.com/shortcuts/72af7521f9d54277b5c89bf346cebf76

ECGs from the Health app by following these instructions, output folder is apple_health_export/.

Health App – Name - Export All Health Data - Unzip to the folder apple_health_export/.

## Project

```
Health Agent/
├── health.py
├── README.md
├── apple_health_export/        # ECGs from the Health app
│   └── electrocardiograms/
│       └── ecg_*.csv
└── watch_export/               # Cardiovascular data from the Shortcuts app
    ├── hrv.txt
    ├── ht.txt
    ├── ls.txt
    ├── rl.txt
    └── spo.txt
```

```
[ Data (Apple Watch) ] ➔ [ ETL (Python) ] ➔ [ Agent (Python) ] ➔ [ LLM (Local with Ollama) ]
                                                                                           │
[ Outputs & Report ] ◄─────────────────────────────────────────────────────────────────────┘
```

!!!

Lisäys: RAG, Vector Database, Deployment, Shipping

**Uusi projekti: RAG + Vector Database**

Koska Docker on jo tehty ML in Medical Imaging -projektiin, vaihdetaan Deployment-ideasta RAG-projektiin. Tämä on sopivan kokoinen, moderni ja täydentää erinomaisesti olemassa olevaa **LLM for Apple Health** -projektia.

### Projektin nimi
**Health-RAG** (tai `Biosignal-RAG` / `ECG-Knowledge-RAG`)

### Ydinajatus (pidä pienenä)
Rakenna paikallinen RAG-järjestelmä, joka vastaa kysymyksiin sydänsignaaleista, EKG:stä ja kardiovaskulaarisista mittareista käyttäen:
- Vector databasea (Chroma / FAISS / LanceDB)
- Embedding-mallia
- Paikallista LLM:ää (sama smollm2 tai parempi, jota jo käytät)

### Mitä dataa syötetään vector DB:hen (helppo alku)
1. Omat projektidokumentit (README.md:t, notebook-yhteenvetoja)
2. AFib-detection -projektin tulokset + feature-kuvaukset
3. Muutama avoin EKG-/AFib-guideline tai paperin abstract (PubMed Centralista tai oma tekstitiedosto)
4. Apple Health -agentin generoimat raportit (jos haluat)

### Minimitoimiva toteutus (1–2 viikkoa)
```
Health-RAG/
├── data/                  # tekstit, joita upotetaan
├── embeddings/            # Chroma / FAISS persist
├── app/
│   ├── ingest.py          # dokumenttien lataus + chunking + embedding
│   ├── retrieve.py        # similarity search
│   └── rag_chain.py       # retrieve → prompt → LLM
├── main.py                # CLI tai FastAPI endpoint
├── requirements.txt
└── README.md
```

**Tekninen stack (pidä kevyenä):**
- `chromadb` tai `faiss-cpu` + `sentence-transformers` (tai `nomic-embed-text`)
- `langchain` / `llama-index` (tai ihan oma kevyt pipeline)
- Paikallinen LLM (Ollama + smollm2 / phi-3 / qwen2.5)
- Chunking: 400–600 tokenia, overlap 50–100

### Esimerkkikysymyksiä, joihin järjestelmän pitäisi osata vastata
- ”Mitä eroa on AFib- ja SR-signaalin HRV-piirteissä tässä datasetissä?”
- ”Miten RMSSD ja pNN50 käyttäytyvät eteisvärinässä?”
- ”Mitä Apple Watch -datasta voidaan päätellä, jos resting HR on korkea ja HRV matala?”
- ”Tiivistä AFib-detection -projektin tärkeimmät löydökset.”

### Miksi tämä on hyvä portfolio-projekti
- Näyttää, että osaat RAG-arkkitehtuurin (ei vain fine-tuningia)
- Hyödyntää suoraan aiempia projektejasi (LLM for Apple Health + AFib)
- Paikallinen → ei API-kustannuksia
- Helppo laajentaa myöhemmin (hybrid search, re-ranking, agentic RAG)

---

Haluatko, että teen valmiin projektirakenteen + `ingest.py` + `rag_chain.py` -pohjat + selkeän README:n, vai haluatko ensin tarkentaa domainia (pelkkä EKG/AFib vs. laajemmin kaikki biosignaaliprojektit)?

2. RAG Apple Health -projektiinKansio: LLM-for-Apple-Health-RAG/TextLLM-for-Apple-Health-RAG/
├── knowledge/                 # valmiit knowledge-tiedostot
│   ├── hrv_basics.txt
│   ├── afib_ecg.txt
│   └── cardio_metrics.txt
├── rag/
│   ├── vectorstore.py         # ChromaDB
│   ├── ingest.py              # chunk + embed
│   └── rag_chain.py           # retrieve + prompt
├── rag_integration_notes.md   # tarkat muutokset health.py:hyn
└── README.mdKäyttö:
Kopioi rag/ ja knowledge/ alkuperäiseen LLM-for-Apple-Health -repoon.
pip install chromadb
python -m rag.ingest
Lisää health.py:hyn --rag -lippu (ohjeet tiedostossa rag_integration_notes.md)
Aja: python health.py cardio --chat --rag
Agentti hakee nyt relevantit kappaleet HRV:stä, AFib:stä ja mittareista ennen kuin vastaa Ollama-mallilla.

! Notes
- Tehokkaampi llm
- Lisää SQL
- Lisää RAG
- Lisää vector database
