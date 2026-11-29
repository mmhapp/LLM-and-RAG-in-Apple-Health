# LLM for Apple Health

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
