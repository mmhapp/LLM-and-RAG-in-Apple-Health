# LLM and RAG in Apple Health

This program analyzes Apple Watch ECG exports and daily health measurements. Python calculates metrics and anomalies locally. An optional local language model summarizes the results. In RAG mode the model also receives related local background documents. The program does not make diagnoses.

The Python system analyzes Apple Health cardiac data. ETL pipeline (`health.py`) extracts and transforms structured measurements, loads them into a local SQLite database, and calculates summaries. RAG (`rag.py`) retrieves relevant background from documents in (`knowledge/`), which describe health metrics, ECG analysis, and their limitations. It also connects to Chroma, which stores the documents’ vector index. LangChain passes the retrieved context, SQL summaries, and the user’s question to a local Ollama language model, which generates the response. (`requirements.txt`) lists the Python dependencies.

---

## Installations

Python 3.10 or newer and the project’s Python packages (`requirements.txt`).

The Ollama application for a local language model and text embeddings. Models are downloaded once with `ollama pull` commands.

SQLite does not need to be installed separately. Python includes the SQLite driver; measurements are stored in the project folder in the file `health.sqlite3`.

ChromaDB does not require its own server or Docker. The Python package stores the vector index in the local `.health_chroma/` folder.

Ollama processes requests locally when you use the local Ollama server. Do not change the address to an external service if you want to keep processing on your own machine.

Open Terminal and go to the project folder:

```bash
cd "/Users/mikkohapponen/Documents/Tiedostot/Koti/Projektit/LLM and RAG in Apple Health"
```

Create a virtual environment and install the packages:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Install and start Ollama. Download the program’s default language model and embedding model:

```bash
ollama pull smollm2:135m-instruct-q2_K
ollama pull nomic-embed-text
```

Make sure the Ollama application is running. In Terminal you can check available models with the command `ollama list`.

## Data location and imports

Add the measurement files exported with the Shortcuts app to the `watch_export/` folder with the names `ls.txt`, `hrv.txt`, `rl.txt`, `ht.txt` and `spo.txt`.

Add the ECG CSV files from the Apple Health export to the folder `apple_health_export/electrocardiograms/`.

ECG files are analyzed directly from the export. Daily measurements are imported automatically into SQLite when the `cardio` command is run. Re-importing the same day updates the value.

You can add your own RAG background files to the `knowledge/` folder in `.md` or `.txt` format. Use only material that you want to index into the local vector database.

The expected line format for Shortcuts exports is for example `5.3.2025 klo 7.45, 62`. Empty or invalid lines are skipped. The program calculates a daily average from the file.

## Usage

In every new Terminal window activate the environment and go to the project folder:

```bash
cd "/Users/mikkohapponen/Documents/Tiedostot/Koti/Projektit/LLM and RAG in Apple Health"
source .venv/bin/activate
```

View the available commands:

```bash
python health.py --help
python health.py cardio --help
```

Daily measurement analysis and language model summary:

```bash
python health.py cardio
```

ECG analysis and plots:

```bash
python health.py ecg
```

Analyze the three most recent ECGs without printing plots or using the language model:

```bash
python health.py ecg --latest 3 --no-plot --no-llm
```

Build the RAG index from the files in `knowledge/`. Run this again when you add or modify background files:

```bash
python health.py ingest
```

Ask questions about the measurement results using RAG search:

```bash
python health.py cardio --rag --question "What can be concluded from these recent measurements?"
```

Start a conversation with RAG search:

```bash
python health.py cardio --rag --chat
```

RAG requires the `ingest` command first. By default the index uses Ollama’s `nomic-embed-text` model and the program’s default language model for generating answers. The model can be changed with `--model` and the embedding model with `--embedding-model`; the same embedding model must be used for both indexing and search.

Other useful options:

```bash
python health.py cardio --window 7
python health.py cardio --baseline ls=62 --baseline hrv=50
python health.py cardio --no-llm
python health.py cardio --db /path/to/your/health.sqlite3
```

`--no-llm` shows the report calculated by Python without Ollama. In this case RAG is not available. You can delete the SQLite database file if you want to start measurement storage from scratch; the next analysis run will recreate it from the source files.

## Tools

SQL / SQLite: `cardio` imports daily numerical observations into an SQLite table and retrieves the analysis data with SQL. The database is the file `health.sqlite3`.

Vector database / Chroma: `ingest` splits the texts in `knowledge/`, calculates embeddings for them with local Ollama and stores them in the `.health_chroma/` directory.

RAG: `cardio --rag` retrieves text segments matching the question from the Chroma database and gives them together with the SQLite results to the language model as context.

LangChain: combines the retrieved context, the prompt and the call to the Ollama language model. Without the `--rag` option the ordinary measurement report still works without LangChain search.

The RAG context does not change the measurement results calculated by Python. The model answering questions can still make mistakes; check the numbers in the report and seek advice from healthcare professionals for any health-related concerns.

## Files

```text
health.py                 command-line program and analyses
rag.py                    Chroma, LangChain and RAG functions
requirements.txt          Python dependencies
health.sqlite3            local SQLite database for measurements (created at runtime)
.health_chroma/           local RAG vector index (created by the ingest command)
knowledge/                Markdown and text files to be indexed
watch_export/             Shortcuts measurement files
apple_health_export/      Apple Health export and ECG files
```
