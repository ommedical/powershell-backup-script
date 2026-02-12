@'
# PowerShell Backup Script with Version Control

A simple PowerShell script that creates timestamped backups of files with automatic version incrementing.

## Features

- ✅ Automatic timestamp (YYYYMMDD_HHMMSS format)
- ✅ Auto-incrementing version numbers (01, 02, 03...)
- ✅ Prevents overwriting original file
- ✅ Works with any file type

## Usage

```powershell
# Backup with default file (data_engine.py)
.\backup_with_version.ps1

# Backup specific file
.\backup_with_version.ps1 -file "market_data.db"

# Backup another script
.\backup_with_version.ps1 -file "myscript.ps1"
Output Format
plain
Copy
data_engine_20250212_143052_01.py
data_engine_20250212_143055_02.py
data_engine_20250212_143100_03.py
How It Works
Extracts base filename and extension
Generates timestamp
Scans existing backups to find highest version
Increments version by 1
Creates copy with format: filename_YYYYMMDD_HHMMSS_VV.ext
Requirements
PowerShell 5.1 or higher
Windows, macOS, or Linux with PowerShell Core
