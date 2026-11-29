# Apple Health

Use Apple Health data together with a local artificial intelligence (AI) agent based on large language model (LLM) to support health. The agent works with cardiovascular data – heart rate variability, respiratory rate, resting heart rate, wrist temperature, blood oxygen saturation and electrocardiogram (ECG) signals. All data is processed locally, and inference is run with the local language model `smollm2:135m-instruct-q2_K`. Privacy is built in – personal data never leaves the local machine, all computation happens locally, and no data is sent to external servers. The language model compares values against baselines that are defined manually in the `health.py`. To get started, download the code, export own health data using the iPhone Health and Shortcuts apps, and save the files in the project folders.

---

## Instructions

Install the dependencies:

`ollama pull smollm2:135m-instruct-q2_K`
`pip install numpy pandas requests biosppy matplotlib` # siirrä erilliseen req

Place `health.py` in the `Health Agent` folder.

Open a terminal in that folder and run either:

`python health.py ekg`
`python health.py cardio`

The ECG plots will open on screen, after which the AI report is printed in the terminal.

## Project

```
Health Agent/
├── health.py
├── README.md
├── apple_health_export/
│   └── electrocardiograms/
│       └── ecg_*.csv
└── watch_export/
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

- cardio pikakomennoilla