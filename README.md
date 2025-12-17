# Artificial-Intelligence-Based-Log-Investigation-Framework-for-Next-Generation-Cyber-Forensics
AI-Log-Forensics/
│
├── app.py                      # Main Flask app
├── config.py                   # Configuration
│
├── database/
│   ├── db.py                   # DB connection
│   ├── models.py               # Tables
│
├── ingestion/
│   ├── uploader.py             # Log upload
│   ├── parser.py               # Log parsing
│
├── security/
│   ├── hash_utils.py           # Chain of custody
│
├── ai_engine/
│   ├── anomaly.py              # AI detection
│   ├── correlation.py          # Event correlation
│
├── reporting/
│   ├── report_generator.py     # PDF / CSV
│
├── templates/
│   └── dashboard.html          # Web UI
│
├── static/
│   └── style.css
│
├── requirements.txt
└── README.md
