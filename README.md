# Windows Artifact Collector

A PowerShell-based forensic data collection tool designed to extract key Windows artifacts for incident response and digital forensics investigations.

## Features
- Collects registry hives, event logs, browser data, and other forensic artifacts.
- Generates a structured output directory for easier analysis.
- Creates SHA256 hashes for integrity verification.
- Lightweight and suitable for live-response scenarios.
- Executables Timeline [UserAssist, BAM, DAM, RunKeys, AppPaths]
- MFT file table
- AutoRuns
- SAM Accounts

- Timeline/
├── UserAssist_Timeline.csv
├── BAM_Timeline.csv
├── DAM_Timeline.csv
├── RecentDocs_Timeline.csv
├── RunKeys_Timeline.csv
├── AppPaths_Timeline.csv
├── RunMRU_Timeline.csv
├── Autoruns_Complete.csv
├── TypedPaths_Timeline.csv
├── SAMUsers_List.csv
└── MFT_Timeline.csv

Parsed/
├── sessions.csv
├── process_creations.csv
└── file_hashes.csv

## Usage
1. Run PowerShell as Administrator.
2. Execute the script:
   ```powershell
   powershell -ExecutionPolicy Bypass -File "GhostTrace.ps1"
The tool will create an output folder with collected artifacts and log files.


Requirements
Windows PowerShell 5.1 or later

Administrative privileges

Disclaimer
This tool is intended for legitimate forensic and incident response purposes only. The author is not responsible for any misuse or unauthorized application.

